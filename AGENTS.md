# Shared skills

Fleet installs these skills for several agents. Keep references relative to the skill directory so they survive installation.
Edit the source here because a global update replaces installed copies.

The skills CLI groups skills by the plugins in `.claude-plugin/marketplace.json`. Add each new
`beautiful-go` or `modern-swift` skill to its plugin's `skills` list, or it loses its group.

`main` requires the `check`, `links` and `swift` jobs. A path filter on their workflows would leave them
pending and block every other pull request.

Run `claude plugin validate .` and `printf '%s\n' skills/*/ */skills/*/ | xargs -n1 uvx --from skills-ref==0.1.1 agentskills validate`.
