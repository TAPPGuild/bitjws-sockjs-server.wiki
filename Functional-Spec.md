# Authentication

Users will be required to subscribe to a channel by making a signed bitjws request using the 'GET' message format. For example, if a User wishes to subscribe to their balance channel for [desw](https://github.com/deginner/desw), then they would sign a bitjws message as if sending to the Get Balance REST endpoint, but instead send the message to the bitjws-sockjs-server. The server then checks incoming notications to see if they are balance updates for that User, and publishes them to the User's channel, if so.



