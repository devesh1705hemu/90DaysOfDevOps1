# Day 36 – Docker Project: Dockerize a Full Application

## 90 Days of DevOps

**Day:** 36  
**Topic:** Docker Project: Dockerize a Full Application  
**Project:** DevBoard  
**Focus:** Dockerfile, Multi-stage Builds, Volumes, Networking, Docker Compose

---

# 1. Objective

The goal of Day 36 was to take a real application and Dockerize it end-to-end.

Instead of only learning individual Docker commands, I worked with a complete application and practiced how different Docker concepts work together:

- Dockerfile
- Multi-stage builds
- `.dockerignore`
- Docker images
- Docker containers
- Docker volumes
- Docker networking
- Docker Compose
- Environment variables
- Database service
- Healthchecks
- Docker Hub

The main objective was to understand how a multi-container application can be built, connected, and managed using Docker Compose.

---

# 2. Application Chosen: DevBoard

I chose **DevBoard**, a full-stack application, as the project for this task.

## Why DevBoard?

I wanted to use a real application instead of a simple standalone container. This allowed me to understand the practical relationship between:

```text
Application
     ↓
Dockerfile
     ↓
Docker Image
     ↓
Docker Container
     ↓
Docker Compose
     ↓
Application + Database
     ↓
Network + Volumes
```

This was much closer to a real DevOps workflow.

---

# 3. Concepts Learned

## 3.1 Dockerfile

A `Dockerfile` contains the instructions required to build a Docker image for an application.

The basic flow is:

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

I learned how to:

- Select an appropriate base image
- Set the working directory
- Copy project files
- Install dependencies
- Build the application
- Expose the required port
- Define the application startup command

---

# 4. Multi-stage Docker Build

One of the most important concepts I practiced was the **multi-stage build**.

A multi-stage Dockerfile separates the build environment from the final runtime environment.

## 4.1 General Structure

```dockerfile
FROM node:alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build


FROM node:alpine AS production

WORKDIR /app

COPY --from=builder /app/<required-build-files> ./

CMD ["npm", "start"]
```

The exact files copied between stages depend on the application.

## 4.2 Why Use Multi-stage Builds?

Without multi-stage builds, development dependencies and build tools can remain inside the final image.

With multi-stage builds:

```text
Builder Stage
    ↓
Install dependencies
    ↓
Build application
    ↓
Only required output
    ↓
Production Stage
    ↓
Smaller final image
```

## 4.3 Benefits

- Smaller production image
- Less unnecessary software
- Better separation between build and runtime
- Reduced attack surface
- Cleaner production containers

---

# 5. Non-root User

Running applications as `root` inside a container is not a good production practice.

I learned that containers should use a non-root user whenever possible.

For example:

```dockerfile
USER node
```

This reduces the privileges available to the application process.

## Why This Matters

If an application is compromised, running it as a non-root user can reduce the potential impact.

---

# 6. `.dockerignore`

I also learned the importance of `.dockerignore`.

## Example

```text
node_modules
.git
.gitignore
.env
Dockerfile
docker-compose.yml
npm-debug.log
README.md
```

The purpose is to prevent unnecessary files from being sent to the Docker build context.

## Benefits

- Smaller build context
- Faster builds
- Smaller images when unnecessary files are excluded
- Prevents sensitive or irrelevant files from being copied

---

# 7. Docker Volumes

I learned how Docker volumes provide persistent storage.

A container's writable filesystem is tied to the container lifecycle. If the container is removed, data stored only inside the container can be lost.

Volumes solve this problem.

## Example

```yaml
volumes:
  db_data:
```

And then:

```yaml
services:
  database:
    volumes:
      - db_data:/data
```

The exact mount path depends on the database being used.

## Main Idea

```text
Container
    ↓
Database
    ↓
Docker Volume
    ↓
Persistent Data
```

Even if the database container is recreated, the volume can preserve the database data.

---

# 8. Docker Networking

Another important concept from today's project was Docker networking.

Docker provides different network types.

## 8.1 Common Docker Network Types

### 1. Bridge

