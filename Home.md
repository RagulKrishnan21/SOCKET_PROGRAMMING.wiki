Welcome to the SOCKET_PROGRAMMING 


![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/66164e2a-0990-4dd1-bd1a-d003d3bab7b0)


PART 1:

Construct an asynchronous communication (chat box session) between the clients Client-1 & Client-2.
I have deployed two scripts Client.py receives data when the invitation is accepted by the server.py, which serves data by delivering the invitation to the client. Following acceptance of the invitation, messages are exchanged between the server and client.
A server script performs a sequence of functions such as socket (), bind (), listen (), and accept () to communicate with the client.

1. socket() – creates a socket using the address family, socket type and protocol

2. bind() – binds the socket to the given address (hostname, and port number pair)

3. listen() – enables a server to accept connections from the client(s)

4. accept() – waits and accepts connection requests from the client(s)

A client script performs socket(), and connect() to communicate with the server. 
The description of each function used in the server script is given below:

5. Socket () – creates a socket using the address family, socket type and protocol.

6. Connect () – connects to a server socket at address.


***


****Server.py****



```
import time
import socket
import sys

print("\nWelcome to Chat Room\n")
print("Initialising....\n")
time.sleep(1)

# Create a socket object
server_socket = socket.socket()

# Get the host name and IP address
host = socket.gethostname()
ip = socket.gethostbyname(host)
port = 1240

# Bind the socket to the host and port
server_socket.bind((host, port))

print(host, "(", ip, ")\n")

# Get the user's name
name = input(str("Enter your name: "))

# Listen for incoming connections
server_socket.listen(1)

print("\nWaiting for incoming connections...\n")

# Accept the incoming connection
connection, address = server_socket.accept()

print("Received connection from ", address[0], "(", address[1], ")\n")

# Receive the sender's name
sender_name = connection.recv(1024)
sender_name = sender_name.decode()

print(sender_name, "has connected to the chat room\nEnter [e] to exit chat room\n")

# Send the user's name to the sender
connection.send(name.encode())

while True:
    message = input(str("Me : "))
    
    if message == "[e]":
        message = "Left chat room!"
        connection.send(message.encode())
        print("\n")
        break

    connection.send(message.encode())
    
    received_message = connection.recv(1024)
    received_message = received_message.decode()
    
    print(sender_name, ":", received_message)
```

***

**Client.py**

```
import time
import socket
import sys

print("\nWelcome to Chat Room\n")
print("Initialising....\n")
time.sleep(1)

# Create a socket object
client_socket = socket.socket()

# Get the host name and IP address
client_host = socket.gethostname()
ip = socket.gethostbyname(client_host)

print(client_host, "(", ip, ")\n")

# Get the server's address
host = input(str("Enter server address: "))

# Get the user's name
name = input(str("\nEnter your name: "))

port = 1240

print("\nTrying to connect to ", host, "(", port, ")\n")
time.sleep(1)

# Connect to the server
client_socket.connect((host, port))

print("Connected...\n")

# Send the user's name to the server
client_socket.send(name.encode())

# Receive the server's name
server_name = client_socket.recv(1024)
server_name = server_name.decode()

print(server_name, "has joined the chat room\nEnter [e] to exit chat room\n")

while True:
    # Receive messages from the server
    received_message = client_socket.recv(1024)
    received_message = received_message.decode()
    
    print(server_name, ":", received_message)
    
    # Send message to the server
    message = input(str("Me : "))
    
    if message == "[e]":
        message = "Left chat room!"
        client_socket.send(message.encode())
        print("\n")
        break
    
    client_socket.send(message.encode())

```


***
**Output:**

**Server Terminal**

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/2e8b2a33-c461-421b-b0cb-81a30fb8f2e8)


**Client Terminal**

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/95f54447-ef50-4da3-aff4-d969f033db25)


Run a Wireshark/ TCPdump at the SPAN/Promiscuous network switch port and identify the communication between the communicating entities (Admin, Client-1, and Client-2).

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/3597aec0-d1f0-4fa8-9593-defbdea585fc)

***

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/5698dbdd-b52f-47ee-9f41-73dcb6abdaef)
In the above image the first message " hi " sent from the server to the client 

***

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/016e7112-235c-402c-b93a-947d03b29bf6)
In this above image the client sends a response message to Server as " Hello "

***





