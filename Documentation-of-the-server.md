For our server we chose to use a TCP connection over a UDP one because of the way they are created, a TCP connection having the need of user approval compared to a UDP one. 

The server class will be split up in three functions: accepting new connections, broadcasting messages and handling particular clients.

Accepting connections:

This is a simple function, containing a loop that infinitely awaits incoming connections (while True), logging them and sending a welcome message to the connected clients. The client's address is then saved and the handling clients function is then used.

Handling clients:

After the connection is created and the clients receives a welcome message he/she is then asked to input a username in the chat. The name is then saved a message is sent with further instructions (how to quit the chat GUI). The client is now able to chat with other users connected or quit if it chooses to do so. 

Broadcasting messages:

In this function we basically send the clients's messages to the chat system. This function has a prefix variable where the client's username is assigned.
