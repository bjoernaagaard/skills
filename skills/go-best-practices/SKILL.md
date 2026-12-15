---
name: go-best-practices
description: >
  Writes and fixes idiomatic modern Go: packages, errors, goroutines, context,
  generics, HTTP services, and tests. Use when asked to write or fix Go code,
  add an endpoint to a Go service, stop a goroutine leak, or pick a Go API or go line.
  Not for reviewing Go code or PRs (use go-review) or porting code to Go (use go-port).
---

# Go best practices

Follow Effective Go, Go Code Review Comments, and the Google and Uber style guides. The
Go 1.21–1.27 release notes and the toolchain win on modern idioms, and this file records
stricter house defaults, marked `ours` in the rule index.

## 1. Before you hand back code

From the module root, run:

```bash
go fix -diff ./...      # modern idioms for the go version in go.mod
gofmt -l .              # must print nothing
go vet ./...
golangci-lint run       # the repo's config, else --config <go-review skill>/assets/golangci.yml
go test -race ./...
govulncheck ./...       # when dependencies or security-relevant code changed
```

- Pin CLI tools ([golangci-lint](https://golangci-lint.run/docs/welcome/install/) 2.15 or later,
  `govulncheck`, `gopls`) in `mise.toml` `[tools]`, never unpinned `@latest`
  installs. For Git hooks and checks, prefer `hk` (`hk install --mise`) with `[tasks.lint]` and
  `[tasks.fix]` delegating to `hk`. If a tool is missing, say which one and skip it.
- Fix a finding rather than silencing it. Except for the `errcheck` cases in §6, get prior approval before suppressing a line, and name the linter and reason: `//nolint:gosec // G404: jitter, not a secret`.
- Let `go fix ./...` do modernization instead of editing by hand.
- A race report is a bug, never noise.
- **Be able to explain every changed line** of your diff. When a failure seems to come from Go or a
  dependency, reduce it to the smallest reproducing program; don't patch their code.

## 2. Versions and modules

Read the `go` line in `go.mod` before you use a feature below. A new module declares the
current release, as `go mod init` writes it. A library declares the oldest release it
tests, because the line is a minimum for every importer.

| Since | Use | Instead of |
|---|---|---|
| 1.21 | `min`, `max`, `clear`; `slices`, `maps`, `cmp`; `log/slog`; `context.AfterFunc`, `WithoutCancel` | hand loops, `sort.Slice`, `log.Printf` |
| 1.22 | a fresh loop variable per iteration; `for i := range n`; `http.ServeMux` patterns `"GET /items/{id}"` | `x := x` copies, third-party routers for simple routing |
| 1.23 | iterators: `iter.Seq`, `slices.Collect`, `maps.Keys`, `slices.Sorted` | building a slice only to range over it |
| 1.24 | generic type aliases; `t.Context()`, `b.Loop()`, `t.Chdir`; `os.Root`; `omitzero`; `tool` lines in `go.mod`; `strings.SplitSeq`; `runtime.AddCleanup`; `crypto/rand.Text`; `slog.DiscardHandler` | `context.WithCancel` in tests, `for i := 0; i < b.N; i++`, `tools.go`, `SetFinalizer` |
| 1.25 | `sync.WaitGroup.Go`; `testing/synctest`; `http.CrossOriginProtection`; `trace.NewFlightRecorder`; container-aware `GOMAXPROCS` | `wg.Add(1)` plus `defer wg.Done()`, sleeping in tests, hand-rolled CSRF checks |
| 1.26 | `new(expr)`; `errors.AsType[*T]`; `slog.NewMultiHandler`; `Dialer.DialTCP`/`DialUDP` (`netip.AddrPort`); `go fix` modernizers | `ptr(v)` helpers, `var target *T; errors.As(err, &target)`, `ReverseProxy.Director` |
| 1.27 | generic methods; promoted fields in struct literals; `strings.CutLast`; `encoding/json/v2`; `uuid` (`New`, `NewV7`); `httptest.NewTestServer` & `synctest.Sleep`; `goroutineleak` profile | free functions for one type parameter, nested embedded literals, `LastIndex` slicing, third-party UUID modules, manual HTTP/1 body drains |

- Pin tools `mise` lacks with `go get -tool <path>`; run them with `go tool <name>`.
- Commit `go.sum` and run `go mod tidy` after import changes. Add a `toolchain` line only
  when the build needs a newer toolchain than the `go` line.
- Develop several local modules together with `go work use ./dir`, never a `replace` to a
  local path, and commit `go.work` only when the repository already does.
- **Look an API up before you call it.** `go doc <pkg>.<Symbol>` (and `go doc -src`)
  prints it for the versions `go.mod` selects. Don't write a signature, a default, or an
  error value from memory.
- **Find every use before you change a declaration** with `gopls references`,
  `implementation`, and `workspace_symbol`, or the gopls MCP tools. Text search misses embedded methods and interface calls, so when gopls is
  missing, say that the search was by text.
- Check the standard library before adding a dependency. Add no framework, ORM, assertion
  library, or dependency-injection container unless the module already uses one. Replace
  `golang.org/x/exp` packages the standard library now provides.

## 3. Names and declarations

- Package names supply context, so don't repeat them: `http.Client`, `user.Load`. No
  `util`, `common`, `helpers`, `models`, or `misc` packages.
- No `Get` prefix on getters. Use `Fetch` or `Load` when the call does I/O.
- Initialisms keep one case: `userID`, `HTTPClient`. Receivers are one or two letters,
  the same on every method.
- Don't shadow predeclared names (`len`, `new`, `min`, `max`, `clear`) or package names.
- An enum is a named type with `iota` constants and a `String` method. Start at
  `iota + 1` when the zero value is never valid. When the zero value is a real state that
  code stores, prints, or compares, such as "not checked yet", name it
  (`StatusUnknown Status = iota`) and never compare against a bare `0`. The parser
  accepts every name that `String` returns.

## 4. Functions and control flow

- **Return early.** Keep the happy path at the left margin, with no `else` after `return`.
- **No Boolean parameters in exported signatures.** Use a named type, an options struct,
  or two functions.
- **Options structs** for three or more optional settings, passed by value, with a zero
  value that means "defaults". Use functional options only in a library whose constructor
  must stay compatible.
- **Check `Close` on anything you wrote to:**

```go
func writeReport(path string, data []byte) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer func() { err = errors.Join(err, f.Close()) }()
	_, err = f.Write(data)
	return err
}
```

- **Iterators** (`iter.Seq[T]`) when the caller may stop early or the data is large; stop
  calling `yield` once it returns false. Return a slice when the caller needs `len`,
  indexing, or a second pass.

## 5. Types, interfaces, and generics

- **Accept interfaces, return concrete types.**
- **Declare an interface beside its consumer,** only once a second implementation or a
  real test double exists. Keep it small, and never use a pointer to
  an interface. Application code stays concrete, with no dependency-injection framework.
  Libraries follow the API rules strictly.
- **Receivers:** use pointer receivers when any method needs one, and don't mix kinds on
  one type.
- **Never embed `sync.Mutex` in an exported struct**, because `Lock` joins your API.
- **Strong types for units and IDs:** `time.Duration` and `type OrderID string`.
- **Generics** when several types repeat one algorithm. Don't use type parameters to dodge
  an interface that has methods. Since Go 1.27 a method can take its own type
  parameters, but it can't satisfy an interface method.

## 6. Errors and panics

- **Handle an error once.** Return it with context, or log it and stop, never both.
- **Add context the caller lacks**, lowercase, without "failed to", and skip what the
  wrapped error already says, such as the path in an `*fs.PathError` from `os.Open`.
  A parser that reads bytes, such as `json.Unmarshal`, never saw the path, so add it:
  `fmt.Errorf("parse config %s: %w", path, err)`.
- **`%w` makes the cause part of your API.** Use `%v` when the cause is an internal
  detail you may change. Never pass `*E` to `%w` when value type `E` itself implements
  `error` (`go vet` reports this in Go 1.27 because it defeats `errors.Is`).
- **Match with `errors.Is` and `errors.AsType`**, never by error text or `==` on a
  wrapped error:

```go
func describe(err error) string {
	if pe, ok := errors.AsType[*fs.PathError](err); ok {
		return "path problem: " + pe.Path
	}
	if errors.Is(err, fs.ErrNotExist) {
		return "missing"
	}
	return "other"
}
```

- **Exported functions return the `error` interface**, never `*MyError`, because a nil
  `*MyError` in an `error` is not `nil`.
- **Ignore an error only with a reason.** Only a read-only close (`resp.Body.Close`,
  `File.Close`, `os.Root.Close`) or a best-effort `os.Remove` gets
  `//nolint:errcheck // why it is safe`, as in section 7.
- **No in-band sentinels** such as `-1`, `""`, or `nil, nil` for "not found". Return
  `ok bool` or an error, and pick one for all the lookups on a type.
- **`panic` only for programmer errors**, never for caller input, and never `recover` for
  control flow. `os.Exit` and `log.Fatal` only in `main`, which calls `run() error`.

## 7. Context and concurrency

- **`ctx` is the first parameter** of anything that blocks or does I/O. Never store it in
  a struct or replace the caller's with `context.Background()`. `defer cancel()` after
  every derived context.
- **Context values** carry request-scoped data, never optional parameters.
- **Prefer synchronous APIs** and let the caller add concurrency.
- **Cancellation is not a result.** When `ctx.Err()` is set, return it. Don't record,
  cache, or log the canceled call as an outcome such as "down" or "failed".
- **One deadline per operation.** When one call makes several requests, such as a retry
  or a fallback, bound it with one `context.WithTimeout`.
- **Every goroutine has an owner, a wait, and either a predictable finish or a stop
  signal.** Document when it ends only when the code does not make that evident. Start
  goroutines with `wg.Go`. Use `errgroup` from `golang.org/x/sync` only when you need the
  first error, cancellation of the rest, or `SetLimit`:

```go
func fetchAll(ctx context.Context, urls []string) ([][]byte, error) {
	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(8)
	bodies := make([][]byte, len(urls))
	for i, u := range urls {
		g.Go(func() error {
			b, err := fetch(ctx, u)
			if err != nil {
				return fmt.Errorf("fetch %s: %w", u, err)
			}
			bodies[i] = b
			return nil
		})
	}
	return bodies, g.Wait()
}

var client = &http.Client{Timeout: 10 * time.Second}

func fetch(ctx context.Context, url string) ([]byte, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return nil, err
	}
	resp, err := client.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close() //nolint:errcheck // the result comes from ReadAll, and a Close error cannot change it
	return io.ReadAll(resp.Body)
}
```

- **Locks:** keep the mutex beside the fields it guards, and never call caller code or
  block on I/O while holding it. When a caller needs several values that must agree,
  such as a total and its parts, return them from one method that holds the lock once.
- **Channels:** the sender closes, once. Declare direction in signatures. Buffer size is
  zero or one unless you state a reason. Every blocking send or receive also selects on
  `ctx.Done()`.
- Use typed atomics (`atomic.Int64`) for a lone counter and `sync.OnceValue` for lazy
  initialization. No goroutines in `init`.
- When goroutines pile up, inspect the `goroutineleak` profile.

## 8. Data, I/O, and boundaries

- Clone a slice or map at an API boundary when keeping it would share mutable state. A
  sub-slice shares its backing array, so return `slices.Clip(s[:n])` when a caller may
  `append` to it.
- Sort map keys before output, hashing, or golden files.
- Spans are `time.Duration` and instants are `time.Time`. If a wire format forces a bare
  number, put the unit in the name.
- **JSON:** give every request and response body a struct type, not `map[string]any`.
  Use `omitzero` only when zero means absent. Keep meaningful zeros on the wire.
  Use a pointer when absence differs from explicit zero. Omit empty collections only by
  contract, and return an empty slice where v1 `encoding/json` would marshal nil as
  `null` but the contract says `[]`. New code that needs strict decoding uses
  `encoding/json/v2`; if you rely on its defaults, read [references/modern-go.md](references/modern-go.md)
  first. Since Go 1.27, `encoding/json` runs on the v2 engine, so don't assert on its
  error text.
- Open files with untrusted names through `os.OpenRoot(dir)`.
- `crypto/rand` for secrets (`rand.Text()` for tokens), `math/rand/v2` for the rest.
- **HTTP servers:** set `ReadHeaderTimeout` and `IdleTimeout`, plus `ReadTimeout` and
  `WriteTimeout` unless a handler streams. Cap request bodies with `http.MaxBytesReader`
  and set headers before `WriteHeader`. Route with method patterns and `r.PathValue`,
  and wrap state-changing browser endpoints in `http.NewCrossOriginProtection()`. Stop
  on `signal.NotifyContext` and call `srv.Shutdown` with a fresh timeout.
- **HTTP clients:** set a timeout, build requests with `http.NewRequestWithContext`, and
  close every response body.
- Read configuration once in `main` and pass it down.
- Never use a cleanup or finalizer for work `Close` should do.

## 9. Logging

- `log/slog` with a constant message and data in attributes:
  `logger.InfoContext(ctx, "order shipped", "order_id", id)`. On shutdown paths where `ctx`
  is already canceled, pass `context.WithoutCancel(ctx)`.
- Libraries mostly return errors and don't log.
- Never log secrets. Implement `slog.LogValuer` on types that hold them.
- Tests and benchmarks that don't inspect logs use `slog.New(slog.DiscardHandler)`.

## 10. Tests

Follow project test policy and the suite first.

- Prefer `package foo_test`, so tests use the public API.
- Table-driven tests with named cases and `t.Run`.
- Failure messages read `Parse(%q) = %v, want %v`. Compare structs with `go-cmp`'s
  `cmp.Diff`, and add no assertion library.
- Use `t.TempDir()`, `t.Setenv`, `t.Cleanup`, and `t.Helper()`.
- Run code that waits on timers inside `synctest.Test`, and advance fake time with
  `synctest.Sleep`. Keep real network I/O out of the bubble (use `httptest.NewTestServer`
  or `net.Pipe`), and don't call `t.Run` or `t.Parallel` inside it.
- Test handlers with `httptest`, not a mocked `http.Client`. Prefer a real temp directory
  or in-process server over an interface added for mocking.
- Benchmarks use `for b.Loop()`. Where project test policy permits fuzzing, fuzz parsers of untrusted input.

## 11. Documentation and layout

- Every exported name has a doc comment, a full sentence that starts with the name and
  says what the signature can't: errors callers can match, concurrency safety, and
  ownership of returned slices and maps.
- Mark retired APIs with `// Deprecated:`, and add `//go:fix inline` to a one-line
  wrapper so `go fix` rewrites callers.
- Start with one package at the module root, which is `package main` for a single
  command. When a module holds commands beside importable packages, commands go in
  `cmd/<name>/`. Private packages go in `internal/`. Don't create `pkg/` or layer packages such as `services`.
- No package-level variable that code reassigns or mutates after start-up, except a
  private cache behind a lock whose hits and misses callers can't tell apart. No `init`
  side effects beyond standard registration.

## Look up the rest

- If you need language idioms, embedding, or goroutine fundamentals → [references/effective-go.md](references/effective-go.md)
- If checking the Go team's review checklist → [references/code-review-comments.md](references/code-review-comments.md)
- If weighing clarity vs abstraction, naming, or test failure messages → [references/google-go-style.md](references/google-go-style.md)
- If designing defensive APIs, time handling, goroutine lifetimes, or performance → [references/uber-go-style.md](references/uber-go-style.md)
- If building pipelines, worker pools, cancellation, or shutdown flows → [references/concurrency-patterns.md](references/concurrency-patterns.md)
- If writing or reviewing an HTTP server, handler, middleware, or JSON request handling → [references/http-services.md](references/http-services.md)
- If checking what Go 1.21–1.27 added and what `go fix` rewrites → [references/modern-go.md](references/modern-go.md)
- If looking up a rule's id, checking tool, and source → [references/rules.md](references/rules.md)
