# Jupyter

This Wiki provides a guide to setting up and running **Jupyter Notebook** inside a docker container


---

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

---

## Installation

### To install Jupyter in the Dockerfile provided, follow these steps:


**1. Add Jupyter to ```requirements.txt```**

Make sure to add Jupyter to your `requirements.txt` file so that it gets installed with the other Python packages:

```bash
jupyter
ipykernel
```
![image](https://github.com/user-attachments/assets/b543bcfa-861c-4512-b724-61ba652f341b)

2. Check dependencies:

![image](https://github.com/user-attachments/assets/42b8b123-fd79-4502-82c7-222ebdcb2eaa)
- This specifies the base image for the Docker container. It uses the python:3.11-slim image, which is a lightweight version of Python 3.11.
- ```WORKDIR /app``` this sets the working directory inside the Docker container to ```/app.```
- ```RUN apt-get update && apt-get install -y wget``` : This line uses the RUN command to execute shell commands during the Docker build process.
- ```apt-get update```: Updates the list of available packages and their versions, ensuring that the container has access to the latest package information.
- ```apt-get install -y wget```: Installs the wget package, a tool used to download files from the web. The -y flag automatically answers "yes" to any prompts, making the installation process non-interactive.



**3. Modify the Dockerfile:** To install Jupyter, you need to ensure that it's included in the environment setup.

- Copy requirements into the docker by following command

![image](https://github.com/user-attachments/assets/6c1170c8-f064-4580-b7a9-c7742f7dd9f5)

```bash
COPY requirements.txt /app/requirements.txt
```
- This is a Docker instruction used to copy files from the host machine (the machine where you're building the Docker image) into the Docker container
- ```requirements.txt``` : This is the source file located on your host machine. It typically lists all the Python packages and dependencies that need to be installed in the container
- ```/app/requirements.txt```: This is the destination path inside the Docker container where the ```requirements.txt``` file will be placed. 

4. Install Jupyter to docker by using following commands
![image](https://github.com/user-attachments/assets/bdad4af2-1784-423d-ab91-872899f11368)

- This line installs Jupyter Notebook along with the required IPython kernel inside the Docker container

- ```RUN```: This Docker instruction is used to execute commands in the container during the build process.
- ```/bin/bash -c```: This ensures that the command is run in a Bash shell. The ```-c``` option tells Bash to execute the following command string.
- ```source ~/.bashrc```: This reloads the environment variables from the .bashrc file, which may contain necessary paths or environment settings for the container. It makes sure that the current shell has access to all the configurations that were set up earlier.
```mamba install```: ```mamba``` is a fast package manager (similar to conda). This command installs the necessary packages inside the environment. It’s faster and more efficient than ```conda``` but works similarly.
- ```-c conda-forge```: This tells ```mamba``` to download and install the packages from the ```conda-forge channel```, which is a widely-used repository for Python and data science tools. It’s a trusted source for getting Jupyter and other related packages.
- ```jupyter``` : This is the main Jupyter Notebook application, which provides a web-based interface for writing and running Python code interactively.
- ```ipykernel```: This package provides the IPython kernel, which allows Jupyter to run Python code in the notebooks. Without it, Jupyter won’t be able to execute Python code

## 
### 
# Configuration

## **Steps to configure Jupyter in the Dockerfile:**
1. Environment activation:

- The environment path is set to include ```team3_env.```

- The activation command is appended to ```.bashrc``` to activate the environment
![image](https://github.com/user-attachments/assets/2104e508-2c52-4068-9e8a-50a09ba9bdb9)

2. Jupyter configuration: 

- Creates a directory at ```/root/.jupyter.``` The ```-p``` option ensures that no error is thrown if the directory already exists, and it will also create any necessary parent directories
- This appends a configuration line to the ```jupyter_notebook_config.py``` file that allows the Jupyter notebook to be run as the root user


![image](https://github.com/user-attachments/assets/f55dbbaa-8065-4834-b241-9fca09e7f15d)


The config lines ensure Jupyter is accessible from outside the container that it runs on port ```6004```, and that the browser doesn't auto-open 

![image](https://github.com/user-attachments/assets/392fe41f-b163-4ade-99f5-fd8df6899d12)


This command modifies the Jupyter Notebook configuration to set the logging level for the application

# Implementation

Jupyter implementation

![image](https://github.com/user-attachments/assets/f4aa7e17-50bb-4945-8983-c7c370c9fd8e)

- The line ensures that JupyterLab and Jupyter Notebook are implemented in the specified Conda environment ```(team3_env).```

![image](https://github.com/user-attachments/assets/d7b7d75a-e323-4ddf-be6e-d9aad5fba152)

- These steps collectively set up Jupyter notebook within a conda environment in the docker container

##
###

# Usage

**Usage of Jupyter in the docker file:**

![image](https://github.com/user-attachments/assets/853406f1-8959-4c86-bca6-4279ba436571)


- This line uses to start the Jupyter Notebook server when the container runs, providing an interactive coding environment.

```bash
docker build -t team3-app .
```
- The command docker build -t team3-app . is used to build a docker image

```bash
docker run -p 83:83 -p 5003:5003 -p 6003:6003 team3-app
```
- The command is used to create and start a container from the ```team3-app``` docker image

![image](https://github.com/user-attachments/assets/aa7cbae7-7101-40fd-8676-fe0bb79ae433)


- **Accessing jupyter notebook:** Open your web browser and navigate to http://localhost:6003.


##
###

# Troubleshooting

## Common Issues and Troubleshooting Steps

1. **Jupyter notebook not starting:**
If Jupyter Notebook fails to start, there are several possible causes. Here are some troubleshooting steps:

- Check logs: Review the terminal output when starting the container for any error messages related to Jupyter
- Verify CMD: Ensure that the command to start Jupyter Notebook is correctly specified in the Dockerfile

![image](https://github.com/user-attachments/assets/55d2b9ed-fb17-43d9-a99e-75a7e7643f87)

2. **Unable to access jupyter in browser:**
If you cannot access Jupyter Notebook from your browser, try the following steps:

- Check port exposure: Ensure that port ```6003``` is exposed and mapped correctly in your Docker run command
- Firewall settings: Ensure that no firewall rules are blocking access to port ```6003```
- IP address: Verify that you are using the correct IP address (or localhost if running locally)

3. **Kernel not starting:**
- Check installed kernels: Ensure that the necessary Python kernel is installed in the Conda environment. You can install it using:
```bash
mamba install ipykernel
```
- Recreate kernel: If there are issues with the existing kernel, recreate it:

![image](https://github.com/user-attachments/assets/cedc90dd-e428-401e-a084-6c993ee1e662)



4. **Package installation errors:**
- Requirements file: Ensure the ```requirements.txt``` file is present and correctly specified. Any missing packages might lead to runtime errors.
- Dependency conflicts: Check for any dependency conflicts in the installed packages. Consider specifying compatible versions in the ```requirements.txt```

5. **Configuration issues:**
- Jupyter config file: If Jupyter fails to start with the desired configurations, check the generated configuration file at for any misconfigurations.
```bash
/root/.jupyter/jupyter_notebook_config.py
``` 
- Re-generate configuration: If necessary, re-generate the Jupyter configuration and ensure it contains the correct settings.
##
###



