# Design Sprint Skill

**AI-facilitated design sprints that surface requirements through visual design before code is written.**

<!-- Badges -->
![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-blueviolet)
![License](https://img.shields.io/badge/License-MIT-green)
![Phases](https://img.shields.io/badge/Phases-8-blue)

---

## The Problem

Requirements are never complete until you design them.

Traditional development workflows suffer from a fundamental timing problem:

- **Edge cases discovered during implementation** - when they're expensive to fix
- **Stakeholder misalignment** - everyone has a different mental model until they see something
- **Architecture decisions made blind** - backend structure defined before UX flows are validated
- **Incomplete user stories** - "As a user, I want to manage inventory" tells engineers nothing

The result: rework, scope creep, and features that don't quite fit.

---

## The Solution

A Claude Code skill that runs a condensed Google Ventures design sprint in hours instead of days.

**Core insight:** The act of designing surfaces requirements. Visual prototypes force decisions about edge cases, error states, and user flows that would otherwise remain hidden until implementation.

This skill orchestrates:

- **8 structured phases** producing versioned artifacts
- **Agent Teams** for genuine multi-agent debate, divergent sketching, and cross-pollinated validation
- **Multi-agent debate** with stakeholder personas and expert critics
- **Throwaway prototypes** that validate UX before any production code
- **Human-in-the-loop decisions** with AI-generated context
- **Model tiering** with Opus 4.6 for deep reasoning and Sonnet 4.6 for cost-effective agent work

---

## Quick Start

### Option 1: Interactive Installation

Clone the repo and run:

```
/install
```

The skill will guide you through installation to `~/.claude/skills/design-sprint/`.

### Option 2: Manual Installation

```bash
git clone https://github.com/Maxthreve/design-sprint-skill.git
cd design-sprint-skill
cp -r .claude/skills/design-sprint ~/.claude/skills/
```

### Usage

After installation, restart Claude Code, then in any project:

```
/design-sprint
```

Claude detects the current phase and guides you through the sprint.

---

## Architecture

```mermaid
flowchart TB
    subgraph Orchestrator
        SKILL[SKILL.md<br/>Phase Detection & Routing]
    end

    subgraph Phases
        P1[1. Define Stakeholders]
        P2[2. Write User Stories]
        P3[3. Group Journeys]
        P4[4. Sketch Options]
        P5[5. Debate & Decide]
        P6[6. Generate Prototype]
        P7[7. Validate]
        P8[8. Generate Summary]
    end

    subgraph Artifacts
        A1[stakeholders.json]
        A2[user-stories.json]
        A3[journeys.json]
        A4[sketches/]
        A5[decisions.json]
        A6[prototype/]
        A7[validation.json]
        A8[sprint-summary.md]
    end

    subgraph Multi-Agent Debate
        SA[Stakeholder Agents<br/>Derived from stakeholders.json]
        EA[Expert Agents<br/>Accessibility, Technical, Edge Cases]
        DT[Debate Transcripts]
    end

    SKILL --> P1 --> A1
    A1 --> P2 --> A2
    A2 --> P3 --> A3
    A3 --> P4 --> A4
    A4 --> P5
    P5 --> SA
    P5 --> EA
    SA --> DT
    EA --> DT
    DT --> A5
    A5 --> P6 --> A6
    A6 --> P7 --> A7
    A7 --> P8 --> A8
```

---

## The 8 Phases

| Phase | What Happens | Output Artifact |
|-------|--------------|-----------------|
| **1. Define Stakeholders** | Conversational discovery of who uses, pays for, and is affected by the product. Priorities derived from impact scoring. | `stakeholders.json` |
| **2. Write User Stories** | For each primary stakeholder, explore goals and derive stories with testable acceptance criteria. | `user-stories.json` |
| **3. Group Journeys** | Cluster related stories into end-to-end user journeys. Only primary stakeholder journeys get prototyped. | `journeys.json` |
| **4. Sketch Options** | Divergent ideation: 3-5 different UX approaches per journey using ASCII wireframes and Mermaid flows. | `sketches/` |
| **5. Debate & Decide** | Multi-agent debate evaluates each sketch. Stakeholder and expert agents critique; human makes final decision. | `decisions.json` |
| **6. Generate Prototype** | Throwaway React prototype with browser defaults only. Functional fidelity, visual infidelity. | `prototype/` |
| **7. Validate** | Human walkthrough, acceptance criteria check, edge case stress test. Prototype deleted after validation. | `validation.json` |
| **8. Generate Summary** | Consolidate all artifacts into a single reference document for implementation planning. | `sprint-summary.md` |

---

## Agent Teams & Multi-Agent Collaboration

The framework leverages Claude Code's **Agent Teams** feature (Opus 4.6+) across three phases. Agent Teams enable teammates to communicate directly with each other, producing higher-quality collaboration than traditional subagents.

### Where Agent Teams Are Used

| Phase | What Agent Teams Do | Why It Helps |
|-------|---------------------|-------------|
| **4. Sketch Options** | 5 teammates each sketch with a different creative constraint (Minimalist, Power User, Mobile-First, Wizard, Search-First) | Independent contexts eliminate anchoring bias — genuinely different designs |
| **5. Debate & Decide** | Stakeholder + expert teammates debate sketches directly | Real cross-agent dialogue instead of simulated rounds |
| **7. Validate** | Reviewers share and build on each other's findings | One reviewer's concern triggers investigation by others |

Agent Teams require `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` to be enabled. When unavailable, each phase falls back to subagents or single-agent mode.

### Multi-Agent Debate (Phase 5)

The debate phase uses multiple AI agents to evaluate design options from different perspectives.

**Stakeholder Agents** - Dynamically spawned from `stakeholders.json`:

```
You are roleplaying as: Small Business Owner
Role: Primary user who manages inventory
Primary Goal: Reduce time spent on stock management
Pain Points: Manual spreadsheet updates, Stockouts from poor visibility

Evaluate the proposed design from this perspective.
Focus on: Does this solve my problems? What friction do I see?
Be critical - surface concerns, don't rubber-stamp.
```

**Expert Agents** - Fixed set providing red-team critique:

| Expert | Focus Areas |
|--------|-------------|
| **Accessibility** | WCAG compliance, keyboard navigation, screen reader support, color contrast |
| **Technical Feasibility** | Implementation complexity, performance concerns, data model implications |
| **Edge Cases** | Error states, empty states, boundary conditions (0, 1, many, max) |

**Debate Protocol (Agent Teams):**
1. Lead spawns stakeholder + expert teammates
2. Teammates evaluate sketches independently, then debate directly
3. Lead moderates and compiles transcript
4. **Human decides** with full context

**Debate Protocol (Subagent fallback):**
1. Present sketch to all agents simultaneously
2. **Round 1:** Each agent provides initial reaction
3. **Round 2:** Agents respond to each other's concerns
4. Transcript compiled for human review
5. **Human decides** with full context

Experts surface concerns only - no endorsements. This prevents false confidence and ensures critique is thorough.

### Model & Cost Strategy

Different phases use different models to balance quality against cost:

| Phases | Model | Effort | Rationale |
|--------|-------|--------|-----------|
| 1-3, 8 | Sonnet 4.6 | `medium` | Conversational/structured tasks don't need Opus |
| 4, 5, 7 (leads) | Opus 4.6 | `high` | Synthesis and moderation need deep reasoning |
| 4, 5, 7 (teammates) | Sonnet 4.6 | `medium` | Focused critique is sufficient with Sonnet |
| 6 | Opus 4.6 | `high` | Code generation benefits from 128K output tokens |

---

## Example

See `examples/inventory-app/` for a complete sprint output.

**Excerpt from stakeholder discovery:**

```json
{
  "stakeholders": [
    {
      "id": "small-business-owner",
      "name": "Small Business Owner",
      "role": "Primary user who manages inventory",
      "primaryGoal": "Reduce time spent on stock management",
      "painPoints": [
        "Manual spreadsheet updates",
        "Stockouts from poor visibility"
      ],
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

**Excerpt from debate transcript:**

```markdown
### Small Business Owner
The dashboard-first approach shows me everything at a glance, which I need
when I'm checking stock between customer calls. But 3 clicks to reorder
feels like too many - can we surface the reorder button directly?

### Edge Case Expert
What happens when a product has multiple warehouse locations? The current
sketch assumes single-location inventory. Also: no handling for items
with zero stock vs. items that are discontinued.
```

---

## Design Principles

**1. Design reveals requirements**
The act of designing surfaces edge cases and business rules that would otherwise emerge during implementation - when they're expensive to fix.

**2. Throwaway prototypes**
React with browser defaults only. Functional fidelity, visual infidelity. Explicitly deleted after validation to prevent emotional attachment.

**3. Human judgment preserved**
Agent teams debate and critique, but humans make final decisions. AI provides context; humans provide authority.

**4. Trust-based adoption**
No hard gates. Skills are available; developers choose to follow the process. The framework earns trust through value, not enforcement.

---

## Research Foundation

This framework synthesizes research from multiple sources:

- **Google Ventures Design Sprint** - 5-day process condensed for solo developers with AI facilitation
- **ChatEval (2024)** - Multi-agent debate with diverse personas outperforms single-agent evaluation
- **Anthropic Multi-Agent Research (2025)** - Orchestrator-worker pattern with clear task boundaries
- **Claude 4.6 Agent Teams (2026)** - Native multi-agent orchestration with direct inter-agent communication

See [`docs/research-foundations.md`](docs/research-foundations.md) for detailed citations and methodology.

---

## Installation

### Prerequisites

- Claude Code CLI installed
- Node.js 18+ (for prototype generation)

### Steps

1. **Copy the skill to your Claude skills directory:**

   ```bash
   cp -r .claude/skills/design-sprint ~/.claude/skills/
   ```

2. **Verify installation:**

   ```bash
   ls ~/.claude/skills/design-sprint/
   # Should show: SKILL.md, phases/, templates/, cookbook/
   ```

3. **Start a sprint in any project:**

   ```
   /design-sprint
   ```

### Directory Structure

```
~/.claude/skills/design-sprint/
├── SKILL.md                      # Orchestrator
├── phases/
│   ├── define-stakeholders.md
│   ├── write-user-stories.md
│   ├── group-journeys.md
│   ├── sketch-options.md
│   ├── debate-and-decide.md
│   ├── generate-prototype.md
│   ├── validate-prototype.md
│   └── generate-summary.md
└── templates/
    ├── stakeholder-schema.json
    ├── user-story-schema.json
    └── journey-schema.json
```

### Output Location

All sprint artifacts are saved to `docs/design-sprint/` in your project:

```
your-project/
└── docs/
    └── design-sprint/
        ├── stakeholders.json
        ├── user-stories.json
        ├── journeys.json
        ├── decisions.json
        ├── validation.json
        ├── sketches/
        └── debates/
```

---

## License

MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
