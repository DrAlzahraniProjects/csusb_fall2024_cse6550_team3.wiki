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



**3. Modify the Dockerfile:** To install Jupyter, you need to ensure that it's included in the environment setup. Here's the part of the Dockerfile you need to modify:

- Copy requirements into the docker by following command

-4. Install jupyter to docker by using following commands
![image](https://github.com/user-attachments/assets/bdad4af2-1784-423d-ab91-872899f11368)


## 
### 
# Configuration

## **Steps to configure Jupyter in the Dockerfile:**
1. Environment activation:

- The environment path is set to include ```team3_env.```

- The activation command is appended to .bashrc to activate the environment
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


![image](https://github.com/user-attachments/assets/aa7cbae7-7101-40fd-8676-fe0bb79ae433)


**Accessing jupyter notebook**: Open your web browser and navigate to http://localhost:6003.

##
###

# Usage

**Usage of Jupyter in the docker file:**

![image](https://github.com/user-attachments/assets/853406f1-8959-4c86-bca6-4279ba436571)


- This line uses to start the Jupyter Notebook server when the container runs, providing an interactive coding environment.
- **Environment path:**
Ensures that the Jupyter Notebook runs using the Python environment set up by Mamba, utilizing the specific packages installed in the Conda environment
- **Python environment variables:**
```ENV PYTHONUNBUFFERED=1``` Ensures that Python output is sent straight to the terminal without being buffered. This is useful for logging.
```ENV PYTHONDONTWRITEBYTECODE=1``` Prevents Python from writing ```.pyc``` files to disk, which can save space and is often unnecessary in containerized environments.
##
###

# Troubleshooting

## Common Issues and Troubleshooting Steps

1. **Jupyter notebook not starting:**
- Check logs: Review the terminal output when starting the container for any error messages related to Jupyter
- Ensure correct CMD: Verify that the command to start Jupyter Notebook is correctly specified in the Dockerfile

![image](https://github.com/user-attachments/assets/55d2b9ed-fb17-43d9-a99e-75a7e7643f87)



2. **Unable to access jupyter in browser:**
- Check port exposure: Ensure that port ```6004``` is exposed and mapped correctly in your Docker run command.
- Firewall settings: Make sure no firewall rules are blocking access to port ```6004.```
- IP address: Confirm that you are using the correct IP address (or localhost if running locally) to access Jupyter.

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



