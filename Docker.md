### restore mysqldump:

cat ~/dump.sql | docker exec -i container_name /usr/bin/mysql -u root --password=pass db_name