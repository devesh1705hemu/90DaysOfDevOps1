# Docker – 14 Important Questions

These 14 questions cover the main Docker concepts I have learned and practiced.

---

# 1. How do you run a container from Docker Hub?

A Docker image can be downloaded from Docker Hub and used to create a container.

## Interactive Mode

```bash
docker run -it ubuntu bash
```

**Explanation:** Runs Ubuntu and opens an interactive terminal inside the container.

```text
-i = interactive
-t = terminal
```

## Detached Mode

```bash
docker run -d nginx
```

**Explanation:** Runs the Nginx container in the background.

## Check Running Containers

```bash
docker ps
```

**Explanation:** Shows currently running containers.

---

# 2. How do you list, stop, and remove containers and images?

## List Running Containers

```bash
docker ps
```

Shows running containers.

## List All Containers

```bash
docker ps -a
```

Shows running and stopped containers.

## Stop a Container

```bash
docker stop <container>
```

Stops a running container.

## Remove a Container

```bash
docker rm <container>
```

Removes a stopped container.

## List Images

```bash
docker images
```

Shows Docker images stored locally.

## Remove an Image

```bash
docker rmi <image>
```

Removes a Docker image.

### Easy Flow

```text
Container:
docker ps → docker stop → docker rm

Image:
docker images → docker rmi
```

---

# 3. What are Docker image layers and how does caching work?

A Docker image is built using multiple layers.

Example:

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Each instruction can create a layer.

Conceptually:

```text
Application Code
       ↓
npm install
       ↓
package.json
       ↓
Node Base Image
```

## What is Docker Cache?

Docker stores previously built layers.

If a layer has not changed, Docker can reuse it instead of building it again.

For example, if only the application code changes:

```text
FROM          → Cached
WORKDIR       → Cached
package.json  → Cached
npm install   → Cached
Application   → Rebuilt
```

This makes Docker builds faster.

## Important Point

Put files that change less frequently earlier in the Dockerfile.

For example:

```dockerfile
COPY package*.json ./
RUN npm install

COPY . .
```

This allows the dependency layer to be cached even when source code changes.

---

# 4. How do you write a Dockerfile from scratch?

A Dockerfile contains instructions for building a Docker image.

Example:

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

## Main Instructions

### FROM

```dockerfile
FROM node:20
```

Defines the base image.

### WORKDIR

```dockerfile
WORKDIR /app
```

Sets the working directory inside the container.

### COPY

```dockerfile
COPY . .
```

Copies files from the host into the image.

### RUN

```dockerfile
RUN npm install
```

Runs a command while building the image.

### CMD

```dockerfile
CMD ["npm", "start"]
```

Defines the default command when the container starts.

## Build the Image

```bash
docker build -t myapp .
```

Builds an image named `myapp`.

---

# 5. What is the difference between CMD and ENTRYPOINT?

Both are used to define what runs when a container starts, but they behave differently.

## CMD

```dockerfile
CMD ["npm", "start"]
```

Provides the default command.

It can easily be replaced when running the container.

## ENTRYPOINT

```dockerfile
ENTRYPOINT ["npm"]
```

Defines the main executable of the container.

It is normally used when you want the container to always run a particular executable.

## Easy Difference

```text
CMD
↓
Default command

ENTRYPOINT
↓
Main executable
```

They can also be combined:

```dockerfile
ENTRYPOINT ["npm"]
CMD ["start"]
```

This results in:

```bash
npm start
```

### Interview Answer

> CMD provides a default command, while ENTRYPOINT defines the main executable of the container.

---

# 6. How do you build and tag a custom Docker image?

Suppose you have:

```text
Dockerfile
app.js
package.json
```

## Build

```bash
docker build -t devboard .
```

Builds the image and gives it the name `devboard`.

## Build with a Version Tag

```bash
docker build -t devboard:1.0 .
```

Here:

```text
devboard = Image name
1.0      = Tag
```

You can check it:

```bash
docker images
```

## Run the Image

```bash
docker run devboard:1.0
```

Creates a container from the image.

---

# 7. What are named volumes and how do you use them?

