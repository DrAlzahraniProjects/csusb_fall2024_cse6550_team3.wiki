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
![image](https://github.com/user-attachments/assets/08a7d869-17ba-4f4f-935e-fa82f1c20a23)

Install System Dependencies

Install essential system dependencies:
```
RUN apt-get update && apt-get install -y wget
```
![image](https://github.com/user-attachments/assets/a88912b0-879f-4539-91f0-e45fb012057f)

#Install NeMo
Install the NeMo toolkit and its dependencies:

```
RUN pip install nemo_toolkit[all]
```
![image](https://github.com/user-attachments/assets/d39e086c-7529-4e4e-9129-828f7daeefaa)

## Configuration
Set Environment Variables
Set environment variables for NeMo Curator:

```
ENV NEMO_DATA_PATH=/data
```
![375927023-6f1c7bdf-3547-4115-be33-4d2c44f9da18](https://github.com/user-attachments/assets/bf8f974e-b62a-4b9e-85ef-b45a6802b483)

## ⁠Implementation
Create Directory Structure
Create directories for data storage and configuration:
```
RUN mkdir -p /data /app
```
![375927078-329c1db5-71bc-4e8c-b884-a5795c4d2db0](https://github.com/user-attachments/assets/b5afdaf3-96b8-4f0e-ae00-b5364f27493f)

Copy Configuration Files
If you have configuration files for NeMo Curator (such as model configs), copy them into the container:
```
COPY config.yaml /app/config.yaml
```
![375927109-e80c6513-8210-4e05-ba4b-24199267e683](https://github.com/user-attachments/assets/a0ed4e86-45f4-4292-9d91-17b9e7c6cc95)

## Usage
Running NeMo Curator
Run NeMo Curator by executing a command like the one below, depending on the model and task (e.g., ASR model):

```
python -m nemo.collections.asr.models.automatic_speech_recognition --config-path /app/config.yaml
```
![375927143-b08565fa-3f70-48a4-a2da-d09b0b8ad98c](https://github.com/user-attachments/assets/c18623cc-b502-4c9f-b735-0cb599222cd2)

Expose Ports
Expose necessary ports (if you are running a server or API):
```
EXPOSE 5003
```
![375927168-8dd6ca15-2355-42e1-aaf8-c0d33ecbbae1](https://github.com/user-attachments/assets/72219aca-0364-4ef7-bce3-127d7dd3accf)

Running the Application
To execute your application with Python:
```
ENTRYPOINT ["python"]
CMD ["app.py"]
```
![image](https://github.com/user-attachments/assets/4ac106b5-9aaf-407f-afc2-b8dcbba40fb3)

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
![image](https://github.com/user-attachments/assets/9d5c5cde-b073-4dac-8c4f-f700e648973d)
