# Dockerized Java Web App on Kubernetes

DevOps course project. A Java web application (Maven, WAR) packaged in a Tomcat Docker image and deployed to Kubernetes.

## What it covers
- `Dockerfile`: Tomcat base image serving the built WAR
- `regapp-deploy.yml`: Deployment with 2 replicas and a RollingUpdate strategy
- `regapp-service.yml`: Service of type LoadBalancer exposing port 8080

## Usage
```bash
cd hello-world
mvn clean package
docker build -t <your-dockerhub-user>/regapp .
docker push <your-dockerhub-user>/regapp
kubectl apply -f regapp-deploy.yml -f regapp-service.yml
```
Replace the image name in `regapp-deploy.yml` with your own.

## Tools
Docker, Kubernetes, Maven, Tomcat
