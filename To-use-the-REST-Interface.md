Based on instructions found [here](http://traccar.litvak.su/features/rest-api.html).

All REST requests must be prefaced by an initial login:

`http://<SERVER IP ADDRESS>:8082/traccar/rest/login?payload=["admin","admin"]`

List all tracked devices:

`http:// <SERVER IP ADDRESS>:8082/traccar/rest/getDevices`

Get all location data messages in TLT-2H protocol format (where `<FROM>` is the starting time and `<TO>` is the ending time):

`http://<SERVER IP ADDRESS>:8082/traccar/rest/getAllMessages?payload=[<FROM>,<TO>]`

Example:

`http://<SERVER IP ADDRESS>:8082/traccar/rest/getAllMessages?payload=[%222015-01-01%2000:00:00%20GMT%22,%222018-01-01%2023:59:59%20GMT%22]`