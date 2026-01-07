# Contributing to Design Sprint Skills

Thank you for your interest in contributing to the Design Sprint Skills Framework. This document provides guidelines for contributing.

## How to Report Issues

### Bug Reports

If you encounter a bug, please open an issue with:

1. **Description** - Clear, concise description of the bug
2. **Steps to Reproduce** - Numbered steps to recreate the issue
3. **Expected Behavior** - What should happen
4. **Actual Behavior** - What actually happens
5. **Environment** - Claude Code version, OS, relevant configuration
6. **Screenshots/Logs** - If applicable

**Example:**

```
## Bug: Phase detection fails when sketches directory is empty

### Steps to Reproduce
1. Complete phases 1-3
2. Create empty `docs/design-sprint/sketches/` directory
3. Run design-sprint skill

### Expected Behavior
Should route to Phase 4: sketch-options

### Actual Behavior
Routes to Phase 5: debate-and-decide (skips sketching)

### Environment
- Claude Code: 1.0.0
- macOS 14.2
```

### Feature Requests

For new features or enhancements:

1. **Use Case** - Describe the problem you're trying to solve
2. **Proposed Solution** - How you envision the feature working
3. **Alternatives Considered** - Other approaches you've thought about
4. **Impact** - Which phases or artifacts would be affected

### Questions

For questions about usage or design decisions:

1. Check existing documentation first
2. Search closed issues for similar questions
3. If still unclear, open an issue with the `question` label

## How to Submit Improvements

### Setting Up for Development

1. Fork the repository
2. Clone your fork locally
3. Install the skills to your Claude Code environment:
   ```bash
   cp -r .claude/skills/design-sprint/* ~/.claude/skills/design-sprint/
   ```

### Making Changes

1. **Create a branch** - Use descriptive names:
   - `fix/phase-detection-empty-sketches`
   - `feature/add-security-expert`
   - `docs/clarify-artifact-flow`

2. **Make focused changes** - One logical change per commit

3. **Test your changes** - Run through a complete sprint to verify

4. **Update documentation** - If your change affects usage

### Commit Messages

Use clear, descriptive commit messages:

```
fix: handle empty sketches directory in phase detection

The orchestrator now checks for sketch files, not just directory
existence. This prevents skipping Phase 4 when the directory
exists but is empty.

Fixes #42
```

Format:
- **Type:** `fix`, `feat`, `docs`, `refactor`, `test`
- **Subject:** Imperative mood, <50 characters
- **Body:** Explain what and why (not how)

### Pull Requests

1. **Fill out the PR template** completely
2. **Reference related issues** with `Fixes #XX` or `Relates to #XX`
3. **Keep PRs focused** - One feature or fix per PR
4. **Respond to feedback** promptly

**PR Checklist:**
- [ ] Tested with a complete sprint run
- [ ] Documentation updated if needed
- [ ] No breaking changes to artifact schemas
- [ ] Commit messages follow conventions

### What We're Looking For

**High-value contributions:**
- Bug fixes with tests/reproduction steps
- Documentation improvements
- New expert subagent types
- Phase improvements based on real usage
- Performance optimizations

**Lower priority:**
- Major architectural changes (discuss first)
- New artifact types (discuss first)
- Alternative prototype technologies (discuss first)

## Code of Conduct

### Our Standards

We are committed to providing a welcoming and inclusive environment. All participants are expected to:

- **Be respectful** - Treat everyone with respect and consideration
- **Be constructive** - Focus on what is best for the community
- **Be collaborative** - Work together toward shared goals
- **Be patient** - Remember that everyone has different experience levels

### Unacceptable Behavior

- Harassment, discrimination, or derogatory comments
- Personal attacks or inflammatory language
- Publishing others' private information
- Other conduct inappropriate for a professional setting

### Enforcement

Project maintainers will address violations by:

1. Warning the offender
2. Temporary ban from project spaces
3. Permanent ban for repeated or severe violations

Report violations by contacting the project maintainers.

## Style Guidelines

### Markdown Files (Skills, Documentation)

- Use ATX-style headers (`#`, `##`, `###`)
- One sentence per line for easier diffs
- Code blocks with language identifiers
- Tables for structured comparisons

### JSON Artifacts

- 2-space indentation
- Keys in camelCase
- Arrays on multiple lines when >3 items
- Include `$schema` reference where applicable

### Phase Skills

- Start with `## Trigger` section
- Include `## Process` with numbered steps
- End with `## Completion Criteria` checklist
- Reference next phase explicitly

## License

By contributing, you agree that your contributions will be licensed under the same MIT License that covers this project.

## Questions?

If you have questions about contributing that aren't answered here, please open an issue with the `question` label.

---

Thank you for helping improve the Design Sprint Skills Framework!
