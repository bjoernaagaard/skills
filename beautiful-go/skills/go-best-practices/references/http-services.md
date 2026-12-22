# HTTP and JSON services with the standard library (digest)

Source: the `net/http` package documentation (`src/net/http/server.go`), checked with
`go doc`, and the JSON API chapter of Flavio Copes' Go Handbook
(https://flaviocopes.com/go/), a Go 1.27 walkthrough of the same patterns. Read this before
you write or review an HTTP server, a handler, a middleware, or JSON request handling.

## Server

- Set `ReadHeaderTimeout` (slow headers) and `IdleTimeout` (idle keep-alive connections) on
  every server. Set `ReadTimeout` and `WriteTimeout` too, unless a handler streams, such as
  server-sent events or large downloads. `WriteTimeout` bounds the whole response and
  can't vary per request, so a streaming handler sets its own deadline with
  `http.NewResponseController(w).SetWriteDeadline`.
- Never serve with bare `http.ListenAndServe(addr, h)`, because it has no timeouts.
- Stop on a signal with `signal.NotifyContext`, then call `srv.Shutdown` with a fresh
  timeout. Use `context.WithoutCancel(ctx)` as the parent, because `ctx` is already done.
  `Shutdown` makes `ListenAndServe` return `http.ErrServerClosed` at once, so treat
  that error as success and wait for `Shutdown` to return before `run` returns. Hijacked
  connections such as WebSockets need `RegisterOnShutdown`.
- `net/http` recovers a panic in a handler and logs it, but a goroutine the handler starts
  has no such recovery.

## Routing

- Use `ServeMux` patterns: `"GET /items/{id}"`, `"/files/{path...}"`, and `"/{$}"` for the
  exact root. Read wildcards with `r.PathValue`. A matching path with the wrong method
  gets `405 Method Not Allowed` and an `Allow` header without extra code. `GET` also
  matches `HEAD`.
- Parse and validate a path value as you would any input, such as with
  `strconv.ParseInt`. Answer `400` for malformed input and `404` for a well-formed ID
  that doesn't exist.
- Keep handlers as methods on a small struct that holds their dependencies, not as
  closures over package variables. A constructor that returns `http.Handler` lets tests
  build the same router.

## Requests

- Cap every request body with `http.MaxBytesReader` before you read it. A read past the
  limit returns `*http.MaxBytesError`, which maps to `413`.
- Decode into a struct type. For strict decoding, use `encoding/json/v2`
  `UnmarshalRead(body, &v, json.RejectUnknownMembers(true))`. It reads to EOF, so it
  rejects trailing data too. In v1, call `Decoder.DisallowUnknownFields`, and check that
  the next `Decode` returns `io.EOF`.
- Read the whole body before writing the response. HTTP/1 may not let you read it after
  the headers are flushed.

## Responses

- Set headers, then call `WriteHeader`, then write the body. Header changes after
  `WriteHeader` or the first `Write` are silently dropped (except trailers).
- Encode before `WriteHeader`, because after it you can no longer change the status to
  `500`.
- A write error to the client is not actionable for the handler. Log it at debug or
  warn level and return.
- With v1 `encoding/json`, a nil slice encodes as `null`. When clients expect `[]`, return
  an empty slice, or use v2, where nil slices encode as `[]`.

## Middleware

- A middleware is `func(http.Handler) http.Handler`. Apply it in reading order, with the
  outermost first.
- A wrapper around `http.ResponseWriter` must keep its optional interfaces. Give it
  `Unwrap() http.ResponseWriter` so that `http.NewResponseController` can still flush and
  set deadlines through it, and start its recorded status at `200`, because a handler may
  `Write` without calling `WriteHeader`.
- Wrap state-changing browser endpoints with `http.NewCrossOriginProtection().Handler(h)`.
  Safe methods (`GET`, `HEAD`, `OPTIONS`) must not change state.

## Example

```go
package items

import (
	"context"
	"encoding/json/v2"
	"errors"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"strconv"
	"sync"
	"syscall"
	"time"
)

// Item is one stored item as it appears on the wire.
type Item struct {
	ID   int64  `json:"id"`
	Name string `json:"name"`
}

// API holds the handlers' dependencies. It is safe for concurrent use.
type API struct {
	log   *slog.Logger
	mu    sync.Mutex
	items map[int64]Item
	next  int64
}

// NewHandler returns the routes for POST /items and GET /items/{id}, wrapped in request logging.
func NewHandler(log *slog.Logger) http.Handler {
	a := &API{log: log, items: make(map[int64]Item), next: 1}
	mux := http.NewServeMux()
	mux.HandleFunc("POST /items", a.create)
	mux.HandleFunc("GET /items/{id}", a.get)
	return logRequests(log)(mux)
}

func (a *API) create(w http.ResponseWriter, r *http.Request) {
	var in struct {
		Name string `json:"name"`
	}
	err := json.UnmarshalRead(http.MaxBytesReader(w, r.Body, 1<<20), &in, json.RejectUnknownMembers(true))
	if _, tooLarge := errors.AsType[*http.MaxBytesError](err); tooLarge {
		a.writeJSON(w, r, http.StatusRequestEntityTooLarge, map[string]string{"error": "body too large"})
		return
	}
	if err != nil || in.Name == "" {
		a.writeJSON(w, r, http.StatusBadRequest, map[string]string{"error": "invalid item"})
		return
	}
	a.mu.Lock()
	item := Item{ID: a.next, Name: in.Name}
	a.items[item.ID] = item
	a.next++
	a.mu.Unlock()
	a.writeJSON(w, r, http.StatusCreated, item)
}

func (a *API) get(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil || id <= 0 {
		a.writeJSON(w, r, http.StatusBadRequest, map[string]string{"error": "invalid id"})
		return
	}
	a.mu.Lock()
	item, ok := a.items[id]
	a.mu.Unlock()
	if !ok {
		a.writeJSON(w, r, http.StatusNotFound, map[string]string{"error": "item not found"})
		return
	}
	a.writeJSON(w, r, http.StatusOK, item)
}

func (a *API) writeJSON(w http.ResponseWriter, r *http.Request, status int, v any) {
	body, err := json.Marshal(v)
	if err != nil {
		a.log.ErrorContext(r.Context(), "encode response", "err", err)
		http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	if _, err := w.Write(body); err != nil {
		a.log.DebugContext(r.Context(), "write response", "err", err)
	}
}

type statusRecorder struct {
	http.ResponseWriter
	status int
}

func (s *statusRecorder) WriteHeader(code int) {
	s.status = code
	s.ResponseWriter.WriteHeader(code)
}

func (s *statusRecorder) Unwrap() http.ResponseWriter { return s.ResponseWriter }

func logRequests(log *slog.Logger) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			start := time.Now()
			rec := &statusRecorder{ResponseWriter: w, status: http.StatusOK}
			next.ServeHTTP(rec, r)
			log.InfoContext(r.Context(), "http request", "method", r.Method,
				"path", r.URL.Path, "status", rec.status, "duration", time.Since(start))
		})
	}
}

// Run serves until ctx ends or SIGINT or SIGTERM arrives, then drains in-flight requests.
func Run(ctx context.Context, addr string, log *slog.Logger) error {
	ctx, stop := signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
	defer stop()

	srv := &http.Server{
		Addr:              addr,
		Handler:           NewHandler(log),
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      15 * time.Second,
		IdleTimeout:       60 * time.Second,
	}
	serveErr := make(chan error, 1)
	go func() { serveErr <- srv.ListenAndServe() }()

	select {
	case err := <-serveErr:
		return err
	case <-ctx.Done():
	}
	shutdownCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 10*time.Second)
	defer cancel()
	if err := srv.Shutdown(shutdownCtx); err != nil {
		return err
	}
	if err := <-serveErr; !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	return nil
}
```

## Tests

- Test the handler that `NewHandler` returns, with `httptest.NewRequest` and
  `httptest.NewRecorder`, so every test runs the real router, decoder and middleware.
  Cover each status the handler can return, such as `201`, `400`, `404`, `405` and `413`.
- Use `httptest.NewTestServer` when the code under test is an HTTP client or must run
  inside a `synctest` bubble, and `httptest.NewServer` when it needs a real socket.
