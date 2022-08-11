## Local Installation

Install Docker for Desktop: https://docs.docker.com/get-docker/

## Ubuntu VM installation

* run `snap install docker` as root
* run `docker run hello-world` as non-root (you will have permission errors)
  * create docker group: `sudo groupadd docker`
  * add user to group: `sudo usermod -aG docker $USER`
  * confirm user is part of group: `getent group docker`
  * reboot VM: `reboot` 
  * run docker run hello-world as non-root again (should work now)

## Using Docker 
* Create a dockerfile. Each image should have its own dockerfile specifying build definition to create the image. See example here for our Coderbyte project: https://github.com/RicSegundo/Coderbyte_Ishango/blob/development/dockerfile
* Create a docker-compose.yml file. These are commands that could be typed into the command-line directly, but placing them into a file is more readable. See example here for our Coderbyte project: https://github.com/RicSegundo/Coderbyte_Ishango/blob/development/dockerfile
* list all images: `docker images`
* Build the image and run it: `docker-compose up -d app`
* List all docker containers: `docker ps` (or `docker container ls`)
* Remove an image: `docker rmi -f <image_id>`
* Enter the container while it is running: `docker exec -it ishango_app bash`
* Access the DB inside the docker container: `docker exec -it ishango_app psql -U postgres`
* Kill a process: `docker kill ishango_app`
* remove all unused volumes, containers, images: `docker system prune -af`

## Publish image to Github Container Registry
* https://docs.github.com/en/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions#upgrading-a-workflow-that-accesses-ghcrio
* https://docs.github.com/en/actions/publishing-packages/publishing-docker-images 
* https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry  
* https://zellwk.com/blog/github-actions-deploy/ 

## Blogs
**Postgres on Docker**
* https://hevodata.com/learn/docker-postgresql/ 
* https://www.saltycrane.com/blog/2019/01/how-run-postgresql-docker-mac-local-development/ 
* https://medium.com/@hmajid2301/implementing-sqlalchemy-with-docker-cb223a8296de

**Docker for VSCode**
https://code.visualstudio.com/docs/containers/overview