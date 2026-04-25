---
description: Scaffold a new change directory with metadata only. Use with /opsx.continue or /opsx.ff to build artifacts incrementally.
displayName: New Change
icon: 🆕
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name (kebab-case) or description.

## Purpose

`/opsx.new` is the **expanded workflow** entry point. It creates the change directory scaffold and metadata file only, then waits for you to build artifacts one-at-a-time with `/opsx.continue` or all at once with `/opsx.ff`.

Use this when you want to inspect and refine each artifact before moving to the next.

## Steps

### 1. Determine the Change Name

Same rules as `/opsx.propose`:
- Use the argument directly if it's already kebab-case
- Derive a short kebab-case name from a description
- If no argument: ask the user

### 2. Check for Conflicts

Glob `openspec/changes/*/` to verify no change with this name already exists.

### 3. Initialize the OpenSpec Directory (if needed)

If `openspec/` does not exist, create:
- `openspec/` 
- `openspec/specs/`
- `openspec/changes/`
- `openspec/config.yaml` with placeholder content

### 4. Create the Scaffold

Create `openspec/changes/<change-name>/` and write `.openspec.yaml`:

```yaml
id: <change-name>
name: <Human-readable name>
status: in-progress
schema: spec-driven
created: <YYYY-MM-DD>
```

### 5. Show Artifact Status and Next Step

Display the current artifact state:

```
📁 openspec/changes/<change-name>/ created

Artifact Status:
  ✅ READY    → proposal.md       (no dependencies)
  ⏸ BLOCKED  → specs/            (needs proposal)
  ⏸ BLOCKED  → design.md         (needs proposal)
  ⏸ BLOCKED  → tasks.md          (needs specs + design)

Next step: /opsx.continue <change-name>
  (or /opsx.ff <change-name> to generate all artifacts at once)
```
