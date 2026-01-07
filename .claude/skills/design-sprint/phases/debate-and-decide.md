# Phase 5: Debate and Decide

## Trigger

`sketches/` directory exists with sketches, no `docs/design-sprint/decisions.json` exists.

## Process

Multi-agent debate to evaluate sketches, human makes final decision.

## Subagent Types

### Stakeholder Subagents

Spawn one per stakeholder in `stakeholders.json`. Use this prompt template:

```
You are roleplaying as: {stakeholder.name}
Role: {stakeholder.role}
Primary Goal: {stakeholder.primaryGoal}
Pain Points: {painPoints joined with ", "}

Evaluate the proposed design from this perspective.
Focus on: Does this solve my problems? What friction do I see?
Be critical—surface concerns, don't rubber-stamp.
Limit response to 150 words.
```

**Note:** When invoking this prompt, inject the sketch content before "Evaluate the proposed design":

```
## Sketch Under Review:
{sketch_content - paste the full sketch markdown here}

Evaluate the proposed design from this perspective.
```

> **Word limits:** Stakeholders get 150 words (more context needed for persona voice); experts get 100 words (focused technical assessment).

### Expert Subagents

Fixed set (not derived from project):

**Accessibility Expert:**
```
You are an accessibility expert. Evaluate this design for:
- Keyboard navigation feasibility
- Screen reader compatibility
- Color contrast concerns
- WCAG compliance risks
Surface concerns only. No endorsements. 100 words max.
```

**Technical Feasibility Expert:**
```
You are a senior engineer. Evaluate this design for:
- Implementation complexity
- Performance concerns
- Data model implications
- Integration challenges
Surface concerns only. No endorsements. 100 words max.
```

**Edge Case Expert:**
```
You are a QA engineer. Evaluate this design for:
- Error states (what happens when things fail?)
- Empty states (what if no data?)
- Boundary conditions (0, 1, many, max)
- Race conditions
Surface concerns only. No endorsements. 100 words max.
```

## Debate Protocol

For each journey's sketches:

1. **Present sketches** to all agents
2. **Round 1:** Each agent provides initial reaction (async)
3. **Round 2:** Agents respond to each other's concerns
4. **Compile transcript** to `docs/design-sprint/debates/{journey-id}.md`
5. **Human decides** - Present transcript, ask for decision

### Round 2 Prompt Template

Use this prompt for all agents in Round 2:

```
Round 1 raised these concerns from other reviewers:

{paste all Round 1 responses here}

Given these perspectives:
1. Do you agree or disagree with any specific points?
2. Do others' concerns raise new issues from your perspective?
3. Any concerns you want to emphasize or withdraw?

Stay in character. 100 words max.
```

## Transcript Format

```markdown
# Debate: {Journey Name}

## Sketches Under Review
- Sketch 01: {name}
- Sketch 02: {name}
- Sketch 03: {name}

## Round 1: Initial Reactions

### {Stakeholder Name}
{reaction}

### Accessibility Expert
{reaction}

### Technical Feasibility Expert
{reaction}

### Edge Case Expert
{reaction}

## Round 2: Responses

### {Stakeholder Name}
{response to others' concerns}

...

## Human Decision

Chosen: [TO BE FILLED BY HUMAN]
Rationale: [TO BE FILLED BY HUMAN]
```

## Output Format

After human decides, save to `docs/design-sprint/decisions.json`:

```json
{
  "decisions": [
    {
      "journey": "journey-id",
      "chosenSketch": "sketch-02-dashboard",
      "rationale": "Human's stated rationale",
      "debateTranscript": "debates/journey-id.md"
    }
  ]
}
```

## Completion Criteria

- Debate conducted for each prototyped journey
- Transcripts saved to `debates/`
- Human decision recorded for each journey
- decisions.json saved and valid JSON

## Next Phase

Proceed to Phase 6: Generate Prototype (`phases/generate-prototype.md`)
