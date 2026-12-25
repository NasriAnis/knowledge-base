Some example of syscall for accessing the internet :
## socket
```
int socket(int domain, int type, int protocol)
```
Type of file (We say **a socket is a type of file** because, in Unix/Linux, **the kernel exposes sockets through the _same file-descriptor interface_ as regular files**. Not because a socket _is stored on disk_ — but because it behaves like a file _from the process’s point of view_ ).

The networking file concept is called a socket, and that creates an endpoint for communication and returns a file descriptor that refers to that endpoint. it behaves like a file because it is.
## Bind
```
int bind(int sockfd, struct sockaddr *addr, socklen_t addrlen)
```
this syscall takes as first argument the `sockfd` the socket syscall file descriptor. 

when a socket is created with socket it exists in a name space (address family) but has no address assigned to it, bind assigns the address specified by `addr` to the socket referred to by the file descriptor.
## struct sockaddr
```
struct sockaddr {
	uint16_t sa_family;
	uint8_t sa_data[14];
};

struct sockaddr_in {
	uint16_t sin_family;
	uint16_t sin_port;
	uint32_t sin_addr;
	uint8_t __pad[8];
}
```
these are just data, that is 16 bytes in length that represents a socket address, its a generic type because the very first two bytes specifies the type of socket `sa_family`

there is also a `sockaddr_in` that is a specific type of `sockaddr` also 16 byte sin size and also start with the same 2 bytes and uses the data in to represent the port and the interface address to bind to as well as 8 byte of padding.

these lives in memory and we specify what we want :
```
struct sockaddr_in {
	AF_INET;
	htons(80);
	{inet_addr("127.0.0.1")};
	uint8_t __pad[8];
}
```

The type of family we gonna specify is `AF_INET` that is a constant of 2. takes 2 bytes

Second parameter is the port that will be specified by `htons(80)` that means host to networking translation, here its just gonna convert the number to big endian. takes 2 bytes

the next thing to specify is the interface we wanna get ready to bound to `{inet_addr("127.0.0.1")}` saved in big endian. takes 4 bytes

and finally the padding.

we can find those in memory :
![](../../Files/Attachments/Pasted%20image%2020260128135105.png)
whats in red is the padding look before.
## listen
```
int listen(int sockfd, int backlog)
```

we need to listen for connection, makes the socket refereed by sockfd as a passive socket to accept requests using accept syscall.
## accept
```
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen)
```

used with connection based socket types (SOCK_STREAM, SOCK_SEQPACKET). It extracts the first connection request on the queue of pending connections for the listening socket, and returns a new file descriptor referring to that socket.

result a new socket, with a new file descriptor that represent a direct communication over that specific connection.
## Steps to accept TCP/IP network connections
![](../../Files/Attachments/Pasted%20image%2020260128140055.png)

## HTTP over a socket

Recall the previous note about steps to accept network connections. someone connected and talking to our process the program that we built and sent us an HTTP request (GET /HTTP/1.0).

we can directly write to the file descriptor of the connection using the write() syscall
![](../../Files/Attachments/Pasted%20image%2020260128140822.png)

So we just got a HTTP request and sent an HTTP response. this is a (prehistoric) way that a web server operates it did not read from the get request it just sent something every time a connection is done and close it.

what if in the HTTP request we get a flag `GET /flag HTTP/1.0`: this time we will read the request using the read(), parsing and manipulation opening the flag and reading it then sending a HTTP response depending on the flag.
![](../../Files/Attachments/Pasted%20image%2020260128141400.png)

## Handle many clients with fork

We talked about the steps we need to perform in order to accept a network connection over TCP/IP.

but what happens when we have multiple requests? its not possible to go one at a time we need to handle everything at once.

there is a syscall for that
### fork
fork creates a new process by duplicating the calling process. the new process is referred to as the child process. the calling process is referred to as the parent process.

how do this works? what happens is on success the PID of the child process is returned in the parent, and 0 is returned in the child.

we can do different computation since we know who is the child and the parent, these two new processes can be executed in different code because we have a value to compare against.

we get a duplicate of the parent process, some things are updated. and modifying one doesn't modify the other.

![](../../Files/Attachments/Pasted%20image%2020260128143344.png)
![](../../Files/Attachments/Pasted%20image%2020260128143354.png)

![](../../Files/Attachments/Pasted%20image%2020260128143416.png)
![](../../Files/Attachments/Pasted%20image%2020260128143425.png)

![](../../Files/Attachments/Pasted%20image%2020260128143440.png)
![](../../Files/Attachments/Pasted%20image%2020260128143449.png)
