# Beautiful Go

Fleet installs the published skills. Edit this checkout because an update replaces installed copies.
Keep examples on the versions in `versions.toml` so the linter and the advice agree.

Run `python3 scripts/check-versions.py && uvx rumdl check .`.
Validate the skills with `printf '%s\n' skills/*/ | xargs -n1 uvx --from skills-ref==0.1.1 agentskills validate`.
