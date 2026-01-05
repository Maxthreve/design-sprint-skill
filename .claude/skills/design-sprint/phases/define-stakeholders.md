# Phase 1: Define Stakeholders

## Trigger

Sprint started, no `docs/design-sprint/stakeholders.json` exists.

## Process

Discover stakeholders through conversation, then populate structured artifact.

**Do NOT ask user to fill out a template.** Ask open questions, listen, then synthesize.

## Discovery Questions

Ask ONE question at a time. Wait for answer before next question.

1. "Who will use this product/feature directly?"
2. "Who pays for it? (Same person or different?)"
3. "Who else is affected by this product existing?"
4. "For [each person mentioned]: What's their main goal? What frustrates them today?"

## Impact Scoring

For each stakeholder, determine:

| Question | If Yes |
|----------|--------|
| Do they pay? | +1 priority signal |
| Will they use it daily? | +1 priority signal |
| Are they blocked without it? | +1 priority signal |

**2-3 signals = primary stakeholder**
**0-1 signals = secondary stakeholder**

## Output Format

Save to `docs/design-sprint/stakeholders.json`:

```json
{
  "stakeholders": [
    {
      "id": "kebab-case-id",
      "name": "Human Readable Name",
      "role": "What they do",
      "primaryGoal": "Main outcome they want",
      "painPoints": ["Current frustration 1", "Current frustration 2"],
      "priority": "primary",
      "impactScore": {
        "pays": true,
        "usesDaily": true,
        "blockedWithout": true
      }
    }
  ]
}
```

## Completion Criteria

- At least one primary stakeholder identified
- Each stakeholder has: id, name, role, primaryGoal, painPoints (1+), priority, impactScore
- File saved and valid JSON

## Next Phase

Proceed to Phase 2: Write User Stories (`phases/write-user-stories.md`)
