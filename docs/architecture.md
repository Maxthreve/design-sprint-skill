# Architecture

Technical deep dive into the Design Sprint Skills Framework.

## Overview

The framework implements a **condensed Google Ventures design sprint** as a set of Claude Code skills. It uses an orchestrator-worker pattern where a lightweight coordinator routes work to specialized phase skills based on artifact state.

With Claude 4.6, the framework leverages **Agent Teams** for phases requiring multi-agent collaboration (sketch divergence, debate, validation), **model-specific effort levels** for cost optimization, and **Sonnet 4.6/Opus 4.6 tiering** to balance quality against token spend.

## Orchestrator-Worker Pattern

### Why This Pattern?

Traditional monolithic skills become unwieldy at scale. By separating concerns:

1. **Orchestrator** (`SKILL.md`) - Lightweight coordinator (~150 lines)
   - Detects current sprint state
   - Routes to appropriate phase skill
   - Never produces artifacts directly
   - Handles phase transitions
   - Recommends model/effort per phase

2. **Phase Workers** (`phases/*.md`) - Specialized skills
   - Each handles one discrete phase
   - Produces exactly one artifact type
   - Clear trigger conditions
   - Explicit completion criteria
   - Supports Agent Teams where beneficial

This mirrors how Anthropic's multi-agent research recommends structuring complex workflows: clear task boundaries, minimal state sharing, and explicit handoffs.

### Information Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        ORCHESTRATOR                              │
│  (Detects state, routes to phase, manages transitions)          │
└─────────────────────────────────────────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   Phase 1   │      │   Phase 2   │      │   Phase N   │
│  (Worker)   │ ───► │  (Worker)   │ ───► │  (Worker)   │
└─────────────┘      └─────────────┘      └─────────────┘
       │                    │                    │
       ▼                    ▼                    ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  Artifact   │      │  Artifact   │      │  Artifact   │
│    (JSON)   │      │    (JSON)   │      │    (JSON)   │
└─────────────┘      └─────────────┘      └─────────────┘
```

## Phase Detection

The orchestrator determines current state by checking which artifacts exist. This is a **stateless** approach - no separate state file needed.

### Detection Logic

```
Check docs/design-sprint/ directory:

1. No stakeholders.json     → Route to Phase 1: define-stakeholders
2. No user-stories.json     → Route to Phase 2: write-user-stories
3. No journeys.json         → Route to Phase 3: group-journeys
4. No sketches/             → Route to Phase 4: sketch-options
5. No decisions.json        → Route to Phase 5: debate-and-decide
6. No prototype/            → Route to Phase 6: generate-prototype
7. No validation.json       → Route to Phase 7: validate-prototype
8. validation.validated=true, no sprint-summary.md → Route to Phase 8: generate-summary
9. sprint-summary.md exists → Sprint complete
```

### Why Artifact-Based State?

1. **Resumable** - Interrupt anywhere, resume by checking files
2. **Debuggable** - Inspect artifacts to understand state
3. **No corruption** - No separate state file to drift out of sync
4. **Git-friendly** - Artifacts are version-controlled

## Artifact Flow Between Phases

Each phase consumes artifacts from previous phases and produces new ones. This creates a **directed acyclic graph** of dependencies.

### Dependency Graph

```
Phase 1: stakeholders.json
    │
    └──► Phase 2: user-stories.json
              │
              └──► Phase 3: journeys.json
                        │
                        └──► Phase 4: sketches/
                                  │
                                  └──► Phase 5: decisions.json + debates/
                                                │
                                                └──► Phase 6: prototype/
                                                          │
                                                          └──► Phase 7: validation.json
                                                                    │
                                                                    └──► Phase 8: sprint-summary.md
