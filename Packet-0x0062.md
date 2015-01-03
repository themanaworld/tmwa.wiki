Packet 0x0062: "change password result"

pre:  [[Packet 0x2741]]

post: PRETTY

Sent by the character server with the response of a password change request.

Status:
    0: The account was not found.
    1: Success.
    2: The old password was incorrect.
    3: The new password was too short.


![](packets-around-0x0062.png)
