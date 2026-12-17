# Beautiful Go

Agent Skills (`skills/go-best-practices`, `go-review`, `go-port`) and the golangci-lint config they teach, for Go 1.27. Hosts install the skills from this repository (`dynd/fleet` `packages/skills.txt`); edit them here, then run `skills update -g -y`.

Prior Art: `agentskills validate`, `rumdl`, `golangci-lint config verify` and `hk`. Mark any Bespoke script per ADR 0008 in `dynd/fleet`.

- Pin every version in `versions.toml`; `scripts/check-versions.py` checks the rest of the repository against it. `python3 scripts/check-versions.py --upstream` reports when Go, golangci-lint or a referenced style guide moved.
- Finish with `hk check --all --profile ci`.
