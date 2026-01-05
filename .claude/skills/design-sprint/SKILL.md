---
name: design-sprint
description: Use when starting new feature work before writing implementation code - orchestrates a condensed Google Ventures design sprint through 7 phases to surface requirements via visual design before building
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

## Directory Structure

All artifacts saved to `docs/design-sprint/` in the project:

```
docs/design-sprint/
├── stakeholders.json
├── user-stories.json
├── journeys.json
├── decisions.json
├── validation.json
├── sketches/
└── debates/
```

## Starting a Sprint

1. Check current state: which artifacts exist?
2. Load the appropriate phase skill based on what's missing
3. Complete phase, save artifact
4. Proceed to next phase

## Phase Detection

```
No stakeholders.json     → Phase 1: define-stakeholders
No user-stories.json     → Phase 2: write-user-stories
No journeys.json         → Phase 3: group-journeys
No sketches/             → Phase 4: sketch-options
No decisions.json        → Phase 5: debate-and-decide
No prototype/            → Phase 6: generate-prototype
No validation.json       → Phase 7: validate-prototype
validation.validated=true → Sprint complete, ready for implementation
```

## After Sprint Completion

1. Delete `prototype/` directory (throwaway)
2. Use artifacts as input for `superpowers:writing-plans`
3. Stakeholders → test personas
4. User stories → acceptance criteria
5. Decisions → architectural rationale

## Cookbook

Based on what the user says, read and execute the appropriate workflow:

| User says... | Execute workflow |
|--------------|------------------|
| "install design sprint" | `cookbook/install_workflow.md` |
| "install the skill" | `cookbook/install_workflow.md` |

## Skill Structure

```
.claude/skills/design-sprint/
├── SKILL.md                 # This file (orchestrator)
├── phases/                  # 7 phase skills
│   ├── define-stakeholders.md
│   ├── write-user-stories.md
│   ├── group-journeys.md
│   ├── sketch-options.md
│   ├── debate-and-decide.md
│   ├── generate-prototype.md
│   └── validate-prototype.md
├── templates/               # JSON schemas
│   ├── stakeholder-schema.json
│   ├── user-story-schema.json
│   └── journey-schema.json
└── cookbook/                # Workflow guides
    └── install_workflow.md
```
