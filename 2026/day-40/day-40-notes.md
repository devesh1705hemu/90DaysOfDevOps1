# Day 40 – My First GitHub Actions Workflow

## Overview

Today, I created my first GitHub Actions workflow and learned how CI/CD automation works in practice.

Instead of manually executing commands, I used GitHub Actions to automate tasks whenever code is pushed to a specific branch.

**Objective:** Understand GitHub Actions fundamentals, workflow structure, jobs, steps, runners, and environment variables.

---

## 1. Project Structure

Created a public GitHub repository named `github-actions-practice`.

```text
github-actions-practice/
│
├── .github/
│   └── workflows/
│       └── hello.yml
│
└── day-40-first-workflow.md
```

### Commands Used

```bash
# Clone repository
git clone <your-repository-url>

# Navigate into repository
cd github-actions-practice

# Create workflow directory
mkdir -p .github/workflows

# Create workflow file
touch .github/workflows/hello.yml
```

---

## 2. Task 1 – Set Up

**What I did:**

1. Created a public GitHub repository.
2. Cloned the repository locally.
3. Created `.github/workflows/`.
4. Created the `hello.yml` workflow file.

**Important:** GitHub automatically detects workflow YAML files stored inside `.github/workflows/`.

---

## 3. Task 2 – Hello Workflow

Created my first GitHub Actions workflow.

### File: `.github/workflows/hello.yml`

```yaml
name: Hello Workflow

on:
  push:
    branches:
      - main

jobs:
  greet:
    runs-on: ubuntu-latest

    steps:
      # Step 1: Checkout repository
      - name: Checkout code
        uses: actions/checkout@v4

      # Step 2: Print greeting
      - name: Print greeting
        run: echo "Hello from GitHub Actions!"
```

### Explanation

- `name`: Defines the workflow name.
- `on`: Defines the event that triggers the workflow.
- `push`: Runs the workflow when code is pushed.
- `branches`: Specifies which branch triggers the workflow.
- `jobs`: Defines the jobs inside the workflow.
- `greet`: Unique identifier for the job.
- `runs-on`: Specifies the runner environment.
- `steps`: Defines the tasks executed by the job.
- `uses`: Executes an existing GitHub Action.
- `run`: Executes a shell command.

### Expected Output

```text
Hello from GitHub Actions!
```

**Verification:** Open GitHub → Actions → Hello Workflow → greet.

---

## 4. Task 3 – Understand the Anatomy of GitHub Actions

| Keyword | Explanation |
|---|---|
| `on:` | Defines workflow trigger events. |
| `jobs:` | Contains one or more jobs. |
| `runs-on:` | Defines the machine where the job runs. |
| `steps:` | Contains sequential tasks inside a job. |
| `uses:` | Executes a reusable action. |
| `run:` | Executes shell commands. |
| `name:` | Gives a readable name to a workflow, job, or step. |

### Important Concepts

**Workflow:** An automated process defined in a YAML file.

**Job:** A collection of steps executed on a runner.

**Runner:** A machine that executes GitHub Actions workflows.

**Step:** An individual task inside a job.

**Action:** A reusable unit of automation.

---

## 5. Task 4 – Add More Steps

Updated my workflow to display additional information about the GitHub Actions environment.

### Updated File: `.github/workflows/hello.yml`

```yaml
name: Hello Workflow

on:
  push:
    branches:
      - main

jobs:
  greet:
    runs-on: ubuntu-latest

    steps:
      # Step 1: Checkout repository
      - name: Checkout code
        uses: actions/checkout@v4

      # Step 2: Print greeting
      - name: Print greeting
        run: echo "Hello from GitHub Actions!"

      # Step 3: Print current date and time
      - name: Show date and time
        run: date

      # Step 4: Print branch name
      - name: Show branch name
        run: echo "Branch: $GITHUB_REF_NAME"

      # Step 5: List repository files
      - name: List repository files
        run: ls -la

      # Step 6: Print operating system
      - name: Show operating system
        run: echo "Runner OS: $RUNNER_OS"
```

### Commands and Environment Variables

| Command / Variable | Purpose |
|---|---|
| `date` | Displays current date and time. |
| `ls -la` | Lists all files, including hidden files. |
| `$GITHUB_REF_NAME` | Returns the branch or tag name that triggered the workflow. |
| `$RUNNER_OS` | Returns the runner operating system. |
| `$GITHUB_REPOSITORY` | Returns the repository name in owner/repository format. |
| `$GITHUB_ACTOR` | Returns the username that initiated the workflow. |
| `$GITHUB_WORKSPACE` | Returns the repository workspace directory. |

