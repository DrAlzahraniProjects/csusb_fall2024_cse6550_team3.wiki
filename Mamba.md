# Mamba Documentation for Python 3.11, NGINX, and Streamlit Setup

## Table of Contents

1.  [Installation](#installation)
2.  [Configuration](#configuration)
3.  [Implementation](#implementation)
4.  [Usage](#usage)
5.  [Troubleshooting](#troubleshooting)
##  Installation

### Base Image

We begin by using *Python 3.11-slim* as the base image to ensure a lightweight container while providing the necessary Python functionalities.

FROM python:3.11-slim
ENV DEBIAN_FRONTEND=noninteractive

### Set Environment Variables

To prevent Python from writing .pyc files and ensure unbuffered output, the following environment variables are set:

```bash

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1
```

### Install System Dependencies

We install essential system dependencies like wget and nginx to allow file downloads and run the NGINX web server:

```bash
RUN apt-get update && apt-get install -y wget nginx
```
### Install Mambaforge

Depending on the system architecture, *Mambaforge* is installed using the appropriate version based on the system architecture:
```bash

RUN ARCH=$(uname -m) && \
    if [ "$ARCH" = "x86_64" ]; then \
        wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh; \
    elif [ "$ARCH" = "aarch64" ]; then \
        wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-aarch64.sh; \
    else \
        echo "Unsupported architecture: $ARCH" && exit 1; \
    fi && \
    bash Mambaforge-Linux-*.sh -b && \
    rm Mambaforge-Linux-*.sh && \
    apt-get clean
```
    This command fetches the correct Mambaforge installer based on system architecture, installs it in batch mode, and removes the installer file.
## 2. Configuration

### Set Mambaforge in PATH

To make Mambaforge available for all subsequent commands, we add its path to the system’s environment variable:

```bash


ENV PATH="/root/mambaforge/bin:$PATH"
```

### Create a New Python 3.11 Environment

Using *Mamba, we create a new environment called team3_env with **Python 3.11* and clean up cached package data:

```bash


RUN /root/mambaforge/bin/mamba create -n team3_env python=3.11 -y && \
    /root/mambaforge/bin/mamba clean --all -f -y
```

We also update the system’s PATH to ensure that commands are executed within the newly created team3_env environment:

```bash

ENV PATH="/root/mambaforge/envs/team3_env/bin:$PATH"
```

## 3. Implementation

### Activate the Environment

To ensure the environment is activated for any subsequent commands, we append the activation command to the .bashrc file:

```bash

SHELL ["/bin/bash", "-c"]
RUN echo "source /root/mambaforge/bin/activate team3_env" >> ~/.bashrc
```

### Install Python Packages

To install required Python packages into the environment using Mamba, we copy the requirements.txt file into the container and run Mamba:

```bash

COPY requirements.txt /app/requirements.txt
RUN /bin/bash -c "source ~/.bashrc && mamba install --yes --file /app/requirements.txt && mamba clean --all -f -y"
```

This ensures that the packages listed in requirements.txt are installed in the team3_env environment.

----------

## 4. Usage

### NGINX Setup

We copy the *NGINX* configuration file into the container:

```bash

COPY nginx.conf /etc/nginx/nginx.conf 
```

### Streamlit and Exposing Ports

To use *Streamlit* and other services (like Jupyter), we expose the necessary ports:

```bash

EXPOSE 5003
EXPOSE 6003
```

This ensures that services run on the appropriate ports, such as *5003* for Streamlit.

### Running the Application

Finally, we set the entry point to execute the application using Python:

```bash

ENTRYPOINT ["python"]
CMD ["app.py"]
```

The app.py file runs *Streamlit* or any other service configured in the application, ensuring it runs on the appropriate port.

----------

## 5. Troubleshooting

### Mambaforge Installation Issues

If *Mambaforge* installation fails, check the system architecture. *Mambaforge* supports the following architectures:

-   *x86_64* for AMD64 systems
-   *aarch64* for ARM-based systems

Make sure your Docker image is built on supported hardware. If you're unsure of the architecture, use the following command inside the Dockerfile to confirm:

```bash

RUN uname -m 
```

### Python Packages Not Installing

If there are issues installing packages from requirements.txt, make sure the file is properly formatted and contains valid package names. You can troubleshoot by entering the container and manually installing the packages:

```bash

docker exec -it <container_name> /bin/bash
source /root/mambaforge/bin/activate team3_env
mamba install --yes --file /app/requirements.txt
```
