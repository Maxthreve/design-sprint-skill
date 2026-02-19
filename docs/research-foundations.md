# Research Foundations

This document provides full citations and explains how academic research informs the Design Sprint Skills Framework.

## Primary Research Sources

### 1. ChatEval: Multi-Agent Debate for Evaluation

**Citation:**
> Chan, C. M., Chen, W., Su, Y., Yu, J., Xue, W., Zhang, S., Fu, J., & Liu, Z. (2024). ChatEval: Towards Better LLM-based Evaluators through Multi-Agent Debate. *International Conference on Learning Representations (ICLR 2024)*.

**Paper:** https://arxiv.org/abs/2308.07201

**Repository:** https://github.com/chanchimin/ChatEval

#### Key Findings

1. **Diverse personas outperform single evaluators** - Multi-agent systems with different "personalities" catch issues that homogeneous evaluators miss.

2. **Debate improves evaluation quality** - When agents critique each other's assessments, the final evaluation is more thorough than any single agent's initial response.

3. **Role assignment matters** - Explicitly assigning roles (e.g., "You are a QA engineer") produces more focused, relevant feedback than generic prompts.

4. **Brief exchanges are sufficient** - Extended debates show diminishing returns; 2-3 rounds capture most value.

#### Application in This Framework

The **Debate and Decide** phase (Phase 5) directly implements ChatEval patterns:

| ChatEval Principle | Framework Implementation |
|-------------------|--------------------------|
| Diverse personas | Stakeholder + Expert subagents with distinct prompts |
| Multi-agent debate | Round 1 (initial reactions) + Round 2 (responses) |
| Role assignment | Explicit persona definitions in agent prompts |
| Brief rounds | Maximum 2 debate rounds to prevent cost spiral |
| Human final judge | AI debates, human makes final decision |

The framework extends ChatEval by:
- Dynamically generating stakeholder agents from captured profiles
- Constraining experts to "concerns only" (no endorsements)
- Saving full transcripts for audit and learning

---

### 2. Google Ventures Design Sprint

**Citation:**
> Knapp, J., Zeratsky, J., & Kowitz, B. (2016). *Sprint: How to Solve Big Problems and Test New Ideas in Just Five Days*. Simon & Schuster.

**Book:** https://www.thesprintbook.com/

**GV Guide:** https://www.gv.com/sprint/

#### The Original 5-Day Process

| Day | Activity | Output |
|-----|----------|--------|
| Monday | Map | Problem definition, target |
| Tuesday | Sketch | Individual solution sketches |
| Wednesday | Decide | Vote, storyboard winner |
| Thursday | Prototype | Realistic facade |
| Friday | Test | Customer interviews |

#### Key Principles

1. **Time-boxed creativity** - Constraints force decisions and prevent analysis paralysis.

2. **Diverge then converge** - Generate many options before narrowing to one.

3. **Prototype before building** - Test assumptions cheaply before expensive implementation.

4. **Real feedback over opinions** - Test with actual users, not internal debates.

5. **Decider authority** - One person (the Decider) makes final calls to prevent deadlock.

#### Adaptations for Solo Developers with AI

The framework condenses and adapts the 5-day sprint for solo developers using Claude:

| GV Sprint | Framework Adaptation |
|-----------|---------------------|
| Team brainstorming | Claude facilitates stakeholder discovery |
| Individual sketching | Claude generates 3-5 divergent options |
| Dot voting | Multi-agent debate surfaces tradeoffs |
| Human Decider | Human reviews debate transcript, decides |
| High-fidelity prototype | Intentionally ugly React prototype |
| Customer interviews | Structured validation with subagent review |

**Key change:** The original sprint requires 4-7 people. This framework enables one developer + Claude to run an equivalent process by using AI to represent stakeholder perspectives and provide expert critique.

---

### 3. Anthropic Multi-Agent Research

**Citation:**
> Anthropic. (2025). Building Effective Agents. *Anthropic Research*.

