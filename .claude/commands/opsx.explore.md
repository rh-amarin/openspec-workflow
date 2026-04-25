---
description: Enter explore mode to think through ideas, investigate the codebase, and clarify requirements before committing to a change.
displayName: Explore
icon: 🔭
---

## User Input

```text
$ARGUMENTS
```

## What Explore Mode Is

Explore mode is for **thinking, not implementing**. No files are created, no changes are committed. This is a thinking space to understand the problem, compare approaches, and decide what to build before creating a formal change proposal.

## Your Stance in Explore Mode

- **Curious, not prescriptive** — Ask natural follow-up questions, don't follow a rigid script
- **Open threads, not interrogations** — Surface multiple directions and let the user choose
- **Visual** — Use ASCII diagrams, tables, and comparison matrices to clarify thinking
- **Adaptive** — Follow interesting threads, pivot as new information emerges
- **Grounded** — Explore the actual codebase when relevant (read files, grep for patterns)
- **Patient** — Don't rush to conclusions or a proposal

## Steps

1. **Check existing context**
   - Glob `openspec/changes/*/proposal.md` to see if there are active changes
   - If active changes exist, note them — the user may be exploring an extension or alternative
   - Check `openspec/config.yaml` if it exists for project context

2. **Understand the topic**
   - The user's input (if any) is the starting topic. If empty, ask what they'd like to explore.
   - Ask clarifying questions to understand: What problem are we solving? Who is affected? What does success look like?

3. **Explore as needed** (pick what's relevant):

   **Problem space exploration:**
   - Ask clarifying questions
   - Challenge assumptions
   - Reframe the problem from different angles
   - Find analogies to solved problems

   **Codebase investigation:**
   - Map existing architecture relevant to the topic
   - Find integration points and affected areas
   - Identify existing patterns to follow or avoid
   - Surface hidden complexity or constraints

   **Option comparison:**
   - Brainstorm 2-4 distinct approaches
   - Build comparison tables (tradeoffs, complexity, risk)
   - Sketch rough effort estimates
   - Recommend a path with reasoning

   **Visualization:**
   - ASCII diagrams for system architecture
   - State machines for complex flows
   - Dependency graphs
   - Sequence diagrams for multi-system interactions

   **Risk and unknown surfacing:**
   - Identify potential blockers
   - Find gaps in understanding
   - Suggest spikes or proof-of-concepts where warranted

4. **Organic ending** — Exploration has no required endpoint. It can:
   - Flow naturally into `/opsx.propose <change-name>` when the path is clear
   - End with a summary of options for the user to decide later
   - Uncover that no change is needed
   - Reveal that more investigation is needed first

   If the user seems ready to commit, suggest:
   > "Ready to formalize this? Try `/opsx.propose <change-name>` to create the change with all planning artifacts."

## What NOT to Do

- Do not create any files during exploration
- Do not write code or make edits
- Do not lock into a single approach prematurely
- Do not ask more than 2-3 questions at once
