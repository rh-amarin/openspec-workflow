---
description: Implement the tasks in a change's tasks.md, marking each complete as you go.
displayName: Apply
icon: 🔨
---

## User Input

```text
$ARGUMENTS
```

The argument is a change name. If omitted, infer from context or prompt the user.

## Purpose

`/opsx.apply` implements the pending tasks in `tasks.md` for a change. It reads all context files, works through tasks one at a time, and marks each `[x]` when complete. It pauses when a task is unclear, reveals a design issue, or encounters an error.

## Steps

### 1. Resolve the Change Name

- Use the argument if provided
- Glob `openspec/changes/*/` (excluding archive/) to find active changes
- If exactly one active change exists, use it (confirm with user)
- If multiple exist, list them and ask the user to specify

### 2. Verify Artifacts Are Ready

Check that all required artifacts exist:
- `openspec/changes/<change-name>/proposal.md`
- `openspec/changes/<change-name>/tasks.md`

If `tasks.md` is missing: suggest running `/opsx.ff <change-name>` or `/opsx.continue <change-name>` first.

If `tasks.md` exists but `design.md` or `specs/` are missing: warn the user but offer to proceed with what's available.

### 3. Read All Context Files

Read these files to build full implementation context:
1. `openspec/changes/<change-name>/proposal.md` — understand intent and scope
2. `openspec/changes/<change-name>/specs/*/spec.md` — understand requirements
3. `openspec/changes/<change-name>/design.md` — understand technical approach
4. `openspec/changes/<change-name>/tasks.md` — get the task list

Also read canonical specs if they exist:
- `openspec/specs/*/spec.md` — understand existing system behavior to maintain

### 4. Show Current Progress

Before starting implementation, display:

```
📋 Change: <change-name>
📊 Progress: <X>/<N> tasks complete

⏳ Pending tasks:
  - <task 1>
  - <task 2>
  ...

✅ Completed tasks:
  - <completed task>
  ...
```

If all tasks are already `[x]`: report completion and suggest `/opsx.archive <change-name>`.

### 5. Implement Tasks

For each pending task (in order from `tasks.md`):

1. **Show the current task:** `🔨 Working on: <task description>`

2. **Make the implementation change:**
   - Keep changes minimal and focused — only what the task requires
   - Follow patterns established in `design.md`
   - Respect existing code conventions in the codebase
   - Do not expand scope beyond the current task

3. **Mark complete** by editing `tasks.md` and changing `- [ ] <task>` to `- [x] <task>`

4. **Update progress count** in the `## Progress` section of `tasks.md`

5. **Pause if any of the following occur:**
   - The task is ambiguous and multiple interpretations exist
   - Implementation reveals an issue with the design or specs
   - An error occurs that requires user input to resolve
   - The user sends an interrupting message
   
   When pausing, clearly explain WHY and what information or decision is needed to continue.

### 6. Session Summary

After completing the implementation pass (either all done or paused):

```
📊 Session Summary for <change-name>:

Completed this session:
  ✅ <task completed 1>
  ✅ <task completed 2>

Overall progress: <X>/<N> tasks complete
```

If all tasks are done:
```
🎉 All tasks complete!
Next step: /opsx.verify <change-name>  (optional validation)
      or: /opsx.archive <change-name>  (to finalize)
```

If paused:
```
⏸ Paused: <reason for pausing>
<specific question or decision needed>
Resume with: /opsx.apply <change-name>
```
