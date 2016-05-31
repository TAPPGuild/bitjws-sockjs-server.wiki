This websocket server will publish notifications to subscribed users. Users will be required to authenticate using bitjws when subscribing to a channel.

Notifications will be read from a message queue, and should be able to originate from a number of publishers. At first the message queue will be AMQP and after Redis. The publishers are likely but not always going to be instances of [flask-bitjws](https://github.com/deginner/flask-bitjws) servers.

![overview](http://i.imgur.com/aaVOJ6I.jpg)