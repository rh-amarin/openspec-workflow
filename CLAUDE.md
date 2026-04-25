# OpenSpec Workflow Guidelines

## What This Workflow Does

This workflow implements the OPSX spec-driven development methodology. It helps teams collaborate through structured specifications, change proposals, and implementation artifacts — all organized in a predictable `openspec/` directory.

## Directory Structure (Created On First Use)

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
    │   ├── specs/           ← Delta specs (ADDED/MODIFIED/REMOVED)
    │   ├── design.md        ← Technical approach
    │   └── tasks.md         ← Implementation checklist
    └── archive/             ← Completed changes (date-prefixed)
        └── YYYY-MM-DD-<change-name>/
```

## Slash Commands

| Command | Purpose | Quick Path |
|---------|---------|-----------|
| `/opsx.explore` | Think through ideas, no files created | Optional |
| `/opsx.propose` | Create change + all artifacts at once | Step 1 |
| `/opsx.new` | Scaffold change directory only | Alt Step 1 |
| `/opsx.continue` | Create next artifact (one at a time) | Alt Step 2 |
| `/opsx.ff` | Create all remaining artifacts at once | Alt Step 2 |
| `/opsx.apply` | Implement tasks from tasks.md | Step 2 |
| `/opsx.verify` | Validate implementation against artifacts | Optional |
| `/opsx.sync` | Merge delta specs without archiving | Optional |
| `/opsx.archive` | Finalize and archive a completed change | Step 3 |

## Key Principles

- **Never implement during explore** — exploration is for thinking, not coding
- **One artifact at a time** in expanded mode — respect the dependency graph
- **Minimal, focused changes** during apply — stay within task scope
- **Pause on ambiguity** — don't guess when a task is unclear; surface it to the user
- **Specs are the source of truth** — always read specs before implementing

## Artifact Dependency Graph

```
proposal.md
    ↓
specs/ + design.md (parallel, both depend on proposal)
    ↓
tasks.md (depends on both specs and design)
```
