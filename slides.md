---
theme: seriph
background: https://images.unsplash.com/photo-1667372393119-3d4c48d07fc9?w=1920&h=1080&fit=crop
title: Simplifying Web Application Deployment Using Docker and Docker Compose
info: |
  ## Docker and Docker Compose Seminar
  Simplifying Web Application Deployment
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
duration: 45min
highlighter: shiki
colorSchema: light
---

<div class="flex flex-col items-center justify-center h-full">
  <div class="text-8xl mb-8 animate-bounce-slow">🐳</div>

  <h1 class="text-5xl font-bold mb-4 bg-gradient-to-r from-blue-400 to-cyan-400 bg-clip-text text-transparent">
    Simplifying Web Application Deployment
  </h1>

  <h2 class="text-2xl mb-8 opacity-80">
    Using Docker and Docker Compose
  </h2>

  <div class="flex gap-4 text-sm opacity-60">
    <span>🚀 Modern DevOps</span>
    <span>•</span>
    <span>📦 Containerization</span>
    <span>•</span>
    <span>⚡ Fast Deployment</span>
  </div>
</div>

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space for next page <carbon:arrow-right class="inline"/>
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon:edit />
  </button>
</div>

<style>
@keyframes bounce-slow {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}
.animate-bounce-slow {
  animation: bounce-slow 3s ease-in-out infinite;
}
</style>

---
layout: default
---

# Table of Contents

<Toc minDepth="2" maxDepth="3" />

---
transition: fade-out
background: https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=1920&h=1080&fit=crop
---

# The Modern Deployment Challenge

<div class="text-left">

<div grid="~ cols-2 gap-3" class="mt-1">

<div>

## 🎯 Today's Reality

<v-clicks>

<div class="text-xs space-y-1">

Modern web applications are <strong>complex ecosystems</strong>:

- 🗄️ <strong>Multiple services</strong>: Databases, APIs, auth servers
- 🖥️ <strong>Diverse tech stacks</strong>: React, Node.js, Python, Java
- 🔄 <strong>Multiple environments</strong>: Dev → Staging → Production

</div>

</v-clicks>

</div>

<div v-click>

## ⚠️ The Pain Points

<div class="space-y-1 text-xs">

<div class="p-1.5 bg-red-500/10 rounded border-l-4 border-red-500" style="border-left-width: 4px !important; border-left-color: #f87171 !important; border: 2px solid rgba(248, 113, 113, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">😤 "Works on My Machine"</div>
  <div class="text-xs opacity-80">Different OS/libraries cause inconsistencies</div>
</div>

<div class="p-1.5 bg-orange-500/10 rounded border-l-4 border-orange-500" style="border-left-width: 4px !important; border-left-color: #fb923c !important; border: 2px solid rgba(251, 146, 60, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">🔧 Configuration Hell</div>
  <div class="text-xs opacity-80">Managing environment variables</div>
</div>

<div class="p-1.5 bg-yellow-500/10 rounded border-l-4 border-yellow-500" style="border-left-width: 4px !important; border-left-color: #fbbf24 !important; border: 2px solid rgba(251, 191, 36, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">⏱️ Slow Onboarding</div>
  <div class="text-xs opacity-80">Days setting up environment</div>
</div>

<div class="p-1.5 bg-purple-500/10 rounded border-l-4 border-purple-500" style="border-left-width: 4px !important; border-left-color: #a78bfa !important; border: 2px solid rgba(167, 139, 250, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">🐛 Deployment Failures</div>
  <div class="text-xs opacity-80">Works locally, breaks in production</div>
</div>

</div>

</div>

</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?w=1920&h=1080&fit=crop
---

# The Solution

<div class="mt-8">

<div v-click class="text-6xl mb-8">🐳</div>

<div v-click>
  <div class="text-4xl font-bold mb-6 bg-gradient-to-r from-blue-400 to-cyan-400 bg-clip-text text-transparent">
    Docker Containers
  </div>
  <div class="text-xl opacity-80 mb-8">
    Package your application with all its dependencies into a standardized unit
  </div>
</div>

<div v-click class="grid grid-cols-3 gap-4 mt-8 text-left">
  <div class="p-4 bg-gradient-to-br from-blue-500/10 to-cyan-500/10 rounded-lg border border-blue-500/30">
    <div class="text-3xl mb-2">✅</div>
    <div class="font-bold mb-1">Consistency</div>
    <div class="text-sm opacity-80">Same environment everywhere</div>
  </div>
  <div class="p-4 bg-gradient-to-br from-green-500/10 to-emerald-500/10 rounded-lg border border-green-500/30">
    <div class="text-3xl mb-2">⚡</div>
    <div class="font-bold mb-1">Speed</div>
    <div class="text-sm opacity-80">Deploy in seconds</div>
  </div>
  <div class="p-4 bg-gradient-to-br from-purple-500/10 to-pink-500/10 rounded-lg border border-purple-500/30">
    <div class="text-3xl mb-2">🔒</div>
    <div class="font-bold mb-1">Isolation</div>
    <div class="text-sm opacity-80">Apps run independently</div>
  </div>
</div>

</div>

---
transition: slide-up
background: https://images.unsplash.com/photo-1605745341112-85968b19335b?w=1920&h=1080&fit=crop
---

# What is Docker?

<div class="text-left">

<div grid="~ cols-2 gap-4" class="mt-4">

<div>

## Containerization Platform

<v-clicks>

- 📦 <strong>Package once, run anywhere</strong> - applications and dependencies together
- 🚀 <strong>Lightning fast</strong> - containers start in seconds
- 🔄 <strong>Consistent environments</strong> - dev, staging, and production parity
- ✅ <strong>Isolation</strong> - each container runs independently

</v-clicks>

</div>

<div>

## Why Docker?

<v-clicks>

