## checksec

Access Linux binary security features such as RELRO, PIE, NX, Stack canaries and ASLR.

## ldd

The **ldd** (List Dynamic Dependencies) command is a command-line utility used in Linux to display the **shared library dependencies** of an executable or shared object.

You can use various flags to modify the output of the [ldd command](https://www.man7.org/linux/man-pages/man1/ldd.1.html): 

- `-v` (**Verbose**): Prints detailed information, including [symbol versioning](https://linux.101hacks.com/unix/ldd/).
- `-u` (**Unused**): Lists direct dependencies that are not actually used by the executable.
- `-d` (**Data Relocs**): Performs data relocations and reports any missing objects.
- `-r` (**Function Relocs**): Performs relocations for both data and functions, reporting missing objects or functions.

`ldd` requires the full path to a binary unless it is in your current working directory (e.g., `ldd /bin/ls` instead of just `ldd ls`).

## pgrep

greps the process id of a process.

example : `pgrep PROCESS_NAME`

## xxd

used to hex encode and decode an input :

`xxd <file>` : hex encode a binary file into a hex dump representation.
`echo "Hello" | xxd -p` : the `-p` flag prints plain hex without the dump layout.

`-r` flag to decode (`xxd -r -p` for plain hex).

## See the memory permissions of a process

using this command : `cat /proc/<process_id>/maps` we can see different permissions of a process stack, libraries etc...

we can for example see if the stack is executable etc...
