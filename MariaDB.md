## Dumps

### Create dump
`mysqldump -u [uname] -p db_name > db_backup.sql`

### Restore dump
`mysql --database=db_name --user=root --host=127.0.0.1 --port=3306 < db_backup.sql`