- <strong>Eliminates</strong> "works on my machine" syndrome
- <strong>Accelerates</strong> deployment and scaling workflows
- <strong>Simplifies</strong> microservices architecture
- <strong>Reduces</strong> infrastructure costs
- <strong>Industry-standard</strong> with 13M+ developers worldwide

</v-clicks>

</div>

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1920&h=1080&fit=crop
---

# Docker vs Virtual Machines

<div class="mt-8">

<div grid="~ cols-2 gap-6" class="text-left">

<div>

## 📦 Docker Containers

<v-clicks>

<div class="text-sm space-y-1">

- <strong>Lightweight</strong> (MBs in size)
- <strong>Fast startup</strong> (seconds)
- <strong>Share OS kernel</strong> with host
- <strong>More containers per host</strong>
- <strong>Portable</strong> across platforms

</div>

</v-clicks>

<div v-click class="mt-3 p-3 bg-blue-500/10 rounded-lg border border-blue-500/30">
<div class="text-xs font-bold mb-1">✨ Best For:</div>
<div class="text-xs opacity-80">Microservices, CI/CD, cloud-native apps</div>
</div>

</div>

<div>

## 🖥️ Virtual Machines

<v-clicks>

<div class="text-sm space-y-1">

- <strong>Heavy</strong> (GBs in size)
- <strong>Slow startup</strong> (minutes)
- <strong>Full OS per VM</strong>
- <strong>More resource intensive</strong>
- <strong>Strong isolation</strong>

</div>

</v-clicks>

<div v-click class="mt-3 p-3 bg-purple-500/10 rounded-lg border border-purple-500/30">
<div class="text-xs font-bold mb-1">✨ Best For:</div>
<div class="text-xs opacity-80">Legacy apps, different OS, max isolation</div>
</div>

</div>

</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=1920&h=1080&fit=crop
---

# Architecture Comparison

<div class="mt-8">

<div class="grid grid-cols-2 gap-6 text-left">
  
<div v-click class="p-4 bg-gradient-to-br from-blue-500/10 to-cyan-500/10 rounded-lg border-2 border-blue-500/50">
  
## 🐳 Docker Architecture

<div class="text-sm space-y-2 mt-3">
- Apps run in <strong>containers</strong>
- Containers share <strong>Docker Engine</strong>
- Docker Engine uses <strong>Host OS kernel</strong>
- Direct access to <strong>Infrastructure</strong>
- <strong>Lighter & Faster</strong> startup
</div>

</div>

<div v-click class="p-4 bg-gradient-to-br from-purple-500/10 to-pink-500/10 rounded-lg border-2 border-purple-500/50">
  
## 💻 VM Architecture

<div class="text-sm space-y-2 mt-3">
- Apps run on <strong>Guest OS</strong>
- Each VM has <strong>full OS</strong>
- VMs use <strong>Hypervisor</strong>
- Hypervisor on <strong>Host OS</strong>
- <strong>More resource intensive</strong>
</div>

</div>

</div>

</div>

<div v-click class="mt-6 text-lg opacity-80 px-8">
<strong>Key Difference</strong>: Docker containers share the host OS kernel → Lighter & Faster
</div>

---
layout: default
background: https://images.unsplash.com/photo-1667372393119-3d4c48d07fc9?w=1920&h=1080&fit=crop
---

# Core Docker Concepts

<div class="mt-8">

<div grid="~ cols-2 gap-6" class="text-left">

<div>

## 🖼️ Images

<div class="p-3 bg-gradient-to-r from-blue-500/10 to-cyan-500/10 rounded-lg border-l-4 border-blue-500 mb-3 text-sm" style="border-left-width: 4px !important; border-left-color: #60a5fa !important;">

- <strong>Blueprint</strong> for containers - like a class in OOP
- Built layer-by-layer from `Dockerfile`
- <strong>Immutable</strong> - once built, never changes
- <strong>Shareable</strong> via Docker Hub or registries
- Tagged for versions (e.g., `node:18-alpine`)

</div>

## 📦 Containers

<div class="p-3 bg-gradient-to-r from-green-500/10 to-emerald-500/10 rounded-lg border-l-4 border-green-500 text-sm" style="border-left-width: 4px !important; border-left-color: #60a5fa !important;">

- <strong>Running instance</strong> of an image - like an object
- Isolated process with own filesystem & network
- <strong>Stateless by design</strong> - data is lost when removed
- Lifecycle: create → start → stop → remove

</div>

</div>

<div>

## 💾 Volumes

<div class="p-3 bg-gradient-to-r from-purple-500/10 to-pink-500/10 rounded-lg border-l-4 border-purple-500 mb-3 text-sm" style="border-left-width: 4px !important; border-left-color: #60a5fa !important;">

- <strong>Persistent data storage</strong> outside container lifecycle
- Survives container removal and updates
- <strong>Shared storage</strong> between multiple containers
- Types: Named volumes, bind mounts, tmpfs

</div>

## 🌐 Networks

<div class="p-3 bg-gradient-to-r from-orange-500/10 to-red-500/10 rounded-lg border-l-4 border-orange-500 text-sm" style="border-left-width: 4px !important; border-left-color: #60a5fa !important;">

- <strong>Isolated communication</strong> between containers
- Built-in DNS for service discovery
- Drivers: bridge, host, overlay, macvlan
- Secure container-to-container communication

</div>

</div>

</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1557821552-17105176677c?w=1920&h=1080&fit=crop
---

# Docker Workflow

<div class="grid grid-cols-4 gap-3 mt-6">

<div v-click="1" class="text-center">
  <div class="relative">
    <div class="text-5xl mb-2">📝</div>
    <div class="absolute top-0 right-0 bg-blue-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-xs font-bold">1</div>
  </div>
  <div class="font-bold text-sm mb-0.5">Write</div>
  <div class="text-xs opacity-70">Create Dockerfile</div>
  <div class="text-xs mt-1 font-mono bg-gray-800 p-1 rounded">Dockerfile</div>
</div>

