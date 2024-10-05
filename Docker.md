## Dockerfile Documentation
## Table of Contents
1.⁠ ⁠[Installation](#installation)

2.⁠ ⁠[Configuration](#configuration)

3.⁠ ⁠[Implementation](#implementation)

4.⁠ ⁠[Usage](#usage)

5.⁠ ⁠[Troubleshooting](#troubleshooting)

  

## Installation

### Prerequisites
•⁠  ⁠*OS Requirements*: Docker supports macOS, Linux, and Windows.
•⁠  ⁠*System Requirements*:
  - Minimum 4 GB RAM
  - CPU: 64-bit processor

### Steps for Installation

#### macOS:
•⁠  ⁠Download Docker Desktop from [Docker Hub](https://hub.docker.com/editions/community/docker-ce-desktop-mac).
•⁠  ⁠Open the ⁠ .dmg ⁠ file and drag the Docker icon to the Applications folder.
•⁠  ⁠Launch Docker from Applications.

Verify Installation:
```
docker --version
```
 ⁠
Linux:
Update your package index:

```
sudo apt-get update
```

Install Docker using APT:
```
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
 ⁠
Verify Installation:
```
docker --version
```
 ⁠
Windows:
Download Docker Desktop from Docker Hub.
Follow the installer’s instructions.
Verify Installation:
```
docker --version
```
## Configuration
macOS and Windows:
Docker Desktop allows you to configure memory and CPU limits from the Preferences/Settings section.
Go to Preferences/Settings > Resources to allocate memory, CPU, and disk space as needed.
Linux:
Configure Docker daemon by editing the /etc/docker/daemon.json file.
Example:
```
{
  "log-level": "info",
  "storage-driver": "overlay2",
  "data-root": "/mnt/docker-data"
}
```
Restart Docker:
```
sudo systemctl restart docker
```
Network Configuration:
By default, Docker uses a bridge network. You can also configure a custom network.
Create a custom network:
```
docker network create my_network
```
Use the custom network in containers:
```
docker run --network my_network my_container
```
## Implementation
Creating a Dockerfile
The Dockerfile defines how your application runs inside a container. Here's an example for a Python application:
![image](https://github.com/user-attachments/assets/6d424693-98b7-4fea-93eb-9485ade7abb0)⁠
```
# Use an official Python runtime as a base image
FROM python:3.9-slim

# Set the working directory
WORKDIR /app

# Copy the current directory contents into the container
COPY . .

# Install the dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Make port 80 available to the outside world
EXPOSE 5003

# Run the application
CMD ["python", "app.py"]
```
Building and Running Containers
Build the image:
```
docker build -t team3-app .
```
![image](https://github.com/user-attachments/assets/9ab4199e-fab5-46cc-a00b-ced6e28c5c3a)
```
docker run -d -p 5003:5003 team3-app
```
![image](https://github.com/user-attachments/assets/c5d6e8f0-24cb-42a7-8691-a6909af77ddc)

Can confirm the docker container running in docker app

![image](https://github.com/user-attachments/assets/d0e44edc-83d3-410a-98cf-98633fa878a2)

Sample docker-compose.yml:
⁠```
version: '3'
services:
  web:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/code
    depends_on:
      - redis
  redis:
    image: "redis:alpine"
 ⁠```
Run it with:

```
docker-compose up
```
## Usage
Basic Commands:
List running containers:


```
docker ps
```
![image](https://github.com/user-attachments/assets/62cef791-5677-49ac-82e7-fd2a1413d753)Stop a container:


```
docker stop <container_id>
```
![image](https://github.com/user-attachments/assets/6db0e6a5-2f7b-48a8-90c1-a89c76f36ee3)Remove a container:
```
docker rm <container_id>
```
![image](https://github.com/user-attachments/assets/815f638c-8669-4faa-ac93-2203208db1f1)List images:

```
docker images
```
![image](https://github.com/user-attachments/assets/09988cda-67fc-4ff7-903a-5b546f63e7ac)Remove an image:
```
docker rmi <image_id>
```
![image](https://github.com/user-attachments/assets/b7ae28a8-c03d-4cc5-88a7-1a16cd3b536f)

Accessing a Running Container
To access a shell inside a running container:
```

docker exec -it <container_id> /bin/bash
```
Logging
View logs of a running container:

```
docker logs <container_id>
```
## Troubleshooting
Common Issues:
Docker Daemon Not Starting:

Check if Docker is running:
```
sudo systemctl status docker
```
Start the Docker service:
```
sudo systemctl start docker
```
Permission Issues:

If you encounter permission issues when running Docker without sudo, add your user to the docker group:
```
sudo usermod -aG docker $USER
```
Restart your system after running the above command.
Container Not Starting:

Check the logs for error messages:
```
docker logs <container_id>
```
Inspect the container for issues:
```
docker inspect <container_id>
```
Network Issues:

If containers are unable to communicate, ensure they are on the same network:
```
docker network ls
```
![image](https://github.com/user-attachments/assets/8b8ec662-2392-47a8-b18f-48e4d7d5e2a8)docker network inspect <network_name>

Image Build Failing:

Verify the Dockerfile for syntax errors and ensure all dependencies are correctly specified.
Build the image with verbose logging for more details:
```
docker build --progress=plain -t <image_name> .
```