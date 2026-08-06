## Structure of a Commit Message
```
<type>(optional-scope): <short summary>
<BLANK LINE>
(optional longer description)
```
Example
```
feat(auth): add JWT-based login

Added JWT authentication to replace session-based login.
This improves scalability for mobile and web clients.
```

## Commit Types

| Type       | Usage                                                | Example                                    |
| ---------- | ---------------------------------------------------- | ------------------------------------------ |
| `feat`     | A new feature                                        | `feat(profile): add skin profile editing`  |
| `fix`      | A bug fix                                            | `fix(db): resolve null foreign key error`  |
| `docs`     | Documentation changes only                           | `docs: update API usage in README`         |
| `style`    | Code style change (formatting only, no logic change) | `style: reformat code with Prettier`       |
| `refactor` | Code refactor without feature/bug                    | `refactor(auth): simplify login flow`      |
| `test`     | Adding/updating tests                                | `test: add unit tests for skin parser`     |
| `chore`    | Maintenance tasks (configs, build, deps)             | `chore: update dependencies`               |
| `perf`     | Performance improvements                             | `perf(query): optimize recommendation SQL` |
| `ci`       | CI/CD configuration changes                          | `ci: fix GitHub Actions deploy job`        |
| `merge`    | A merge from one branch into another                 | `merge: feature/ai into main`              |

### Best Practices

* Use present tense → “add” not “added”

* Keep the subject ≤ 50 characters

* Wrap longer body lines at 72 characters

* Use the body to explain why, not just what

* Reference issues/tickets when possible → fix: `handle null profile (HUB-31)`

### Good Examples

* `feat(api): implement product recommendations`

* `fix(ui): correct login button alignment`

* `docs: add setup instructions for VM`

* `refactor(db): extract queries to repository layer`