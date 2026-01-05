# Phase 3: Group Journeys

## Trigger

`user-stories.json` exists, no `docs/design-sprint/journeys.json` exists.

## Process

Cluster related user stories into coherent user journeys.

## Grouping Criteria

Stories belong to the same journey if they:

1. Serve the same stakeholder
2. Work toward a common goal
3. Would naturally be done in sequence
4. Share context/data

## Journey Naming

Name describes the end-to-end flow:

- **Good:** "Monitor and Restock Inventory"
- **Bad:** "Inventory" (too vague)
- **Bad:** "US-001, US-002, US-003" (just IDs)

## Prototype Decision

Only PRIMARY stakeholder journeys get prototyped:

```
stakeholder.priority === "primary" → journey.prototyped = true
stakeholder.priority === "secondary" → journey.prototyped = false
```

## Output Format

Save to `docs/design-sprint/journeys.json`:

```json
{
  "journeys": [
    {
      "id": "journey-kebab-case",
      "name": "Human Readable Journey Name",
      "stakeholder": "stakeholder-id",
      "stories": ["US-001", "US-002", "US-003"],
      "prototyped": true
    }
  ]
}
```

Also UPDATE `user-stories.json` to add `journey` field to each story.

## Constraints

- Each story belongs to exactly ONE journey
- No orphan stories (all must be assigned)
- Journey must have at least 1 story

## Completion Criteria

- All stories assigned to journeys
- Each journey has: id, name, stakeholder, stories (1+), prototyped
- user-stories.json updated with journey field
- journeys.json saved and valid JSON

## Next Phase

Proceed to Phase 4: Sketch Options (`phases/sketch-options.md`)
