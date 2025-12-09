# Design Sprint Skills Framework Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a Claude Code skills framework that enforces UX-first development through a condensed Google Ventures design sprint.

**Architecture:** Orchestrator skill (`design-sprint`) coordinates 7 phase skills. Each phase produces structured JSON artifacts that subsequent phases consume. Multi-agent debate uses stakeholder personas derived from artifacts.

**Tech Stack:** Claude Code skills (markdown), JSON schemas, React (for throwaway prototypes)

---

## Task 1: Create Skills Directory Structure

**Files:**
- Create: `~/.claude/skills/design-sprint/SKILL.md`
- Create: `~/.claude/skills/design-sprint/phases/` (directory)
- Create: `~/.claude/skills/design-sprint/templates/` (directory)

**Step 1: Create the directory structure**

```bash
mkdir -p ~/.claude/skills/design-sprint/phases
mkdir -p ~/.claude/skills/design-sprint/templates
```

**Step 2: Verify directories exist**

Run: `ls -la ~/.claude/skills/design-sprint/`
Expected: `phases/` and `templates/` directories present

**Step 3: Commit**

No commit yet - empty directories aren't tracked by git.

---

## Task 2: Create Stakeholder Schema

**Files:**
- Create: `~/.claude/skills/design-sprint/templates/stakeholder-schema.json`

**Step 1: Write the schema file**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Stakeholders",
  "type": "object",
  "required": ["stakeholders"],
  "properties": {
    "stakeholders": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "name", "role", "primaryGoal", "painPoints", "priority", "impactScore"],
        "properties": {
          "id": {
            "type": "string",
            "description": "Unique identifier (kebab-case)"
          },
          "name": {
            "type": "string",
            "description": "Human-readable name for this stakeholder type"
          },
          "role": {
            "type": "string",
            "description": "What this stakeholder does in relation to the product"
          },
          "primaryGoal": {
            "type": "string",
            "description": "The main outcome this stakeholder wants"
          },
          "painPoints": {
            "type": "array",
            "items": { "type": "string" },
            "description": "Current frustrations or problems"
          },
          "priority": {
            "type": "string",
            "enum": ["primary", "secondary"],
            "description": "Derived from impact score, not declared"
          },
          "impactScore": {
            "type": "object",
            "required": ["pays", "usesDaily", "blockedWithout"],
            "properties": {
              "pays": { "type": "boolean" },
              "usesDaily": { "type": "boolean" },
              "blockedWithout": { "type": "boolean" }
            }
          }
        }
      }
    }
  }
}
```

**Step 2: Verify JSON is valid**

Run: `cat ~/.claude/skills/design-sprint/templates/stakeholder-schema.json | python3 -m json.tool > /dev/null && echo "Valid JSON"`
Expected: `Valid JSON`

---

## Task 3: Create User Story Schema

**Files:**
- Create: `~/.claude/skills/design-sprint/templates/user-story-schema.json`

**Step 1: Write the schema file**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "User Stories",
  "type": "object",
  "required": ["stories"],
  "properties": {
    "stories": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "stakeholder", "story", "acceptanceCriteria"],
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^US-[0-9]{3}$",
            "description": "Unique identifier (US-001, US-002, etc.)"
          },
          "stakeholder": {
            "type": "string",
            "description": "ID of the stakeholder this story serves"
          },
          "story": {
            "type": "string",
            "description": "Classic format: As a [stakeholder], I want [action], so that [benefit]"
          },
          "acceptanceCriteria": {
            "type": "array",
            "items": { "type": "string" },
            "minItems": 1,
            "description": "Testable conditions for story completion"
          },
          "journey": {
            "type": "string",
            "description": "ID of the journey this story belongs to (set during grouping phase)"
          }
        }
      }
    }
  }
}
```

**Step 2: Verify JSON is valid**

Run: `cat ~/.claude/skills/design-sprint/templates/user-story-schema.json | python3 -m json.tool > /dev/null && echo "Valid JSON"`
Expected: `Valid JSON`

---

## Task 4: Create Journey Schema

**Files:**
- Create: `~/.claude/skills/design-sprint/templates/journey-schema.json`

