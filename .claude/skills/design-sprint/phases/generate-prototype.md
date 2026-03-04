# Phase 6: Generate Prototype

## Trigger

`docs/design-sprint/decisions.json` exists, no `docs/design-sprint/prototype/` directory exists.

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

Prototype lives inside the sprint output directory:

```
docs/design-sprint/prototype/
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

- `docs/design-sprint/prototype/` directory created
- package.json with minimal dependencies
- One component per prototyped journey
- Components implement chosen sketch flows
- README warns about disposal
- `npm install && npm run dev` works

## Next Phase

Proceed to Phase 7: Validate Prototype (`phases/validate-prototype.md`)
