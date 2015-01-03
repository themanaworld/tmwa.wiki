Packet 0x2728: "update account reg2"

pre:  [[Packet 0x2b10]]

post: [[Packet 0x2729]]

Update account's login-stored variables.

These start with ## and are unused because:

1. They didn't work at all before I started working on the server.
2. We only run one char-server so we might as well store vars there.
3. The meaning would be weird anyway.


![](packets-around-0x2728.png)