```

### Artifact Schemas

All artifacts are JSON with defined schemas (`templates/*.json`). This enables:

1. **Validation** - Catch malformed artifacts early
2. **Tooling** - IDE autocompletion for artifact editing
3. **Documentation** - Schemas document expected structure

### Key Artifacts

| Phase | Artifact | Purpose |
|-------|----------|---------|
| 1 | `stakeholders.json` | Who uses this, what they need, priority |
| 2 | `user-stories.json` | What users want to accomplish |
| 3 | `journeys.json` | Stories grouped into clickable flows |
| 4 | `sketches/*.md` | 3-5 divergent UX approaches per journey |
| 5 | `decisions.json` | Which sketch won and why |
| 5 | `debates/*.md` | Full debate transcripts for audit |
| 6 | `prototype/` | Throwaway React app |
| 7 | `validation.json` | Final sign-off and findings |

---

## Agent Teams Architecture

Phases 4, 5, and 7 leverage Claude Code's **Agent Teams** feature for genuine multi-agent collaboration. Agent Teams differ from subagents in a critical way: teammates communicate directly with each other, enabling real discussion rather than mediated rounds.

### Agent Teams vs Subagents

```
SUBAGENT PATTERN (Fallback)              AGENT TEAMS PATTERN (Preferred)
┌──────────┐                             ┌──────────┐
│   Lead   │                             │   Lead   │
│ (Router) │                             │(Moderator│
└────┬─────┘                             └────┬─────┘
     │                                        │
     ├──► Agent A ──► Result                  ├──► Agent A ◄──► Agent B
     │                  │                     │       ▲            ▲
     ├──► Agent B ──► Result                  │       │            │
     │                  │                     ├──► Agent C ◄──► Agent D
     └──► Agent C ──► Result                  │
                        │                     │  Agents message each other
     Lead pastes results                      │  directly. Lead moderates.
     into Round 2 prompts                     └──► Compile transcript
```

| Aspect | Subagents | Agent Teams |
|:-------|:----------|:------------|
| Communication | Report to lead only | Message each other directly |
| Coordination | Lead manages all routing | Shared task list, self-coordination |
| Context | Results summarized back | Each agent has full context window |
| Debate quality | Simulated (lead pastes responses) | Genuine (direct cross-agent dialogue) |
| Token cost | Lower (results summarized) | Higher (each agent is separate instance) |
| Best for | Focused tasks, limited budget | Collaboration requiring real discussion |

### Where Agent Teams Are Used

#### Phase 4: Divergent Sketching

```
┌─────────────────────────────────────────────────┐
│              SKETCH TEAM LEAD                    │
│    Coordinates, ensures output quality           │
└─────────────────────────────────────────────────┘
        │ spawn with creative constraints
        ▼
┌─────────────────────────────────────────────────┐
│          SKETCH TEAMMATES (5 agents)             │
│                                                   │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │ Minimalist │  │ Power User │  │Mobile-First│ │
│  │ (fewest    │  │ (max       │  │ (thumb-    │ │
│  │  clicks)   │  │  capability│  │  friendly) │ │
│  └────────────┘  └────────────┘  └────────────┘ │
│  ┌────────────┐  ┌────────────┐                  │
│  │  Wizard    │  │Search-First│                  │
│  │ (guided    │  │ (find then │                  │
│  │  steps)    │  │  act)      │                  │
│  └────────────┘  └────────────┘                  │
│                                                   │
│  Each teammate works independently in its own     │
│  context window. No cross-contamination.          │
└─────────────────────────────────────────────────┘
```

**Why this matters:** A single agent generating 5 sketches sequentially suffers from anchoring bias — later sketches are influenced by earlier ones. With Agent Teams, each sketch comes from an independent context, producing genuinely different approaches.

#### Phase 5: Multi-Agent Debate

```
┌─────────────────────────────────────────────────┐
│              DEBATE TEAM LEAD                    │
│    Moderates debate, compiles transcript         │
└─────────────────────────────────────────────────┘
        │ spawn
        ▼
┌─────────────────────────────────────────────────┐
│          DEBATE TEAMMATES                        │
│                                                   │
│  ┌──────────┐  ◄──message──►  ┌──────────┐     │
│  │Stakeholder│                │Accessiblty│     │
│  │  Agent A  │  ◄──message──► │  Expert   │     │
│  └──────────┘                └──────────┘      │
│       ▲                           ▲             │
│       │ message                   │ message     │
│       ▼                           ▼             │
│  ┌──────────┐  ◄──message──►  ┌──────────┐     │
│  │Technical │                │Edge Case  │     │
│  │  Expert  │                │  Expert   │     │
│  └──────────┘                └──────────┘      │
│                                                   │
│  Genuine debate: agents challenge each other      │
│  directly instead of through mediated rounds.     │
└─────────────────────────────────────────────────┘
```

**Why this matters:** The original subagent approach simulates debate by having the lead paste Round 1 responses into Round 2 prompts. With Agent Teams, agents message each other directly — the Accessibility Expert can ask the Technical Expert "is ARIA-based focus management actually feasible here?" and get a direct response.

#### Phase 7: Cross-Pollinated Validation

```
┌─────────────────────────────────────────────────┐
│            VALIDATION TEAM LEAD                  │
│    Synthesizes findings across all reviewers     │
└─────────────────────────────────────────────────┘
        │ spawn
        ▼
┌─────────────────────────────────────────────────┐
│        VALIDATION TEAMMATES                      │
│                                                   │
│  Stakeholder reviewer finds: "scroll confusion"  │
│       │ shares finding                           │
│       ▼                                          │
│  Edge case reviewer checks: "scroll at 1000     │
│  items? At mobile viewport?"                     │
│       │ shares expanded finding                  │
│       ▼                                          │
│  Technical reviewer confirms: "virtualized       │
│  lists solve this at implementation"             │
│                                                   │
│  Findings compound across reviewers.             │
└─────────────────────────────────────────────────┘
```

**Why this matters:** With subagents, each reviewer reports findings in isolation. With Agent Teams, one reviewer's finding triggers investigation by others, producing richer, cross-domain analysis.

---

## Model Selection Strategy

Claude 4.6 introduces a meaningful choice between Opus 4.6 and Sonnet 4.6. Sonnet 4.6 scores within 1.2 percentage points of Opus 4.6 on SWE-bench Verified while costing 5x less.

### Per-Phase Model Allocation

```
┌─────────────────────────────────────────────────┐
│  SONNET 4.6 PHASES (Lower cost, sufficient)     │
│                                                   │
│  Phase 1: Stakeholder Discovery  (conversational)│
│  Phase 2: User Stories           (structured)    │
│  Phase 3: Journey Grouping       (pattern match) │
│  Phase 8: Sprint Summary         (compilation)   │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│  OPUS 4.6 LEAD + SONNET 4.6 TEAMMATES           │
│                                                   │
│  Phase 4: Sketch Options     (Opus lead,         │
│           Sonnet teammates)   creative work)     │
│  Phase 5: Debate & Decide   (Opus synthesis,     │
│           Sonnet critique)    deep reasoning)    │
│  Phase 7: Validate           (Opus synthesis,    │
│           Sonnet reviewers)   critical analysis) │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│  OPUS 4.6 SOLO (Deep reasoning required)         │
│                                                   │
│  Phase 6: Generate Prototype (code generation,   │
│           128K output tokens for complete         │
│           prototype in fewer turns)              │
└─────────────────────────────────────────────────┘
```

### Effort Level Strategy

Claude 4.6 introduces four effort levels: `low`, `medium`, `high` (default), `max`.

| Effort Level | When to Use | Sprint Phases |
|:-------------|:-----------|:-------------|
| `medium` | Conversational, structured, compilation tasks | Phases 1-3, 8 |
| `high` | Creative ideation, code generation, critical analysis | Phases 4-7 (leads) |
| `medium` | Focused critique within a clear persona/role | Phases 4-5, 7 (teammates) |
| `max` | Reserved for unusually complex sprints with many stakeholders | Rarely needed |

### Cost Optimization

A typical sprint with Agent Teams:

| Phase | Agents | Model | Relative Cost |
|:------|:-------|:------|:-------------|
| 1-3 | 1 | Sonnet medium | Low |
| 4 | 1 lead + 5 teammates | Opus + Sonnet | Medium |
| 5 | 1 lead + 5-6 teammates | Opus + Sonnet | Medium-High |
| 6 | 1 | Opus high | Medium |
| 7 | 1 lead + 5-6 teammates | Opus + Sonnet | Medium-High |
| 8 | 1 | Sonnet medium | Low |

Agent Teams phases (4, 5, 7) cost more due to multiple context windows. The trade-off: significantly higher quality divergence, debate, and validation.

---

## Subagent Spawning for Debate (Fallback)

When Agent Teams are unavailable, Phase 5 falls back to the traditional subagent approach.

### Subagent Types

#### 1. Stakeholder Subagents (Dynamic)

Spawned from `stakeholders.json`. Each agent roleplays a captured stakeholder perspective:

```
You are roleplaying as: {stakeholder.name}
Role: {stakeholder.role}
Primary Goal: {stakeholder.primaryGoal}
Pain Points: {stakeholder.painPoints}

Evaluate the proposed design from this perspective.
Focus on: Does this solve my problems? What friction do I see?
Be critical - surface concerns, don't rubber-stamp.
```

This ensures stakeholder perspectives are represented even when actual stakeholders are unavailable.

#### 2. Expert Subagents (Fixed)

Three fixed expert personas provide domain-specific critique:

| Expert | Focus Area |
|--------|------------|
| Accessibility | WCAG compliance, keyboard nav, screen readers |
| Technical Feasibility | Implementation complexity, performance, data model |
| Edge Cases | Error states, empty states, boundary conditions |

### Debate Protocol (Subagent Mode)

```
┌─────────────────────────────────────────────────────────────────┐
│                     SKETCH OPTIONS                               │
│  Sketch 1: Dashboard-First    Sketch 2: List-Based              │
│  Sketch 3: Wizard Flow                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ROUND 1: INITIAL REACTIONS                    │
│                                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │Stakeholder│ │Stakeholder│ │Accessiblty│ │ Tech     │           │
│  │    A     │ │    B     │ │  Expert  │ │ Expert   │           │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘           │
│       │            │            │            │                   │
│       ▼            ▼            ▼            ▼                   │
│  [Reaction]   [Reaction]   [Reaction]   [Reaction]              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ROUND 2: RESPONSES                            │
│  Agents respond to each other's concerns (2 rounds max)         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    TRANSCRIPT COMPILED                           │
│  Saved to debates/{journey-id}.md for human review              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    HUMAN DECISION                                │
│  Human reads transcript, chooses winning sketch, records why    │
└─────────────────────────────────────────────────────────────────┘
```

### Why Multi-Agent Debate?

Research shows diverse personas prevent groupthink and surface concerns a single evaluator might miss. Key design decisions:

1. **Brief rounds (2 max for subagents)** - Prevents cost spiral from unbounded debate
2. **Concerns only** - Experts surface problems, not endorsements (avoids false confidence)
3. **Human as judge** - AI debates, human decides (preserves authority)
4. **Transcripts saved** - Full audit trail for later review

---

## Why Throwaway Prototypes

The framework generates **intentionally ugly, disposable prototypes**. This is a deliberate architectural choice.

### The Problem with "Nice" Prototypes

When prototypes look polished:

1. **Emotional attachment** - Stakeholders resist throwing away "finished" work
2. **Premature optimization** - Time spent on aesthetics, not validation
3. **Scope creep** - "While we're at it, let's add..." syndrome
4. **Evolution pressure** - Prototypes get "promoted" to production

### The Solution: Ugly-By-Design

The framework enforces ugliness through:

1. **Browser defaults only** - No CSS beyond semantic HTML
2. **No abstractions** - No shared utilities, hooks, or components
3. **Explicit warnings** - Every file starts with `// THROWAWAY - DELETE AFTER VALIDATION`
4. **Forced deletion** - Post-validation step deletes `prototype/` directory

### What Prototypes Validate

| Validates | Does NOT Validate |
|-----------|-------------------|
| User flow logic | Visual design |
| Journey completeness | Performance |
| Acceptance criteria | Scalability |
| Edge case handling | Production architecture |
| Stakeholder needs | Code quality |

### Technology Choice: React

React chosen because:

1. **Component structure mirrors UX hierarchy** - Journeys → Steps → Elements
2. **Familiar to most frontend developers** - Low learning curve
3. **Vite provides instant setup** - `npm create vite@latest`
4. **Easy to throw away** - No complex build system to untangle

### Prototype Generation with 128K Output

Opus 4.6 supports 128K output tokens, enabling more comprehensive prototype generation:

- Complete journey components generated in a single pass
- Less need to split generation across multiple API calls
- Better coherence across files when the entire prototype can be planned at once

### Post-Validation Flow

```
Validation Complete
        │
        ▼
┌───────────────────┐
│  DELETE prototype/ │  ◄── Enforced, not optional
└───────────────────┘
        │
        ▼
┌───────────────────┐
│ Extract learnings: │
│ - stakeholders.json → test personas
│ - user-stories.json → acceptance criteria
│ - decisions.json → architectural rationale
│ - validation.json → edge cases backlog
└───────────────────┘
        │
        ▼
┌───────────────────┐
│ Implementation     │
│ planning begins    │
│ (fresh codebase)   │
└───────────────────┘
```

## Directory Structure

### Skills Installation

```
~/.claude/skills/design-sprint/
├── SKILL.md                      # Orchestrator (<200 lines)
├── phases/
│   ├── define-stakeholders.md    # Phase 1
│   ├── write-user-stories.md     # Phase 2
│   ├── group-journeys.md         # Phase 3
│   ├── sketch-options.md         # Phase 4 (Agent Teams support)
│   ├── debate-and-decide.md      # Phase 5 (Agent Teams support)
│   ├── generate-prototype.md     # Phase 6
│   ├── validate-prototype.md     # Phase 7 (Agent Teams support)
│   └── generate-summary.md       # Phase 8
└── templates/
    ├── stakeholder-schema.json
    ├── user-story-schema.json
    └── journey-schema.json
```

### Project Output

```
project/
├── docs/
│   └── design-sprint/
│       ├── stakeholders.json     # Who uses this
│       ├── user-stories.json     # What they need
│       ├── journeys.json         # Grouped flows
│       ├── decisions.json        # What we chose
│       ├── validation.json       # Final sign-off
│       ├── sketches/             # Divergent options
│       │   ├── journey-01.md
│       │   └── journey-02.md
│       └── debates/              # Debate transcripts
│           └── journey-01.md
└── prototype/                    # DELETED after validation
    └── ...
```

## Extension Points

### Adding New Expert Agents

To add domain-specific experts, edit `phases/debate-and-decide.md`:

```markdown
**Security Expert:**
\`\`\`
You are a security engineer. Evaluate this design for:
- Authentication requirements
- Data exposure risks
- Input validation needs
Surface concerns only. No endorsements. 100 words max.
\`\`\`
```

When using Agent Teams, add the expert as another teammate in the spawn prompt. When using subagents, add it as another subagent invocation.

### Custom Creative Constraints for Sketching

The default constraint set (Minimalist, Power User, Mobile-First, Wizard, Search-First) can be adjusted per domain. Edit `phases/sketch-options.md` to replace constraints, or override them in the Agent Teams spawn prompt:

- **Developer tools:** Replace Mobile-First with Keyboard-First
- **Analytics products:** Replace Wizard with Dashboard-First
- **E-commerce:** Replace Search-First with Browse-First

### Custom Artifact Schemas

Add new schemas to `templates/` following JSON Schema draft-07. Reference them in phase skills for validation.

### Alternative Prototype Technologies

While React is the default, the `generate-prototype.md` phase could be adapted for:

- Vue.js
- Svelte
- Plain HTML + JavaScript
- Figma exports (for non-functional prototypes)

The key constraint: **ugliness must be enforced** through whatever technology is chosen.
