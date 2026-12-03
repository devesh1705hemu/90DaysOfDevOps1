# Day 39 - What is CI/CD?

## 1. What is CI/CD?

**CI/CD** is a software development practice used to automate the process of integrating, testing, building, and delivering/deploying code.

```text
Developer
    ↓
Code Push
    ↓
CI/CD Pipeline
    ↓
Build → Test → Deploy
```

### Why CI/CD is needed

Without CI/CD, teams may:

- Test code manually
- Deploy manually
- Introduce bugs into production
- Face integration conflicts
- Spend more time on repetitive tasks
- Have inconsistent deployment processes

---

# 2. The "It Works on My Machine" Problem

"It works on my machine" means the application works in one developer's environment but fails in another environment.

### Possible reasons

- Different OS
- Different dependency versions
- Different runtime versions
- Missing environment variables
- Different configurations
- Different database versions

### DevOps solution

Use consistent environments and automate:

```text
Code
 ↓
Build
 ↓
Test
 ↓
Package
 ↓
Deploy
```

Containers such as Docker can also help create consistent environments.

---

# 3. Continuous Integration (CI)

**Continuous Integration** means developers frequently integrate their code into a shared repository and automatically run checks such as build and tests.

### CI usually performs

```text
Code Push
   ↓
Build
   ↓
Test
   ↓
Code Quality Checks
```

### What CI catches

- Compilation/build errors
- Failed tests
- Integration problems
- Code quality issues
- Dependency problems

### Real-world example

A developer pushes code to GitHub.

GitHub Actions automatically:

1. Installs dependencies
2. Runs tests
3. Builds the application

If a test fails, the team gets feedback before the code reaches production.

---

# 4. Continuous Delivery

**Continuous Delivery** means code that passes CI is automatically prepared and kept ready for deployment.

The deployment to production usually requires a **manual approval or decision**.

```text
Code
 ↓
Build
 ↓
Test
 ↓
Package
 ↓
Staging
 ↓
Manual Approval
 ↓
Production
```

### Key point

**Delivery = Ready to deploy**

The software is automatically prepared, but production deployment may still require human approval.

### Real-world example

After successful testing, a Docker image is created and deployed to staging.

A developer or release manager approves the production deployment.

---

# 5. Continuous Deployment

**Continuous Deployment** goes one step further.

Every change that successfully passes the required automated checks can be automatically deployed to production.

```text
Code
 ↓
Build
 ↓
Test
 ↓
Deploy
 ↓
Production
```

### Key point

**Deployment = Automatically deployed**

No manual production approval is required for every successful change.

### Real-world example

A company has strong automated testing and monitoring.

A developer pushes code, all checks pass, and the application is automatically deployed to production.

---

# 6. CI vs Continuous Delivery vs Continuous Deployment

| Concept | Main Idea |
|---|---|
| CI | Automatically integrate, build, and test code |
| Continuous Delivery | Automatically prepare validated code for deployment |
| Continuous Deployment | Automatically deploy validated code to production |

### Easy way to remember

```text
CI
↓
Code is tested

Continuous Delivery
↓
Code is ready to deploy

Continuous Deployment
↓
Code is automatically deployed
```

---

# 7. Pipeline Anatomy

A CI/CD pipeline is made up of multiple components.

## Trigger

A **trigger** starts the pipeline.

Examples:

```text
git push
Pull Request
Manual trigger
Scheduled trigger
```

Example:

```yaml
on:
  push:
    branches:
      - main
```

---

## Stage

A **stage** represents a logical phase of the pipeline.

Examples:

```text
Build
Test
Deploy
```

Example pipeline:

```text
Build → Test → Deploy
```

---

## Job

A **job** is a unit of work executed by a runner.

Example:

```text
Test Job
 ├── Install dependencies
 ├── Run tests
 └── Generate report
```

A stage can contain one or more jobs.

---

## Step

A **step** is an individual command or action inside a job.

Example:

```text
Job
 ↓
Step 1 → Checkout code
Step 2 → Install dependencies
Step 3 → Run tests
```

---

## Runner

A **runner** is the machine/environment that executes a job.

Examples:

```text
Ubuntu
Windows
macOS
Self-hosted machine
```

GitHub Actions example:

```yaml
runs-on: ubuntu-latest
```

---

## Artifact

An **artifact** is an output produced by a job that can be stored or used later.

Examples:

- Build files
- `.zip` files
- Test reports
- Docker images
- Application packages

Example flow:

```text
Source Code
    ↓
Build
    ↓
Application Artifact
    ↓
Deploy
```

---

# 8. Complete Pipeline Flow

A common CI/CD pipeline can look like:

```text
Developer
    ↓
Push Code
    ↓
Trigger
    ↓
Build
    ↓
Test
    ↓
Docker Build
    ↓
Docker Image
    ↓
Staging Deployment
    ↓
Production Deployment
```

