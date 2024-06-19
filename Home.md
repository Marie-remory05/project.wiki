# Welcome to the project wiki!
## Inleiding tot Docker:
###  Wat Docker is en waarom het wordt gebruikt.
Docker is een software die containers kan maken en uitvoeren. Containers zijn kleine apparaten die informatie bevatten, zoals bibliotheken en systeemtools. Docker maakt het mogelijk toepassingen snel en op schaal te implementeren, waardoor de efficiëntie van resources wordt verbeterd en kosten worden bespaard. Docker is een bekend fenomeen en er zijn veel hulpmiddelen en kant-en-klare toepassingen die het gebruiken.

## Basiscommando's:
Command | Description | Usage
-- | -- | --
docker run | Run a new container from   an image | docker run [image]
docker build | Build an image from a   Dockerfile | docker build [path] -t [name]
docker ps | List all running   containers | docker ps
docker ps -a | List all containers   (running and stopped) | docker ps -a
docker stop | Stop a running container | docker stop [container]
docker start | Start a stopped container | docker start [container]
docker rm | Remove a container | docker rm [container]
docker rmi | Remove an image | docker rmi [image]
docker images | List all images | docker images
docker exec | Run a command in a   running container | docker exec [container] [command]
docker logs | View the logs of a   container | docker logs [container]
docker pull | Pull an image from a   registry | docker pull [image]

## Dockerfile:

## Docker Compose:
