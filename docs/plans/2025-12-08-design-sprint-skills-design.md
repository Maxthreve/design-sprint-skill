# Design Sprint Skills Framework

A Claude Code skills framework that enforces UX-first development by requiring a design sprint before implementation.

## Overview

**Purpose:** Visual design as a discovery tool. Edge cases surface during design, informing backend architecture before code is written.

**Core Philosophy:**
- **Design reveals requirements** - The act of designing surfaces edge cases and business rules that would otherwise emerge during implementation (too late)
- **Trust-based adoption** - No hard gates. Skills are available; developers choose to follow the process
- **Throwaway prototypes** - React with browser defaults only. Functional fidelity, visual infidelity. Deleted after validation
- **Human judgment preserved** - Subagents debate and critique, but humans make final decisions

**Target Users:**
- Solo developers wanting self-enforced design discipline
- Claude Code users who want Claude to run design sprints before implementation

**Based on:** Google Ventures design sprint (Map → Sketch → Decide → Prototype → Validate), condensed for solo developers with Claude as facilitator.

## Framework Structure

```
~/.claude/skills/design-sprint/
├── SKILL.md                      # Orchestrator (<200 lines)
├── phases/
│   ├── define-stakeholders.md
│   ├── write-user-stories.md
│   ├── group-journeys.md
│   ├── sketch-options.md
│   ├── debate-and-decide.md
│   ├── generate-prototype.md
│   └── validate-prototype.md
└── templates/
    ├── stakeholder-schema.json
    └── user-story-schema.json
```

## Artifacts

Each phase produces structured artifacts that subsequent phases consume. Claude populates these through conversation, not templates.

### 1. Stakeholders (`docs/design-sprint/stakeholders.json`)

