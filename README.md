# Critical Thinking Project: Source Code Management for a Distributed Development Team

**Prepared by:** Israel Oginni (Senior DevOps Engineer)  
**Target Audience:** Engineering Leadership & Development Team  

---

## Task 1: SCM Evaluation — Moving from SVN to Git

Our engineering team is shifting to a fully remote, distributed model, making our reliance on Apache Subversion (SVN) a severe operational bottleneck.

### Drawbacks of Centralized VCS (SVN)
* **Single Point of Failure:** SVN relies entirely on a single central server. If that server goes down, no developer can commit changes, review code history, or create branches.
* **High Network Latency:** Every `svn commit` or status update requires a round-trip network request to the central server, adding noticeable delay for remote engineers.
* **Rigid Branching Model:** SVN treats branches as full directory trees. Creating and merging them is slow and heavy, discouraging developers from isolating work properly.

### Advantages of Distributed VCS (Git)
* **Full Local Redundancy:** Git is distributed. When a developer clones a repository, they copy the entire project database locally and can commit, inspect logs, and branch offline.
* **Instant Local Operations:** Because commit history resides on local disk storage, switching branches or inspecting logs happens almost instantly.
* **Lightweight Branching:** Git tracks changes using a Directed Acyclic Graph (DAG). Branches are tiny pointers to commits, making parallel feature development fast and clean.

---

## Task 2: Team Git Workflow Guide

To keep our `main` branch stable while developers work on multiple features simultaneously, we enforce a **Feature Branching Workflow**.

### 1. Branch Creation
Never commit code directly to `main`. Always create a dedicated branch for each task:
```bash
# Update local main branch
git checkout main
git pull origin main

# Create and switch to a feature branch
git checkout -b feature/user-authentication
```

### 2. Pull Requests & Code Reviews
* Push the feature branch to GitHub (`git push origin feature/user-authentication`).
* Open a **Pull Request (PR)** targeting the `main` branch.
* Direct self-merging is blocked; at least one peer engineer must review and approve the PR.

### 3. Rebase and Synchronization
If `main` advances while working on a feature, synchronize the local branch before merging:
```bash
git checkout feature/user-authentication
git pull --rebase origin main
```

---

## Task 3: Automating Code Quality with CI/CD

To catch bugs before code reaches production, we use **GitHub Actions** via `.github/workflows/test-and-deploy.yml`:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Check out repository
      uses: actions/checkout@v4

    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'

    - name: Install dependencies
      run: npm ci

    - name: Run automated tests
      run: npm test

    - name: Deploy to Staging Environment
      if: github.ref == 'refs/heads/main' && github.event_name == 'push'
      run: ./scripts/deploy-staging.sh
```

**How It Works:** Whenever a PR is opened or updated, GitHub Actions spins up an isolated container, installs dependencies, and runs unit tests. If any test fails, GitHub blocks the PR from merging into `main`.

---

## Task 4: Enforcing Security Best Practices

To protect our codebase across a remote team, we enforce the following security controls:

1. **Branch Protection:** Rules on `main` require at least 1 approving code review and passing CI status checks before merging. Force pushes and branch deletions are disabled.
2. **SSH Key Management:** Password authentication over HTTPS is disabled. Developers must generate an SSH key pair (`ssh-keygen -t ed25519`) and attach their public key to GitHub.
3. **Signed Commits:** Developers sign commits using GPG or SSH keys so GitHub displays a **Verified** badge, preventing author spoofing:
```bash
git commit -S -m "Fix: Update session timeout validation"
```

---

## Task 5: Incident Resolution — Handling Merge Conflicts

### The Scenario
Two developers updated the same block in `index.html` on separate branches, causing a merge conflict when integrating into `main`.

### Resolution Steps
1. Pull the latest `main` branch and attempt the merge locally:
```bash
git checkout main
git pull origin main
git checkout feature/ui-update
git merge main
```

2. Open `index.html` in an editor to inspect the conflict markers:
```html
<<<<<<< HEAD
<h1>Welcome to the Client Dashboard</h1>
=======
<h1>Welcome to the Customer Portal</h1>
>>>>>>> main
```

3. Consult both developers, retain the approved header, remove the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), and save the file.

4. Stage the resolved file, commit the fix, and push:
```bash
git add index.html
git commit -m "Fix: Reconcile heading text conflict in index.html"
git push origin feature/ui-update
```

### Prevention Strategy
* **Smaller PRs:** Merge small updates every 1–2 days rather than keeping branches open for weeks.
* **Active Communication:** Notify teammates in team channels before editing shared core files.
