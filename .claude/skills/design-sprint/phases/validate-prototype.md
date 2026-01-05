# Phase 7: Validate Prototype

## Trigger

`prototype/` directory exists, no `docs/design-sprint/validation.json` exists.

## Process

Validate prototype with human walkthrough and subagent review.

## Validation Steps

### Step 1: Human Walkthrough

Ask human to click through each journey in the prototype.

For each journey, ask:
1. "Does this flow make sense for [stakeholder]?"
2. "Any steps that feel missing or out of order?"
3. "Any confusion about what to do next?"

### Step 2: Acceptance Criteria Check

For each user story in the journey:

```
Story: {story.story}
Acceptance Criteria:
- [ ] {criteria 1} - Does prototype demonstrate this?
- [ ] {criteria 2} - Does prototype demonstrate this?
```

Mark each criterion as PASS/FAIL/PARTIAL.

### Step 3: Edge Case Stress Test

Ask probing questions:

- "What happens when there's no data?"
- "What happens with 1 item? 1000 items?"
- "What happens if the user makes a mistake?"
- "What if the network is slow or fails?"

Record findings for each.

### Step 4: Stakeholder Subagent Review

Re-spawn stakeholder subagents with prototype context:

```
You previously reviewed sketches for this design.
The team chose {chosenSketch} and built a prototype.

Based on the prototype flows described below, evaluate:
1. Does this address your pain points?
2. What friction do you still see?
3. Any concerns about daily usage?

Prototype flows:
{description of what the prototype does}
```

## Findings Categories

- **edge_case:** Discovered edge case not handled
- **usability:** Confusing interaction or flow
- **missing:** Functionality gap
- **bug:** Prototype doesn't match intent

## Severity Levels

- **critical:** Blocks validation, must fix before proceeding
- **high:** Significant issue, should fix
- **medium:** Notable issue, can defer to implementation
- **low:** Minor issue, nice to have

## Output Format

Save to `docs/design-sprint/validation.json`:

```json
{
  "validated": true,
  "timestamp": "2025-12-08T10:30:00Z",
  "journeysValidated": ["journey-id-1", "journey-id-2"],
  "acceptanceCriteriaResults": {
    "US-001": {
      "criteria1": "PASS",
      "criteria2": "PARTIAL"
    }
  },
  "findings": [
    {
      "type": "edge_case",
      "journey": "journey-id",
      "description": "Clear description of the issue",
      "severity": "medium",
      "resolution": "How it will be addressed"
    }
  ],
  "approvedBy": "human"
}
```

## Validation Decision

If critical findings exist:
- `validated: false`
- Return to appropriate phase (sketches, decisions, or prototype)

If no critical findings:
- `validated: true`
- Record medium/low findings for implementation backlog
- Proceed to cleanup

## Post-Validation Cleanup

1. Delete prototype: `rm -rf prototype/`
2. Announce: "Design sprint complete. Artifacts ready for implementation planning."

## Completion Criteria

- All journeys walked through with human
- Acceptance criteria checked
- Edge cases probed
- Stakeholder subagents re-consulted
- Findings recorded with severity
- validation.json saved
- If validated: prototype deleted

## Next Steps

Sprint complete! Use artifacts for implementation:

1. `stakeholders.json` → test personas
2. `user-stories.json` → acceptance criteria
3. `journeys.json` → feature scope
4. `decisions.json` → architectural rationale
5. `validation.json` → edge cases to handle

Use `superpowers:writing-plans` to create implementation plan from these artifacts.