**Step 1: Write the schema file**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Journeys",
  "type": "object",
  "required": ["journeys"],
  "properties": {
    "journeys": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "name", "stakeholder", "stories", "prototyped"],
        "properties": {
          "id": {
            "type": "string",
            "description": "Unique identifier (kebab-case)"
          },
          "name": {
            "type": "string",
            "description": "Human-readable journey name"
          },
          "stakeholder": {
            "type": "string",
            "description": "ID of the primary stakeholder for this journey"
          },
          "stories": {
            "type": "array",
            "items": { "type": "string" },
            "minItems": 1,
            "description": "List of user story IDs in this journey"
          },
          "prototyped": {
            "type": "boolean",
            "description": "True only for primary stakeholder journeys"
          }
        }
      }
    }
  }
}
```

**Step 2: Verify JSON is valid**

Run: `cat ~/.claude/skills/design-sprint/templates/journey-schema.json | python3 -m json.tool > /dev/null && echo "Valid JSON"`
Expected: `Valid JSON`

---

## Task 5: Create Orchestrator Skill (SKILL.md)

**Files:**
- Create: `~/.claude/skills/design-sprint/SKILL.md`

**Step 1: Write the orchestrator skill**

```markdown
---
name: design-sprint
description: Use when starting new feature work before writing implementation code - orchestrates a condensed Google Ventures design sprint through 7 phases to surface requirements via visual design before building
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

## Directory Structure

All artifacts saved to `docs/design-sprint/` in the project:

```
docs/design-sprint/
├── stakeholders.json
├── user-stories.json
├── journeys.json
├── decisions.json
├── validation.json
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
validation.validated=true → Sprint complete, ready for implementation
```

## After Sprint Completion

1. Delete `prototype/` directory (throwaway)
2. Use artifacts as input for `superpowers:writing-plans`
3. Stakeholders → test personas
4. User stories → acceptance criteria
5. Decisions → architectural rationale
```

**Step 2: Verify file exists and frontmatter is valid**

Run: `head -5 ~/.claude/skills/design-sprint/SKILL.md`
Expected: YAML frontmatter with name and description

---

## Task 6: Create Phase 1 - Define Stakeholders

**Files:**
- Create: `~/.claude/skills/design-sprint/phases/define-stakeholders.md`

**Step 1: Write the phase skill**

```markdown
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
```

**Step 2: Verify file exists**

Run: `test -f ~/.claude/skills/design-sprint/phases/define-stakeholders.md && echo "File exists"`
Expected: `File exists`

---

## Task 7: Create Phase 2 - Write User Stories

**Files:**
- Create: `~/.claude/skills/design-sprint/phases/write-user-stories.md`

**Step 1: Write the phase skill**

```markdown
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
```

**Step 2: Verify file exists**

Run: `test -f ~/.claude/skills/design-sprint/phases/write-user-stories.md && echo "File exists"`
Expected: `File exists`

---

## Task 8: Create Phase 3 - Group Journeys

**Files:**
- Create: `~/.claude/skills/design-sprint/phases/group-journeys.md`

**Step 1: Write the phase skill**

```markdown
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
```

**Step 2: Verify file exists**

Run: `test -f ~/.claude/skills/design-sprint/phases/group-journeys.md && echo "File exists"`
Expected: `File exists`

---

## Task 9: Create Phase 4 - Sketch Options

**Files:**
- Create: `~/.claude/skills/design-sprint/phases/sketch-options.md`

**Step 1: Write the phase skill**

```markdown
# Phase 4: Sketch Options

## Trigger

`journeys.json` exists, no `docs/design-sprint/sketches/` directory exists.

## Process

Divergent ideation: generate 3-5 different UX approaches for each journey where `prototyped: true`.

## Sketch Format

Each sketch is a markdown file with:

1. **Approach name** - 2-3 word description
2. **Core idea** - One sentence explaining the approach
3. **Flow diagram** - Mermaid or ASCII showing steps
4. **Wireframes** - ASCII art showing key screens
5. **Trade-offs** - Pros and cons of this approach

## Example Sketch

```markdown
# Sketch 02: Dashboard-First

## Core Idea
Show all metrics on a single dashboard, drill down for details.

## Flow
```mermaid
graph LR
    A[Dashboard] --> B[Alert Panel]
    B --> C[Product Detail]
    C --> D[Reorder Form]
