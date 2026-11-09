# Day 35 – Multi-Stage Builds & Docker Hub

## 📌 Overview

Today's goal is to understand how to build **small, secure, reproducible Docker images** and distribute them using **Docker Hub**.

The main concepts covered today are:

- Single-stage Docker builds
- Multi-stage Docker builds
- Image size optimization
- Minimal base images
- Alpine vs Debian-based images
- Running containers as non-root users
- Docker image layers
- Docker Hub
- Image tagging and versioning
- Pushing and pulling images
- Docker image best practices

---

# 🧠 Theory

## 1. What is a Docker Image?

A Docker image is a packaged, read-only template containing everything required to run an application.

It can contain:

- Application code
- Runtime
- Libraries
- Dependencies
- Configuration
- System utilities

A container is created from an image.

```text
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Container
```

---

# 2. What is a Single-Stage Build?

In a single-stage Docker build, the same image contains everything required to build and run the application.

Example:

```dockerfile
FROM node:22

WORKDIR /app

COPY app.js .

CMD ["node", "app.js"]
```

The problem with larger applications is that build environments may contain:

- Compilers
- Build tools
- Development dependencies
- Source code
- Package managers
- Temporary files

Many of these are not required when the application is actually running.

Therefore, shipping everything in the final image can make the image unnecessarily large.

---

# 3. What is a Multi-Stage Build?

A multi-stage Dockerfile uses multiple `FROM` instructions.

Typically:

```text
Stage 1
Build Environment
    ↓
Compile / Build
    ↓
Application Artifact
    ↓
Stage 2
Runtime Environment
    ↓
Small Production Image
```

The first stage contains the tools required to build the application.

The second stage contains only what is required to run the application.

Example:

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY app.js .

RUN mkdir -p dist && cp app.js dist/app.js

FROM node:22-alpine

WORKDIR /app

COPY --from=builder /app/dist/app.js .

CMD ["node", "app.js"]
```

The important instruction is:

```dockerfile
COPY --from=builder
```

It allows us to copy only the required artifact from the builder stage.

---

# 4. Why Use Multi-Stage Builds?

Multi-stage builds can provide:

### Smaller images

Build tools and unnecessary files are excluded from the final image.

### Better security

A smaller image generally has fewer unnecessary packages and components.

### Faster deployment

Smaller images can be:

- Uploaded faster
- Downloaded faster
- Started faster

### Better production environments

Production containers should contain only what they actually need.

---

# 5. Important Note About Image Size

Multi-stage builds do **not automatically guarantee** a smaller image.

The biggest benefit appears when the build stage contains things such as:

```text
Compiler
Development dependencies
Build tools
Source code
Temporary files
```

which are not copied into the final image.

For today's simple Node.js Hello World application, the difference may be relatively small because there is almost nothing to build.

A real TypeScript, Go, Java, or frontend application demonstrates the advantage much more clearly.

---

# 6. What Are Docker Image Layers?

Docker images are constructed from layers.

For example:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
CMD ["node", "app.js"]
```

Several instructions create filesystem layers.

Docker can reuse unchanged layers through its build cache.

This makes subsequent builds faster.

Reducing unnecessary layers and, more importantly, reducing unnecessary files in the final image helps optimize images.

---

# 7. Alpine vs Debian-Based Images

Alpine Linux is designed to be lightweight.

Example:

```dockerfile
FROM node:22.20.0-alpine
```

A Debian-based Node image can be larger:

```dockerfile
FROM node:22.20.0-bookworm
```

### Alpine advantages

- Smaller image
- Fewer packages
- Good for lightweight containers

### Alpine disadvantages

Alpine uses `musl libc`, while Debian-based distributions generally use `glibc`.

Some applications or native dependencies can behave differently on Alpine.

Therefore:

> Smallest image is not always the best image.

Compatibility, security, performance and maintainability also matter.

---

# 8. Running Containers as Non-Root

By default, many containers run processes as `root`.

Running applications as root violates the principle of least privilege.

If an attacker manages to exploit the application, root privileges can increase the potential impact.

A better approach is:

```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

USER appuser
```

Now the application runs as a non-root user.

---

# 9. Docker Hub

Docker Hub is a container registry.

It allows developers and organizations to:

- Store Docker images
- Share images
- Version images
- Pull images
- Deploy images to servers

Typical workflow:

```text
Developer
    ↓
docker build
    ↓
Docker Image
    ↓
docker push
    ↓
Docker Hub
    ↓
docker pull
    ↓
EC2 / Kubernetes / Server
    ↓
Container
```

