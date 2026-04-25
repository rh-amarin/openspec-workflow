---
description: Validate that the implementation matches the change artifacts — checks tasks, requirements, and design decisions.
displayName: Verify
icon: ✅
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name. If omitted, infer from context or prompt the user.

## Purpose

`/opsx.verify` is an optional but recommended step before archiving. It validates three things:
1. All tasks in `tasks.md` are checked off
2. Requirements in delta specs have corresponding code
3. Design decisions from `design.md` are reflected in the implementation

## Steps

### 1. Resolve the Change Name

Use the argument, infer from single active change, or ask the user.

### 2. Read All Artifacts

Read in full:
- `openspec/changes/<change-name>/proposal.md`
- `openspec/changes/<change-name>/specs/*/spec.md` (all delta specs)
- `openspec/changes/<change-name>/design.md`
- `openspec/changes/<change-name>/tasks.md`

### 3. Check Task Completion

Scan `tasks.md` for any remaining `- [ ]` items.

**If any unchecked tasks exist:**
```
⚠️ Incomplete tasks found:
  - [ ] <task 1>
  - [ ] <task 2>

Resolve with: /opsx.apply <change-name>
```

**If all tasks are checked:** proceed to requirement validation.

### 4. Validate Requirements Coverage

For each requirement in the ADDED and MODIFIED sections of delta specs:
- Use Grep to search the codebase for evidence of implementation
- Assess whether the requirement is satisfied by the code

Report findings:
```
📋 Requirements Coverage:

✅ ADDED: <requirement> — found in <file:line>
✅ MODIFIED: <requirement> — updated in <file:line>
⚠️ ADDED: <requirement> — no clear implementation found
```

### 5. Validate Design Decisions

For each key decision in `design.md`:
- Verify the chosen approach is reflected in the implementation
- Flag if an alternative approach appears to have been used instead

### 6. Report Validation Results

**If all checks pass:**
```
✅ Verification passed for <change-name>

  ✅ All <N> tasks complete
  ✅ All requirements covered
  ✅ Design decisions followed

Next step: /opsx.archive <change-name>
```

**If issues found:**
```
⚠️ Verification found issues for <change-name>:

Tasks:
  - [ ] <incomplete task>

Requirements:
  ⚠️ <requirement> — may not be fully implemented

Recommended: address the above before archiving.
Or proceed anyway: /opsx.archive <change-name>
```
