 # Git Workflow & Branching Guidelines

## Branch Naming Conventions

### General Rules
- Use lowercase letters with hyphens (-) to separate words
- Avoid special characters or spaces
- Branch names should be short, descriptive, and meaningful
- Prefix branches with the type of work being done

### Branch Name Format
```
<type>/<scope>/<description>
```

### Common TypesX
| Type | Usage | Example |
|------|-------|---------|
| `feat` | New feature or enhancement | `feat/frontend/user-login` |
| `fix` | Bug fixes | `bugfix/profile-page-crash` |
| `hotfix` | Urgent fix on production | `hotfix/payment-timeout` |
| `release` | Preparing a release version | `release/v1.2.0` |
| `docs` | Documentation updates | `docs/api-guidelines` |
| `chore` | Maintenance, config, dependencies | `chore/update-dockerfile` |
| `refactor` | Code restructuring (no behavior change) | `refactor/optimize-queries` |
| `test` | Testing updates | `test/add-auth-tests` |

### Scope Examples
#### Feature Branches
```
feat/frontend/<feature-name>-<additional-details>
feat/backend/<feature-name>-<additional-details>
feat/fullstack/<feature-name>-<additional-details>
```

**Examples:**
- `feat/frontend/components-modal-dialog`
- `feat/backend/api-user-profile`
- `feat/fullstack/authentication-flow`

#### Fix Branches
```
fix/frontend/<bug-name>
fix/backend/<bug-name>
```

---

## Commit Message Guidelines

### Structure
```
<type>(optional-scope): <short summary>
<BLANK LINE>
(optional longer description)
```

### Example
```
feat(auth): add JWT-based login

Added JWT authentication to replace session-based login.
This improves scalability for mobile and web clients.
```

### Commit Types
| Type | Usage | Example |
|------|-------|---------|
| `feat` | A new feature | `feat(profile): add skin profile editing` |
| `fix` | A bug fix | `fix(db): resolve null foreign key error` |
| `docs` | Documentation changes only | `docs: update API usage in README` |
| `style` | Code style change (formatting only, no logic change) | `style: reformat code with Prettier` |
| `refactor` | Code refactor without feature/bug | `refactor(auth): simplify login flow` |
| `test` | Adding/updating tests | `test: add unit tests for skin parser` |
| `chore` | Maintenance tasks (configs, build, deps) | `chore: update dependencies` |
| `perf` | Performance improvements | `perf(query): optimize recommendation SQL` |
| `ci` | CI/CD configuration changes | `ci: fix GitHub Actions deploy job` |
| `merge` | A merge from one branch into another | `merge: feature/ai into main` |

### Best Practices
- ✅ Use present tense → "add" not "added"
- ✅ Keep the subject ≤ 50 characters
- ✅ Wrap longer body lines at 72 characters
- ✅ Use the body to explain why, not just what
- ✅ Reference issues/tickets when possible → `fix: handle null profile (HUB-31)`

### Good Examples
- `feat(api): implement product recommendations`
- `fix(ui): correct login button alignment`
- `docs: add setup instructions for VM`
- `refactor(db): extract queries to repository layer`

---

## Git Workflow

### Daily Workflow
1. **Daily Updates** (`daily-update` branch)
   - Purpose: Track what's done each day to track productivity and time allocation per feature
   - Requirement: Mandatory daily log (short is fine)
   - Format:
     ```
     <Your name>
     - Work item 1
     - Work item 2
     ```
   - Example:
     ```
     Sandee
     - Figma design for Landing page
     - API endpoint for user profile
     ```

### Weekly Workflow
2. **Weekly Updates** (after team sync)
   - Purpose: Document detailed progress, blockers, and alignment after weekly meeting
   - Requirement: Honest, detailed updates for team alignment (important for coordination since team is new)
   - Share:
     - What was completed
     - What's in progress
     - Blockers or concerns
     - Next week's plan

---

## Pull Request & Merge Rules

### Required Workflow
- ✅ **Never push directly to `main`** — All changes must go through PR
- ✅ **Require code review** — At least 1 approval from remaining team member(s)
- ✅ **Delete branch after merge** — Keep repo clean after every merge
- ✅ **Daily updates** — Keep daily-update branch updated

### PR Process
1. Create feature/fix branch from latest `main`
2. Push commits following commit message guidelines
3. Create PR with descriptive title and description
4. Request review from team member(s)
5. Address review comments
6. Once approved, merge to `main`
7. Delete the feature branch immediately

---

## Best Practices

### Branch Names
- ✅ Keep names short but descriptive
- ✅ Use present tense (`add-login`, not `added-login`)
- ✅ Include issue/ticket ID if available (e.g., `feat/HUB-31-signup-flow`)
- ❌ Don't use spaces: `feature new login`
- ❌ Don't use uppercase: `Feature/Login`
- ❌ Don't be too vague: `fix` or `test`

### Commits
- ✅ Write meaningful commit messages
- ✅ Keep commits atomic (one logical change per commit)
- ✅ Commit frequently, push regularly
- ❌ Don't commit directly to `main`
- ❌ Don't mix multiple features in one commit

### Code Quality
- ✅ Run tests locally before pushing
- ✅ Request review when ready
- ✅ Respond to feedback promptly
- ✅ Keep PRs reasonably sized (easier to review)

---

## Quick Checklist

Before pushing:
- [ ] Branch name follows conventions
- [ ] Commit messages are descriptive
- [ ] Code follows project style guide
- [ ] Tests pass locally
- [ ] Daily update logged

Before merging:
- [ ] PR has at least 1 approval
- [ ] All CI/CD checks pass
- [ ] No conflicts with `main`
- [ ] Branch will be deleted after merge

---

*Last updated: August 2026*