The default and most commonly used network for containers on a single Docker host.

```text
Container A
     │
     │
Bridge Network
     │
     │
Container B
```

Containers attached to the same user-defined bridge network can communicate with each other.

### 2. Host

The container shares the host's network stack.

```text
Container
    │
    ↓
Host Network
```

This removes some network isolation and is useful in specific scenarios.

### 3. None

The container does not get normal network connectivity.

```text
Container
    ↓
No Network
```

This can be useful when network access is intentionally not required.

### 4. Overlay

Overlay networks are mainly used when Docker containers need to communicate across multiple Docker hosts, such as in Docker Swarm environments.

---

# 9. Docker Compose

The biggest learning from today's project was **Docker Compose**.

When an application has multiple services, manually creating and connecting containers becomes difficult.

Docker Compose allows the services to be defined in a single YAML file.

## 9.1 Example Structure

```yaml
services:

  app:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env
    depends_on:
      database:
        condition: service_healthy
    networks:
      - app-network

  database:
    image: mongo:latest
    volumes:
      - db_data:/data/db
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db_data

networks:
  app-network
```

The exact database image, port, healthcheck command, and environment variables depend on the application.

---

# 10. Why Docker Compose Is Important

Without Compose, I would need to manage multiple commands manually:

```text
Build image
    ↓
Create network
    ↓
Create volume
    ↓
Start database
    ↓
Start application
    ↓
Connect services
    ↓
Configure environment variables
```

With Docker Compose:

```bash
docker compose up
```

The complete application stack can be started from one configuration.

This makes the environment:

- Reproducible
- Easier to configure
- Easier to start and stop
- Easier to share with other developers
- Easier to test

---

# 11. Environment Variables

I learned that configuration should not be hardcoded into the application or Dockerfile.

A `.env` file can be used for environment-specific configuration.

## Example

```env
PORT=3000
DATABASE_URL=<your-database-url>
```

The `.env` file should not be committed when it contains secrets.

A safer approach is:

```text
.env
    ↓
.gitignore
    ↓
Not committed to Git
```

For public repositories, sensitive values should never be hardcoded into Dockerfiles, source code, or Compose files.

---

# 12. Healthchecks

A database container being "running" does not always mean that the database is ready to accept connections.

A healthcheck helps Docker determine whether the service is actually healthy.

## Example

```yaml
healthcheck:
  test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
  interval: 10s
  timeout: 5s
  retries: 5
```

This allows dependent services to wait for the database to become healthy.

## How It Works

```text
Database starts
      ↓
Healthcheck
      ↓
Database ready?
   ↙       ↘
 No         Yes
 ↓           ↓
Retry      App can start
```

---

# 13. Docker Compose Application Flow

The final architecture can be understood as:

```text
                    Docker Compose
                         │
             ┌───────────┴───────────┐
             │                       │
             ▼                       ▼
        DevBoard App             Database
        Container                Container
             │                       │
             └───────────┬───────────┘
                         │
                  Custom Network
                         │
                    Database Volume
                         │
                  Persistent Data
```

---

# 14. Build and Run Flow

The overall Docker workflow I practiced was:

```text
Source Code
     ↓
Dockerfile
     ↓
docker build
     ↓
Docker Image
     ↓
docker compose up
     ↓
Application Container + Database Container
     ↓
Network Communication
     ↓
Persistent Database Volume
     ↓
Working Application
```

---

# 15. Challenges Faced

## Challenge 1: Understanding the Docker Build Context

One important lesson was understanding what Docker can access during a build.

Docker builds using a build context, so `.dockerignore` becomes important for preventing unnecessary files from being sent to the Docker daemon.

### Solution

I used `.dockerignore` to exclude files such as:

```text
node_modules
.git
.env
logs
```

---

## Challenge 2: Managing Multiple Services

Running an application and database separately requires several commands and manual configuration.

### Solution

I used Docker Compose to define the complete application stack in one YAML configuration.

---

## Challenge 3: Container-to-container Communication

Containers should communicate using the Docker network rather than assuming that `localhost` refers to another container.

