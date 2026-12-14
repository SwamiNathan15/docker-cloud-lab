# Docker Cloud Lab

A hands-on learning project exploring Docker, Docker Compose, container networking, and Nginx reverse proxy.

The goal of this project is to understand how multiple services communicate inside a containerized environment.

## Architecture

```text
                 Browser
                    |
                    | http://localhost:8082
                    |
                    v
             Host Machine
                    |
                    | Port Mapping
                    v
             Nginx Container
                    |
                    | Reverse Proxy
                    | http://api:80
                    v
             API Container
             (traefik/whoami)
```

## Technologies Used

- **Docker** – Runs applications inside isolated containers.
- **Docker Compose** – Defines and manages multiple containers using a YAML configuration.
- **Nginx** – Acts as a web server and reverse proxy.
- **Traefik Whoami** – A lightweight service used to inspect HTTP requests and test networking.
- **Linux (Ubuntu)** – Host operating system.

## Project Structure

```text
compose-demo/
├── compose.yaml
├── nginx.conf
└── README.md
```

## Services

### 1. Web Service (Nginx)

- Uses the `nginx:alpine` Docker image.
- Exposes port `8082` on the host machine.
- Listens on port `80` inside the container.
- Forwards incoming requests to the API service.

### 2. API Service

- Uses the `traefik/whoami` Docker image.
- Runs inside the Docker Compose network.
- Displays request information such as hostname, IP addresses, and HTTP headers.
- Is accessible internally through the service name `api`.

## How It Works

1. A user opens `http://localhost:8082` in a browser.
2. Docker forwards the request to the Nginx container.
3. Nginx receives the request and acts as a reverse proxy.
4. Nginx forwards the request to `http://api:80`.
5. Docker's internal DNS resolves `api` to the API container.
6. The API container processes the request and returns its response through Nginx.

## Run the Project

### Prerequisites

- Docker Engine
- Docker Compose plugin

### Start the services

```bash
docker compose up -d
```

### Check running containers

```bash
docker compose ps
```

### View logs

```bash
docker compose logs
```

### Stop the services

```bash
docker compose down
```

## What I Learned

- Understanding Docker images and containers.
- Creating and managing Docker networks.
- Container-to-container communication.
- Using Docker Compose to manage multiple services.
- Configuring Nginx as a reverse proxy.
- Understanding port mapping and internal service DNS.
- Debugging containers using logs and status commands.

## Project Status

This is a learning project built incrementally to understand containerization and cloud infrastructure fundamentals.
