For your textbook chatbot project, you can explore how to use NeMo Guardrails to enhance the chatbot's capabilities. Here's a summary of how to integrate it into your GitHub project

# Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
---

## Installation
### Prerequisites:
- Install Python 3.12 to avoid compatibility issues
```bash
FROM python:3.12-slim
ENV DEBIAN_FRONTEND=noninteractive
```
<img width="492" alt="Screenshot 2024-10-13 at 12 36 36 PM" src="https://github.com/user-attachments/assets/11452c74-70bc-4230-8b87-eb8d57faedbe">

- Check the git is installation
```bash
git --version
```
<img width="561" alt="Screenshot 2024-10-13 at 1 47 32 PM" src="https://github.com/user-attachments/assets/afc95fdc-54e9-4ca7-a43c-59de72b8a0b3">

### Steps:
- Clone the project repository:
```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.git
```
<img width="570" alt="Screenshot 2024-10-13 at 12 41 02 PM" src="https://github.com/user-attachments/assets/f429a2a6-8387-4bcc-b76d-dd998bf010a4">

- Install the required dependencies: 
```bash
RUN apt-get update && apt-get install -y \
	wget \
	bzip2 \
	ca-certificates \
	build-essential \
	cmake \
	&& rm -rf /var/lib/apt/lists/*
```
<img width="502" alt="Screenshot 2024-10-13 at 12 42 36 PM" src="https://github.com/user-attachments/assets/e7523493-9d4f-4c73-88bf-ae7c8c24d343">

- Install NeMo and other dependencies:
```bash
pip3 install 'nemo_toolkit[all]'
```
<img width="570" alt="Screenshot 2024-10-13 at 12 44 52 PM" src="https://github.com/user-attachments/assets/34265ba4-29c7-409d-a979-f07302660bc5">

## Configuration
- Set Environment Variables Set environment variables for NeMo Guardrials
``` bash
ENV NEMO_DATA_PATH=/data
```
<img width="391" alt="Screenshot 2024-10-13 at 1 17 15 PM" src="https://github.com/user-attachments/assets/b71a7007-7aa7-4120-80a7-e3c4fcbf983d">

## Implementation
- Create Directory Structure Create directories for data storage and configuration:
```bash
RUN mkdir -p /data /app
```
<img width="508" alt="Screenshot 2024-10-13 at 1 21 48 PM" src="https://github.com/user-attachments/assets/36e1d653-a853-4d6d-a42d-3ac4964f1b7f">

- Copy Configuration Files If you have configuration files for NeMo Guardrails, copy them into the container:
```bash
COPY config.yaml /app/config.yaml
````
<img width="581" alt="Screenshot 2024-10-13 at 1 28 34 PM" src="https://github.com/user-attachments/assets/c866509f-e46a-4075-8d29-e9274b2c042a">

## Usage
- using NeMo Guardrails Depending on the model and job, use a command similar to the one below to launch NeMo Guardrails.
```bash
python -m nemo.collections.asr.models.automatic_speech_recognition --config-path /app/config.yaml
```
<img width="862" alt="Screenshot 2024-10-13 at 1 32 21 PM" src="https://github.com/user-attachments/assets/825b5cc1-a302-41d3-ac3e-0b1be93b749e">

- Expose necessary ports (eg: 5003)
```bash
Expose 5003
```
<img width="570" alt="Screenshot 2024-10-13 at 1 38 03 PM" src="https://github.com/user-attachments/assets/cd47c7fb-5f08-466f-beb7-d68f3a1f8acf">

- Launching the Program To use Python to run your application

<img width="523" alt="Screenshot 2024-10-13 at 1 40 23 PM" src="https://github.com/user-attachments/assets/82e42b23-939e-4be7-8211-3937182fa044">

# Troubleshooting
- NeMo Installation Issues If you face issues with NeMo installation, check for package conflicts and permissions:
```bash
pip check
```
- Examining the Installed Libraries Import the library and access the container to confirm that NeMo is installed correctly:
```bash
docker exec -it <container_name> /bin/bash
python -c "import nemo"
```


