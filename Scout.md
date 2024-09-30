1.[Installation](Scout)<br/>
2.[Configuration](Scout)<br/>
3.[Implementation](Scout)<br/>
4.[Usage](Scout)<br/>
5.[Troubleshooting](Scout)<br/>
# Installation 
## Manual installation of scout in windows
Download the latest release from the [releases page](https://github.com/docker/scout-cli/releases).

Create a subdirectory under $HOME/.docker called scout.


 mkdir -p $HOME/.docker/scout
Extract the archive and move the docker-scout binary to the $HOME/.docker/scout directory.

Make the binary executable: chmod +x $HOME/.docker/scout/docker-scout.

Add the scout subdirectory to your .docker/config.json as a plugin directory:


{
  "cliPluginsExtraDirs": [
    "$HOME/.docker/scout"
  ]
}
### 
# Configuration
## 
### 
# Implementation
##
###
# Usage
##
###
# Troubleshooting
##
###