```

## Key Screens

### Dashboard
```
+----------------------------------+
|  INVENTORY DASHBOARD             |
+----------------------------------+
|  [!] 3 Low Stock Alerts          |
|  [i] 142 Products Tracked        |
|  [✓] 98% In Stock Rate           |
+----------------------------------+
|  ALERTS            ACTION        |
|  Widget A (5 left)  [Reorder]    |
|  Widget B (2 left)  [Reorder]    |
+----------------------------------+
```

## Trade-offs
- **Pro:** Everything visible at once
- **Pro:** Quick access to actions
- **Con:** Can be overwhelming with many products
- **Con:** Less detail visible per product
```

## Output Structure

```
docs/design-sprint/sketches/
├── journey-id-01-approach-name.md
├── journey-id-02-approach-name.md
├── journey-id-03-approach-name.md
└── ...
```

## Divergent Thinking Rules

1. **No judgment during generation** - Bad ideas are fine
2. **Quantity over quality** - Generate many, filter later
3. **Explore extremes** - What if we did the opposite?
4. **Steal shamelessly** - Reference existing products

## Completion Criteria

- 3-5 sketches per prototyped journey
- Each sketch has: approach name, core idea, flow, wireframes, trade-offs
- Sketches saved to `docs/design-sprint/sketches/`

## Next Phase

Proceed to Phase 5: Debate and Decide (`phases/debate-and-decide.md`)
```

**Step 2: Verify file exists**

Run: `test -f ~/.claude/skills/design-sprint/phases/sketch-options.md && echo "File exists"`
Expected: `File exists`

---

## Task 10: Create Phase 5 - Debate and Decide

**Files:**
- Create: `~/.claude/skills/design-sprint/phases/debate-and-decide.md`

**Step 1: Write the phase skill**

```markdown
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
```

**Step 2: Verify file exists**

Run: `test -f ~/.claude/skills/design-sprint/phases/debate-and-decide.md && echo "File exists"`
Expected: `File exists`

---

## Task 11: Create Phase 6 - Generate Prototype

**Files:**
- Create: `~/.claude/skills/design-sprint/phases/generate-prototype.md`

**Step 1: Write the phase skill**

```markdown
# Phase 6: Generate Prototype

## Trigger

`decisions.json` exists, no `prototype/` directory exists.

## Process

Generate throwaway React prototype based on chosen sketches.

## Prototype Philosophy

- **Functional:** Clickable, navigable, proves journeys work
- **Ugly:** Browser defaults only, no emotional attachment
- **Throwaway:** Explicitly deleted after validation

## Technology Stack

- React (component structure mirrors UX hierarchy)
- Vite (minimal tooling)
- No CSS beyond browser defaults
- Mock data inline

## Directory Structure

```
prototype/
├── package.json
├── index.html
├── vite.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── journeys/
│   │   └── {JourneyName}.jsx
│   └── mock-data.js
└── README.md
```

## Package.json Template

```json
{
  "name": "design-sprint-prototype",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.0.0",
    "vite": "^5.0.0"
  }
}
```

## Component Template

Each journey becomes a component:

```jsx
// src/journeys/{JourneyName}.jsx
// THROWAWAY PROTOTYPE - DELETE AFTER VALIDATION
// Journey: {journey.name}
// Stories: {journey.stories.join(", ")}

import { useState } from 'react';

export function {JourneyName}() {
  const [step, setStep] = useState(0);

  const steps = [
    // Map each story to a step
    { name: '{US-001 description}', component: <Step1 onNext={() => setStep(1)} /> },
    { name: '{US-002 description}', component: <Step2 onNext={() => setStep(2)} /> },
    // ...
  ];

  return (
    <div>
      <h1>{journey.name}</h1>
      <p>Step {step + 1} of {steps.length}: {steps[step].name}</p>
      <hr />
      {steps[step].component}
      <hr />
      <nav>
        <button disabled={step === 0} onClick={() => setStep(step - 1)}>
          Previous
        </button>
        <button disabled={step === steps.length - 1} onClick={() => setStep(step + 1)}>
          Next
        </button>
      </nav>
    </div>
  );
}

function Step1({ onNext }) {
  return (
    <div>
      {/* Implement based on chosen sketch wireframes */}
      <button onClick={onNext}>Continue</button>
    </div>
  );
}
```

