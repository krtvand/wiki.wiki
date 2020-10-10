## Best practice
- Use one container per process. because orkestrators monitor process with PID 1

- downloading/deleting large files should be executed at one RUN command

- use --squash to merge multiple layers into one. but building will be slow, because unchanged layers must be rebuild always

- RUN command always creates new layer

- use `ENTRYPOINT ["ping", "www.google.com"]` (exec) instead of `ENTRYPOINT ping www.google.com` (shell)


### restore mysqldump:

`cat ~/dump.sql | docker exec -i container_name /usr/bin/mysql -u root --password=pass db_name`

### run docker container with non root user
to avoid volume permissions problems

`docker run -it --rm --volume $(pwd):/source --user $(id -u):$(id -g) ubuntu` 