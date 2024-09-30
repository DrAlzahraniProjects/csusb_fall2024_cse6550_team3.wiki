# Docker
Docker is an open platform for developing, shipping, and running applications. 
With Docker, you can manage your infrastructure in the same ways you manage your applications

## Table of Contents

1.  [Installation](#installation)
2.  [Configuration](#configuration)
3.  [Implementation](#implementation)
4.  [Usage](#usage)
5.  [Troubleshooting](#troubleshooting)

----------

## Installation

### Base Image

We begin by using the *Python 3.11-slim* image to keep the container lightweight while providing necessary Python functionalities.
```bash

FROM python:3.11-slim
ENV DEBIAN_FRONTEND=noninteractive
```

### Setting Environment Variables

To prevent Python from writing ⁠ pyc ⁠ files to the disk and to ensure stdout and stderr are unbuffered:
```bash
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1
```

### Install System Dependencies

We install *wget* and *NGINX* for file downloading and web server purposes.
```bash
⁠ RUN apt-get update && apt-get install -y wget && apt-get install -y nginx ⁠ 
```
### Install Mambaforge

We determine the system architecture to download and install the appropriate version of *Mambaforge*.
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

This installs Mambaforge, cleans up the installation file, and ensures the Docker image remains minimal.

----------

## Configuration

### Set Environment Paths for Mambaforge

After installing Mambaforge, we configure the environment to add Mambaforge to the system’s PATH.
```bash
⁠ ENV PATH="/root/mambaforge/bin:$PATH" ⁠ 
```

### Creating and Activating a Python 3.11 Environment

Using *mamba, we create a new environment called ⁠ team3_env ⁠ with **Python 3.11*. We also clean up cache files using ⁠ mamba clean ⁠.

```
RUN /root/mambaforge/bin/mamba create -n team3_env python=3.11 -y && \
    /root/mambaforge/bin/mamba clean --all -f -y
```

We then add the ⁠ team3_env ⁠ environment to the system’s PATH to ensure it is activated for subsequent commands.
```bash

⁠ ENV PATH="/root/mambaforge/envs/team3_env/bin:$PATH" ⁠ 
```

### Installing Python Packages

We copy the ⁠ requirements.txt ⁠ file and install the necessary Python packages into the environment using *mamba*.
```bash

COPY requirements.txt /app/requirements.txt
RUN /bin/bash -c "source ~/.bashrc && mamba install --yes --file /app/requirements.txt && mamba clean --all -f -y"
```

----------

## Implementation

### NGINX Configuration

We copy the NGINX configuration file into the container for the web server setup.
```bash
⁠ COPY nginx.conf /etc/nginx/nginx.conf ⁠ 
```
### Copying Project Files

We copy the entire project directory into the container.
```bash

⁠ COPY . /app ⁠ 
```

### Exposing Ports

We expose the necessary ports for *Streamlit* and *NGINX*.

``` bash
EXPOSE 5003
EXPOSE 6003
```

----------

## Usage

### Running the Application

The following command runs the application using Python:
```bash

ENTRYPOINT ["python"]
CMD ["app.py"]
```

This ensures that the *app.py* script is executed, which could run *Streamlit* or any other application depending on your setup.

The ports *5003* and *6003* are used for *Streamlit* and *Jupyter Notebook* (or any other services).

----------

## Troubleshooting

### Mambaforge Installation Issues

If Mambaforge installation fails, ensure that you are using a supported system architecture:

-   *x86_64* for AMD64 systems
-   *aarch64* for ARM-based systems

You can modify the Dockerfile to manually specify the architecture if needed.

### NGINX Not Starting

If NGINX fails to start, check the *nginx.conf* file for configuration issues. Verify that the file is properly copied into the container by inspecting ⁠ /etc/nginx/nginx.conf ⁠.

Check the NGINX logs inside the container using:

```bash


⁠ docker exec -it <container_name> tail -f /var/log/nginx/error.log ⁠ 

```
### Python Packages Not Installed

If Python packages fail to install, ensure that ⁠ requirements.txt ⁠ is correctly formatted and contains valid package names and versions. You can also run the following command inside the container to manually check for issues:

```bash



docker exec -it <container_name> /bin/bash
source activate team3_env
mamba install --yes --file /app/requirements.txt
```