```json
{
  "stakeholders": [
    {
      "id": "customer",
      "name": "Small Business Owner",
      "role": "Primary user who manages inventory",
      "primaryGoal": "Reduce time spent on stock management",
      "painPoints": ["Manual spreadsheet updates", "Stockouts from poor visibility"],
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

**Priority derivation:** Claude asks impact questions (who pays? who uses daily? who's blocked without it?) and derives priority from answers—not declared upfront.

### 2. User Stories (`docs/design-sprint/user-stories.json`)

```json
{
  "stories": [
    {
      "id": "US-001",
      "stakeholder": "customer",
      "story": "As a small business owner, I want to see low-stock alerts, so that I can reorder before stockouts",
      "acceptanceCriteria": [
        "Alert appears when stock falls below threshold",
        "Threshold is configurable per product"
      ],
      "journey": "inventory-monitoring"
    }
  ]
}
```

### 3. Journeys (`docs/design-sprint/journeys.json`)

Groups related stories into clickable flows. Only primary stakeholder journeys get prototyped.

```json
{
  "journeys": [
    {
      "id": "inventory-monitoring",
      "name": "Monitor and Restock Inventory",
      "stakeholder": "customer",
      "stories": ["US-001", "US-002", "US-003"],
      "prototyped": true
    }
  ]
}
```

### 4. Decisions (`docs/design-sprint/decisions.json`)

```json
{
  "decisions": [
    {
      "journey": "inventory-monitoring",
      "chosenSketch": "sketch-02-dashboard",
      "rationale": "Best handles edge case of multi-location inventory",
      "debateTranscript": "debates/inventory-monitoring.md"
    }
  ]
}
```

### 5. Validation (`docs/design-sprint/validation.json`)

```json
{
  "validated": true,
  "timestamp": "2025-12-08T10:30:00Z",
  "journeysValidated": ["inventory-monitoring", "order-management"],
  "findings": [
    {
      "type": "edge_case",
      "journey": "inventory-monitoring",
      "description": "No handling for multi-warehouse scenarios",
      "severity": "medium",
      "resolution": "Added to backlog, not blocking for MVP"
    }
  ],
  "approvedBy": "human"
}
```

## Phase Skills

### Orchestrator (`SKILL.md`)

Lightweight coordinator (<200 lines). Never produces artifacts directly—routes to phase skills based on current state.

```yaml
---
name: design-sprint
description: Use when starting new feature work before writing implementation code - orchestrates a condensed Google Ventures design sprint to surface requirements through visual design
---
```

### Phase 1: Define Stakeholders

- **Trigger:** Sprint starts, no stakeholders.json exists
- **Process:** Claude asks open questions conversationally, then populates structured file
- **Output:** `stakeholders.json` with derived priorities
- **Freedom:** High (many valid ways to discover stakeholders)

### Phase 2: Write User Stories

- **Trigger:** Stakeholders defined, no stories exist
- **Process:** For each primary stakeholder, Claude explores goals → derives stories
- **Output:** `user-stories.json` with classic format + acceptance criteria
- **Freedom:** High

### Phase 3: Group Journeys

- **Trigger:** Stories exist, no journeys defined
- **Process:** Claude clusters related stories, names each journey
- **Output:** `journeys.json` linking stories to flows
- **Freedom:** Medium (stories must map to exactly one journey)

### Phase 4: Sketch Options

- **Trigger:** Journeys defined, no sketches exist
- **Process:** Divergent ideation—Claude generates 3-5 rough approaches per journey (ASCII wireframes, Mermaid flows)
- **Output:** `sketches/` folder with multiple options per journey
- **Freedom:** High (intentionally generative)

### Phase 5: Debate and Decide

- **Trigger:** Sketches exist, no decisions recorded
- **Process:** Multi-agent group chat pattern
  1. Claude spawns stakeholder subagents (using captured profiles)
  2. Claude spawns expert subagents (accessibility, technical feasibility)
  3. Agents debate each sketch option (2-3 rounds max)
  4. Debate transcript saved for human review
  5. Human reads transcript, makes final decision
- **Output:** `decisions.json` with chosen approach per journey + rationale
- **Freedom:** Structured (debate format fixed, decision is human's)

### Phase 6: Generate Prototype

- **Trigger:** Decisions made, no prototype exists
- **Process:** Claude generates React components with browser defaults only
  - One component per journey
  - Mock data inline
  - No styling beyond semantic HTML
  - Explicitly marked as throwaway
- **Output:** `prototype/` folder with runnable React app
- **Freedom:** Low (exact structure required for consistency)

### Phase 7: Validate Prototype

- **Trigger:** Prototype exists, not yet validated
- **Process:**
  1. Human clicks through prototype
  2. Claude facilitates structured validation questions
  3. Stakeholder subagents react to prototype from their perspectives
  4. Edge cases and issues logged
- **Output:** `validation.json` with findings, `validated: true/false`
- **Freedom:** Structured (validation checklist fixed)

## Subagent Architecture

### Stakeholder Subagents

Spawned from `stakeholders.json` profiles. Each agent roleplays the captured stakeholder perspective.

```markdown
## Stakeholder Agent Prompt Template

You are roleplaying as: {stakeholder.name}
Role: {stakeholder.role}
Primary Goal: {stakeholder.primaryGoal}
Pain Points: {stakeholder.painPoints}

Evaluate the proposed design from this perspective.
Focus on: Does this solve my problems? What friction do I see?
Be critical—surface concerns, don't rubber-stamp.
```

### Expert Subagents

Fixed set of domain experts providing red-team critique:

- **Accessibility:** WCAG compliance, keyboard navigation, screen reader support
- **Technical Feasibility:** Implementation complexity, performance concerns
- **Edge Cases:** Error states, empty states, boundary conditions

Only surface concerns—no endorsements (avoids false confidence).

### Debate Protocol

1. Present sketch to all agents simultaneously
2. Each agent provides initial reaction (async report)
3. Agents respond to each other's concerns (2 rounds max)
4. Transcript compiled for human review
5. Human makes final decision with full context

**Research basis:**
- Diverse personas prevent groupthink (ChatEval finding)
- Brief rounds prevent cost spiral
- Human as judge preserves authority

## Prototype Generation

### Philosophy

The prototype validates UX flows, not aesthetics:

- **Functional:** Clickable, navigable, proves the journey works
- **Ugly:** Browser defaults only, no emotional attachment
- **Throwaway:** Explicitly deleted after validation, never evolved into production

### Technology

- React (component structure mirrors UX hierarchy)
- No CSS beyond browser defaults
- Minimal tooling (Vite or single HTML file)
- Mock data inline (no backend)

### Structure

```
prototype/
├── package.json          # Minimal: react, react-dom, vite
├── index.html
├── src/
│   ├── App.jsx           # Journey router
│   ├── journeys/
│   │   ├── InventoryMonitoring.jsx
│   │   └── OrderManagement.jsx
│   └── mock-data.js      # Inline fixtures
└── README.md             # "DELETE THIS AFTER VALIDATION"
```

### Component Guidelines

```jsx
// InventoryMonitoring.jsx
// THROWAWAY PROTOTYPE - DELETE AFTER VALIDATION

