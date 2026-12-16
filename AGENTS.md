# Beautiful Go

Agent Skills (`skills/go-best-practices`, `go-review`, `go-port`) and the golangci-lint config they teach, for Go 1.27. Hosts install the skills from this repository (`dynd/mise` `conf.d/skills.toml`); edit them here, then run `mise skills sync --global`.

Prior Art: `agentskills validate`, `rumdl`, `golangci-lint config verify` and `hk`. Mark any Bespoke script per ADR 0008 in `dynd/mise`.

- Pin every version in `versions.toml`; `scripts/check-versions.py` checks the rest of the repository against it. `mise run ci:upstream` reports when Go, golangci-lint or a referenced style guide moved.
- Finish with `mise run ci`.
