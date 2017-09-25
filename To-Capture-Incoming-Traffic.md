Initially, devices forwarded their location data to a port used by the Traccar service.

![](https://github.com/Danielle-Heinrich/ICT-Project/blob/master/Capture3.PNG?raw=true)

If you want to capture and forward data while running Traccar, you will need to configure your devices to forward to a port which is not currently in use by the server (which includes ports utilised by Traccar).

You will need to ensure ingress and egress access to the chosen unused port (check your firewall rules and access and security settings for cloud-based environments).

You will need three port numbers in total:

`<PORT1>` - Port configured on devices, must not be in use by the server

`<PORT2>` - Port used by the localhost only, must not be in use by the server

`<PORT3>` - Port that devices originally forwarded location data to, used by Traccar Server

If you do not currently have TCPDump installed, install it.

If you do not currently have Socket CAT (Socat) installed, install it.

Set up a listener to listen for UDP packets and forward to Traccar Server:

`socat UDP-LISTEN:<PORT2>,reuseaddr,fork TCP:127.0.0.1:<PORT3> &`

Set up a listener to listen for TCP packets from devices and forward to the UDP listener configured above:

`socat TCP-LISTEN:<PORT1>,reuseaddr,fork UDP4:127.0.0.1:<PORT2> &`

Start the service:

`/opt/traccar/bin/startDaemon.sh`

If you want to capture the traffic forwarded to `<PORT2>` and save as a PCAP file:

`tcpdump -vv -i lo -w <FILENAME>.pcap udp port <PORT2>`

![](https://github.com/Danielle-Heinrich/ICT-Project/blob/master/Capture.PNG?raw=true)

Alternatively, if you want to capture the traffic forwarded to <PORT2> and forward it to an external server, use the following. The external server must be listening on the port that the feed is forwarding to:

`tcpdump -vv -i lo w – udp port <PORT2> | nc <EXTERNAL SERVER IP ADDRESS> <EXTERNAL SERVER PORT>`

You can verify this is working by listening on an external server and feeding the input to a PCAP file

`sudo nc -lkv <EXTERNAL SERVER PORT> > <FILENAME>.pcap`

![](https://github.com/Danielle-Heinrich/ICT-Project/blob/master/Capture2.png?raw=true)