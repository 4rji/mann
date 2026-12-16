<!-- es: Docker -->
# Docker

Manage containers, images, volumes and networks. Replace `CONTAINER`, `IMAGE:TAG`, `NEW_IMAGE:TAG`, `VOLUME`, `SERVICE`, `USER` and `IP` with real values. `CONTAINER` can be a name or an ID from `docker ps -a`.

What each cleanup command deletes:

| Command                       | Deletes |
|-------------------------------|---------|
| `docker container prune`      | Stopped containers |
| `docker image prune`          | Dangling images (no tag, not used by a container) |
| `docker image prune -a`       | Every image without a container |
| `docker volume prune`         | Unused anonymous volumes |
| `docker volume prune -a`      | Every unused volume, including named ones (your data) |
| `docker builder prune -a`     | All build cache |
| `docker system prune`         | Stopped containers, unused networks, dangling images, dangling build cache |
| `docker system prune -a --volumes` | The above, plus every unused image, all build cache and unused anonymous volumes |

The `prune` commands ask for confirmation unless you add `-f`. Deleted volumes cannot be recovered, so back them up first.

<!-- es: Borrar TODO: contenedores, imágenes, redes, caché y volúmenes (se pierden los datos) -->
## Delete EVERYTHING: containers, images, networks, cache and volumes (data is lost)
`docker ps -aq | xargs -r docker rm -f; docker system prune -af --volumes; docker volume prune -af`

Leaves Docker as if newly installed. It stops and deletes running containers and does not ask for confirmation. The last command is needed because `system prune --volumes` only deletes anonymous volumes since Docker 23.

<!-- es: Borrar todo lo que no se usa, conservando volúmenes y contenedores en ejecución -->
## Delete everything unused, keep volumes and running containers
`docker system prune -a`

The safest way to recover a lot of space. Stopped containers are deleted, along with any changes made inside them.

<!-- es: Borrar todos los contenedores, incluso los que están en ejecución -->
## Delete all containers, including running ones
`docker ps -aq | xargs -r docker rm -f`

Images and named volumes stay. `-r` skips the command when there are no containers.

<!-- es: Borrar solo los contenedores detenidos -->
## Delete stopped containers only
`docker container prune`

<!-- es: Borrar un contenedor (forzar si está en ejecución) -->
## Delete one container (force if running)
`docker rm -f CONTAINER`

Add `-v` to delete its anonymous volumes too.

<!-- es: Borrar todas las imágenes sin contenedor -->
## Delete all images not used by a container
`docker image prune -a`

Stopped containers still count as using their image.

<!-- es: Borrar las imágenes sin etiqueta (dangling, <none>) -->
## Delete untagged images (dangling, <none>)
`docker image prune`

These are usually left behind when you rebuild an image with the same tag.

<!-- es: Borrar las imágenes sin usar creadas hace más de 7 días -->
## Delete unused images created more than 7 days ago
`docker image prune -a --filter "until=168h"`

The filter checks when the image was created, not when you downloaded it.

<!-- es: Borrar una imagen -->
## Delete one image
`docker rmi IMAGE:TAG`

<!-- es: Borrar todos los volúmenes sin usar, incluidos los que tienen nombre (se pierden los datos) -->
## Delete all unused volumes, including named ones (data is lost)
`docker volume prune -a`

Check `docker volume ls` first. A volume counts as unused when no container, running or stopped, refers to it.

<!-- es: Borrar las redes sin usar -->
## Delete unused networks
`docker network prune`

<!-- es: Borrar toda la caché de compilación -->
## Delete all build cache
`docker builder prune -a`

The next build will be slower because it starts from scratch.

<!-- es: Ver cuánto espacio en disco usa Docker -->
## Show how much disk space Docker uses
`docker system df`

Add `-v` for the size of each image, container and volume.

<!-- es: Guardar un contenedor como una nueva imagen (sin sus volúmenes) -->
## Save a container as a new image (without its volumes)
`docker commit CONTAINER NEW_IMAGE:TAG`

Keeps the files you changed or installed inside the container. Data in volumes and bind mounts is not included; back it up separately. The container is paused while it is saved. Any passwords or keys in the container end up in the image, so check before you share it. For an image you need to rebuild later, write a Dockerfile instead.

<!-- es: Guardar un contenedor como una nueva imagen con mensaje y otro comando de inicio -->
## Save a container as a new image with a message and a new start command
`docker commit -m "MESSAGE" --change 'CMD ["bash"]' CONTAINER NEW_IMAGE:TAG`

`--change` applies a Dockerfile instruction such as `CMD`, `ENV`, `EXPOSE` or `WORKDIR`. Repeat it once per instruction.

<!-- es: Guardar un contenedor como imagen y exportarla a un archivo tar.gz -->
## Save a container as an image and export it to a tar.gz file
`docker commit CONTAINER NEW_IMAGE:TAG && docker save NEW_IMAGE:TAG | gzip > BACKUP.tar.gz`

Restore it on any machine with `docker load -i BACKUP.tar.gz`.

<!-- es: Ver los archivos cambiados dentro de un contenedor -->
## Show files changed inside a container
`docker diff CONTAINER`

`A` added, `C` changed, `D` deleted. Run it before `docker commit` to see what will be saved.

<!-- es: Exportar una imagen a un archivo tar.gz -->
## Export an image to a tar.gz file
`docker save IMAGE:TAG | gzip > IMAGE.tar.gz`

Keeps layers, tags and settings.

<!-- es: Cargar una imagen desde un archivo tar.gz -->
## Load an image from a tar.gz file
`docker load -i IMAGE.tar.gz`

<!-- es: Copiar una imagen a otro servidor por SSH sin registro -->
## Copy an image to another host over SSH without a registry
`docker save IMAGE:TAG | gzip | ssh USER@IP docker load`

