# Notes App: Docker, Compose, CI and Kubernetes

A three-tier notes application (create, read, update, delete) used as a DevOps project. It is containerised with Docker, orchestrated locally with Docker Compose, built and published by a GitHub Actions pipeline, and deployed to Kubernetes.

| Service | Technology | Role |
|---|---|---|
| Frontend | React, served by nginx | UI; nginx also proxies `/api` to the backend |
| Backend | Node.js, Express, Knex, mysql2 | REST API for notes; creates the `notes` table on startup |
| Database | MySQL 8.0 | Stores the notes, on a persistent volume |

## Architecture

```
Browser -> nginx (frontend) -> /api/* -> backend (Express) -> MySQL
```

The browser only talks to the frontend. nginx forwards `/api/...` to the backend (`/api/notes` becomes `/notes`), so the backend and database are never exposed directly.

### API

| Method | Path | Description |
|---|---|---|
| GET | `/api/notes` | List all notes |
| POST | `/api/notes` | Create a note (`title`, `content`) |
| PUT | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |

## Project structure

```
.
├── backend/                 Express API
│   ├── Dockerfile
│   └── src/                 config.js, database.js, init.js, server.js, index.js
├── frontend/                React app
│   ├── Dockerfile           multi-stage: build with Node, serve with nginx
│   ├── nginx.conf
│   └── src/
├── k8s/                     Kubernetes manifests
├── .github/workflows/ci.yml GitHub Actions pipeline
├── compose.yaml             Docker Compose setup
├── .env.example             Template for the Compose variables
└── LICENSE
```

## Run with Docker Compose

Requirements: Docker Engine with the Compose plugin.

```bash
cp .env.example .env        # then edit the values if you like
docker compose up --build
```

Open http://localhost:3000.

Useful commands:

```bash
docker compose down         # stop; notes are kept in the db-data volume
docker compose down -v      # stop and delete the database volume
docker compose logs backend
```

The real `.env` file is git-ignored. `.env.example` lists the variables:

| Variable | Meaning |
|---|---|
| `MYSQL_ROOT_PASSWORD` | MySQL root password |
| `MYSQL_DATABASE` | Database name |
| `MYSQL_USER` | Application user |
| `MYSQL_PASSWORD` | Application user password |

## CI pipeline (GitHub Actions)

The workflow in `.github/workflows/ci.yml` builds the backend and frontend images.

- **Pull request to `master`:** builds both images to check that they build. Nothing is pushed.
- **Push to `master`:** builds both images and pushes them to Docker Hub as `<dockerhub-username>/notes-backend` and `<dockerhub-username>/notes-frontend`, tagged `latest` and with the commit SHA.

Required repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (an access token with read and write permission).

## Deploy to Kubernetes

The manifests in `k8s/` deploy everything into a separate `notes-app` namespace:

| File | Object |
|---|---|
| `namespace.yaml` | Namespace `notes-app` |
| `backend-configmap.yaml`, `backend-secret.yaml` | Backend settings and database password |
| `backend-deployment.yaml`, `backend-service.yaml` | Backend Deployment (2 replicas) and ClusterIP Service |
| `frontend-deployment.yaml`, `frontend-service.yaml` | Frontend Deployment (2 replicas) and ClusterIP Service |
| `ingress.yaml` | Ingress routing `/` to the frontend |
| `db-configmap.yaml`, `db-secret.yaml` | Database settings and passwords |
| `db-statefulset.yaml`, `db-service.yaml` | MySQL StatefulSet with a `volumeClaimTemplate`, and its headless Service |

The images are pulled from Docker Hub, so the CI pipeline must have pushed them first.

### Run it locally with k3d

Requirements: Docker, [k3d](https://k3d.io) and [kubectl](https://kubernetes.io/docs/tasks/tools/).

```bash
k3d cluster create notes --port "8080:80@loadbalancer"
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl get pods -n notes-app
```

k3d ships with the Traefik ingress controller. When all pods are `1/1 Running` (the first start takes a minute or two while MySQL initialises), open http://localhost:8080.

Remove the cluster with `k3d cluster delete notes`.

### Persistence demo

1. Add a few notes in the browser.
2. Delete the database pod:
   ```bash
   kubectl delete pod db-0 -n notes-app
   ```
3. The StatefulSet recreates `db-0` and reattaches it to the same PersistentVolumeClaim (`kubectl get pvc -n notes-app`).
4. Reload the page: the notes are still there.

### A note on secrets

The passwords in `.env.example` and in the Kubernetes Secret manifests are placeholders, committed so the project can be reproduced. In a real deployment, secrets would be created at deploy time and never committed to git.

## Credits and license

Based on the `react-express-mysql` sample from [docker/awesome-compose](https://github.com/docker/awesome-compose/tree/master/react-express-mysql), licensed under Apache 2.0. The notes CRUD feature, UI, Dockerfiles, Compose setup, CI pipeline and Kubernetes manifests were added for this project. See `LICENSE`.
