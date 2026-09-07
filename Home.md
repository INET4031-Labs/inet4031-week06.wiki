## Week 6: GitHub Actions and CI/CD

**Sprint 3 | Due before Sprint 3 Review**

### Overview

In this lab, your team builds two GitHub Actions workflows: a CI pipeline that builds and pushes your Flask Docker image on every pull request, and a scheduled maintenance workflow that runs weekly. You will configure workflow secrets, enforce a branch protection rule that requires CI to pass before merging, and observe how a failing pipeline blocks a merge. After completing this lab, you will have a working CI/CD pipeline committed to your repository that validates every code change automatically and a scheduled workflow running on a defined cron schedule.

> **Scheduling note:** This lab uses GitHub Actions cron syntax for scheduling, not systemd timers. Systemd timer behavior inside nested Docker containers is unreliable. GitHub Actions runs on GitHub's infrastructure outside the container, making it the correct tool for scheduled workflows in this environment.

### Learning Objectives

- Write a GitHub Actions workflow for Docker build and image push
- Configure workflow secrets for credentials without hardcoding them in YAML
- Enforce branch protection so CI must pass before a PR can merge
- Write a scheduled workflow using cron syntax
- Trigger a pipeline failure deliberately and observe the merge block

### Prerequisites

- Week 5 complete: monitoring stack deployed
- GitHub repository with Write access for all team members
- Access to GitHub Container Registry (ghcr.io)

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week06`) is instructor-provided starter/reference content for Week 6, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week06.git temp-week06
rm -rf temp-week06/.git
cp -r temp-week06/docs/. docs/
cp temp-week06/scripts/check-week6.sh scripts/
rm -rf temp-week06
```

> **Why remove `temp-week06/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week06`, so none of the starter files would actually show up when you check `git status`.

`.github/workflows/ci.yml` and `.github/workflows/scheduled-maintenance.yml` are **not** provided as files to pull -- you write both yourself below, following the steps. `docs/` merges into your repo's root-level `docs/`.

---

### Part 1: CI Pipeline for Docker Build and Push

**Step 1.** Create the GitHub Actions workflow directory inside your repo.

```bash
mkdir -p .github/workflows
```

**Step 2.** Create `.github/workflows/ci.yml`.

```yaml
name: CI -- Build and Push Docker Image

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}/flask-app

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata for Docker
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=sha-
            type=ref,event=branch
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: ./week-2/app
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

> **Note on authentication:** This workflow uses `GITHUB_TOKEN`, automatically provided by GitHub Actions. No team member needs to create or store a personal access token for pushes to ghcr.io. `GITHUB_TOKEN` is scoped to the current repository and expires when the workflow finishes.

**Step 3.** Commit and push the workflow.

```bash
git add .github/
git commit -m "feat: add CI workflow for Docker build and push"
git push origin main
```

**Step 4.** Navigate to the Actions tab on your GitHub repository. Wait for the workflow run triggered by your push to complete. If it fails, check the error output and fix.

**Discussion (add to Google Doc):** The workflow triggers on both push to main and on pull requests. What is the difference between these two triggers in terms of when your team gets feedback? What would happen to your team's workflow if CI only ran on pushes to main - what is the cost of finding a broken build after merge? Your CI pipeline builds a Docker image but does not run automated tests on the application code. What would you add to make CI provide stronger guarantees before a push to main?

---

### Part 2: Workflow Secrets and Branch Protection

**Step 5.** Navigate to Settings > Secrets and variables > Actions > New repository secret. Create a secret named `SLACK_WEBHOOK_URL` with a placeholder value (for use in Part 3).

> **Enterprise Pattern:** Workflow secrets are injected at runtime by GitHub. They are never printed in logs, inaccessible to forked repositories by default, and encrypted at rest.

**Discussion (add to Google Doc):** Secrets stored in GitHub are never printed in logs. Is this foolproof? What would a security-conscious team do in addition to relying on GitHub's secret masking?

**Step 6.** Configure branch protection for `main`. Navigate to Settings > Branches > Add classic branch protection rule.

- Branch name pattern: `main`
- Enable: "Require a pull request before merging"
- Enable: "Require status checks to pass before merging"
- Add the `build-and-push` status check
- Enable: "Require branches to be up to date before merging"
- Save the rule.

**Discussion (add to Google Doc):** Branch protection required CI to pass before merging. Name one case where a team might need to bypass branch protection, and describe what governance controls a larger organization would put in place to prevent abuse.

**Step 7.** Create a new branch and introduce a build failure.

```bash
git checkout -b test/failing-build
```

Open `week-2/app/Dockerfile` and change `FROM python:3.11-slim` to `FRMM python:3.11-slim` (intentional syntax error).

```bash
git add week-2/app/Dockerfile
git commit -m "test: intentional build failure to verify branch protection"
git push origin test/failing-build
```

**Step 8.** Open a pull request from `test/failing-build` to `main` on GitHub. Wait for CI to run. Observe that the merge button is disabled and blocked after the build fails.

**Take a screenshot** of the pull request showing the blocked merge and failed check. Add it to your Google Doc.

**Step 9.** Fix the Dockerfile, push the fix, and watch CI re-run.

```bash
git add week-2/app/Dockerfile
git commit -m "fix: restore valid Dockerfile FROM instruction"
git push origin test/failing-build
```

After CI passes, merge the PR on GitHub. Delete the test branch.

**Take a screenshot of the pull request unblocked after CI passes. Add it to your team's Google Doc.**

---

### Part 3: Scheduled Maintenance Workflow

**Step 10.** Create `.github/workflows/scheduled-maintenance.yml`.

```yaml
name: Scheduled Maintenance

