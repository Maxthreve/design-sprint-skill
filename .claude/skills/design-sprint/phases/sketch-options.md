# Phase 4: Sketch Options

## Trigger

`journeys.json` exists, no `docs/design-sprint/sketches/` directory exists.

## Process

Divergent ideation: generate 3-5 different UX approaches for each journey where `prototyped: true`.

This phase supports two modes: **Agent Teams** (preferred for genuine divergence) and **Single Agent** (fallback). Agent Teams produce more diverse sketches because each approach comes from an independent "mind" with its own context, biases, and creative direction — mimicking the GV Design Sprint's "Crazy 8s" exercise where different people sketch independently.

---

## Mode Selection

**Use Agent Teams when:**
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is enabled
- You want maximally divergent sketch options (different agents = different perspectives)
- Multiple prototyped journeys exist (teammates can work in parallel)

**Fall back to Single Agent when:**
- Agent Teams are not enabled or unavailable
- Only one journey with straightforward UX needs
- Token budget is constrained

---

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

---

## Mode A: Agent Teams Sketching (Preferred)

Agent Teams produce genuinely divergent sketches because each teammate operates in its own context window with different creative constraints. This mirrors the GV Design Sprint's core insight: different people produce different ideas.

### Setup

Ask Claude to create a sketching team:

```
Create an agent team to generate divergent UX sketches for journey "{journey.name}".

Spawn these teammates, each with a different creative constraint:
- "Minimalist" - Design the simplest possible approach. Fewest screens, fewest clicks.
- "Power User" - Design for maximum capability. Dashboards, shortcuts, bulk actions.
- "Mobile-First" - Design as if the primary device is a phone. Thumb-friendly, progressive disclosure.
- "Wizard" - Design as a step-by-step guided flow. Hold the user's hand.
- "Search-First" - Design around a search/filter paradigm. Find first, act second.

Use Sonnet for each teammate.

Each teammate should:
1. Read journeys.json and user-stories.json for context
2. Design ONE sketch following their creative constraint
3. Save their sketch to docs/design-sprint/sketches/{journey-id}-{number}-{approach-name}.md
4. Include: approach name, core idea, flow diagram, ASCII wireframes, trade-offs

Teammates should NOT read each other's sketches until all are complete.
```

### Why Agent Teams Improve Divergence

| Single Agent | Agent Teams |
|:-------------|:------------|
| Same model generates all options sequentially | Each option from an independent context window |
| Later sketches influenced by earlier ones (anchoring bias) | No cross-contamination — each teammate starts fresh |
| Tends toward variations on a theme | Genuinely different approaches from different "minds" |
| Creative constraints applied via prompt only | Creative constraints + separate contexts = deeper divergence |

### Creative Constraint Rationale

The constraint set is designed to push exploration across multiple UX dimensions:

| Constraint | Pushes Toward | Prevents |
|:-----------|:-------------|:---------|
| Minimalist | Simplicity, essential features | Feature bloat |
| Power User | Capability, efficiency | Over-simplification |
| Mobile-First | Responsiveness, progressive disclosure | Desktop-only thinking |
| Wizard | Guided experience, low learning curve | Assumption that users know the domain |
| Search-First | Discovery, information architecture | Linear-only navigation |

Adjust constraints based on the domain. For example, replace "Mobile-First" with "Keyboard-First" for developer tools, or "Dashboard-First" for analytics products.

### Model Recommendations

- **Team lead:** Opus 4.6 (coordinates, ensures output quality)
- **Sketch teammates:** Sonnet 4.6 (creative work at lower cost per agent)
- **Effort level:** `high` for teammates (creative ideation benefits from deeper thinking)

---

## Mode B: Single Agent Sketching (Fallback)

When Agent Teams are unavailable, a single agent generates all sketches sequentially.

### Divergent Thinking Rules

1. **No judgment during generation** - Bad ideas are fine
2. **Quantity over quality** - Generate many, filter later
3. **Explore extremes** - What if we did the opposite?
4. **Steal shamelessly** - Reference existing products
5. **Vary the entry point** - Start from different user states (new user, power user, error recovery)

### Process

For each prototyped journey:
1. Read journey stories and stakeholder context
2. Generate Sketch 01 (most conventional approach)
3. Generate Sketch 02 (opposite philosophy to Sketch 01)
4. Generate Sketch 03 (steal from a successful product in a different domain)
5. Optionally generate Sketches 04-05 (explore remaining extremes)

---

## Completion Criteria

- 3-5 sketches per prototyped journey
- Each sketch has: approach name, core idea, flow, wireframes, trade-offs
- Sketches saved to `docs/design-sprint/sketches/`
- If using Agent Teams: each sketch from a different teammate

## Next Phase

Proceed to Phase 5: Debate and Decide (`phases/debate-and-decide.md`)
