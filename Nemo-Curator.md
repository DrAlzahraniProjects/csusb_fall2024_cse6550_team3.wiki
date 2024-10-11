# Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
---

## Installation

### Base Image
We use `python:3.10-slim` as the base image for a lightweight container:

```
FROM python:3.10-slim
ENV DEBIAN_FRONTEND=noninteractive
```
#Install System Dependencies
Install essential system dependencies:
```
RUN apt-get update && apt-get install -y wget
```
#Install NeMo
Install the NeMo toolkit and its dependencies:

```
RUN pip install nemo_toolkit[all]
```
## Configuration
Set Environment Variables
Set environment variables for NeMo Curator:

```
ENV NEMO_DATA_PATH=/data
```
## ⁠Implementation
Create Directory Structure
Create directories for data storage and configuration:
```
RUN mkdir -p /data /app
```
Copy Configuration Files
If you have configuration files for NeMo Curator (such as model configs), copy them into the container:
```
COPY config.yaml /app/config.yaml
```
## Usage
Running NeMo Curator
Run NeMo Curator by executing a command like the one below, depending on the model and task (e.g., ASR model):

```
python -m nemo.collections.asr.models.automatic_speech_recognition --config-path /app/config.yaml
```
Expose Ports
Expose necessary ports (if you are running a server or API):
```
EXPOSE 5004
```
Running the Application
To execute your application with Python:
```
ENTRYPOINT ["python"]
CMD ["app.py"]
```
## Troubleshooting
NeMo Installation Issues
If you face issues with NeMo installation, check for package conflicts and permissions:
```
pip check
```
Testing Installed Libraries
Verify that NeMo is correctly installed by entering the container and importing the library:

```
docker exec -it <container_name> /bin/bash
python -c "import nemo"
```