**View images on your computer**

`docker images`


**Run a container (-i & -t gives interactive shell)**

`docker run -it containerName`

Example: 

`docker run -it ubuntu`


**View active containers**

`docker ps`

**View all containers**

`docker ps -a`

**View latest container created**

`docker ps -l`

**Start a container**

`docker start containerIdOrName`

Example:

| CONTAINER ID  | IMAGE | COMMAND | CREATED | STATUS | PORTS | NAMES |
|---|---|---|---|---|---|---|
| d9b100f2f636 | ubuntu | "/bin/bash" | About an hour ago | Exited (0) 10 minutes ago |   | sharp_volhard |
                                    
`docker start d9b100f2f636`

OR

`docker start sharp_volhard`

**Creating a new container**
You can give the container a name with --name and have it remove itself when stopped with --rm

**Stop a container**

`docker stop sharp_volhard`

**Delete a container**

`docker rm sharp_volhard`

**Commit changes in container to a docker image**

`docker commit -m "What you did to the image" -a "Author Name" container_id repository/new_image_name`

-m (commit message) 
-a (specify author)

## Push Docker Image to Repo
### Login to Docker Hub

`docker login -u docker-registry-username`

 Note: If your Docker registry username is different from the local username you used to create the image, you will have to tag your image with your registry username. For the example given in the last step, you would type:

`docker tag sammy/ubuntu-nodejs docker-registry-username/ubuntu-nodejs`

### Push your image

`docker push docker-registry-username/docker-image-name`

## Pull an image

`docker pull sammy/ubuntu-nodejs`