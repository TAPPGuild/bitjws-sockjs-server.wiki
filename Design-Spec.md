# SockJS Server

To implement the websocket server, Python's `sockjs` package will be utilized. This is a pretty standard service, and does not need much explanation. Clients subscribe to channels and receive streaming updates.

# Message Queue

For the message queue, AMQP, RabbitMQ and Pika will be used initially. Pika publishers will be able to send messages to a RabbitMQ server, and from there to the Pika consumer in this repository. This consumer will check the messages against the open channels and republish if relevant.

# Authentication and Permissions

To perform authentication properly, this server needs to be aware of User records, as well as how to recognize ownership of messages to ensure they're relayed only to the proper users. This should be done through a registration/configuration process linking the notification publisher and it's users/data to this server. Details TBD.

![bitjws-sockjs-server details](http://i.imgur.com/WwsfkV6.jpg)