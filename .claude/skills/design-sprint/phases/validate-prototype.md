# Phase 7: Validate Prototype

## Trigger

`prototype/` directory exists, no `docs/design-sprint/validation.json` exists.

## Process

Validate prototype with human walkthrough and multi-agent review.

This phase supports **Agent Teams** (preferred) and **Subagents** (fallback) for the automated review portion. The human walkthrough is always required regardless of mode.

---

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

### Step 4: Multi-Agent Review

Re-consult stakeholder and expert agents with prototype context to surface concerns the human walkthrough might miss.

---

## Step 4 Mode A: Agent Teams Review (Preferred)

Agent Teams enable reviewers to cross-pollinate findings — one reviewer's concern can trigger investigation by another, producing more thorough validation than isolated reviews.

### Setup

```
Create an agent team to validate the design sprint prototype.

Spawn these teammates:
- One stakeholder reviewer per stakeholder in stakeholders.json
- An accessibility reviewer
- A technical feasibility reviewer
- An edge case reviewer

Use Sonnet for each teammate.

Each teammate should:
1. Read the prototype source code in prototype/src/
2. Read the debate transcripts in docs/design-sprint/debates/ for context on what was decided
3. Read decisions.json for the chosen approach and rationale
4. Evaluate from their assigned perspective
5. Share findings with other teammates - if one reviewer finds an issue, others should assess its impact from their perspective
6. Report findings with severity ratings (critical/high/medium/low)
```

### Why Agent Teams Improve Validation

| Subagent Review | Agent Teams Review |
|:----------------|:-------------------|
| Each reviewer reports findings in isolation | Reviewers share and build on each other's findings |
| Accessibility concern stays accessibility-only | Accessibility concern triggers edge case reviewer to check related states |
| No cross-domain analysis | Technical reviewer can confirm/deny feasibility of other reviewers' suggestions |
| Fixed scope per reviewer | Reviewers can expand scope based on teammates' discoveries |

### Model Recommendations

- **Team lead:** Opus 4.6 (synthesizes findings across reviewers)
- **Review teammates:** Sonnet 4.6 (sufficient for focused review, 5x lower cost)
- **Effort level:** `high` for lead (critical synthesis), `medium` for teammates

---

## Step 4 Mode B: Subagent Review (Fallback)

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

---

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
  "reviewMode": "agent-teams|subagents",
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
      "resolution": "How it will be addressed",
      "discoveredBy": "agent-name or human"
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
- Multi-agent review completed (Agent Teams or subagents)
- Findings recorded with severity
- validation.json saved
- If validated: prototype deleted

## Next Steps

Sprint complete! Use artifacts for implementation:

1. `stakeholders.json` - test personas
2. `user-stories.json` - acceptance criteria
3. `journeys.json` - feature scope
4. `decisions.json` - architectural rationale
5. `validation.json` - edge cases to handle
