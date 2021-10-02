Welcome to the docker-tutorial wiki!

# Docker Images and Containers

* Docker is all about Images and Containers.
* Images are the templates/blueprints for Containers, multiple Containers can be created base on one image.
* Images contain multiple layers (1 instruction  = 1 layer) to optimize build speed (caching and re-usability.
* Containers can be listed (docker ps), removed (docker rm) and stopped + stared (docker stop/start).
* Images are either downloaded (docker pull) or created with a Dockerfile and docker build.
* Containers are created with docker run Image can be configured with various options/flags.
* Images can also be listed (docker images), removed (docker rm, docker image prune) and shared (docker push/pull)

![docker Image](https://euuxswablrvfihzxbfml.supabase.in/storage/v1/object/public/github/docker/itops-docker_image-f_mobile.png)

# Use full Docker Commands

* The docker command line interface follows this pattern: ` docker `
* docker images docker container The docker images and container commands grant access to the images and containers. From here, you are permitted to do something with them, 
* hence:
    * docker images ` <COMMAND> `
    * docker container ` <COIMMAND> `
* There are: 
    * `ls` -> lists the resources. 
* `cp` -> copies files/folders between the container and the local file system.
* `create` -> creates new container. 
* `diff` -> inspect changes to files or directories in a running container. logs fetch the logs of a container. pause pauses all processes within one or more containers. rename renames a container. 
* `run` -> runs a new command in a container. 
* `start` -> starts one or more stopped containers. 
* `stop` -> stops one or more running containers. 
* `stats` -> displays a live stream of containers resource usage statistics. 
* `top` -> displays the running processes of a container. 

***

- `docker -version` -> This command is used to get the currently installed version of docker.
- `docker container ls ` -> View containers.
- `docker pull` - `docker pull <image name>` -> This command is used to pull images from the docker repository(hub.docker.com).
- `docker run` - `docker run -it -d <image name>` -> This command is used to create a container from an image.
- `docker run` - `docker run -it -d <image name> --name myfiestcontainer` -> This command name a container.

***

- `docker ps` -> This command is used to list the running containers.
- `docker ps -a` -> This command is used to show all the running and **exited containers**.

***

- `docker exec` - `docker exec -it <container id> bash` -> This command is used to access the running container.
- `docker stop` - `docker stop <container id>` -> This command stops a running container.
- `docker kill` - `docker kill <container id>` -> This command kills the container by stopping its execution immediately. **The difference between ‘docker kill’ and ‘docker stop’ is that ‘docker stop’ gives the container time to shutdown gracefully, in situations when it is taking too much time for getting the container to stop, one can opt to kill it**
- `docker restart` - `docker restart <container id>` -> This command restarts a container.
- `docker prune` - `docker prune<container id>` -> (the best one!) This command removes all stopped containers.

***

- `docker commit` - `docker commit <conatainer id> <username/imagename>` -> This command creates a new image of an edited container on the local system.
- `docker login` -> This command is used to login to the docker hub repository.
- `docker push` - `docker push <username/image name>` -> This command is used to push an image to the docker hub repository.

***

- `docker images` -> This command lists all the locally stored docker images.
- `docker rm` - `docker rm <container id>` -> This command is used to delete a stopped container.
- `docker rmi` - `docker rmi <image-id>` -> This command is used to delete an image from local storage.
- `docker build` - `docker build <path to docker file>` -> This command is used to build an image from a specified docker file.+




