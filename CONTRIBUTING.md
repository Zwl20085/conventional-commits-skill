# Contributing

Thanks for helping improve this skill.

## How to contribute

1. Fork the repository
2. Create a branch: `git checkout -b feat/your-improvement`
3. Make your changes to `skills/conventional-commits/SKILL.md`
4. Test the skill locally (see below)
5. Open a pull request — use a conventional commit message for the PR title

## Testing locally

```bash
# Install the skill from your fork
mkdir -p ~/.claude/skills/conventional-commits
cp skills/conventional-commits/SKILL.md ~/.claude/skills/conventional-commits/SKILL.md

# In any git repo with staged changes, run:
# /conventional-commits

# To test validation mode:
# /conventional-commits "your message here"
```

Restart Claude Code after copying the file to pick up changes.

## What makes a good contribution

- **Clarify ambiguous wording** in the workflow steps or checklist
- **Add examples** for edge cases (multi-paragraph bodies, multiple footers, nested scopes)
- **Fix spec misinterpretations** — always cite the relevant section of the spec
- **Improve the validation checklist** for completeness or accuracy

## What to avoid

- Adding types not in the spec (the spec intentionally keeps the required set small)
- Changing the validation logic without a citation to the spec
- Adding tool calls or side effects beyond what is already listed in `allowed-tools`

## Commit message style

This repo uses Conventional Commits (of course). Use the `/conventional-commits` skill or write messages that follow the format in the README.

## Spec reference

All behavior in this skill must be consistent with:

- https://www.conventionalcommits.org/en/v1.0.0/
- https://github.com/conventional-commits/conventionalcommits.org
