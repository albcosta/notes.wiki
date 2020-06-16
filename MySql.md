### Connect to database
`mysql -u USERNAME -p`

## DATABASES

### Create a database
`CREATE DATABASE database_name;`

or

`CREATE DATABASE IF NOT EXISTS database_name;`

### List of all databases
`SHOW DATABASES;`

### Delete a database
`DROP DATABASE database_name;`

### Show all tables
`SHOW TABLES;`

### Show table fields
`DESCRIBE pet;`

## USERS

### List of users
`SELECT user, host FROM mysql.user;`

### Delete a user
`DROP USER 'database_user@'localhost';`

### Grant permissions to a MySQL user account
`GRANT ALL PRIVILEGES ON *.* TO 'database_user'@'localhost';`

### Revoke permissions to a MySQL user account
`REVOKE ALL PRIVILEGES ON database_name.* TO 'database_user'@'localhost';`

### Show permissions assigned to a user account
`SHOW GRANTS FOR 'database_user'@'localhost';`

### Change user password
`ALTER USER 'userName'@'localhost' IDENTIFIED BY 'New-Password-Here'`

or

`UPDATE mysql.user SET Password=PASSWORD('new-password-here') WHERE User='user-name-here' AND Host='host-name-here';`

### Reload privileges
`FLUSH PRIVILEGES;`
