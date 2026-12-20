# Beautiful Go

Agent Skills (`skills/go-best-practices`, `go-review`, `go-port`) and the golangci-lint config they teach, for Go 1.27. Hosts install the skills from this repository (`bjoernaagaard/fleet` `packages/skills.txt`); edit them here, then run `skills update -g -y`.

Prior Art: `agentskills validate`, `rumdl`, and `golangci-lint config verify`. Mark any Bespoke script with a `Gap:` header line, then `Upstream: <url>`.

- Pin every version in `versions.toml`; `scripts/check-versions.py` checks the rest of the repository against it. Run `python3 scripts/check-versions.py --upstream` by hand (no schedule, not in the gate) to report when Go, golangci-lint or a referenced style guide moved.
- GitHub Actions CI (`.github/workflows/check.yml`) runs on hosted `ubuntu-latest` runners; never use self-hosted runners.
