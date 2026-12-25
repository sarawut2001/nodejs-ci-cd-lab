# Node.js CI/CD Lab

An end-to-end delivery lab for a small Node.js and Express service. Follow the Jenkins pipeline from checkout and automated HTTP tests to a Docker image and a Kubernetes deployment.

![Node.js 22](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white) ![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white) ![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Deployment-Kubernetes-326CE5?logo=kubernetes&logoColor=white)

## Pipeline

```mermaid
flowchart LR
    A[Checkout] --> B[Build Docker image]
    B --> C[Run HTTP tests]
    C --> D[Push image to registry]
    D --> E[Deploy to Kubernetes]
```

The [Jenkinsfile](Jenkinsfile) defines the stages above. The tests use Mocha and Supertest to check a successful response and an intentional server error.

## Quick start

With Git and Node.js 22 installed, run:

```bash
git clone https://github.com/sarawut2001/nodejs-ci-cd-lab.git
cd nodejs-ci-cd-lab
npm ci
npm test
npm start
```

The service defaults to port `8888`. In another terminal, try:

```bash
curl -i http://localhost:8888/
curl -i http://localhost:8888/fail
```

| Route | Expected status | Purpose |
| --- | --- | --- |
| `GET /` | `200 OK` | Check the normal service response. |
| `GET /fail` | `500 Internal Server Error` | Trigger a known failure for testing. |

## Run with Docker

```bash
docker build -t nodejs-ci-cd-lab .
docker run --rm -p 127.0.0.1:8888:8888 nodejs-ci-cd-lab
```

## Deploy with Jenkins

Use the [Jenkinsfile](Jenkinsfile) as the pipeline definition. The Jenkins agent needs access to Docker and a Kubernetes context for the target cluster. Configure the registry credentials in Jenkins and verify that the image in [`kubernetes/deployment.yaml`](kubernetes/deployment.yaml) matches the image pushed by the pipeline.

The Kubernetes manifest defines a one-replica Deployment and a NodePort Service on port `30088`.

## Repository layout

| Path | Contents |
| --- | --- |
| [`main.js`](main.js) | Express service and HTTP routes |
| [`test/test.js`](test/test.js) | Integration tests for success and failure responses |
| [`Dockerfile`](Dockerfile) | Node.js 22 container build |
| [`Jenkinsfile`](Jenkinsfile) | Build, test, publish, and deploy stages |
| [`kubernetes/deployment.yaml`](kubernetes/deployment.yaml) | Deployment and Service manifests |
