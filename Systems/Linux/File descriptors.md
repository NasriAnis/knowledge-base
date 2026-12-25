A file descriptors are small non negative integers used by subsequent syscalls like read and write , lseek fcntl etc to refer to the open file, the file descriptor returns by a successful call will be the lowest number :

|Integer value|Name|<[unistd.h](https://en.wikipedia.org/wiki/Unistd.h "Unistd.h")> symbolic constant|<[stdio.h](https://en.wikipedia.org/wiki/Stdio.h "Stdio.h")> file stream|
|---|---|---|---|
|0|[Standard input](https://en.wikipedia.org/wiki/Stdin "Stdin")|STDIN_FILENO|stdin|
|1|[Standard output](https://en.wikipedia.org/wiki/Stdout "Stdout")|STDOUT_FILENO|stdout|
|2|[Standard error](https://en.wikipedia.org/wiki/Stderr "Stderr")|STDERR_FILENO|stderr|

When a process starts:
- **FD 0** → where the program _reads_ input
- **FD 1** → where the program _writes_ normal output
- **FD 2** → where the program _writes_ errors

Other file descriptors (3, 4, 5, …)
- Any FD **≥ 3** is created when the process opens files, sockets, pipes, etc.
- These are assigned incrementally by the kernel.
