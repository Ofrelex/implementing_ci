# Implementing Continuous Integration with GitHub Actions
---

# Quick overview (what you'll deliver)

* A GitHub Actions workflow that runs on push/PR.
* Matrix builds across Node.js versions.
* Dependency caching to speed builds.
* Linting (ESLint) and test steps.
* Uploading test artifacts (optional).
* README badge showing CI status.

---

# Before you begin (prereqs — quick checklist)

* GitHub repo created and pushed.
* Node.js project (has `package.json`, tests, and ESLint configured).
* `git`, `node`, `npm` installed locally for debugging.
* Basic YAML familiarity (workflows live in `.github/workflows/*.yml`).

---

# Step-by-step process

### 1. Prepare your repo (scripts & linter config)

1. Add npm scripts to `package.json` so CI can run them:

```json
{
  "scripts": {
    "lint": "eslint .",
    "test": "npm test --silent",   // replace with your test command (jest, mocha, etc.)
    "ci": "npm run lint && npm run test"
  }
}
```

2. Ensure you have an ESLint config file `.eslintrc.json` (example):

```json
{
  "extends": "eslint:recommended",
  "env": {
    "node": true,
    "es6": true
  },
  "rules": {
    "no-unused-vars": "warn",
    "no-console": "off"
  }
}
```

3. Add a sample test (e.g., `test/sample.test.js`) so CI actually runs something while you test.

---

### 2. Create the workflow file

Create `.github/workflows/ci.yml` in your repo.

**Full example** — copy/paste and customize as needed:

```yaml
name: CI

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]
  workflow_dispatch: {}

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [12.x, 14.x, 16.x]
        # Optionally add os: [ubuntu-latest, windows-latest] as another axis
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'   # built-in caching for setup-node v3+ (optional)

      - name: Cache Node modules
        uses: actions/cache@v3
        with:
          path: |
            ~/.npm
            node_modules
          key: ${{ runner.os }}-node-${{ matrix.node-version }}-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-${{ matrix.node-version }}-
            ${{ runner.os }}-node-

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test -- --ci --reporter=spec
        # adjust extra args for your test runner

      - name: Upload test results (artifact)
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: test-results-${{ matrix.node-version }}
          path: test-results/ || ./coverage || ./test-output || # point to your results

      - name: Annotate PR on failure (optional)
        if: failure()
        uses: actions/github-script@v6
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          script: |
            core.warning("A test or lint step failed. Check logs.")
```

**Notes about the YAML**

* `strategy.matrix` runs the job for each Node version in parallel.
* `actions/cache@v3` caches `~/.npm` and `node_modules` keyed by `package-lock.json` hash to keep it valid when deps change.
* `actions/setup-node@v4` includes native npm cache options; using it plus actions/cache gives flexibility.
* `if: always()` ensures upload of artifacts even if tests fail (useful for debugging failing test logs).

---

### 3. Understanding and customizing the matrix

* The matrix is a list of variables that define distinct jobs. Example:

```yaml
strategy:
  matrix:
    node-version: [12.x, 14.x, 16.x]
    os: [ubuntu-latest, windows-latest]
```

This runs 3×2 = 6 jobs (each node-version on each OS).
**Tip:** Use `include` to add special cases or to exclude combos:

```yaml
matrix:
  include:
    - node-version: 14.x
      os: ubuntu-latest
      env: COVERAGE=true
```

---

### 4. Manage caching correctly

* Cache key pattern (recommended):

  ```
  key: ${{ runner.os }}-node-${{ matrix.node-version }}-${{ hashFiles('**/package-lock.json') }}
  ```

  This invalidates the cache automatically when `package-lock.json` changes.
* Cache both `~/.npm` (npm cache) *and* `node_modules` if you want faster restores — but ensure the key includes OS & node version to avoid incompatible packages across versions.

---

### 5. Add linting and static analysis to CI

* Add `npm run lint` as a step (see YAML).
* For deeper static analysis, add other tools (e.g., `npm audit`, SonarCloud or CodeQL). Example insertion:

```yaml
- name: Run ESLint
  run: npm run lint

- name: Run security audit
  run: npm audit --audit-level=moderate || true
```

(Use `|| true` if you don’t want the pipeline to fail on audit but still want the report.)

---

### 6. Publish artifacts & reports

* Use `actions/upload-artifact@v3` to store test logs, coverage reports, or build outputs for later download.
* Example:

```yaml
- uses: actions/upload-artifact@v3
  with:
    name: coverage-report
    path: coverage/
```

---

### 7. Add a status badge to README

Add this markdown to your README (replace owner/repo appropriately):

```md
![CI](https://github.com/<owner>/<repo>/actions/workflows/ci.yml/badge.svg)
```

This shows the latest status of the workflow.

---

### 8. Secrets and protected data

* Store tokens (e.g., `NPM_TOKEN`, deployment credentials) in repo **Secrets** (Settings → Secrets).
* Access them in workflows via `${{ secrets.MY_SECRET }}`.
* Never hardcode secrets in your YAML or code.

---

### 9. Pull request + branch protections

* Set the workflow to run on `pull_request` so PRs are tested automatically.
* In GitHub settings, enable branch protection rules that **require the CI check to pass** before merging to `main`.

---

### 10. Debugging & troubleshooting tips

* If cache causes weird behavior, temporarily disable caching to see if failure persists.
* Use `actions/upload-artifact` to capture `npm install` logs or `npm ci` output for debugging.
* Use `if: failure()` steps to post a helpful message to the PR.
* Verify Node versions match local versions when debugging locally.

---

### 11. Performance & scaling tips

* Use matrix to parallelize compatible tests or browser versions.
* Limit matrix size if jobs are expensive (e.g., run long browser tests only on specific branches).
* Use `concurrency` to cancel in-progress runs on new pushes:

```yaml
concurrency:
  group: ${{ github.ref }}
  cancel-in-progress: true
```

---

### 12. Example: Smaller / minimal workflow for quick start

```yaml
name: Quick CI
on: [push, pull_request]
jobs:
  quick:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [14.x, 16.x]
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm run lint
      - run: npm test
```

---

# Checklist for you to finish & verify locally

* [ ] `package.json` scripts (`lint`, `test`) exist and work locally.
* [ ] ESLint config (`.eslintrc.*`) in repo.
* [ ] Create `.github/workflows/ci.yml` using the example above.
* [ ] Push to GitHub and make a PR to watch CI run.
* [ ] If tests fail, download artifacts from the workflow run for debugging.

---

# Next steps (optional enhancements)

* Add code coverage upload to Coveralls / Codecov.
* Add security scanning (Dependabot, Snyk).
* Add deployment job conditioned on tag or `main` branch.
* Integrate code scanning (GitHub CodeQL) for security vulnerabilities.

---