<div v-click="2" class="text-center">
  <div class="relative">
    <div class="text-5xl mb-2">🔨</div>
    <div class="absolute top-0 right-0 bg-green-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-xs font-bold">2</div>
  </div>
  <div class="font-bold text-sm mb-0.5">Build</div>
  <div class="text-xs opacity-70">Create image</div>
  <div class="text-xs mt-1 font-mono bg-gray-800 p-1 rounded">docker build</div>
</div>

<div v-click="3" class="text-center">
  <div class="relative">
    <div class="text-5xl mb-2">📤</div>
    <div class="absolute top-0 right-0 bg-purple-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-xs font-bold">3</div>
  </div>
  <div class="font-bold text-sm mb-0.5">Push</div>
  <div class="text-xs opacity-70">Share image</div>
  <div class="text-xs mt-1 font-mono bg-gray-800 p-1 rounded">docker push</div>
</div>

<div v-click="4" class="text-center">
  <div class="relative">
    <div class="text-5xl mb-2">▶️</div>
    <div class="absolute top-0 right-0 bg-orange-500 text-white rounded-full w-6 h-6 flex items-center justify-center text-xs font-bold">4</div>
  </div>
  <div class="font-bold text-sm mb-0.5">Run</div>
  <div class="text-xs opacity-70">Start container</div>
  <div class="text-xs mt-1 font-mono bg-gray-800 p-1 rounded">docker run</div>
</div>

</div>

<div v-click="5" class="mt-6 text-center">
  <div class="inline-block px-4 py-1.5 bg-gradient-to-r from-blue-500 to-purple-500 rounded-lg">
    <div class="text-xs font-bold">📥 Alternative: Pull existing images from Docker Hub</div>
    <div class="text-xs opacity-80 mt-0.5">docker pull nginx:alpine</div>
  </div>
</div>

---
transition: slide-left
background: https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?w=1920&h=1080&fit=crop
---

# Docker Compose

<div class="text-left mt-2">

<div grid="~ cols-2 gap-4">

<div>

## Multi-Container Orchestration

<div v-click class="p-3 bg-gradient-to-br from-blue-500/10 to-purple-500/10 rounded-lg border border-blue-500/30 mb-3">

### What is Docker Compose?

<div class="text-xs space-y-1">
- 📝 <strong>Declarative YAML</strong> configuration
- 🎯 <strong>Orchestrates</strong> multiple containers as one app
- 🔗 <strong>Manages</strong> service dependencies automatically
- 🚀 <strong>One command</strong> to rule them all
</div>

<div class="mt-2 font-mono text-xs bg-gray-800 p-2 rounded">
docker-compose up -d
</div>

</div>

<div v-click class="text-xs opacity-90">

<strong>Perfect for:</strong>
- 🏠 Local development environments
- 🧪 Integration testing
- 🚀 Small-to-medium deployments
- 📚 Team environment consistency

</div>

</div>

<div v-click>

## Why It's Powerful

<div class="space-y-1.5">

<div class="p-2 bg-green-500/10 rounded border-l-4 border-green-500" style="border-left-width: 4px !important; border-left-color: #34d399 !important; border: 2px solid rgba(52, 211, 153, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">✅ Simplicity</div>
  <div class="text-xs opacity-80">Define your entire stack in one file</div>
</div>

<div class="p-2 bg-blue-500/10 rounded border-l-4 border-blue-500" style="border-left-width: 4px !important; border-left-color: #60a5fa !important; border: 2px solid rgba(96, 165, 250, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">✅ Consistency</div>
  <div class="text-xs opacity-80">Same environment for all developers</div>
</div>

<div class="p-2 bg-purple-500/10 rounded border-l-4 border-purple-500" style="border-left-width: 4px !important; border-left-color: #a78bfa !important; border: 2px solid rgba(167, 139, 250, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">✅ Reproducibility</div>
  <div class="text-xs opacity-80">Version control your infrastructure</div>
</div>

<div class="p-2 bg-orange-500/10 rounded border-l-4 border-orange-500" style="border-left-width: 4px !important; border-left-color: #fb923c !important; border: 2px solid rgba(251, 146, 60, 0.5) !important;">
  <div class="font-bold text-xs mb-0.5">✅ Productivity</div>
  <div class="text-xs opacity-80">New developers up and running in minutes</div>
</div>

</div>

</div>

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1920&h=1080&fit=crop
---

# Real-World Application Stack

<div class="mt-6">

```mermaid {theme: 'neutral', scale: 0.85}
graph TB
    User[👤 User] --> Nginx[Nginx<br/>Reverse Proxy]
    Nginx --> Frontend[Frontend App<br/>React/Vue/Angular]
    Nginx --> Backend[Backend API<br/>Node.js/Python/Java]
    Backend --> DB[(PostgreSQL<br/>Database)]
    Backend --> Cache[Redis<br/>Cache]
    Backend --> Queue[RabbitMQ<br/>Message Queue]
```

</div>

<div v-click class="mt-4 text-sm opacity-70">
All of this can be defined and managed in a single <code>docker-compose.yml</code> file!
</div>

---
layout: default
background: https://images.unsplash.com/photo-1557804506-669a67965ba0?w=1920&h=1080&fit=crop
---

# Objectives

<div class="mt-8">

<div grid="~ cols-2 gap-6" class="text-left">

<div>

<div class="text-xs">

<v-clicks>

<div class="space-y-2">

1. <strong>Core Concepts</strong>
   - Containerization principles, images, containers, volumes, networks

2. <strong>Docker Compose</strong>
   - Multi-service orchestration and dependency management

3. <strong>Best Practices</strong>
   - Real-world use cases, CI/CD integration, automation

4. <strong>Deployment Scenarios</strong>
   - Local development, staging, production, cloud integration

</div>

</v-clicks>

</div>

</div>

<div>

<div class="mt-4">

<div v-click>
  <div class="text-3xl mb-1">🎯</div>
  <div class="font-bold">Foundation</div>
  <div class="text-xs opacity-70">Strong understanding of Docker basics</div>