---

# 10. Docker Image Tags

A tag identifies a particular version or variant of an image.

Examples:

```text
username/myapp:v1
username/myapp:v2
username/myapp:latest
```

You can use version numbers:

```text
v1.0.0
v1.1.0
v2.0.0
```

You can also use Git commit SHAs for immutable deployment references.

### Important

`latest` does **not** automatically mean newest.

It is simply a tag named:

```text
latest
```

It becomes the latest version only when you explicitly push an image using that tag.

For production systems, immutable tags such as:

```text
v1.2.3
```

or a Git commit SHA are safer than relying only on `latest`.

---

# 🚀 Task 1: Problem With Large Images

## Step 1: Create Project Directory

```bash
mkdir day35-task1
```

Creates a directory for the Day 35 project.

```bash
cd day35-task1
```

Moves into the project directory.

---

## Step 2: Create Node.js Application

Create `app.js`:

```javascript
console.log("Hello from Day 35 Docker!");
```

This is a simple Node.js application.

---

# Step 3: Create Single-Stage Dockerfile

Create a file named:

```text
Dockerfile
```

Content:

```dockerfile
FROM node:22

WORKDIR /app

COPY app.js .

CMD ["node", "app.js"]
```

### Explanation

```dockerfile
FROM node:22
```

Uses the Node.js 22 image as the base image.

```dockerfile
WORKDIR /app
```

Sets `/app` as the working directory.

```dockerfile
COPY app.js .
```

Copies the application into the container.

```dockerfile
CMD ["node", "app.js"]
```

Runs the Node.js application when the container starts.

---

# Step 4: Build the Image

```bash
docker build -t day35-single-stage .
```

Builds the Docker image and names it `day35-single-stage`.

---

# Step 5: Check Image

```bash
docker images day35-single-stage
```

Displays information about the image, including its size.

---

# Step 6: Get Exact Image Size

```bash
docker image inspect day35-single-stage --format='{{.Size}}'
```

Displays the image size in bytes.

To display the size in MB:

```bash
docker image inspect day35-single-stage --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

Records the image size so it can be compared later.

---

# Step 7: Run the Image

```bash
docker run --rm day35-single-stage
```

Runs the container and automatically removes it after it exits.

Expected output:

```text
Hello from Day 35 Docker!
```

---

# 📦 Task 2: Multi-Stage Build

Create a new Dockerfile:

```dockerfile
# Stage 1: Build
FROM node:22-alpine AS builder

WORKDIR /app

COPY app.js .

RUN mkdir -p dist && cp app.js dist/app.js

# Stage 2: Runtime
FROM node:22-alpine

WORKDIR /app

COPY --from=builder /app/dist/app.js .

CMD ["node", "app.js"]
```

---

# Understanding the Dockerfile

## Stage 1

```dockerfile
FROM node:22-alpine AS builder
```

Creates the builder stage using a lightweight Alpine-based Node.js image.

```dockerfile
WORKDIR /app
```

Sets the working directory.

```dockerfile
COPY app.js .
```

Copies the application source code.

```dockerfile
RUN mkdir -p dist && cp app.js dist/app.js
```

Creates a build directory and places the application artifact inside it.

This is a simple demonstration because our Hello World application does not actually require compilation.

---

# Stage 2

```dockerfile
FROM node:22-alpine
```

Starts a fresh runtime image.

```dockerfile
WORKDIR /app
```

Sets the application directory.

```dockerfile
COPY --from=builder /app/dist/app.js .
```

Copies only the required artifact from the builder stage.

```dockerfile
CMD ["node", "app.js"]
```

Starts the application.

---

# Step 1: Build Multi-Stage Image

```bash
docker build -t day35-multistage .
```

Builds the multi-stage Docker image.

---

# Step 2: Check Image Size

```bash
docker images day35-multistage
```

Displays the image size.

For exact size:

```bash
docker image inspect day35-multistage --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

---

# Step 3: Run Multi-Stage Image

```bash
docker run --rm day35-multistage
```

Runs the multi-stage image.

Expected output:

```text
Hello from Day 35 Docker!
```

---

# 📊 Single-Stage vs Multi-Stage

Record your results:

| Image | Size |
|---|---:|
| Single-stage | YOUR_SIZE MB |
| Multi-stage | YOUR_SIZE MB |

### Why can multi-stage images be smaller?

Because the final stage does not contain everything used during the build.

For example:

```text
Builder Image
├── Source code
├── Compiler
├── Build tools
├── Development dependencies
└── Temporary files

             ↓

Runtime Image
├── Runtime
└── Required application artifact
```

