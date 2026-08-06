<html><head></head><body><h1>Git Workflow &amp; Branching Guidelines</h1>
<h2>Branch Naming Conventions</h2>
<h3>General Rules</h3>
<ul>
<li>Use lowercase letters with hyphens (-) to separate words</li>
<li>Avoid special characters or spaces</li>
<li>Branch names should be short, descriptive, and meaningful</li>
<li>Prefix branches with the type of work being done</li>
</ul>
<h3>Branch Name Format</h3>
<pre><code>&lt;type&gt;/&lt;scope&gt;/&lt;description&gt;
</code></pre>
<h3>Common Types</h3>

Type | Usage | Example
-- | -- | --
feat | New feature or enhancement | feat/frontend/user-login
fix | Bug fixes | bugfix/profile-page-crash
hotfix | Urgent fix on production | hotfix/payment-timeout
release | Preparing a release version | release/v1.2.0
docs | Documentation updates | docs/api-guidelines
chore | Maintenance, config, dependencies | chore/update-dockerfile
refactor | Code restructuring (no behavior change) | refactor/optimize-queries
test | Testing updates | test/add-auth-tests


<h3>Scope Examples</h3>
<h4>Feature Branches</h4>
<pre><code>feat/frontend/&lt;feature-name&gt;-&lt;additional-details&gt;
feat/backend/&lt;feature-name&gt;-&lt;additional-details&gt;
feat/fullstack/&lt;feature-name&gt;-&lt;additional-details&gt;
</code></pre>
<p><strong>Examples:</strong></p>
<ul>
<li><code>feat/frontend/components-modal-dialog</code></li>
<li><code>feat/backend/api-user-profile</code></li>
<li><code>feat/fullstack/authentication-flow</code></li>
</ul>
<h4>Fix Branches</h4>
<pre><code>fix/frontend/&lt;bug-name&gt;
fix/backend/&lt;bug-name&gt;
</code></pre>
<hr>
<h2>Commit Message Guidelines</h2>
<h3>Format</h3>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;short description - max 50 chars&gt;

[Optional: Additional details if necessary]
</code></pre>
<h3>Type Reference</h3>
<ul>
<li><strong>feat</strong> — Add new feature</li>
<li><strong>fix</strong> — Fix a bug</li>
<li><strong>docs</strong> — Documentation only</li>
<li><strong>refactor</strong> — Code restructuring without behavior change</li>
<li><strong>test</strong> — Add/modify tests</li>
<li><strong>chore</strong> — Maintenance tasks (dependencies, config)</li>
</ul>
<h3>Examples</h3>
<pre><code>feat(auth): add JWT refresh token endpoint
fix(scraper): handle timeout when page fails to render
docs(readme): update setup instructions for backend
refactor(api): extract user service logic
test(auth): add token validation tests
chore(deps): update React to v18.2.0
</code></pre>
<hr>
<h2>Git Workflow</h2>
<h3>Daily Workflow</h3>
<ol>
<li><strong>Daily Updates</strong> (<code>daily-update</code> branch)
<ul>
<li>Purpose: Track what's done each day to track productivity and time allocation per feature</li>
<li>Requirement: Mandatory daily log (short is fine)</li>
<li>Format:
<pre><code>&lt;Your name&gt;- Work item 1- Work item 2
</code></pre></li>
<li>Example:
<pre><code>Sandee- Figma design for Landing page- API endpoint for user profile
</code></pre></li>
</ul>
</li>
</ol>
<h3>Weekly Workflow</h3>
<ol start="2">
<li><strong>Weekly Updates</strong> (after team sync)
<ul>
<li>Purpose: Document detailed progress, blockers, and alignment after weekly meeting</li>
<li>Requirement: Honest, detailed updates for team alignment (important for coordination since team is new)</li>
<li>Share:
<ul>
<li>What was completed</li>
<li>What's in progress</li>
<li>Blockers or concerns</li>
<li>Next week's plan</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Pull Request &amp; Merge Rules</h2>
<h3>Required Workflow</h3>
<ul>
<li>✅ <strong>Never push directly to <code>main</code></strong> — All changes must go through PR</li>
<li>✅ <strong>Require code review</strong> — At least 1 approval from remaining team member(s)</li>
<li>✅ <strong>Delete branch after merge</strong> — Keep repo clean after every merge</li>
<li>✅ <strong>Daily updates</strong> — Keep daily-update branch updated</li>
</ul>
<h3>PR Process</h3>
<ol>
<li>Create feature/fix branch from latest <code>main</code></li>
<li>Push commits following commit message guidelines</li>
<li>Create PR with descriptive title and description</li>
<li>Request review from team member(s)</li>
<li>Address review comments</li>
<li>Once approved, merge to <code>main</code></li>
<li>Delete the feature branch immediately</li>
</ol>
<hr>
<h2>Best Practices</h2>
<h3>Branch Names</h3>
<ul>
<li>✅ Keep names short but descriptive</li>
<li>✅ Use present tense (<code>add-login</code>, not <code>added-login</code>)</li>
<li>✅ Include issue/ticket ID if available (e.g., <code>feat/HUB-31-signup-flow</code>)</li>
<li>❌ Don't use spaces: <code>feature new login</code></li>
<li>❌ Don't use uppercase: <code>Feature/Login</code></li>
<li>❌ Don't be too vague: <code>fix</code> or <code>test</code></li>
</ul>
<h3>Commits</h3>
<ul>
<li>✅ Write meaningful commit messages</li>
<li>✅ Keep commits atomic (one logical change per commit)</li>
<li>✅ Commit frequently, push regularly</li>
<li>❌ Don't commit directly to <code>main</code></li>
<li>❌ Don't mix multiple features in one commit</li>
</ul>
<h3>Code Quality</h3>
<ul>
<li>✅ Run tests locally before pushing</li>
<li>✅ Request review when ready</li>
<li>✅ Respond to feedback promptly</li>
<li>✅ Keep PRs reasonably sized (easier to review)</li>
</ul>
<hr>
<h2>Quick Checklist</h2>
<p>Before pushing:</p>
<ul>
<li>[ ] Branch name follows conventions</li>
<li>[ ] Commit messages are descriptive</li>
<li>[ ] Code follows project style guide</li>
<li>[ ] Tests pass locally</li>
<li>[ ] Daily update logged</li>
</ul>
<p>Before merging:</p>
<ul>
<li>[ ] PR has at least 1 approval</li>
<li>[ ] All CI/CD checks pass</li>
<li>[ ] No conflicts with <code>main</code></li>
<li>[ ] Branch will be deleted after merge</li>
</ul>
<hr>
<p><em>Last updated: August 2026</em></p></body></html>