</div>

<div v-click class="mt-4">
  <div class="text-3xl mb-1">🔧</div>
  <div class="font-bold">Practical Skills</div>
  <div class="text-xs opacity-70">Hands-on containerization experience</div>
</div>

<div v-click class="mt-4">
  <div class="text-3xl mb-1">🚀</div>
  <div class="font-bold">Production Ready</div>
  <div class="text-xs opacity-70">Industry-standard deployment workflows</div>
</div>

</div>

</div>

</div>

</div>

---
transition: fade-out
background: https://images.unsplash.com/photo-1555066931-4365d14bab8c?w=1920&h=1080&fit=crop
---

# Scope: Writing Dockerfiles

<div class="text-left mt-2">

## Optimized Dockerfiles

<div grid="~ cols-2 gap-4" class="mt-2">

<div v-click>

### Frontend Applications
<div class="text-xs space-y-0.5">
- <strong>React/Vue/Angular</strong>
- Multi-stage builds
- Production optimization
- Static asset serving
</div>

</div>

<div v-click>

### Backend Applications
<div class="text-xs space-y-0.5">
- <strong>Node.js/Python/Java</strong>
- Dependency caching
- Minimal base images
- Security best practices
</div>

</div>

</div>

<div v-click class="mt-3">

### Key Practices

```dockerfile {maxHeight: '250px'}
# Multi-stage build example
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=1920&h=1080&fit=crop
---

# Scope: Multi-Container Setups

<div class="mt-4">

## Docker Compose Configuration

<div v-click>

### Example: Full-Stack Application

```yaml {all|3-6|7-10|11-14|15-17|all} {maxHeight: '350px'}
version: '3.8'
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
  backend:
    build: ./backend
    ports:
      - "5000:5000"
  database:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
  redis:
    image: redis:7-alpine
volumes:
  postgres_data:
```

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=1920&h=1080&fit=crop
---

# Networks & Environment Variables

<div class="mt-8">

<div grid="~ cols-2 gap-6" class="text-left">

<div>

## Docker Networks

<v-clicks>

<div class="text-xs space-y-0.5">

- <strong>Default Bridge</strong>: Isolated container network
- <strong>Custom Networks</strong>: User-defined isolation
- <strong>Service Discovery</strong>: Automatic DNS resolution
- <strong>Network Isolation</strong>: Security boundaries

</div>

</v-clicks>

<div v-click class="mt-1">

```yaml {maxHeight: '200px'}
networks:
  app-network:
    driver: bridge
services:
  backend:
    networks:
      - app-network
```

</div>

</div>

<div>

## Environment Variables

<v-clicks>

<div class="text-xs space-y-0.5">

- <strong>`.env` files</strong>: Centralized configuration
- <strong>Service-level</strong>: Per-container variables
- <strong>Secrets management</strong>: Secure credentials
- <strong>Environment-specific</strong>: Dev, staging, prod

</div>

</v-clicks>

<div v-click class="mt-1">

```yaml {maxHeight: '200px'}
services:
  backend:
    environment:
      - DATABASE_URL=postgres://...
      - REDIS_URL=redis://...
    env_file:
      - .env.development
```

</div>

</div>

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=1920&h=1080&fit=crop
---

# Persistent Storage with Volumes

<div class="mt-2">

<div grid="~ cols-2 gap-3">

<div>

## Volume Types

<v-clicks>

<div class="text-xs space-y-0.5 leading-tight">
1. <strong>Named Volumes</strong>
   - Managed by Docker
   - Best for databases
   - Persistent across restarts

2. <strong>Bind Mounts</strong>
   - Direct host filesystem access
   - Development use cases
   - Live code reloading

3. <strong>Anonymous Volumes</strong>
   - Temporary storage
   - Container-specific data
</div>

</v-clicks>

</div>

<div v-click>

## Example Configuration

```yaml {maxHeight: '160px'}
services:
  database:
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backups:/backups
  
volumes:
  postgres_data:
    driver: local
```

</div>

</div>

</div>

---
transition: slide-up
background: https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?w=1920&h=1080&fit=crop
---

# CI/CD Integration

<div class="text-left mt-2">

## Automated Pipeline

<div class="mt-1">

<v-clicks>

<div class="text-xs space-y-1 leading-tight">

1. <strong>GitHub Actions / Jenkins</strong>
   - Trigger on code push
   - Build Docker images
   - Run automated tests
   - Push to container registry

2. <strong>Container Registry</strong>
   - Docker Hub
   - AWS ECR
   - Google Container Registry
   - Azure Container Registry

3. <strong>Deployment</strong>
   - Automated deployment to staging/production
   - Rolling updates
   - Health checks
   - Rollback capabilities

</div>

</v-clicks>

</div>

<div v-click class="mt-2">

### Example GitHub Actions

```yaml {maxHeight: '140px'}
- name: Build and push
  uses: docker/build-push-action@v4
  with:
    context: .
    push: true
    tags: user/app:latest