### Expected Output

```text
Hello from GitHub Actions!

Fri Dec 04 08:00:00 UTC 2026

Branch: main

Repository files listed successfully.

Runner OS: Linux
```

*Note: The date and time above are illustrative. The actual output depends on the workflow execution time.*

---

## 6. Task 5 – Break It On Purpose

To understand how GitHub Actions handles failures, I intentionally added a failing command.

### Example: Introduce a Failure

```yaml
- name: Test pipeline failure
  run: exit 1
```

### What happened?

- The command returned a non-zero exit code.
- The step failed.
- The job was marked as failed.
- Subsequent steps were skipped by default.
- GitHub Actions displayed a red cross in the Actions tab.

### How to Read the Error

1. Open the GitHub repository.
2. Navigate to the Actions tab.
3. Open the failed workflow run.
4. Select the failed job.
5. Expand the failed step.
6. Read the error message and exit code.

### Fix the Failure

Remove the intentionally failing command or replace it with a successful command.

```yaml
- name: Test pipeline success
  run: echo "Pipeline is working successfully!"
```

Push the corrected workflow again and verify that the pipeline passes.

---

## 7. Git Commands Used

```bash
# Check current branch
git branch --show-current

# Check repository status
git status

# Add workflow and documentation
git add .

# Commit changes
git commit -m "Complete Day 40 GitHub Actions workflow"

# Push changes
git push origin main
```

---

## 8. Common Errors and Solutions

| Error | Solution |
|---|---|
| YAML indentation error | Use consistent spaces. Avoid tabs. |
| Invalid workflow file | Check YAML syntax and workflow structure. |
| Workflow not triggering | Verify the branch and trigger configuration. |
| Checkout action error | Check the action version and repository permissions. |
| Command failed | Read the step logs and check the exit code. |

### Important YAML Learning

YAML is indentation-sensitive.

Correct structure:

```yaml
jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Print message
        run: echo "Hello"
```

Incorrect indentation can cause workflow validation errors.

---

## 9. Real-World Implementation

GitHub Actions can automate repetitive software development tasks.

Examples:

1. **Automated Testing:** Run tests whenever developers push code.
2. **Continuous Integration:** Automatically build and validate code changes.
3. **Continuous Deployment:** Deploy applications after successful builds and tests.
4. **Code Quality:** Run linting and security checks.
5. **Docker Automation:** Build and push Docker images to Docker Hub or a container registry.
6. **Cloud Deployment:** Deploy applications to AWS, Azure, or Google Cloud.

### Example CI/CD Flow

```text
Developer writes code
        |
        v
   Git Push
        |
        v
 GitHub Actions
        |
        v
   Checkout Code
        |
        v
   Install Dependencies
        |
        v
   Run Tests
        |
        v
   Build Application
        |
        v
   Deploy Application
```

---

## 10. What I Learned Today

- Created my first GitHub Actions workflow.
- Understood workflow triggers and branch-specific execution.
- Learned the difference between jobs and steps.
- Used `actions/checkout` to access repository code.
- Executed Linux commands on an Ubuntu runner.
- Worked with GitHub predefined environment variables.
- Understood how GitHub Actions handles failed commands.
- Learned how to debug YAML indentation and workflow errors.
- Observed successful and failed pipeline executions.



## 12. Interview Questions and Answers

**Q1. What is GitHub Actions?**

GitHub Actions is a CI/CD automation platform that allows developers to automate workflows directly inside GitHub repositories.

**Q2. What is a GitHub Actions workflow?**

A workflow is an automated process defined in a YAML file inside `.github/workflows/`.

**Q3. What is a runner?**

A runner is a machine that executes workflow jobs.

**Q4. What is the difference between `uses` and `run`?**

`uses` executes an existing action, whereas `run` executes shell commands.

**Q5. What is `actions/checkout`?**

It is an action that checks out the repository code into the runner workspace.

**Q6. What happens when a step fails?**

The step receives a non-zero exit code, and the job normally stops executing subsequent steps.

**Q7. What is `$GITHUB_REF_NAME`?**

It is a predefined GitHub Actions environment variable that provides the triggering branch or tag name.

**Q8. What is `$RUNNER_OS`?**

It identifies the operating system of the runner, such as Linux, Windows, or macOS.

**Q9. Can a workflow contain multiple jobs?**

Yes. A workflow can contain multiple jobs that can run in parallel or depend on each other.

**Q10. Why is YAML used in GitHub Actions?**

YAML provides a readable configuration format for defining workflow triggers, jobs, steps, and automation commands.

---