export function InventoryMonitoring() {
  const [step, setStep] = useState('dashboard');

  // Journey steps map directly to user stories
  return (
    <div>
      <h1>Inventory Monitoring (US-001, US-002, US-003)</h1>
      {step === 'dashboard' && <Dashboard onNext={() => setStep('alert')} />}
      {step === 'alert' && <LowStockAlert onNext={() => setStep('reorder')} />}
      {step === 'reorder' && <ReorderForm onComplete={() => alert('Journey complete')} />}
    </div>
  );
}
```

### Explicit Disposability

- Comments in every file: `// THROWAWAY - DELETE AFTER VALIDATION`
- README warns against evolving into production
- No shared utilities or abstractions (intentionally non-reusable)

## Validation Process

### Checklist

1. **Human walkthrough** - Click through every journey in the prototype
2. **Stakeholder subagent reactions** - Agents review from their perspectives
3. **Edge case stress test** - "What happens when inventory is zero? When user has 1000 products?"
4. **Acceptance criteria check** - Each user story's criteria mapped to prototype behavior

### Transition to Implementation

Once `validated: true`:

1. **Delete prototype** - `rm -rf prototype/`
2. **Architecture extraction** - Domain model derived from validated journeys
3. **Implementation planning** - Use `superpowers:writing-plans` with design artifacts as input
4. **Traceability preserved** - Implementation tasks link back to user stories

### What Carries Forward

- `stakeholders.json` → informs personas for future testing
- `user-stories.json` → becomes acceptance criteria for implementation
- `journeys.json` → defines feature scope
- `decisions.json` → documents architectural rationale
- `validation.json` → records edge cases to handle

### What Gets Deleted

- `prototype/` → throwaway, explicitly removed
- `sketches/` → superseded by decisions

## Complete Workflow

```
1. define-stakeholders  → stakeholders.json (with derived priorities)
2. write-user-stories   → user-stories.json (classic format + acceptance criteria)
3. group-journeys       → journeys.json (stories clustered into flows)
4. sketch-options       → sketches/ (3-5 divergent options per journey)
5. debate-and-decide    → decisions.json + debate transcripts (human decides)
6. generate-prototype   → prototype/ (React, browser defaults, throwaway)
7. validate-prototype   → validation.json (human + subagent review)
```

## Project Output Structure

```
project/
├── docs/
│   └── design-sprint/
│       ├── stakeholders.json
│       ├── user-stories.json
│       ├── journeys.json
│       ├── decisions.json
│       ├── validation.json
│       ├── sketches/
│       │   ├── inventory-monitoring-01.md
│       │   ├── inventory-monitoring-02.md
│       │   └── ...
│       └── debates/
│           └── inventory-monitoring.md
└── prototype/                    # DELETED after validation
    └── ...
```

## Research Foundation

This framework is informed by:

- **Google Ventures Design Sprint** - 5-day process condensed for solo developers
- **ChatEval (2024)** - Multi-agent debate with diverse personas outperforms single-agent evaluation
- **Anthropic Multi-Agent Research (2025)** - Orchestrator-worker pattern with clear task boundaries
- **AgentOrchestra (2025)** - Hierarchical planning agent for task decomposition
- **Claude Skills Best Practices** - Progressive disclosure, <500 line SKILL.md, flat namespace
