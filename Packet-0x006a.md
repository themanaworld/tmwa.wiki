Packet 0x006a: "account login error"

pre:  [[Packet 0x0064]]

post: PRETTY

Failure to log in.

Error codes:
* 0: unregistered id
* 1: incorrect password
* 2: expired id (unused?)
* 3: rejected from server (unused?)
* 4: permanently blocked
* 5: client too old (unused?)
* 6: temporary ban (date in 'error message' field)
* 7: server full
* 8: no message
* 99: id erased


![](packets-around-0x006a.png)
