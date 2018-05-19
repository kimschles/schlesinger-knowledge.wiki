## Intro to Docker 
()[https://docs.docker.com/get-started/#prepare-your-docker-environment]

Check the version of Docker 
`docker --version`

More information about your Docker installation
`docker info` 


3 Things are Requried:
1. Dockerfile 
1. requirements.txt
1. Code for your app 


### Crate a Docker image 
`docker build -t <nameofimage> .` 


Benefits of Docker: 
* Spinning up new executables, not running an entirely differnt OS 

## List Docker CLI commands
docker
docker container --help

## Display Docker version and info
docker --version
docker version
docker info

## Execute Docker image
docker run hello-world

## List Docker images
docker image ls

## List Docker containers (running, all, all in quiet mode)
docker container ls
docker container ls --all
docker container ls -aq
