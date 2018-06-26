## Directives 
[Dockerfile Gotchas](http://kimh.github.io/blog/en/docker/gotchas-in-writing-dockerfile-en/)

`COPY` 
* [The COPY instruction copies new files or directories from <src> and adds them to the filesystem of the container at the path <dest>.](https://docs.docker.com/engine/reference/builder/#copy)
* copy directories or files from the source and add them to the destination container's filesystem 
* `COPY <src> <dest>`
* `COPY say_hello.sh /mydir/` 

`ADD` 
* [The ADD instruction copies new files, directories or remote file URLs from <src> and adds them to the filesystem of the image at the path <dest>.](https://docs.docker.com/engine/reference/builder/#add)
* `ADD` lets you copy directories, files or files from URLS from the source and adds them to the filesystem of an image 
* `ADD` lets you add local files to your docker image 
    * Local to what? 

`COPY` vs. `ADD` 
* `COPY` adds files to a container 
* `ADD` adds files to an image 

`CMD` 
* `CMD` allows you to treat your docker container like an executable binary 

`ENTRYPOINT` 
* [An ENTRYPOINT allows you to configure a container that will run as an executable.](https://docs.docker.com/engine/reference/builder/#entrypoint)
* Allows you to id which executable should be run when a container is started from your image 

`CMD` vs. `ENTRYPOINT` 

`RUN` 
* create a new container, start it and run a process in it

`EXEC` 
* when you want to run a command in an existing container 

`RUN` vs `EXEC` 
* [Docker Run vs. Exec](https://hackernoon.com/docker-run-vs-exec-deep-dive-into-their-differences-19a1041735a3)