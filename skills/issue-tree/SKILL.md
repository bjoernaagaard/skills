---
name: issue-tree
description: Break down a problem in chat before work starts (change risks, open questions, why a metric changed, which option to pick) as a numbered MECE tree. Not for multi-session roadmaps or code and command failures (root-cause).
---

# Issue trees

Give the tree first so the reader can spot omissions and answer by number. State the question, its scope and what divides the branches. Choose a split that covers the question without counting the same thing twice. Where several factors can change together, distinguish their contributions rather than treating them as competing explanations.

Number the branches and leaves hierarchically so the reader can refer back to them. When evidence changes, update the status of the original item. Retire its number if you drop it. Give new items fresh numbers.

For a change in a metric, distinguish a change in what happened from a change in how it was counted. A release date can be verified while its effect remains a hypothesis. Make clear what you verified, inferred, ruled out or still don't know. Flag blockers and decisions only the user can make.

Check for gaps, overlaps and dependencies. Add missing branches to the tree and explain interactions that affect the decision or what a test can prove. End with the check that would rule out the most, or the decision the reader faces and your recommendation.

When carrying out the work, report progress by number and explain any dropped item. If another message replaces the answer in the same turn, include the current tree there because the reader may see only that message.
