Packet 0x2724: "block status"

pre:  [[Packet 0x2b0e]]

post: [[Packet 0x2731]]

Set an account's blocked status, see 0x006a but add one.

The only really useful values here are 0 ("unblock") and
5 ("block"). Don't use this for state 7 ("ban") because it
requires a timestamp argument.


![](packets-around-0x2724.png)
