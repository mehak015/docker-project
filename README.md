# DevOps Internship Project 4

## Project Name
Containerize an Application Using Docker

## Objective
Containerize a web application using Docker and deploy it inside a container.

## Tools Used
- Docker
- Nginx
- HTML
- Ubuntu / WSL
- GitHub

## Steps Performed
1. Created application file
2. Created Dockerfile
3. Built Docker image
4. Ran Docker container
5. Verified application

## Commands Used

docker build -t docker-project .

docker run -d -p 8080:80 --name mycontainer docker-project

docker ps

## Outcome
Application successfully deployed using Docker container.
