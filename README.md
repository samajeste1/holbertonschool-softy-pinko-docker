# Docker Project - Softy Pinko

This project demonstrates Docker containerization concepts including:
- Creating Docker images with Dockerfiles
- Setting up Flask API servers
- Configuring Nginx for static content serving
- Using Docker Compose for multi-container applications
- Implementing reverse proxy and load balancing

## Tasks

### Task 0 - Basic Docker Image
A simple Docker image based on Ubuntu that echoes "Hello, World!"

### Task 1 - Back-end
Flask API server running on port 5252

### Task 2 - Front-end
Nginx server serving static content on port 9000

### Task 3 - Connecting Front-end and Back-end
Integration of front-end with back-end using CORS

### Task 4 - Docker Compose
Multi-container setup using docker-compose.yml

### Task 5 - Proxy Server
Nginx reverse proxy routing traffic to front-end and back-end

### Task 6 - Horizontal Scaling
Load balancing with multiple API server instances

## Usage

```bash
# Build and run with Docker Compose
cd task6
docker-compose build
docker-compose up --scale back-end=2
```

## Author
Holberton School Project
