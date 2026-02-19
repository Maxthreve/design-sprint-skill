# Phase 5: Debate and Decide

## Trigger

`sketches/` directory exists with sketches, no `docs/design-sprint/decisions.json` exists.

## Process

Multi-agent debate to evaluate sketches, human makes final decision.

This phase supports two execution modes: **Agent Teams** (preferred) and **Subagents** (fallback). Agent Teams produce higher-quality debate because participants communicate directly with each other rather than through a mediator.

---

## Mode Selection

**Use Agent Teams when:**
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is enabled
- Multiple prototyped journeys need debate (parallel team debates)
- You want genuine cross-agent dialogue where participants challenge each other in real time

**Fall back to Subagents when:**
- Agent Teams are not enabled or unavailable
- Only a single journey needs debate with few stakeholders
- Token budget is constrained (Agent Teams use more tokens)

---

## Agent Roles

### Stakeholder Agents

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

### Expert Agents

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

---

## Mode A: Agent Teams Debate (Preferred)

Agent Teams enable genuine inter-agent debate where participants message each other directly, challenge points in real time, and converge through natural discussion rather than staged rounds.

### Setup

Ask Claude to create a debate team:

```
Create an agent team to debate the design sketches for journey "{journey.name}".

Spawn these teammates:
- One stakeholder reviewer per stakeholder in stakeholders.json, roleplaying their persona
- An accessibility reviewer focused on WCAG compliance
- A technical feasibility reviewer focused on implementation concerns
- An edge case reviewer focused on error states and boundary conditions

Use Sonnet for each teammate to keep costs reasonable.

Each teammate should:
1. Read all sketches in docs/design-sprint/sketches/ for this journey
2. Evaluate from their assigned perspective
3. Challenge other teammates' assessments directly
4. Surface concerns only - no endorsements

Have them debate until concerns are surfaced, then compile a transcript.
```

### Debate Flow with Agent Teams

```
┌─────────────────────────────────────────────────────────────────┐
│                     TEAM LEAD (Opus 4.6)                        │
│  Creates team, assigns sketches, moderates, compiles transcript │
└─────────────────────────────────────────────────────────────────┘
        │ spawn                                        ▲ findings
        ▼                                              │
┌─────────────────────────────────────────────────────────────────┐
│                    DEBATE TEAMMATES (Sonnet 4.6)                │
│                                                                  │
│  ┌──────────┐  ◄──message──►  ┌──────────┐                     │
│  │Stakeholder│                │Accessiblty│                     │
│  │  Agent A  │  ◄──message──► │  Expert   │                     │
│  └──────────┘                └──────────┘                      │
│       ▲                           ▲                             │
│       │ message                   │ message                     │
│       ▼                           ▼                             │
│  ┌──────────┐  ◄──message──►  ┌──────────┐                     │
│  │Technical │                │Edge Case  │                     │
│  │  Expert  │                │  Expert   │                     │
│  └──────────┘                └──────────┘                      │
│                                                                  │
│  Teammates communicate directly, challenge each other,          │
│  and converge on key concerns organically.                      │
└─────────────────────────────────────────────────────────────────┘
```

### Why Agent Teams Improve Debate Quality

| Subagent Approach | Agent Teams Approach |
|:------------------|:---------------------|
| Round 1: agents evaluate independently | Agents evaluate independently |
| Round 2: orchestrator pastes Round 1 responses, agents respond | Agents message each other directly, genuine back-and-forth |
| Fixed 2 rounds (diminishing returns vs cost) | Natural convergence - agents debate until concerns are surfaced |
| Orchestrator as bottleneck mediator | Agents self-coordinate, lead moderates |
| No ability to follow up on specific points | Agents can ask each other clarifying questions |

### Agent Teams Debate Protocol

1. **Lead creates team** with stakeholder + expert teammates
2. **Lead distributes sketches** - assigns all sketch files to the shared task list
3. **Teammates evaluate independently** - each reads sketches from their perspective
4. **Teammates debate** - direct messaging to challenge, question, and refine concerns
5. **Lead monitors and moderates** - ensures debate stays productive, nudges stalled discussions
6. **Lead compiles transcript** from teammate exchanges into `docs/design-sprint/debates/{journey-id}.md`
7. **Lead presents findings to human** for final decision
8. **Lead cleans up team** after human decides

### Model Recommendations for Agent Teams

- **Team lead:** Opus 4.6 (deep reasoning for synthesis and moderation)
- **Teammates:** Sonnet 4.6 (sufficient for critique, 5x lower cost per agent)
- **Effort level:** `high` for lead, `medium` for teammates (critique doesn't need max reasoning)

This keeps debate quality high while managing token costs. With 5-6 teammates on Sonnet 4.6, the total cost is comparable to running 1-2 Opus agents.

---

## Mode B: Subagent Debate (Fallback)

When Agent Teams are unavailable, use the traditional subagent approach with staged rounds.

### Debate Protocol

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

---

## Transcript Format

Regardless of mode, compile the debate into this format:

```markdown
# Debate: {Journey Name}

## Sketches Under Review
- Sketch 01: {name}
- Sketch 02: {name}
- Sketch 03: {name}

## Debate Mode
{Agent Teams | Subagents}

## Round 1: Initial Reactions

### {Stakeholder Name}
{reaction}

### Accessibility Expert
{reaction}

### Technical Feasibility Expert
{reaction}

### Edge Case Expert
{reaction}

## Round 2: Cross-Agent Discussion

### {Stakeholder Name}
{response to others' concerns}

...

## Key Concerns Summary
{Lead-compiled summary of the most significant concerns raised}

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
      "debateTranscript": "debates/journey-id.md",
      "debateMode": "agent-teams|subagents"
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
