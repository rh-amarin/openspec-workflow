---
description: Create a new change with all planning artifacts generated in one step — the quick path for when you know what you want to build.
displayName: Propose
icon: 📋
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name or description (e.g., `add-user-auth` or `"Add user authentication with OAuth2"`).

## Purpose

`/opsx.propose` is the **quick path** entry point. It creates a new change directory and generates all planning artifacts (proposal, specs, design, tasks) in a single pass, ending when the change is ready for `/opsx.apply`.

## Steps

### 1. Determine the Change Name

If the argument is a short kebab-case name (e.g., `add-user-auth`), use it directly.

If it's a description, derive a short kebab-case name:
- Extract the core action and subject
- Use format: `<verb>-<noun>` (e.g., `add-oauth`, `fix-payment-timeout`, `refactor-auth-middleware`)
- Max 4 words, lowercase, hyphens only

If no argument: ask the user for a change name or description before proceeding.

### 2. Check for Conflicts

Glob `openspec/changes/*/` to check if a change with this name already exists. If it does, inform the user and ask if they want to use a different name or continue building on the existing change.

### 3. Initialize the OpenSpec Directory (if needed)

If `openspec/` does not exist at the project root, create it along with `openspec/specs/` and `openspec/changes/`. Then write `openspec/config.yaml`:

```yaml
# OpenSpec project configuration
context: |
  [Brief description of this project — update this with actual project context]
rules: []
```

### 4. Create the Change Scaffold

Create `openspec/changes/<change-name>/` and write `.openspec.yaml`:

```yaml
id: <change-name>
name: <Human-readable name derived from change name>
status: in-progress
schema: spec-driven
created: <YYYY-MM-DD>
```

### 5. Generate `proposal.md`

Read `openspec/config.yaml` for project context if it exists.

Write `openspec/changes/<change-name>/proposal.md`:

```markdown
# Proposal: <Change Name>

## Summary
<1-2 sentences: what this change does and why>

## Problem / Motivation
<What problem does this solve? What's the current pain point or opportunity?>

## Scope
<What is explicitly IN scope for this change>

### Out of Scope
<What is explicitly NOT included — important for preventing scope creep>

## Proposed Solution
<High-level description of the approach without implementation details>

## Success Criteria
- [ ] <Measurable outcome 1>
- [ ] <Measurable outcome 2>

## Assumptions
<Any assumptions made that should be validated>

## Open Questions
<Any unknowns that need resolution before or during implementation>
```

### 6. Generate Delta Specs

Determine the relevant domain(s) from the change description. Create one or more delta spec files at `openspec/changes/<change-name>/specs/<domain>/spec.md`:

```markdown
# Delta Spec: <Domain> — <Change Name>

## ADDED Requirements
- <New requirement 1>
- <New requirement 2>

## MODIFIED Requirements
- <Changed requirement> (was: <old text>)

## REMOVED Requirements
- <none>
```

If the domain's canonical spec already exists at `openspec/specs/<domain>/spec.md`, read it first to understand existing requirements and write accurate deltas.

### 7. Generate `design.md`

Read `proposal.md` to inform the technical approach.

Write `openspec/changes/<change-name>/design.md`:

```markdown
# Design: <Change Name>

## Overview
<Technical summary of the implementation approach>

## Architecture
<How this fits into the existing system — components affected, new components>

## Key Decisions

### Decision 1: <Topic>
**Chosen:** <Option>
**Rationale:** <Why this option>
**Alternatives considered:** <Other options and why rejected>

## Data Model Changes
<Schema changes, new tables/fields, migrations needed — or "None">

## API Changes
<New endpoints, modified contracts, breaking changes — or "None">

## Dependencies
<External libraries, services, or internal modules this depends on>

## Risks and Mitigations
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| <Risk 1> | Low/Med/High | Low/Med/High | <How to mitigate> |
```

### 8. Generate `tasks.md`

Read `proposal.md`, the delta specs, and `design.md` to derive concrete implementation tasks.

Write `openspec/changes/<change-name>/tasks.md`:

```markdown
# Tasks: <Change Name>

## Progress
0 / <N> tasks complete

## Implementation Tasks

### Setup
- [ ] <Setup task 1>
- [ ] <Setup task 2>

### Core Implementation
- [ ] <Core task 1>
- [ ] <Core task 2>
- [ ] <Core task 3>

### Tests
- [ ] <Test task 1>
- [ ] <Test task 2>

### Documentation
- [ ] <Doc task 1>
```

Tasks must be:
- Concrete and actionable (a developer knows exactly what to do)
- Scoped to a single logical unit of work
- Ordered by dependency (blockers first)

### 9. Report Completion

Show a summary:

```
✅ Change created: <change-name>

📁 openspec/changes/<change-name>/
   ├── .openspec.yaml
   ├── proposal.md
   ├── specs/<domain>/spec.md
   ├── design.md
   └── tasks.md  (<N> tasks)

Next step: /opsx.apply <change-name>
```
