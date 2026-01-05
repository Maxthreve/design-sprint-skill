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
