### To keep our repository clean and consistent, please follow these branch naming conventions:

## General Rules

* Use lowercase letters with hyphens (-) to separate words.

* Avoid special characters or spaces.

* Branch names should be short, descriptive, and meaningful.

* Prefix branches with the type of work being done.

## Common Prefixes

| Prefix       | Usage                                                                 | Example                           |
|--------------|----------------------------------------------------------------------|-----------------------------------|
| `feature/`   | New feature or enhancement                                            | `feature/user-login`              |
| `bugfix/`    | Fixing a bug                                                          | `bugfix/profile-page-crash`       |
| `hotfix/`    | Urgent fix on production                                              | `hotfix/payment-gateway-timeout`  |
| `release/`   | Preparing a release version                                           | `release/v1.2.0`                  |
| `docs/`      | Documentation updates                                                 | `docs/api-guidelines`             |
| `chore/`     | Maintenance tasks (config, dependencies, CI/CD)                       | `chore/update-dockerfile`         |
| `experiment/`| Trial code or spikes (may not be merged)                              | `experiment/new-ml-model`         |

## Branch Examples

* `feature/add-skin-profile`

* `bugfix/fix-sql-injection`

* `release/v2.0.0`

* `docs/update-readme`

## Do

* Keep names short but descriptive.

* Use present tense (e.g., `add-login`, not `added-login`).

* Use issue/ticket IDs if available (e.g., `feature/HUB-31-signup-flow`).

## Don’t

* Use spaces → feature new login

* Use uppercase → Feature/Login

* Be too vague → fix or test
