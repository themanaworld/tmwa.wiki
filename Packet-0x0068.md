Packet 0x0068: "delete character"

pre:  [[Packet 0x006b]]

post: [[Packet 0x006f]], [[Packet 0x0070]], [[Packet 0x2afe]], [[Packet 0x2b12]], [[Packet 0x3821]], [[Packet 0x3824]], [[Packet 0x3826]]

Delete an existing character.

There is no authentication on the server besides what has
already been performed to create the connection. "Are you sure?"
is solely the client's job.


![](packets-around-0x0068.png)