```

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1510511459019-5dda7724fd87?w=1920&h=1080&fit=crop
---

# Security Best Practices

<div class="mt-8">

<div grid="~ cols-2 gap-6" class="text-left">

<div>

<v-clicks>

<div class="text-sm space-y-3">

## 🔐 Image Security

- Use official base images
- Regular security scanning
- Non-root users
- Secrets management

## 🛡️ Container Security

- Least privilege principle
- Resource limits
- Network isolation
- Regular updates

</div>

</v-clicks>

</div>

<div>

## Optimization Strategies

<v-clicks>

<div class="text-sm space-y-1">

- <strong>Multi-stage builds</strong>: Reduce image size
- <strong>Layer caching</strong>: Faster builds
- <strong>.dockerignore</strong>: Exclude files
- <strong>Alpine images</strong>: Minimal base
- <strong>Health checks</strong>: Monitoring

</div>

</v-clicks>

<div v-click class="mt-3">

## Lifecycle Management

```yaml {maxHeight: '200px'}
services:
  app:
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
```

</div>

</div>

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=1920&h=1080&fit=crop
---

# Real-World Use Cases

<div class="mt-4">

<div grid="~ cols-2 gap-4">

<div v-click>

## 🏗️ Microservices Architecture

<div class="text-sm">

- Independent service containers
- Service-to-service communication
- Scalable and maintainable
- Technology diversity support

</div>

</div>

<div v-click>

## 🧪 Testing Environments

<div class="text-sm">

- Isolated test databases
- Consistent test environments
- Parallel test execution
- CI/CD integration

</div>

</div>

<div v-click>

## 📈 Scalable Cloud Deployments

<div class="text-sm">

- AWS ECS / EKS
- Google Cloud Run / GKE
- Azure Container Instances
- Kubernetes orchestration

</div>

</div>

<div v-click>

## 🔄 Development Workflows

<div class="text-sm">

- Local dev matching production
- Team environment consistency
- Easy onboarding for developers
- Hot reloading and debugging

</div>

</div>

</div>

</div>

---
transition: fade-out
background: https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=1920&h=1080&fit=crop
---

# Deployment Scenarios

<div class="text-left mt-6">

<div grid="~ cols-3 gap-4">

<div v-click>

## 🏠 Local Development

- Single machine setup
- Hot reloading
- Development databases
- Mock services

```bash
docker-compose up
```

</div>

<div v-click>

## 🧪 Staging Environment

- Production-like setup
- Integration testing
- Performance testing
- Security validation

```bash
docker-compose -f docker-compose.staging.yml up
```

</div>

<div v-click>

## 🚀 Production Environment

- Optimized images
- Resource limits
- Health monitoring
- Auto-scaling
- Cloud deployment

```bash
docker-compose -f docker-compose.prod.yml up -d
```

</div>

</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1557804506-669a67965ba0?w=1920&h=1080&fit=crop
---

# Expected Outcomes

<div class="grid grid-cols-2 gap-4 mt-6 text-left">

<div>

<v-clicks>

<div class="text-sm space-y-2">

- ✅ Deep understanding of Docker principles
- ✅ Image creation and management skills
- ✅ Docker Compose orchestration mastery

</div>

</v-clicks>

</div>

<div>

<v-clicks>

<div class="text-sm space-y-2">

- ✅ Full-stack application containerization
- ✅ CI/CD pipeline integration experience
- ✅ Production-ready deployment knowledge

</div>

</v-clicks>

</div>

</div>

<div v-click class="mt-8 text-base">
🚀 Industry-ready knowledge for startups to enterprise systems
</div>

---
layout: default
background: https://images.unsplash.com/photo-1555066931-4365d14bab8c?w=1920&h=1080&fit=crop
---

# Practical Example: Dockerfile

<div class="mt-1">

## Node.js Backend Application with Best Practices

````md magic-move {maxHeight: '280px'}

```dockerfile
# Basic Dockerfile (Not Recommended)
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["node", "server.js"]
```

```dockerfile
# Optimized Multi-Stage Build
# Stage 1: Dependencies
FROM node:18-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
```

```dockerfile
# Optimized Multi-Stage Build
# Stage 1: Dependencies
FROM node:18-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Production Image
FROM node:18-alpine AS production
WORKDIR /app

# Create non-root user for security
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
```

```dockerfile
# Optimized Multi-Stage Build
# Stage 1: Dependencies
FROM node:18-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Production Image
FROM node:18-alpine AS production
WORKDIR /app

# Create non-root user for security
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Copy dependencies from builder stage
COPY --from=dependencies /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs . .

# Switch to non-root user
USER nodejs

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD node -e "require('http').get('http://localhost:3000/health')"

EXPOSE 3000
CMD ["node", "server.js"]
```

````

</div>

<div class="mt-2 grid grid-cols-3 gap-1.5 text-xs">
  <div v-click class="p-1.5 bg-blue-500/10 rounded border border-blue-500/30">
    <div class="font-bold text-xs">✅ Alpine Base</div>
    <div class="opacity-70 text-xs">5MB vs 900MB</div>
  </div>
  <div v-click class="p-1.5 bg-green-500/10 rounded border border-green-500/30">
    <div class="font-bold text-xs">✅ Multi-Stage</div>
    <div class="opacity-70 text-xs">Smaller image</div>
  </div>
  <div v-click class="p-1.5 bg-purple-500/10 rounded border border-purple-500/30">
    <div class="font-bold text-xs">✅ Security</div>
    <div class="opacity-70 text-xs">Non-root user</div>
  </div>
</div>

---
layout: default
background: https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=1920&h=1080&fit=crop
---

# Practical Example: Docker Compose

<div class="mt-2">

## Full-Stack Application

```yaml {all|1-2|3-12|13-22|23-32|33-36|all} {maxHeight: '380px'}
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - API_URL=http://backend:5000
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine

volumes:
  postgres_data:
```

</div>

---
layout: default
background: https://images.unsplash.com/photo-1573164713714-d95e436ab8d6?w=1920&h=1080&fit=crop
---

# Hands-On Demo: From Zero to Deployed

<div class="mt-2">

<div grid="~ cols-2 gap-3">

<div>

### 🚀 Quick Start (5 minutes)

```bash {maxHeight: '300px'}
# 1. Clone demo app
git clone https://github.com/dockersamples/node-bulletin-board
cd node-bulletin-board/bulletin-board-app

# 2. Build image
docker build -t my-app:1.0 .

# 3. Run container
docker run -p 8080:8080 -d my-app:1.0

# 4. Test it!
curl http://localhost:8080
```

<div v-click class="mt-2 p-2 bg-green-500/10 rounded border border-green-500/30 text-xs">
✅ App running on http://localhost:8080
</div>

</div>

<div>

### 🎯 Common Commands

```bash {maxHeight: '300px'}
# List running containers
docker ps