A Docker volume is used for persistent data.

Normally, container data can be lost when the container is removed.

A volume keeps the data separately.

## Create a Volume

```bash
docker volume create db_data
```

Creates a named volume.

## List Volumes

```bash
docker volume ls
```

Shows available volumes.

## Use a Volume

```bash
docker run -d \
  --name mongo \
  -v db_data:/data/db \
  mongo
```

Here:

```text
db_data  → Docker volume
/data/db → Location inside MongoDB container
```

### Simple Idea

```text
MongoDB Container
       ↓
   db_data
       ↓
Persistent Data
```

Even if the container is recreated, the volume can keep the data.

---

# 8. What is a bind mount?

A bind mount connects a specific folder or file on your computer directly to a container.

Example:

```bash
docker run -it \
  -v $(pwd):/app \
  ubuntu bash
```

Here:

```text
$(pwd) → Folder on host
/app    → Folder inside container
```

So:

```text
Host Machine
     │
     │ Bind Mount
     ▼
Container
```

## When is it useful?

Bind mounts are especially useful during development.

For example:

```text
Local Source Code
       ↓
Container
```

When you modify the code on your computer, the container can see the changes.

### Volume vs Bind Mount

```text
Volume
→ Managed by Docker
→ Good for database data

Bind Mount
→ Uses a specific host path
→ Useful for development
```

---

# 9. How do you create custom networks and connect containers?

Docker networks allow containers to communicate with each other.

## Create a Network

```bash
docker network create devboard-network
```

Creates a custom network.

## Run MongoDB on the Network

```bash
docker run -d \
  --name mongo \
  --network devboard-network \
  mongo
```

## Run App on the Same Network

```bash
docker run -d \
  --name app \
  --network devboard-network \
  devboard
```

Now:

```text
        devboard-network
              │
        ┌─────┴─────┐
        │           │
        ▼           ▼
       app         mongo
```

The containers can communicate with each other.

## Inspect Network

```bash
docker network inspect devboard-network
```

Shows information about the network and connected containers.

---

# 10. How do you write a docker-compose.yml for a multi-container app?

Docker Compose is used to define multiple services in one YAML file.

Example:

```yaml
services:

  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      mongo:
        condition: service_healthy
    networks:
      - devboard-network

  mongo:
    image: mongo
    volumes:
      - mongo_data:/data/db
    networks:
      - devboard-network
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  mongo_data:

networks:
  devboard-network:
```

## Start the Application

```bash
docker compose up
```

Starts all services.

## Start in Background

```bash
docker compose up -d
```

Runs the services in detached mode.

## Stop Everything

```bash
docker compose down
```

Stops and removes the Compose containers and networks.

---

# 11. How do you use environment variables and `.env` files in Compose?

Environment variables allow us to keep configuration outside the application code.

Create a `.env` file:

```env
PORT=3000
MONGO_DATABASE=devboard
```

Then use it in Compose:

```yaml
services:

  app:
    build: .
    environment:
      PORT: ${PORT}
      MONGO_DATABASE: ${MONGO_DATABASE}
```

Docker Compose reads the values from `.env`.

## Why use `.env`?

It helps keep configuration separate from the code.

It is also useful for values that change between environments.

### Important

If `.env` contains passwords, API keys, or other secrets, don't commit it to Git.

Add:

```text
.env
```

to `.gitignore`.

---

# 12. What is a multi-stage Dockerfile?

A multi-stage Dockerfile uses more than one `FROM` statement.

The first stage is used for building.

The second stage is used for running the application.

Example:

```dockerfile
FROM node:20 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build


FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app/dist ./dist

CMD ["npm", "start"]
```

## Why use it?

The builder stage may contain:

```text
Build tools
Development dependencies
Temporary files
```

The final stage only contains what is needed to run the application.

Therefore:

```text
Multi-stage Build
       ↓
Smaller Image
       ↓
Less Unnecessary Software
       ↓
Better Production Image
```

---

# 13. How do you push an image to Docker Hub?

First log in:

```bash
docker login
```

Then tag your image.

