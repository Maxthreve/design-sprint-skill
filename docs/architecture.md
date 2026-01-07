# Architecture

Technical deep dive into the Design Sprint Skills Framework.

## Overview

The framework implements a **condensed Google Ventures design sprint** as a set of Claude Code skills. It uses an orchestrator-worker pattern where a lightweight coordinator routes work to specialized phase skills based on artifact state.

## Orchestrator-Worker Pattern

### Why This Pattern?

Traditional monolithic skills become unwieldy at scale. By separating concerns:

1. **Orchestrator** (`SKILL.md`) - Lightweight coordinator (~80 lines)
   - Detects current sprint state
   - Routes to appropriate phase skill
   - Never produces artifacts directly
   - Handles phase transitions

2. **Phase Workers** (`phases/*.md`) - Specialized skills
   - Each handles one discrete phase
   - Produces exactly one artifact type
   - Clear trigger conditions
   - Explicit completion criteria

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

## Subagent Spawning for Debate

Phase 5 (Debate and Decide) implements **multi-agent debate** to evaluate sketch options. This is the most architecturally complex phase.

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

### Debate Protocol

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

1. **Brief rounds (2 max)** - Prevents cost spiral from unbounded debate
2. **Concerns only** - Experts surface problems, not endorsements (avoids false confidence)
3. **Human as judge** - AI debates, human decides (preserves authority)
4. **Transcripts saved** - Full audit trail for later review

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
│   ├── sketch-options.md         # Phase 4
│   ├── debate-and-decide.md      # Phase 5
│   ├── generate-prototype.md     # Phase 6
│   ├── validate-prototype.md     # Phase 7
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

### Adding New Expert Subagents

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

### Custom Artifact Schemas

Add new schemas to `templates/` following JSON Schema draft-07. Reference them in phase skills for validation.

### Alternative Prototype Technologies

While React is the default, the `generate-prototype.md` phase could be adapted for:

- Vue.js
- Svelte
- Plain HTML + JavaScript
- Figma exports (for non-functional prototypes)

The key constraint: **ugliness must be enforced** through whatever technology is chosen.
