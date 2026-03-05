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

## Intalling projects

* `git clone https://github.com/ClementMONDARY/App_BDJ-back.git`
* `git clone https://github.com/ClementMONDARY/App_BDJ.git`

## Create .env
1. `$ vim .env`
2. Paste the following content:
```.env
POSTGRES_PORT=5432
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DB=app_bdj
```
3. Create another .env in the API directory: `$ vim App_BDJ-back/.env`
4. Paste the following content:
```.env
PGHOST=db

DATABASE_URL="postgres://user:password@db:5432/app_bdj"
JWT_SECRET="VYfV-ULZen8XO2vzuENMWKNBuEYox0gP4k15zYf0LLY"
BASE_URL="http://172.17.250.119:3000"
```

## Creating docker-compose
1. `$ vim docker-compose.yml`
2. Paste the following content:
```yml
services:
  db:
    image: postgres:latest
    restart: always
    shm_size: 128mb
    ports:
      - "${POSTGRES_PORT}:5432"
    volumes:
      - pg_data:/var/lib/postgresql
      - ./App_BDJ-back/docker/initdb.d/:/docker-entrypoint-initdb.d
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_DB: ${POSTGRES_DB}

  api:
    build: ./App_BDJ-back
    restart: always
    ports:
      - "3000:3000"
    env_file:
      - ./App_BDJ-back/.env
    environment:
      - DB_HOST=db
    depends_on:
      - db

  frontend:
    build: ./App_BDJ
    ports:
      - "8081:8081"
      - "19000:19000"
    volumes:
      - ./App_BDJ:/app
      - /app/node_modules
    environment:
      - CHOKIDAR_USEPOLLING=true
      - REACT_NATIVE_PACKAGER_HOSTNAME=127.0.0.1
      - EXPO_PACKAGER_PROXY_URL=http://127.0.0.1:8081
    stdin_open: true
    tty: true

volumes:
  pg_data:
```

## Start containers
`$ docker compose up -d`