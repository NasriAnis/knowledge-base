The access control model is composed of three pillars : 
1. Subjects S : things in the system that can act like processes
2. Objects O : Assets or objects in the system 
3. Rights R : What can a S do on a O

Now that we have this set or right objects subjects etc, how do we know whats the access model system allows. The easiest way to do this is the by using the `Access Matrix Model`. 

![](../../Files/Attachments/Pasted%20image%2020260430125312.png)

each column is an object, the rows subjects.

The UNIX system only thinks about processes, a process has a process id of who created it (the user) depending on this the process has different rights on different objects.

When you log in and run a command, Linux doesn't care about "Anis the human" — it cares about the **process** that was spawned. That process carries your identity via:

- **UID** (User ID) — your numeric identity (e.g. `1000`)
- **GID** (Group ID) — your primary group
- **Supplementary GIDs** — additional groups you belong to

So the flow is:

```
You (human) → login → shell process (bash/zsh) → child processes
                            ↑
                     carries your UID/GID
```

Every process inherits the UID/GID of whoever created it. So when your shell runs `cat /etc/shadow`, it's not _you_ asking — it's **a process with UID=1000** asking, and the kernel checks: _does this UID have the right `r` on this file object?_

Mapping it to the matrix in your screenshot:

|Term|Linux reality|
|---|---|
|**Subject S**|A process (with a UID)|
|**Object O**|Files, sockets, devices...|
|**Rights R**|`read`, `write`, `execute` (the `rwx` bits)|

So **you** are more like the _source of identity_ that gets **stamped onto processes**. The process is the actual actor the kernel reasons about. That's why things like `setuid` binaries exist — they let a process _temporarily run as a different UID_ (e.g. root), decoupling the launching user from the process's effective identity.

## Implementation

Access control is implemented via `ACL` (access control list) directly into the object, each object on a system has a list of who can do what in it. Or Capability lists where each process has a set of what it can do on a system.

both have pros and cons.

## POSIX permissions

`POSIX` uses `ACL`, each file contains 12 permission bits that can be on and off, logically grouped into 4 sets of three bits each.

![](../../Files/Attachments/Pasted%20image%2020260502081815.png)

The first three bits : `SUID` (set user ID), `SGID` (set group id), Sticky-bit. Then each other 3 pair of bits specify (read, write, execute) permissions.

Next 3 bits is the permissions of the file owner, then users in the file group, then everyone else.

---

example : (note that `SUID`, `SGID` and the sticky-bit is not shown there)

![](../../Files/Attachments/Pasted%20image%2020260502075112.png)

the first column are the permissions except for the first bit that represent the type of the file if its a `d` for directories `l` symbolic link, a `-` for a regular file etc.

Third column is the owner, fourth the group. We could see the user ID and group ID numbers by using the command : `ls -lan`

---

All of this information is stored at `/etc/passwd` :

![](../../Files/Attachments/Pasted%20image%2020260502080104.png)

Third column is the user id, then group id, we also have the user home directory in the 6th column, and the last one is the login shell.

the `x` tells that the password is saved at `/etc/shadow` that can be read and modified only by the root user :

![](../../Files/Attachments/Pasted%20image%2020260502080225.png)

---

But how does it know that iam this user ? By looking at the process list using the command `ps -aux` or `ps -auxn` (to show user id not username) we can see a list of processes :

![](../../Files/Attachments/Pasted%20image%2020260502080914.png)

with a `PID` (process id) and the owner (user). that  user id (username there) tells the OS can this user access this file, cause iam the creator of this process and iam surfing the system using this process.

---

![](../../Files/Attachments/Pasted%20image%2020260502082354.png)

there we can see an `s` that maps to set user id. that mean it runs with the permissions of the owner of the file not the person who called it. So a new process will be made with the root permissions.

![](../../Files/Attachments/Pasted%20image%2020260502082754.png)

looking there.

`SGID` is the same but on the group that owns that file.

---

for the sticky-bit :

![](../../Files/Attachments/Pasted%20image%2020260502083045.png)

this mean we can create files into a directory, but cant rename or delete others.

## Types of access control

1. Discretionary access control : the owner of the object control who can access an object
2. Mandatory access control (`MAC`): the system controls who can access the object
3. Originator controlled access control : originator of the object controls who can access the object
4. Role base access control (`RBAC`) : users permissions are determined by the user role
5. Attribute based access control (`ABAC`) : depending on id, age, membership, etc...
