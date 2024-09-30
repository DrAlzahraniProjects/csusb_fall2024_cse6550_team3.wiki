1.[Installation](Jupyter)<br/>
2.[Configuration](Jupyter)<br/>
3.[Implementation](Jupyter)<br/>
4.[Usage](Jupyter)<br/>
5.[Troubleshooting](Jupyter)<br/>
# Installation 
To Install Jupyter Notebook on macOS, Windows, and Linux follow the below steps:

 **General Pre-requisites**:
 - **Install Python:** Jupyter requires Python, You can download it from [Python's official website](https://www.python.org/downloads/).

 - **Install Pip**: Pip is the package manager for Python, It is included in most Python installations by default, Verify if it's installed using:

```bash 
pip --version.
```

## How to install on macOS
 - **Install Homebrew:**
Homebrew simplifies software installation on macOS, run this command in terminal to install Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- **Install Python:**
Use Homebrew to install the latest version of Python:
```bash
brew install python
```
- **Install Jupyter Notebook**:
Install Jupyter using ```pip```:
```bash
pip install notebook
```
- **Launch Jupyter Notebook**:
To start Jupyter Notebook, run:
```bash
jupyter notebook
```
This will open the notebook interface in your default web browser
###
## How to install on windows
- **Install Python**: 
Download and install Python from the [official website](https://www.python.org/downloads/), Ensure to check the box to add Python to PATH during the installation process

- **Open Command Prompt:**
Open Command Prompt by searching for "cmd" in the start menu

- **Install Jupyter Notebook**:
Run the following command to install Jupyter:
```bash
pip install notebook
```
- **Launch Jupyter Notebook**:
Start Jupyter by typing:
```bash
jupyter notebook
```
This will open Jupyter in your default browser.
## How to install on Linux
- **Update System Packages**:
Open a terminal and update your package lists:
```bash 
sudo apt update
```
- **Install Python and Pip**:
Install Python and pip using the following command:
```bash
sudo apt install python3 python3-pip
```
- **Install Jupyter Notebook**: 
Install Jupyter using pip:
```bash
pip3 install notebook
```
- **Launch Jupyter Notebook**:
Start Jupyter Notebook by running:
```bash
jupyter notebook
```
This will open a new tab in your web browser with the Jupyter interface


## 
### 
# Configuration
## **Steps to configure Jupyter in the Dockerfile:**
- **Install requirements:**
Copies the ```requirements.txt``` file to Docker image, ```requirements.txt``` should contain packages to install
```bash
COPY requirements.txt /app/requirements.txt
```

1. **Install Jupyter:**

```bash
mamba install -c conda-forge jupyterlab notebook
``` 
This line ensures jupyter is installed into the conda environment

2. **Jupyter Configuration:**
```bash 
jupyter notebook --generate-config
``` 
This generates the default Jupyter configuration.

```bash
(c.NotebookApp.ip = '0.0.0.0')
```
The config lines ensure Jupyter is accessible from outside the container that it runs on port ```6004```, and that the browser doesn't auto-open 
```bash
(c.NotebookApp.open_browser = False)
```

3. **Security:**
You can set a Jupyter password by hashing it using Jupyter’s ```notebook.auth``` utility and adding it to 
```bash
jupyter_notebook_config.py.
```

4. **Expose ports:**
The line EXPOSE ```6004``` exposes Jupyter’s default port

5. **Starting jupyter:**
```bash 
["jupyter", "notebook", "--allow-root"]
``` 
The command CMD starts Jupyter when the container is run. 

**Accessing jupyter notebook**: Open your web browser and navigate to http://localhost:6004.

# Implementation

Jupyter implementation :
 ```bash 
RUN /bin/bash -c "source /root/mambaforge/bin/activate team3_env && mamba install -c conda-forge jupyterlab notebook -y" 
```
The line ensures that JupyterLab and Jupyter Notebook are installed in the specified Conda environment ```(team3_env).```
##
###

# Usage

**Usage of Jupyter in the docker file:**

```bash
CMD ["jupyter", "notebook", "--allow-root"]
```
- This line uses to start the Jupyter Notebook server when the container runs, providing an interactive coding environment.
- **Environment Path:**
Ensures that the Jupyter Notebook runs using the Python environment set up by Mamba, utilizing the specific packages installed in the Conda environment
- **Python Environment Variables:**
```ENV PYTHONUNBUFFERED=1``` Ensures that Python output is sent straight to the terminal without being buffered. This is useful for logging.
```ENV PYTHONDONTWRITEBYTECODE=1``` Prevents Python from writing ```.pyc``` files to disk, which can save space and is often unnecessary in containerized environments.
##
###

# Troubleshooting

## Common Issues and Troubleshooting Steps

1. **Jupyter notebook not starting:**
- Check logs: Review the terminal output when starting the container for any error messages related to Jupyter
- Ensure correct CMD: Verify that the command to start Jupyter Notebook is correctly specified in the Dockerfile
```bash
(CMD ["jupyter", "notebook", "--allow-root"])
``` 
2. **Unable to access jupyter in browser:**
- Check Port Exposure: Ensure that port ```6004``` is exposed and mapped correctly in your Docker run command.
- Firewall Settings: Make sure no firewall rules are blocking access to port ```6004.```
- IP Address: Confirm that you are using the correct IP address (or localhost if running locally) to access Jupyter.

3. **Kernel not starting:**
- Check Installed Kernels: Ensure that the necessary Python kernel is installed in the Conda environment. You can install it using:
```bash
mamba install ipykernel
```
- Recreate Kernel: If there are issues with the existing kernel, recreate it:
```bash
python -m ipykernel install --user --name=team3_env
```

4. **Package installation errors:**
- Requirements File: Ensure the ```requirements.txt``` file is present and correctly specified. Any missing packages might lead to runtime errors.
- Dependency Conflicts: Check for any dependency conflicts in the installed packages. Consider specifying compatible versions in the ```requirements.txt```

5. **Configuration issues:**
- Jupyter config file: If Jupyter fails to start with the desired configurations, check the generated configuration file at for any misconfigurations.
```bash
/root/.jupyter/jupyter_notebook_config.py
``` 
- Re-generate configuration: If necessary, re-generate the Jupyter configuration and ensure it contains the correct settings.
##
###