This makes the production image cleaner and potentially much smaller.

---

# 🐳 Task 3: Push Image to Docker Hub

## Step 1: Login

```bash
docker login
```

Authenticates Docker CLI with Docker Hub.

Enter your Docker Hub username and authentication details when prompted.

---

# Step 2: Tag the Image

Replace `YOUR_USERNAME` with your Docker Hub username.

```bash
docker tag day35-multistage YOUR_USERNAME/day35-multistage:v1
```

Creates a Docker Hub-compatible tag for the image.

The format is:

```text
username/repository:tag
```

Example:

```text
devesharya/day35-multistage:v1
```

---

# Step 3: Push the Image

```bash
docker push YOUR_USERNAME/day35-multistage:v1
```

Uploads the image to Docker Hub.

---

# Step 4: Verify on Docker Hub

Open Docker Hub and check your repository.

You should see:

```text
YOUR_USERNAME/day35-multistage
```

with:

```text
v1
```

under the tags.

---

# Step 5: Remove the Local Tag

```bash
docker rmi YOUR_USERNAME/day35-multistage:v1
```

Removes the specified local image tag.

If the underlying image is still referenced by another tag, Docker may keep the image data locally.

---

# Step 6: Pull the Image Again

```bash
docker pull YOUR_USERNAME/day35-multistage:v1
```

Downloads the image from Docker Hub.

This verifies that the image can be retrieved from the registry.

---

# Step 7: Run the Pulled Image

```bash
docker run --rm YOUR_USERNAME/day35-multistage:v1
```

Runs the image downloaded from Docker Hub.

Expected output:

```text
Hello from Day 35 Docker!
```

---

# 🌐 Task 4: Docker Hub Repository

After pushing the image:

1. Open Docker Hub.
2. Open your repository.
3. Add a repository description.
4. Open the **Tags** section.
5. Check the `v1` tag.
6. Compare versioned tags with `latest`.

Suggested repository description:

```text
Multi-stage Node.js Docker image created as part of #90DaysOfDevOps Day 35, demonstrating image optimization, Docker Hub publishing, image tagging, and container best practices.
```

---

# 🏷️ Understanding Version Tags

You can create another version:

```bash
docker build -t day35-multistage:v2 .
```

Builds version 2 of the local image.

```bash
docker tag day35-multistage:v2 YOUR_USERNAME/day35-multistage:v2
```

Assigns the Docker Hub repository and `v2` tag.

```bash
docker push YOUR_USERNAME/day35-multistage:v2
```

Pushes version 2 to Docker Hub.

---

# Pull Specific Version

```bash
docker pull YOUR_USERNAME/day35-multistage:v2
```

Downloads specifically version `v2`.

---

# Run Specific Version

```bash
docker run --rm YOUR_USERNAME/day35-multistage:v2
```

Runs version `v2`.

---

# Using the Latest Tag

Tag the image:

```bash
docker tag day35-multistage:v2 YOUR_USERNAME/day35-multistage:latest
```

Push it:

```bash
docker push YOUR_USERNAME/day35-multistage:latest
```

Pull it:

```bash
docker pull YOUR_USERNAME/day35-multistage:latest
```

You can also run:

```bash
docker pull YOUR_USERNAME/day35-multistage
```

When no tag is specified, Docker uses:

```text
latest
```

---

# ⚠️ Important: `latest` Does Not Mean Automatically Newest

Suppose Docker Hub contains:

```text
v1
v2
latest
```

`latest` does not automatically change when `v2` is pushed.

You have to explicitly tag and push an image as `latest`.

Production deployments should preferably use immutable versions:

```text
v1.0.0
v1.1.0
v2.0.0
```

or Git commit SHA tags.

This makes deployments reproducible.

---

# 🔐 Task 5: Image Best Practices

## Best Practice 1: Use a Minimal Base Image

### Debian-Based Node Image

```dockerfile
FROM node:22.20.0-bookworm

WORKDIR /app

COPY app.js .

CMD ["node", "app.js"]
```

Build:

```bash
docker build -t node-debian .
```

Builds a Debian-based Node.js image.

Check size:

```bash
docker image inspect node-debian --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

Displays the image size in MB.

---

# Alpine Image

```dockerfile
FROM node:22.20.0-alpine

WORKDIR /app

COPY app.js .

CMD ["node", "app.js"]
```

Build:

```bash
docker build -t node-alpine .
```

Builds an Alpine-based Node.js image.

Check size:

```bash
docker image inspect node-alpine --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

