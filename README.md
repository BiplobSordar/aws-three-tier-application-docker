# Three-Tier Todo Application on AWS EC2

A containerized Todo application deployed on a single AWS EC2 instance using Docker Compose. React is served by Nginx, which reverse-proxies API requests to a Node.js/Express backend. The backend stores data in MySQL.

## Technologies

- React, Nginx
- Node.js, Express.js
- MySQL 8.4
- Docker, Docker Compose, Docker Hub
- AWS EC2, Ubuntu Linux

## Architecture

```text
Browser
  |
  | HTTP :3000
  v
Frontend (React + Nginx :80)
  |
  | /api/* -> backend:5000
  v
Backend (Express :5000)
  |
  | mysql:3306
  v
MySQL -> Named Docker volume
```

All three services run on one host and communicate over the Docker Compose network using service names. Nginx proxies API requests, so the frontend does not need a hardcoded EC2 public IP.

## Docker Hub Images

- [Frontend](https://hub.docker.com/r/biplob141/todo_frontend) — React and Nginx reverse proxy
- [Backend](https://hub.docker.com/r/biplob141/todo_backend) — Express REST API
- [MySQL](https://hub.docker.com/_/mysql) — Official MySQL image

Replace `YOUR_DOCKERHUB_USERNAME` and image names with your actual repositories. Set the `frontend` and `backend` image values in `docker-compose.yml` to your image names and tags.

## Environment Configuration

Create `.env` alongside `docker-compose.yml` (or copy `.env.example` if provided):

```env
DB_HOST=mysql
DB_PORT=3306
DB_NAME=todo_db
DB_USER=todo_user
DB_PASSWORD=replace_with_app_password

MYSQL_DATABASE=todo_db
MYSQL_USER=todo_user
MYSQL_PASSWORD=replace_with_app_password
MYSQL_ROOT_PASSWORD=replace_with_root_password
```

Replace the example passwords with strong, unique values. `DB_NAME` must match `MYSQL_DATABASE`, `DB_USER` must match `MYSQL_USER`, and `DB_PASSWORD` must match `MYSQL_PASSWORD`. Do not commit `.env` or credentials to Git.

## Local Development

### Prerequisites

- Docker Engine or Docker Desktop
- Docker Compose v2
- Git (to clone the repository)

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_DIRECTORY
```

### 2. Configure the environment

Create `.env` using the values in the Environment Configuration section. If an example file is included, you can use `cp .env.example .env` and edit it.

### 3. Start the application

From the directory containing `docker-compose.yml`:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Open [http://localhost:3000](http://localhost:3000).

### 4. Test the API

```bash
curl -i http://localhost:3000/api/todos
```

Create a Todo in the browser and refresh to verify that it persists.

### 5. View logs

```bash
docker compose logs -f frontend backend mysql
```

### 6. Stop the application

```bash
docker compose down
```

This preserves the named MySQL volume. Avoid `docker compose down -v` unless you intend to delete stored data.

### Build images from source

If the repository includes `frontend/` and `backend/` directories with Dockerfiles, build locally using the same image names and tags as your Compose file:

```bash
docker build -t YOUR_DOCKERHUB_USERNAME/todo-client:latest ./frontend
docker build -t YOUR_DOCKERHUB_USERNAME/todo-backend:latest ./backend
docker compose up -d --pull never
```

Adjust paths and tags to match your repository. The MySQL image must already be available locally for `--pull never`.

## AWS EC2 Deployment

### Prerequisites

- Ubuntu EC2 instance with Docker and Docker Compose installed
- SSH access to the instance
- Security group allowing TCP port 3000 from intended clients and SSH from your administration IP

### Deploy

1. Connect to the EC2 instance via SSH.
2. Copy or clone the Compose file to the instance.
3. Configure the `.env` file as described above.
4. Pull and start the services:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Open `http://EC2_PUBLIC_IP:3000` using the instance's current public IPv4 address. For this reverse-proxy setup, the backend and database do not need public access. If the Compose file still publishes port 5000, remove that mapping when direct access is no longer needed. Do not expose MySQL port 3306 publicly.

## Nginx Reverse Proxy

The frontend uses a relative API base path:

```javascript
const API = '/api';
```

Nginx forwards API requests to the backend service:

```nginx
location /api/ {
    proxy_pass http://backend:5000;
}
```

For example, `/api/todos` is forwarded to `http://backend:5000/api/todos`. The browser uses the same origin for the frontend and API.

## Data Persistence

The MySQL service mounts a named volume at `/var/lib/mysql`:

```yaml
volumes:
  - mysql_data:/var/lib/mysql
```

The volume survives normal container restarts and `docker compose down`. It is not a backup; deleting the volume or losing the host can still destroy the data.

## Project Scope

This project demonstrates containerization, multi-container deployment, Nginx reverse proxy routing, Docker service discovery, environment-based configuration, and persistent storage on a single EC2 instance.