# Introduction

* Fundamentally, containers were originally designed to be stateless. They don’t have data persistence, and they can’t maintain data when they’re either moved to another node or the container is destroyed.

* There’s no such thing as stateless architecture. State in your application is stored somewhere. It could be in databases, it could be in object storage, etc.

* Application data, including databases, message queues or instrumentation, need dedicated persistent storage. And it’s not just any persistent storage, they need storage with guaranteed performance. 

![image run](https://euuxswablrvfihzxbfml.supabase.in/storage/v1/object/public/github/docker/docker-runing.png)

* This read-write layer will be removed after you remove a container.

# Docker Persistent Storage

* Docker has two types of external data storage.

      Volume
           Anonymous Volumes 
           Named Volumes
      Bind Mounts

## Volume

* ` docker volume --help ` -> To see volume command.
* ` docker volume create <volume name> ` -> To create a volume.
* ` docker volume ls ` -> To see all available volumes.
* ` docker volume inspect <volume name> ` -> To see details fo a volume.
* ` docker volume rm <volume name> ` -> To remove a volume.

* Managed by docker.
* Volumes are folders in your host machine hard drive that are mounted ("made available", mapped) into containers.
* Volumes are made available inside the docker containers.

### Anonymous Volumes

* To create an Anonymous Volumes go to your docker image and give the below instruction.
* ` VOLUME ["{container folder path you're going to access}"] `
* We can add anonymous volumes to our run command as well. No rebuild is needed.
   * `docker run --rm -d --name feeback-app -v /{container folder path you going to access}  -p 3000:80 feedbackapp:volume`
* However, If you create an anonymous volume, It is destroyed once you stopped the container.
* Can not be shared across containers. 
* Created especially for a single container.

### Named Volumes

* These volumes will be protected even container is shut down.
* Great for data that should be persistent but which you don’t need to edit directly.
* Can be shared across containers.
* Can be re-used for the same container.
* Created in general - nit tied to any specific container.
* We cannot create a named value inside of an image like anonymous volumes.
* You can create a volume and attached it when you run the container.
    * `	docker run -d  --name feeback-app -v {name of volume}:/{container folder path you going to access}  -p 3000:80 feedbackapp:volume `
    * `	docker run  --name mongodb -v mongodata:/data/db -d mongo ` -> Mongo Db with volume (Statefull container).


## Bind Mounts

* When we are building a docker image, all our code will be saved as a snapshot inside the container. In another word, if we edit our source code after building the container, those changes will not be mapped to the container.
* Bind Mounts can address this issue.
* This is great for persistent, editable (by you) data. 
    * Eg:- Source Code.
* The run command is a bit similar to named volumes. But you add two volumes. 

   * ` docker run --rm -d  -name feeback-app -v {name of volume}:/{container folder path you going to access} -v  "{absolute path for your code}:{container folder path or working directory}" -p 3000:80 feedbackapp:volume `

   * ` docker run -d -p 3000:80 --rm -name feedback-app -v feedback:/app/feedback -v "F:\Study\docker-tutorial\3. Managing Data & Working with Volumes\data-volumes-01-starting-setup:/app" feedback-node:volume ` -> Sample

* Location on the host file system, not tied to any specific container.
* Survives container shutdown/restart/removal on the host file system.
* Can be reused for the same container.

# Argument and Environment variables

* Docker supports build-time Arguments and runtime Environment variables.

## Argument (ARG)

* Can define inside the docker file.
* Cannot assessable for outside world or application code.
* Only use inside the docker file.
* We can plug values into a docker image without hardcoding it when the image is building.

![usage of arg](https://euuxswablrvfihzxbfml.supabase.in/storage/v1/object/public/github/docker/argument-docker.png)

* set in the build time ` docker build . --rm  --label "Created-BY-Akalanka" -t "feedback-node:dev" --build-arg DEFAULT_PORT=8000 `

## Environment Variables (ENV)

* Can define inside the docker file.
* Can set by command.
* Can assessable for docker image and application code.

![env-docker](https://euuxswablrvfihzxbfml.supabase.in/storage/v1/object/public/github/docker/env-docker.png)

* set in the build time ` docker run -d -p 3000:80 --env PORT=8080  --name feedbackapp  feedback-node:env `
 

 











