# OpenSpec Workflow for Ambient

An Ambient workflow implementing the [OPSX spec-driven development methodology](https://github.com/Fission-AI/OpenSpec). Manage structured specifications, change proposals, and implementation artifacts through a fluid, artifact-based workflow.

## Overview

OpenSpec organizes development around **specifications** (the source of truth) and **change proposals** (isolated units of work). Every code change is backed by a proposal, delta specs, a design doc, and a task list — created and managed through slash commands.

## Workflow Paths

**Quick Path** (recommended when requirements are clear):
```
/opsx.propose  →  /opsx.apply  →  /opsx.archive
```

**Expanded Workflow** (for exploration and incremental artifact creation):
```
/opsx.explore  →  /opsx.new  →  /opsx.continue (or /opsx.ff)  →  /opsx.apply  →  /opsx.verify  →  /opsx.archive
```

## Slash Commands

| Command | Description |
|---------|-------------|
| `/opsx.explore` | Think through ideas without committing to a change |
| `/opsx.propose` | Create a change with all planning artifacts in one step |
| `/opsx.new` | Scaffold a new change directory (metadata only) |
| `/opsx.continue` | Create the next artifact based on the dependency graph |
| `/opsx.ff` | Fast-forward: create all remaining artifacts at once |
| `/opsx.apply` | Implement tasks from a change's tasks.md |
| `/opsx.verify` | Validate implementation matches artifacts |
| `/opsx.sync` | Merge delta specs into canonical specs without archiving |
| `/opsx.archive` | Finalize, sync specs, and archive a completed change |

## Directory Structure

The workflow creates and manages an `openspec/` directory in your repo:

```
openspec/
├── config.yaml              ← Project context and rules
├── specs/                   ← Canonical specs (source of truth)
│   └── <domain>/
│       └── spec.md
└── changes/                 ← Active change proposals
    ├── <change-name>/
    │   ├── .openspec.yaml   ← Change metadata
    │   ├── proposal.md      ← Intent and scope
    │   ├── specs/           ← Delta specs
    │   │   └── <domain>/
    │   │       └── spec.md  ← ADDED/MODIFIED/REMOVED markers
    │   ├── design.md        ← Technical approach
    │   └── tasks.md         ← Implementation checklist
    └── archive/             ← Completed changes
        └── YYYY-MM-DD-<change-name>/
```

## Artifact Dependency Graph

```
proposal.md
    ↓           ↓
specs/      design.md
    ↓           ↓
        tasks.md
```

## Deploying to Ambient Workflows Repo

This workflow is structured to be added to the `ambient-code/workflows` repo. The `commands/` directory must be renamed to `.claude/commands/` before deploying:

```bash
cp -r commands .claude/commands
# Then commit to ambient-code/workflows at workflows/openspec/
```

The final structure in the workflows repo:
```
workflows/openspec/
├── .ambient/ambient.json
├── .claude/commands/
│   ├── opsx.explore.md
│   ├── opsx.propose.md
│   ├── opsx.new.md
│   ├── opsx.continue.md
│   ├── opsx.ff.md
│   ├── opsx.apply.md
│   ├── opsx.verify.md
│   ├── opsx.sync.md
│   └── opsx.archive.md
├── CLAUDE.md
└── README.md
```

## Credits

Based on the [OpenSpec OPSX workflow](https://github.com/Fission-AI/OpenSpec) by Fission-AI.