### Solution

I learned that services on the same Compose network can communicate using the service name.

For example:

```text
database
```

can be used as the hostname for the database service instead of:

```text
localhost
```

---

## Challenge 4: Data Persistence

A database running inside a container should not depend only on the container filesystem.

### Solution

I used Docker volumes so that database data can persist across container recreation.

---

## Challenge 5: Database Readiness

The application may start before the database is actually ready.

### Solution

I learned how healthchecks can be used with Compose to determine whether a database service is healthy.

---

# 16. Final Image Size

After building the application image, I checked its size using:

```bash
docker images
```

or:

```bash
docker image ls
```

## Final Image Size

> Add the actual image size here after checking your local Docker image.

Example:

```text
DevBoard image: <IMAGE_SIZE>
```

Do not guess this value. Use the size shown by Docker.

---

# 17. Docker Hub

After building and testing the application image, the next step is to tag and push it to Docker Hub.

## Tag Image

```bash
docker tag devboard:latest <dockerhub-username>/devboard:latest
```

Creates a Docker Hub compatible tag for the DevBoard image.

## Push Image

```bash
docker push <dockerhub-username>/devboard:latest
```

Uploads the DevBoard image to Docker Hub.

## Docker Hub Link

> Add your actual Docker Hub repository link here.

```text
https://hub.docker.com/r/<dockerhub-username>/devboard
```

---

# 18. Fresh Environment Test

A very important part of the challenge was testing whether the application could work from a clean environment.

The goal was:

```text
Remove local containers/images
        ↓
Pull image from Docker Hub
        ↓
Run using Compose
        ↓
Application starts successfully
```

This tests whether the project is actually reproducible instead of only working because of local files or cached Docker layers.

---

# 19. Key Takeaways

Today's biggest lesson was that **Docker is not just about running a container**.

The real power comes from combining:

```text
Dockerfile
    +
Multi-stage Build
    +
Volumes
    +
Networking
    +
Docker Compose
    +
Healthchecks
    ↓
Complete Containerized Application
```

I also learned that Docker Compose is especially useful for local development and multi-container application environments because the entire stack can be described as code.

---

# 20. What I Learned Today

## Dockerfile

How to create an image for an application.

## Multi-stage Builds

How to separate build and runtime environments and reduce unnecessary content in the final image.

## Non-root Containers

Why applications should avoid running as root whenever possible.

## `.dockerignore`

How to keep unnecessary files out of the Docker build context.

## Docker Volumes

How to persist data beyond the lifecycle of a container.

## Docker Networking

How containers communicate and the differences between common Docker network types.

## Docker Compose

How to define and manage multiple services using a single YAML file.

## Environment Variables

How to keep configuration separate from application code.

## Healthchecks

How to verify that a service is actually ready and healthy.

## Docker Hub

How container images can be tagged and shared through a registry.

---

# 21. Commands Used / Practiced

## 21.1 Check Docker

```bash
docker --version
```

Checks the installed Docker version.

```bash
docker version
```

Displays detailed client and server Docker version information.

```bash
docker info
```

Displays detailed information about the Docker installation and daemon.

---

## 21.2 Check Docker Compose

```bash
docker compose version
```

Checks the installed Docker Compose version.

---

## 21.3 Build Docker Image

```bash
docker build -t devboard .
```

Builds a Docker image named `devboard` using the Dockerfile in the current directory.

```bash
docker build --no-cache -t devboard .
```

Builds the DevBoard image from scratch without using cached layers.

---

## 21.4 Manage Images

```bash
docker images
```

Lists all Docker images available locally.

```bash
docker image ls
```

Lists local Docker images with their tags, IDs, and sizes.

```bash
docker image inspect devboard
```

Displays detailed metadata and configuration of the DevBoard image.

---

## 21.5 Run and Manage Containers

```bash
docker run -d --name devboard -p 3000:3000 devboard
```

Creates and runs the DevBoard container in detached mode and maps port 3000.

```bash
docker ps
```

Shows currently running Docker containers.

```bash
docker ps -a
```

