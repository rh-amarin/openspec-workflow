---
description: Create the next artifact for a change based on the dependency graph. Creates one artifact at a time and shows what becomes available next.
displayName: Continue
icon: ▶️
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name. If omitted, infer from context or prompt the user to specify.

## Purpose

`/opsx.continue` advances a change by creating the **single next artifact** that is ready based on the dependency graph. It is used iteratively — run it repeatedly to build up a change incrementally.

**Dependency order:**
1. `proposal.md` — always first (no dependencies)
2. `specs/` and `design.md` — both become ready once proposal exists (create either one)
3. `tasks.md` — becomes ready once both specs AND design exist

## Steps

### 1. Resolve the Change Name

If an argument is provided, use it. Otherwise:
- Glob `openspec/changes/*/` (excluding archive/) to list active changes
- If exactly one active change exists, use it and confirm with the user
- If multiple exist, list them and ask the user to specify

### 2. Assess Artifact State

Check which files exist in `openspec/changes/<change-name>/`:

| Artifact | Exists? | Status |
|----------|---------|--------|
| `proposal.md` | yes/no | DONE / READY |
| `specs/<domain>/spec.md` | yes/no | DONE / READY (if proposal exists) / BLOCKED |
| `design.md` | yes/no | DONE / READY (if proposal exists) / BLOCKED |
| `tasks.md` | yes/no | DONE / READY (if specs + design exist) / BLOCKED |

### 3. Identify the First Ready Artifact

Select the first artifact in dependency order that is **READY** (dependencies satisfied but file doesn't exist yet).

If all artifacts are **DONE**, report:
```
✅ All artifacts complete for <change-name>.
Next step: /opsx.apply <change-name>
```

If no artifacts are READY (some are BLOCKED), report the blocking situation.

### 4. Read Dependencies for Context

Before creating the artifact, read all dependency files:
- For `proposal.md`: read `openspec/config.yaml` (project context) if it exists
- For `specs/` or `design.md`: read `proposal.md`
- For `tasks.md`: read `proposal.md`, all files in `specs/`, and `design.md`

### 5. Create the Artifact

Follow the same templates as defined in `/opsx.propose`:

**If creating `proposal.md`:** Use the proposal template. Inform the user before generating and let them know they can redirect if the interpretation is off.

**If creating specs:** Determine relevant domain(s). Check if canonical specs exist at `openspec/specs/<domain>/spec.md` and read them. Write delta specs with ADDED/MODIFIED/REMOVED markers.

**If creating `design.md`:** Write technical approach grounded in the proposal.

**If creating `tasks.md`:** Derive concrete, ordered implementation tasks from all prior artifacts.

### 6. Show New State and Unlocked Artifacts

After creating the artifact, display updated status:

```
✅ Created: <artifact-path>

Updated Artifact Status:
  ✅ DONE     → proposal.md
  ✅ DONE     → specs/<domain>/spec.md   ← just created
  ✅ READY    → design.md
  ⏸ BLOCKED  → tasks.md                 (needs design.md)

Next step: /opsx.continue <change-name>
```
