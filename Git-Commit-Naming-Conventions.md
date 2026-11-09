<html><head></head><body><h1><span>Git Commit &amp; Workflow Guidelines</span></h1><h2><span>1. Commit Message Convention</span></h2><p><span>All team members </span><strong><span>must follow the Conventional Commits format</span></strong><span> when committing changes.</span></p><h3><span>Required Format</span></h3><pre><code><span>&lt;type&gt;(&lt;feature-name&gt;): &lt;short message&gt;</span></code></pre><p><span>Where:</span></p><ul><li><p><code><span>type</span></code><span> describes the kind of change.</span></p></li><li><p><code><span>feature-name</span></code><span> identifies the feature, module, or component affected.</span></p></li><li><p><code><span>short message</span></code><span> briefly describes what was changed.</span></p></li></ul><h3><span>Examples</span></h3><pre><code><span>feat(authentication): add Google login
feat(dashboard): add budget distribution chart
fix(profile): resolve image upload error
chore(dependencies): update npm packages
refactor(tor): simplify matching algorithm
test(authentication): add login unit tests
docs(api): update endpoint documentation
ci(deployment): update GitHub Actions workflow</span></code></pre><p><strong><span>Important:</span></strong><span> The feature name should be specific enough to identify which part of the project was modified.</span></p><div><hr></div><h2><span>2. Allowed Commit Types</span></h2>
Type | Purpose | Example
-- | -- | --
feat | Add a new feature or functionality | feat(dashboard): add budget chart
fix | Fix a bug or incorrect behavior | fix(login): resolve redirect issue
chore | Maintenance, dependencies, configurations | chore(deps): update packages
refactor | Restructure code without changing behavior | refactor(api): simplify controllers
docs | Documentation changes | docs(readme): update installation guide
test | Add or modify tests | test(auth): add JWT validation tests
style | Formatting only, no logic changes | style(frontend): format components
perf | Improve performance | perf(database): optimize TOR queries
ci | Modify CI/CD pipelines | ci(deploy): fix Docker workflow
build | Modify build tools or build dependencies | build(vite): update build config
revert | Revert a previous commit | revert(auth): remove login changes

<p><span>Avoid meaningless messages such as </span><code><span>update</span></code><span>, </span><code><span>done</span></code><span>, </span><code><span>final</span></code><span>, </span><code><span>test123</span></code><span>, or </span><code><span>fix stuff</span></code><span>.</span></p><div><hr></div><h2><span>4. Commit Message Body (Optional)</span></h2><p><span>For complicated changes, add a description explaining the reason behind the change.</span></p><h3><span>Format</span></h3><pre><code><span>&lt;type&gt;(&lt;feature-name&gt;): &lt;short message&gt;

&lt;optional explanation&gt;</span></code></pre><h3><span>Example</span></h3><pre><code><span>feat(authentication): implement JWT login

Replace session-based authentication with JWT to support
stateless API requests and improve frontend integration.</span></code></pre><p><span>The body is optional for simple commits but recommended for complex changes.</span></p><div><hr></div><h2><span>5. Branch Naming Guidelines</span></h2><p><span>Branch names should be short, descriptive, and lowercase.</span></p><h3><span>Format</span></h3><pre><code><span>&lt;type&gt;/&lt;scope&gt;/&lt;description&gt;</span></code></pre><h3><span>Examples</span></h3><pre><code><span>feat/frontend/dashboard-chart
feat/backend/tor-matching
feat/fullstack/user-authentication
fix/frontend/login-redirect
fix/backend/missing-tor-data
chore/backend/update-dependencies
refactor/backend/optimize-queries
test/backend/auth-validation</span></code></pre><p><span>Create a separate branch for each feature or bug fix.</span></p><div><hr></div><h2><span>6. Daily Git Workflow</span></h2><h3><span>Step 1: Update Local Main</span></h3><pre><code><span>git switch main
git pull origin main</span></code></pre><h3><span>Step 2: Create a Working Branch</span></h3><pre><code><span>git switch -c feat/frontend/dashboard-chart</span></code></pre><h3><span>Step 3: Make Changes and Commit</span></h3><pre><code><span>git add .
git commit -m "feat(dashboard): add budget chart"</span></code></pre><p><span>Multiple commits are allowed on the same branch, provided each follows the convention.</span></p><h3><span>Step 4: Push the Branch</span></h3><pre><code><span>git push -u origin feat/frontend/dashboard-chart</span></code></pre><h3><span>Step 5: Open a Pull Request</span></h3><p><span>Create a pull request on GitHub and request a review from another team member.</span></p><h3><span>Step 6: Merge After Approval</span></h3><p><span>Merge only after the required approval and successful CI checks. Delete the working branch after merging.</span></p><div><hr></div><h2><span>7. Pull Request &amp; Merge Rules</span></h2><ul><li><p><span>Never push directly to </span><code><span>main</span></code><span>.</span></p></li><li><p><span>All code changes must go through a pull request.</span></p></li><li><p><span>At least one team member must approve the PR.</span></p></li><li><p><span>All required CI/CD checks must pass.</span></p></li><li><p><span>Resolve merge conflicts before merging.</span></p></li><li><p><span>Delete feature and fix branches after merging.</span></p></li><li><p><span>Prefer squash merging when a feature contains several small commits.</span></p></li></ul><div><hr></div><h2><span>8. Daily &amp; Weekly Progress Updates</span></h2><h3><span>Daily Updates</span></h3><p><span>Each team member must provide a short daily work log in the designated </span><code><span>daily-update</span></code><span> branch.</span></p><p><span>Example:</span></p><pre><code><span>Sandee
- Implemented budget distribution API
- Fixed dashboard chart rendering
- Added unit tests for TOR controller</span></code></pre><h3><span>Weekly Updates</span></h3><p><span>After each weekly meeting, team members should report:</span></p><ul><li><p><span>Completed work</span></p></li><li><p><span>Work in progress</span></p></li><li><p><span>Blockers or concerns</span></p></li><li><p><span>Next week's plan</span></p></li></ul><p><span>These updates are intended to help track progress and coordinate responsibilities.</span></p><div><hr></div><h2><span>9. Commit Checklist</span></h2><p><span>Before committing:</span></p><ul><li><span><input></span><div><p><span>Commit follows </span><code><span>type(feature-name): message</span></code></p></div></li><li><span><input></span><div><p><span>Type is one of the approved commit types</span></p></div></li><li><span><input></span><div><p><span>Feature name clearly identifies the affected component</span></p></div></li><li><span><input></span><div><p><span>Message is descriptive and uses present tense</span></p></div></li><li><span><input></span><div><p><span>Commit contains one logical change</span></p></div></li><li><span><input></span><div><p><span>No sensitive files, credentials, or unnecessary files are included</span></p></div></li><li><span><input></span><div><p><span>Relevant tests pass locally</span></p></div></li></ul><p><span>Before merging:</span></p><ul><li><span><input></span><div><p><span>Pull request has at least one approval</span></p></div></li><li><span><input></span><div><p><span>Required CI/CD checks pass</span></p></div></li><li><span><input></span><div><p><span>No unresolved conflicts</span></p></div></li><li><span><input></span><div><p><span>Branch is ready to be deleted after merging</span></p></div></li></ul><div><hr></div><p><strong><span>Last updated: November 2026</span></strong></p></body></html>