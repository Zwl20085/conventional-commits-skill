# conventional-commits-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-%23FE5196?logo=conventionalcommits&logoColor=white)](https://conventionalcommits.org)

A [Claude Code](https://claude.ai/code) skill that writes and validates [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) messages.

## What it does

- Reads your staged diff and proposes a spec-compliant commit message
- Waits for your confirmation before running `git commit`
- Validates a message you provide and explains every violation
- Matches your repo's existing scope naming conventions automatically

## Installation

**Option 1 — Copy manually**

```bash
mkdir -p ~/.claude/skills/conventional-commits
curl -fsSL https://raw.githubusercontent.com/Zwl20085/conventional-commits-skill/main/skills/conventional-commits/SKILL.md \
  -o ~/.claude/skills/conventional-commits/SKILL.md
```

**Option 2 — Clone and symlink**

```bash
git clone https://github.com/Zwl20085/conventional-commits-skill.git
mkdir -p ~/.claude/skills
ln -s "$(pwd)/conventional-commits-skill/skills/conventional-commits" ~/.claude/skills/conventional-commits
```

Restart Claude Code after installation.

## Usage

### Commit staged changes

Stage your files, then invoke the skill:

```
/conventional-commits
```

Claude reads the diff, proposes a message, and waits for your confirmation before committing.

### Validate an existing message

```
/conventional-commits "feat(api): added pagination support"
```

Claude checks the message against the full spec and reports each violation with a suggested fix.

## Conventional Commits format

```
<type>[optional scope]: <description>

[optional body]

[optional footers]
```

### Types

| Type | When to use | SemVer impact |
|------|-------------|---------------|
| `feat` | New feature visible to users | MINOR |
| `fix` | Bug fix visible to users | PATCH |
| `build` | Build system or dependency changes | none |
| `chore` | Maintenance, no production code change | none |
| `ci` | CI/CD configuration changes | none |
| `docs` | Documentation only | none |
| `style` | Formatting/whitespace, no logic change | none |
| `refactor` | Code restructure, no behavior change | none |
| `perf` | Performance improvement | none |
| `test` | Adding or fixing tests | none |

### Breaking changes

Append `!` to the type or add a `BREAKING CHANGE:` footer (or both):

```
feat(api)!: remove v1 endpoints

BREAKING CHANGE: All /api/v1/* endpoints are removed.
Migrate to /api/v2/* equivalents.
```

Breaking changes trigger a **MAJOR** version bump.

## Examples

```
feat(auth): add OAuth2 login with GitHub
```

```
fix: prevent crash on empty user list

Fixes #99
```

```
feat(config)!: rename timeout to timeoutMs

BREAKING CHANGE: Replace `timeout` with `timeoutMs` in all config files.
```

```
docs: add installation instructions for Windows
```

```
chore: bump eslint to 9.x
```

```
refactor(db): extract query builder into separate module
```

## Requirements

- [Claude Code](https://claude.ai/code) (any recent version)
- A git repository with staged changes (for the commit workflow)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).

## Spec reference

This skill implements the **Conventional Commits v1.0.0** specification.

- Spec website: https://www.conventionalcommits.org/en/v1.0.0/
- Spec source: https://github.com/conventional-commits/conventionalcommits.org
