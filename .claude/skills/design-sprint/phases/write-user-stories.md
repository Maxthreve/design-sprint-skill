# Phase 2: Write User Stories

## Trigger

`stakeholders.json` exists, no `docs/design-sprint/user-stories.json` exists.

## Process

For each PRIMARY stakeholder, explore their goals and derive user stories.

## Discovery Flow

For each primary stakeholder:

1. Read their `primaryGoal` and `painPoints` from stakeholders.json
2. Ask: "What specific actions would [stakeholder] take to achieve [goal]?"
3. Ask: "What information do they need at each step?"
4. Ask: "What could go wrong? What edge cases exist?"

## Story Format

Classic format:

```
As a [stakeholder name],
I want [specific action],
so that [measurable benefit].
```

## Acceptance Criteria Guidelines

Each story needs 1-5 testable criteria:

- **Good:** "Alert appears when stock falls below threshold"
- **Bad:** "System handles low stock" (not testable)

## Output Format

Save to `docs/design-sprint/user-stories.json`:

```json
{
  "stories": [
    {
      "id": "US-001",
      "stakeholder": "stakeholder-id",
      "story": "As a [stakeholder], I want [action], so that [benefit]",
      "acceptanceCriteria": [
        "Specific testable condition 1",
        "Specific testable condition 2"
      ]
    }
  ]
}
```

## ID Convention

- Format: `US-XXX` (US-001, US-002, etc.)
- Sequential within project
- Never reuse IDs

## Completion Criteria

- At least 3 user stories per primary stakeholder
- Each story has: id, stakeholder, story (classic format), acceptanceCriteria (1+)
- File saved and valid JSON

## Next Phase

Proceed to Phase 3: Group Journeys (`phases/group-journeys.md`)
