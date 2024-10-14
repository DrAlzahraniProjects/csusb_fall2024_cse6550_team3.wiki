## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
## Installation

## 1.1 Docker and Mamba Overview
Docker is a platform that allows developers to package applications into containers. These containers include the application code, system libraries, and runtime dependencies, ensuring that the application behaves consistently across various environments. This containerization eliminates "it works on my machine" issues by standardizing the environment.

In this guide, we leverage Docker to containerize a Python application using Mambaforge, a version of Miniforge that uses Mamba for managing Python environments. Mamba is a fast package manager that helps install, resolve, and manage dependencies in Python projects more efficiently than Conda.

## 1.2 Prerequisites
Before you begin, make sure the following tools are installed on your system:

Docker: Docker must be installed and running on your machine. You can verify the installation by running:
```
docker --version
```
If you don’t have Docker installed, follow the official installation instructions from Docker’s website.

Text Editor: You will need a text editor like Visual Studio Code, Sublime Text, or even a basic editor like Nano to create and modify the Dockerfile and related scripts.
Basic Knowledge of Docker and Python: A working knowledge of Python and Docker is recommended for understanding the steps in this guide.
## 1.3 Installing Docker
To install Docker on your system:

Linux: You can install Docker on most Linux distributions by running:
```
sudo apt update
sudo apt install docker.io
```
After installation, start Docker with:
```
sudo systemctl start docker
```
Windows and macOS: Docker Desktop is available for both Windows and macOS. You can download it from Docker’s official website.
After installation, you can verify that Docker is running by opening a terminal and typing:
```
docker --version
```
## 1.4 Installing Mamba
Mambaforge is a distribution of Miniforge that uses Mamba, a faster alternative to Conda. To integrate Mamba into Docker, you don't need to install it on your local machine; the Dockerfile will handle the installation. However, understanding how Mamba works will help you debug any issues later.

If you wish to install Mamba locally to experiment before creating the Docker container, you can do so with the following steps:

Linux and macOS:
```
wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh
bash Mambaforge-Linux-x86_64.sh
```
Follow the prompts to complete the installation.
Windows: You can use the Windows Subsystem for Linux (WSL) to install Mambaforge as you would on a Linux machine.
# Configuration

## 2.1 Creating the Dockerfile
The Dockerfile is the script that Docker uses to build the image. In this project, the Dockerfile installs Python 3.11, system dependencies, and Mambaforge. The following is an overview of the steps involved in configuring the Dockerfile.

### 2.1.1 Choosing the Base Image

