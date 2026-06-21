### Introduction
This guide will explain step by step how to setup the server for the project.

## Minimal Prerequisites
Machine Specs:
- RAM: 4Go
- CPU Cores: 2
- Disk: 20GO

## Installing the OS
We will setup the server on **Fedora**, you can find the ISO image at [this link](https://www.fedoraproject.org/server/download/), where you can take the **Fedora Server XX DVD** image.

## Installing Docker
[Installation guide](https://docs.docker.com/desktop/setup/install/linux/fedora/)

* `sudo dnf config-manager addrepo --from-repofile https://download.docker.com/linux/fedora/docker-ce.repo`
* `sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
* `sudo systemctl start docker`
* `sudo systemctl enable docker`
* `sudo usermod -aG docker $USER`
* `newgrp docker`

## Installing Git
[Installation guide](https://git-scm.com/install/linux)

* `sudo dnf install git`

## Intalling project

* `git clone https://github.com/ClementMONDARY/App_BDJ-back.git`

## Config Variables
1. ```cd App_BDJ-back```
2. ```cp .env.example .env```
3. ```vim .env``` then replace the fields with wanted variables

## Start containers
`docker compose up -d`

# SSH Connection

* `sudo dnf install -y openssh-server`
* `sudo systemctl enable --now sshd`
* `systemctl status sshd`
* `sudo firewall-cmd --permanent --add-service=ssh`
* `sudo firewall-cmd --reload`
* `ip add` and take the server ip address for Windows connection

## Useful commands
- access the db sh: `docker compose exec db sh -c 'psql -U $POSTGRES_USER -d $POSTGRES_DB'`