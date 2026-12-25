## 1. socket

sites :
https://filippo.io/linux-syscall-table/  // from this site you have a search box to search anything about the linux system it gives a link to documentation and source code, really good site

https://man7.org/ different man pages. https://man7.org/linux/man-pages/index.html

We will create a socket using assembly and syscalls, that by setting arguments to registers and calling syscall.

first before calling syscall we need to now what is the value we need to pass to registers so when we call syscall it does what we need, we will take a look at [Linux syscalls](../../Systems/Linux/Linux%20syscalls.md) and find the socket syscall :

| %rax | System call | %rdi       | %rsi     | %rdx         | %r10 | %r8 | %r9 |
| :--- | :---------- | :--------- | :------- | :----------- | :--- | :-- | :-- |
| 41   | sys_socket  | int family | int type | int protocol |      |     |     |

we found it ! the next step is to know what integer does all of `family, type, protocol`, when writing in a higher level language we pass words (docu on words can be found using the site specified above or [here](https://filippo.io/linux-syscall-table/)) that refers to numbers we can search for those in a specific directory in the Linux kernel: `/usr/include`

we can initiate a search using : `grep -r "what you need" /usr/include` and see what it refers to.

for example lets say we want to use the `AF_INET` red the docs, we will initiate this :

```
hacker@building-a-web-server~socket:~$ grep -r "AF_INET" /usr/include
/usr/include/x86_64-linux-gnu/bits/socket.h:#define AF_INET		PF_INET
hacker@building-a-web-server~socket:~$ grep -r "PF_INET" /usr/include
/usr/include/x86_64-linux-gnu/bits/socket.h:#define PF_INET		2	/* IP protocol family.  */
```

we found that `AF_INET` is defined as `PF_INET` and that it is equal to 2.

we set the RDI register to 2, and do the same for the other arguments.

we may wish to call `socket(AF_INET, SOCK_STREAM, 0)` :

```
hacker@building-a-web-server~socket:~$ grep -r "SOCK_STREAM" /usr/include
/usr/include/x86_64-linux-gnu/bits/socket_type.h:  SOCK_STREAM = 1,
```

```assembly
.intel_syntax noprefix
.global _start
_start:
mov rdi, 2
mov rsi, 1
mov rdx, 0
mov rax, 41
syscall // socket

xor rdi, rdi
mov rax, 60
syscall // exit with value 0
```

## 2. bind

here comes the hard part, so now we need to create a struct :

```
struct sockaddr_in {
	uint16_t sin_family;
	uint16_t sin_port;
	uint32_t sin_addr;
	uint8_t __pad[8];
}
```

and then pass its address to bind syscall:

```
int bind(int sockfd, struct sockaddr *addr, socklen_t addrlen)
```

with :
	`sin_family` = `AF_INET` = 2
	`sin_port` = 80
	`sin_addr` = 0.0.0.0
	`__pad[8]` = always zero
	`sockfd` = socket file descriptor, return value of the socket syscall stored in RAX
	`addrlen` = address length

Now we need to push data corresponding to the struct to the stack refresher in [Network syscalls](../../Systems/Linux/Network%20syscalls.md)

`sin_family` takes 2 bytes at RSP, `sin_port` takes 2 bytes at RSP+2 (big endian), `sin_addr` takes 4 bytes at RSP+4 (big endian) and the padding takes 8 bytes at RSP+8.

```
mov word ptr [rsp], 2 # sin_family = AF_INET (2 bytes) 
mov word ptr [rsp+2], 0x5000 # sin_port = 80 in network byte order (2 bytes) 
mov dword ptr [rsp+4], 0x0 # sin_addr = 0.0.0.0 (4 bytes) 
mov qword ptr [rsp+8], 0x0 # sin_zero padding (8 bytes)
```

this is our struct

now lets attack bind:

| %rax | System call | %rdi   | %rsi                    | %rdx        | %r10 | %r8 | %r9 |
| :--- | :---------- | :----- | :---------------------- | :---------- | :--- | :-- | :-- |
| 49   | sys_bind    | int fd | struct sockaddr *umyaddr | int addrlen |      |     |     |
```
mov rdi, rax
lea rsi, [rsp]
mov rdx, 16
mov rax, 49
syscall
```

## 3. listen

now we need to listen for incoming connections using the listen syscall.

```
int listen(int sockfd, int backlog)
```

the syscall for listen is :

| %rax | System call | %rdi   | %rsi        | %rdx | %r10 | %r8 | %r9 |
| :--- | :---------- | :----- | :---------- | :--- | :--- | :-- | :-- |
| 50   | sys_listen  | int fd | int backlog |      |      |     |     |
- backlog represents : The backlog argument defines the maximum length to which the  queue  of pending  connections  for sockfd may grow.  If a connection request arrives when the queue is full, the client may receive an error  with  an indication  of ECONNREFUSED or, if the underlying protocol supports re‐transmission, the request may be ignored so that a later  reattempt  at connection succeeds.

in our case we will set it to 0, and the fd to the same fd of socket.

```
mov rsi, 0x0
mov rax, 50
syscall
```

## 4. accept

Once your socket is listening, it’s time to actively accept incoming connections. the [accept](https://man7.org/linux/man-pages/man2/accept.2.html) syscall, which waits for a client to connect. When a connection is established, it returns a new socket file descriptor dedicated to communication with that client and fills in a provided address structure (such as a `struct sockaddr_in`) with the client’s details.

```
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen)
```

| %rax | System call | %rdi   | %rsi                            | %rdx               | %r10 | %r8 | %r9 |
| :--- | :---------- | :----- | :------------------------------ | :----------------- | :--- | :-- | :-- |
| 43   | sys_accept  | int fd | struct sockaddr *upeer_sockaddr | int *upeer_addrlen |      |     |     |

fd is the value of socket and the rest is initialized to NULL.

```
xor rdx, rdx
xor rsi, rsi
mov rax, 43
syscall
```

## 5. Static response

in order to send packets using the sockets, we will use the write syscall with our accept file descriptor.  we will send a fixed HTTP response (`HTTP/1.0 200 OK\r\n\r\n`) to any client that connects.

for that we need first to read the input with the read syscall then write syscall then close syscall.

| %rax | System call | %rdi            | %rsi            | %rdx         | %r10 | %r8 | %r9 |
| :--- | :---------- | :-------------- | :-------------- | :----------- | :--- | :-- | :-- |
| 1    | sys_write   | unsigned int fd | const char *buf | size_t count |      |     |     |

| %rax | System call | %rdi            | %rsi | %rdx | %r10 | %r8 | %r9 |
| :--- | :---------- | :-------------- | :--- | :--- | :--- | :-- | :-- |
| 3    | sys_close   | unsigned int fd |      |      |      |     |     |

| %rax | System call | %rdi            | %rsi      | %rdx         | %r10 | %r8 | %r9 |
| :--- | :---------- | :-------------- | :-------- | :----------- | :--- | :-- | :-- |
| 0    | sys_read    | unsigned int fd | char *buf | size_t count |      |     |     |

```
mov rdi, rax

lea rsi, [rsp+200]
mov rdx, 1024
mov rax, 0
syscall

mov byte ptr [rsp+100], 'H'
mov byte ptr [rsp+101], 'T'
mov byte ptr [rsp+102], 'T'
mov byte ptr [rsp+103], 'P'
mov byte ptr [rsp+104], '/'
mov byte ptr [rsp+105], '1'
mov byte ptr [rsp+106], '.'
mov byte ptr [rsp+107], '0'
mov byte ptr [rsp+108], ' '
mov byte ptr [rsp+109], '2'
mov byte ptr [rsp+110], '0'
mov byte ptr [rsp+111], '0'
mov byte ptr [rsp+112], ' '
mov byte ptr [rsp+113], 'O'
mov byte ptr [rsp+114], 'K'
mov byte ptr [rsp+115], 0x0D
mov byte ptr [rsp+116], 0x0A
mov byte ptr [rsp+117], 0x0D
mov byte ptr [rsp+118], 0x0A

lea rsi, [rsp+100]
mov rdx, 19
mov rax, 1
syscall

mov rax, 3
syscall
```

full code till now:

```
.intel_syntax noprefix
.global _start
_start:
mov rdi, 2
mov rsi, 1
mov rdx, 0
mov rax, 41
syscall

mov word ptr [rsp], 2
mov word ptr [rsp+2], 0x5000
mov dword ptr [rsp+4], 0x0
mov qword ptr [rsp+8], 0x0

mov rdi, rax
lea rsi, [rsp]
mov rdx, 16
mov rax, 49
syscall

mov rsi, 0x0
mov rax, 50
syscall

xor rdx, rdx
xor rsi, rsi
mov rax, 43
syscall

mov rdi, rax

lea rsi, [rsp+200]
mov rdx, 1024
mov rax, 0
syscall

mov byte ptr [rsp+100], 'H'
mov byte ptr [rsp+101], 'T'
mov byte ptr [rsp+102], 'T'
mov byte ptr [rsp+103], 'P'
mov byte ptr [rsp+104], '/'
mov byte ptr [rsp+105], '1'
mov byte ptr [rsp+106], '.'
mov byte ptr [rsp+107], '0'
mov byte ptr [rsp+108], ' '
mov byte ptr [rsp+109], '2'
mov byte ptr [rsp+110], '0'
mov byte ptr [rsp+111], '0'
mov byte ptr [rsp+112], ' '
mov byte ptr [rsp+113], 'O'
mov byte ptr [rsp+114], 'K'
mov byte ptr [rsp+115], 0x0D
mov byte ptr [rsp+116], 0x0A
mov byte ptr [rsp+117], 0x0D
mov byte ptr [rsp+118], 0x0A

lea rsi, [rsp+100]
mov rdx, 19
mov rax, 1
syscall

mov rax, 3
syscall

xor rdi, rdi
mov rax, 60
syscall

```

## 6. Dynamic response

for a dynamic response we need to open and read whats inside the received demand that initiate the accept, so after read we need to open the file, read it for us to write the response.

| %rax | System call | %rdi                 | %rsi            | %rdx         | %r10 | %r8 | %r9 |
| :--- | :---------- | :------------------- | :-------------- | :----------- | :--- | :-- | :-- |
| 2    | sys_open    | const char *filename | int flags       | int mode     |      |     |     |
```                      
.intel_syntax noprefix
.global _start
_start:
sub rsp, 2048  # Increased for safety
mov rdi, 2
mov rsi, 1
mov rdx, 0
mov rax, 41
syscall

mov word ptr [rsp], 2
mov word ptr [rsp+2], 0x5000
mov dword ptr [rsp+4], 0x0
mov qword ptr [rsp+8], 0x0

mov rdi, rax
lea rsi, [rsp]
mov rdx, 16
mov rax, 49
syscall

mov rsi, 0x0
mov rax, 50
syscall # listen

xor rdx, rdx
xor rsi, rsi
mov rax, 43
syscall # accept

mov r9, rax
mov rdi, rax # fd of accept
lea rsi, [rsp+200]
mov rdx, 1024
mov rax, 0
syscall # read

mov r12, rax

######################## processing to get the url ########################
lea rsi, [rsp+200] # Point to the start of the request buffer

# 1. Skip the Method (GET/POST/etc) by scanning for the first space
find_start:
    mov al, byte ptr [rsi]
    inc rsi # Move to next char
    cmp al, ' ' # Is it a space?
    jne find_start # If not, keep looking

# At this point, rsi points to the character *after* the first space.
# This is the start of the path (e.g., the "/" in "/tmp/...")
lea rdi, [rsp+400] # Destination for path
xor rdx, rdx # Counter

copy_path:
    mov al, byte ptr [rsi + rdx]
    cmp al, ' ' # Stop at the next space (end of path)
    je done_copy
    cmp al, 0 # Stop at null terminator (safety)
    je done_copy
   
    mov byte ptr [rdi + rdx], al
    inc rdx
    jmp copy_path

done_copy:
    mov byte ptr [rdi + rdx], 0

# rdx number of charctere copied
# rdi path rsp + 400

##################################################
mov r8, rdx
lea rdi, [rsp+400]
mov rsi, 0
mov rdx, 0
mov rax, 2
syscall # open return fd of the file

mov r10, rax

# read from memory where the url is saved
mov rdi, r10
lea rsi, [rsp+600]
mov rdx, 1024  # Increased to handle larger files; lab might not need >16, but safe
mov rax, 0
syscall # read returns bytes read in rax

mov r8, rax    # Update r8 with actual bytes read

mov rdi, r10
mov rax, 3
syscall # close

######################### ok response #######################
mov byte ptr [rsp+100], 'H'
mov byte ptr [rsp+101], 'T'
mov byte ptr [rsp+102], 'T'
mov byte ptr [rsp+103], 'P'
mov byte ptr [rsp+104], '/'
mov byte ptr [rsp+105], '1'
mov byte ptr [rsp+106], '.'
mov byte ptr [rsp+107], '0'
mov byte ptr [rsp+108], ' '
mov byte ptr [rsp+109], '2'
mov byte ptr [rsp+110], '0'
mov byte ptr [rsp+111], '0'
mov byte ptr [rsp+112], ' '
mov byte ptr [rsp+113], 'O'
mov byte ptr [rsp+114], 'K'
mov byte ptr [rsp+115], 0x0D
mov byte ptr [rsp+116], 0x0A
mov byte ptr [rsp+117], 0x0D
mov byte ptr [rsp+118], 0x0A
lea rsi, [rsp+100]

mov rdi, r9
mov rdx, 19
mov rax, 1
syscall
############################################################

mov rdi, r9
mov rdx, r8
lea rsi, [rsp+600]  # Fixed: Use the file content buffer
mov rax, 1
syscall # write the file contents

mov rdi, r9
mov rax, 3
syscall

add rsp, 2048  # Match the increased sub

xor rdi, rdi
mov rax, 60
syscall
```

## 7. Loop

we will iterate through  accept-read-write-close so it can handle on request at a time:

```
.intel_syntax noprefix
.global _start
_start:
sub rsp, 2048  # Increased for safety
mov rdi, 2
mov rsi, 1
mov rdx, 0
mov rax, 41
syscall

mov r13, rax

mov word ptr [rsp], 2
mov word ptr [rsp+2], 0x5000
mov dword ptr [rsp+4], 0x0
mov qword ptr [rsp+8], 0x0

mov rdi, rax
lea rsi, [rsp]
mov rdx, 16
mov rax, 49
syscall

mov rsi, 0x0
mov rax, 50
syscall # listen

loop:
    mov rdi, r13 # socket fd
    xor rdx, rdx
    xor rsi, rsi
    mov rax, 43
    syscall # accept

    mov r9, rax
    mov rdi, rax # fd of accept
    lea rsi, [rsp+200]
    mov rdx, 1024
    mov rax, 0
    syscall # read

    mov r12, rax

    ######################## processing to get the url ########################
    lea rsi, [rsp+200] # Point to the start of the request buffer

    # 1. Skip the Method (GET/POST/etc) by scanning for the first space
    find_start:
        mov al, byte ptr [rsi]
        inc rsi # Move to next char
        cmp al, ' ' # Is it a space?
        jne find_start # If not, keep looking

    # At this point, rsi points to the character *after* the first space.
    # This is the start of the path (e.g., the "/" in "/tmp/...")
    lea rdi, [rsp+400] # Destination for path
    xor rdx, rdx # Counter

    copy_path:
        mov al, byte ptr [rsi + rdx]
        cmp al, ' ' # Stop at the next space (end of path)
        je done_copy
        cmp al, 0 # Stop at null terminator (safety)
        je done_copy
       
        mov byte ptr [rdi + rdx], al
        inc rdx
        jmp copy_path

    done_copy:
        mov byte ptr [rdi + rdx], 0

    # rdx number of charctere copied
    # rdi path rsp + 400

    ##################################################
    mov r8, rdx
    lea rdi, [rsp+400]
    mov rsi, 0
    mov rdx, 0
    mov rax, 2
    syscall # open return fd of the file

    mov r10, rax

    # read from memory where the url is saved
    mov rdi, r10
    lea rsi, [rsp+600]
    mov rdx, 1024  # Increased to handle larger files; lab might not need >16, but safe
    mov rax, 0
    syscall # read returns bytes read in rax

    mov r8, rax    # Update r8 with actual bytes read

    mov rdi, r10
    mov rax, 3
    syscall # close

    ######################### ok response #######################
    mov byte ptr [rsp+100], 'H'
    mov byte ptr [rsp+101], 'T'
    mov byte ptr [rsp+102], 'T'
    mov byte ptr [rsp+103], 'P'
    mov byte ptr [rsp+104], '/'
    mov byte ptr [rsp+105], '1'
    mov byte ptr [rsp+106], '.'
    mov byte ptr [rsp+107], '0'
    mov byte ptr [rsp+108], ' '
    mov byte ptr [rsp+109], '2'
    mov byte ptr [rsp+110], '0'
    mov byte ptr [rsp+111], '0'
    mov byte ptr [rsp+112], ' '
    mov byte ptr [rsp+113], 'O'
    mov byte ptr [rsp+114], 'K'
    mov byte ptr [rsp+115], 0x0D
    mov byte ptr [rsp+116], 0x0A
    mov byte ptr [rsp+117], 0x0D
    mov byte ptr [rsp+118], 0x0A
    lea rsi, [rsp+100]

    mov rdi, r9
    mov rdx, 19
    mov rax, 1
    syscall
    ############################################################

    mov rdi, r9
    mov rdx, r8
    lea rsi, [rsp+600]  # Fixed: Use the file content buffer
    mov rax, 1
    syscall # write the file contents

    mov rdi, r9
    mov rax, 3
    syscall

    jmp loop

add rsp, 2048  # Match the increased sub

xor rdi, rdi
mov rax, 60
syscall
```

## 8. GET server with fork (full code)

final code is :
```
.intel_syntax noprefix
.global _start
_start:
sub rsp, 2048  # Increased for safety
mov rdi, 2
mov rsi, 1
mov rdx, 0
mov rax, 41
syscall

mov r13, rax

mov word ptr [rsp], 2
mov word ptr [rsp+2], 0x5000
mov dword ptr [rsp+4], 0x0
mov qword ptr [rsp+8], 0x0

mov rdi, rax
lea rsi, [rsp]
mov rdx, 16
mov rax, 49
syscall

mov rsi, 0x0
mov rax, 50
syscall # listen

loop:
    mov rdi, r13 # socket fd
    xor rdx, rdx
    xor rsi, rsi
    mov rax, 43
    syscall # accept

    mov r9, rax

    mov rax, 57
    syscall # fork

    cmp rax, 0
    je child

    mov rdi, r9 # we close the connection in the parent process for every program run
    mov rax, 0x3 # syscall value for close()
    syscall # close(conn)
    jmp loop # jump to the request loop to accept a new connection

child:
    mov rdi, r13    # Close the listening socket in child
    mov rax, 3
    syscall         # close(listen_fd)

    mov rdi, r9 # fd of accept
    lea rsi, [rsp+200]
    mov rdx, 1024
    mov rax, 0
    syscall # read

    mov r12, rax

    ######################## processing to get the url ########################
    lea rsi, [rsp+200] # Point to the start of the request buffer

    # 1. Skip the Method (GET/POST/etc) by scanning for the first space
    find_start:
        mov al, byte ptr [rsi]
        inc rsi # Move to next char
        cmp al, ' ' # Is it a space?
        jne find_start # If not, keep looking

    # At this point, rsi points to the character *after* the first space.
    # This is the start of the path (e.g., the "/" in "/tmp/...")
    lea rdi, [rsp+400] # Destination for path
    xor rdx, rdx # Counter

    copy_path:
        mov al, byte ptr [rsi + rdx]
        cmp al, ' ' # Stop at the next space (end of path)
        je done_copy
        cmp al, 0 # Stop at null terminator (safety)
        je done_copy

        mov byte ptr [rdi + rdx], al
        inc rdx
        jmp copy_path

    done_copy:
        mov byte ptr [rdi + rdx], 0

    # rdx number of charctere copied
    # rdi path rsp + 400

    ##################################################
    mov r8, rdx
    lea rdi, [rsp+400]
    mov rsi, 0
    mov rdx, 0
    mov rax, 2
    syscall # open return fd of the file

    mov r10, rax

    # read from memory where the url is saved
    mov rdi, r10
    lea rsi, [rsp+600]
    mov rdx, 1024  # Increased to handle larger files; lab might not need >16, but safe
    mov rax, 0
    syscall # read returns bytes read in rax

    mov r8, rax    # Update r8 with actual bytes read

    mov rdi, r10
    mov rax, 3
    syscall # close

    ######################### ok response #######################
    mov byte ptr [rsp+100], 'H'
    mov byte ptr [rsp+101], 'T'
    mov byte ptr [rsp+102], 'T'
    mov byte ptr [rsp+103], 'P'
    mov byte ptr [rsp+104], '/'
    mov byte ptr [rsp+105], '1'
    mov byte ptr [rsp+106], '.'
    mov byte ptr [rsp+107], '0'
    mov byte ptr [rsp+108], ' '
    mov byte ptr [rsp+109], '2'
    mov byte ptr [rsp+110], '0'
    mov byte ptr [rsp+111], '0'
    mov byte ptr [rsp+112], ' '
    mov byte ptr [rsp+113], 'O'
    mov byte ptr [rsp+114], 'K'
    mov byte ptr [rsp+115], 0x0D
    mov byte ptr [rsp+116], 0x0A
    mov byte ptr [rsp+117], 0x0D
    mov byte ptr [rsp+118], 0x0A
    lea rsi, [rsp+100]

    mov rdi, r9
    mov rdx, 19
    mov rax, 1
    syscall
    ############################################################

    mov rdi, r9
    mov rdx, r8
    lea rsi, [rsp+600]  # Fixed: Use the file content buffer
    mov rax, 1
    syscall # write the file contents

    mov rdi, r9
    mov rax, 3
    syscall

    # EXIT the child process instead of jumping to loop
    xor rdi, rdi
    mov rax, 60
    syscall         # exit(0)

add rsp, 2048  # Match the increased sub

xor rdi, rdi
mov rax, 60
syscall
```

before reading anything after the accept syscall we first call the fork instruction that returns in rax 0 for the child process and anything else for the parent process we end up doing an if statement to make the parent connection close using closing the fd of the accept process and we make it redo the loop of the accept etc, then for the child we make it jump to the normal execution but i has to close the socket `close(r13)` at the start of the child process (r13 is your listening socket) that closes the listening socket, handles one request and exits.

we also add at the end of the loop an exit with code 0 at RDI.

## 9. POST server (full code)

first what is a post server ? An **HTTP POST request** is a method used by a client (like a web browser or application) to send data to a web server to create or update a resource. The data is included in the **body** of the request message, rather than the URL.

```
.intel_syntax noprefix
.global _start
_start:
sub rsp, 2048
mov rdi, 2
mov rsi, 1
mov rdx, 0
mov rax, 41
syscall

mov r13, rax

mov word ptr [rsp], 2
mov word ptr [rsp+2], 0x5000
mov dword ptr [rsp+4], 0x0
mov qword ptr [rsp+8], 0x0

mov rdi, rax
lea rsi, [rsp]
mov rdx, 16
mov rax, 49
syscall

mov rsi, 0x0
mov rax, 50
syscall # listen

loop:
    mov rdi, r13
    xor rdx, rdx
    xor rsi, rsi
    mov rax, 43
    syscall # accept

    mov r9, rax

    mov rax, 57
    syscall # fork

    cmp rax, 0
    je child

    mov rdi, r9
    mov rax, 0x3
    syscall # close(conn)
    jmp loop

child:
    mov rdi, r13    # Close the listening socket in child
    mov rax, 3
    syscall

    mov rdi, r9     # fd of accept
    lea rsi, [rsp+500]  # Changed: store request at rsp+500
    mov rdx, 1024
    mov rax, 0
    syscall # read

    mov r12, rax    # r12 = total bytes read

    ######################## processing to get the url ########################
    lea rsi, [rsp+500]  # Changed: read from rsp+500

    # Skip the Method
    find_start:
        mov al, byte ptr [rsi]
        inc rsi
        cmp al, ' '
        jne find_start

    # Copy path to rsp+100 (safe location)
    lea rdi, [rsp+100]  # Changed: store path at rsp+100
    xor rdx, rdx

    copy_path:
        mov al, byte ptr [rsi + rdx]
        cmp al, ' '
        je done_copy
        cmp al, 0
        je done_copy

        mov byte ptr [rdi + rdx], al
        inc rdx
        jmp copy_path

    done_copy:
        mov byte ptr [rdi + rdx], 0

    # Open file with correct flags: O_WRONLY|O_CREAT = 0101 octal = 65 decimal
    lea rdi, [rsp+100]  # Changed: path is at rsp+100
    mov rsi, 65         # O_WRONLY (1) | O_CREAT (64)
    mov rdx, 0777       # permissions
    mov rax, 2
    syscall

    mov r10, rax        # r10 = file descriptor

    # Find body (look for \r\n\r\n)
    lea rsi, [rsp+500]  # Changed: request is at rsp+500
    xor rcx, rcx

    find_body:
        mov al, byte ptr [rsi + rcx]
        cmp al, 0x0D
        jne next_byte
        
        mov al, byte ptr [rsi + rcx + 1]
        cmp al, 0x0A
        jne next_byte
        
        mov al, byte ptr [rsi + rcx + 2]
        cmp al, 0x0D
        jne next_byte
        
        mov al, byte ptr [rsi + rcx + 3]
        cmp al, 0x0A
        jne next_byte
        
        # Found it! Body starts at [rsi + rcx + 4]
        add rcx, 4
        jmp found_body

    next_byte:
        inc rcx
        jmp find_body

    found_body:
        # rcx = header length (including \r\n\r\n)
        # Body length = total_read - header_length
        mov rdx, r12        # rdx = total bytes read
        sub rdx, rcx        # rdx = body length

        # Write body to file
        mov rdi, r10                # file descriptor
        lea rsi, [rsp + 500 + rcx]  # Changed: start of body (request at 500 + offset)
        mov rax, 1
        syscall # write

        # Close file
        mov rdi, r10
        mov rax, 3
        syscall

    ######################### ok response #######################
    mov byte ptr [rsp+200], 'H'
    mov byte ptr [rsp+201], 'T'
    mov byte ptr [rsp+202], 'T'
    mov byte ptr [rsp+203], 'P'
    mov byte ptr [rsp+204], '/'
    mov byte ptr [rsp+205], '1'
    mov byte ptr [rsp+206], '.'
    mov byte ptr [rsp+207], '0'
    mov byte ptr [rsp+208], ' '
    mov byte ptr [rsp+209], '2'
    mov byte ptr [rsp+210], '0'
    mov byte ptr [rsp+211], '0'
    mov byte ptr [rsp+212], ' '
    mov byte ptr [rsp+213], 'O'
    mov byte ptr [rsp+214], 'K'
    mov byte ptr [rsp+215], 0x0D
    mov byte ptr [rsp+216], 0x0A
    mov byte ptr [rsp+217], 0x0D
    mov byte ptr [rsp+218], 0x0A

    # Send HTTP response
    mov rdi, r9
    lea rsi, [rsp+200]
    mov rdx, 19
    mov rax, 1
    syscall
    ############################################################

    # Close connection
    mov rdi, r9
    mov rax, 3
    syscall

    # EXIT the child process
    xor rdi, rdi
    mov rax, 60
    syscall
```

## 10. GET and POST server

#todo This code does not work yet. Likely reasons:
- `cmp rsi, 4` compares an address. After the method scan, `rsi` is `rsp+500+4` for `GET ` and `rsp+500+5` for `POST `, so compare with `lea rcx, [rsp+505]` / `cmp rsi, rcx`.
- `copy_path` stores the path at `rsp+100`, but `get:` opens `rsp+400`.
- `get:` sends the file before the `HTTP/1.0 200 OK` header. The header must come first.

```
.intel_syntax noprefix
.global _start
_start:
sub rsp, 2048
mov rdi, 2
mov rsi, 1
mov rdx, 0
mov rax, 41
syscall

mov r13, rax

mov word ptr [rsp], 2
mov word ptr [rsp+2], 0x5000
mov dword ptr [rsp+4], 0x0
mov qword ptr [rsp+8], 0x0

mov rdi, rax
lea rsi, [rsp]
mov rdx, 16
mov rax, 49
syscall

mov rsi, 0x0
mov rax, 50
syscall # listen

loop:
    mov rdi, r13
    xor rdx, rdx
    xor rsi, rsi
    mov rax, 43
    syscall # accept

    mov r9, rax

    mov rax, 57
    syscall # fork

    cmp rax, 0
    je child

    mov rdi, r9
    mov rax, 0x3
    syscall # close(conn)
    jmp loop

child:
    mov rdi, r13    # Close the listening socket in child
    mov rax, 3
    syscall

    mov rdi, r9     # fd of accept
    lea rsi, [rsp+500]  # Changed: store request at rsp+500
    mov rdx, 1024
    mov rax, 0
    syscall # read

    mov r12, rax    # r12 = total bytes read

    ######################## processing to get the url ########################
    lea rsi, [rsp+500]  # Changed: read from rsp+500

    # Skip the Method
    find_start:
        mov al, byte ptr [rsi]
        inc rsi
        cmp al, ' '
        jne find_start

    # Copy path to rsp+100 (safe location)
    cmp rsi, 4
    je post
    mov rbx, 0

    continue:
        lea rdi, [rsp+100]  # Changed: store path at rsp+100
        xor rdx, rdx

    copy_path:
        mov al, byte ptr [rsi + rdx]
        cmp al, ' '
        je done_copy
        cmp al, 0
        je done_copy

        mov byte ptr [rdi + rdx], al
        inc rdx
        jmp copy_path

    done_copy:
        mov byte ptr [rdi + rdx], 0

    cmp rbx, 1
    je postreq

    cmp rbx, 0
    jmp get

    postreq:
        # Open file with correct flags: O_WRONLY|O_CREAT = 0101 octal = 65 decimal
        lea rdi, [rsp+100]  # Changed: path is at rsp+100
        mov rsi, 65         # O_WRONLY (1) | O_CREAT (64)
        mov rdx, 0777       # permissions
        mov rax, 2
        syscall

        mov r10, rax        # r10 = file descriptor

        # Find body (look for \r\n\r\n)
        lea rsi, [rsp+500]  # Changed: request is at rsp+500
        xor rcx, rcx

        find_body:
            mov al, byte ptr [rsi + rcx]
            cmp al, 0x0D
            jne next_byte
            
            mov al, byte ptr [rsi + rcx + 1]
            cmp al, 0x0A
            jne next_byte
            
            mov al, byte ptr [rsi + rcx + 2]
            cmp al, 0x0D
            jne next_byte
            
            mov al, byte ptr [rsi + rcx + 3]
            cmp al, 0x0A
            jne next_byte
            
            # Found it! Body starts at [rsi + rcx + 4]
            add rcx, 4
            jmp found_body

        next_byte:
            inc rcx
            jmp find_body

        found_body:
            # rcx = header length (including \r\n\r\n)
            # Body length = total_read - header_length
            mov rdx, r12        # rdx = total bytes read
            sub rdx, rcx        # rdx = body length

            # Write body to file
            mov rdi, r10                # file descriptor
            lea rsi, [rsp + 500 + rcx]  # Changed: start of body (request at 500 + offset)
            mov rax, 1
            syscall # write

            # Close file
            mov rdi, r10
            mov rax, 3
            syscall
        jmp finish

    get:
        mov r8, rdx
        lea rdi, [rsp+400]
        mov rsi, 0
        mov rdx, 0
        mov rax, 2
        syscall # open return fd of the file

        mov r10, rax

        # read from memory where the url is saved
        mov rdi, r10
        lea rsi, [rsp+600]
        mov rdx, 1024  # Increased to handle larger files; lab might not need >16, but safe
        mov rax, 0
        syscall # read returns bytes read in rax

        mov r8, rax    # Update r8 with actual bytes read

        mov rdi, r10
        mov rax, 3
        syscall # close

        mov rdi, r9
        mov rdx, r8
        lea rsi, [rsp+600]  # Fixed: Use the file content buffer
        mov rax, 1
        syscall # write the file contents
        jmp finish

finish:
    ######################### ok response #######################
    mov byte ptr [rsp+200], 'H'
    mov byte ptr [rsp+201], 'T'
    mov byte ptr [rsp+202], 'T'
    mov byte ptr [rsp+203], 'P'
    mov byte ptr [rsp+204], '/'
    mov byte ptr [rsp+205], '1'
    mov byte ptr [rsp+206], '.'
    mov byte ptr [rsp+207], '0'
    mov byte ptr [rsp+208], ' '
    mov byte ptr [rsp+209], '2'
    mov byte ptr [rsp+210], '0'
    mov byte ptr [rsp+211], '0'
    mov byte ptr [rsp+212], ' '
    mov byte ptr [rsp+213], 'O'
    mov byte ptr [rsp+214], 'K'
    mov byte ptr [rsp+215], 0x0D
    mov byte ptr [rsp+216], 0x0A
    mov byte ptr [rsp+217], 0x0D
    mov byte ptr [rsp+218], 0x0A

    # Send HTTP response
    mov rdi, r9
    lea rsi, [rsp+200]
    mov rdx, 19
    mov rax, 1
    syscall
    ############################################################

    # Close connection
    mov rdi, r9
    mov rax, 3
    syscall

    # EXIT the child process
    xor rdi, rdi
    mov rax, 60
    syscall

post:
    mov rbx, 1
    jmp continue
```

https://github.com/thesrikarpaida/Web-Server-In-Assembly/blob/main/level9.s

#lab
