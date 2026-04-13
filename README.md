# UrbanEats - Docker Multi-Container Application

CSP451 Checkpoint 8 - Docker Fundamentals and Containerization

---

## Overview

UrbanEats is a multi-container food delivery platform deployed locally using Docker Desktop and Docker Compose.

The application consists of 7 containers running on a custom bridge network (`urbaneats-net`) and demonstrates a production-style microservices architecture.

---

## Architecture

```
Browser -> localhost:80 -> Nginx Proxy
                    ├── /     -> Web :3000  (Node.js + Express)
                    └── /api/ -> API :4000  (Node.js + Express)
                                   ├── PostgreSQL :5432
                                   ├── Redis :6379
                                   └── RabbitMQ :5672 -> Worker
```

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/mohamoudhodan-collab/CSP451-Checkpoint8.git

cd CSP451-Checkpoint8

# Create environment file
copy .env.example .env

# Start all services
docker compose up -d --build

# Verify containers
docker compose ps
```

---

## Access the Application

- Web Application: http://localhost
- API Health Check: http://localhost:4000/health
- RabbitMQ Dashboard: http://localhost:15672

---

## Project Structure

```
CSP451-Checkpoint8/
├── web/
│   ├── Dockerfile
│   ├── server.js
│   ├── public/
│   ├── package.json
│   └── .dockerignore
├── api/
│   ├── Dockerfile
│   ├── server.js
│   ├── package.json
│   └── .dockerignore
├── worker/
│   ├── Dockerfile
│   ├── worker.js
│   ├── package.json
│   └── .dockerignore
├── docker-compose.yml
├── nginx.conf
├── .env.example
├── .gitignore
└── README.md
```

---

## Services

| Service | Image | Port | Description |
|--------|------|------|------------|
| web | Custom Node.js | 3000 (internal) | Frontend UI |
| api | Custom Node.js | 4000 | REST API |
| db | postgres:15-alpine | 5432 | Database |
| cache | redis:7-alpine | 6379 | Caching |
| queue | rabbitmq:3-management-alpine | 5672 / 15672 | Messaging |
| worker | Custom Node.js | — | Background jobs |
| proxy | nginx:alpine | 80 | Reverse proxy |

---

## Security Features

- Containers run as **non-root user (`app`)**
- Secrets managed using `.env` (not committed)
- `.dockerignore` excludes sensitive/unnecessary files
- Multi-stage Docker builds reduce image size and attack surface

---

## Environment Variables

Create `.env` from `.env.example`:

```
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=urbaneats

RABBITMQ_DEFAULT_USER=user
RABBITMQ_DEFAULT_PASS=password
```

---

## Verification Commands

```bash
# Check running containers
docker compose ps

# Test API
curl http://localhost:4000/health

# Inspect network
docker network inspect urbaneats-net
```

---

## Expected Output

- All containers show **"Up" and "healthy"**
- API returns:

```
{"status":"healthy","service":"urbaneats-api","db":"connected"}
```

- Web UI loads successfully at `http://localhost`
- RabbitMQ dashboard accessible

---

## Author

Hodan Mohamoud  
CSP451 - Seneca College

---