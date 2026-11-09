
# Git Commit Message Guidelines

## 1. Commit Message Convention

All team members **must follow the Conventional Commits format** when committing changes.

### Required Format

```text
<type>(<feature-name>): <short message>
```

Where:
- `type` describes the kind of change.
- `feature-name` identifies the feature, module, or component affected.
- `short message` briefly describes what was changed.

### Examples

```text
feat(authentication): add Google login
feat(dashboard): add budget distribution chart
fix(profile): resolve image upload error
chore(dependencies): update npm packages
refactor(tor): simplify matching algorithm
test(authentication): add login unit tests
docs(api): update endpoint documentation
ci(deployment): update GitHub Actions workflow
```

**Important:** The feature name should be specific enough to identify which part of the project was modified.

---

## 2. Allowed Commit Types

| Type | Usage |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `chore` | Maintenance or dependencies |
| `refactor` | Code restructuring |
| `docs` | Documentation |
| `test` | Add or update tests |
| `style` | Formatting only |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |
| `build` | Build configuration |
| `revert` | Revert a commit |

**Avoid:** `update`, `done`, `final`, `test123`, `fix stuff`.

---

## 3. Commit Message Rules

1. Every commit must start with an approved type.
2. Every commit must include a feature name or scope in parentheses.
3. Use lowercase for the type and feature name.
4. Separate words in feature names with hyphens (`user-profile`).
5. Use a colon followed by one space before the message.
6. Use imperative, present-tense verbs such as `add`, `fix`, `update`, `remove`, or `implement`.
7. Keep the full subject line concise, preferably within 50 characters.
8. Each commit should represent one logical change.
9. Avoid unrelated changes within the same commit.
10. Reference issue or ticket IDs when applicable.

---

## 4. Good vs Bad Commit Messages

| Bad | Good |
|---|---|
| `update code` | `feat(profile): add profile editing` |
| `fix bug` | `fix(auth): handle expired JWT` |
| `added chart` | `feat(dashboard): add category chart` |
| `changes` | `refactor(tor): extract matching logic` |
| `npm update` | `chore(deps): update dependencies` |
| `fix everything` | `fix(api): handle missing TOR data` |

---

## 5. Commit Message Body (Optional)

For complicated changes, add a description explaining the reason behind the change.

### Format

```text
<type>(<feature-name>): <short message>

<optional explanation>
```

### Example

```text
feat(authentication): implement JWT login

Replace session-based authentication with JWT to support
stateless API requests and improve frontend integration.
```

### Best Practices

- Leave one blank line between the subject and body.
- Explain **why** the change was made, not only what changed.
- Wrap body lines at approximately 72 characters.
- Reference related issues or tickets when relevant.

---

## 6. Commit Examples by Scenario

### Adding a New Feature

```bash
git commit -m "feat(dashboard): add category chart"
```

### Fixing a Bug

```bash
git commit -m "fix(auth): handle expired token"
```

### Updating Dependencies

```bash
git commit -m "chore(deps): update npm packages"
```

### Refactoring Code

```bash
git commit -m "refactor(tor): simplify matching logic"
```

### Adding Tests

```bash
git commit -m "test(auth): add login validation tests"
```

### Updating Documentation

```bash
git commit -m "docs(api): document TOR endpoints"
```

---

## 7. Commit Checklist

Before committing:

- [ ] Commit follows `type(feature-name): message`
- [ ] Type is one of the approved commit types
- [ ] Feature name clearly identifies the affected component
- [ ] Message is descriptive and uses present tense
- [ ] Full subject line is concise
- [ ] Commit contains one logical change
- [ ] No credentials, secrets, or unnecessary files are included
- [ ] Relevant tests pass locally

---

**Last updated: November 2026**
