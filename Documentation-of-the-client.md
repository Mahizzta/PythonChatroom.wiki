The client is divided into three methods: receive, send and on_closing.

Receive handles messages coming to the client by decoding the bytes into utf8, so it can be read as a string message. After decoding the bytes, it inserts the message into the tkinter list. If the user has closed the chat client, but not quit it properly, it will break out of the while true statement to avoid memory leaks.

Send handles messages being sent to the server. It gets the string from the tkinter input field, clears the input field, and encodes the string to a bytes type. After encoding the string, it sends it to the server. An if-statement is used to check if the user sent the quit-statement and not just a message, and if so, closes the socket and closes the GUI frame. 

On_closing sends the quit-statement if the user just closes the window, rather than writing the quit-statement.

The tkinter window consists of a frame containing a scrollbar, message list, entry field, and a send button. The message list shows all the current messages that has been received in the client, and every time a new message is received it is added to the end of the list (at the bottom). The entry field holds the user's input and puts it into the string variable "my_msg". The send button has been bound, so it can both be clicked, but also be used by pressing enter.

The socket connection holds the IP and Port, which it prompts the user for at startup. If no port is given, it will default to 33000. When sending messages it is done through a socket. By using AF_INET (Address family, IPv4) and SOCK_STREAM, we set up an IPv4 TCP connection, where messages can be continually sent until either the client terminates the connection, or the server does. By using TCP, much larger messages can be sent through the chat program. Threads are used when receiving messages from the server, to be able to handle messages coming from multiple other clients that also send to the server.