# Beautiful Go

Beautiful Go is a set of three [Agent Skills](https://agentskills.io) and a golangci-lint
configuration that teach coding agents to write, review, and port Go 1.27 code. The
skills work with any agent that reads the Agent Skills format, e.g. Claude Code, Codex,
Cursor, and Gemini CLI.

```text
skills/
├── go-best-practices/   # rules the agent follows when it writes Go
│   └── references/      # digests of the style guides, read when a rule needs its reason
├── go-review/           # writes a review in which every finding cites a rule and shows the fix
│   └── assets/          # the review template and golangci.yml
└── go-port/             # ports C, C++, Python, Java, JS, TS, Rust, or older Go, tests first
scripts/                 # the checks the gate runs
```

The review skill and the port skill take their style rules from `go-best-practices`, so
install all three.

```mermaid
flowchart LR
    review[go-review] --> write[go-best-practices]
    port[go-port] --> write
    write --> refs[references/]
    review --> lints[assets/golangci.yml]
```

## Install

Install the skills with the [`skills`](https://github.com/vercel-labs/skills) installer,
and add `-g` to install them for your user account instead of the current project.

```bash
npx skills add https://github.com/bjoernaagaard/skills.git --skill 'go-*'
```

To install by hand, copy or link the three folders under `skills/` into the folder where
your agent looks for skills, e.g. `~/.claude/skills/` or `~/.agents/skills/`.

The skills run these tools, and they skip a tool that is missing.

| Tool | Where to get it |
|---|---|
| Go 1.27 | [go.dev/dl](https://go.dev/dl/) |
| golangci-lint 2.15 or later | [golangci-lint.run](https://golangci-lint.run/docs/welcome/install/) |
| govulncheck | `go install golang.org/x/vuln/cmd/govulncheck@latest` |
| gopls | `go install golang.org/x/tools/gopls@latest` |
| jscpd 5.4 or later, optional for `go-port` | [github.com/kucherenko/jscpd](https://github.com/kucherenko/jscpd) |

## Use the lint configuration

The configuration enables 41 linters and the `gofmt` and `goimports` formatters. Copy it
to the root of your module.

```bash
cp skills/go-review/assets/golangci.yml your-module/.golangci.yml
cd your-module && golangci-lint run
```

## Check the skills

GitHub Actions runs these checks in `.github/workflows/beautiful-go.yml` when a push to
`main` or a pull request changes this folder. To run them locally, start in this folder.
The scripts in `scripts/` need Go 1.27, golangci-lint, uv, rumdl, Python 3.11 or later, and
network access, because check-examples.py runs go get.

```bash
for d in skills/*/; do uvx --from skills-ref==0.1.1 agentskills validate "$d"; done  # front matter
rumdl check .                       # Markdown, including relative links (MD057)
python3 scripts/check-examples.py   # every Go example is gofmt-clean and passes go vet
sh scripts/check-lints.sh           # every enabled linter fires on scripts/lint-fixture
python3 scripts/check-versions.py   # every version agrees with versions.toml
python3 scripts/check-rules.py      # the rule table is well formed, its ids match scripts/rule-ids.txt, and its tool names exist
```

Run `python3 scripts/check-versions.py --upstream` by hand before changing the pins in
`versions.toml` to compare them with the newest Go release, golangci-lint release and
upstream guides. The report names what moved. It needs network access and is not part of the gate.

## Sources

The rules draw from [Effective Go](https://go.dev/doc/effective_go), the
[Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) wiki, the
[Google](https://google.github.io/styleguide/go/) and
[Uber](https://github.com/uber-go/guide/blob/master/style.md) style guides,
[Organizing a Go module](https://go.dev/doc/modules/layout), the
[Go release notes](https://go.dev/doc/devel/release), and the `net/http` package
documentation. Flavio Copes' [Go Handbook](https://flaviocopes.com/go/), a Go 1.27
walkthrough, was the practitioner cross-check for `references/http-services.md` and for
the slice, JSON and workspace rules. Where the older style guides lag on
Go 1.21–1.27 idioms, the Go release notes and toolchain (`go fix`, `go vet`) are the
primary authority. About half of the entries in `references/rules.md` (marked `ours`) are
this project's stricter house defaults where upstream guides stay permissive or silent.
The project follows the design of
[Beautiful Rust](https://github.com/morganlinton/BeautifulRust).
