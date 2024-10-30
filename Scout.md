Docker Scout is a useful tool for working with Docker images, making them safer and more efficient. As more developers use containerization, ensuring these images are secure and optimized is essential. With Docker Scout, we can analyze my Docker images for known security vulnerabilities. 

-By running the command `docker scout analyze <image-name>`, we get detailed reports that highlight any issues, layer sizes, and suggestions for improvement.

-One key feature is the ability to break down image layers, which helps understand how much space each layer occupies. This insight is crucial for optimizing my Docker files. By following best practices like minimizing layers and using multi-stage builds, we can create smaller and faster images.
we can also integrate Docker Scout into my CI/CD pipelines, so images are automatically checked for problems before deployment. This proactive approach helps me catch issues early and maintain security.

Overall, Docker Scout is an essential part of development workflow. It allows to build applications that are both secure and efficient.

# Table of Contents
[Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/Scout#installation)

[Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/Scoutconfiguration)

[Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/Scout#Implementation)

[Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/Scout#usage)

[Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/Scout#troubleshooting)

# Installation
Follow these steps to get scout on your pc

**For Windows** : Source : https://docs.docker.com/desktop/install/windows-install/

Here’s a step-by-step guide:

### Step 1: System Requirements
Ensure your system meets the following requirements:
- Windows 10 64-bit: Pro, Enterprise, or Education (Build 15063 or later) or Windows 11
- Enable WSL 2 (Windows Subsystem for Linux) and Virtual Machine Platform.

### Step 2: Install WSL 2
1. **Open PowerShell as Administrator** and run the following command:
```powershell
wsl --install
```
This command installs WSL 2 and the default Linux distribution (usually Ubuntu).

2. **Restart your computer** when prompted.

3. **Set WSL 2 as your default version**:
Open PowerShell again and run:
```powershell
wsl --set-default-version 2
```

### Step 3: Download Docker Desktop
1. Go to the [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop) page.
2. Click on "Get Docker" to download the installer.

### Step 4: Install Docker Desktop
1. Run the downloaded installer (Docker Desktop Installer.exe).
2. Follow the installation wizard:
- Make sure to enable the WSL 2 feature if prompted.
- Choose to install required components.

### Step 5: Start Docker Desktop
1. Once installed, search for "Docker Desktop" in the Start menu and launch it.
2. Follow any setup instructions provided by the Docker Desktop application.

### Step 6: Verify Installation
1. Open PowerShell or Command Prompt.
2. Run the following command to verify Docker is installed:
```bash
docker --version
```
You should see the installed version of Docker.

3. To check that Docker is running correctly, run:
```bash
docker run hello-world
```
This command downloads a test image and runs it, displaying a success message.

### Step 7: Configure Docker Desktop (Optional)
- You can adjust settings like CPU, memory allocation, and resources in Docker Desktop under Settings.

### Additional Commands
If you want to manage Docker from the command line, here are some useful commands:

- **List running containers**:
```bash
docker ps
```

- **List all containers**:
```bash
docker ps -a
```

- **Pull an image**:
```bash
docker pull <image-name>
```

- **Run a container**:
```bash
docker run -d <image-name>
```

- **Stop a container**:
```bash
docker stop <container-id>
```

- **Remove a container**:
```bash
docker rm <container-id>
```


**For mac** : Visit the website https://docs.docker.com/desktop/install/windows-install/

### Step 1: System Requirements
Ensure your macOS version is supported (macOS 10.14 or later is recommended).

### Step 2: Download Docker Desktop
1. Go to the [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop) page.
2. Click on "Get Docker" to download the Docker Desktop installer (`.dmg` file).

### Step 3: Install Docker Desktop
1. Open the downloaded `.dmg` file.
2. Drag the Docker icon to the Applications folder.
3. Open Docker from the Applications folder.

### Step 4: Start Docker Desktop
1. Upon first launch, you may need to authorize Docker with your macOS password.
2. Once Docker is running, you’ll see the Docker whale icon in the menu bar.

### Step 5: Verify Installation
1. Open the Terminal.
2. Run the following command to check the Docker version:
   ```bash
   docker --version
   ```
   You should see the installed version of Docker.

3. To check if Docker is working properly, run:
   ```bash
   docker run hello-world
   ```
   This command will download a test image and run it, displaying a success message.

### Step 6: Configure Docker Desktop (Optional)
- Click on the Docker icon in the menu bar and go to Preferences to adjust settings such as CPU, memory allocation, and resources.

### Additional Commands
Here are some useful Docker commands you can run in the Terminal:

- **List running containers**:
  ```bash
  docker ps
  ```

- **List all containers**:
  ```bash
  docker ps -a
  ```

- **Pull an image**:
  ```bash
  docker pull <image-name>
  ```

- **Run a container**:
  ```bash
  docker run -d <image-name>
  ```

- **Stop a container**:
  ```bash
  docker stop <container-id>
  ```

- **Remove a container**:
  ```bash
  docker rm <container-id>
  ```

**For Linux** : Visit the website https://docs.docker.com/desktop/install/windows-install/

### Step 1: Update Your System
Open a terminal and update your package index:
```bash
sudo apt update
sudo apt upgrade
```

### Step 2: Install Required Packages
Install packages that allow `apt` to use packages over HTTPS:
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

### Step 3: Add Docker's Official GPG Key
Add Docker’s official GPG key to verify the integrity of the downloaded packages:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

### Step 4: Add Docker's APT Repository
Add the Docker APT repository to your system:
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

### Step 5: Update Your Package Index Again
After adding the Docker repository, update your package index again:
```bash
sudo apt update
```

### Step 6: Install Docker
Now install Docker:
```bash
sudo apt install docker-ce
```

### Step 7: Start and Enable Docker
Start the Docker service and enable it to run at startup:
```bash
sudo systemctl start docker
sudo systemctl enable docker
```

### Step 8: Verify Docker Installation
Check if Docker is installed correctly:
```bash
sudo docker --version
```

Run a test container to verify that Docker is working:
```bash
sudo docker run hello-world
```
This command will download a test image and run it, displaying a success message.

### Step 9: (Optional) Manage Docker as a Non-Root User
To run Docker commands without `sudo`, add your user to the `docker` group:
```bash
sudo usermod -aG docker $USER
```
After running this command, log out and back in (or restart your terminal) to apply the changes.

### Additional Commands
Here are some useful Docker commands to get you started:

- **List running containers**:
  ```bash
  docker ps
  ```

- **List all containers**:
  ```bash
  docker ps -a
  ```

- **Pull an image**:
  ```bash
  docker pull <image-name>
  ```

- **Run a container**:
  ```bash
  docker run -d <image-name>
  ```

- **Stop a container**:
  ```bash
  docker stop <container-id>
  ```

- **Remove a container**:
  ```bash
  docker rm <container-id>
  ```

# Configuration
Docker Scout is a tool that helps you analyze and manage your Docker images by providing insights into vulnerabilities, image size, and other important metrics. Here's how to configure Docker Scout step by step:

### Step 1: Install Docker
Make sure you have Docker installed on your system. You can verify the installation by running:
```bash
docker --version
```

### Step 2: Enable Docker Scout
Docker Scout is built into Docker Desktop, but if you are using Docker on the command line, you might need to enable it via the Docker CLI.

1. **Install the Docker CLI extension for Scout**:
   Run the following command in your terminal:
   ```bash
   docker extension install docker/scout
   ```

### Step 3: Configure Docker Scout
1. **Start Docker Scout**:
   You can launch Docker Scout using the command:
   ```bash
   docker scout
   ```

2. **Analyze an Image**:
   To analyze a specific Docker image, use:
   ```bash
   docker scout analyze <image-name>
   ```
   Replace `<image-name>` with the name of your Docker image. This command will provide insights about vulnerabilities and image size.

### Step 4: Review the Output
The output will include various metrics, such as:
- **Vulnerabilities**: List of known vulnerabilities in the image.
- **Image Layers**: Breakdown of the image layers and their sizes.
- **Recommendations**: Suggestions for improving the image's security and efficiency.

### Step 5: Take Action
Based on the analysis, you can:
- **Update Images**: Pull updated versions of images to fix vulnerabilities.
- **Optimize Dockerfiles**: Refactor your Dockerfiles to reduce image size and improve security.

### Additional Commands

- **List Installed Extensions**:
  ```bash
  docker extension ls
  ```

- **Update Docker Scout**:
  If there are updates available for Docker Scout, you can update it using:
  ```bash
  docker extension update docker/scout
  ```

- **Uninstall Docker Scout**:
  If you want to remove Docker Scout, use:
  ```bash
  docker extension uninstall docker/scout
  ```

# Implementation
1. Install Docker Desktop: Begin by ensuring that you have the latest version of Docker Desktop installed on your system. 

 Login to Docker Hub: After installing Docker Desktop, the next step is to log in to your Docker Hub account. Open your terminal and use the following 
 command:`docker login`
 Enter your Docker Hub credentials when prompted. This step is essential for accessing your Docker repositories and managing your images.

3. Enroll Your Organization: To begin using Docker Scout, you need to enroll your organization. Execute the following command in your terminal:`docker scout enroll <YOUR_ORG_NAME>`

4. Enable Scout for Your Repository: Next, you need to enable Docker Scout analysis for your specific repository. Run the following command:`docker scout repo enable --org <YOUR_ORG_NAME> <REPOSITORY_NAME>`

5. Build Your Docker Image with Provenance: When you are ready to build your Docker image, it's important to include specific build flags to generate provenance information and a Software Bill of Materials (SBOM). Use the following command: `docker build --provenance=true --sbom=true -t <YOUR_ORG_NAME>/your-image:latest`

6. Analyze Your Image with Docker Scout: After successfully building your image, you can analyze it for vulnerabilities. Use the Docker Scout command as follows:`docker scout cves`

7. If you want to focus specifically on vulnerabilities within a particular package, you can use: `docker scout cves --only-package`

**Environment Variables**

The following environment variables are available to configure the Scout CLI:

| Name | Description |
| ---- | ----------- |
| `DOCKER_SCOUT_CACHE_FORMAT` | Format of the local image cache; can be `oci` or `tar` |
| `DOCKER_SCOUT_CACHE_DIR` | Directory where the local SBOM cache is stored |
| `DOCKER_SCOUT_NO_CACHE` | Disable the local SBOM cache |
| `DOCKER_SCOUT_REGISTRY_TOKEN` | Registry Access token to authenticate when pulling images |
| `DOCKER_SCOUT_REGISTRY_USER` | Registry user name to authenticate when pulling images |
| `DOCKER_SCOUT_REGISTRY_PASSWORD` | Registry password/PAT to authenticate when pulling images |
| `DOCKER_SCOUT_HUB_USER` | Docker Hub user name to authenticate against the Docker Scout backend |
| `DOCKER_SCOUT_HUB_PASSWORD` | Docker Hub password/PAT to authenticate against the Docker Scout backend |
| `DOCKER_SCOUT_OFFLINE` | Offline mode during SBOM indexing |
| `DOCKER_SCOUT_NEW_VERSION_WARN` | Warn about new versions of the Docker Scout CLI |
| `DOCKER_SCOUT_EXPERIMENTAL_WARN` | Warn about experimental features |
| `DOCKER_SCOUT_EXPERIMENTAL_POLICY_OUTPUT` | Disable experimental policy output |

# Usage

Docker Scout is designed to help you analyze and manage Docker images, providing insights into vulnerabilities, image sizes, and more.

### 1. **Image Analysis**

#### **Running Analysis**
You can analyze a Docker image to check for vulnerabilities and performance issues using the following command:

```bash
docker scout analyze <image-name>
```

- Replace `<image-name>` with the name of your Docker image (e.g., `ubuntu:latest`).
- This command will produce a report detailing vulnerabilities, layer sizes, and recommendations.

### 2. **Understanding the Analysis Report**

When you run an analysis, the output typically includes:

- **Vulnerabilities**: A list of known vulnerabilities associated with packages in the image, categorized by severity (critical, high, medium, low).
- **Layer Sizes**: Breakdown of the size of each layer in the image, helping you identify which layers are consuming the most space.
- **Recommendations**: Suggestions for addressing vulnerabilities, such as updating specific packages or using a different base image.

### 3. **Inspecting Image Layers**

You can view the individual layers of a Docker image using:

```bash
docker history <image-name>
```

This command shows:
- The size of each layer.
- Commands used to create each layer.
- Timestamps for when layers were created.

### 4. **Pulling and Managing Images**

You can pull Docker images from Docker Hub or another registry using:

```bash
docker pull <image-name>
```

### 5. **Optimizing Images**

#### **Best Practices**
To ensure your images are efficient and secure, consider these practices:

- **Use Multi-Stage Builds**: This helps in creating smaller images by separating the build environment from the runtime environment.
  
- **Minimize Layers**: Combine commands in your Dockerfile to reduce the number of layers created.

- **Regular Updates**: Frequently analyze your images and update them to patch vulnerabilities.

### 6. **Removing Unused Images**

To free up space, you can remove unused images:

```bash
docker rmi <image-name>
```

To remove all unused images:

```bash
docker image prune -a
```

Img 1. Starting with images section

![image](https://github.com/user-attachments/assets/bf543427-88fc-406d-836c-e39f8a9bafad)
After selecting the respective project file from home page make sure you are on the same way and start analyzing the image. Using images section in docker scout helps us to find view and manage docker images, check for vulnerabilities, optimize them, and ensure applications run smoothly and securely in our project. After running the tool, we gained valuable insights into the structure of our images, including detailed information about each layer and its contents. 

Img 2. Suggesting recommended fixes

![image](https://github.com/user-attachments/assets/6ff4bb55-4911-457f-87f7-bc885ecb5fac)
After analyzing our docker images with docker scout, we received several recommended fixes that significantly enhanced our project. It shows us what are the unused dependencies that we could remove, helps us to reduce our image size and improve performance. It also suggest updating outdated packages, which not only improved functionality but also mitigated security vulnerabilities. 

Img 3. Changing the base image and trimming

![image](https://github.com/user-attachments/assets/e84c436e-f66c-4e3b-8172-a632fcd26bc5)
After clicking on the recommended fixes, Initially, we were using a larger, general-purpose image that included unnecessary components for our application. Docker scout suggested switching to a smaller, more focused base image that better suited our specific needs. This change not only reduced the overall size of our docker images but also improved the build times and enhanced security by minimizing the attack surface.

Current Base Image: The current image tag is 11-slim, which is 6 months old and has several identified vulnerabilities. The vulnerabilities are categorized by severity:
5 Critical (C)
16 High (H)
9 Medium (M)
5 Low (L)

Recommended Base Image Options:

stable-slim: This is marked as the "preferred tag," likely due to its recent updates and improved security profile. It is only 14 days old and has zero critical, high, or medium vulnerabilities, though it has 26 low-severity (L) vulnerabilities. This image is an improved option over 11-slim, as shown by reduced counts in critical and high categories.
11: This is also 14 days old with a similar security profile to stable-slim, showing zero critical, high, or medium vulnerabilities but 26 low-severity ones.

Img 4. Finding the error info

![image](https://github.com/user-attachments/assets/dc6d7655-50d9-47a1-8831-7e5f87d42817) 

Apart from running the docker images what we have created, logs plays a crucial role in finding what's the exact error occurs in our project while building our projects image. 

Img 5. Checking logs

![image](https://github.com/user-attachments/assets/9a66ecee-9161-4daa-90b7-a5c6dc67a6f4)
This is a place where you can get valuable insights into the build process, allowing us to identify and resolve issues quickly. By examining the logs generated during analysis, we could track vulnerabilities and optimization recommendations. Logs helped us maintain a clear record of changes made to our images over time. In this way we can find out what is the exact error causing factor.

load build definition from Dockerfile: The system is reading the Dockerfile, which defines the instructions for building the image.

load metadata for docker.io/library/python:3.11-slim: This pulls metadata for a specific Python image (version 3.11-slim) from Docker Hub, a lightweight version suited for smaller, minimal environments.

load .dockerignore: The build process reads the .dockerignore file, which specifies files and directories to exclude from the build context, reducing the build size.

load build context: The build context, including necessary files, is transferred to the Docker engine to initiate the build.

Build Steps:

FROM docker.io/library/python:3.11-slim: Specifies the base image for the build.
RUN commands: Execute various setup and installation commands.
RUN /bin/bash -c "source ~/.bashrc && mamba install ...": This installs Python dependencies listed in a requirements.txt file using mamba, a fast package manager for Conda.
COPY requirements.txt: Copies the requirements.txt file, typically containing Python dependencies, into the container.
RUN apt-get update && apt-get install -y wget: Updates package lists and installs wget.
CACHED: This indicates that the step was cached, so it didn't need to be re-run, which speeds up the build.

Img 6,7. Recommendations for base image, low and high critical vulnerabilities

![image](https://github.com/user-attachments/assets/0ae5e3ae-1d90-4b8a-ab54-d7af302e981e)

"Recommended fixes" for your current image. This indicates Docker Scout has detected potential vulnerabilities or optimizations and suggests alternative base images.

![image](https://github.com/user-attachments/assets/39135c2e-c1af-4bfe-801f-babd98fd4bdc)

`debian:12-slim`: This image has 0 critical vulnerabilities and 23 issues of lower severity.

`python:3.11-slim`: This image has 1 critical vulnerability and 28 other vulnerabilities. Docker Scout notes that a newer version of this image is available, which might have fewer vulnerabilities.

The tool suggests using a base image with fewer vulnerabilities, such as `debian:12-slim`, or updating to a newer version of python:3.11-slim to improve the security of your project.


Img 8. Finding number of images

![image](https://github.com/user-attachments/assets/70245a68-5d35-4377-8fe2-0d8b9ef78006)

Images (3): There are three Docker images in this project, and Docker Scout has analyzed them for vulnerabilities.

Vulnerabilities (40): Across these images, 40 vulnerabilities have been identified in various packages. The different colors indicate severity:

Red (Critical): Indicates a critical vulnerability.
Orange (Medium): Indicates a medium-severity vulnerability.
Yellow (Low): Indicates a low-severity vulnerability.
Package Vulnerabilities: The table lists specific packages and the number of vulnerabilities in each. For example:

debian/expat 2.5.0-1 has 3 critical and 2 medium vulnerabilities.
numexpr 2.8.7 has 1 critical vulnerability.
Other packages, like setuptools and jupyter-lsp, also show various vulnerabilities.

Img 9. Finding number of vulnerabilities

![image](https://github.com/user-attachments/assets/d88b3a34-99a0-4d73-828c-731d53e8dbe4)

Vulnerabilities (40): This section highlights the total count of vulnerabilities (40) found across all packages within the images in this project.

Package List and Vulnerability Severity:

Each package displays its respective vulnerabilities, classified by severity:
debian/expat 2.5.0-1: Has 3 critical and 2 medium vulnerabilities.
numexpr 2.8.7: Has 1 critical vulnerability.
setuptools 65.5.1 and jupyter-lsp 2.2.0: Each has 1 high-severity vulnerability.
Fixable Packages Option: The "Fixable packages" checkbox allows you to filter for packages with available updates or patches.

Img 10. Finding number of packages

![image](https://github.com/user-attachments/assets/3a201507-bfb5-4670-be53-243fb244328d)

debian/acl 2.3.1-3: This package provides Access Control Lists (ACLs) for managing file permissions. ACLs allow more fine-grained permission control than the standard UNIX permissions.

debian/adduser 3.134: This package includes tools for adding and managing user accounts, like adduser and addgroup.

debian/apt 2.6.1: apt is the package manager used to install, update, and manage software on Debian and Ubuntu systems. This package provides the core apt commands.

debian/attr 1:2.5.1-4: This package enables extended file attributes, allowing metadata to be associated with files beyond the standard permissions.

debian/audit 1:3.0.9-1: This package includes tools for the Linux Auditing System, which tracks security-relevant information on a system, such as file access, user actions, and system changes.

Since there are 377 packages, this list likely covers a wide range of software essential for system functionality, security, networking, and more. The packages might also include utilities, libraries, and dependencies used by applications within this environment.

# Troubleshooting

Make sure certificates are setup correctly

### 1. **Issue: Docker Scout Fails to Analyze an Image**

**Q:** Why does Docker Scout fail to analyze my image?

**A:** This could happen for a few reasons:
- The image may not exist locally or may not be accessible.
- Docker Scout may not be installed correctly.

**Solution:**
1. Verify that the image exists:
   ```bash
   docker images
   ```
2. If the image is missing, pull it again:
   ```bash
   docker pull <image-name>
   ```
3. Ensure Docker Scout is installed:
   ```bash
   docker extension ls
   ```

### 2. **Issue: Vulnerability Report Shows False Positives**

**Q:** Why does Docker Scout show vulnerabilities that I believe are not relevant?

**A:** Sometimes, vulnerabilities may be reported for packages that are not actually in use or applicable.

**Solution:**
- Review the details in the report. Check if the vulnerable packages are in your image by running:
  ```bash
  docker run --rm <image-name> dpkg -l | grep <vulnerable-package>
  ```
- Consider using the latest version of the base image, which may have updated packages:
  ```bash
  docker pull <base-image>
  ```

### 3. **Issue: Docker Scout Takes Too Long to Analyze**

**Q:** Why is the analysis taking a long time?

**A:** Analysis time can increase with larger images or slower network connections for vulnerability databases.

**Solution:**
- Limit the size of your images by optimizing your Dockerfile.
- Check your network connection; a slow connection can delay fetching vulnerability data.

### 4. **Issue: Unable to Access Docker Scout Commands**

**Q:** I can't run Docker Scout commands; I get a "command not found" error.

**A:** This may indicate that Docker Scout isn't installed or is not in your PATH.

**Solution:**
1. Check if Docker Scout is installed:
   ```bash
   docker extension ls
   ```
2. If not installed, install it:
   ```bash
   docker extension install docker/scout
   ```

### 5. **Issue: Permission Denied When Running Commands**

**Q:** Why do I get a "permission denied" error when running Docker Scout commands?

**A:** This is likely due to insufficient permissions to run Docker commands.

**Solution:**
- Add your user to the Docker group:
  ```bash
  sudo usermod -aG docker $USER
  ```
- Log out and log back in for the changes to take effect.

### 6. **Issue: Scout Shows No Vulnerabilities When There Are Known Issues**

**Q:** Why doesn’t Docker Scout report any vulnerabilities when I know there are issues?

**A:** Docker Scout relies on a database of known vulnerabilities, which may not be fully up-to-date.

**Solution:**
- Ensure Docker Scout is updated:
  ```bash
  docker extension update docker/scout
  ```
- Manually check for vulnerabilities using external tools like Trivy or Snyk as a backup.

### 7. **Issue: Docker Scout Doesn't Display Layer Sizes Correctly**

**Q:** Why does Docker Scout show incorrect layer sizes?

**A:** This can occur due to issues in how the image layers are constructed or reported.

**Solution:**
- Rebuild your image with an optimized Dockerfile:
  ```bash
  docker build -t <your-image-name> .
  ```
- Inspect layers using:
  ```bash
  docker history <image-name>
  ```