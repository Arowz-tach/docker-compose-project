# Docker Compose Project — Multi-Container Application

## What I Built
Ran a multi-container application using Docker Compose
— an Nginx web server and MySQL database running
together with a single command.

## Tools Used
- Docker Desktop
- Docker Compose
- Git Bash
- Nginx + MySQL

## The docker-compose.yml Structure
Two services defined in one file:

Service 1 — webserver:
  Image: nginx:latest
  Port: 8080:80
  Volume: ./html mounted to nginx html folder

Service 2 — database:
  Image: mysql:8.0
  Port: 3306:3306
  Environment Variables:
    MYSQL_DATABASE: devopsdb
    MYSQL_USER: riliwan
    MYSQL_PASSWORD: mypassword123

## Commands Used
docker compose up -d       → start all containers
docker compose ps          → check status
docker compose logs        → view all container logs
docker compose down        → stop all containers

## Key Results
✅ Nginx serving custom HTML at localhost:8080
✅ MySQL database created automatically (devopsdb)
✅ MySQL user riliwan created automatically
✅ Both containers on same Docker network
✅ MySQL data persisted in named volume

## Key Lessons
- Docker Compose manages multiple containers as one app
- One docker-compose.yml replaces multiple docker run commands
- depends_on ensures database starts before web server
- Named volumes persist database data across restarts
- docker compose logs shows ALL container logs at once

## DevOps Connection
This is exactly how production apps are structured:
web server + database + cache all running as separate
containers managed together. AWS ECS and Kubernetes
use the same multi-container concept at scale.
