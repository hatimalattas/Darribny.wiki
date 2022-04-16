How to Restore Database Dumps for Postgres in Docker Container:

Step 1: Run a Postgres image in a container with a named volume. In our case, volume name is db-data:
$ docker container run --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -v db-data:/var/lib/postgresql/data -d postgres:14.1

Step 2: Get the container ID by running this command.
$ docker ps

CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS         PORTS                    NAMES
a302570aed6c   postgres:14.1   "docker-entrypoint.s…"   15 minutes ago   Up 7 minutes   0.0.0.0:5432->5432/tcp   postgres

Step 3: Find the volumes available in the Docker container.
Run docker inspect -f '{{ json .Mounts }}' <container_id> | python -m json.tool
$ docker inspect -f '{{ json .Mounts }}' a302570aed6c | python3 -m json.tool

[
    {
        "Type": "volume",
        "Name": "db-data",
        "Source": "/var/lib/docker/volumes/db-data/_data",
        "Destination": "/var/lib/postgresql/data",
        "Driver": "local",
        "Mode": "z",
        "RW": true,
        "Propagation": ""
    }
]

Step 4: Copy dump into the volume
Run docker cp </path/to/dump/in/host> <container_name>:<path_to_volume>
$ docker cp latest.dump postgres:/var/lib/postgresql/data

Step 5: Run a command in a running container
docker exec <container_name> <some_command>
$ docker exec -it a302570aed6c bash

Step 5: Get the database owner to run pg_restore command
pg_restore -U <database_owner> -d <database_name> <path_to_dump>
Make sure darribnydb exists
$ pg_restore -U postgres -d darribnydb /var/lib/postgresql/data/latest.dump

