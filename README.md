# Agent skills

Portable Agent Skills for Antigravity, Claude Code, and Codex.

| Skill | When to use it |
| --- | --- |
| [adopt-native](skills/adopt-native/SKILL.md) | Audit a codebase, diff, or proposal for bespoke code and replace or gate it with direct native features or a maintained off-the-shelf tool. |
| [issue-tree](skills/issue-tree/SKILL.md) | Break a problem into numbered MECE branches and check for gaps, overlaps, and blockers. |
| [root-cause](skills/root-cause/SKILL.md) | Trace a failure or suspect fix to the broken invariant and owning layer before anyone edits. |
| [t3-code](skills/t3-code/SKILL.md) | Choose T3 Code tools and per-phase execution modes, launch grouped threads, pick each delegate's tier and effort, manage projects/`t3.json`, land pull requests, move work, and schedule single prompts. |

## Groups

`npx skills add` lists these skills under their own headings. Each folder has its own README.

| Group | Skills |
| --- | --- |
| [Beautiful Go](beautiful-go/README.md) | [go-best-practices](beautiful-go/skills/go-best-practices/SKILL.md), [go-review](beautiful-go/skills/go-review/SKILL.md), [go-port](beautiful-go/skills/go-port/SKILL.md) |
| [Modern Swift](modern-swift/README.md) | [swift-best-practices](modern-swift/skills/swift-best-practices/SKILL.md), [swift-review](modern-swift/skills/swift-review/SKILL.md), [swift-port](modern-swift/skills/swift-port/SKILL.md) |

## Install

```bash
npx skills add https://github.com/bjoernaagaard/skills.git
```

To install one group, select it by name pattern:

```bash
npx skills add https://github.com/bjoernaagaard/skills.git --skill 'go-*'
npx skills add https://github.com/bjoernaagaard/skills.git --skill 'swift-*'
```

To install globally for Antigravity:

```bash
npx skills add https://github.com/bjoernaagaard/skills.git --global --agent antigravity --skill '*' --yes
```

[MIT license](LICENSE)
