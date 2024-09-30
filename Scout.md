`- [Docker Scout](#docker-scout)
- [Usage](#usage)
- [CLI Plugin Installation](#cli-plugin-installation)
- [Run as container](#run-as-container)
- [CI integration](#ci-integration)
- [License](#license)
 
# Docker Scout

[Docker Scout](https://www.docker.com/products/docker-scout/)  is a set of software supply chain features integrated into Docker's user interfaces and command line interface (CLI). These features offer comprehensive visibility into the structure and security of container images.
This repository contains installable binaries of the `docker scout` CLI plugin.

## Usage

The [CLI documentation is available in this repository](./docs/scout.md).

See the [reference documentation](https://docs.docker.com/scout) to learn about Docker Scout including Docker Desktop and Docker Hub integrations.

### Environment Variables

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


## CLI Plugin Installation

### Docker Desktop

`docker scout` CLI plugin is available by default on [Docker Desktop](https://docs.docker.com/desktop/) starting with version `4.17`.

### Manual Installation

To install it manually:

- Download the `docker-scout` binary corresponding to your platform from the [latest](https://github.com/docker/scout-cli/releases/latest) or [other](https://github.com/docker/scout-cli/releases) releases.
- Uncompress it as
    - `docker-scout` on _Linux_ and _macOS_
    - `docker-scout.exe` on _Windows_
- Copy the binary to the `scout` directory
    - `$HOME/.docker/scout` on _Linux_ and _macOS_
    - `%USERPROFILE%\.docker\scout` on _Windows_
- Make it executable on _Linux_ and _macOS_
    - `chmod +x $HOME/.docker/scout/docker-scout`
- Authorize the binary to be executable on _macOS_
    - `xattr -d com.apple.quarantine $HOME/.docker/scout/docker-scout`
- Add the `scout` directory to your `.docker/config.json` as a plugin directory
    - `$HOME/.docker/config.json` on _Linux_ and _macOS_
    - `%USERPROFILE%\.docker\config.json` on _Windows_
    - Add the `cliPluginsExtraDirs` property to the `config.json` file
```
{
	...
	"cliPluginsExtraDirs": [
		"<full path to the .docker/scout folder>"
	],
	...
}
```

### Script Installation (macOS and Linux)

To install, run the following command in your terminal:

```shell
curl -sSfL https://raw.githubusercontent.com/docker/scout-cli/main/install.sh | sh -s --
```

## Run as container

A container image to run the Docker Scout CLI in containerized environments is available at [docker/scout-cli](https://hub.docker.com/r/docker/scout-cli). 

