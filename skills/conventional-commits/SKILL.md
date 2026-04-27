---
name: conventional-commits
description: Create or validate a git commit message following the Conventional Commits v1.0.0 specification. Use when the user wants to commit staged changes, asks for help writing a commit message, or wants to check if a commit message is spec-compliant.
version: 1.0.0
argument-hint: [commit-message-to-validate]
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*), Bash(git commit:*)
disable-model-invocation: true
---

# Conventional Commits

Write spec-compliant commit messages for staged changes, or validate a message you provide.

## Arguments

User invoked this skill with: $ARGUMENTS

- If `$ARGUMENTS` is **non-empty**: treat it as a commit message to validate. Run the validation checklist and report pass/fail. Do NOT run `git commit`.
- If `$ARGUMENTS` is **empty**: run the full analyze-and-commit workflow below.

---

## Live Context

Before doing anything else, read:

- Staged diff: !`git diff --staged`
- Working tree status: !`git status --short`
- Last 5 commits (for scope/style reference): !`git log --oneline -5`

---

## Commit Message Format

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
| `build` | Build system or external dependency changes | none |
| `chore` | Maintenance tasks, no production code change | none |
| `ci` | CI/CD configuration changes | none |
| `docs` | Documentation only | none |
| `style` | Formatting, whitespace — no logic change | none |
| `refactor` | Code restructure, no behavior change | none |
| `perf` | Performance improvement | none |
| `test` | Adding or fixing tests | none |

### Breaking Changes

Two equivalent ways to mark a breaking change (MAJOR SemVer bump):

1. Append `!` after type/scope: `feat!: remove deprecated API`
2. Add a `BREAKING CHANGE:` footer (see Footers below)

Both can be used together. Prefer `!` for visibility; always add the footer when migration guidance is needed.

### Scope

Optional. A noun in parentheses describing the affected part of the codebase:

```
feat(auth): add OAuth2 support
fix(parser): handle empty input
```

Match scope names already in use (check the last 5 commits). Omit scope if the change is cross-cutting.

### Description Rules

- Imperative mood: "add feature" not "added" or "adds"
- Lowercase first letter
- No trailing period
- 72 characters or fewer on the first line (50 is ideal)

### Body

- Separate from description by a blank line
- Explain the *why*, not the *what*
- Wrap lines at 72 characters

### Footers

Format: `Token: value` or `Token #value`

```
Reviewed-by: Alice <alice@example.com>
Fixes #123
BREAKING CHANGE: `config.timeout` removed; use `config.timeoutMs`
```

- Footer block is separated from body (or description if no body) by a blank line
- `BREAKING CHANGE` MUST be uppercase; `BREAKING-CHANGE` is an accepted synonym
- `BREAKING CHANGE` value must be a non-empty description of what broke and how to migrate

---

## Workflow: Analyze and Commit

Run this workflow when `$ARGUMENTS` is empty.

### Step 1 — Check for staged changes

If `git diff --staged` is empty, stop and tell the user:

> No staged changes found. Stage files with `git add` before running `/conventional-commits`.

### Step 2 — Analyze the diff

Determine:

- **type**: Use the type table. Ask yourself: does this expose new user-visible capability? → `feat`. Does it fix broken behavior? → `fix`. Documentation only? → `docs`. Etc.
- **scope**: Is there a clear module or file group? Use it. If the change spans many unrelated areas, omit scope. Look at the last 5 commits for naming patterns.
- **description**: One imperative-mood phrase summarizing the change in ≤72 characters.
- **breaking?**: Does the diff remove or change a public API, config key, CLI flag, or behavior that callers depend on? If yes, use `!` and add a `BREAKING CHANGE:` footer with migration instructions.
- **body needed?**: Is the *why* non-obvious from the description? Draft a concise body.

### Step 3 — Present proposal

Show the proposed commit message in a code block. Include SemVer impact. Example:

```
feat(auth): add JWT refresh token rotation

Rotate refresh tokens on each use to limit blast radius of token theft.
Old tokens are invalidated immediately on rotation.

SemVer impact: MINOR (new feature)
```

Then ask:

> Looks good? Reply **yes** to commit, or tell me what to change.

### Step 4 — Confirm or adjust

- **User says yes** (or any affirmative): proceed to Step 5.
- **User requests changes**: apply them, validate against the checklist, show the revised message, and ask for confirmation again.

Do NOT commit without explicit user confirmation.

### Step 5 — Commit

Run:

```
git commit -m "<finalized message>"
```

Report the output (commit hash and summary line).

---

## Workflow: Validate a Message

Run this workflow when `$ARGUMENTS` is non-empty.

Treat `$ARGUMENTS` as the commit message to validate. Run every item in the checklist below.

For each failure: show the rule violated and a concrete fix suggestion.

**Final summary:**

- PASS: "This message is spec-compliant."
- FAIL: List each violation with a suggested correction. Offer to rewrite the message.

---

## Validation Checklist

Apply in both workflows before proposing or confirming a message.

**Structure**
- [ ] First line matches `<type>[scope]: <description>` (type required, scope optional)
- [ ] Type is one of: `feat`, `fix`, `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`
- [ ] Scope, if present, is wrapped in parentheses immediately after type
- [ ] Colon and space (`: `) immediately follow type+scope
- [ ] Description is present and non-empty

**Description line**
- [ ] Starts with a lowercase letter
- [ ] Uses imperative mood (not past tense "added", not third-person "adds")
- [ ] No trailing period
- [ ] First line is 72 characters or fewer

**Body (if present)**
- [ ] Blank line separates description from body
- [ ] Lines are wrapped at 72 characters

**Footers (if present)**
- [ ] Blank line separates body (or description if no body) from footer block
- [ ] Each footer is `Token: value` or `Token #value`
- [ ] `BREAKING CHANGE` footer is present when the change removes or alters a public contract
- [ ] `BREAKING CHANGE` value is a non-empty description with migration guidance

**Breaking change markers**
- [ ] If `!` is used: syntax is valid (e.g., `feat!:`, `fix(api)!:`)
- [ ] `!` and `BREAKING CHANGE` footer may coexist — both are valid together

---

## Examples

**Simple feature:**
```
feat(ui): add dark mode toggle
```

**Bug fix with issue reference:**
```
fix(parser): handle empty input without throwing

Previously, passing an empty string caused an uncaught TypeError
at the tokenizer boundary.

Fixes #42
```

**Breaking change:**
```
feat(config)!: rename timeout to timeoutMs

BREAKING CHANGE: The `timeout` config key is removed.
Rename it to `timeoutMs` in all config files.
```

**Chore with no scope:**
```
chore: update dependencies to latest patch versions
```

**Refactor with body:**
```
refactor(db): extract query builder into separate module

The query builder was embedded in the repository layer, making it
hard to unit test. This extracts it so it can be tested in isolation.
```

**CI change:**
```
ci: add GitHub Actions workflow for automated releases
```

**Performance improvement:**
```
perf(renderer): replace O(n²) diff with Myers algorithm
```

---

## Spec Reference

Full specification: https://www.conventionalcommits.org/en/v1.0.0/
Source: https://github.com/conventional-commits/conventionalcommits.org
