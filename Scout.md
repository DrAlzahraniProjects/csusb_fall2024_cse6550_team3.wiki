# **About Scout**
Docker Scout is a solution for proactively enhancing your software supply chain security. By analyzing your images, Docker Scout compiles an inventory of components, also known as a Software Bill of Materials (SBOM). The SBOM is matched against a continuously updated vulnerability database to pinpoint security weaknesses.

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

# Usage

See the [reference documentation](https://docs.docker.com/scout) to learn about Docker Scout including Docker Desktop and Docker Hub integrations.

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

# Troubleshooting
Make sure certificates are setup correctly
If the screen UI appears green or distorted or has visual artifacts?
To work around this issue, disable hardware acceleration by creating a `"disableHardwareAcceleration": true` entry in Docker Desktop's `settings.json file`. You can find this file at:`

Mac: `~/Library/Group Containers/group.com.docker/settings.json`

Windows: `C:\Users\[USERNAME]\AppData\Roaming\Docker\settings.json`

Linux: `~/.docker/desktop/settings.json.`

After updating the settings.json file, close and restart Docker Desktop to apply the changes.