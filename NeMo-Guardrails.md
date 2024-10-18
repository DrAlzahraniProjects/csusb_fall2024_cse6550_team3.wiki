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
Our Docker container's base image is ```Python 3.11-slim```. Specifically designed for reduced sizes and quicker performance, this lightweight image is based on the official Python images.
```bash
FROM python:3.12-slim
ENV DEBIAN_FRONTEND=noninteractive
```
<img width="492" alt="Screenshot 2024-10-13 at 12 36 36 PM" src="https://github.com/user-attachments/assets/4297fe70-e356-4da7-8596-b7051445f329">

**Figure 1: The base image python:3.11-slim used for the Docker container.**
> - The python:3.10-slim is a lightweight version of the official Python Docker image. It's designed to be minimal, containing only the essential packages required to run Python, making it suitable for smaller applications or environments where space is a concern.

- To check if Git is installed on your system and to confirm its version, you can run the following command in the terminal.
```bash
git --version
```
<img width="564" alt="Screenshot 2024-10-11 at 1 37 22 PM" src="https://github.com/user-attachments/assets/1768f3ec-48d5-49a0-9650-393cff8b0052">

**Figure 2: Git Installation**

### Steps:
- Clone the project repository:
```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.git
```
<img width="570" alt="Screenshot 2024-10-13 at 12 41 02 PM" src="https://github.com/user-attachments/assets/a9b0d752-9f20-4fe3-af37-f5dcd79317c4">

**Figure 3: Cloning the git repository**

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
<img width="502" alt="Screenshot 2024-10-13 at 12 42 36 PM" src="https://github.com/user-attachments/assets/91f12937-bc91-4284-9a7f-ac53e566b09c">

**Figure 4: Installing system dependencies using apt-get in the Docker container.**

**apt-get update && apt-get install**
- **Apt-get update:** The list of available packages and their versions is updated by this command using the system's specified repositories. To make sure you are obtaining the most recent versions of the packages accessible in the repositories, it is imperative that you use this command prior to installing any packages. A speedier installation procedure and fewer possible conflicts with already installed software are ensured by retrieving the most recent package information, which also helps avoid problems that might result from out-of-date dependencies. You may also keep up with any security updates and improvements for the packages you use by using this command on a frequent basis.
- **Apt-get install -y wget:** The -y option ensures that the command runs without human intervention by automatically responding "yes" to any prompts during installation. For automated programs where user contact is impractical, this is very helpful. With support for HTTP, HTTPS, and FTP protocols, wget is a tool for getting files from the internet. It is a vital tool for retrieving files needed for your application or environment setup since it is frequently used to get datasets or other resources during the build process. Wget is flexible for effectively downloading complicated file structures or big datasets since it can also manage recursive downloads and restart interrupted downloads.


- We install the NeMo toolkit and all of its dependencies once the base image and system requirements are set up:
```bash
pip3 install 'nemo_toolkit[all]'
```
<img width="570" alt="Screenshot 2024-10-13 at 12 44 52 PM" src="https://github.com/user-attachments/assets/42617976-5a45-4fac-9e5c-5ef3aad40088">

**Figure 5: Installing the NeMo toolkit and its dependencies using pip.**

**How to Use the NeMo Toolkit:**
**What is NeMo?**
- NVIDIA created the open-source NeMo (NVIDIA Neural Modules) toolbox, which offers parts for creating conversational AI models. It is appropriate for a number of applications, such as text-to-speech synthesis, natural language processing (NLP), and voice recognition, since it makes it simple for users to create, train, and implement models.
**Why is NeMo Beneficial?**
- Because of NeMo's modular architecture, users may build sophisticated models without having to start from scratch by combining different parts, such encoders and decoders. Users may save a significant amount of time and computing resources by fine-tuning the pre-trained models included in the toolbox for their particular applications.

## Configuration
- Once the required software has been installed, we must set up our environment for best performance. Setting up environment variables that NeMo Guardrails will use during runtime is one of the initial tasks.
``` bash
ENV NEMO_DATA_PATH=/data
```
<img width="391" alt="Screenshot 2024-10-13 at 1 17 15 PM" src="https://github.com/user-attachments/assets/8f50a4f5-1e24-484d-9ed8-f658ed9c12f7">

**Figure 6: Setting environment variables for NeMo, specifying the data path.**

**Importance of Environment Variables**
**NEMO_DATA_PATH:** This variable specifies the path where the data used by NeMo will be stored. By setting this variable, you help the toolkit locate the necessary datasets and files during model training and evaluation.

**Additional Environment Variables**
- In addition to NEMO_DATA_PATH, you might want to define additional environment variables that can enhance the configuration:
```bash
ENV NEMO_MODEL_PATH=/models
ENV NEMO_LOG_LEVEL=INFO
```

- **ENV NEMO_MODEL_PATH:**The directory from which trained models can be loaded or saved is indicated by the variable NEMO_MODEL_PATH. This division facilitates the management of model files by keeping your container's structure orderly.

## Implementation
- Create Directory Structure Create directories for data storage and configuration:
```bash
RUN mkdir -p /data /app
```
<img width="508" alt="Screenshot 2024-10-13 at 1 21 48 PM" src="https://github.com/user-attachments/assets/0c904993-af28-4dd8-b91e-faf8bde6a8e3">

**Figure 7: Creating a structured directory layout for data and application code.**

- Copy Configuration Files If you have configuration files for NeMo Guardrails, copy them into the container:
```bash
COPY config.yaml /app/config.yaml
````
<img width="581" alt="Screenshot 2024-10-13 at 1 28 34 PM" src="https://github.com/user-attachments/assets/0369f0c1-9913-406e-99e2-e11fbcfa2b43">

**Figure 8: Copying configuration files into the container for NeMo.**

## Usage
- using NeMo Guardrails Depending on the model and job, use a command similar to the one below to launch NeMo Guardrails.
```bash
python -m nemo.collections.asr.models.automatic_speech_recognition --config-path /app/config.yaml
```
<img width="862" alt="Screenshot 2024-10-13 at 1 32 21 PM" src="https://github.com/user-attachments/assets/56db7bd9-0378-41a1-a8cf-9c2b286736de">

**Figure 9: Running Nemo guardrails using python.**

- Expose necessary ports (eg: 5003)
```bash
Expose 5003
```
<img width="570" alt="Screenshot 2024-10-13 at 1 38 03 PM" src="https://github.com/user-attachments/assets/bd75b9d3-2d47-4ed6-b3c6-1910eb2f44c8">

**Figure 10: Exposing port 5003 for external access to the application.**

- Launching the Program To use Python to run your application

<img width="523" alt="Screenshot 2024-10-13 at 1 40 23 PM" src="https://github.com/user-attachments/assets/aa3d324e-36b2-4122-842e-bd447662849a">

**Figure 11: Setting the default command for the container to run the ASR model.**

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


