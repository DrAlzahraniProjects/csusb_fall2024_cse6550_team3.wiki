                Documentation for the current docker container

Purpose of docker in our project

Environment Consistency: Docker allows you to create a consistent environment for your application, ensuring that it runs the same way on any system. This eliminates the "it works on my machine" problem, as the container includes all dependencies and configurations.
Isolation: Each Docker container runs in its own isolated environment. This means that your application can have its own dependencies without interfering with other applications or system packages.
Dependency Management: The Dockerfile specifies all the dependencies your application needs, including Python and specific packages from requirements.txt. Docker automates the installation of these dependencies when building the container.
Easy Deployment: Once you have a Docker image, deploying your application becomes straightforward. You can run the same image on different platforms (like development, testing, and production) without worrying about compatibility issues.
Scalability: Docker makes it easier to scale applications. You can run multiple instances of a containerized application to handle increased load, and orchestrators like Kubernetes can manage these containers effectively.
Version Control: Docker images can be versioned, allowing you to roll back to previous versions of your application easily if needed.
Simplified CI/CD: Docker integrates well with Continuous Integration and Continuous Deployment (CI/CD) pipelines, streamlining the build and deployment process.


Describing configuration(s)

 1. Base Image
dockerfile
Copy code
FROM python:3.11-slim
Base Image: Starts with a slim version of Python 3.11, which provides a minimal environment for the application.
2. Environment Variables
dockerfile
Copy code
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1
DEBIAN_FRONTEND: Prevents interactive prompts during package installations.
PYTHONUNBUFFERED: Ensures that Python outputs are sent directly to the terminal without being buffered.
PYTHONDONTWRITEBYTECODE: Prevents Python from writing .pyc files, which saves space.
3. Working Directory
dockerfile
Copy code
WORKDIR /app
Working Directory: Sets /app as the directory where commands will run.
4. Package Installation
dockerfile
Copy code
RUN apt-get update && apt-get install -y \
    wget \
    bzip2 \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*
Apt Packages: Updates the package list and installs essential packages (wget, bzip2, ca-certificates) before cleaning up to reduce the image size.
5. Mamba Forge Installation
dockerfile
Copy code
RUN arch=$(uname -m) && \
    if [ "${arch}" = "x86_64" ]; then \
        wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh" -O mambaforge.sh; \
    elif [ "${arch}" = "aarch64" ]; then \
        wget -q "https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-aarch64.sh" -O mambaforge.sh; \
    else \
        echo "Unsupported architecture: ${arch}"; \
        exit 1; \
    fi && \
    bash mambaforge.sh -b -p /opt/mambaforge && \
    rm mambaforge.sh
Architecture Check: Detects the architecture of the machine and downloads the appropriate Mambaforge installer.
Mamba Forge Installation: Installs Mamba Forge in a specified directory (/opt/mambaforge) and removes the installer script afterward.
6. Update PATH
dockerfile
Copy code
ENV PATH=/opt/mambaforge/bin:$PATH
PATH Update: Adds Mambaforge’s bin directory to the PATH, allowing the use of its commands directly.
7. Shell Configuration
dockerfile
Copy code
SHELL ["mamba", "run", "-n", "team3_env", "/bin/bash", "-c"]
8. Requirements File
dockerfile
Copy code
COPY requirements.txt /app/requirements.txt
Copy Requirements: Copies the requirements.txt file into the container.
9. Install Python Packages
dockerfile
Copy code
RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y
Package Installation: Installs the Python packages specified in requirements.txt and cleans up to reduce the image size.
10. Copy application code
dockerfile
Copy code
COPY . /app

Copy Application: Copies the entire application codebase into the /app directory in the container.
11. Port Exposure
dockerfile
Copy code
EXPOSE 5003
Port Exposure: Exposes port 5003, indicating that the application will listen on this port.
12. Final Environment Configuration
dockerfile
Copy code
ENV PATH=/opt/mambaforge/envs/team3_env/bin:$PATH
Final PATH Update: Updates the PATH again to include the bin directory of the created conda environment.
13. Entry Point and Command
dockerfile
Copy code
ENTRYPOINT ["python"]
CMD ["app.py"]
Entry Point: Sets the default executable to python.
Command: Specifies app.py as the default argument to the Python interpreter, meaning the application will start by running this script.

key dependencies
Python 3.11: The programming language used for the application.
Mambaforge: A lightweight distribution of Conda for managing Python packages and environments.
System Packages:
wget: A tool to download files from the web.
bzip2: A file compression utility, useful for handling compressed files.
ca-certificates: A package that ensures secure connections by managing SSL certificates.
Python Packages: These are specified in the requirements.txt file, which typically includes libraries your application needs.