Displays the Alpine image size.

---

# 📊 Alpine vs Debian Comparison

Record your actual results:

| Base Image | Size |
|---|---:|
| Node Debian | YOUR_SIZE MB |
| Node Alpine | YOUR_SIZE MB |

Expected observation:

```text
Alpine → generally smaller
Debian → generally larger but often broader compatibility
```

Note that `bookworm` refers to Debian, not Ubuntu.

---

# Best Practice 2: Don't Run as Root

Optimized Dockerfile:

```dockerfile
FROM node:22.20.0-alpine

WORKDIR /app

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY app.js .

USER appuser

CMD ["node", "app.js"]
```

---

# Build Optimized Image

```bash
docker build -t day35-optimized:v1 .
```

Builds the optimized image.

---

# Run Optimized Image

```bash
docker run --rm day35-optimized:v1
```

Runs the application using the non-root user.

---

# Verify the User

```bash
docker run --rm day35-optimized:v1 id
```

Displays the user and group running inside the container.

You should see a non-zero UID rather than:

```text
uid=0(root)
```

The exact UID/GID may vary depending on the image.

---

# Best Practice 3: Reduce Unnecessary Layers

Dockerfile example:

```dockerfile
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get clean
```

These commands can be combined when they belong to the same logical operation:

```dockerfile
RUN apt-get update && \
    apt-get install -y curl && \
    apt-get clean
```

This can reduce unnecessary layers and keep related package-management operations together.

However, don't blindly combine unrelated commands just to reduce the number of Dockerfile lines. Build caching and the final filesystem contents are more important than layer count alone.

---

# Best Practice 4: Use Specific Base Image Tags

Avoid:

```dockerfile
FROM node:latest
```

Prefer:

```dockerfile
FROM node:22.20.0-alpine
```

Why?

`latest` can change over time.

A specific version makes builds more predictable.

For even stronger supply-chain reproducibility, production environments can pin images by digest.

---

# 🔎 Inspect Image Layers

```bash
docker history day35-optimized:v1
```

Displays the layers and Dockerfile instructions that contributed to the image.

---

# 📦 View All Local Images

```bash
docker images
```

Displays Docker images available locally.

---

# 🌍 Real-World Implementation

A real development workflow looks like:

```text
Developer
   ↓
Git Push
   ↓
CI/CD Pipeline
   ↓
Docker Build
   ↓
Multi-Stage Build
   ↓
Security Scan
   ↓
Docker Image
   ↓
Docker Hub / Container Registry
   ↓
Kubernetes / AWS ECS / EC2
   ↓
Production Container
```

For example, a company may build:

```text
myapp:v1.0.0
```

and push it to a registry.

A Kubernetes deployment can then use:

```text
mycompany/myapp:v1.0.0
```

instead of rebuilding the application directly on the production server.

This gives the team a consistent artifact across environments.

---

# ☁️ AWS EC2 Implementation

Since this project is being practiced on an EC2 instance, the workflow can be:

```text
Local Development
      ↓
GitHub
      ↓
CI/CD
      ↓
Docker Build
      ↓
Docker Hub
      ↓
AWS EC2
      ↓
docker pull
      ↓
docker run
```

On EC2:

```bash
docker pull YOUR_USERNAME/day35-multistage:v1
```

Downloads the production image.

Then:

```bash
docker run --rm YOUR_USERNAME/day35-multistage:v1
```

Runs the application.

For a long-running application, you would typically configure:

- Restart policies
- Environment variables
- Logging
- Health checks
- Reverse proxy
- HTTPS
- Monitoring
- CI/CD deployment

---

# 🧪 Complete Command List

## Project Setup

```bash
mkdir day35-task1
cd day35-task1
```

Creates and enters the Day 35 project directory.

---

## Single-Stage Build

```bash
docker build -t day35-single-stage .
```

Builds the single-stage image.

```bash
docker images day35-single-stage
```

Displays the image and its size.

```bash
docker image inspect day35-single-stage --format='{{.Size}}'
```

Displays the exact size in bytes.

```bash
docker image inspect day35-single-stage --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

Displays the exact image size in MB.

```bash
docker run --rm day35-single-stage
```

Runs the single-stage container and removes it after exit.

---

## Multi-Stage Build

```bash
docker build -t day35-multistage .
```

Builds the multi-stage image.

```bash
docker images day35-multistage
```

Displays the multi-stage image information.

```bash
docker image inspect day35-multistage --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

Displays the multi-stage image size in MB.

