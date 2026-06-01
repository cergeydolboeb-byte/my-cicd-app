# Node.js CI/CD Pipeline to Railway

Automated deployment pipeline for Node.js application.

## Live Demo
Application deployed on Railway:
[https://my-cicd-app-production-043f.up.railway.app](https://my-cicd-app-production-043f.up.railway.app)

## Local Setup
```bash
docker compose up -d
Open http://localhost:3000

Auto-deployment
On every git push to main branch:

GitHub Actions builds Docker image

Image is pushed to Docker Hub

Railway automatically deploys new version

Technologies
Node.js + Express

Docker + Docker Compose

GitHub Actions (CI/CD)

Watchtower (local auto-update)

Railway (cloud hosting)
