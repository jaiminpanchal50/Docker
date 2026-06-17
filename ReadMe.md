# Docker — Complete Beginner Notes

## What is Docker?

Docker is a tool that lets you **package your application and everything it needs** (code, libraries, settings, OS) into a single unit called a **container**. This container can run on any machine that has Docker installed, without worrying about compatibility issues.

---

## The Problem Docker Solves

Before Docker, developers often faced the **"it works on my machine"** problem — code ran fine locally but broke in production due to differences in software versions, configurations, and dependencies.

Docker solves this by providing a **consistent, isolated environment** that runs the same way everywhere: development, testing, and production.

---

## Why Use Docker?

| Benefit | Description |
|---|---|
| **Portability** | Runs on any machine with Docker installed, regardless of OS or hardware |
| **Consistency** | Same behavior across dev, test, and prod environments |
| **Isolation** | Each container runs independently — multiple apps on one machine without conflicts |
| **Scalability** | Multiple containers can be created from one image to handle high traffic |

---

## Core Concepts

### Image

A Docker **image** is a lightweight, standalone, executable package that includes everything needed to run your application:

- Application code
- Runtime (e.g., Node.js)
- Dependencies (e.g., npm packages)
- OS base (e.g., Alpine Linux)
- Environment variables and config files

> **Key point:** Images are **immutable** — they cannot be changed once created. Instead, you create a new image on top of an existing one. Each instruction in a Dockerfile adds a new **layer**. When you rebuild, only changed layers are updated — making builds fast.

One image can be used to create **multiple containers** (useful when traffic is high and you need to scale).

### Container

A **container** is a running instance of a Docker image. It is:

- Isolated from other containers and the host system
- Lightweight (shares the host OS kernel, unlike VMs)
- Can be started, stopped, moved, and deleted

### Dockerfile

A **Dockerfile** is a plain text file with step-by-step instructions that tell Docker how to build an image — which base to use, what to install, and which files to include.

### Docker Hub

**Docker Hub** is a cloud-based registry where you can find, store, and share Docker images. It has thousands of pre-built official images (Node.js, Python, Nginx, etc.) that you can use as base images.

---

## .dockerignore

Similar to `.gitignore`, this file tells Docker which files/folders to **exclude** when building the image. This keeps your image small and avoids copying unnecessary files.

```
node_modules
.env
.git
*.log
```

---

## Step-by-Step: Dockerizing a Node.js Backend

### Step 1 — Project Structure

```
backend/
├── server.js
├── package.json
├── package-lock.json
├── Dockerfile
└── .dockerignore
```

### Step 2 — Create the Dockerfile

```dockerfile
# Step 1: Choose a base image
# node:20-alpine gives us both the Node.js runtime (v20) and a lightweight OS (Alpine Linux)
FROM node:20-alpine

# Step 2: Set the working directory inside the container
# All subsequent commands will run from this path
WORKDIR /app

# Step 3: Copy dependency files first (before copying all code)
# This is done separately so Docker can cache the npm install layer.
# If only server.js changes, Docker won't re-run npm install — saving time.
COPY package.json .
COPY package-lock.json .

# Step 4: Install dependencies inside the container
RUN npm install

# Step 5: Copy the rest of the application code
COPY . .

# Step 6: Tell Docker what command to run when the container starts
CMD ["node", "server.js"]
```

> **Why copy `package.json` before the rest of the code?**
> Docker caches each layer. If you copy all files at once and then run `npm install`, any code change will invalidate the cache and re-run `npm install`. Copying `package.json` first means `npm install` only re-runs when dependencies actually change.

### Step 3 — Build the Image

```bash
# Build an image from the Dockerfile in the current directory
# -t = tag (give the image a name)
docker build -t my-backend-image .
```

### Step 4 — Run a Container from the Image

```bash
# Run a container from the image
# -p 8080:3000 = map port 8080 on your machine to port 3000 in the container
# -d = detached mode (runs in background, frees your terminal)
docker run -d -p 8080:3000 my-backend-image
```

Now visit `http://localhost:8080` — your app is running inside a container.

---

## Common Docker Commands

```bash
# List all running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# Stop a running container
docker stop <container_id>

# Remove a container
docker rm <container_id>

# List all images on your machine
docker images

# Remove an image
docker rmi <image_name>

# View logs from a running container
docker logs <container_id>
```

---

## Summary Flow

```
Dockerfile
    ↓  docker build
Docker Image  (immutable snapshot)
    ↓  docker run
Docker Container  (live running instance)
```
