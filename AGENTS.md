# Beautiful Go

Agent Skills (`skills/go-best-practices`, `go-review`, `go-port`) and the golangci-lint config they teach, for Go 1.27. Hosts install the skills from this repository (`dynd/fleet` `packages/skills.txt`); edit them here, then run `skills update -g -y`.

Prior Art: `agentskills validate`, `rumdl`, `golangci-lint config verify` and `hk`. Mark any Bespoke script with a `Gap:` header line, then `Upstream: <url>`.

- Pin every version in `versions.toml`; `scripts/check-versions.py` checks the rest of the repository against it. Run `python3 scripts/check-versions.py --upstream` by hand (no schedule, not in the gate) to report when Go, golangci-lint or a referenced style guide moved.
- Finish with `hk check --all --profile ci`. `hk.pkl` enables `ci` by default, so the `pre-push` hook runs it; `hk check --all --profile '!ci'` is the fast check. There is no forge CI: never add a workflow on self-hosted runners (`ci-contract.pkl` fails it).
