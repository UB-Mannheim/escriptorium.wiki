# Install eScriptorium in a container (Docker or Podman)

## Prepare a server

These instructions were tested on Ubuntu 24.04 LTS (noble).

## Prepare the container software

Either Docker (commercial) or Podman (free) can be used.

### Prepare Docker

```
sudo apt update
sudo apt install curl git
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce
```

### Prepare Podman

tbd.
