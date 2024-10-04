# Jupyter

This Wiki provides a guide to setting up and running **Jupyter Notebook** inside a Docker container. Jupyter Notebook is an interactive coding environment useful for data science, teaching, and software development.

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


**2. Modify the Dockerfile:** To install Jupyter, you need to ensure that it's included in the environment setup. Here's the part of the Dockerfile you need to modify:

- Copy requirements into the docker by following command

![image](https://github.com/user-attachments/assets/0864c1a2-5db1-4b40-8968-bd05caf3ecde)

- Install jupyter to docker by using following commands

![image](https://github.com/user-attachments/assets/611035c9-6fac-44e4-b735-8f1bd0257e65)



## 
### 
# Configuration

## **Steps to configure Jupyter in the Dockerfile:**

This generates the default Jupyter configuration.
- Creates a directory at ```/root/.jupyter.``` The ```-p``` option ensures that no error is thrown if the directory already exists, and it will also create any necessary parent directories
- This appends a configuration line to the ```jupyter_notebook_config.py``` file that allows the Jupyter notebook to be run as the root user


![image](https://github.com/user-attachments/assets/90d9da3e-7566-47bc-995a-853d350fa290)

The config lines ensure Jupyter is accessible from outside the container that it runs on port ```6004```, and that the browser doesn't auto-open 

![image](https://github.com/user-attachments/assets/aade7e4c-a8f4-4bf8-a5f3-84bb1cf4ed50)

This command modifies the Jupyter Notebook configuration to set the logging level for the application

![image](https://github.com/user-attachments/assets/aa7cbae7-7101-40fd-8676-fe0bb79ae433)


**Accessing jupyter notebook**: Open your web browser and navigate to http://localhost:6003.

# Implementation

Jupyter implementation

![image](https://github.com/user-attachments/assets/cff9c3db-b598-4d84-81ef-25ebbf89cc4c)

The line ensures that JupyterLab and Jupyter Notebook are implemented in the specified Conda environment ```(team3_env).```
##
###

# Usage

**Usage of Jupyter in the docker file:**

![image](https://github.com/user-attachments/assets/a465e38e-8a21-4e62-a022-6149cd9a0600)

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

![image](https://github.com/user-attachments/assets/7b380631-b447-4d11-b745-8a6c17018dff)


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

![image](https://github.com/user-attachments/assets/767e139d-f534-4ec9-8746-a68b6072cafc)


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



