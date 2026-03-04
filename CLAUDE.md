# CLAUDE.md

## Project Overview

This is a Claude Code skill that orchestrates condensed Google Ventures design sprints. It uses an orchestrator-worker pattern with 8 phase skills, multi-agent debate, and throwaway prototypes.

## Repository Structure

- `.claude/skills/design-sprint/` - The skill itself (SKILL.md orchestrator + 8 phases + templates + cookbook)
- `.claude/commands/install.md` - `/install` slash command
- `examples/inventory-app/` - Complete example sprint output
- `docs/` - Architecture docs, research foundations, session notes

## Working on the Skill

The skill files are markdown prompts, not code. Changes should:

- Keep each phase file focused on a single phase
- Maintain explicit trigger conditions and completion criteria
- Reference artifacts by full path relative to `docs/design-sprint/`
- Keep JSON schemas in `templates/` in sync with phase output formats

## Testing Changes

There are no automated tests. To validate changes:

1. Install the skill: `cp -r .claude/skills/design-sprint ~/.claude/skills/`
2. Start a new Claude Code session
3. Run `/design-sprint` in a test project
4. Verify the modified phase produces correct artifacts

## Example Data

The `examples/inventory-app/` directory contains a complete sprint output. When modifying schemas or output formats, update the example data to match.

## Error Recovery

Users can redo any phase by deleting its output artifact from `docs/design-sprint/` and re-running `/design-sprint`. The orchestrator uses artifact-based state detection, so removing an artifact resets to that phase.
