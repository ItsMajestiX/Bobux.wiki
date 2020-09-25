# WIP, DO NOT USE ANYTHING ON THIS PAGE (I have no idea what I'm doing)

* connect via websockets
* authentication consists of name, secret key (both probably random value from 0 to 2^256-1), use HMAC-SHA256 to verify key
* permission levels:
* * read: get stuff about users
* * write: set bobux values
* * link: be able to write to steam/discord ids, create new users
* * admin: execute raw sqlite, create new api tokens

## read commands
* get player by bobux id
* get player by steam id
* get player by discord id
* return top x players

## write commands
* set bobux by bobux id (maybe steam/discord too)

## link commands
* set steam id by discord id
* set discord id by steam id
* create new user with discord id
* create new user with steam id

## admin commands
* send raw sqlite
* create new api token
