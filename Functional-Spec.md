This websocket server will publish notifications to subscribed users. Users will be required to authenticate using bitjws when subscribing to a channel.

Notifications will be read from a message queue, and should be able to originate from a number of publishers. At first the message queue will be AMQP and after Redis. The publishers are likely but not always going to be instances of [flask-bitjws](https://github.com/deginner/flask-bitjws) servers.

![bitjws-sockjs-server overview](http://i.imgur.com/WwsfkV6.jpg)

This server is expected to handle authentication, and therefore needs to be aware of Users as well as ownership of records. To do this, it should cache that data locally. A registration/configuration process should be worked out whereby notification publishers can share User authentication data with the sockjs server.