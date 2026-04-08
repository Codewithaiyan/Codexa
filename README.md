# Real-Time Collaborative Code Editor

A full-stack real-time collaborative code editor where multiple users can edit code simultaneously — changes sync instantly across all connected sessions.

## Features

- Real-time multi-user collaboration via **Socket.io**
- Conflict-free sync using **Y.js (CRDT)** — same algorithm used by Notion, Figma, and Google Docs
- In-browser code editing with **Monaco Editor** (the engine behind VS Code)
- Containerized with **Docker**
- Deployed on **AWS** using **ECR** (container registry) + **ECS** + **EC2** + **ALB** (load balancer)

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Monaco Editor, Y.js |
| Real-time | Socket.io |
| Backend | Node.js / Express |
| Containerization | Docker |
| Cloud | AWS ECR, ECS, EC2, ALB |

## How It Works

1. Multiple users connect to a central server via WebSockets (Socket.io)
2. Each user's browser runs a Monaco Editor instance
3. Y.js handles CRDT (Conflict-free Replicated Data Types) — when two users edit the same line simultaneously, conflicts are resolved automatically
4. The entire app is containerized and deployed on AWS ECS behind a load balancer

## Getting Started

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/realtime-collab-editor.git
cd realtime-collab-editor

# Install dependencies
npm install

# Run locally
npm run dev
```

## Deployment

The app is containerized using Docker and deployed via:
- **AWS ECR** — Docker image registry
- **AWS ECS** — Container orchestration
- **AWS EC2 + ALB** — Compute + load balancing

## Learnings

- How CRDT solves the "simultaneous edit" problem in collaborative apps
- Docker image build → push to ECR → deploy via ECS workflow
- IAM roles and permissions needed for ECR + ECS + EC2 + ALB