---

# 9. Example Pipeline Scenario

### Scenario

Developer pushes code to GitHub.

```text
Developer
    ↓
GitHub Push
    ↓
CI/CD Trigger
    ↓
Build
    ↓
Automated Tests
    ↓
Docker Image Build
    ↓
Deploy to Staging
```

### Important idea

The pipeline automatically performs repetitive tasks instead of requiring the developer to manually execute every step.

---

# 10. CI/CD Pipeline Diagram

Basic text-based diagram:

```text
┌──────────────┐
│   Developer  │
└──────┬───────┘
       │ Push
       ↓
┌──────────────┐
│   Trigger    │
└──────┬───────┘
       ↓
┌──────────────┐
│    Build     │
└──────┬───────┘
       ↓
┌──────────────┐
│     Test     │
└──────┬───────┘
       ↓
┌──────────────┐
│ Docker Build │
└──────┬───────┘
       ↓
┌──────────────┐
│    Staging   │
└──────────────┘
```

---

# 11. CI/CD Tools

CI/CD is a **practice**, not a specific tool.

Popular tools include:

- GitHub Actions
- Jenkins
- GitLab CI/CD
- CircleCI
- Azure Pipelines

These tools provide mechanisms to implement CI/CD workflows.

---

# 12. What Happens When a Pipeline Fails?

A failed pipeline is not necessarily a bad thing.

Example:

```text
Code Push
   ↓
Build ✅
   ↓
Test ❌
   ↓
Pipeline Stops
```

The failure prevents potentially broken code from moving further through the pipeline.

### Key idea

**A pipeline failure provides fast feedback and protects later environments.**

---

# 13. CI/CD Benefits

### Faster feedback

Developers know about problems earlier.

### Automation

Reduces repetitive manual work.

### Consistency

Every deployment follows the same defined process.

### Faster releases

Teams can release changes more frequently.

### Better quality

Automated tests catch problems before deployment.

### Reduced deployment risk

Small, automated changes are generally easier to identify and troubleshoot.

---

# 14. CI/CD vs Manual Deployment

### Manual

```text
Developer
   ↓
Build manually
   ↓
Test manually
   ↓
Copy files
   ↓
Deploy manually
```

### CI/CD

```text
Developer
   ↓
Push code
   ↓
Pipeline
   ↓
Build
   ↓
Test
   ↓
Deploy
```

The main difference is **automation and repeatability**.

---

# 15. Important CI/CD Terminology

| Term | Meaning |
|---|---|
| CI | Continuous Integration |
| CD | Continuous Delivery / Continuous Deployment |
| Pipeline | Automated sequence of tasks |
| Trigger | Event that starts a pipeline |
| Stage | Logical phase of pipeline |
| Job | Unit of work |
| Step | Individual action/command |
| Runner | Environment executing a job |
| Artifact | Output produced by a job |
| Deployment | Releasing application to an environment |

---

# 16. Real-World DevOps Flow

A practical DevOps workflow can look like:

```text
Developer
    ↓
Git
    ↓
GitHub
    ↓
GitHub Actions
    ↓
Build
    ↓
Test
    ↓
Docker
    ↓
Docker Registry
    ↓
Cloud / Server
    ↓
Application
```

This is the type of workflow I can implement using the tools I am learning.

---

# 17. Key Takeaways

- CI/CD automates software integration, testing, delivery, and deployment.
- CI focuses mainly on frequently integrating and testing code.
- Continuous Delivery keeps validated software ready for deployment.
- Continuous Deployment automatically releases validated changes to production.
- A pipeline consists of triggers, stages, jobs, steps, runners, and artifacts.
- CI/CD reduces manual work and provides faster feedback.
- A failed pipeline is useful because it can stop bad code from progressing.
- GitHub Actions is a tool used to implement CI/CD, not CI/CD itself.
- Docker can be integrated into CI/CD to build and package applications consistently.

---

# 18. Interview Quick Revision

**Q: What is CI?**  
A: Automatically integrating code changes and running build/tests to detect problems early.

**Q: What is Continuous Delivery?**  
A: Automatically preparing validated software so it is ready for deployment, usually with manual production approval.

**Q: What is Continuous Deployment?**  
A: Automatically deploying validated changes to production.

**Q: What is a runner?**  
A: The machine/environment where a CI/CD job executes.

**Q: What is an artifact?**  
A: An output produced by a pipeline job, such as a build package, test report, or deployable file.

**Q: Is CI/CD a tool?**  
A: No. CI/CD is a software development and delivery practice. Tools such as GitHub Actions and Jenkins implement it.

**Q: Is a failed pipeline bad?**  
A: Not necessarily. A failure can provide fast feedback and prevent broken code from progressing.

---


```

**Main learning:** CI/CD is about creating a reliable, repeatable, automated path from code change to deployment.
