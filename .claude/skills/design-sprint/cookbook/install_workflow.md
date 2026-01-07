---
model: opus
description: Interactive workflow to install the Design Sprint skill
---

# Install Design Sprint Skill

Guide the user through installing the Design Sprint skill to their personal Claude Code skills directory.

## Variables

SKILL_SOURCE: .claude/skills/design-sprint
TARGET_DIR: ~/.claude/skills/design-sprint

## Instructions

- Use AskUserQuestion at decision points
- Check for existing installation before copying
- Verify installation after copying
- Provide clear next steps

## Workflow

### Step 1: Check for Existing Installation

1. Check if TARGET_DIR already exists:
```bash
test -d ~/.claude/skills/design-sprint && echo "EXISTS" || echo "NOT_FOUND"
```

2. **If EXISTS**: Use AskUserQuestion:
```
Question: "Design Sprint skill already installed at ~/.claude/skills/design-sprint. How would you like to proceed?"
Options:
- Overwrite (replace with latest version)
- Skip (keep existing installation)
```

3. **If Skip**: Report "Installation skipped. Existing skill preserved." and exit.

### Step 2: Install Skill Files

4. Create target directory:
```bash
mkdir -p ~/.claude/skills/design-sprint/phases
mkdir -p ~/.claude/skills/design-sprint/templates
mkdir -p ~/.claude/skills/design-sprint/cookbook
```

5. Copy skill files:
```bash
cp .claude/skills/design-sprint/SKILL.md ~/.claude/skills/design-sprint/
cp .claude/skills/design-sprint/phases/*.md ~/.claude/skills/design-sprint/phases/
cp .claude/skills/design-sprint/templates/*.json ~/.claude/skills/design-sprint/templates/
cp .claude/skills/design-sprint/cookbook/*.md ~/.claude/skills/design-sprint/cookbook/
```

### Step 3: Verify Installation

6. Verify files were copied:
```bash
ls -la ~/.claude/skills/design-sprint/
ls ~/.claude/skills/design-sprint/phases/
ls ~/.claude/skills/design-sprint/templates/
```

7. Count files to confirm:
```bash
find ~/.claude/skills/design-sprint -type f | wc -l
```

Expected: 14 files (1 SKILL.md + 8 phases + 5 templates + 1 cookbook)

### Step 4: Restart Reminder

8. **IMPORTANT**: Tell the user:

> **Restart Claude Code for the skill to be discovered.**

## Report

Present the installation summary:

---

## Design Sprint Skill Installed

**Location:** `~/.claude/skills/design-sprint/`

### Files Installed
- `SKILL.md` - Main orchestrator skill
- `phases/` - 8 phase skills (define-stakeholders through generate-summary)
- `templates/` - 5 JSON schemas (stakeholder, user-story, journey, decisions, validation)

### IMPORTANT

**Restart Claude Code for the skill to be discovered.**

### Usage

After restart, start a design sprint by saying:
```
/design-sprint
```

Or simply:
```
I want to run a design sprint for [your feature]
```

### What It Does

The Design Sprint skill guides you through 8 phases:
1. Define Stakeholders
2. Write User Stories
3. Group Journeys
4. Sketch Options
5. Debate & Decide (multi-agent)
6. Generate Prototype
7. Validate Prototype
8. Generate Summary

Each phase produces structured JSON artifacts that feed into implementation planning.

---
