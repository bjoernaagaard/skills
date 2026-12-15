---
name: go-review
description: >
  Reviews Go code, diffs, or PRs for correctness, concurrency, errors, API design, and
  security, reporting findings that each cite a rule and show the fix, without editing
  code. Use when asked to review a Go PR, audit a Go package
  for races or leaks, or say what is wrong with Go code. Not for writing the fixes
  (use go-best-practices), porting (use go-port), or non-Go diffs (use review).
---

# Go review

Review Go code against the rules in the `go-best-practices` skill and report what to
change. The output is a review, not a rewrite. Change code only when the user asks.

## 1. Set the scope

- **What to read.** Review exactly what the user named: a file, a package, a module, or a
  diff. For a diff, read each changed function in full and anything the change can break,
  such as callers of a changed signature. Find them with gopls, as `2.gopls-references`
  says, and name a caller the change breaks in the finding.
- **Library or application.** A module that other modules import, or a package outside
  `internal/` and `cmd/` with exported API, is a library and is held to the API rules
  strictly. An application gets the simplicity rules instead: concrete types, no
  speculative interfaces, configuration from `main`.
- **Go version.** Read the `go` line in `go.mod`. Don't recommend a feature the module
  can't use; when an upgrade would remove a whole class of findings, say so once under
  Consider.
- State all three assumptions in the report's opening paragraph.

## 2. Run the tools first

For trusted modules, run static diagnostics from section 1 of `go-best-practices` (`gofmt -l`, `go vet ./...`, `golangci-lint run`, `go fix -diff ./...`, and `govulncheck ./...` when relevant); run `go test -race ./...` only when code execution is trusted and authorized. Review untrusted modules by reading only: run no `go`, gopls or lint command inside them, find callers by text search and say so, and run `go doc` from outside the module. Skip installs, `go fix` rewrites, config changes and suppressions. Fold the results into the report. If the module has no golangci-lint config, pass `--config` with this skill's [assets/golangci.yml](assets/golangci.yml).

Don't paste raw tool output. Group repeated warnings into one finding and skip findings
that don't matter for this code. If a tool can't run (no network, no config, a build
error), say which and why, and review by reading.

## 3. What to look for, in priority order

The first group is where real bugs live.

**Correctness**

- Reachable panics: an unchecked type assertion `v.(T)`, a write to a nil map (including
  `maps.Copy` into the nil that `maps.Clone(nil)` returns), an index or slice without a
  length check, a nil pointer from a function that returns `nil, nil`.
- Aliasing: a returned or stored sub-slice that a later `append` writes through into the
  caller's elements (`8.subslice-append`).
- A data race: shared state written without a lock, a loop that appends to a slice from
  several goroutines, a map read and written concurrently.
- Goroutine leaks: a send on a channel nobody reads after the caller returned, or work
  that can block forever with no stop signal. Report a leak only when you can name the
  operation or loop that keeps the goroutine from ending. A goroutine with no owner, no way to wait for it, or neither a
  predictable finish nor a stop signal is a missing lifecycle guarantee, so report that
  instead. Ask for a comment on when it ends only when the code does not make that evident.
- Context misuse: a derived context whose `cancel` is never called, `context.Background()`
  inside a request path, a context stored in a struct, a blocking call that ignores
  `ctx.Done()`, a canceled call recorded as an outcome, or a per-request timeout on an
  operation that retries or falls back.
- Resource leaks: a file, response body, or `sql.Rows` that isn't closed, or is closed
  only on the happy path; `defer` inside a loop over many items; a `time.Ticker` that a
  long-lived goroutine still holds after its work is done.
- Values that must agree, such as a total and its parts, read under separate lock
  acquisitions.
- Copied locks and atomics (a value receiver on a type with a `sync.Mutex`), and a typed
  nil pointer returned as `error`.
- Unbounded input: a request body read without `http.MaxBytesReader`, file paths from
  users opened without `os.Root`, `math/rand` used for a token.
- HTTP handlers: a header set after `WriteHeader` or the first `Write`, which is silently
  dropped, and a server missing the timeouts in `8.server-timeouts`. If the code
  serves HTTP, read `http-services.md` in the `go-best-practices` references first.

**Everything else**

Check by hand every rule in the `go-best-practices` rule index (`rules.md`) whose scope is wider
than what the tools report. That is every row whose `check` column says `reader`, even
when it also names a tool, and every row whose tool is excluded for the code under
review, such as some linters in test files and the library rules in `cmd` and
`internal`. A tool cannot judge intent, such as whether the author read the `go` line or
whether a wrapped cause is part of the public API. A clean tool run is evidence, not
proof that a rule holds. When the tools did not run, or ran with another configuration,
check every row by hand. Hold a library to the API rules strictly. Report the rewrites
`go fix -diff ./...` proposes as one Consider finding, and flag what it leaves alone:
`for i := 0; i < b.N; i++`, `time.Sleep` in tests, a `tools.go` file, and
`t.Cleanup(cancel)` in tests when no cleanup needs the context alive.

The `go-best-practices` skill and its `references/` folder hold the full rules and their
reasoning. Read the relevant reference when a finding needs a rule you're unsure of.

## 4. Write the report

Use the structure in [assets/review-template.md](assets/review-template.md).

- **Must fix:** a bug, a race, a leak, a reachable panic, a swallowed error, a security
  hole, or an API mistake that becomes a breaking change once published.
- **Should fix:** code that works but has a real cost, such as errors callers can't
  inspect, code that is hard to test, or a confusing API.
- **Consider:** naming, modernization, and local polish.

Rules for each finding:

- Cite the line a tool reports. For a reader finding, cite the line of the faulty
  expression, such as the type assertion, or for a response body that is never closed the
  `client.Do` line, which is where `bodyclose` reports it. Don't cite the line that
  registers, wraps or returns the value. Use `whole file` only when no line fits.
- Cite the rule by its id in `rules.md`, such as `6.error-is`, and the linter or analyzer
  when a tool reported it. When no row fits, such as for an unchecked type assertion, cite
  the linter or the Go rule directly, such as `forcetypeassert`.
- Show the fix as Go code, limited to the lines that change. Look up each API the fix
  calls with `go doc` (`2.go-doc`), so that the fix compiles on the module's `go` line.
- Group repeats into one finding that lists every location.
- Respect intent. A deliberate, documented choice that is not a bug goes under Consider
  with the trade-off, never under Must fix.
- Keep it proportionate. Report every bug, and keep Consider to the points worth the
  author's time, so a real bug isn't hidden among style notes.
- The "What is already good" section is required, with specific points to preserve.

## 5. Offer the lint configuration

If the module has no golangci-lint config, end the report by suggesting the bundled
[assets/golangci.yml](assets/golangci.yml), and name two or three findings from the review that it would have
caught, with the linter that catches each.