Example:

```bash
docker tag devboard:latest username/devboard:latest
```

Format:

```text
username/repository:tag
```

Then push:

```bash
docker push username/devboard:latest
```

Now the image is available on Docker Hub.

## Pull the Image

Another machine can download it using:

```bash
docker pull username/devboard:latest
```

Then run it:

```bash
docker run username/devboard:latest
```

---

# 14. What are healthchecks and depends_on?

## Healthcheck

A healthcheck checks whether a service is actually working.

Example:

```yaml
healthcheck:
  test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
  interval: 10s
  timeout: 5s
  retries: 5
```

### Meaning

```text
test
↓
Command used to check the service

interval
↓
How often the check runs

timeout
↓
How long Docker waits

retries
↓
Number of failed attempts
```

---

## depends_on

`depends_on` tells Compose that one service depends on another.

Example:

```yaml
depends_on:
  mongo:
    condition: service_healthy
```

The idea is:

```text
MongoDB starts
      ↓
Healthcheck runs
      ↓
MongoDB becomes healthy
      ↓
Application starts
```

### Important Point

Simply starting a database container does not always mean the database is ready.

That's why:

```text
depends_on
      +
healthcheck
```

is useful together.

---

# Final 14-Question Revision

```text
1.  Run containers from Docker Hub
2.  Manage containers and images
3.  Image layers and caching
4.  Write a Dockerfile
5.  CMD vs ENTRYPOINT
6.  Build and tag images
7.  Named volumes
8.  Bind mounts
9.  Custom networks
10. Docker Compose
11. Environment variables and .env
12. Multi-stage builds
13. Docker Hub
14. Healthchecks and depends_on
```

## The most important practical flow

```text
Docker Hub
    ↓
Pull Image
    ↓
Run Container
    ↓
Write Dockerfile
    ↓
Build Custom Image
    ↓
Add Volume
    ↓
Add Network
    ↓
Docker Compose
    ↓
.env Configuration
    ↓
Healthcheck
    ↓
Multi-stage Build
    ↓
Push to Docker Hub
```

This is the **right-sized version** for your checklist. You don't need 80 separate questions. These **14 questions cover the exact skills you listed** and are enough for a solid Docker revision before moving toward CI/CD.



# Docker – 8 Important Questions

## 1. What is the difference between an image and a container?

### Answer

A **Docker image** is a read-only template used to create containers.

A **Docker container** is a running instance of a Docker image.

### Simple Example

```text
Docker Image
     ↓
Creates
     ↓
Docker Container
```

For example:

```bash
docker pull nginx
```

Here, `nginx` is the **image**.

When we run:

```bash
docker run nginx
```

Docker creates a **container** from that image.

### Easy Way to Remember

- **Image = Blueprint**
- **Container = Running application created from the blueprint**

---

## 2. What happens to data inside a container when you remove it?

### Answer

Normally, data stored **inside the container's writable layer is deleted when the container is removed**.

For example:

```bash
docker run -it ubuntu bash
```

If we create a file:

```bash
echo "Hello" > test.txt
```

and then remove the container:

```bash
docker rm <container>
```

the `test.txt` file is also lost.

### How can we keep the data?

Use a **Docker volume** or **bind mount**.

Example:

```bash
docker volume create mydata
```

Then:

```bash
docker run -it -v mydata:/data ubuntu bash
```

Now data stored in `/data` is saved in the volume and can survive container removal.

### Important Point

```text
Container removed
     ↓
Container writable data → Lost

Named volume
     ↓
Container removed
     ↓
Data → Still available
```

---

## 3. How do two containers on the same custom network communicate?

### Answer

Two containers connected to the same custom Docker network can communicate using the **container or service name as the hostname**.

For example, create a network:

```bash
docker network create devboard-network
```

Run MongoDB:

```bash
docker run -d \
  --name mongo \
  --network devboard-network \
  mongo
```

Run the application:

```bash
docker run -d \
  --name app \
  --network devboard-network \
  devboard
```

The application can connect to MongoDB using:

```text
mongodb://mongo:27017
```

