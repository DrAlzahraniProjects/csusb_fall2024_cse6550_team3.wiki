# Mamba Dockerfile Documentation

## Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

---

## Installation

### Base Image
The Dockerfile uses `python:3.11-slim` as the base image, which provides a minimal, efficient Python 3.11 environment.

```
FROM python:3.11-slim
```
![1](https://github.com/user-attachments/assets/57964f44-14c6-4e13-98a1-c64e4a6a8b15)




Slim Version: This is a lightweight version of Python, ideal for production environments where minimizing image size is important.
System Dependencies
Before installing Mamba, the Dockerfile installs essential system packages using apt-get:

wget: Used to download Mambaforge.
bzip2 and ca-certificates: Necessary for downloading and installing tools securely.
```
RUN apt-get update && apt-get install -y \
    wget \
    bzip2 \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*
```
![image](https://github.com/user-attachments/assets/3a16d808-6074-4b99-961e-1af2e1b538d5)

Mambaforge Installation

The Dockerfile installs Mambaforge based on the system's architecture. It checks whether the system is x86_64 or aarch64, downloads the appropriate version, and installs it.
```
RUN arch=$(uname -m) && \
    if [ "${arch}" = "x86_64" ]; then \
        wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh" -O miniforge.sh; \
    elif [ "${arch}" = "aarch64" ]; then \
        wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-aarch64.sh" -O miniforge.sh; \
    else \
        echo "Unsupported architecture: ${arch}"; \
        exit 1; \
    fi && \
    bash miniforge.sh -b -p /opt/miniforge && \
    rm miniforge.sh
```
![image](https://github.com/user-attachments/assets/c20bc048-e47b-4050-9997-94e6da5ddf2a)

This installs Mambaforge in /opt/miniforge and adds it to the system’s PATH.

## Configuration
Environment Variables
Several environment variables are set to improve the behavior of Python and apt during the build process:

DEBIAN_FRONTEND=noninteractive: Prevents interactive prompts when running apt-get.
PYTHONUNBUFFERED=1: Ensures that Python output is displayed instantly.
PYTHONDONTWRITEBYTECODE=1: Prevents Python from writing .pyc files, saving disk space.
```
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1
```
![image](https://github.com/user-attachments/assets/b8ddbe1f-7b8a-4db4-9884-93553e40061d)

Environment Setup
The Dockerfile creates a new Mamba environment called team3_env with Python 3.11.
```
RUN mamba create -n team3_env python=3.11 -y
```
![image](https://github.com/user-attachments/assets/416161b8-fd02-410c-be80-3def15270632)

Once the environment is created, the Dockerfile changes the shell so that every subsequent command runs inside the team3_env environment.

```
SHELL ["mamba", "run", "-n", "team3_env", "/bin/bash", "-c"]
```
![image](https://github.com/user-attachments/assets/6d1550fd-a883-4d5d-be64-f136a889859d)

Adding Conda Environment to PATH
To ensure that executables from the team3_env environment are available system-wide, the following line is used to add the Conda environment’s bin directory to the system PATH:
```
ENV PATH=/opt/miniforge/envs/team3_env/bin:$PATH
```
![image](https://github.com/user-attachments/assets/b07b129f-4e66-4aef-89ca-9202cea84416)

Explanation:

This ensures that binaries (e.g., python, pip, streamlit) from the team3_env environment are available without needing to specify the full path.

It allows running commands like python app.py or streamlit run directly, without needing to reference /opt/miniforge/envs/team3_env/bin/python.

## Implementation
Setting Up Environment
Once Mambaforge is installed, the Dockerfile creates a Python 3.11 environment:
```
RUN mamba create -n team3_env python=3.11 -y
```
This ensures that your application is isolated in a controlled environment, making it easy to manage dependencies.

Installing Dependencies
The Dockerfile copies the requirements.txt file into the container and uses Mamba to install the Python packages listed there.
```
COPY requirements.txt /app/requirements.txt
RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y
```
![image](https://github.com/user-attachments/assets/93b44a5e-e622-456e-9862-b0f06c203ad7)

Mamba is used here for its faster dependency resolution compared to Conda.

## Usage
Building the Docker Image
To build the Docker image based on the Dockerfile, run the following command:
```
docker build -t team3-app .
```
![373848994-fa1c1a26-d4c1-402b-b264-8d3e91f16f27](https://github.com/user-attachments/assets/c1fcf896-18d4-4a00-a6f1-33cbb69ec53e)



This command will create an image tagged team3-app.

Running the Container
Once the image is built, you can run it with the following command:
```
docker run -d -p 5003:5003 team3-app
```
![373849041-76c35557-dc8a-44bb-a3bc-44628df8ea27](https://github.com/user-attachments/assets/48d1dbf8-6247-4524-8bda-c4950a2b113a)


This command starts the container in detached mode and maps port 5003 of the host to port 5003 of the container (used for Streamlit).

Exposed Ports
Port 5003: Exposes the port for a Streamlit application to the host system.
```
EXPOSE 5003
```
## Troubleshooting
Common Issues
Unsupported Architecture Error:

If the architecture is neither x86_64 nor aarch64, the Dockerfile will exit with an error.
Check the system architecture using uname -m.
Dependency Issues:

If Mamba encounters issues resolving dependencies, ensure that the requirements.txt is correctly formatted and doesn't contain conflicting versions of packages.
Clean the package cache with:
```
mamba clean --all -f -y
```
Package Installation Failures:

If certain packages cannot be installed, check whether they are available from Conda-Forge or in the requirements.txt.
You can manually search for a package using:
```
mamba search <package_name>
```
Streamlit Not Running:

Ensure the correct port is exposed and mapped correctly. Check Streamlit configuration and logs to ensure it's running on the specified port.
You can view container logs using:
```
docker logs <container_id>
```