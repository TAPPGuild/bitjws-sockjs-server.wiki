# Authentication

Users will be required to subscribe to a channel by making a signed bitjws request using the 'GET' message format. For example, if a User wishes to subscribe to their balance channel for [desw](https://github.com/deginner/desw), then they would sign a bitjws message as if sending to the Get Balance REST endpoint, but instead send the message to the bitjws-sockjs-server.

Once subscribed, the user will be able to stream further notifications without additional authentication. Notifications are also expected to be bitjws signed, by the originating service (i.e. the flask-bitjws server behind the bitjws-sockjs-server).

# Message Queue

Notification publishers will submit messages for sockjs publishing by placing them in a queue (AMQP then soon Redis). Multiple publishers should be able to use a queue, and are expected to sign messages before sending. The bitjws-sockjs-server receives the signed messages and re-publishes them using websockets to any relevant, subscribed users.

