## Dumps

### Create dump
`mysqldump -u [uname] -p db_name > db_backup.sql`

### Restore dump
`mysql --database=db_name --user=root --host=127.0.0.1 --port=3306 < db_backup.sql`


## PRIVILEGES
[source](https://chartio.com/resources/tutorials/how-to-grant-all-privileges-on-a-database-in-mysql/)

`mysql> GRANT ALL PRIVILEGES ON database_name.* TO 'username'@'localhost';`

With that command, we’ve told MySQL to:
* GRANT the PRIVILEGES of type ALL (thus everything of course). Note: Most modern MySQL installations do not require the optional PRIVILEGES keyword.
* These privileges are for database_name and it applies to all tables of that database, which is indicated by the .* that follows.
* These privileges are assigned to username when that username is connected through locally, as specified by @'localhost'. To specify any valid host, replace 'localhost' with '%'.

As a final step following any updates to the user privileges, **be sure to save the changes** by issuing the FLUSH PRIVILEGES command from the mysql prompt:

`mysql> FLUSH PRIVILEGES;`
`Query OK, 0 rows affected (0.01 sec)`