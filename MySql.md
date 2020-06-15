
## USERS

### List of users
`SELECT user, host FROM mysql.user;`

### Delete a user
`DROP USER 'database_user@'localhost';`

### Grant permissions to a MySQL user account
`GRANT ALL PRIVILEGES ON *.* TO 'database_user'@'localhost';`

### Revoke permissions to a MySQL user account
`REVOKE ALL PRIVILEGES ON database_name.* TO 'database_user'@'localhost';`


