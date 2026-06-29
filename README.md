# RetailOps Dashboard

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]
[![Spring][spring-shield]][spring-url]
[![React][react-shield]][react-url]
[![MongoDB][mongodb-shield]][mongodb-url]

[contributors-shield]: https://img.shields.io/github/contributors/swamireddy742-a11y/SprintBootReact.svg?style=for-the-badge
[contributors-url]: https://github.com/swamireddy742-a11y/SprintBootReact/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/swamireddy742-a11y/SprintBootReact.svg?style=for-the-badge
[forks-url]: https://github.com/swamireddy742-a11y/SprintBootReact/network/members
[stars-shield]: https://img.shields.io/github/stars/swamireddy742-a11y/SprintBootReact.svg?style=for-the-badge
[stars-url]: https://github.com/swamireddy742-a11y/SprintBootReact/stargazers
[issues-shield]: https://img.shields.io/github/issues/swamireddy742-a11y/SprintBootReact.svg?style=for-the-badge
[issues-url]: https://github.com/swamireddy742-a11y/SprintBootReact/issues
[license-shield]: https://img.shields.io/github/license/swamireddy742-a11y/SprintBootReact.svg?style=for-the-badge
[license-url]: https://github.com/swamireddy742-a11y/SprintBootReact/blob/main/LICENSE
[spring-shield]: https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white
[spring-url]: https://spring.io/projects/spring-boot
[react-shield]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[react-url]: https://reactjs.org/
[mongodb-shield]: https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white
[mongodb-url]: https://www.mongodb.com/

---

## About The Project

**RetailOps Dashboard** is a full-stack microservice application built with Spring Boot, React, and MongoDB, containerized with Docker and orchestrated with Kubernetes. It provides a real-time operational dashboard for tracking store-level metrics, inventory status, and order pipelines across distributed retail locations.

The project demonstrates production-grade deployment patterns including containerization, Kubernetes orchestration, horizontal scaling, and service-to-service communication within a namespace-isolated cluster.

## Architecture

The application follows a microservice architecture:
- **Frontend** — React SPA serving the dashboard UI
- **Backend** — Spring Boot REST API handling business logic
- **Database** — MongoDB for flexible document-based storage
- **Orchestration** — Kubernetes managing deployment, scaling, and service discovery

## Built With

* [Spring Boot](https://spring.io/projects/spring-boot)
* [React](https://reactjs.org/)
* [MongoDB](https://www.mongodb.com/)
* [Maven](https://maven.apache.org/)
* [Docker](https://www.docker.com/)
* [Kubernetes](https://kubernetes.io/)

---

## Getting Started

### 1. Run from Source

#### Backend — Spring Boot Service

**Prerequisites:** Java 11, Maven 3.2.1+, MongoDB 4.0+

Start MongoDB:
```bash
cd <mongoDB_installation_dir>/bin
mongod --dbpath mongodb_data
```

Run the backend:
```bash
git clone https://github.com/swamireddy742-a11y/SprintBootReact.git
cd SprintBootReact/retailops-backend

mvn clean install
mvn clean install spring-boot:run
```
Backend available at `http://localhost:8080`

#### Frontend — React App

**Prerequisites:** Node.js 0.10.x+

```bash
cd SprintBootReact/retailops-frontend

npm install
npm start
```
Frontend available at `http://localhost:3000`

---

### 2. Run with Docker

**Prerequisites:** Docker CE — [Install Docker](https://docs.docker.com/get-docker/)

**Backend + MongoDB:**
```bash
git clone https://github.com/swamireddy742-a11y/SprintBootReact.git
cd SprintBootReact/retailops-backend

docker build -t retailops-backend .
docker network create retailops-network
docker run --name=mongo --rm --network=retailops-network mongo
docker run --name=retailops-backend --rm --network=retailops-network \
  -p 8080:8080 \
  -e MONGO_URL=mongodb://mongo:27017/retailops \
  retailops-backend
```

**Frontend:**
```bash
cd SprintBootReact/retailops-frontend

docker build -t retailops-frontend .
docker run --name retailops-frontend --rm -p 3000:3000 retailops-frontend
```

---

### 3. Deploy on Kubernetes

**Prerequisites:**
- [Docker](https://docs.docker.com/get-docker/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
- [minikube](https://minikube.sigs.k8s.io/docs/start/) or Docker Desktop with Kubernetes enabled

```bash
git clone https://github.com/swamireddy742-a11y/SprintBootReact.git
cd SprintBootReact
```

Create a namespace:
```bash
kubectl create namespace retailops-namespace
```

Deploy all resources:
```bash
kubectl apply -f kubernetes
```

Check running pods:
```bash
kubectl get pods --namespace retailops-namespace
```

Get service ports:
```bash
kubectl get services --namespace retailops-namespace
```

Forward backend port (for local access):
```bash
kubectl port-forward service/retailops-backend-service 8080:8080 --namespace retailops-namespace
```

---

### Scale Up

```bash
kubectl scale deployments retailops-backend-deploy --replicas=3 --namespace retailops-namespace
```

### Clean Up

```bash
kubectl delete namespace retailops-namespace
```

---

## Kubernetes Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: retailops-backend-deploy
  labels:
    app: retailops-appserver
  namespace: retailops-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: retailops-appserver
  template:
    metadata:
      name: retailops-backend-pod
      labels:
        app: retailops-appserver
    spec:
      containers:
        - name: retailops-backend
          image: swamireddy742-a11y/retailops-backend:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
          env:
            - name: MONGO_URL
              value: mongodb://mongo:27017/retailops
---
apiVersion: v1
kind: Service
metadata:
  name: retailops-backend-service
  labels:
    app: retailops-appserver
  namespace: retailops-namespace
spec:
  type: NodePort
  ports:
    - port: 8080
      targetPort: 8080
  selector:
    app: retailops-appserver
```

---

## License

Distributed under the MIT License. See `LICENSE` for more information.
