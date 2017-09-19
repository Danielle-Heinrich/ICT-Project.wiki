This is the third step to setup the server.

If you have not previously done so, please [Install the Base Server](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Install-the-Base-Server), [Configure a MySQL Database](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Configure-a-MySQL-Database) and [Setup the MySQL Database with the Server](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Setup-the-MySQL-Database-with-the-Server).

Based on instructions found [here](http://traccar.litvak.su/installation.html).

Ensure Traccar service is stopped:

`/opt/traccar/bin/stopDaemon.sh`

Drop and re-create the MySQL database (this is to ensure the database is empty):

`mysql -u root -p`

`sql> drop database <DATABASE>;`

`sql> create database <DATABASE>;`

Change to the Traccar directory:

`cd /opt/traccar`

Download the war file into directory:

`wget "https://github.com/Danielle-Heinrich/ICT-Project/raw/master/traccar-web.war"`

Open the following file with a text editor of your choice:

`/opt/traccar/conf/traccar.xml`

Add the following lines to the end of the file:

`<entry key='web.type'>old</entry>`

`<entry key='web.application'>/opt/traccar/traccar-web.war</entry>`

`<entry key='event.enable'>false</entry>`

`<entry key='event.overspeedHandler'>false</entry>`

`<entry key='event.overspeed.notRepeat'>true</entry>`

`<entry key='event.motionHandler'>false</entry>`

`<entry key='event.geofenceHandler'>false</entry>`

`<entry key='event.alertHandler'>false</entry>`

`<entry key='event.ignitionHandler'>false</entry>`

`<entry key='event.statusHandler'>false</entry>`

`<entry key='event.maintenanceHandler'>false</entry>`

`<entry key='database.insertPosition'>
    INSERT INTO positions (device_id, protocol, serverTime, time, valid, latitude, longitude, altitude, speed, course, address, other) VALUES (:deviceId, :protocol, :now, :deviceTime, :valid, :latitude, :longitude, :altitude, :speed, :course, :address, :attributes);
</entry>`

`<entry key='database.selectLatestPositions'>
    SELECT id, protocol, device_id AS deviceId, serverTime, time AS deviceTime, time AS fixTime,
    valid, latitude, longitude, altitude, speed, course, address, other AS attributes
    FROM positions WHERE id IN (SELECT latestPosition_id FROM devices);
</entry>`

`<entry key='database.updateLatestPosition'>
    UPDATE devices SET latestPosition_id = :id WHERE id = :deviceId;
</entry>`

`<entry key='database.ignoreUnknown'>false</entry>`

`<entry key='database.selectUsersAll'>
    SELECT u.id, u.login AS name, u.password AS hashedPassword, u.salt, u.email, u.readOnly AS readonly,
    u.expirationDate AS expirationTime, u.blocked AS disabled, u.admin,
    us.speedUnit, us.centerLatitude AS latitude, us.centerLongitude AS longitude,
    us.zoomLevel AS zoom
    FROM users AS u
    LEFT OUTER JOIN user_settings us ON us.id = u.userSettings_id
</entry>`

`<entry key='database.loginUser'>
    SELECT u.id, u.login AS name, u.password AS hashedPassword, u.salt, u.email, u.readOnly AS readonly,
    u.expirationDate AS expirationTime, u.blocked AS disabled, u.admin,
    us.speedUnit, us.centerLatitude AS latitude, us.centerLongitude AS longitude,
    us.zoomLevel AS zoom
    FROM users AS u
    LEFT OUTER JOIN user_settings AS us ON us.id = u.userSettings_id
    WHERE u.email = :email
</entry>`

`<entry key='database.selectServers'>
    SELECT s.id, s.bingMapsKey AS bingKey,
    us.speedUnit, us.centerLatitude AS latitude, us.centerLongitude AS longitude,
    us.zoomLevel AS zoom
    FROM application_settings AS s
    LEFT OUTER JOIN user_settings AS us ON us.id = s.userSettings_id
</entry>`

`<entry key='database.selectDevicePermissions'>
    SELECT u.id AS userId, d.id AS deviceId FROM users AS u, devices AS d WHERE u.admin = 1
    UNION
    SELECT ud.users_id AS userId, ud.devices_id AS deviceId FROM users_devices AS ud
    INNER JOIN users AS u ON ud.users_id=u.id
    WHERE u.admin=0 AND u.readOnly=0
</entry>`

Open the following file with a text editor of your choice:

`/opt/traccar/conf/default.xml`

Delete or comment out the following lines:

`<entry key='database.changelog'>/opt/traccar/schema/changelog-master.xml</entry>`

`<entry key='database.selectGroupPermissions'>
    SELECT userId, groupId FROM user_group
</entry>`

`<entry key='database.selectAttributeAliases'>
    SELECT * FROM attribute_aliases
</entry>`

**Comment out** the following lines:

`<entry key='database.selectDevicesAll'>
    SELECT * FROM devices;
</entry>`

`<entry key='database.selectGroupsAll'>
    SELECT * FROM groups;
</entry>`

Start the service:

`/opt/traccar/bin/startDaemon.sh`

Stop the service:

`/opt/traccar/bin/stopDaemon.sh`

Open the following file with a text editor of your choice:

`/opt/traccar/conf/default.xml`

**Uncomment** the following lines:

`<!-- <entry key='database.selectDevicesAll'>
    SELECT * FROM devices;
</entry> -->`

`<!-- <entry key='database.selectGroupsAll'>
    SELECT * FROM groups;
</entry> -->`

Start the service:

`/opt/traccar/bin/startDaemon.sh`

Clear any browser-based cookies related to your server.

Verify everything is working by navigating to the browser-based interface:

`http://<SERVER IP ADDRESS>:8082`

Email = admin

Password = admin

Congratulations! You should now be successfully setup!