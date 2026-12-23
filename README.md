# TaskFlow

[![CI Pipeline](https://github.com/snehawasthi001/taskflow/actions/workflows/ci.yml/badge.svg)](https://github.com/snehawasthi001/taskflow/actions/workflows/ci.yml)

A full-stack task management and team collaboration app, with the DevOps setup to build, scan, deploy and monitor it. Built with AI-assisted development.

## Features

- Kanban board with drag and drop, task details and filters
- Projects, teams and workspaces with role-based access
- Comments, notifications and search
- Live updates over WebSockets
- Audit log and an analytics page

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, Socket.IO, Prisma |
| Data | PostgreSQL, Redis |
| CI/CD | GitHub Actions, Jenkins, SonarQube, Trivy, Nexus |
| Infrastructure | Docker, Kubernetes, Helm, Terraform (AWS EKS, ECR, VPC), Ansible |
| Monitoring | Prometheus, Grafana |

## Pipelines

- **GitHub Actions:** lint, type-check, test and build on every push
- **Jenkins:** test and lint, SonarQube analysis, Docker build, Trivy image scan, push to Nexus, Kubernetes deploy

## Run locally

```bash
npm install
npm run dev
```

App: `http://localhost:3000`

## Run the full DevOps stack

Copy `.env.example` to `.env`, then:

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | `http://localhost:3000` |
| Backend | `http://localhost:3001` |
| Prometheus | `http://localhost:9090` |
| Grafana | `http://localhost:3002` |
| Jenkins | `http://localhost:8085` |
| SonarQube | `http://localhost:9000` |
| Nexus | `http://localhost:8081` |

PostgreSQL and Redis also start with the stack.

## Docs

[docs/ENTERPRISE_DEVOPS.md](docs/ENTERPRISE_DEVOPS.md) explains each DevOps file, why it exists and which production values you need to provide.
