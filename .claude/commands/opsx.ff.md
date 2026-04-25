---
description: Fast-forward a change by creating all remaining planning artifacts at once in dependency order.
displayName: Fast Forward
icon: ⏩
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name. If omitted, infer from context or prompt the user.

## Purpose

`/opsx.ff` (fast-forward) generates **all remaining artifacts** for a change in dependency order in a single pass. Use this when you have a clear picture of what's being built and don't need to review each artifact before generating the next.

This is equivalent to running `/opsx.continue` repeatedly until all artifacts are created.

## Steps

### 1. Resolve the Change Name

Same as `/opsx.continue`: use the argument, infer from single active change, or ask the user.

### 2. Assess Current State

Check which artifacts already exist in `openspec/changes/<change-name>/`:
- `proposal.md`
- `specs/*/spec.md` (any files)
- `design.md`
- `tasks.md`

If all artifacts already exist, report:
```
✅ All artifacts already complete for <change-name>.
Next step: /opsx.apply <change-name>
```

### 3. Read All Available Context

Before generating anything:
- Read `openspec/config.yaml` if it exists
- Read existing artifacts (those already created)
- Read canonical specs at `openspec/specs/` if relevant

### 4. Generate Missing Artifacts in Order

Create each missing artifact in dependency order. For each:
1. Announce what you're creating: `📝 Generating proposal.md...`
2. Create it using the same templates as `/opsx.propose`
3. Use previously generated artifacts as context for subsequent ones

**Generation order:**
1. `proposal.md` (if missing)
2. `specs/<domain>/spec.md` (if missing) — use proposal for context
3. `design.md` (if missing) — use proposal for context  
4. `tasks.md` (if missing) — use proposal + specs + design for context

### 5. Final Summary

```
⏩ Fast-forward complete for <change-name>

Created:
  ✅ proposal.md
  ✅ specs/<domain>/spec.md
  ✅ design.md
  ✅ tasks.md  (<N> tasks)

Next step: /opsx.apply <change-name>
```
