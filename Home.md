# Welcome to the gpg-docker wiki!

## Using for production
Currently debug config is copied by default to the container ([issue #2](https://github.com/Nitrokey/gpg-docker/issues/2)), making all communications with the smartcard logged (including secrets). Remove marked line in Dockerfile to avoid logging.

## Running

To run GnuPG in docker container one needs to prepare the environment first. 
All needed scripts are in root directory and are prefixed with `docker-`:
1. `docker-install.sh` - Docker installation
2. `docker-build.sh` - image building
3. `docker-run.sh` - running image in container
4. `docker-cleanup.sh` - 
Clean up unused Docker data  (use with caution):
 - remove old versions of Gnupg image
 - remove exited containers
 - remove 'dangling' images and volumes

### Requirements
Ubuntu 16.04 is required to use this scripts set. Tested on 17.04 and 16.10.

### Installation

**Note**: please check [latest Docker installation guide at its site](https://docs.docker.com/install/linux/docker-ce/debian/), and compare with the `docker-install.sh` script. Alternatively Ubuntu versions 18.04 and up allows to install Docker with Snap, using solely a one command: `sudo snap install docker`. Current version could be checked beforehand with `snap search docker`.

Run `docker-install.sh` - this will install latest docker environment on your Ubuntu 16.04+. Please examine script beforehand to know what will it execute. The content is based on official guide available on Docker main site. Script will:
1. Remove old packages and installations 
2. Will install packages for downloading apt packages using https
3. Will add Docker GPG key to apt repository
4. Will add Docker's repository
5. Will install latest docker package from Docker's official repository
6. Will run test image - hello world

### Building image
Before running the container an image is needed with all dependencies installed. This will be done by `docker-build.sh` script, which should run usual build instructions.
Docker itself uses `Dockerfile`.

GnuPG version could be customized by setting `GPG_VERSION` build variable (default is 2.2.17), e.g.:
```
./docker-build.sh --build-arg GPG_VERSION=2.2.16
```

### Running image
To run the image it should be sufficient to use `docker-run.sh`. It will use the image built in previous step and mount to the container:
- /dev/ directory
- current directory with content for execution (later container will use only image)

Using `./docker-run-command.sh` will open a bash console within the container for further interaction.