# View logs
docker logs <container-id>

# Stop container
docker stop <container-id>

# Remove container
docker rm <container-id>

# List images
docker images

# Remove image
docker rmi <image-name>
```

</div>

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?w=1920&h=1080&fit=crop
---

# Docker Compose Quick Demo

<div class="mt-2">

````md magic-move {maxHeight: '300px'}

```yaml
# docker-compose.yml - Simple Example
version: '3.8'
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

```yaml
# docker-compose.yml - Full Stack App
version: '3.8'
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/mydb
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

````

<div v-click class="mt-3 p-3 bg-blue-500/10 rounded-lg border border-blue-500/30">

<strong>One Command to Rule Them All:</strong>

```bash {maxHeight: '120px'}
docker-compose up -d    # Start all services
docker-compose down     # Stop and remove all services
docker-compose logs -f  # View logs from all services
```

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=1920&h=1080&fit=crop
---

# Common Issues & Solutions

<div class="mt-8">

<div grid="~ cols-2 gap-6" class="text-left">

<div>

## 🔴 Port Already in Use

<div class="text-xs mb-2 font-mono bg-red-900/20 p-2 rounded">
Error: bind: address already in use
</div>

<div v-click class="p-2 bg-green-500/10 rounded text-xs">

<strong>Solution:</strong>
```bash
lsof -i :8080  # Find process
docker run -p 8081:8080 my-app
```

</div>

## 🔴 Permission Denied

<div class="text-xs mb-2 font-mono bg-red-900/20 p-2 rounded mt-3">
permission denied...
</div>

<div v-click class="p-2 bg-green-500/10 rounded text-xs">

<strong>Solution:</strong>
```bash
sudo usermod -aG docker $USER
newgrp docker
```

</div>

</div>

<div>

## 🔴 Out of Disk Space

<div class="text-xs mb-2 font-mono bg-red-900/20 p-2 rounded">
no space left on device
</div>

<div v-click class="p-2 bg-green-500/10 rounded text-xs">

<strong>Solution:</strong>
```bash
docker system prune -a
docker volume prune
docker system df
```

</div>

## 🔴 Container Exits Immediately

<div class="text-xs mb-2 font-mono bg-red-900/20 p-2 rounded mt-3">
Container exits with code 0/137
</div>

<div v-click class="p-2 bg-green-500/10 rounded text-xs">

<strong>Solution:</strong>
```bash
docker logs <container-id>
docker run -it my-app /bin/sh
docker stats
```

</div>

</div>

</div>

</div>

---
layout: default
background: https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?w=1920&h=1080&fit=crop
---

# Best Practices Checklist

<div class="mt-4">

<div grid="~ cols-2 gap-4">

<div>

### 📝 Dockerfile Best Practices

<v-clicks>

<div class="text-sm space-y-1">

- ✅ Use specific image tags (not `latest`)
- ✅ Minimize layers - combine RUN commands
- ✅ Use `.dockerignore` file
- ✅ Order: least to most frequently changed
- ✅ Multi-stage builds for smaller images
- ✅ Run as non-root user
- ✅ Add health checks
- ✅ Use build cache effectively

</div>

</v-clicks>

</div>

<div>

### 🔒 Security Best Practices

<v-clicks>

<div class="text-sm space-y-1">

- ✅ Scan images for vulnerabilities
- ✅ Never store secrets in images
- ✅ Keep base images updated
- ✅ Use official images when possible
- ✅ Limit container resources
- ✅ Use read-only filesystems
- ✅ Enable Docker Content Trust
- ✅ Implement least privilege

</div>

</v-clicks>

</div>

</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=1920&h=1080&fit=crop
---

# Performance Tips

<div class="grid grid-cols-3 gap-6 mt-8">

<div v-click>
  <div class="text-5xl mb-4">⚡</div>
  <div class="text-lg font-bold mb-2">Layer Caching</div>
  <div class="text-sm opacity-70">Copy package.json before source code</div>
  <div class="text-xs mt-2 font-mono bg-gray-800 p-2 rounded">
    COPY package*.json ./
    <br>RUN npm install
    <br>COPY . .
  </div>
</div>

<div v-click>
  <div class="text-5xl mb-4">📦</div>
  <div class="text-lg font-bold mb-2">Image Size</div>
  <div class="text-sm opacity-70">Use Alpine or distroless images</div>
  <div class="text-xs mt-2 font-mono bg-gray-800 p-2 rounded">
    node:18 = 900MB
    <br>node:18-alpine = 170MB
  </div>
</div>

<div v-click>
  <div class="text-5xl mb-4">🚀</div>
  <div class="text-lg font-bold mb-2">BuildKit</div>
  <div class="text-sm opacity-70">Enable for faster builds</div>
  <div class="text-xs mt-2 font-mono bg-gray-800 p-2 rounded">
    export DOCKER_BUILDKIT=1
    <br>docker build .
  </div>
</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1542831371-29b0f74f9713?w=1920&h=1080&fit=crop
---

# Key Takeaways (Part 1)

<div class="mt-6">

<div grid="~ cols-2 gap-4" class="text-left">

<div v-click class="p-4 bg-gradient-to-br from-blue-500/10 to-cyan-500/10 rounded-lg border border-blue-500/30">
  <div class="flex items-center mb-2">
    <div class="text-3xl mr-3">🐳</div>
    <div class="font-bold">Docker Fundamentals</div>
  </div>
  <ul class="text-xs space-y-1 opacity-90">
    <li>✓ Containers vs VMs - understand the difference</li>
    <li>✓ Images are blueprints, containers are instances</li>
    <li>✓ Volumes for persistence, networks for communication</li>
    <li>✓ Multi-stage builds for optimization</li>
  </ul>
</div>

<div v-click class="p-4 bg-gradient-to-br from-purple-500/10 to-pink-500/10 rounded-lg border border-purple-500/30">
  <div class="flex items-center mb-2">
    <div class="text-3xl mr-3">🎯</div>
    <div class="font-bold">Docker Compose</div>
  </div>
  <ul class="text-xs space-y-1 opacity-90">
    <li>✓ Orchestrate multi-container applications</li>
    <li>✓ Single YAML file defines entire stack</li>
    <li>✓ One command to start/stop everything</li>
    <li>✓ Perfect for development and testing</li>
  </ul>
</div>

</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1542831371-29b0f74f9713?w=1920&h=1080&fit=crop
---

# Key Takeaways (Part 2)

<div class="mt-6">

<div grid="~ cols-2 gap-4" class="text-left">

<div v-click class="p-4 bg-gradient-to-br from-green-500/10 to-emerald-500/10 rounded-lg border border-green-500/30">
  <div class="flex items-center mb-2">
    <div class="text-3xl mr-3">🔒</div>
    <div class="font-bold">Best Practices</div>
  </div>
  <ul class="text-xs space-y-1 opacity-90">
    <li>✓ Use specific image tags, not 'latest'</li>
    <li>✓ Run containers as non-root users</li>
    <li>✓ Implement health checks and monitoring</li>
    <li>✓ Keep images small with Alpine/distroless</li>
  </ul>
</div>

<div v-click class="p-4 bg-gradient-to-br from-orange-500/10 to-red-500/10 rounded-lg border border-orange-500/30">
  <div class="flex items-center mb-2">
    <div class="text-3xl mr-3">🚀</div>
    <div class="font-bold">Production Ready</div>
  </div>
  <ul class="text-xs space-y-1 opacity-90">
    <li>✓ CI/CD integration for automation</li>
    <li>✓ Cloud deployment with ECS, GKE, AKS</li>
    <li>✓ Monitoring and logging strategies</li>
    <li>✓ Security scanning and updates</li>
  </ul>
</div>

</div>

<div v-click class="mt-6 p-4 bg-gradient-to-r from-blue-500/20 to-purple-500/20 rounded-lg border-2 border-blue-500/50">
  <div class="text-xl font-bold mb-2">💡 Remember</div>
  <div class="text-sm opacity-90">
    "Docker solves the fundamental problem of software delivery: ensuring your code runs the same way everywhere, every time."
  </div>
</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1481627834876-b7833e8f5570?w=1920&h=1080&fit=crop
---

# References

<div class="text-left mt-4">

<v-clicks>

<div class="text-sm space-y-3">

- 📚 <strong>Docker Official Documentation</strong> - [docs.docker.com](https://docs.docker.com)
  <span class="text-xs opacity-70">Core Docker concepts and developer guides</span>

- 📦 <strong>Docker Compose Documentation</strong> - [docs.docker.com/compose](https://docs.docker.com/compose)
  <span class="text-xs opacity-70">Multi-container orchestration examples</span>

- 🌊 <strong>DigitalOcean Tutorials</strong>
  <span class="text-xs opacity-70">"How To Use Docker Compose for Multi-Container Applications"</span>

- 🟢 <strong>Node.js Official Guide</strong>
  <span class="text-xs opacity-70">"Dockerizing Node.js Applications for Production"</span>

- 🔧 <strong>Jenkins Documentation</strong>
  <span class="text-xs opacity-70">Integrating Docker in CI/CD pipelines</span>

- ☁️ <strong>AWS Container Services</strong>
  <span class="text-xs opacity-70">ECS, ECR, and cloud deployment examples</span>

</div>

</v-clicks>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1618401471353-b98afee0b2eb?w=1920&h=1080&fit=crop
---

# Thank You!

<div class="flex flex-col items-center justify-center">

  <div class="text-7xl mb-6 animate-pulse">🐳</div>

  <div class="text-3xl font-bold mb-4 bg-gradient-to-r from-blue-400 to-purple-400 bg-clip-text text-transparent">
    Questions & Discussion
  </div>

  <div class="text-base opacity-70 mb-6">
    Simplifying Web Application Deployment Using Docker and Docker Compose
  </div>

  <div class="grid grid-cols-3 gap-4 mt-6 text-sm">
    <div class="p-3 bg-blue-500/10 rounded-lg border border-blue-500/30">
      <div class="text-2xl mb-1">📚</div>
      <div class="font-bold text-sm">Learn More</div>
      <div class="opacity-70 text-xs">docs.docker.com</div>
    </div>
    <div class="p-3 bg-purple-500/10 rounded-lg border border-purple-500/30">
      <div class="text-2xl mb-1">💬</div>
      <div class="font-bold text-sm">Community</div>
      <div class="opacity-70 text-xs">Docker Forums</div>
    </div>
    <div class="p-3 bg-green-500/10 rounded-lg border border-green-500/30">
      <div class="text-2xl mb-1">🚀</div>
      <div class="font-bold text-sm">Practice</div>
      <div class="opacity-70 text-xs">Play with Docker</div>
    </div>
  </div>

  <div class="mt-8 text-xs opacity-50">
    "Build once, run anywhere" - The Docker Promise
  </div>

</div>

---
layout: end
background: https://images.unsplash.com/photo-1667372393119-3d4c48d07fc9?w=1920&h=1080&fit=crop
---

# End of Presentation

<div class="mt-8 text-center">

<div class="text-6xl mb-6">🐳</div>

Thank you for your attention!

<div class="mt-6 opacity-50 text-sm">
Press ESC to exit
</div>

</div>

<style>
/* Global styles to prevent overflow and ensure content fits viewport */
.slidev-layout {
  padding: 1.5rem !important;
  overflow: hidden !important;
  max-height: 100vh !important;
  box-sizing: border-box !important;
}

.slidev-page {
  overflow: hidden !important;
  max-height: 100vh !important;
}

/* Ensure all main content areas fit with text wrapping */
.slidev-layout > div {
  max-height: calc(100vh - 4rem) !important;
  overflow: hidden !important;
  word-wrap: break-word !important;
  overflow-wrap: break-word !important;
}

/* Text wrapping for content */
.slidev-layout,
.slidev-page,
[class*="slidev"] {
  word-wrap: break-word !important;
  overflow-wrap: break-word !important;
  hyphens: auto !important;
}

/* Content wrapping - wrap to right if needed */
.slidev-layout p,
.slidev-layout div,
.slidev-layout li {
  word-wrap: break-word !important;
  overflow-wrap: break-word !important;
  max-width: 100% !important;
}

/* Ensure mermaid diagrams fit */
.mermaid {
  max-height: 450px !important;
  transform: scale(0.9);
  transform-origin: center;
}

/* Fix code blocks */
pre {
  max-height: 350px !important;
  overflow-y: auto !important;
  font-size: 0.85em !important;
}

code {
  font-size: 0.85em !important;
}

/* Ensure grid layouts fit */
[grid] {
  max-height: calc(100vh - 8rem) !important;
}

/* ============================================
   STRUCTURE: Headers and Content Definition
   ============================================ */

/* Main Title (H1) - Centered Header Structure */
h1 {
  font-size: 2.25rem !important;
  margin-bottom: 0.75rem !important;
  font-weight: 700 !important;
  color: #1e40af !important;
  border-bottom: 3px solid #3b82f6 !important;
  padding-bottom: 0.5rem !important;
  text-align: center !important;
  width: 100% !important;
}

/* Section Headers (H2) - Left-aligned Sub-section Structure */
h2 {
  font-size: 1.5rem !important;
  margin-bottom: 0.25rem !important;
  font-weight: 600 !important;
  color: #2563eb !important;
  margin-top: 0.5rem !important;
  border-left: 4px solid #60a5fa !important;
  padding-left: 0.75rem !important;
  text-align: left !important;
}

/* Sub-section Headers (H3) - Left-aligned */
h3 {
  font-size: 1.125rem !important;
  margin-bottom: 0.25rem !important;
  font-weight: 600 !important;
  color: #3b82f6 !important;
  margin-top: 0.5rem !important;
  text-align: left !important;
}

/* Content Areas - Clear Separation */
.slidev-layout .content-section {
  margin-top: 1rem !important;
  padding: 0.75rem !important;
  background: rgba(255, 255, 255, 0.03) !important;
  border-radius: 0.5rem !important;
}

/* ============================================
   VISIBILITY: Frame and Border Improvements
   ============================================ */

/* Improve border visibility for content boxes */
[class*="border-"],
.border,
.border-l-4 {
  border-color: #60a5fa !important;
  border-width: 2px !important;
}

/* Background boxes with better visibility */
[class*="bg-"] {
  border: 2px solid rgba(96, 165, 250, 0.4) !important;
  box-shadow: 0 2px 8px rgba(59, 130, 246, 0.15) !important;
}

/* Clicked elements (v-click) - Enhanced visibility */
.v-click-after,
.v-click[data-click-count="2"],
.v-click[data-click-count="3"],
.v-click[data-click-count="4"],
.v-click[data-click-count="5"] {
  border-color: #3b82f6 !important;
  border-width: 2px !important;
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.3) !important;
  background: rgba(59, 130, 246, 0.1) !important;
}

/* Improve visibility for gradient boxes after clicks */
.bg-gradient-to-r,
.bg-gradient-to-br {
  border: 2px solid rgba(96, 165, 250, 0.6) !important;
}

/* Code blocks - Better frame visibility */
pre,
code,
[class*="font-mono"] {
  border: 1px solid #60a5fa !important;
  background: rgba(30, 58, 138, 0.1) !important;
}

/* Improve visibility for rounded boxes */
.rounded-lg,
.rounded,
[class*="rounded"] {
  border: 2px solid rgba(96, 165, 250, 0.5) !important;
}

/* Two-column layout borders */
[layout*="two-cols"] > div {
  border-left: 1px solid rgba(96, 165, 250, 0.3) !important;
  padding-left: 0.75rem !important;
}

[layout*="two-cols"] > div:first-child {
  border-left: none !important;
}

/* Grid layouts - Better separation */
[grid] > div {
  border: 1px solid rgba(96, 165, 250, 0.3) !important;
  padding: 0.5rem !important;
  border-radius: 0.375rem !important;
  overflow: hidden !important;
  max-height: calc(100vh - 12rem) !important;
}

/* Ensure grid containers don't exceed viewport */
[grid] {
  max-height: calc(100vh - 10rem) !important;
  overflow: hidden !important;
}

/* Reduce spacing in lists */
ul, ol {
  margin-top: 0.5rem !important;
  margin-bottom: 0.5rem !important;
}

li {
  margin-bottom: 0.25rem !important;
}

/* ============================================
   CLICK STATE VISIBILITY
   ============================================ */

/* Elements that appear after click - High visibility */
[class*="v-click"] {
  transition: all 0.3s ease !important;
}

[class*="v-click"]:not([style*="display: none"]) {
  border-color: #3b82f6 !important;
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.2) !important;
}

/* Responsive adjustments for smaller screens */
@media (max-height: 900px) {
  .slidev-layout {
    padding: 1rem !important;
  }

  h1 {
    font-size: 2rem !important;
    border-bottom-width: 2px !important;
  }

  h2 {
    font-size: 1.25rem !important;
    border-left-width: 3px !important;
  }

  .mermaid {
    max-height: 400px !important;
    transform: scale(0.85);
  }
}

@media (max-height: 768px) {
  .slidev-layout {
    padding: 0.75rem !important;
  }

  h1 {
    font-size: 1.75rem !important;
    border-bottom-width: 2px !important;
  }

  h2 {
    font-size: 1.125rem !important;
    border-left-width: 3px !important;
  }

  .mermaid {
    max-height: 350px !important;
    transform: scale(0.8);
  }

  pre {
    max-height: 250px !important;
  }
}
</style>
