---
name: design-sprint
description: Use when starting new feature work before writing implementation code - orchestrates a condensed Google Ventures design sprint through 8 phases to surface requirements via visual design before building
---

# Design Sprint

## Overview

Run a condensed Google Ventures design sprint before implementation. Visual design surfaces edge cases and business rules that inform backend architecture.

**Core principle:** Design reveals requirements. The act of designing unearths edge cases early, aligning architecture with business needs.

## When to Use

- Starting a new feature or product
- Requirements feel unclear or incomplete
- Want to validate UX flows before writing backend code
- Need stakeholder alignment on what to build

## When NOT to Use

- Bug fixes with clear scope
- Refactoring existing code
- Adding to well-defined existing features

## Sprint Phases

| Phase | Output | Skill |
|-------|--------|-------|
| 1. Define Stakeholders | `stakeholders.json` | `phases/define-stakeholders.md` |
| 2. Write User Stories | `user-stories.json` | `phases/write-user-stories.md` |
| 3. Group Journeys | `journeys.json` | `phases/group-journeys.md` |
| 4. Sketch Options | `sketches/` | `phases/sketch-options.md` |
| 5. Debate & Decide | `decisions.json` | `phases/debate-and-decide.md` |
| 6. Generate Prototype | `prototype/` | `phases/generate-prototype.md` |
| 7. Validate | `validation.json` | `phases/validate-prototype.md` |
| 8. Generate Summary | `sprint-summary.md` | `phases/generate-summary.md` |

## Directory Structure

All artifacts saved to `docs/design-sprint/` in the project:

```
docs/design-sprint/
├── stakeholders.json
├── user-stories.json
├── journeys.json
├── decisions.json
├── validation.json
├── sprint-summary.md     # Phase 8 output - consolidated reference
├── sketches/
└── debates/
```

## Starting a Sprint

1. Check current state: which artifacts exist?
2. Load the appropriate phase skill based on what's missing
3. Complete phase, save artifact
4. Proceed to next phase

## Phase Detection

All paths relative to `docs/design-sprint/`:

```
No stakeholders.json     → Phase 1: define-stakeholders
No user-stories.json     → Phase 2: write-user-stories
No journeys.json         → Phase 3: group-journeys
No sketches/             → Phase 4: sketch-options
No decisions.json        → Phase 5: debate-and-decide
No prototype/            → Phase 6: generate-prototype
No validation.json       → Phase 7: validate-prototype
validation.validated=true, no sprint-summary.md → Phase 8: generate-summary
sprint-summary.md exists → Sprint complete
```

## After Sprint Completion

Use sprint artifacts to write comprehensive specs:

1. **sprint-summary.md** - consolidated reference for spec writing
2. **Use to inform:**
   - styleguide.md (from design decisions + prototype patterns)
   - architecture.md (from journeys + edge cases)
   - app_spec.txt (from stories + acceptance criteria)
3. **Artifacts available for reference:**
   - stakeholders.json → user personas
   - user-stories.json → feature requirements
   - journeys.json → user flows
   - decisions.json → UX rationale
   - validation.json → edge cases to handle

## Error Recovery

Since state is artifact-based, any phase can be redone by deleting its output artifact and re-running the sprint:

| To redo... | Delete... |
|-----------|-----------|
| Phase 1: Stakeholders | `docs/design-sprint/stakeholders.json` (and all downstream artifacts) |
| Phase 2: User Stories | `docs/design-sprint/user-stories.json` (and all downstream) |
| Phase 3: Journeys | `docs/design-sprint/journeys.json` (and all downstream) |
| Phase 4: Sketches | `docs/design-sprint/sketches/` directory |
| Phase 5: Decisions | `docs/design-sprint/decisions.json` + `docs/design-sprint/debates/` |
| Phase 6: Prototype | `docs/design-sprint/prototype/` directory |
| Phase 7: Validation | `docs/design-sprint/validation.json` |
| Phase 8: Summary | `docs/design-sprint/sprint-summary.md` |

**Important:** Redoing an early phase invalidates all downstream artifacts. Delete them too or they will be stale.

## Cookbook

Based on what the user says, read and execute the appropriate workflow:

| User says... | Execute workflow |
|--------------|------------------|
| "install design sprint" | `cookbook/install_workflow.md` |
| "install the skill" | `cookbook/install_workflow.md` |
| "redo phase", "restart phase" | `cookbook/redo_phase_workflow.md` |

## Skill Structure

```
.claude/skills/design-sprint/
├── SKILL.md                 # This file (orchestrator)
├── phases/                  # 8 phase skills
│   ├── define-stakeholders.md
│   ├── write-user-stories.md
│   ├── group-journeys.md
│   ├── sketch-options.md
│   ├── debate-and-decide.md
│   ├── generate-prototype.md
│   ├── validate-prototype.md
│   └── generate-summary.md
├── templates/               # JSON schemas
│   ├── stakeholder-schema.json
│   ├── user-story-schema.json
│   ├── journey-schema.json
│   ├── decisions-schema.json
│   └── validation-schema.json
└── cookbook/                # Workflow guides
    └── install_workflow.md
```
