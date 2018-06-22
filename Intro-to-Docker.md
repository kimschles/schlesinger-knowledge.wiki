## Intro to Docker 
[Prep Your Docker Environment](https://docs.docker.com/get-started/#prepare-your-docker-environment)

https://nodejs.org/en/docs/guides/nodejs-docker-webapp/

Check the version of Docker 

`docker --version`

More information about your Docker installation
`docker info` 



2 Things are Required:
1. Dockerfile 
1. Code for your app 


### Create a Docker image 

`docker build -t <nameofimage> .` 

### Run the Image

`docker run -p 4000:80 <nameofimage>`

Benefits of Docker: 
* Spinning up new executables, not running an entirely differnt OS 

## List Docker CLI commands

* `docker`
* `docker container --help`

## Display Docker version and info
* `docker --version`
* `docker version` 
* `docker info` 

## Execute Docker image
* `docker run hello-world` 

## List Docker images
* `docker image ls` 

## List Docker containers (running, all, all in quiet mode)
* `docker container ls` 
* `docker container ls --all` 
* `docker container ls -aq` 
