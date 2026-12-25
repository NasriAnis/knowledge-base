- the `#` at the end of the command prompt means that the current user is an administrator (root)
- the `$` at the end of the command means that the current user is not an administrator
### Some commands
- `whoami` prints the current user
### leaning
- bash scripting : https://bash.cyberciti.biz/guide/Main_Page

## Directories

```
|/| The "anchor" of the filesystem. Pronounced "root".
|/usr| The Unix System Resource. Contains all the system files.
|/usr/bin| Executable files for programs installed on the computer.
|/usr/lib| Shared libraries for use by programs on the computer.
|/usr/share| Program resources (icons, art assets, etc).
|/etc| System configuration.
|/var| Logs, caches, etc.
|/home| User-owned data.
|/home/hacker| Data owned by you in the pwn.college infrastructure.
|/proc| Runtime process data.
|/tmp| Temporary data storage.
```

## Filter text

### Grep command
`grep -v` to show lines that doesn't contain the word typed
### Sed command
`sed` provides an easy way to substitute patterns in text with a different word. The syntax for matching and replacing is simple:

```
sed "s/oldword/newword/g"
```

`s/` - substitute  
`oldword` - the word to replace  
`newword` - the replacement for `oldword`  
`/g` - global (search for all occurrences of the pattern)
### Tee command
The `tee` command, named after a "T-splitter" from _plumbing_ pipes, duplicates data flowing through your pipes to any number of files provided on the command line. For example:

```console
hacker@dojo:~$ echo hi | tee pwn college
hi
hacker@dojo:~$ cat pwn
hi
hacker@dojo:~$ cat college
hi
hacker@dojo:~$
```

As you can see, by providing two files to `tee`, we ended up with three copies of the piped-in data: one to stdout, one to the `pwn` file, and one to the `college` file. You can imagine how you might use this to debug things going haywire:

```console
hacker@dojo:~$ command_1 | command_2
Command 2 failed!
hacker@dojo:~$ command_1 | tee cmd1_output | command_2
Command 2 failed!
hacker@dojo:~$ cat cmd1_output
Command 1 failed: must pass --succeed!
hacker@dojo:~$ command_1 --succeed | command_2
Commands succeeded!
```

## Pipes and redirection

Linux has three initial, standard channels of communication:
- Standard Input is the channel through which the process takes input. For example, your shell uses Standard Input to read the commands that you input.
- Standard Output is the channel through which processes output normal data, such as the flag when it is printed to you in previous challenges or the output of utilities such as ls.
- Standard Error is the channel through which processes output error details. For example, if you mistype a command, the shell will output, over standard error, that this command does not exist.
#### Resources
https://web.archive.org/web/20220629044814/http://bencane.com:80/2012/04/16/unix-shell-the-art-of-io-redirection/
https://www.rozmichelle.com/pipes-forks-dups/
### Redirecting an input
```
echo ABSC > filename or echo ABCD >> filename to append because > overwrite
cat filename
ABCD
```

- FD 0: Standard Input
- FD 1: Standard Output
- FD 2: Standard Error

When you redirect process communication, you do it by FD number, though some FD numbers are implicit. For example, a `>` without a number implies `1>`, which redirects FD 1 (Standard Output). Thus, the following two commands are equivalent:

```console
hacker@dojo:~$ echo hi > asdf
hacker@dojo:~$ echo hi 1> asdf
```

Redirecting errors is pretty easy from this point. If you have a command that might produce data via standard error (such as `/challenge/run`), you can do:

```console
hacker@dojo:~$ /challenge/run 2> errors.log
```

That will redirect standard error (FD 2) to the `errors.log` file. Furthermore, you can redirect multiple file descriptors at the same time! For example:

```console
hacker@dojo:~$ some_command > output.log 2> errors.log
```

That command will redirect output to `output.log` and errors to `errors.log`.

The shell has a `>&` operator, which redirects a file descriptor _to another file descriptor_. This means that we can have a two-step process to `grep` through errors: first, we redirect standard error to standard output (`2>& 1`) and then pipe the now-combined `stderr` and `stdout` as normal (`|`)
