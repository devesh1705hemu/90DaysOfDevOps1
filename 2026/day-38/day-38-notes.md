# Day 38 - YAML Basics

## 📌 What is YAML?

**YAML** stands for **YAML Ain't Markup Language**.

It is a human-readable data serialization format commonly used for:

- CI/CD pipelines
- GitHub Actions workflows
- Docker Compose
- Kubernetes manifests
- Ansible playbooks
- Application configuration files

### Why YAML is important for DevOps

YAML is heavily used to define infrastructure, applications, and automation workflows as configuration.

For example, GitHub Actions uses YAML to define:

```yaml
name: CI Pipeline

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run tests
        run: npm test
```

---

# 1. YAML Basic Syntax

YAML mainly uses:

- Key-value pairs
- Lists
- Nested objects
- Indentation
- Boolean values
- Strings
- Multi-line strings

### Basic Key-Value Pair

```yaml
name: Devesh Arya
role: DevOps Engineer
experience_years: 0
learning: true
```

### Important Rule

YAML uses **indentation to represent structure**.

Use **spaces**, not tabs.

Recommended indentation:

```yaml
server:
  name: web-server
  port: 80
```

---

# 2. Key-Value Pairs

The basic structure is:

```yaml
key: value
```

Example:

```yaml
name: Devesh Arya
role: DevOps Engineer
experience_years: 0
learning: true
```

### Important Points

- `:` separates key and value.
- YAML is case-sensitive.
- Indentation matters.
- Spaces are preferred instead of tabs.
- Boolean values can be `true` or `false`.

### Boolean vs String

```yaml
learning: true
```

Here `true` is a **boolean**.

```yaml
learning: "true"
```

Here `"true"` is a **string**.

---

# 3. YAML Lists

There are two common ways to write lists.

## Method 1: Block/List Format

```yaml
tools:
  - Docker
  - Kubernetes
  - Git
  - GitHub Actions
  - Terraform
```

Each item starts with `-`.

## Method 2: Inline Format

```yaml
hobbies: [Learning, Coding, Reading]
```

### Key Point

The two common YAML list formats are:

1. **Block format**
2. **Inline format**

Block format is generally easier to read when the list contains many items.

---

# 4. Nested Objects

YAML supports nested structures using indentation.

Example:

```yaml
server:
  name: web-server
  ip: 192.168.1.10
  port: 80

database:
  host: localhost
  name: devops_db
  credentials:
    user: admin
    password: secret123
```

Here:

```yaml
server:
```

contains:

```yaml
name
ip
port
```

And:

```yaml
credentials:
```

is nested inside `database`.

### Structure

```text
database
└── credentials
    ├── user
    └── password
```

### Important

Indentation defines the hierarchy.

Correct:

```yaml
database:
  credentials:
    user: admin
```

Incorrect:

```yaml
database:
  credentials:
  user: admin
```

The second example changes the structure because `user` is no longer nested under `credentials`.

---

# 5. YAML Indentation

YAML does not use `{}` or `[]` to define nested objects in the normal block style.

Instead, it uses indentation.

Example:

```yaml
server:
  name: web-server
  port: 80
```

Think of indentation as defining the parent-child relationship.

### Recommended

Use **2 spaces** for indentation.

```yaml
server:
  name: web-server
  port: 80
```

### Never use tabs

Incorrect:

```yaml
server:
	name: web-server
```

Tabs can cause YAML parsing/validation errors.

---

# 6. Multi-line Strings

YAML provides two important operators for multi-line text:

- `|`
- `>`

## `|` Literal Block

The `|` operator preserves newlines.

Example:

```yaml
startup_script: |
  #!/bin/bash
  echo "Starting server"
  systemctl start nginx
  echo "Server started"
```

The line breaks are preserved.

### Use `|` when:

- Writing shell scripts
- Writing configuration files
- Writing certificates
- Preserving exact line breaks
- Writing multi-line commands

---

## `>` Folded Block

The `>` operator folds multiple lines into a single line.

Example:

```yaml
description: >
  This is a long description
  that is written across
  multiple lines.
```

The lines are treated as one folded paragraph.

### Use `>` when:

