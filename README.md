# Agent skills

Portable Agent Skills for Antigravity, Claude Code, and Codex.

| Skill | When to use it |
| --- | --- |
| [adopt-native](skills/adopt-native/SKILL.md) | Audit a codebase, diff, or proposal for bespoke code and replace or gate it with direct native features or a maintained off-the-shelf tool. |
| [issue-tree](skills/issue-tree/SKILL.md) | Break a problem into numbered MECE branches and check for gaps, overlaps, and blockers. |
| [root-cause](skills/root-cause/SKILL.md) | Trace a failure or suspect fix to the broken invariant and owning layer before anyone edits. |
| [t3-code](skills/t3-code/SKILL.md) | Choose T3 Code tools and per-phase execution modes, launch grouped threads, pick each delegate's tier and effort, manage projects/`t3.json`, move work, and schedule single prompts. |

## Install

```bash
npx skills add https://github.com/bjoernaagaard/skills.git
```

To install globally for Antigravity:

```bash
npx skills add https://github.com/bjoernaagaard/skills.git --global --agent antigravity --skill '*' --yes
```

[MIT license](LICENSE)
