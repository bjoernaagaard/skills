---
name: issue-tree
description: Break down a problem in chat before work starts, such as the risks of a planned change and the open questions to settle first, why a metric changed, or which option to pick. Use a numbered MECE tree with gaps, overlaps and blockers. Not for multi-session tracker roadmaps or tracing a specific code/command failure (root-cause).
---

# Issue trees

The tree shows the reader what was considered, so they can spot what is missing
and answer by number. Give the tree first and keep prose around it short.

## Build the tree

1. **Root.** Write one question or goal and what is in scope. Put the terms
   behind a rough request in plain words.
2. **Split basis.** Before the branches, name in one line the rule that divides
   them, such as the stages of a workflow, the components of a system, or the
   factors in a formula. The reader can spot missing branches only when they
   see the split rule.
3. **Leaves.** Tag each one `fact`, `inferred`, `unknown` or `ruled out`, and
   mark those that block the work or need the user's answer. `fact` means you
   read or ran the evidence. In a "why" tree, a change that happened can be a
   fact while its effect is still inferred, so tag the two separately.
4. **Audit.** Name one **Gap** and one **Overlap** you checked for, and any
   **Link** where branches affect each other. Say so when a check found
   nothing. A gap you find becomes a leaf.
5. **Next.** End with the check that could rule out the most, or with the
   decision the user has to make and your pick, so that "yes" is enough.

Group finer points under their branch when the tree gets too long to scan.

## Show the tree

Use a fenced text block. This example shows the shape, with made-up content:

```text
Root (why): Why did weekly signups fall 18% after the pricing page redesign?
Scope: web signups, the two weeks before and after the release
Split basis: the count is wrong, or a factor fell
             (signups = visitors × share who start the form × share who finish it)

|-- [1] The count is wrong
|   `-- [1.1] The redesign dropped the tracking tag       (unknown, check first)
|-- [2] Fewer visitors reached the page
|   `-- [2.1] A paid campaign ended the same week         (unknown, needs ad spend)
|-- [3] Fewer visitors start the form
|   `-- [3.1] The button moved below the first screen     (fact; effect inferred)
`-- [4] Fewer visitors finish the form
    `-- [4.1] The new form asks for a card number         (fact; effect inferred)

Audit
- Gap: the formula assumes the count is right, so I added [1].
- Overlap: none between [3] and [4], because each visitor is counted at one step.
- Link: [3.1] and [4.1] shipped together, so a rollback cannot tell them apart.

Next: compare signups in the database with the tracked count. If they match,
compare visitors, form starts and form finishes to find the factor that fell.
```

## Use the tree afterwards

- Keep each number on the same leaf in later replies, because the user refers
  to leaves by number. Give new leaves new numbers.
- When you carry out the work, report status against each leaf and say why if
  you drop one.
- Keep the tree in the last message of the turn. When a later reply in the same
  turn replaces your answer, carry the tree into it, because the reader sees
  only the last message.
