Packet 0x0063: "update host"

pre:  [[Packet 0x0064]]

post: none

This packet gives the client the location of the update server URL, such as http://tmwdata.org/updates/

It is only sent if an update host is specified for the server (there is one in the default configuration) and the client identifies as accepting an update host (which all supported clients do).


![](packets-near-0x0063.png)
