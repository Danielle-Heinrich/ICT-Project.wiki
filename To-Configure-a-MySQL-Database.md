This is the second step to setup the server.

If you have not previously done so, please [Install the Base Server](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Install-the-Base-Server).

If you do not currently have MySQL installed, install it.

[Linux MySQL Installation Instructions](https://dev.mysql.com/doc/refman/5.7/en/linux-installation.html)

Start MySQL:

`service mysqld start`

Login to MySQL:

`mysql -u root -p`

Create a new user that will be used by the server to access the database, replacing `<USERNAME>` and `<PASSWORD>` as appropriate:

`sql> create user ‘<USERNAME>’@’%’ identified by ‘<PASSWORD>’;`

`sql> create user ‘<USERNAME>’@’localhost’ identified by ‘<PASSWORD>’;`

Create a database, replacing `<DATABASE>` with an appropriate database name:

`sql> create database <DATABASE>`

Grant database privileges to the newly created user:

`sql> grant all privileges on <DATABASE>.* to '<USERNAME>'@'%';`

`sql> grant all privileges on <DATABASE>.* to '<USERNAME>'@'localhost';`

`sql> flush privileges;`

Check your user grants:

`show grants for ‘<USERNAME>’@’localhost’;`

Next step: [To Setup the MySQL Database with the Server](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Setup-the-MySQL-Database-with-the-Server)