**Guide:** https://docs.anthropic.com/en/docs/build-with-claude/agentic

**Cookbook:** https://github.com/anthropics/anthropic-cookbook/tree/main/misc/prompt_caching

#### Key Patterns

##### Orchestrator-Worker Pattern

```
Orchestrator (central LLM) dynamically breaks down tasks,
delegates to worker LLMs, and synthesizes results.
```

**When to use:** Complex tasks requiring different expertise or parallel processing.

**This framework's implementation:**
- `SKILL.md` acts as orchestrator (lightweight, routes only)
- `phases/*.md` act as workers (specialized, produce artifacts)
- Artifacts are the "synthesis" - structured outputs that flow forward

##### Prompt Chaining

```
Breaking a task into a sequence of steps, where each LLM call
processes the output of the previous one.
```

**This framework's implementation:**
- Each phase produces an artifact
- Next phase consumes previous artifacts
- Clear handoff points between phases

##### Evaluator-Optimizer Pattern

```
One LLM generates, another evaluates, iterate until quality threshold.
```

**This framework's implementation:**
- Phase 4 (Sketch) generates options
- Phase 5 (Debate) evaluates via multi-agent critique
- Human selects based on evaluation
- Phase 7 (Validate) is final evaluation gate

#### Recommended Practices Applied

| Anthropic Recommendation | Framework Implementation |
|-------------------------|--------------------------|
| Keep orchestrator simple | SKILL.md is <100 lines, routes only |
| Clear task boundaries | Each phase has explicit trigger and output |
| Preserve human authority | Human makes final decisions, AI advises |
| Structured outputs | JSON artifacts with schemas |
| Explicit handoffs | Phase detection via artifact existence |

---

### 4. Claude 4.6 Agent Teams

**Citation:**
> Anthropic. (2026). Orchestrate teams of Claude Code sessions. *Claude Code Documentation*.

**Documentation:** https://code.claude.com/docs/en/agent-teams

**Release:** https://www.anthropic.com/news/claude-opus-4-6

#### Key Capabilities

1. **Direct inter-agent communication** - Unlike subagents that only report back to a main agent, Agent Teams teammates message each other directly, enabling genuine collaboration and debate.

2. **Shared task lists** - All agents can see task status and claim available work, enabling self-coordination without bottleneck routing through a lead.

3. **Independent context windows** - Each teammate operates in its own context window, preventing cross-contamination during divergent tasks (like sketch generation) while enabling rich communication during convergent tasks (like debate).

4. **Model mixing** - Team leads can use Opus 4.6 for deep reasoning while teammates use Sonnet 4.6 for focused work at lower cost. This enables cost-effective multi-agent workflows.

5. **Effort levels** - Claude 4.6 introduces four effort levels (`low`, `medium`, `high`, `max`), enabling per-agent effort tuning to balance quality against token spend.

#### Application in This Framework

Agent Teams are applied in three phases where multi-agent collaboration adds measurable value:

| Phase | Agent Teams Usage | Why It Helps |
|-------|-------------------|-------------|
| 4. Sketch Options | Each teammate sketches with a different creative constraint | Eliminates anchoring bias — independent contexts produce genuinely different designs |
| 5. Debate & Decide | Stakeholder + expert teammates debate directly | Real cross-agent dialogue vs simulated rounds with pasted responses |
| 7. Validate | Reviewers share and build on each other's findings | Cross-pollinated validation — one finding triggers investigation by others |

The framework extends Agent Teams patterns by:
- Using creative constraints (Minimalist, Power User, Mobile-First, etc.) to maximize sketch divergence
- Assigning word limits and "concerns only" instructions to keep debate focused
- Having the lead compile formal debate transcripts from organic teammate exchanges
- Falling back to subagents when Agent Teams are unavailable

#### Relationship to ChatEval Research

Agent Teams provide the infrastructure that ChatEval's multi-agent debate pattern theorized about:

