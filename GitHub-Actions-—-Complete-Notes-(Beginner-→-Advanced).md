<html>
<body>
<p>A full notes document that covers GitHub Actions from fundamentals to advanced concepts. Use this as a learning reference or training material.</p>
<hr>
<h1><strong>1. Introduction to GitHub Actions</strong></h1>
<p>GitHub Actions is a CI/CD (Continuous Integration and Continuous Delivery) platform built into GitHub. It lets you automate:</p>
<ul>
<li>
<p>Testing</p>
</li>
<li>
<p>Building</p>
</li>
<li>
<p>Deploying</p>
</li>
<li>
<p>Scheduled tasks</p>
</li>
<li>
<p>Custom DevOps workflows</p>
</li>
</ul>
<h3><strong>Key Concepts</strong></h3>

Term | Meaning
-- | --
Workflow | Automated process that runs one or more jobs. Saved in .github/workflows/*.yml.
Event | Trigger that starts the workflow (push, pull_request, schedule, etc.).
Job | A set of steps executed on the same runner. Runs in a VM or container.
Step | Each action or shell command inside a job.
Action | Reusable extension used in steps, e.g., actions/checkout.
Runner | VM executing jobs. GitHub provides hosted runners for free.


<hr>
<h1><strong>2. Workflow Basics</strong></h1>
<p>A workflow is defined in YAML inside:</p>
<pre><code>.github/workflows/&lt;workflow-name&gt;.yml
</code></pre>
<h3><strong>Basic Example</strong></h3>
<pre><code class="language-yaml">name: Hello World
on: push
jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello from GitHub Actions!"
</code></pre>
<h3><strong>Common Triggers</strong></h3>
<pre><code>push
pull_request
workflow_dispatch  # Manual trigger
schedule           # Cron jobs
workflow_run       # Trigger after another workflow finishes
</code></pre>
<hr>
<h1><strong>3. Jobs and Runners</strong></h1>
<h3><strong>runs-on</strong> determines OS environment.</h3>
<p>Common values:</p>
<ul>
<li>
<p><code inline="">ubuntu-latest</code></p>
</li>
<li>
<p><code inline="">windows-latest</code></p>
</li>
<li>
<p><code inline="">macos-latest</code></p>
</li>
</ul>
<h3><strong>Multiple Jobs Example</strong></h3>
<pre><code class="language-yaml">jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - run: echo "Testing..."
</code></pre>
<p><code inline="">needs:</code> enforces job dependency.</p>
<hr>
<h1><strong>4. Steps and Actions</strong></h1>
<p>Steps may:</p>
<ul>
<li>
<p>Run shell commands</p>
</li>
<li>
<p>Use prebuilt actions</p>
</li>
</ul>
<h3><strong>Using an action:</strong></h3>
<pre><code class="language-yaml">steps:
  - uses: actions/checkout@v4
</code></pre>
<h3><strong>Running commands:</strong></h3>
<pre><code class="language-yaml">steps:
  - run: npm install
  - run: npm test
</code></pre>
<hr>
<h1><strong>5. Using Variables and Expressions</strong></h1>
<p>GitHub Actions uses <code inline="">${{ }}</code> expressions.</p>
<h3><strong>Environment Variables</strong></h3>
<pre><code class="language-yaml">env:
  APP_ENV: production
</code></pre>
<p><strong>Referencing:</strong></p>
<pre><code class="language-yaml">run: echo $APP_ENV
</code></pre>
<h3><strong>Expressions Examples</strong></h3>
<ul>
<li>
<p><code inline="">${{ github.ref }}</code> → branch ref</p>
</li>
<li>
<p><code inline="">${{ runner.os }}</code> → OS</p>
</li>
<li>
<p><code inline="">${{ matrix.node }}</code> → matrix variable</p>
</li>
</ul>
<hr>
<h1><strong>6. Secrets and Security</strong></h1>
<p>Secrets are stored encrypted in repo settings.</p>
<h3><strong>Using Secrets</strong></h3>
<pre><code class="language-yaml">env:
  API_KEY: ${{ secrets.API_KEY }}
</code></pre>
<p>Secrets are masked in logs.</p>
<h3><strong>GITHUB_TOKEN</strong></h3>
<p>Auto-provided secret used to:</p>
<ul>
<li>
<p>push code</p>
</li>
<li>
<p>create releases</p>
</li>
<li>
<p>manage pull requests</p>
</li>
</ul>
<h3><strong>Permissions</strong></h3>
<pre><code class="language-yaml">permissions:
  contents: write
  packages: read
</code></pre>
<hr>
<h1><strong>7. Matrix Builds</strong></h1>
<p>Run the same job with multiple configurations.</p>
<h3><strong>Example: Test on multiple Node versions</strong></h3>
<pre><code class="language-yaml">strategy:
  matrix:
    node: [16, 18, 20]
</code></pre>
<h3><strong>Full Example</strong></h3>
<pre><code class="language-yaml">jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [16, 18, 20]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm install
      - run: npm test
</code></pre>
<hr>
<h1><strong>8. Caching to Speed Up Workflows</strong></h1>
<p>Use <code inline="">actions/cache</code> to reuse dependencies.</p>
<h3><strong>Node.js Example</strong></h3>
<pre><code class="language-yaml">- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
</code></pre>
<h3><strong>Python Example</strong></h3>
<pre><code class="language-yaml">path: ~/.cache/pip
key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}
</code></pre>
<hr>
<h1><strong>9. Artifacts</strong></h1>
<p>Artifacts store build outputs, binaries, logs, reports.</p>
<h3><strong>Upload Example</strong></h3>
<pre><code class="language-yaml">- uses: actions/upload-artifact@v4
  with:
    name: coverage-report
    path: ./coverage
</code></pre>
<h3><strong>Download Example</strong></h3>
<pre><code class="language-yaml">- uses: actions/download-artifact@v4
  with:
    name: coverage-report
</code></pre>
<hr>
<h1><strong>10. GitHub Pages Deployment (Free)</strong></h1>
<p>You can deploy static sites for free.</p>
<h3><strong>Simple Pages Workflow</strong></h3>
<pre><code class="language-yaml">name: Deploy Pages
on: push
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - run: |
          mkdir out
          echo "&lt;h1&gt;My Site&lt;/h1&gt;" &gt; out/index.html
      - uses: actions/upload-pages-artifact@v1
        with:
          path: out
      - uses: actions/deploy-pages@v1
</code></pre>
<hr>
<h1><strong>11. Reusable Workflows</strong></h1>
<p>Reusable workflows help standardize CI across repos.</p>
<h3><strong>Reusable Workflow</strong></h3>
<pre><code class="language-yaml">on:
  workflow_call:
    inputs:
      run-tests:
        type: boolean
jobs:
  example:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Reusable workflow running..."
</code></pre>
<h3><strong>Caller Workflow</strong></h3>
<pre><code class="language-yaml">jobs:
  call:
    uses: ./.github/workflows/reusable.yml
    with:
      run-tests: true
</code></pre>
<hr>
<h1><strong>12. Composite Actions</strong></h1>
<p>Composite actions group steps into reusable logic.</p>
<h3><strong>Example composite action</strong> (<code inline="">action.yml</code>)</h3>
<pre><code class="language-yaml">runs:
  using: composite
  steps:
    - run: echo "Running composite action"
</code></pre>
<p>Use it:</p>
<pre><code class="language-yaml">steps:
  - uses: ./.github/actions/my-composite
</code></pre>
<hr>
<h1><strong>13. Docker Actions</strong></h1>
<p>Actions can run inside Docker containers.</p>
<h3><strong>Dockerfile Action Example</strong></h3>
<pre><code class="language-yaml">runs:
  using: docker
  image: Dockerfile
</code></pre>
<p>Useful for:</p>
<ul>
<li>
<p>custom toolchains</p>
</li>
<li>
<p>static binaries</p>
</li>
<li>
<p>consistent environments</p>
</li>
</ul>
<hr>
<h1><strong>14. Advanced Control Logic</strong></h1>
<h3><strong>Conditional Steps</strong></h3>
<pre><code class="language-yaml">if: ${{ success() }}
</code></pre>
<h3><strong>Continue on Error</strong></h3>
<pre><code class="language-yaml">continue-on-error: true
</code></pre>
<h3><strong>Concurrency Control</strong></h3>
<p>Prevent running multiple workflows simultaneously.</p>
<pre><code class="language-yaml">concurrency:
  group: ${{ github.ref }}
  cancel-in-progress: true
</code></pre>
<h3><strong>Scheduled Workflows</strong></h3>
<pre><code class="language-yaml">schedule:
  - cron: '0 0 * * *'
</code></pre>
<hr>
<h1><strong>15. Deployment Workflows</strong></h1>
<p>GitHub Actions supports deploying to:</p>
<ul>
<li>
<p>GitHub Pages</p>
</li>
<li>
<p>AWS</p>
</li>
<li>
<p>Azure</p>
</li>
<li>
<p>GCP</p>
</li>
<li>
<p>Docker Hub</p>
</li>
<li>
<p>Kubernetes</p>
</li>
</ul>
<p>Most require secrets + API keys.</p>
<h3><strong>Simple Docker Push Example</strong></h3>
<pre><code class="language-yaml">steps:
  - run: docker build -t user/app .
  - run: echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u user --password-stdin
  - run: docker push user/app
</code></pre>
<hr>
<h1><strong>16. Monitoring &amp; Debugging Workflows</strong></h1>
<h3><strong>Debugging Tips</strong></h3>
<ul>
<li>
<p>Use <code inline="">ACTIONS_STEP_DEBUG</code> secret to enable step debugging.</p>
</li>
<li>
<p>Add <code inline="">echo</code> statements.</p>
</li>
<li>
<p>Use <code inline="">::warning::</code> or <code inline="">::error::</code> annotations.</p>
</li>
</ul>
<h3><strong>Example</strong></h3>
<pre><code class="language-yaml">run: echo "::warning file=app.js,line=1::Check this line"
</code></pre>
<hr>
<h1><strong>17. Best Practices</strong></h1>
<h3><strong>Workflow Design</strong></h3>
<p>✔ Keep workflows small and purpose-specific<br>
✔ Use reusable workflows for shared logic<br>
✔ Use caching to speed up builds<br>
✔ Use matrix builds for compatibility testing</p>
<h3><strong>Security</strong></h3>
<p>✔ Never echo secrets<br>
✔ Use least-required permissions<br>
✔ Avoid <code inline="">pull_request_target</code> unless necessary</p>
<h3><strong>Maintenance</strong></h3>
<p>✔ Version pin actions (e.g., <code inline="">@v4</code>)<br>
✔ Clean up unused secrets<br>
✔ Rotate tokens regularly</p>
<hr>
<h1><strong>18. Summary / What You Can Do with GitHub Actions</strong></h1>
<ul>
<li>
<p>Automate CI/CD for any language</p>
</li>
<li>
<p>Build and test code on Linux, Windows, macOS</p>
</li>
<li>
<p>Deploy static sites or cloud apps</p>
</li>
<li>
<p>Create custom actions (composite or Docker)</p>
</li>
<li>
<p>Manage scheduled tasks</p>
</li>
<li>
<p>Orchestrate complex DevOps pipelines</p>
</li>
</ul>
<hr>
<p>If you'd like, I can also create:<br>
✅ A printable PDF version of these notes<br>
✅ A mind map / cheatsheet<br>
✅ Hands-on exercises aligned to these notes</p>
<p>Just tell me what you want next!</p></body></html><!--EndFragment-->
</body>
</html>