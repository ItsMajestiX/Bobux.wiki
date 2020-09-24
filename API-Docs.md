# WIP, DO NOT USE ANYTHING ON THIS PAGE (I have no idea what I'm doing)

* connect via websockets
* authentication consists of name, secret key (both probably random value from 0 to 2^256-1), use HMAC-SHA256 to verify key
* permission levels:
* * read: get stuff about users
* * write: set bobux values
* * link: be able to write to steam/discord ids
* * admin: execute raw sqlite