| ChatEval Principle | Subagent Implementation | Agent Teams Implementation |
|:-------------------|:------------------------|:--------------------------|
| Diverse personas | Different prompts, same mediation | Different contexts, direct communication |
| Multi-round debate | Lead manually routes responses | Agents debate naturally, follow up on points |
| Brief exchanges | Hard-capped at 2 rounds | Natural convergence — debate ends when concerns are surfaced |
| Role assignment | Explicit in prompt | Explicit in prompt + independent context reinforces role |

#### Opus 4.6 vs Sonnet 4.6 for Agent Roles

Sonnet 4.6 scores within 1.2 percentage points of Opus 4.6 on SWE-bench Verified while costing 5x less. This enables a cost-effective tiering strategy:

- **Opus 4.6** for team leads (synthesis, moderation, deep reasoning)
- **Sonnet 4.6** for teammates (critique, sketching, focused review)
- **Effort `medium`** for teammates, `high` for leads

---

## Secondary Research Influences

### AgentOrchestra: Hierarchical Task Decomposition

**Citation:**
> Research on hierarchical planning agents for complex task decomposition.

**Influence:** The framework's phase structure mirrors hierarchical decomposition - the sprint goal is broken into phases, phases into artifacts, artifacts into specific questions/tasks.

### Claude Skills Best Practices

**Source:** Claude Code documentation and community patterns.

**Key practices applied:**

1. **Progressive disclosure** - SKILL.md provides overview, phases provide detail
2. **Flat namespace** - All skills in `~/.claude/skills/`, no nesting
3. **<500 line skills** - Each skill file stays focused and readable
4. **Artifact-based state** - No separate state management needed

---

## Research Synthesis: Why This Design Works

### Problem: Requirements Discovery is Hard

Traditional approaches fail because:
- Stakeholders don't know what they want until they see it
- Edge cases emerge during implementation (too late)
- Developers build what they understand, not what users need

### Solution: Design as Discovery Tool

This framework treats **design as a research methodology**:

1. **Stakeholder interviews** surface who cares and why
2. **User stories** formalize needs in testable format
3. **Journeys** reveal natural workflows and dependencies
4. **Sketches** force concrete thinking about solutions
5. **Debate** surfaces concerns from multiple perspectives
6. **Prototypes** make abstract flows clickable and testable
7. **Validation** confirms assumptions before expensive building

### Why AI Agents Help

| Human Limitation | AI Assistance |
|-----------------|---------------|
| Can't roleplay all stakeholders simultaneously | Spawn stakeholder subagents from profiles |
| Expert blind spots | Fixed expert agents cover accessibility, tech, edge cases |
| Confirmation bias | Agents instructed to surface concerns, not endorse |
| Time pressure | AI generates divergent options quickly |
| Context switching | Artifacts preserve full context between sessions |

### Why Humans Remain Essential

| AI Limitation | Human Authority |
|--------------|-----------------|
| No real-world context | Human understands business constraints |
| No accountability | Human owns decisions and outcomes |
| Hallucination risk | Human validates all AI outputs |
| No intuition | Human reads between the lines |
| No skin in the game | Human has motivation to succeed |

---

## Further Reading

### Design Thinking & Sprints
- IDEO. (2015). *The Field Guide to Human-Centered Design*.
- Brown, T. (2009). *Change by Design*. HarperBusiness.

### Multi-Agent Systems
- Park, J. S., et al. (2023). Generative Agents: Interactive Simulacra of Human Behavior. *UIST 2023*.
- Wu, Q., et al. (2023). AutoGen: Enabling Next-Gen LLM Applications. *Microsoft Research*.

### Prototyping
- Buxton, B. (2007). *Sketching User Experiences*. Morgan Kaufmann.
- Houde, S., & Hill, C. (1997). What do Prototypes Prototype? *Handbook of HCI*.

### AI-Assisted Development
- Anthropic. (2024). Claude's Character. *Anthropic Research*.
- Chen, M., et al. (2021). Evaluating Large Language Models on Code. *OpenAI*.
