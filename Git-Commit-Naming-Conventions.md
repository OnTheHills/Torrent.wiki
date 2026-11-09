<html><head></head><body><h1><span><span>Git Commit Message Guidelines</span></span></h1><h2><span>1. Commit Message Convention</span></h2><p><span>All team members </span><strong><span>must follow the Conventional Commits format</span></strong><span> when committing changes.</span></p><h3><span>Required Format</span></h3><pre><code><span>&lt;type&gt;(&lt;feature-name&gt;): &lt;short message&gt;</span></code></pre><p><span>Where:</span></p><ul><li><p><code><span>type</span></code><span> describes the kind of change.</span></p></li><li><p><code><span>feature-name</span></code><span> identifies the feature, module, or component affected.</span></p></li><li><p><code><span>short message</span></code><span> briefly describes what was changed.</span></p></li></ul><h3><span>Examples</span></h3><pre><code><span>feat(authentication): add Google login
feat(dashboard): add budget distribution chart
fix(profile): resolve image upload error
chore(dependencies): update npm packages
refactor(tor): simplify matching algorithm
test(authentication): add login unit tests
docs(api): update endpoint documentation
ci(deployment): update GitHub Actions workflow</span></code></pre><p><strong><span>Important:</span></strong><span> The feature name should be specific enough to identify which part of the project was modified.</span></p><div><hr></div><h2><span><h2 data-pm-slice="1 3 []"><span>

## 2. Allowed Commit Types

| Type | Purpose | Example |
|---|---|---|
| `feat` | Add a new feature or functionality | `feat(dashboard): add budget chart` |
| `fix` | Fix a bug or incorrect behavior | `fix(login): resolve redirect issue` |
| `chore` | Maintenance, dependencies, configurations | `chore(deps): update packages` |
| `refactor` | Restructure code without changing behavior | `refactor(api): simplify controllers` |
| `docs` | Documentation changes | `docs(readme): update installation guide` |
| `test` | Add or modify tests | `test(auth): add JWT validation tests` |
| `style` | Formatting only, no logic changes | `style(frontend): format components` |
| `perf` | Improve performance | `perf(database): optimize TOR queries` |
| `ci` | Modify CI/CD pipelines | `ci(deploy): fix Docker workflow` |
| `build` | Modify build tools or build dependencies | `build(vite): update build config` |
| `revert` | Revert a previous commit | `revert(auth): remove login changes` |

Avoid meaningless messages such as `update`, `done`, `final`, `test123`, or `fix stuff`.

<p><span>Avoid meaningless messages such as </span><code><span>update</span></code><span>, </span><code><span>done</span></code><span>, </span><code><span>final</span></code><span>, </span><code><span>test123</span></code><span>, or </span><code><span>fix stuff</span></code><span>.</span></p><div><hr></div><h2><span><span>5</span>. Commit Message Body (Optional)</span></h2><p><span>For complicated changes, add a description explaining the reason behind the change.</span></p><h3><span>Format</span></h3><pre><code><span>&lt;type&gt;(&lt;feature-name&gt;): &lt;short message&gt;

&lt;optional explanation&gt;</span></code></pre><h3><span>Example</span></h3><pre><code><span>feat(authentication): implement JWT login

Replace session-based authentication with JWT to support
stateless API requests and improve frontend integration.</span></code></pre><h3><span><span>Best Practices</span></span></h3><ul><li><p><span><span>Leave one blank line between the subject and body.</span></span></p></li><li><p><span><span>Explain </span></span><strong><span><span>why</span></span></strong><span><span> the change was made, not only what changed.</span></span></p></li><li><p><span><span>Wrap body lines at approximately 72 characters.</span></span></p></li><li><p><span><span>Reference related issues or tickets when relevant.</span></span></p></li></ul><div><hr></div><h2><span><span>6. Commit Examples by Scenario</span></span></h2><h3><span><span>Adding a New Feature</span></span></h3><pre><code><span><span>git commit -m "feat(dashboard): add category chart"</span></span></code></pre><h3><span><span>Fixing a Bug</span></span></h3><pre><code><span><span>git commit -m "fix(auth): handle expired token"</span></span></code></pre><h3><span><span>Updating Dependencies</span></span></h3><pre><code><span><span>git commit -m "chore(deps): update npm packages"</span></span></code></pre><h3><span><span>Refactoring Code</span></span></h3><pre><code><span><span>git commit -m "refactor(tor): simplify matching logic"</span></span></code></pre><h3><span><span>Adding Tests</span></span></h3><pre><code><span><span>git commit -m "test(auth): add login validation tests"</span></span></code></pre><h3><span><span>Updating Documentation</span></span></h3><pre><code><span><span>git commit -m "docs(api): document TOR endpoints"</span></span></code></pre><div><hr></div><h2><span>7. Commit Checklist</span></h2><p><span>Before committing:</span></p><ul><li><span><input></span><div><p><span>Commit follows </span><code><span>type(feature-name): message</span></code></p></div></li><li><span><input></span><div><p><span>Type is one of the approved commit types</span></p></div></li><li><span><input></span><div><p><span>Feature name clearly identifies the affected component</span></p></div></li><li><span><input></span><div><p><span>Message is descriptive and uses present tense</span></p></div></li><li><span><input></span><div><p><span><span>Full subject line is concise</span></span></p></div></li><li><span><input></span><div><p><span>Commit contains one logical change</span></p></div></li><li><span><input></span><div><p><span><span>No credentials, secrets, </span>or unnecessary files are included</span></p></div></li><li><span><input></span><div><p><span>Relevant tests pass locally</span></p></div></li></ul><div><hr></div><p><strong><span>Last updated: November 2026</span></strong></p></body></html>