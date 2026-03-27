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

## Installing Git
[Installation guide](https://git-scm.com/install/linux)

* `sudo dnf install git`

## Intalling project

* `git clone https://github.com/ClementMONDARY/App_BDJ-back.git`

## Start Container
1. ```cd App_BDJ-back```
2. ```cp .env.example .env```
3. ```vim .env``` then replace the fields with needed variables

## Start containers
`$ docker compose up -d`

## Useful commands
- access the db sh: `docker compose exec db sh -c 'psql -U $POSTGRES_USER -d $POSTGRES_DB'`