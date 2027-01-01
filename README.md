# Agent skills

Portable Agent Skills for Antigravity, Claude Code, and Codex.

| Skill | When to use it |
| --- | --- |
| [adopt-native](skills/adopt-native/SKILL.md) | Audit a codebase, diff or proposal for custom code that native features or maintained tools can replace. Make replacements when asked. |
| [issue-tree](skills/issue-tree/SKILL.md) | Break a problem into numbered MECE branches and check for gaps, overlaps, and blockers. |
| [navigate-t3](skills/navigate-t3/SKILL.md) | Configure and troubleshoot T3 Code: host service, database cleanup, managed policy, usage limits, `t3.json`, durable workflows, thread moves and independent reviews. |
| [root-cause](skills/root-cause/SKILL.md) | Trace a failure or suspect fix to the broken invariant and owning layer before anyone edits. |

## Install

```bash
npx skills add https://github.com/bjoernaagaard/skills.git
```

To install globally for Antigravity:

```bash
npx skills add https://github.com/bjoernaagaard/skills.git --global --agent antigravity --skill '*' --yes
```

[MIT license](LICENSE)
