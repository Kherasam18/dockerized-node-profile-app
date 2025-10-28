# 🐳 Docker Commands Notes

A complete reference of essential Docker commands — from setup to deployment.  
Use this as a **cheat sheet** while working with Docker containers, images, networks, and volumes.

---

## ⚙️ 1. Basic Docker Commands

```bash
# Check Docker version
docker --version

# Display system-wide information
docker info

# View help for Docker commands
docker --help
```

---

## 📦 2. Working with Images

```bash
# List all images
docker images

# Pull an image from Docker Hub
docker pull <image_name>

# Build an image from a Dockerfile
docker build -t <image_name>:<tag> .

# Tag an image
docker tag <source_image> <target_image>

# Remove an image
docker rmi <image_id>

# Remove all unused images
docker image prune -a
```

---

## 🧱 3. Working with Containers

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Start a container
docker start <container_id>

# Stop a container
docker stop <container_id>

# Restart a container
docker restart <container_id>

# Run a container (interactive mode)
docker run -it <image_name> /bin/bash

# Run a container in detached mode
docker run -d <image_name>

# Run a container with a custom name
docker run -d --name <container_name> <image_name>

# Run a container and expose a port
docker run -d -p <host_port>:<container_port> <image_name>

# Run a container with environment variables
docker run -d -e <KEY>=<VALUE> <image_name>

# View logs of a running container
docker logs <container_name>

# Follow logs in real-time
docker logs -f <container_name>

# Execute a command inside a running container
docker exec -it <container_name> /bin/bash

# Remove a container
docker rm <container_id>

# Remove all stopped containers
docker container prune
```

---

## 🧰 4. Container Inspection & Management

```bash
# Inspect container details
docker inspect <container_id>

# Show container resource usage (CPU, memory, etc.)
docker stats

# View container's process list
docker top <container_name>

# Copy files from container to host
docker cp <container_id>:/path/in/container /path/on/host

# Copy files from host to container
docker cp /path/on/host <container_id>:/path/in/container
```

---

## 🌐 5. Networking Commands

```bash
# List all Docker networks
docker network ls

# Create a new network
docker network create <network_name>

# Inspect a network
docker network inspect <network_name>

# Connect a container to a network
docker network connect <network_name> <container_name>

# Disconnect a container from a network
docker network disconnect <network_name> <container_name>

# Remove a network
docker network rm <network_name>

# Remove all unused networks
docker network prune
```

---

## 💾 6. Volumes and Data Persistence

```bash
# List all volumes
docker volume ls

# Create a new volume
docker volume create <volume_name>

# Inspect a volume
docker volume inspect <volume_name>

# Mount a volume to a container
docker run -d -v <volume_name>:/path/in/container <image_name>

# Bind mount a local directory
docker run -d -v /local/path:/container/path <image_name>

# Remove a volume
docker volume rm <volume_name>

# Remove all unused volumes
docker volume prune
```

---

## 🧩 7. Docker Compose

```bash
# Build and start services
docker-compose up --build

# Start services in detached mode
docker-compose up -d

# Stop services
docker-compose down

# Stop services and remove volumes
docker-compose down -v

# View running services
docker-compose ps

# Restart services
docker-compose restart

# View logs
docker-compose logs -f

# Execute a command inside a service container
docker-compose exec <service_name> /bin/bash
```

---

## 🚀 8. Image Publishing (Docker Hub)

```bash
# Login to Docker Hub
docker login

# Tag your image before pushing
docker tag <local_image> <dockerhub_username>/<repo_name>:<tag>

# Push image to Docker Hub
docker push <dockerhub_username>/<repo_name>:<tag>

# Pull image from Docker Hub
docker pull <dockerhub_username>/<repo_name>:<tag>
```

---

## 🧹 9. Cleanup Commands

```bash
# Remove all stopped containers, unused images, and networks
docker system prune

# Remove everything including volumes
docker system prune -a --volumes

# Check disk usage by Docker
docker system df
```

---

## 🧠 10. Troubleshooting Commands

```bash
# Check logs of Docker daemon
sudo journalctl -u docker.service

# Restart Docker service (Linux)
sudo systemctl restart docker

# Verify container networking
docker exec -it <container_name> ping <other_container_name>

# Verify Mongo connection inside container
docker exec -it <container_name> mongo --host mongo --username admin --password <password>
```

---

## 👨‍💻 Author

Sam Khera
