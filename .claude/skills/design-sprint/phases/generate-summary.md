# Phase 8: Generate Sprint Summary

## Trigger

- `validation.json` exists with `validated: true`
- No `sprint-summary.md` exists in `docs/design-sprint/`

## Purpose

Create a consolidated, human-readable summary of all sprint discoveries. This document serves as a quick reference when writing comprehensive specification documents (styleguide.md, architecture.md, app_spec.txt).

## Process

### Step 1: Load All Artifacts

Read all design sprint outputs:
- `stakeholders.json`
- `user-stories.json`
- `journeys.json`
- `decisions.json`
- `validation.json`
- `debates/` directory (for rationale)

### Step 2: Generate Summary Document

Create `docs/design-sprint/sprint-summary.md` with the following structure:

---

# Sprint Summary: [Project Name]

**Sprint completed:** [timestamp]
**Primary stakeholder:** [name from stakeholders.json]

## 1. Users & Stakeholders

### Primary: [Stakeholder Name]
- **Role:** [role]
- **Goal:** [primaryGoal]
- **Pain points:** [painPoints]

### Secondary: [Stakeholder Name]
- **Role:** [role]
- **Goal:** [primaryGoal]

## 2. User Stories

### [Stakeholder Name]
| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-001 | As a [role], I want [action], so that [benefit] | • Criterion 1<br>• Criterion 2 |

## 3. User Journeys

### [Journey Name] (prototyped: yes/no)
**Stakeholder:** [name]
**Stories:** US-001, US-002, US-003

Flow:
1. [Step from journey]
2. [Step from journey]
3. [Step from journey]

## 4. Design Decisions

### [Journey Name]
**Chosen approach:** [sketch name]

**Why this approach:**
[Rationale from decisions.json - preserve the "why" from debates]

**Trade-offs accepted:**
- Pro: [from debate]
- Con: [from debate]

## 5. Edge Cases & Constraints

### Critical Findings
| Finding | Severity | Resolution |
|---------|----------|------------|
| [description] | critical/high/medium/low | [resolution] |

### Acceptance Criteria Results
| Story | Criteria | Result |
|-------|----------|--------|
| US-001 | [criteria] | PASS/PARTIAL/FAIL |

## 6. Artifacts Reference

All detailed artifacts are in `docs/design-sprint/`:
- `stakeholders.json` - full stakeholder profiles with impact scores
- `user-stories.json` - complete story definitions
- `journeys.json` - journey-to-story mappings
- `decisions.json` - chosen approaches with rationale
- `validation.json` - findings and resolutions
- `sketches/` - wireframes and flow diagrams
- `debates/` - full debate transcripts

---

## Completion Criteria

- [ ] `sprint-summary.md` exists in `docs/design-sprint/`
- [ ] All stakeholders listed with goals and pain points
- [ ] All user stories included with acceptance criteria
- [ ] All journeys documented with flow steps
- [ ] Design decisions include rationale (the "why")
- [ ] Edge cases and findings captured
- [ ] Artifact reference section complete

## Next Steps

Sprint complete! Announce to the user:

> **Design sprint complete.** All discoveries are consolidated in `docs/design-sprint/sprint-summary.md`. Use this as a reference when planning implementation — it captures stakeholders, user stories, design decisions, and edge cases discovered during the sprint.

The sprint artifacts in `docs/design-sprint/` provide the discovery foundation for writing implementation specs, defining architecture, and building features.
