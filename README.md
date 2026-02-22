
# DevOps Real Project

## Tech Stack
- Node.js (Express)
- Docker
- Jenkins (CI/CD)
- DockerHub
- Kubernetes

## Run Locally
npm install
node app.js

## Docker
docker build -t devops-real-project .
docker run -d -p 3000:3000 devops-real-project

## Kubernetes
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