## README Content

```markdown
# Design Sprint Prototype

**⚠️ THROWAWAY - DELETE AFTER VALIDATION ⚠️**

This prototype exists only to validate UX flows. It is intentionally:
- Ugly (browser defaults only)
- Non-reusable (no abstractions)
- Disposable (delete after validation)

DO NOT:
- Add styling
- Extract utilities
- Evolve into production code

## Run

```bash
npm install
npm run dev
```

## Journeys

- {list of journey names with routes}
```

## Explicit Disposability Rules

1. Every file starts with: `// THROWAWAY PROTOTYPE - DELETE AFTER VALIDATION`
2. No shared utilities or hooks
3. No CSS files
4. No design system
5. Inline all mock data

## Completion Criteria

- prototype/ directory created
- package.json with minimal dependencies
- One component per prototyped journey
- Components implement chosen sketch flows
- README warns about disposal
- `npm install && npm run dev` works

## Next Phase

Proceed to Phase 7: Validate Prototype (`phases/validate-prototype.md`)
```

**Step 2: Verify file exists**

Run: `test -f ~/.claude/skills/design-sprint/phases/generate-prototype.md && echo "File exists"`
Expected: `File exists`

---

## Task 12: Create Phase 7 - Validate Prototype

**Files:**
- Create: `~/.claude/skills/design-sprint/phases/validate-prototype.md`

**Step 1: Write the phase skill**

```markdown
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
```

**Step 2: Verify file exists**

Run: `test -f ~/.claude/skills/design-sprint/phases/validate-prototype.md && echo "File exists"`
Expected: `File exists`

---

## Task 13: Create All Files and Verify Installation

**Step 1: Verify complete structure**

Run: `find ~/.claude/skills/design-sprint -type f | sort`

Expected:
```
/Users/max/.claude/skills/design-sprint/SKILL.md
/Users/max/.claude/skills/design-sprint/phases/debate-and-decide.md
/Users/max/.claude/skills/design-sprint/phases/define-stakeholders.md
/Users/max/.claude/skills/design-sprint/phases/generate-prototype.md
/Users/max/.claude/skills/design-sprint/phases/group-journeys.md
/Users/max/.claude/skills/design-sprint/phases/sketch-options.md
/Users/max/.claude/skills/design-sprint/phases/validate-prototype.md
/Users/max/.claude/skills/design-sprint/phases/write-user-stories.md
/Users/max/.claude/skills/design-sprint/templates/journey-schema.json
/Users/max/.claude/skills/design-sprint/templates/stakeholder-schema.json
/Users/max/.claude/skills/design-sprint/templates/user-story-schema.json
```

**Step 2: Test skill discovery**

Start a new Claude Code session and check if `design-sprint` appears in available skills.

**Step 3: Commit to worktree**

```bash
cd /Users/max/dev/design_sprints/.worktrees/implement-skills
# Skills are in ~/.claude/skills, not in project - no git commit needed for skills
# But commit the implementation plan:
git add docs/plans/2025-12-08-design-sprint-skills-implementation.md
git commit -m "Add implementation plan for design sprint skills"
```

---

## Summary

| Task | Files | Purpose |
|------|-------|---------|
| 1 | Directory structure | Create skill scaffold |
| 2 | stakeholder-schema.json | Define stakeholder artifact shape |
| 3 | user-story-schema.json | Define story artifact shape |
| 4 | journey-schema.json | Define journey artifact shape |
| 5 | SKILL.md | Orchestrator skill |
| 6 | define-stakeholders.md | Phase 1 |
| 7 | write-user-stories.md | Phase 2 |
| 8 | group-journeys.md | Phase 3 |
| 9 | sketch-options.md | Phase 4 |
| 10 | debate-and-decide.md | Phase 5 |
| 11 | generate-prototype.md | Phase 6 |
| 12 | validate-prototype.md | Phase 7 |
| 13 | Verify & commit | Confirm installation |
