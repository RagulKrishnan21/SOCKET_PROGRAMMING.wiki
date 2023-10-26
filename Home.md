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

The Client machines (Client-1 or client 2) and Admin machines are installed in different VMsor same. All the machines are interconnected
through a network switch with different IP addresses. The admin runs a program that generates 2048-bit RSA public and private keys for a Client that wants to communicate. Admin generates 2048-bit RSA public and private keys for Client-1 and Client-2. The private keys are distributed to client machines, and public keys are stored in a structure in the admin machine. When Client-1 wants to send a message to Client-2, it encrypts the messages with the public key of Client-2. Client-2 decrypts the message with its private key. A similar communication pattern from Client-2 to Client-1 needs to be maintained.

Server.py 

```
import socket
import rsa
# Load public and private keys from files
with open("public.pem", "rb") as f:
 public_key = rsa.PublicKey.load_pkcs1(f.read())
with open("private.pem", "rb") as f:
 private_key = rsa.PrivateKey.load_pkcs1(f.read())
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = ('localhost', 54321)
server_socket.bind(server_address)
server_socket.listen(1)
print("Waiting for a connection...")
client_socket, client_address = server_socket.accept()
print(f"Connection from {client_address}")
while True:
 # Receiving message from client
 client_message = client_socket.recv(1024)
 print(client_message)
 client_message = rsa.decrypt(client_message, private_key)
 print("Client:", client_message.decode())
 # Sending message from server to client
 server_response = input("Server: ")
 client_socket.send(rsa.encrypt(server_response.encode(), public_key))
 if server_response.lower() == 'exit':
 break
client_socket.close()
server_socket.close()

```
Client.py
```
import socket
import rsa
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = ('localhost', 54321)
client_socket.connect(server_address)
# Load public and private keys from files
with open("public.pem", "rb") as f:
 public_key = rsa.PublicKey.load_pkcs1(f.read())
with open("private.pem", "rb") as f:
 private_key = rsa.PrivateKey.load_pkcs1(f.read())
while True:
 # Sending message from client to server
 client_message = input("Client: ")
 client_socket.send(rsa.encrypt(client_message.encode(), public_key))
 # Receiving message from server
 server_response = client_socket.recv(1024)
 print(server_response)
 server_response = rsa.decrypt(server_response, private_key)
 print("Server:", server_response.decode())
 if client_message.lower() == 'exit':
 break
client_socket.close()


```

Client to server & server to client

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/9f07accb-6e0d-4845-b3b8-619010d54703)


Wireshark Traffic

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/5e1005f9-3fec-4c75-98bf-d397b4e12ef9)



***


**RSA two way communication between 2 clients**

Server.py

```
import socket
import threading
import rsa
# generating the public key and the private key
public_key, private_key = rsa.newkeys(1024)
with open("public.pem", "wb") as f:
 f.write(public_key.save_pkcs1("PEM"))
with open("private.pem", "wb") as f:
 f.write(private_key.save_pkcs1("PEM"))
# Define the server host and port
HOST = '0.0.0.0' # Use '0.0.0.0' to accept connections from any IP address
PORT = 12345
# Create a socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
# Bind the socket to the host and port
server_socket.bind((HOST, PORT))
# Listen for incoming connections
server_socket.listen(2) # Allow up to 2 clients to connect
# List to hold client connections
client_connections = []
def handle_client(client_socket):
 while True:
 try:
 message = client_socket.recv(1024)
 with open("private.pem", "rb") as f:
 private_key = rsa.PrivateKey.load_pkcs1(f.read())
 plain_text = rsa.decrypt(message, private_key)
 plain_text = plain_text.decode('utf-8')
 if plain_text=='exit':
 break
 if not message:
 break
 # Broadcast the message to all connected clients
 for connection in client_connections:
 if connection != client_socket:
 with open("public.pem", "rb") as f:
 public_key = rsa.PublicKey.load_pkcs1(f.read())
 plain_text = rsa.encrypt(plain_text.encode(),public_key)
 connection.send(plain_text)
 except ConnectionResetError:
 break
 # Remove the disconnected client from the list
 client_connections.remove(client_socket)
 client_socket.close()
while True:
 print("Server is listening for incoming connections...")
 client_socket, client_address = server_socket.accept()
 print(f"Accepted connection from {client_address}")
 client_connections.append(client_socket)
 # Create a new thread to handle the client
 client_thread = threading.Thread(target=handle_client, args=(client_socket,))
 client_thread.start()

```
Client.py

```
import socket
import threading
import rsa
# Define the server host and port
HOST = '192.168.219.133' # Change this to the server's address
PORT = 12345
def receive_messages(client_socket):
 while True:
 try:
 message = client_socket.recv(1024)
 with open("private.pem", "rb") as f:
 private_key = rsa.PrivateKey.load_pkcs1(f.read())
 plain_text = rsa.decrypt(message, private_key)
 if plain_text =='exit':
 break
 print("\n")
 print(f"Received: {plain_text.decode()}")
 except ConnectionResetError:
 print("Disconnected from the server.")
 break
# Create a socket for the client
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
# Connect to the server
client_socket.connect((HOST, PORT))
# Start a thread to receive and display messages
receive_thread = threading.Thread(target=receive_messages, 
args=(client_socket,))
receive_thread.start()
# Send messages to the server
while True:
 with open("public.pem", "rb") as f:
 public_key = rsa.PublicKey.load_pkcs1(f.read())
 message = input("Enter the message to send : ")
 msg = message
 if message == 'exit':
 break
 else:
 message = rsa.encrypt(message.encode(),public_key)
 client_socket.send(message)

```

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/504ecbb7-6f60-43dc-abd2-3ecae3e2e51a)

Wireshark Traffic 

![image](https://github.com/RagulKrishnan21/SOCKET_PROGRAMMING/assets/140303514/538c1446-af58-4946-9172-155ad3c44ae3)

