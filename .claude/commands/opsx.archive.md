---
description: Finalize a completed change — sync delta specs into canonical specs and move the change to the archive.
displayName: Archive
icon: 📦
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name. If omitted, infer from context or prompt the user.

## Purpose

`/opsx.archive` is the final step in the OPSX workflow. It:
1. Validates the change is complete (all tasks done)
2. Merges delta specs into canonical `openspec/specs/`
3. Moves the change directory to `openspec/changes/archive/YYYY-MM-DD-<change-name>/`

## Steps

### 1. Resolve the Change Name

Use the argument, infer from single active change, or ask the user.

### 2. Validate Completeness

Read `openspec/changes/<change-name>/tasks.md`.

Check for any remaining `- [ ]` items.

**If unchecked tasks exist:**
```
⚠️ Cannot archive — <N> tasks are still pending:
  - [ ] <task 1>
  - [ ] <task 2>

Complete them with: /opsx.apply <change-name>
Or override: /opsx.archive <change-name> --force (marks remaining tasks as skipped)
```

Wait for the user to either complete tasks or explicitly confirm they want to archive with incomplete tasks. If they confirm, proceed — mark remaining tasks as `[~] (skipped)`.

### 3. Sync Delta Specs to Canonical Specs

Follow the same merge logic as `/opsx.sync`:

For each delta spec at `openspec/changes/<change-name>/specs/<domain>/spec.md`:

- Find or create `openspec/specs/<domain>/spec.md`
- Apply ADDED requirements (append)
- Apply MODIFIED requirements (find and update in-place)
- Apply REMOVED requirements (find and delete)

Report each spec file updated.

### 4. Archive the Change

Determine the archive path: `openspec/changes/archive/<YYYY-MM-DD>-<change-name>/`

Where `<YYYY-MM-DD>` is today's date.

Move all files from `openspec/changes/<change-name>/` to the archive path. This includes:
- `.openspec.yaml`
- `proposal.md`
- `specs/`
- `design.md`
- `tasks.md`

Update `.openspec.yaml` in the archived location:
```yaml
status: archived
archived: <YYYY-MM-DD>
```

### 5. Final Report

```
📦 Archived: <change-name>

Specs updated:
  openspec/specs/<domain>/spec.md
    + Added <N> requirements
    ~ Modified <M> requirements

Archived to:
  openspec/changes/archive/<YYYY-MM-DD>-<change-name>/

Active changes remaining: <count>
```

If no active changes remain:
```
🎉 No active changes — project specs are up to date.
Start a new change: /opsx.propose <change-name>
```