- Writing long descriptions
- Writing readable paragraphs
- You want to wrap long text across multiple lines
- Exact line breaks are not important

### Quick Difference

| Operator | Behavior |
|---|---|
| `|` | Preserves newlines |
| `>` | Folds newlines into spaces |

### Easy way to remember

```text
|  → Preserve formatting
>  → Fold text
```

---

# 7. Comments in YAML

Comments start with `#`.

Example:

```yaml
# Server configuration

server:
  name: web-server
  port: 80
```

Comments are ignored by the YAML parser.

They are useful for explaining configuration.

---

# 8. Strings and Quotes

Strings normally do not require quotes.

```yaml
name: Devesh
role: DevOps Engineer
```

Quotes can be used when special characters or ambiguity may cause problems.

```yaml
message: "Hello: DevOps"
```

Single quotes:

```yaml
message: 'Hello DevOps'
```

Double quotes:

```yaml
message: "Hello DevOps"
```

### Important

Be careful with values containing special characters such as:

```text
:
#
```

Quoting can make the intended value clearer.

---

# 9. YAML File Example

### `person.yaml`

```yaml
name: Devesh Arya
role: DevOps Engineer
experience_years: 0
learning: true

tools:
  - Linux
  - Git
  - Docker
  - GitHub Actions
  - AWS

hobbies: [Coding, Learning, Reading]
```

---

# 10. Server YAML Example

### `server.yaml`

```yaml
server:
  name: web-server
  ip: 192.168.1.10
  port: 80

database:
  host: localhost
  name: devops_db
  credentials:
    user: admin
    password: secret123

startup_script: |
  #!/bin/bash
  echo "Starting server"
  systemctl start nginx
  echo "Server started"

description: >
  This server is used for
  hosting a web application
  in a development environment.
```

---

# 11. YAML Validation

YAML is sensitive to syntax and indentation, so validation is important.

One option is `yamllint`.

Install:

```bash
pip install yamllint
```

Validate:

```bash
yamllint person.yaml
```

Validate another file:

```bash
yamllint server.yaml
```

### What validation helps detect

- Incorrect indentation
- Tabs
- Syntax errors
- Incorrect formatting
- Invalid YAML structure

---

# 12. Useful YAML Commands

Display a YAML file:

```bash
cat person.yaml
```

Validate with yamllint:

```bash
yamllint person.yaml
```

Validate another file:

```bash
yamllint server.yaml
```

Check the file:

```bash
cat -n person.yaml
```

`cat -n` displays line numbers, which can help identify indentation problems.

---

# 13. Spot the Difference

### Correct

```yaml
name: devops

tools:
  - docker
  - kubernetes
```

### Broken

```yaml
name: devops

tools:
- docker
  - kubernetes
```

The indentation of the list items is inconsistent.

Correct structure:

```yaml
tools:
  - docker
  - kubernetes
```

### Key Lesson

YAML structure depends heavily on indentation.

---

# 14. YAML vs JSON

YAML and JSON can both represent structured data.

### YAML

```yaml
server:
  name: web-server
  port: 80
```

### JSON

```json
{
  "server": {
    "name": "web-server",
    "port": 80
  }
}
```

### YAML Advantages

- Easier for humans to read
- Less punctuation
- Supports comments
- Common in DevOps tools
- Excellent for configuration files

---

# 15. YAML in CI/CD

YAML becomes especially important when working with CI/CD.

For example, a GitHub Actions workflow:

```yaml
name: CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test
```

### Important CI/CD YAML Concepts

```text
Workflow
   ↓
Events
   ↓
Jobs
   ↓
Steps
   ↓
Commands / Actions
```

YAML defines the structure, while GitHub Actions executes the workflow.

---

# 16. YAML in Real DevOps Tools

YAML is not limited to GitHub Actions.

### GitHub Actions

```text
.github/workflows/ci.yml
```

Used to define CI/CD workflows.

### Docker Compose

```text
docker-compose.yml
```

Used to define multi-container applications.

### Kubernetes

```text
deployment.yaml
service.yaml
configmap.yaml
```

Used to define Kubernetes resources.

### Ansible

