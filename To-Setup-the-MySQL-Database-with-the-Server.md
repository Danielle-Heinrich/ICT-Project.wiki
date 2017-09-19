This is the third step to setup the server.

If you have not previously done so, please [Install the Base Server](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Install-the-Base-Server) and [Configure a MySQL Database](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Configure-a-MySQL-Database).

Based on instructions found [here](https://www.traccar.org/mysql/).

Ensure Traccar service is stopped:

`/opt/traccar/bin/stopDaemon.sh`

Open the following file with a text editor of your choice:

`/opt/traccar/conf/traccar.xml`

Delete or comment out the following lines:

`<entry key='database.driver'>org.h2.Driver</entry>`

`<entry key='database.url'>jdbc:h2:/home/user/Documents/traccar/target/database</entry>`

`<entry key='database.user'>sa</entry>`

`<entry key='database.password'></entry>`

Add the following lines, where `<DATABASE>` is the name of the database created, `<USERNAME>` is the name of the database user created, and `<PASSWORD>` is the password of the user created:

`<entry key='database.driver'>com.mysql.jdbc.Driver</entry>`

`<entry key='database.url'>jdbc:mysql://localhost:3306/<DATABASE>?allowMultiQueries=true&amp;autoReconnect=true&amp;useUnicode=yes&amp;characterEncoding=UTF-8&amp;sessionVariables=sql_mode=''</entry>`

`<entry key='database.user'><USERNAME></entry>`

`<entry key='database.password'><PASSWORD></entry>`

Start the service:

`/opt/traccar/bin/startDaemon.sh`

Verify everything is working by navigating to the browser-based interface:

`http://<SERVER IP ADDRESS>:8082`

Email = admin

Password = admin

Verify database tables have been created:

`mysql -u root -p`

`sql> use <DATABASE>;`

`sql> show tables;`

Next step: [Install the Modified Web Interface](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Install-the-Modified-Web-Interface)