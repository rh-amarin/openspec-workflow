---
description: Merge delta specs from a change into the canonical openspec/specs/ directory without archiving the change.
displayName: Sync Specs
icon: 🔄
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name. If omitted, infer from context or prompt the user.

## Purpose

`/opsx.sync` merges the delta specs from a change into the canonical `openspec/specs/` directory. Unlike `/opsx.archive`, it does **not** move the change to the archive — the change remains active. Use this to keep canonical specs up-to-date mid-implementation.

## Delta Merge Rules

- **ADDED Requirements**: Append to the canonical spec under an `## Added` or relevant domain section
- **MODIFIED Requirements**: Find and update the matching requirement in the canonical spec
- **REMOVED Requirements**: Find and remove the matching requirement from the canonical spec

## Steps

### 1. Resolve the Change Name

Use the argument, infer from single active change, or ask the user.

### 2. Read Delta Specs

Glob `openspec/changes/<change-name>/specs/**/*.md` and read each delta spec.

Parse ADDED, MODIFIED, and REMOVED sections from each file.

### 3. Apply Deltas to Canonical Specs

For each delta spec at `openspec/changes/<change-name>/specs/<domain>/spec.md`:

**Find or create the canonical spec** at `openspec/specs/<domain>/spec.md`.

If the canonical spec **does not exist**: create it with a standard header, then append all ADDED requirements.

If the canonical spec **exists**: apply each delta type:

- **ADDED**: Append the new requirements to the appropriate section (or create a new section)
- **MODIFIED**: Find the old requirement text and update it in-place
- **REMOVED**: Find and delete the matching requirement line

### 4. Report Changes

```
🔄 Specs synced for <change-name>:

  openspec/specs/<domain>/spec.md
    + Added <N> requirements
    ~ Modified <M> requirements
    - Removed <K> requirements

Change <change-name> remains active.
To finalize and archive: /opsx.archive <change-name>
```
