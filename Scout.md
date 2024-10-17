
Docker scout is a solution for proactively enhancing your software supply chain security. By analyzing your images, docker scout compiles an inventory of components, also known as a software bill of materials (SBOM). The SBOM is matched against a continuously updated vulnerability database to pinpoint security weaknesses.

# Installation
Follow these steps to get scout on your pc

**For Windows** : Visit the website https://docs.docker.com/desktop/install/windows-install/

Step 1: Double-click ```Docker Desktop Installer.exe``` to run the installer. By default, Docker Desktop is installed at C:\Program Files\Docker\Docker

Step 2: When prompted, ensure the Use WSL 2 instead of Hyper-V option on the Configuration page is selected or not depending on your choice of backend. If your system only supports one of the two options, you won't be able to select which backend to use.

Step 3: Follow the instructions on the installation wizard to authorize the installer and proceed with the install.

**For mac** : Visit the website https://docs.docker.com/desktop/install/windows-install/

Step 1: Double-click `Docker.dmg` to open the installer, then drag the Docker icon to the Applications folder. By default, Docker Desktop is installed at /Applications/Docker.app

Step 2: When prompted, ensure the Use WSL 2 instead of Hyper-V option on the Configuration page is selected or not depending on your choice of backend. If your system only supports one of the two options, you won't be able to select which backend to use.

Step 3: Follow the instructions on the installation wizard to authorize the installer and proceed with the install.


**For Linux** : Visit the website https://docs.docker.com/desktop/install/windows-install/

Prerequisites
Docker Installed: Ensure that Docker is installed and running on your Linux system. You can check this by running: `docker --version`


Step 1: Install docker scout using the command `docker pull docker/scout`

Step 2: Run docker scout using the command `docker run --rm -v /var/run/docker.sock:/var/run/docker.sock docker/scout`

Step 3: Check basic command by using the command `docker run --rm -v /var/run/docker.sock:/var/run/docker.sock docker/scout scan <your-image-name>
`
Step 4: Check updates using `docker pull docker/scout`

# Configuration
You can set the `DOCKER_SCOUT_OFFLINE` variable to true to run Docker Scout in offline mode. 

See the [reference documentation](https://docs.docker.com/scout) to learn about Docker Scout including Docker Desktop and Docker Hub integrations.

# Implementation
1. Install Docker Desktop: Begin by ensuring that you have the latest version of Docker Desktop installed on your system. This is crucial as it provides the necessary environment for running Docker applications efficiently. Visit the official Docker website to download and install the latest version, following the installation instructions specific to your operating system.

 Login to Docker Hub: After installing Docker Desktop, the next step is to log in to your Docker Hub account. Open your terminal and use the following c 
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

![image](https://github.com/user-attachments/assets/42be5b39-e62e-4da6-b24c-5312080578ee)
This is how home page looks like and give a click on the images section on left side

![image](https://github.com/user-attachments/assets/b9887342-f347-4b36-a76c-2e766a320558)
After selecting the respective project from home page make sure you are on the same way and start analyzing the image

![image](https://github.com/user-attachments/assets/6616d14e-cbd3-40ab-ae44-e3d3e823daa4)

![image](https://github.com/user-attachments/assets/6b991528-5cbd-40df-8c57-ce04e3f3ee3b)

If you are facing errors go through this 
![image](https://github.com/user-attachments/assets/bd1d044b-8783-4896-b9fe-793c89d92f0c)

Check logs 
![image](https://github.com/user-attachments/assets/1eae8db4-f387-4994-bce9-df43bff16a71)

You will get recommended changes here 
![image](https://github.com/user-attachments/assets/64d3baee-18e0-4215-8115-c5134d29ea03)

check for number of images
![image](https://github.com/user-attachments/assets/6f947fb1-e723-4038-9ed2-63578d02ca3d)

Check for vulnerabilities
![image](https://github.com/user-attachments/assets/bee35b71-60af-48c4-91fd-8e3ffd70bca6)

Check for the number of packages 
![image](https://github.com/user-attachments/assets/1072add2-8a21-4866-961d-f1d1f40e2706)

needed fixes are shown in the above pictures 

# Troubleshooting
Make sure certificates are setup correctly
If the screen UI appears green or distorted or has visual artifacts?
To work around this issue, disable hardware acceleration by creating a `"disableHardwareAcceleration": true` entry in Docker Desktop's `settings.json file`. You can find this file at:`

Mac: `~/Library/Group Containers/group.com.docker/settings.json`

Windows: `C:\Users\[USERNAME]\AppData\Roaming\Docker\settings.json`

Linux: `~/.docker/desktop/settings.json.`

After updating the settings.json file, close and restart Docker Desktop to apply the changes. 

                                         










 

