## JavaScript

### Naming Conventions
- Constants: `UPPER_SNAKE_CASE`
- Classes: `PascalCase`
- Variables and functions: `camelCase`

### Formatting
#### Objects
```js
const car = { brand: 'Honda', license: 'BK2590' };
```

#### Arrays
```js
const numbers = [1, 2, 3];
```

#### If/Else
```js
if (condition) {
  // do something
} else {
  // do something else
}
```

### Documentation
- Use **JSDoc** above functions for documentation.

### Quotes
- Prefer **single quotes**.

### Linting
- Use **JSHint** with a `.jshintrc` file.

---

## Python

### Naming Conventions
- Variables and functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`

### Style
- Follow **PEP 8** guidelines.

### Type Hints
```python
from typing import List

def find_summation(data: List[float]) -> float:
    return sum(data)
```

### Documentation
- Use **Sphinx-style docstrings**.
- Do **not** duplicate types in docstrings if type hints are already used.

### Tooling
- **flake8** (with **flake8-docstrings**)
- **mypy** (static type checker)
- **pytest** or **unittest** for testing
- **coverage** for test coverage (e.g., Codecov)

### Imports
- Import full modules (`import math`) instead of `from module import *`.
- Exceptions: common shortcuts (e.g., `import numpy as np`).

---

## GitHub Rules

- **Do not commit directly to `main`.**
- Always use a **pull request (PR)**.
- PRs must be reviewed and approved before merging.

---