Here, `mongo` is the container name.

### Important Point

You normally do **not** use:

```text
localhost
```

because inside the `app` container:

```text
localhost = app container itself
```

Instead:

```text
app container → mongo:27017 → MongoDB container
```

Docker's custom network provides DNS-based service discovery.

---

## 4. What does `docker compose down -v` do differently from `docker compose down`?

### `docker compose down`

Stops and removes the containers and networks created by Docker Compose.

```bash
docker compose down
```

Named volumes are normally **not removed**.

### `docker compose down -v`

Removes the containers, networks, **and volumes** created by the Compose project.

```bash
docker compose down -v
```

### Difference

```text
docker compose down
    ↓
Containers removed
Networks removed
Volumes preserved

docker compose down -v
    ↓
Containers removed
Networks removed
Volumes removed
```

### Important Warning

If your database uses a volume:

```bash
docker compose down -v
```

can delete the database data stored in that volume.

So use `-v` carefully.

---

## 5. Why are multi-stage builds useful?

### Answer

Multi-stage builds allow us to use **different stages for building and running an application**.

For example:

```dockerfile
FROM node:20 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build


FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app/dist ./dist

CMD ["node", "dist/index.js"]
```

Here:

```text
Builder Stage
     ↓
Install dependencies
Build application
     ↓
Runtime Stage
     ↓
Copy only required files
     ↓
Smaller final image
```

### Main Benefits

- Smaller image size
- Fewer unnecessary files
- Better security
- Faster deployment
- Cleaner production image

### Easy Way to Remember

**Build everything, but run only what is required.**

---

## 6. What is the difference between `COPY` and `ADD`?

### `COPY`

`COPY` simply copies files and directories from the build context into the Docker image.

Example:

```dockerfile
COPY package.json /app/
```

### `ADD`

`ADD` can also copy files, but it provides additional features such as extracting local tar archives.

Example:

```dockerfile
ADD app.tar.gz /app/
```

### Difference

| COPY | ADD |
|---|---|
| Simple file copying | File copying + extra features |
| More predictable | Has additional behavior |
| Recommended for normal copying | Use when its extra features are actually needed |

### Best Practice

For most Dockerfiles, prefer:

```dockerfile
COPY
```

Use `ADD` only when you specifically need its additional functionality.

---

## 7. What does `-p 8080:80` mean?

### Answer

The syntax is:

```text
-p HOST_PORT:CONTAINER_PORT
```

So:

```bash
docker run -p 8080:80 nginx
```

means:

```text
Host machine port 8080
        ↓
Container port 80
```

When you open:

```text
http://localhost:8080
```

the request is forwarded to port `80` inside the Nginx container.

### Example

```text
Browser
   ↓
localhost:8080
   ↓
Docker
   ↓
Container:80
   ↓
Nginx
```

### Important Point

The two numbers have different meanings:

```text
8080 = Host port
80   = Container port
```

You can change the host port:

```bash
docker run -p 3000:80 nginx
```

Now access Nginx using:

```text
http://localhost:3000
```

---

## 8. How do you check how much disk space Docker is using?

### Answer

Use:

```bash
docker system df
```

This shows the disk space used by:

- Images
- Containers
- Local volumes
- Build cache

Example:

```bash
docker system df
```

For more detailed information:

```bash
docker system df -v
```

### Other Useful Commands

Check images:

```bash
docker images
```

Check volumes:

```bash
docker volume ls
```

Check containers:

```bash
docker ps -a
```

### Cleanup

To remove unused Docker resources:

```bash
docker system prune
```

For a more aggressive cleanup:

```bash
docker system prune -a
```

Be careful with cleanup commands because they can remove unused images, containers, networks, and build cache.

---

# Quick Revision

| Question | Remember This |
|---|---|
| Image vs Container | Image = template, Container = running instance |
| Container data | Writable-layer data is lost when container is removed |
| Container communication | Use container/service name on the same custom network |
| `down` vs `down -v` | `-v` also removes volumes |
| Multi-stage build | Smaller and cleaner production image |
| COPY vs ADD | Prefer `COPY` for normal file copying |
| `-p 8080:80` | Host port 8080 → Container port 80 |
| Docker disk usage | `docker system df` |

