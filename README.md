# DevOps CI/CD Pipeline

## Project Overview
This project demonstrates an automated CI/CD pipeline using GitHub Actions, Node.js, Docker, and DockerHub.

Whenever code is pushed to the main branch, GitHub Actions automatically runs tests, builds a Docker image, and pushes the image to DockerHub.

## Technologies Used
- Git and GitHub
- GitHub Actions
- Node.js
- Docker
- DockerHub
- Ubuntu Linux

## CI/CD Workflow
1. Checkout the source code.
2. Set up Node.js.
3. Install dependencies using npm ci.
4. Run application tests using npm test.
5. Build the Docker image.
6. Push the image to DockerHub.

## Run Locally
Install dependencies:
npm install

Run tests:
npm test

Start the application:
node index.js

Open http://localhost:3000

## Docker Instructions
Build the image:
docker build -t devops-ci-cd-app .

Run the container:
docker run -d -p 3000:3000 --name devops-app devops-ci-cd-app

## DockerHub Image
https://hub.docker.com/r/mubeenarafath/devops-ci-cd-pipeline

## GitHub Repository
https://github.com/Mubeen-arafath/devops-ci-cd-pipeline

## Project Outcome
Successfully implemented an automated CI/CD pipeline with testing, Docker image building, and publishing to DockerHub using GitHub Actions.
