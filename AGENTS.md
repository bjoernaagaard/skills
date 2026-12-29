# Shared skills

These skills are installed across several agents via the skills CLI. Keep references relative to the skill directory so they survive installation.
Edit the source here because a global update replaces installed copies.

Run `printf '%s\n' skills/*/ | xargs -n1 uvx --from skills-ref==0.1.1 agentskills validate` before pushing.
