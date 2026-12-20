---
name: issue-tree
description: Break down a problem in chat before work starts, such as the risks of a planned change and the open questions to settle first, why a metric changed, or which option to pick. Use a numbered MECE tree with gaps, overlaps and blockers. Not for multi-session tracker roadmaps or tracing a specific code/command failure (root-cause).
---

# Issue trees

An issue tree breaks one open question, multi-part goal, or option space into
mutually exclusive, collectively exhaustive branches. Use it to **surface
potential issues, unknowns, and needed clarifications proactively** before work
starts, and to create a **numbered accountability checklist** so no branch is
silently skipped during execution. Prose that jumps to a few likely answers
hides blind spots, which is why the tree comes first and the prose stays short.

Skip the in-chat checklist for multi-session roadmaps that belong on an issue tracker.

## Build the tree

1. **Root.** Write one clear question or goal, state what is in scope, and name the domain terms behind a rough request in plain words.
2. **Split basis.** Before the branches, name in one line the rule that divides
   them, such as the stages of a workflow, the components of a system, the
   factors in a formula, or the independent workstreams of a goal. The reader
   can spot missing branches only when they see the split rule.
3. **Evidence and risk tags.** Mark each leaf as `fact`, `inferred`, or
   `unknown`, and flag leaves that need a user clarification or carry a blocker
   risk. In a repository, `fact` means something you directly read or ran.
4. **Audit.** Right after the tree, name at least one **Gap** you checked for
   and one **Overlap** you checked for, plus any **Link** where branches affect
   each other.
5. **Accountability and scannability.** When executing from an issue tree, treat the numbered
   leaves (`[1.1]`, `[1.2]`) as the live checklist: report status against each
   leaf and never drop a branch without stating why. Keep embedded planning trees
   scannable: group finer leaves under their branch instead of listing them all.

## Show the tree

Give the tree as a fenced text block with numbered branches, then the audit,
then the next check or decision. Put the reasoning in the leaves and leave out
paragraphs that repeat them. This example shows the shape, with made-up
content:

```text
Root (why): Why did weekly signups fall 18% after the pricing page redesign?
Split basis: signups = visitors × share who start the form × share who finish it

|-- [1] Fewer visitors reached the page
|   |-- [1.1] A paid campaign ended the same week        (unknown — check ad spend)
|   `-- [1.2] The redesign changed the address of the page (inferred)
|-- [2] Fewer visitors start the form
|   `-- [2.1] The button moved below the first screen     (fact)
`-- [3] Fewer visitors finish the form
    `-- [3.1] The new form asks for a card number         (fact — clarify if required)

Audit
- Gap: tracking could have broken in the redesign, so the fall may not be real. Added as a check.
- Overlap: none found between [2] and [3], because each visitor is counted at one step.
- Link: [1.2] and [2.1] come from the same release, so one rollback tests both.

Next: compare visitors, form starts, and form finishes for the two weeks, and clarify [3.1].
```

Keep the tree in the last message of the turn. When a later reply in the same
turn replaces your answer, carry the tree into it, because the reader sees
only the last message.