Shows all Docker containers, including stopped containers.

```bash
docker logs <container_id>
```

Displays the logs generated by a container.

```bash
docker logs -f <container_id>
```

Continuously follows the live logs of a container.

```bash
docker exec -it <container_id> sh
```

Opens an interactive shell inside a running container.

```bash
docker stop <container_id>
```

Stops a running container gracefully.

```bash
docker start <container_id>
```

Starts a previously stopped container.

```bash
docker rm <container_id>
```

Removes a stopped container.

```bash
docker rm -f <container_id>
```

Forcefully stops and removes a container.

```bash
docker inspect <container_id>
```

Displays detailed configuration and runtime information about a container.

---

## 21.6 Docker Compose

```bash
docker compose up
```

Creates and starts all services defined in the Compose file.

```bash
docker compose up -d
```

Starts all Compose services in the background.

```bash
docker compose up --build
```

Builds the required images and starts all Compose services.

```bash
docker compose build
```

Builds the images defined in the Docker Compose file.

```bash
docker compose ps
```

Shows the status of services managed by Docker Compose.

```bash
docker compose logs
```

Displays logs from all services in the Compose application.

```bash
docker compose logs -f
```

Continuously follows logs from all Compose services.

```bash
docker compose logs -f app
```

Continuously displays logs for only the `app` service.

```bash
docker compose stop
```

Stops all running Compose services without removing their containers.

```bash
docker compose down
```

Stops and removes the containers and networks created by Docker Compose.

```bash
docker compose down -v
```

Stops and removes Compose containers, networks, and associated volumes.

```bash
docker compose build --no-cache
```

Rebuilds Compose images without using Docker's build cache.

---

## 21.7 Docker Networking

```bash
docker network ls
```

Lists all Docker networks available on the system.

```bash
docker network inspect <network_name>
```

Displays detailed information about a Docker network and its connected containers.

---

## 21.8 Docker Volumes

```bash
docker volume ls
```

Lists all Docker volumes available on the system.

```bash
docker volume inspect <volume_name>
```

Displays detailed information about a Docker volume.

```bash
docker volume rm <volume_name>
```

Removes a Docker volume.

---

## 21.9 Docker Hub

```bash
docker login
```

Authenticates the Docker CLI with Docker Hub.

```bash
docker tag devboard:latest <dockerhub-username>/devboard:latest
```

Creates a Docker Hub compatible tag for the DevBoard image.

```bash
docker push <dockerhub-username>/devboard:latest
```

Uploads the DevBoard image to Docker Hub.

```bash
docker pull <dockerhub-username>/devboard:latest
```

Downloads the DevBoard image from Docker Hub.

---

## 21.10 Fresh Environment Test

```bash
docker compose down
```

Stops and removes the current Compose application before testing from a clean state.

```bash
docker pull <dockerhub-username>/devboard:latest
```

Downloads the published DevBoard image from Docker Hub.

```bash
docker compose up -d
```

Starts the application stack again using the Compose configuration.

---

# 22. Important Docker Commands to Remember

This section is for **quick revision**.

## Image Commands

```text
docker build
docker images
docker image ls
docker image inspect
```

**Purpose:** Build, list, and inspect Docker images.

## Container Commands

```text
docker run
docker ps
docker ps -a
docker logs
docker exec
docker stop
docker start
docker rm
docker inspect
```

**Purpose:** Run, monitor, inspect, access, stop, and remove containers.

## Compose Commands

```text
docker compose up
docker compose up -d
docker compose up --build
docker compose build
docker compose ps
docker compose logs
docker compose down
docker compose down -v
```

**Purpose:** Build and manage multi-container applications.

## Network Commands

```text
docker network ls
docker network inspect
```

**Purpose:** List and inspect Docker networks.

## Volume Commands

```text
docker volume ls
docker volume inspect
docker volume rm
```

**Purpose:** Manage persistent Docker storage.

## Docker Hub Commands

```text
docker login
docker tag
docker push
docker pull
```

**Purpose:** Authenticate, tag, upload, and download Docker images.

---



