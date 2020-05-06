### restore mysqldump:

`cat ~/dump.sql | docker exec -i container_name /usr/bin/mysql -u root --password=pass db_name`

### run docker container with non root user
to avoid volume permissions problems

`docker run -it --rm --volume $(pwd):/source --user $(id -u):$(id -g) ubuntu` 