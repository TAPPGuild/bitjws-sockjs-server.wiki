# SockJS Server

To implement the websocket server, Python's `sockjs` package will be utilized. This is a pretty standard service, and does not need much explanation. Clients subscribe to channels and receive streaming updates.

# Message Queue

Notification publishers will submit messages for sockjs publishing by placing them in a queue (AMQP then soon Redis). Multiple publishers should be able to use a queue, and are expected to sign messages before sending. The bitjws-sockjs-server receives the signed messages and re-publishes them using websockets to any relevant, subscribed users.

# Authentication and Permissions

Users will be required to subscribe to a channel by sending a bitjws signed message. Once subscribed, they will be able to stream further notifications without additional authentication. Notifications are also expected to be bitjws signed, by the originating service (i.e. the flask-bitjws server behind the bitjws-sockjs-server).

To perform authentication properly, this server needs to be aware of User records, as well as how to recognize ownership of messages to ensure they're relayed only to the proper users. This should be done through a registration/configuration process linking the notification publisher and it's users/data to this server,

![bitjws-sockjs-server details](http://i.imgur.com/WwsfkV6.jpg)