on:
  schedule:
    - cron: '0 8 * * 1'
  workflow_dispatch:

jobs:
  weekly-report:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Report workflow run
        run: |
          echo "Weekly maintenance completed at $(date -u)"
          echo "Repository: ${{ github.repository }}"
          echo "Triggered by: ${{ github.event_name }}"

      - name: Compute lowercase image reference
        id: image
        run: echo "ref=ghcr.io/$(echo '${{ github.repository }}' | tr '[:upper:]' '[:lower:]')/flask-app:latest" >> "$GITHUB_OUTPUT"

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Scan image for critical vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ steps.image.outputs.ref }}
          format: 'table'
          exit-code: '0'
          severity: 'CRITICAL'
```

> **Cron syntax:** `0 8 * * 1` means "08:00 UTC every Monday." Five fields: minute, hour, day of month, month, day of week (1 = Monday).

**Discussion (add to Google Doc):** Why did this lab choose GitHub Actions cron syntax instead of a systemd timer running inside your team container?

**Step 11.** Commit the scheduled workflow.

```bash
git add .github/
git commit -m "feat: add weekly scheduled maintenance workflow"
git push origin main
```

**Step 12.** Trigger the workflow manually from the Actions tab.

**Take a screenshot of the Scheduled Maintenance workflow run showing success. Add it to your team's Google Doc.**

---

### Storage Check

```bash
df -h
docker system df
```

Record in your Google Doc under "Week 6 Storage Check."

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-3.md` file in the docs/ directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: CI Workflow Passes on main

Navigate to Actions tab. The most recent run on `main` shows a green checkmark.

#### Validation Check: Branch Protection Configured

Navigate to Settings > Branches. Confirm the `main` rule requires status checks.

#### Validation Check: Scheduled Workflow Runs Successfully

In the Actions tab, confirm the Scheduled Maintenance workflow completed without error when manually triggered.

#### Validation Check: Check Script Passes

```bash
./scripts/check-week6.sh
```

**Take a screenshot of `./scripts/check-week6.sh` passing. Add it to your team's Google Doc.**

**SCRUM Masters:** Before next week & the start of Sprint 4 with week 7's lab, fill out the sprint-3-retrospective and reflect with your team members on your team's work throughout the last two weeks in Sprint 3.

---

### Deliverables

- `.github/workflows/ci.yml` committed (build and push, manual trigger)
- `.github/workflows/scheduled-maintenance.yml` committed
- Branch protection rule configured on `main`
- Screenshot of failed CI blocking a merge
- Screenshot of passing CI after fix
- `./scripts/check-week6.sh` runs clean

---

### Sprint Backlog: Preparing for Week 7

Before leaving today, the Scrum Master ensures the following tickets are open:

- Create a custom ServiceAccount, Role, and RoleBinding for the Flask deployment
- Write NetworkPolicies: default-deny plus explicit allows (nginx→flask, flask→postgres, ingress→nginx)
- Add a SecurityContext to the Flask deployment in infrastructure/flask.tf
- Add a Trivy image vulnerability scan job to the CI workflow
- Confirm `tofu plan` shows no drift after all changes are applied
- Update Google Doc with Week 7 reflections

---
