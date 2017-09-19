This is the first step to setup the server.

The following instructions for setting up the server are for a Linux environment with a public IP address.
Other platform versions of the base server are available [here](https://github.com/tananaev/traccar/releases/tag/v3.9).

You will need to ensure ingress and egress access to ports 8082 and 5030 at a minimum (check your firewall rules and access and security settings for cloud-based environments).

If you do not currently have Java runtime installed, install it.

If you do not currently have a file extraction program, install one.

In a directory of your choice, download and unzip the Traccar Server (v3.9):

`wget "https://github.com/Danielle-Heinrich/ICT-Project/raw/master/traccar-linux-3.9.zip"`

`unzip traccar-linux-3.9.zip`

Run the installer:

`./traccar.run`

Start the service:

`/opt/traccar/bin/startDaemon.sh`

Verify everything is working by navigating to the browser-based interface:

`http://<SERVER IP ADDRESS>:8082`

Email = admin

Password = admin


Next step: [To Configure a MySQL Database](https://github.com/Danielle-Heinrich/ICT-Project/wiki/To-Configure-a-MySQL-Database)