In the Dockerfile, we use python:3.11-slim as the base image. Slim images reduce the size of the final Docker image by excluding unnecessary tools and libraries. This leads to faster builds and smaller deployments, which is crucial for cloud applications or services that need to be deployed at scale.
```
FROM python:3.11-slim
```
![image](https://github.com/user-attachments/assets/796ee714-cb03-43ce-8f38-5161316e9cd4)

Why Python 3.11? 
Python 3.11 introduces several performance improvements, such as enhanced error messages, better asynchronous I/O performance, and improved memory management. These improvements make Python 3.11 ideal for modern application development, particularly for data science, web development, and machine learning workloads.

### 2.1.2 Installing System Dependencies

Next, we install the system dependencies required by Mamba, including utilities like wget, bzip2, and ca-certificates for secure downloads.
```
RUN apt-get update && apt-get install -y \
    wget \
    bzip2 \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*
```
![image](https://github.com/user-attachments/assets/f893938b-c4c4-4416-a255-2bc2ac549fd4)

The apt-get update command updates the package lists, while install -y installs the specified packages without prompting for user input. Cleaning up unnecessary files afterward helps keep the image size small.

### 2.1.3 Installing Mambaforge

Mambaforge is installed directly in the Dockerfile. The architecture of the machine (x86_64 or aarch64) is detected automatically, and the appropriate version of Mambaforge is installed:

```
RUN arch=$(uname -m) && \
    if [ "${arch}" = "x86_64" ]; then \
        wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh" -O miniforge.sh; \
    elif [ "${arch}" = "aarch64" ]; then \
        wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-aarch64.sh" -O miniforge.sh; \
    else \
        echo "Unsupported architecture: ${arch}"; \
        exit 1; \
    fi && \
    bash miniforge.sh -b -p /opt/miniforge && \
    rm miniforge.sh
```
![image](https://github.com/user-attachments/assets/4947f789-f903-4527-b70e-56f414008eac)

This script ensures compatibility with different hardware architectures and uses wget to download the Mambaforge installer from Conda-Forge’s official releases. The bash miniforge.sh -b -p /opt/miniforge command installs Mambaforge in /opt/miniforge.

### 2.1.4 Setting Environment Variables

To ensure proper behavior and resource management within the Docker container, a few environment variables are set. These variables ensure that Python logs output in real time and that unnecessary bytecode files (.pyc) aren’t generated.
```
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1
```
![image](https://github.com/user-attachments/assets/2c3b78ac-06a6-47dd-b974-5ae95578a4d5)

DEBIAN_FRONTEND=noninteractive: Prevents any apt-get prompts during installation, which is crucial for automated builds.
PYTHONUNBUFFERED=1: Forces Python to flush outputs immediately, helping to capture logs in real time.
PYTHONDONTWRITEBYTECODE=1: Prevents the creation of .pyc files, reducing the number of files written to the container’s file system.
# Implementation

## 3.1 Setting Up the Python Environment
Once Mambaforge is installed, the next step is to create a Python environment where the application's dependencies will be installed. Using isolated Python environments ensures that dependencies do not conflict with the system’s Python packages.

```
RUN mamba create -n team3_env python=3.11 -y
```
![image](https://github.com/user-attachments/assets/c2be99f6-77be-494c-a88b-511d140ddbc6)

This command creates a new environment named team3_env with Python 3.11. Mamba installs Python in this isolated environment, ensuring that any additional dependencies installed later will not interfere with other projects.

## 3.2 Managing Python Dependencies
Managing dependencies in a containerized environment requires careful attention to version control. In the next step, the Dockerfile copies the requirements.txt file into the container and uses Mamba to install the listed dependencies.
```
COPY requirements.txt /app/requirements.txt
RUN mamba install --yes --file /app/requirements.txt && mamba clean --all -f -y
```
![image](https://github.com/user-attachments/assets/03942bb6-6475-4d34-86d8-6977b08d4218)

COPY requirements.txt /app/requirements.txt: Copies the requirements.txt file (which contains all Python dependencies) from the host machine into the container.
mamba install --file /app/requirements.txt: Installs the dependencies specified in the requirements.txt file. The --yes flag automatically accepts any prompts during installation.
mamba clean --all -f -y: Cleans up all cached files and metadata to reduce the image size, which is crucial for optimized deployment.
## 3.3 Exposing Application Ports
If the Python application is a web service (for example, a Flask or Streamlit application), you need to expose the appropriate port to ensure that the application can be accessed externally.
```
EXPOSE 5003
```
![image](https://github.com/user-attachments/assets/c6ef4d9d-f293-4216-9973-aaf179906990)

In this example, port 5003 is exposed because Streamlit, by default, serves applications on port 5003. Depending on your application, you may need to expose different ports.

# Usage

## 4.1 Building the Docker Image
To build the Docker image based on the Dockerfile you’ve created, use the following command:

```
docker build -t team3-app .
```
![image](https://github.com/user-attachments/assets/503345cc-a0b8-4035-9224-a0787dbcb6d5)

-t team3-app: Tags the image with the name team3-app.
The . at the end indicates the current directory as the build context, meaning Docker will use the current folder to locate the Dockerfile and other required files.
### 4.1.1 Using Docker Build Cache

Docker builds images in layers, and each command in the Dockerfile creates a new layer. Docker caches these layers, so subsequent builds can reuse the layers that haven't changed. To take advantage of this caching mechanism, order your commands in the Dockerfile from the least likely to change (e.g., installing dependencies) to the most likely to change (e.g., copying source code).

This way, when you modify your application’s code, Docker will only need to rebuild the later layers, speeding up the build process.

## 4.2 Running the Docker Container
Once the image has been built, you can run it using the following command:
```
docker run -d -p 5003:5003 team3-app
```
![image](https://github.com/user-attachments/assets/fa50c58e-f1d9-45ab-9a7b-333b616389b0)

-d: Runs the container in detached mode, meaning it will run in the background.
-p 5003:5003: Maps port 5003 on the host machine to port 5003 in the container. This allows you to access the application running inside the container by visiting http://localhost:5003.
4.3 Managing Docker Containers
Docker provides various commands for managing running containers, including starting, stopping, and removing containers.

To list running containers:
```
docker ps
```
To stop a running container:
```
docker stop <container_id>
```
To remove a stopped container:
```
docker rm <container_id>
```
# Troubleshooting

## 5.1 Common Dockerfile Errors
When building a Docker image, several common errors may occur. Below are some issues you might encounter and their possible solutions.

### 5.1.1 permission denied Error

You may encounter a permission denied error when running certain commands inside a Docker container, especially when dealing with file or directory permissions.

Solution: Ensure that files and directories copied into the container have the correct permissions. You can use the chmod command inside the Dockerfile to set appropriate permissions:
```
RUN chmod +x /path/to/script.sh
```
### 5.1.2 unable to locate package Error

This error may occur when the apt-get command cannot find the specified package in the system’s package manager.

Solution: Run apt-get update before attempting to install any packages to ensure that the package lists are up to date:
```
RUN apt-get update && apt-get install -y wget
```
### 5.1.3 command not found Error

This error usually occurs when a command you’re trying to run inside the container isn’t installed or isn’t in the system’s PATH.

Solution: Check the Dockerfile to ensure that all required packages and dependencies are installed and that their executables are in the PATH. You can add directories to the PATH using the ENV directive:
```
ENV PATH=/opt/miniforge/envs/team3_env/bin:$PATH
```
## 5.2 Debugging a Running Container
To debug a running container, you can open an interactive shell inside it using the following command:
```
docker exec -it <container_id> /bin/bash
```
![image](https://github.com/user-attachments/assets/b6267765-ebaa-4f44-a969-03d0a68a60b4)

This allows you to explore the container’s file system, check logs, and manually run commands to diagnose issues.