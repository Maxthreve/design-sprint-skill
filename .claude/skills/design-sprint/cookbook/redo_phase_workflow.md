---
description: Redo a specific design sprint phase by removing its artifacts
---

# Redo Phase Workflow

Allow the user to redo a specific phase of the design sprint.

## Instructions

- Use AskUserQuestion to confirm which phase to redo
- Warn about downstream artifact invalidation
- Delete the appropriate artifacts
- Re-run the sprint (which will detect the missing artifact and route to that phase)

## Workflow

### Step 1: Identify Current State

Check which artifacts exist in `docs/design-sprint/`:

```bash
ls docs/design-sprint/ 2>/dev/null
```

### Step 2: Ask Which Phase to Redo

Use AskUserQuestion:

```
Question: "Which phase do you want to redo?"
Options:
- Phase 1: Define Stakeholders (stakeholders.json)
- Phase 2: Write User Stories (user-stories.json)
- Phase 3: Group Journeys (journeys.json)
- Phase 4: Sketch Options (sketches/)
```

(Only show phases whose artifacts exist.)

### Step 3: Warn About Downstream Impact

Explain which downstream artifacts will also be deleted. The artifact chain is:

```
stakeholders.json → user-stories.json → journeys.json → sketches/ → decisions.json + debates/ → prototype/ → validation.json → sprint-summary.md
```

Redoing Phase N requires deleting all artifacts from Phase N onward.

Ask for confirmation before proceeding.

### Step 4: Delete Artifacts

Remove the selected phase's artifact and all downstream artifacts.

Artifact-to-file mapping:

| Phase | Files to delete |
|-------|----------------|
| 1 | `stakeholders.json`, `user-stories.json`, `journeys.json`, `sketches/`, `decisions.json`, `debates/`, `prototype/`, `validation.json`, `sprint-summary.md` |
| 2 | `user-stories.json`, `journeys.json`, `sketches/`, `decisions.json`, `debates/`, `prototype/`, `validation.json`, `sprint-summary.md` |
| 3 | `journeys.json`, `sketches/`, `decisions.json`, `debates/`, `prototype/`, `validation.json`, `sprint-summary.md` |
| 4 | `sketches/`, `decisions.json`, `debates/`, `prototype/`, `validation.json`, `sprint-summary.md` |
| 5 | `decisions.json`, `debates/`, `prototype/`, `validation.json`, `sprint-summary.md` |
| 6 | `prototype/`, `validation.json`, `sprint-summary.md` |
| 7 | `validation.json`, `sprint-summary.md` |
| 8 | `sprint-summary.md` |

All paths relative to `docs/design-sprint/`.

### Step 5: Resume Sprint

Tell the user: "Phase [N] artifacts removed. Run `/design-sprint` to restart from Phase [N]."