# Most Important Interview Points

1. **Image is the template, container is the running instance.**
2. **Use volumes when data must survive container removal.**
3. **Containers on the same custom network can communicate using service/container names.**
4. **`docker compose down -v` removes volumes, so database data can be lost.**
5. **Multi-stage builds help create smaller production images.**
6. **Prefer `COPY` unless you specifically need `ADD` features.**
7. **`-p HOST:CONTAINER` maps a host port to a container port.**
8. **`docker system df` shows Docker's disk usage.**

9. 
# Docker Cheat Sheet

> Quick Docker reference for daily DevOps work.

---

## 🐳 Container Commands

| Command | Use |
|---|---|
| `docker run -it ubuntu bash` | Run a container interactively |
| `docker run -d nginx` | Run a container in detached mode |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop <container>` | Stop a running container |
| `docker rm <container>` | Remove a container |
| `docker exec -it <container> bash` | Open a shell inside a running container |
| `docker logs <container>` | View container logs |

---

## 🖼️ Image Commands

| Command | Use |
|---|---|
| `docker build -t <name>:<tag> .` | Build an image from a Dockerfile |
| `docker pull <image>` | Download an image from a registry |
| `docker push <image>` | Push an image to a registry |
| `docker tag <image> <new-name>` | Create another tag for an image |
| `docker images` | List local images |
| `docker rmi <image>` | Remove an image |

---

## 💾 Volume Commands

| Command | Use |
|---|---|
| `docker volume create <volume>` | Create a named volume |
| `docker volume ls` | List Docker volumes |
| `docker volume inspect <volume>` | Show volume details |
| `docker volume rm <volume>` | Remove a volume |

---

## 🌐 Network Commands

| Command | Use |
|---|---|
| `docker network create <network>` | Create a custom network |
| `docker network ls` | List Docker networks |
| `docker network inspect <network>` | View network configuration and connected containers |
| `docker network connect <network> <container>` | Connect a container to a network |

---

## ⚙️ Docker Compose Commands

| Command | Use |
|---|---|
| `docker compose up` | Create and start Compose services |
| `docker compose up -d` | Start services in detached mode |
| `docker compose down` | Stop and remove Compose containers and networks |
| `docker compose ps` | List Compose services and their status |
| `docker compose logs` | View logs from Compose services |
| `docker compose build` | Build Compose service images |

---

## 🧹 Cleanup Commands

| Command | Use |
|---|---|
| `docker system df` | Check Docker disk usage |
| `docker system df -v` | Show detailed Docker disk usage |
| `docker container prune` | Remove stopped containers |
| `docker image prune` | Remove unused images |
| `docker volume prune` | Remove unused volumes |
| `docker network prune` | Remove unused networks |
| `docker system prune` | Remove unused Docker resources |

> ⚠️ Always check what will be removed before using aggressive cleanup commands.

---

## 📄 Dockerfile Instructions

| Instruction | Use |
|---|---|
| `FROM node:20` | Set the base image |
| `RUN npm install` | Execute a command while building the image |
| `COPY . .` | Copy files into the image |
| `WORKDIR /app` | Set the working directory |
| `EXPOSE 3000` | Document the application's container port |
| `CMD ["npm", "start"]` | Set the default command |
| `ENTRYPOINT ["npm"]` | Set the main executable for the container |

---

## 🔑 Quick Syntax

```bash
# Run
docker run -d -p 8080:80 nginx

# Build
docker build -t myapp:1.0 .

# Execute inside container
docker exec -it <container> bash

# Custom network
docker network create app-network

# Named volume
docker volume create app-data

# Compose
docker compose up -d

# Check disk usage
docker system df
```

---

## 🚀 Most Used Commands

```text
docker ps
docker logs <container>
docker exec -it <container> bash
docker build -t <name> .
docker images
docker pull <image>
docker push <image>
docker network ls
docker volume ls
docker compose up -d
docker compose down
docker system df
```