```bash
docker run --rm day35-multistage
```

Runs the multi-stage container.

---

## Alpine vs Debian

```bash
docker build -t node-debian .
```

Builds the Debian-based image.

```bash
docker image inspect node-debian --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

Checks Debian image size.

```bash
docker build -t node-alpine .
```

Builds the Alpine-based image.

```bash
docker image inspect node-alpine --format='{{.Size}}' | awk '{printf "%.2f MB\n", $1/1024/1024}'
```

Checks Alpine image size.

---

## Optimized Image

```bash
docker build -t day35-optimized:v1 .
```

Builds the optimized image.

```bash
docker run --rm day35-optimized:v1
```

Runs the optimized image.

```bash
docker run --rm day35-optimized:v1 id
```

Verifies which user is running the container.

```bash
docker history day35-optimized:v1
```

Displays image layers.

---

## Docker Hub

```bash
docker login
```

Logs into Docker Hub.

```bash
docker tag day35-multistage YOUR_USERNAME/day35-multistage:v1
```

Tags the image for Docker Hub.

```bash
docker push YOUR_USERNAME/day35-multistage:v1
```

Pushes the image to Docker Hub.

```bash
docker rmi YOUR_USERNAME/day35-multistage:v1
```

Removes the local Docker Hub tag.

```bash
docker pull YOUR_USERNAME/day35-multistage:v1
```

Downloads the image from Docker Hub.

```bash
docker run --rm YOUR_USERNAME/day35-multistage:v1
```

Runs the image pulled from Docker Hub.

---

## Versioning

```bash
docker build -t day35-multistage:v2 .
```

Builds version 2.

```bash
docker tag day35-multistage:v2 YOUR_USERNAME/day35-multistage:v2
```

Creates the Docker Hub `v2` tag.

```bash
docker push YOUR_USERNAME/day35-multistage:v2
```

Pushes version 2.

```bash
docker pull YOUR_USERNAME/day35-multistage:v2
```

Pulls version 2.

```bash
docker run --rm YOUR_USERNAME/day35-multistage:v2
```

Runs version 2.

```bash
docker tag day35-multistage:v2 YOUR_USERNAME/day35-multistage:latest
```

Assigns the `latest` tag to version 2.

```bash
docker push YOUR_USERNAME/day35-multistage:latest
```

Pushes the `latest` tag.

```bash
docker pull YOUR_USERNAME/day35-multistage:latest
```

Pulls the image using the `latest` tag.

```bash
docker pull YOUR_USERNAME/day35-multistage
```

Pulls the `latest` tag because no tag was specified.

---

## General Docker Command

```bash
docker images
```

Lists all local Docker images.

---

# 🎯 Interview Questions

## 1. What is a multi-stage Docker build?

A Docker build that uses multiple `FROM` stages to separate the build environment from the final runtime environment.

---

## 2. Why are multi-stage builds useful?

They allow developers to exclude build tools, development dependencies and unnecessary source files from the final production image.

---

## 3. What is the difference between `COPY` and `COPY --from`?

Normal `COPY` copies files from the Docker build context.

```dockerfile
COPY app.js .
```

`COPY --from` copies files from another Docker build stage.

```dockerfile
COPY --from=builder /app/dist/app.js .
```

---

## 4. Why use Alpine?

Alpine provides a lightweight Linux environment that can significantly reduce image size.

However, compatibility should be considered because Alpine uses `musl libc`.

---

## 5. Why should containers not run as root?

Running as a non-root user follows the principle of least privilege and can reduce the impact of a container compromise.

---

## 6. Why should we avoid `latest`?

Because the tag can point to different image versions over time.

Specific versions make deployments more predictable and reproducible.

---

## 7. What is Docker Hub?

Docker Hub is a container registry used to store, share and distribute Docker images.

---

## 8. What is the difference between `docker tag` and `docker push`?

`docker tag` assigns a name and tag to an image.

`docker push` uploads that tagged image to a registry.

---

## 9. Does `latest` automatically mean newest?

No.

`latest` is simply a tag. It changes only when an image is explicitly pushed with that tag.

---

# 💡 Key Learnings

Today's major lessons:

```text
Single-stage
    ↓
Simple but may contain unnecessary build dependencies

Multi-stage
    ↓
Separate build and runtime environments

Minimal Base Image
    ↓
Smaller attack surface and potentially faster deployments

Non-root User
    ↓
Better container security

Specific Tags
    ↓
Reproducible deployments

Docker Hub
    ↓
Container image distribution
```

---

