# Shared skills

These skills are installed across several agents via the skills CLI. Keep references relative to the skill directory so they survive installation.
Edit the source here because a global update replaces installed copies.

The skills CLI groups skills by the plugins in `.claude-plugin/marketplace.json`. Add each new
`beautiful-go` or `modern-swift` skill to its plugin's `skills` list, or it loses its group.

GitHub Actions workflows in `.github/workflows/` are disabled (`workflow_dispatch` only, and disabled
on GitHub), so run the local checks below before pushing.

Run `claude plugin validate .` and `printf '%s\n' skills/*/ */skills/*/ | xargs -n1 uvx --from skills-ref==0.1.1 agentskills validate`.