```text
playbook.yml
```

Used to define automation tasks.

---

# 17. Common YAML Mistakes

## Mistake 1: Using Tabs

```yaml
server:
	name: web-server
```

Use spaces instead.

---

## Mistake 2: Wrong Indentation

```yaml
server:
  name: web-server
 port: 80
```

Correct:

```yaml
server:
  name: web-server
  port: 80
```

---

## Mistake 3: Confusing Boolean and String

```yaml
learning: "true"
```

This is a string.

Use:

```yaml
learning: true
```

if you need a boolean.

---

## Mistake 4: Incorrect List Indentation

Incorrect:

```yaml
tools:
- docker
  - kubernetes
```

Correct:

```yaml
tools:
  - docker
  - kubernetes
```

---

## Mistake 5: Forgetting the Colon

Incorrect:

```yaml
name Devesh
```

Correct:

```yaml
name: Devesh
```

---

# 18. YAML Best Practices

- Use **2 spaces** for indentation.
- Never use tabs.
- Keep indentation consistent.
- Use meaningful key names.
- Keep configuration readable.
- Validate YAML before committing.
- Avoid unnecessary quotes.
- Do not store secrets directly in YAML.
- Use environment variables or secret managers for sensitive values.
- Keep CI/CD workflows simple and maintainable.

### Important Security Rule

Never commit secrets like:

```yaml
password: MyRealPassword
api_key: my-secret-key
aws_secret_access_key: SECRET
```

Instead, use:

```yaml
password: ${{ secrets.DB_PASSWORD }}
```

or an appropriate secret manager.

---

# 19. Interview Questions

### Q1. What is YAML?

YAML is a human-readable data serialization language commonly used for configuration and automation.

### Q2. Why is YAML important in DevOps?

Because tools such as GitHub Actions, Docker Compose, Kubernetes, and Ansible use YAML for configuration and automation.

### Q3. Why is indentation important in YAML?

Indentation defines the hierarchy and relationship between elements.

### Q4. Can we use tabs in YAML?

No. Use spaces for indentation.

### Q5. What are the two ways to represent a list?

Block format:

```yaml
tools:
  - docker
  - kubernetes
```

Inline format:

```yaml
tools: [docker, kubernetes]
```

### Q6. What is the difference between `|` and `>`?

`|` preserves newlines, while `>` folds multiple lines into a single line.

### Q7. What is the difference between `true` and `"true"`?

`true` is a boolean value.

`"true"` is a string.

### Q8. How can you validate YAML?

Using tools such as `yamllint` or a YAML validator.

Example:

```bash
yamllint file.yaml
```

### Q9. Where is YAML used in DevOps?

Common examples:

- GitHub Actions
- Docker Compose
- Kubernetes
- Ansible
- CI/CD pipelines
- Configuration management

---

# 20. Day 38 Key Takeaways

### 1. YAML is configuration language used heavily in DevOps

I learned how YAML represents structured configuration using key-value pairs, lists, and nested objects.

### 2. Indentation is critical

YAML uses indentation to define hierarchy. I need to use spaces consistently and avoid tabs.

### 3. YAML is fundamental for CI/CD

GitHub Actions workflows are written in YAML, so understanding YAML syntax is necessary before creating reliable CI/CD pipelines.

---

# 21. Practical Implementation

Today I created:

```text
day-38-yaml/
├── day-38-yaml.md
├── person.yaml
└── server.yaml
```

### Files

`person.yaml`

```yaml
name: Devesh Arya
role: DevOps Engineer
experience_years: 0
learning: true

tools:
  - Linux
  - Git
  - Docker
  - GitHub Actions
  - AWS

hobbies: [Coding, Learning, Reading]
```

`server.yaml`

```yaml
server:
  name: web-server
  ip: 192.168.1.10
  port: 80

database:
  host: localhost
  name: devops_db
  credentials:
    user: admin
    password: secret123

startup_script: |
  #!/bin/bash
  echo "Starting server"
  systemctl start nginx
```

### Validation

```bash
yamllint person.yaml
yamllint server.yaml
```

---


```

**Day 38 completed: YAML fundamentals understood and practiced.**