<!-- es: Exportar el sistema de archivos de un contenedor a un tar -->
## Export a container's filesystem to a tar file
`docker export -o CONTAINER.tar CONTAINER`

Only the files: the history and settings such as `CMD` and `ENV` are lost. Use `docker commit` and `docker save` to keep them.

<!-- es: Crear una imagen desde el tar de un contenedor exportado -->
## Create an image from an exported container tar file
`docker import CONTAINER.tar NEW_IMAGE:TAG`

Pairs with `docker export`. Files made with `docker save` need `docker load`.

<!-- es: Respaldar un volumen en un archivo tar.gz -->
## Back up a volume to a tar.gz file
`docker run --rm -v VOLUME:/data:ro -v "$PWD":/backup alpine tar -czf /backup/VOLUME.tar.gz -C /data .`

Stop the containers that write to the volume first, especially databases.

<!-- es: Restaurar un volumen desde un archivo tar.gz -->
## Restore a volume from a tar.gz file
`docker run --rm -v VOLUME:/data -v "$PWD":/backup:ro alpine tar -xzf /backup/VOLUME.tar.gz -C /data`

Creates the volume if it does not exist. Files with the same name are overwritten.

<!-- es: Listar los contenedores en ejecución -->
## List running containers
`docker ps`

<!-- es: Listar todos los contenedores, incluidos los detenidos -->
## List all containers, including stopped ones
`docker ps -a`

<!-- es: Listar contenedores con nombre, estado y puertos -->
## List containers with name, status and ports
`docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'`

<!-- es: Listar las imágenes -->
## List images
`docker images`

<!-- es: Listar los volúmenes -->
## List volumes
`docker volume ls`

<!-- es: Iniciar un contenedor en segundo plano con un puerto publicado -->
## Run a container in the background with a published port
`docker run -d --name CONTAINER -p 127.0.0.1:8080:80 --restart unless-stopped IMAGE:TAG`

The order is `HOST_PORT:CONTAINER_PORT`. With `127.0.0.1` only this machine can connect. Without it the port is open to the network, and Docker's rules can bypass a firewall such as `ufw`.

<!-- es: Abrir un contenedor temporal que se borra al salir -->
## Open a temporary container that is deleted on exit
`docker run --rm -it IMAGE:TAG sh`

<!-- es: Abrir un contenedor temporal con el directorio actual montado -->
## Open a temporary container with the current directory mounted
`docker run --rm -it -v "$PWD":/work -w /work IMAGE:TAG sh`

Changes made in `/work` are written to your real directory.

<!-- es: Abrir una terminal dentro de un contenedor en ejecución -->
## Open a shell inside a running container
`docker exec -it CONTAINER sh`

Use `bash` instead of `sh` if the image has it. Add `-u root` to enter as root.

<!-- es: Detener todos los contenedores en ejecución -->
## Stop all running containers
`docker ps -q | xargs -r docker stop`

<!-- es: Reiniciar un contenedor -->
## Restart a container
`docker restart CONTAINER`

<!-- es: Iniciar un contenedor automáticamente al arrancar el sistema -->
## Start a container automatically at boot
`docker update --restart unless-stopped CONTAINER`

Use `--restart no` to turn it off. The Docker service must also start at boot.

<!-- es: Seguir los registros (logs) de un contenedor -->
## Follow container logs
`docker logs -f --tail 100 CONTAINER`

<!-- es: Ver el uso de CPU y memoria de los contenedores -->
## Show container CPU and memory usage
`docker stats --no-stream`

Remove `--no-stream` for a live view.

<!-- es: Ver la dirección IP de un contenedor -->
## Show a container's IP address
`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' CONTAINER`

<!-- es: Copiar un archivo de un contenedor al equipo -->
## Copy a file from a container to the host
`docker cp CONTAINER:/path/file .`

<!-- es: Copiar un archivo del equipo a un contenedor -->
## Copy a file from the host to a container
`docker cp FILE CONTAINER:/path/`

<!-- es: Construir una imagen desde el Dockerfile del directorio actual -->
## Build an image from the Dockerfile in the current directory
`docker build -t IMAGE:TAG .`

<!-- es: Construir una imagen sin caché y con la imagen base más reciente -->
## Build an image without cache and with the latest base image
`docker build --no-cache --pull -t IMAGE:TAG .`

<!-- es: Etiquetar una imagen y subirla a un registro -->
## Tag an image and push it to a registry
`docker tag IMAGE:TAG REGISTRY/USER/IMAGE:TAG && docker push REGISTRY/USER/IMAGE:TAG`

Log in first with `docker login REGISTRY`. For Docker Hub use `docker.io` as the registry.

<!-- es: Compose: iniciar los servicios en segundo plano -->
## Compose: start services in the background
`docker compose up -d`

Add `--build` to rebuild the images first. Run Compose commands from the directory that has `compose.yaml`.

<!-- es: Compose: descargar imágenes nuevas y recrear los servicios -->
## Compose: pull new images and recreate services
`docker compose pull && docker compose up -d`

Only services whose image or settings changed are recreated. Volumes are kept.

<!-- es: Compose: seguir los registros (logs) de un servicio -->
## Compose: follow the logs of a service
`docker compose logs -f --tail 100 SERVICE`

<!-- es: Compose: detener y borrar los contenedores, conservando los volúmenes -->
## Compose: stop and delete containers, keep volumes
`docker compose down`

<!-- es: Compose: borrar el proyecto con sus imágenes y volúmenes (se pierden los datos) -->
## Compose: delete the project with its images and volumes (data is lost)
`docker compose down --rmi all --volumes --remove-orphans`

Only affects the current project, not the rest of Docker.
