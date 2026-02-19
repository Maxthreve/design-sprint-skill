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

## Model & Effort Recommendations

Different phases benefit from different model and effort configurations. These are recommendations, not requirements.

| Phase | Recommended Model | Effort | Rationale |
|-------|-------------------|--------|-----------|
| 1. Stakeholders | Sonnet 4.6 | `medium` | Conversational discovery, low reasoning demand |
| 2. User Stories | Sonnet 4.6 | `medium` | Structured generation from clear inputs |
| 3. Journeys | Sonnet 4.6 | `medium` | Pattern matching and grouping |
| 4. Sketch Options | Sonnet 4.6 teammates | `high` | Creative ideation benefits from deeper thinking |
| 5. Debate & Decide | Opus 4.6 lead, Sonnet 4.6 teammates | `high`/`medium` | Deep reasoning for synthesis; critique at lower cost |
| 6. Prototype | Opus 4.6 | `high` | Code generation requires careful planning |
| 7. Validate | Opus 4.6 lead, Sonnet 4.6 reviewers | `high`/`medium` | Critical analysis for lead; focused review for teammates |
| 8. Summary | Sonnet 4.6 | `medium` | Compilation and formatting task |

**Cost optimization:** Phases 1-3 and 8 use Sonnet 4.6 at `medium` effort (lowest cost). Phases 4-7 use Opus 4.6 where deep reasoning matters and Sonnet 4.6 for supporting agents. This balances quality against token spend.

## Agent Teams

Phases 4, 5, and 7 support **Agent Teams** for higher-quality multi-agent work. Agent Teams require `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` to be enabled.

| Phase | Agent Teams Usage | Benefit |
|-------|-------------------|---------|
| 4. Sketch Options | Each teammate sketches with a different creative constraint | Genuinely divergent designs from independent contexts |
| 5. Debate & Decide | Stakeholder + expert teammates debate directly | Real cross-agent dialogue vs simulated rounds |
| 7. Validate | Reviewers share and build on each other's findings | Cross-pollinated validation catches more issues |

When Agent Teams are unavailable, each phase falls back to subagents or single-agent mode. See individual phase skills for details.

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
│   └── journey-schema.json
└── cookbook/                # Workflow guides
    └── install_workflow.md
```
