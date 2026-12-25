+++
title = 'Safe SPACE #4 - Linux Primer'
date = 2026-12-20T11:45:00-08:00
categories = ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "Linux"]
+++

In Part #3 we covered the template system of SPACE (Sandboxed Platform for Agentic Code Execution), which runs code written by AI agents inside Firecracker microVMs. Along the way I realized that I glossed over a lot of important Linux 🐧 concepts and terminology. Now, Linux is a big thing and many books 📚 were written about it. My goal here is not a comprehensive introduction to the entire Linux universe, but only the parts that are relevant to SPACE. I think that exploring it through such a focused lens 🔍 is a great way to learn. As always, this will be a hands-on exercise, so you can follow along with your own sandbox 🛠️.

**"To kind of explain what Linux is, you have to explain what an operating system is."** ~ Linus Torvalds

<!--more-->

![](images/hero.png)

This is Part #4 of **Safe SPACE: Agents in a Box**. Here's how we got here:

1. [Safe SPACE #1 - Agents in a Box](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc)
2. [Safe SPACE #2 - Your First Sandbox](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2)
3. [Safe SPACE #3 - Building Custom Templates](https://medium.com/@the.gigi/safe-space-3-building-custom-templates-0234641737fe)
4. Safe SPACE #4 - Linux Primer (you're here)

So, Linux is an operating system as Linus says. If you need a refresher on what an operating system is, you can always ask your favorite AI. To be more precise, Linux is a family of open-source Unix-like operating systems based on the Linux kernel. The **kernel** is the core of the operating system. It manages the CPU, memory, storage and network and decides who gets to use them. Everything else, including your shell and your own programs, runs in **user space**. Programs in user space can't touch the hardware directly. They have to ask the kernel by making a **system call**. A **distribution**, such as Debian or Ubuntu, packages the kernel together with a user space full of useful programs.

![](images/linux-layers.png)

Here are the Linux concepts we'll cover today:

- Linux Kernel and Distribution
- Processes, User IDs and File Permissions
- File Descriptors, Pipes and Unix Domain Sockets
- Devices and Device Drivers
- Files, Filesystems and Mounts
- PID, Mount and Network Namespaces
- Network Interfaces, Routes and Listening Sockets
- CPU and Memory Limits with Cgroups
- Linux Namespaces on a KinD Worker
- systemd Services and Targets
- KVM and Firecracker
- Guest Kernel and Boot Target
- How the Guest Boots
- Guest Disks and Btrfs Copy-on-Write Snapshots
- Pause, Suspend and Cold Boot

## 🐧 Linux Kernel and Distribution 🐧

In the first three installments we spent most of our time on the Mac talking to SPACE through its API. Today, let's give SPACE a little rest. We'll SSH into the Linux host we set up in [Part #1](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc) and spend most of our time poking around in an ordinary shell.

```bash
ssh <space-host>
```

You should substitute your SSH alias or `user@hostname` for `<space-host>`. I'm using Bash. If you already have a shell open on a Linux machine, you can follow along without Docker, Kubernetes or even a sandbox until we get to the KinD worker.

If somebody asks you what version of Linux you're running and you tell them "Debian 13", is that enough information? Well, it depends. Are they trying to install a Python package or build a kernel module? The `uname` command prints information about the running system. Let's start with the kernel.

```console
$ uname -r
6.12.94-123.192.amzn2023.x86_64
```

The `-r` in `uname -r` stands for release. The running kernel supplies that string. In this case, `6.12.94` is the upstream Linux version. Whoever builds the kernel can add their own suffix. Here we can see the Amazon Linux 2023 build information and the `x86_64` architecture. You can count on `uname -r` to tell you the release of the kernel you're running, but you shouldn't write a script that depends on every distribution using the same naming convention.

The distribution describes itself in a text file called `/etc/os-release`. Let's pick out the lines we care about.

```console
$ grep -E '^(PRETTY_NAME|ID|VERSION_ID)=' /etc/os-release
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
VERSION_ID="13"
ID=debian
```

So we have an Amazon Linux kernel and a Debian distribution on the same machine. Who put Debian in `/etc/os-release`? First, let's find the actual file. The `readlink` command shows where a symbolic link points, and with `-f` it follows the links all the way to the end.

```console
$ readlink -f /etc/os-release
/usr/lib/os-release
```

Now we can ask Debian's package manager. `dpkg-query` looks things up in Debian's package database, and `-S` finds the package that owns a file.

```console
$ dpkg-query -S /usr/lib/os-release
base-files: /usr/lib/os-release
```

On this machine, `/etc/os-release` is a symbolic link to a file supplied by Debian's `base-files` package. The file format is shared across distributions. The package name, the command you use to look it up and the values in the file are distribution-specific.

If you're displaying the distribution name to a human, `PRETTY_NAME` is just what you want. In a script you should check `ID` and, if you care about the release, `VERSION_ID`. Not every distribution supplies a version number, and a minimal filesystem might not have the file at all.

So which answer is right? Both. A container can bring along an entire Debian **user space**, including its programs, libraries and release file, and share the host's kernel. If you want to know which packages to install in the container, you're interested in Debian. If you need a kernel module for the host, you'd better check `uname -r`.

## 🔍 Processes, User IDs and File Permissions 🔍

A process is a running instance of a program. Processes can spawn child processes and form a hierarchy. Let's see where your shell fits in. In Bash, `$$` gives you the process ID (PID) of the shell. The `ps` command lists processes. Here `-p` picks a single process and `-o` selects the columns to display.

```console
$ ps -p $$ -o pid,ppid,comm
    PID    PPID COMMAND
  24437   24436 bash
```

Here, the shell's PID is `24437` and its parent's PID (PPID) is `24436`. Now let's see what we can find out about the same process without using `ps`.

```console
$ readlink /proc/$$/exe
/usr/bin/bash
```

Before running `readlink`, the shell expanded `/proc/$$/exe` to `/proc/24437/exe`. That's a symbolic link to the program the process is running. You have one copy of `/usr/bin/bash` on disk. If you open ten terminals, you can have ten different processes running that same program, each with its own directory under `/proc`.

So where did the `/proc/24437` directory come from? Did somebody create a directory on disk just because you opened a terminal? The `findmnt` command tells you what's mounted where, so let's ask it about `/proc`.

```console
$ findmnt -no TARGET,FSTYPE /proc
/proc proc
```

That second `proc` is the filesystem type. Linux mounts a virtual filesystem called `procfs` at `/proc`. The kernel supplies the information as we read it. When the process goes away, its directory goes away too.

You may have heard that on Linux **everything is a file**. Processes are no exception. That doesn't mean there's a copy of your running shell sitting in a file somewhere. It means Linux exposes all sorts of objects through a familiar interface. We can use ordinary file operations to inspect them and, where the kernel allows it, change their state by writing to a file.

We've already followed the `exe` link. Now let's read a few lines from the `status` file in the same directory and see who owns the process.

```console
$ grep -E '^(Name|Pid|PPid|Uid|Gid|Threads):' /proc/$$/status
Name:   bash
Pid:    24437
PPid:   24436
Uid:    1000    1000    1000    1000
Gid:    1000    1000    1000    1000
Threads:        1
```

The four numbers on the `Uid` line are the real, effective, saved and filesystem user IDs. Linux has a similar set for groups. Fortunately, in this shell all four agree. Let's see how they line up with the ownership of `/etc/os-release`, the file we read earlier. The `id` command prints your user and group IDs. Let's start with the user ID.

```console
$ id -u
1000
```

You're user 1000 here. The `-g` option gives you the group ID.

```console
$ id -g
1000
```

Same number, but users and groups are numbered separately. Now let's see who owns the file. The `-n` option of `ls` gives us numbers instead of names and `-L` follows the symbolic link.

```console
$ ls -lnL /etc/os-release
-rw-r--r--. 1 0 0 286 Jul 17 17:05 /etc/os-release
```

The file belongs to user 0 (root) and group 0. That's not you. But, the file has permission bits `rw-r--r--`, which means everybody can read the file, but only its owner (user 0) can modify it.

So, we covered in a blindingly fast fashion what a process is, how to find its PID and PPID, how to find out what program it's running, where the kernel exposes information about it, what user and group IDs are and how they relate to file ownership and permissions. If you want to learn more about Linux processes, check out [man 5 proc](https://man7.org/linux/man-pages/man5/proc.5.html) and [man 2 getuid](https://man7.org/linux/man-pages/man2/getuid.2.html).

## 🪠 File Descriptors, Pipes and Unix Domain Sockets 🪠

Suppose you're writing a program that reads `/etc/os-release` a little bit at a time. Do you have to give the kernel the filename every time you want to read another chunk? How does it know where you left off?

When your program opens the file, the kernel checks the permissions and, if all goes well, gives you back a small integer called a **file descriptor** (FD). Let's say you got 3. From now on you can ask the kernel to read the next 100 bytes from descriptor 3. The kernel keeps track of the current position in the open file. When you're done, you close the descriptor.

The number 3 means something only to your process. In another process, descriptor 3 might refer to a completely different file, a network socket or one end of a pipe. As you recall everything is a file in Linux and you access them through file descriptors. The kernel keeps track of which descriptor refers to what object for each process. Boring old chunks of data on disk are just one type of file.

### Standard input, output and error

We've already been using file descriptors all over the place. When you run a program from your shell, it normally starts out with three descriptors already open:

- **0 — standard input** (`stdin`) is where the program can read its input.
- **1 — standard output** (`stdout`) is where it writes its results.
- **2 — standard error** (`stderr`) is where it writes diagnostics.

Let's see what our shell has open. As we saw earlier, `$$` is the shell's PID and Linux exposes information about the process under `/proc`. The `fd` directory there has a symbolic link for each open descriptor.

```console
$ readlink /proc/$$/fd/0 /proc/$$/fd/1 /proc/$$/fd/2
/dev/pts/0
/dev/pts/0
/dev/pts/0
```

In my SSH session all three pointed to `/dev/pts/0`, my terminal. Why bother having two separate outputs if they both go to the same place? Well, they don't have to. This is where pipes and redirection come in. You can redirect standard output to a file and leave standard error going to the terminal. That way you can save the results of a command without losing any error messages.

### Linux pipes

Suppose you have two programs running on your machine. One produces some data and the other would like to do something useful with it. Each process has its own address space, so you can't just hand the second process a pointer to a buffer in the first one. How do you get the data across?

The Linux kernel provides several mechanisms for **interprocess communication (IPC)**. Let's look at three of them:

- A **pipe** lets one process write a stream of bytes and another process read those bytes in the same order. The data flows in one direction.
- **Sockets** let processes have a two-way conversation. They can be on the same machine, as with Unix domain sockets, or on different machines, as with TCP sockets.
- With **shared memory**, the kernel lets both processes map the same region of memory into their respective address spaces. Now they can work on the same data, but they have to coordinate who reads and writes what and when.

Let's start with a pipe. When a program creates one, the kernel gives it **two file descriptors**, one for reading and one for writing.

Usually one process writes and another process reads. But there's no rule that says we need two processes or, for that matter, a shell. Let's create a pipe in Python and use both ends in the same program.

```console
$ echo 'import os

reader, writer = os.pipe()
print(reader, writer)
os.write(writer, b"hello")
os.close(writer)
print(os.read(reader, 100))
print(os.read(reader, 100))
os.close(reader)' | python3
3 4
b'hello'
b''
```

There are actually two pipes here. The shell uses one to feed the program to Python. The one we're interested in is the pipe Python creates with `os.pipe()`.

In this Python process, descriptor 3 was the read end and 4 was the write end. We wrote five bytes and closed the write end **before** we read anything. Where did those five bytes sit in the meantime? In a buffer the kernel maintains for the pipe.

The first read asked for up to 100 bytes and got the five that were there. The second read returned an empty byte string. The buffer was empty and nobody had the write end open anymore. That's how the reader knows it's reached the end of the input.

What if you had left the write end open? The second read would have waited for more data. Since the only person in a position to supply that data is you, and you're sitting there waiting for it, this could take a while (AKA forever).

### Shell pipelines

Now let's put two programs on opposite ends of a pipe. Suppose you'd like to know how many lines you get if you list the contents of `/etc` one entry per line. The `wc` command (word count) counts lines when you pass it `-l`.

```console
$ ls -1 /etc | wc -l
105
```

The vertical bar is shell syntax. The pipe itself is the same Linux mechanism we just used in Python. Here's what the shell sets up for us:

![](images/stdout-pipe.png)

- In the `ls` process, descriptor 1 is the write end of the pipe.
- In the `wc` process, descriptor 0 is the read end of the pipe. Its descriptor 1 still points to the terminal.

When `ls` finishes and the last copy of the write end closes, `wc` can finish reading, count the lines and print the result. Neither program needs to know what's on the other end.

### Unix Domain Sockets

Pipes are good when you control both ends, and you want to benefit from the buffering. Sometimes you want to talk to another process you don't control.

One option is a **Unix domain socket (UDS)**. A service can bind a socket to a pathname and listen for connections. All the program needs to know is the path, assuming it has permission to connect. No IP address or TCP port is involved.

Once the service accepts the connection, each process has its own file descriptor for its end of the connection. With a stream socket, both sides can read and write. You can send a request and get a response over the same connection. Meanwhile, the service can keep listening for other clients.

Let's see who's listening on our Linux host using the `ss` command (Socket Statistics). The `-x` option selects Unix domain sockets and `-l` limits the output to listening sockets. The full list can be pretty long, so let's look for Docker.

```console
$ ss -xl | grep docker.sock
u_str LISTEN 0 4096 /var/run/docker.sock 796525318 * 0
```

The Docker daemon is listening on `/var/run/docker.sock`. That's the socket the `docker` command connects to by default. The `u_str` at the beginning means it's a Unix domain stream socket. If you're following along on a machine without Docker, drop the `grep` and see what other services you have.

Now let's see which Unix domain sockets the SPACE node services are listening on. There's a little wrinkle here. In our lab, KinD (Kubernetes in Docker) runs each Kubernetes node as a Docker container on the Linux host. The SPACE workers are two of those nodes. If you look for the node manager's socket directly in your SSH session, you get `No such file or directory`. You're looking in the wrong filesystem.

You're still in the same SSH session, but now you'll use `docker exec` to run `ss` inside the worker container. You should substitute your worker's name for `space-local-worker2`. If you're following along without the lab, here's what I got with the spacing condensed a bit:

```console
$ docker exec space-local-worker2 ss -xl | grep node
u_str LISTEN 0 4096 /run/health/node-manager.sock                 -675174678 * 0
u_str LISTEN 0 4096 /run/health/node-ctl.sock                     -675150873 * 0
u_str LISTEN 0 4096 /run/health/node-api.sock                     -675149792 * 0
u_str LISTEN 0 4096 /space/run/node-ctl/wtQyOuo7h58rr             -675143313 * 0
u_str LISTEN 0 4096 /space/run/node-manager/.handoff-bHckWYAL     -675174643 * 0
```

The first three sockets are for health checks. It's the last one we're interested in. Let's see what the node manager's clients actually connect to:

```console
$ docker exec space-local-worker2 ls -l /space/run/node-manager/node-manager.sock
srwxrwx---. 1 root space-nodeclients 0 Dec 20 20:11 /space/run/node-manager/node-manager.sock
```

Wait a minute. What happened to `.handoff-bHckWYAL`? SPACE binds the socket under a temporary name, sets its permissions and then renames it to `node-manager.sock` in one atomic operation. Here `ss` shows the name the socket was bound to, while `ls` shows its current name in the worker's filesystem.

The first character is an `s` for socket. The size is zero even if the node manager has been handling requests all day long. The pathname gives clients a place to connect. Nobody is appending requests to a file on disk.

Those permission bits we covered earlier come in handy here. On Linux, a client needs permission to traverse the directories leading to the socket and write permission on the socket itself. In this example, the owner and members of `space-nodeclients` have that write permission. Other users don't.

You might be wondering, "Doesn't SPACE use gRPC?" It does. gRPC is a protocol that lets one program call functions in another. It doesn't replace sockets. It runs on top of them. A local client can make a gRPC call to the node manager over the very socket we just looked at. The same protocol can run over a TCP connection too.

![Three communication paths: a Unix domain socket on one worker, virtio-vsock between host and guest, and TCP/IP between machines.](images/ipc-boundaries.png)

There's one more wrinkle. The worker and the sandbox run on the same physical machine, but they don't share a kernel. The guest can't connect to the worker's Unix domain socket just by using the same pathname. Crossing that boundary takes a different kind of socket called virtio-vsock, which is designed for communication between a host and its VMs.

### Regular Files vs. Sockets

If everything in Linux is a file, and we know the name of the node manager's socket, why can't we just open it like we opened `/etc/os-release`? That's a good question.

Here's where the "everything is a file" analogy starts to break down. Once you have a file descriptor, you can use `read()`, `write()` and `close()` with both regular files and connected stream sockets. But how you get that descriptor and what you can do with it are different.

Suppose you want to know which distribution you're running. The program that installed `/etc/os-release` finished its job a long time ago. You can `open()` the file today, read the first 100 bytes, go back to the beginning with `lseek()` and read them again.

Now suppose you want to ask the node manager to do something. You need a running service at the other end. Your program calls `socket()` to create an endpoint and `connect()` to connect it to the listening socket. You can send a request and read the response, but you can't rewind the conversation with `lseek()`. If you want to read the response again, you'd better save it somewhere. A file comes to mind.

Sockets also let you choose how you communicate. With TCP you get an ordered stream of bytes. With UDP you send individual messages, called datagrams, and you can even send each one to a different destination. TCP and UDP are protocols. A socket is the endpoint your program uses to communicate.

But do we really need special system calls for sockets? Couldn't we use file operations to set up the connection too?

As it turns out, the folks at Bell Labs did exactly that. In [Plan 9](https://en.wikipedia.org/wiki/Plan_9_from_Bell_Labs) you could [establish a TCP connection](https://9p.io/sys/doc/net/net.html) by opening `/net/tcp/clone`, reading the connection number and writing a `connect` command to the control file. If you got connection number 2, you could then open `/net/tcp/2/data` and read and write to your heart's content.

Plan 9 and later [Inferno](https://en.wikipedia.org/wiki/Inferno_(operating_system)), with its very cool programming language [Limbo](https://en.wikipedia.org/wiki/Limbo_(programming_language)), tried to push the file abstraction to the limit. I found the whole idea intellectually fascinating at the time. Unfortunately, neither operating system ever really took off.

But I digress. Let's go back to Linux and see how far we can get with just a file descriptor.

### Blocking Reads and End-of-File

Here's what I like about file descriptors. Once you've done all the work of opening a file, setting up a pipe or establishing a connection, you have a descriptor, and you can use the same code to read from all three. In Python that's just `os.read(fd, 100)`.

Suppose you've read everything available so far and you ask for another 100 bytes. What happens? Let's assume we're using the default blocking mode.

- **Regular file:** If you're at the end of the file, you get `b''` right away. Linux doesn't wait around to see if somebody feels like appending another line.
- **Pipe:** If the pipe is empty but somebody still has the write end open, your read blocks. It returns when data arrives or, if the last writer closes without sending anything else, you get `b''`.
- **Connected stream socket:** Just like the pipe, your read waits if there's nothing to read yet. You get `b''` when the other side has finished sending and you've read everything it sent.

Here's a neat difference. With a TCP socket, the other side can tell you it's done sending and still wait for your reply. You can read end-of-file (EOF) and then write your answer using the very same descriptor. With a one-way pipe, you'd need a second pipe going the other way.

## ⌨️ Devices and Device Drivers ⌨️

Remember `/dev/pts/0`, the terminal our shell was connected to? The `dev` is short for **device**, not development. A device is something the kernel lets you talk to, such as a disk, a keyboard or a terminal. The code in the kernel that knows how to talk to a particular type of device is called a **device driver**. Your program doesn't need to know who made your disk. It asks the kernel to read some data and the driver takes care of the details.

In keeping with the "everything is a file" idea, most devices show up as special files under `/dev`. When you read from or write to one of these files, the kernel passes the request to the driver. Some devices are backed by real hardware. Others exist only in software. The most famous one is probably `/dev/null`, which throws away everything you write to it. On the other hand, not all hardware has a file under `/dev`. For example, you won't find `/dev/eth0`. Programs use the network through sockets.

There are 2 main types of devices:

- A **character device** handles data as a stream of bytes. Think of a keyboard or a terminal. The bytes arrive one after the other, and once you've read them they're gone. You can't go back and ask for the 10th key somebody pressed.
- A **block device** stores data in fixed-size, numbered blocks. Think of a disk. You can read or write any block, in any order, as many times as you want. This is exactly what a filesystem needs, and that's why disks are block devices.

Character devices are also the catch-all category. If something isn't storage, but the kernel wants to expose it as a device, it's usually a character device, even if there isn't much of a stream to speak of.

You can tell them apart by the first letter in the output of `ls -l`. Let's take a closer look at `/dev/null`.

```console
$ ls -l /dev/null
crw-rw-rw-. 1 root root 1, 3 Dec 24 23:37 /dev/null
```

The leading `c` stands for character device. Where a regular file has its size, a device has 2 numbers. The first one (1) tells the kernel which driver to use and the second one (3) tells the driver which device you mean. Now let's look at a different type of device.

```console
$ ls -l /dev/loop1
brw-rw----. 1 root disk 7, 1 Dec 24 23:37 /dev/loop1
```

The leading `b` stands for block device. This one is a loop device, which makes an ordinary file look like a disk. We'll run into both types again when we get to virtual machines.

Not everything under `/dev` is a device. For example, `/dev/shm` is a directory that lives in memory. Programs use it for the shared memory we mentioned earlier.

## 💾 Files, Filesystems and Mounts 💾

Let's go back to our 286-byte file. How much disk space does it take up? The `stat` command displays a file's metadata.

```console
$ stat -Lc '%s bytes, %b blocks of %B bytes' /etc/os-release
286 bytes, 8 blocks of 512 bytes
```

The first number is how much data you can read from the file. The other two tell you how much storage the filesystem reports as allocated to it. Eight times 512 is 4,096 bytes. The 512 bytes here are the accounting unit, not necessarily the block size of the filesystem.

The `du` command (disk usage) adds up the storage used by files and directories. Let's see if it agrees.

```console
$ du -hL /etc/os-release
4.0K    /etc/os-release
```

It does. Our 286-byte file takes up 4 KiB of disk space.

### Filesystems

A disk is just a long row of numbered blocks. It knows nothing about files, directories, names or permissions. That's the job of a **filesystem**. It decides which blocks belong to which file and keeps track of the names, sizes, owners and permissions.

Before you can use a filesystem, you have to **mount** it. Mounting makes the filesystem available as a path in the directory hierarchy. Linux has a single directory tree that starts at `/`, and each filesystem is attached to it at some directory, called the **mount point**. For example, if you mount a USB drive at `/mnt/usb`, a file called `cat.jpg` on the drive becomes `/mnt/usb/cat.jpg`.

Let's connect the dots, starting from the bottom. The storage is the thing that holds the data. The kernel exposes it as a block device under `/dev`. Somebody **formats** the device with a particular filesystem, which prepares it to hold files and directories. The filesystem is mounted at some directory, and that's how you get to a file by its path. You format a device once, before you use it for the first time. You mount it every time you want to use it, typically when the machine boots.

![](images/storage-stack.png)

The two columns are separate storage devices with different filesystems, but you see just one directory tree. In real life, a disk is often divided into partitions. Each partition is a block device with its own name, such as `/dev/sda1`, and can have its own filesystem. Keep this picture in mind. When we get to the sandbox's disk, the storage at the bottom will turn out to be just another file.

Why do we have different filesystems? Because they're good at different things. Some are built to be simple and reliable, some offer advanced features like snapshots, and some don't store anything on disk at all. The nice thing is that your programs don't have to care. They use the same `open()`, `read()` and `write()` with all of them. Here are the ones you'll meet in this article:

- **ext4** is the classic general-purpose Linux filesystem and the default on Debian and Ubuntu. It's mature, fast and boring in the best possible way. It's what our sandboxes use for their own disk.
- **btrfs** (B-tree filesystem) is a more modern filesystem. Its superpower is making instant copies. The copy shares its blocks with the original, and only the blocks that change later take up additional space. This is how SPACE gives each sandbox its own disk without copying the whole thing.
- **overlay** stacks several directory trees on top of each other and presents them as one. Docker uses it for container images.
- **procfs** is the one we saw at `/proc`. There's no disk behind it. The kernel makes up the content when you read it.

Where do filesystems come from? There are 2 parts to it. The first part is code. The kernel has a driver for each type of filesystem it supports, either built in or loaded as a module when it's needed. You can ask the kernel which ones it has right now.

```console
$ grep -wE 'ext4|btrfs|overlay|proc' /proc/filesystems
nodev	proc
nodev	overlay
	ext4
	btrfs
```

The `nodev` means the filesystem doesn't need a block device. That makes sense for `proc` and `overlay`. On the other hand, `ext4` and `btrfs` manage the blocks of an actual device.

The second part is the data on the device itself. This is where the formatting we mentioned earlier comes in. A brand new disk may not have a filesystem at all. Formatting it means writing the initial data structures of a particular filesystem to the device. That's what commands like `mkfs.ext4` and `mkfs.btrfs` do (`mkfs` stands for "make filesystem"). Be careful with those. Whatever was on the device before is as good as gone.

So, what determines that `/dev/sda` is ext4 and `/dev/sdb` is btrfs in our picture? Whoever formatted them. It has nothing to do with the device or its name. You could have done it the other way around. Formatting also leaves a signature at a known location on the device. When you mount the device, Linux looks at the signature, figures out which filesystem it is and uses the right driver.

What about the mount points? That's a separate decision. The root filesystem is special. The kernel is told at boot time which device to mount at `/`. The rest are usually listed in a file called `/etc/fstab`, or you can mount them yourself with the `mount` command.

So, which filesystem is our file on? We'll use `findmnt` again, this time on the root directory.

```console
$ findmnt -no TARGET,SOURCE,FSTYPE /
/ overlay overlay
```

I'm using the word "host" relative to the KinD workers. The Linux environment I SSH into is itself containerized, and my root filesystem is an overlay. A file you can see in a lower, read-only layer can appear right next to a file you just created in the writable upper layer. From `grep`'s perspective they're both just files.

How much room do we have left? The `df` command (disk free) asks a mounted filesystem how much space it has.

```console
$ df -h / | tail -1
overlay         100G   77G   24G  77% /
```

From left to right, that's the total size, what's used, what's available and the percentage used. While `du` walks the files and adds them up, `df` just asks the filesystem.

On your machine you might see an ext4 filesystem on a block device instead, just like the left column in the picture.

## 📦 PID, Mount and Network Namespaces 📦

When Linux boots, the kernel starts an initial process with PID 1. On many Linux systems that's `systemd`. Let's see what I got.

```console
$ cat /proc/1/comm
s6-svscan
```

So much for my plan to demonstrate `systemd` on this machine. We'll get another shot at it in a minute. For now, there's a more interesting question. Is the process you see as PID 1 necessarily the first process the machine booted?

Linux **namespaces** give processes different views of particular resources. It's a partitioning and isolation mechanism. A PID namespace has its own process numbering, which answers our question. Every PID namespace has its own PID 1, so the one you see is just the first process in **your** namespace. A mount namespace has its own view of the mount tree. A network namespace has its own network interfaces, routes and firewall rules.

Let's get the identifiers for those three namespaces for our shell. Each one is a symbolic link under `/proc`, so `readlink` does the job. The loop just runs it 3 times.

```console
$ for ns in mnt pid net; do readlink /proc/$$/ns/$ns; done
mnt:[4026537871]
pid:[4026537872]
net:[4026533241]
```

The numbers don't mean much on their own. But, if two processes show the same number, they're in the same namespace. We'll have something to compare them to shortly.

## 🌐 Network Interfaces, Routes and Listening Sockets 🌐

Two processes on the same kernel whose `net` links point to the same namespace share a network stack. What does that buy us in practice? Let's see what the network looks like to your shell.

Let's start with the network interfaces. The `ip` command is the standard way to view and change the kernel's network configuration. You tell it what kind of object you're interested in: `ip link` deals with interfaces, `ip addr` with their IP addresses and `ip route` with the routing table. If you remember `ifconfig` and `route`, this is their replacement. The `-br` option stands for brief and gives you one line per interface.

```console
$ ip -br link | head -2
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0@if48        UP             42:3a:78:ee:06:5a <BROADCAST,MULTICAST,UP,LOWER_UP>
```

The first interface, `lo`, is the loopback interface. Traffic sent to it never leaves the network namespace. Don't worry about the `UNKNOWN` state. There's no cable to unplug, so the loopback driver doesn't bother reporting one. The `UP` between the angle brackets tells you the interface is enabled.

The second interface, `eth0`, is the way out. The `@if48` suffix says that it's linked to interface number 48, which lives in another network namespace. That's what one end of a virtual Ethernet (veth) pair looks like. Think of it as a virtual cable with one end in your namespace and the other end somewhere else. The `head -2` leaves out the interfaces Docker created on this machine, including one for each KinD node.

But, where does this interface lead exactly? That's what the routing table is for. Let's look at the default route.

```console
$ ip route show default
default via 169.254.1.1 dev eth0
```

When no other route is a better match for the destination, Linux sends the packet through `eth0` to the gateway at `169.254.1.1`. That's a link-local address, which is only meaningful on the directly connected link. On your home network you're more likely to see something like `192.168.1.1`, your router.

So much for traffic going out. Now let's check if anyone is listening for TCP connections on port 8080. You've already met `ss`. This time `-t` selects TCP sockets, `-l` limits the output to listening sockets and `-n` keeps the port numbers numeric. The expression in quotes filters by the local port.

```console
$ ss -ltn 'sport = :8080'
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      4096       127.0.0.1:8080      0.0.0.0:*
```

As you can see someone is listening. That's the management API port from our lab. For a listening socket, `Recv-Q` is the number of connections waiting to be accepted and `Send-Q` is the maximum number that can wait in line. The `0.0.0.0:*` under the peer address means there's no specific peer. If you're following along on a machine without the lab, you might get just the heading. That's a perfectly good answer too.

The important part is the local address. The service is listening on `127.0.0.1`, not on `eth0`'s address.

`127.0.0.1` is the loopback address. It means "right here", and every machine (in fact, every network namespace) has its own "right here". A connection to it never crosses the network. But, in the previous installments we ran `curl http://127.0.0.1:8080` on the Mac and the management API on the Linux host answered. How is that possible?

That's the SSH tunnel at work. It joins two separate loopback addresses that happen to look the same. Under the covers, `scripts/tunnel.sh` runs a command like this one for port 8080 and a few others:

```bash
ssh -N -L 127.0.0.1:8080:127.0.0.1:8080 <space-host>
```

The `-L` option takes two addresses. The first one is where `ssh` listens **on your Mac**. The second one is where the SSH server should connect **from the Linux host**. The `-N` option means there's no remote command to run. Here's what happens when you run `curl` on your Mac:

1. `curl` connects to the Mac's `127.0.0.1:8080`. The one listening there is not the management API. It's the `ssh` process.
2. `ssh` sends the bytes over its encrypted connection to the SSH server on the Linux host. This is the only part that crosses the network. It works because the SSH server listens on an address you can reach from the outside.
3. The SSH server connects to the Linux host's `127.0.0.1:8080`, where the management API is listening, and passes the bytes along. The response takes the same path back.

So, the loopback rule still holds. `curl` talks to a local process on the Mac and the management API talks to a local process on the Linux host. The two `ssh` processes in the middle carry the bytes from one to the other.

If you've used `kubectl port-forward`, this should sound familiar. It's the same idea with different players. `kubectl` listens on your Mac's `127.0.0.1` and sends the bytes over a streaming connection that [goes through the API server and the kubelet](https://www.kubernetes.dev/resources/keps/4006/) to the container runtime on the pod's node. There's no SSH server involved. You just need access to the API server and permission to forward ports.

The last step is where namespaces come in. The container runtime [enters the pod's network namespace](https://kubernetes.io/blog/2024/05/01/cri-streaming-explained/) and connects to the port from there. That's why `kubectl port-forward` can reach a program that listens only on the pod's own `127.0.0.1`. With `ssh -L`, the far end can be any address the SSH server can reach. With `kubectl port-forward`, it's always a port in the pod's network namespace.

## ⚖️ CPU and Memory Limits with Cgroups ⚖️

Now that we know how to ask the kernel questions, let's ask it how much memory you have. We're back to the "everything is a file" idea. The kernel exposes memory information through `/proc/meminfo`. Let's see how much memory there is in total and how much is available right now.

```console
$ grep -E '^(MemTotal|MemAvailable):' /proc/meminfo
MemTotal:       194724140 kB
MemAvailable:   183238480 kB
```

That's about 186 GiB of RAM. But, that doesn't mean our shell can use all of it.

Linux **control groups** (cgroups) let us account for and limit the resources consumed by a group of processes. A process can see a perfectly respectable amount of memory in `/proc/meminfo` and run into a much smaller limit in its cgroup.

Let's find the shell's cgroup on a machine with cgroup v2 mounted at `/sys/fs/cgroup`. The `0::` line in `/proc/$$/cgroup` gives us the path. The `sed` command edits text as it streams by, and here it strips the `0::` prefix. We'll keep the resulting directory in a variable. This command doesn't print anything.

```console
$ cg=/sys/fs/cgroup$(sed -n 's/^0:://p' /proc/$$/cgroup)
```

You guessed it, everything in that directory is a file. Let's start with the memory limit. If you get `No such file or directory`, that controller isn't available in your cgroup.

```console
$ cat $cg/memory.max
34359738368
```

That's 32 GiB for the entire group, way less than the 186 GiB we saw earlier.

![](images/memory-limit.png)

How much of it is the group using right now?

```console
$ cat $cg/memory.current
948908032
```

About 905 MiB, so there's plenty of room. Did the group ever run into trouble? The kernel keeps count.

```console
$ cat $cg/memory.events
low 0
high 0
max 0
oom 0
oom_kill 0
oom_group_kill 0
```

All zeros is what you want to see. `max` counts the times the group was about to go over its limit, and `oom_kill` counts the processes killed because the group ran out of memory.

CPU gets similar treatment.

```console
$ cat $cg/cpu.max
1200000 100000
```

This gives us a budget of 1,200,000 microseconds of CPU time every 100,000 microseconds. How do you squeeze 1.2 seconds into a tenth of a second? By running on multiple CPUs. That's 12 CPUs' worth of time across the group. It doesn't reserve 12 CPUs for you.

If you see `max` instead of a number, there's no explicit cap for that resource at that level. But, a parent group can still impose one since cgroups are hierarchical.

So far we haven't left the shell we started with. Let's see how much of what we just learned carries over to a container.

## 🐳 Linux Namespaces on a KinD Worker 🐳

For the rest of the article I'm using the [SPACE-on-KinD lab from Part #1](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc) with a running `seed` sandbox like the one we created in [Part #2](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2). If you don't have the lab running, you can follow along with my output.

Each KinD node is a Docker container. You're still in the SSH session on the Linux host, but now you'll use `docker exec` to run a few commands inside one of those containers. Which one? Look for the worker running Firecracker, the program that runs our sandbox's virtual machine. We'll get to know it better soon. In the loop below, `docker ps` lists the running containers and `awk` picks out the Firecracker process.

```console
$ for node in $(docker ps --format '{{.Names}}' | grep '^space-local-worker'); do
    docker exec "$node" ps -eo pid,comm | awk -v node="$node" '$2 == "firecracker" {print node, $1, $2}'
  done
space-local-worker 3188913 firecracker
```

The first column is the worker name and the second is the PID as seen from inside that worker. My sandbox landed on `space-local-worker`. Yours might land on a different one. If you have several sandboxes running, you might find more than one candidate. If you get nothing, your sandbox is probably suspended. Run `scripts/sbx wake <sandbox>` from the `space-on-kind` directory on your Mac and try again.

Let's keep the name in a variable. You should substitute the name of your worker.

```console
$ worker=space-local-worker
```

Now we can ask the worker the same questions we asked the host. Which kernel is it running?

```console
$ docker exec "$worker" uname -r
6.12.94-123.192.amzn2023.x86_64
```

That's the same kernel release we saw on the host. What about PID 1?

```console
$ docker exec "$worker" cat /proc/1/comm
systemd
```

There's our missing `systemd`! On the host, PID 1 was `s6-svscan`. The worker has its own PID namespace, so it has its own PID 1. Let's check the namespace identifiers to make sure.

```console
$ docker exec "$worker" sh -c 'for ns in mnt pid net; do readlink /proc/$$/ns/$ns; done'
mnt:[4026533974]
pid:[4026533994]
net:[4026533996]
```

All three identifiers are different from the ones we got on the host. The kernel release isn't. We know the worker shares the host kernel because of how KinD runs the node, not because the version strings match. In general, two different machines can run the same kernel version. In this case, Docker containers share the host kernel.

![](images/namespaces.png)

Now that we've found `systemd`, let's put it to work.

## 🚦 systemd Services and Targets 🚦

So, what is `systemd`? It's the program that brings up user space and manages services on most modern Linux distributions, including Debian and Ubuntu. On a regular machine, the kernel starts it as PID 1. From there, `systemd` starts everything else in the right order, keeps track of the running services and can restart them if they crash. That's why a container that needs to act like a full machine, such as a KinD node, runs it too. It takes care of running multiple services in the same container.

Everything `systemd` manages is called a **unit**, and it's usually described in a small text file. There are several types of units. We care about two of them right now. A **service unit** tells `systemd` how to run a service. A **target** is a named group of units that together bring the system to a particular state.

A target doesn't run anything itself. It's more like a checklist. For example, `multi-user.target` means the system is up, its services are running and users can log in. `graphical.target` includes everything in `multi-user.target` and adds a graphical desktop. A target can depend on services as well as on other targets. When you ask `systemd` for a target, it starts all the units on the list, along with whatever they depend on.

This is also how `systemd` knows what to do when the system boots. One of the targets is the **default target**, and `systemd` starts whatever it takes to get there.

The `systemctl` command is how you talk to `systemd`. You can use it to start, stop and inspect units. It's part of `systemd`, not a general Linux command, so you'll find it on distributions that use `systemd`, such as Debian, Ubuntu, Fedora and Amazon Linux. Distributions with a different init system have their own tools. For example, Alpine uses OpenRC and its `rc-service` command. Our Linux host runs `s6-svscan` as PID 1, so `systemctl` wouldn't do us much good there.

Let's see which target the worker defaults to.

```console
$ docker exec "$worker" systemctl get-default
graphical.target
```

No, I didn't get a graphical desktop inside my KinD container. This is just the configured default target. It doesn't tell us what's actually running. For that, let's ask about a specific service, `containerd`, the container runtime.

```console
$ docker exec "$worker" systemctl show containerd.service -p ActiveState -p MainPID
MainPID=140
ActiveState=active
```

This time the answer comes from the running service manager. The service is active and its main process is PID 140. You can even take that PID and go back to `/proc` in the worker to see what command started it.

```console
$ docker exec "$worker" cat /proc/140/cmdline
/usr/bin/containerd
```

Alright, let's go deeper and talk about virtual machines.

## 🔌 KVM and Firecracker 🔌

A **virtual machine** (VM) is a computer made out of software. It has its own virtual CPUs, memory, disk and network card, and it boots its own operating system, kernel included. The machine that runs the VM is called the **host** and the operating system inside the VM is called the **guest**. This is the big difference from containers. As we just saw, a container shares the host's kernel. A VM brings its own.

You could simulate every CPU instruction in software, but that would be painfully slow. Modern CPUs can run guest code directly and hand control back to the host when the guest does something that needs attention. **KVM** (Kernel-based Virtual Machine) is the part of the Linux kernel that puts this CPU feature to use. It exposes it to programs through a file of course. It's a character device called `/dev/kvm`. Let's check it in our original Linux host shell.

```console
$ ls -l /dev/kvm
crw-rw----. 1 root kvm 10, 232 Dec 20 20:11 /dev/kvm
```

The leading `c` tells you it's a character device, just like `/dev/null`. Root and members of the `kvm` group can read and write the device. Everybody else is out of luck. Which one are you? The `test` command checks a condition, in this case whether you can read (`-r`) and write (`-w`) the device.

```console
$ test -r /dev/kvm && test -w /dev/kvm && echo accessible
accessible
```

You're in. Any program that can read and write `/dev/kvm` can ask the kernel to create a VM.

But, KVM is only half the story. It takes care of the CPU and memory. Somebody still has to set up the VM, load the guest kernel and provide the virtual disk and network card. That's the job of a **virtual machine monitor** (VMM). SPACE runs [Firecracker](https://firecracker-microvm.github.io/), a small VMM that creates lightweight VMs called **microVMs**. It's an ordinary Linux process on the worker with a PID, file descriptors and a cgroup, just like the ones we've been looking at. Each sandbox gets its own Firecracker process and its own guest kernel.

Firecracker is the OG. It's the VMM SPACE started with and the one we use in our lab, but it's not the only one. SPACE was designed from the get-go to support multiple VMMs and runtimes. For example, it can also run sandboxes with [Cloud Hypervisor](https://www.cloudhypervisor.org/), another open-source VMM that uses KVM. The same goes for the layer below, which SPACE calls the **substrate**. In our lab, SPACE runs its workers through Kubernetes, but it can also manage them directly. The Linux concepts are the same either way.

Let's put it all together. What we have here is an **OS turducken**, 3 layers of Linux stuffed inside each other:

1. **The Linux host** is the machine you SSH into. It has its own user space and the kernel with KVM. It runs Docker.
2. **The KinD worker** is a Docker container on the host. It has its own user space, with `systemd` as PID 1, but no kernel of its own. It shares the host's kernel. It runs Firecracker.
3. **The guest** is a microVM created by Firecracker. It has its own user space and its own kernel. It runs your code.

![](images/os-turducken.png)

So, that's 3 user spaces, but only 2 kernels. The boundary between the host and the worker is made of namespaces and cgroups, enforced by the kernel they share. The boundary between the worker and the guest is a virtual machine. That's the one that keeps the code in the sandbox away from the host's kernel.

## 🥾 Guest Kernel and Boot Target 🥾

Let's go one level deeper. It's time to switch back to your Mac, where you have the tunnel up. From the `space-on-kind` directory, run the following commands in the guest. You should substitute the name of your sandbox for `hello`. If you skipped the earlier parts, `scripts/sbx` is the lab's small CLI for the SPACE API, and its `sh` command runs a shell script inside a sandbox (on the guest OS).

Which kernel is the guest running?

```console
$ scripts/sbx sh hello 'uname -srm'
Linux 6.1.155+ x86_64
```

Finally, a different kernel! The host and the worker share `6.12.94`. The guest has its own. How about the distribution?

```console
$ scripts/sbx sh hello 'grep "^PRETTY_NAME=" /etc/os-release'
PRETTY_NAME="Ubuntu 26.04.1 LTS"
```

The host was Debian and the guest is Ubuntu. Let's see who's PID 1 this time.

```console
$ scripts/sbx sh hello 'cat /proc/1/comm'
systemd
```

It's `systemd` again, but not the one we met in the worker. This one runs inside the VM. Let's see which target it boots into. The unprivileged guest shell can't connect to its system bus, so we'll use `--root=/` to read the configuration on disk.

```console
$ scripts/sbx sh hello 'systemctl --root=/ get-default'
space.target
```

SPACE has its own target. Since we read it from disk, it tells us what's configured, not which services happen to be running. What does `space.target` bring along?

```console
$ scripts/sbx sh hello 'grep -E "^(Requires|Wants)=" /etc/systemd/system/space.target'
Requires=local-fs.target spaced.service space-user-sessions.service
Wants=ssh.socket
```

`Requires` lists the units the target can't do without. `Wants` is a weaker dependency. If one of those fails to start, the target carries on without it.

## 🚀 How the Guest Boots 🚀

We've seen that the guest runs its own kernel. But, where did that kernel come from? On a regular machine, the kernel is just a file on disk, and something has to load it into memory before it can run. Here's how a typical Linux machine boots:

1. You turn on the machine and the **firmware** (UEFI or the older BIOS), a small program stored on the motherboard, starts running.
2. The firmware finds a **bootloader** on the disk and runs it. On many Linux distributions the bootloader is **GRUB** (GRand Unified Bootloader). If you ever saw a menu that lets you choose between kernels or operating systems when your computer starts, that was probably GRUB.
3. The bootloader finds the kernel, loads it into memory and jumps to it.
4. The kernel mounts the root filesystem and starts PID 1. You know the rest.

The files needed for the early stages, including the kernel, usually live in a directory called `/boot`. Let's stay in the guest a little longer and look for its kernel there.

```console
$ scripts/sbx sh hello 'ls -A /boot'
microcode.cpio
```

There's just one file and it's not a kernel. **Microcode** is the low-level code inside the CPU that controls how it carries out some of its instructions. CPU vendors publish updates to fix bugs and security issues, and Linux can apply them early in the boot process. It's not much use here, because the physical CPU is the host's responsibility.

So, no kernel and no GRUB. How does the guest boot? Firecracker takes a shortcut. The guest kernel is a file called `vmlinux` that lives outside the guest, on the worker. Firecracker reads it, copies it into the memory it set aside for the VM and points the virtual CPU at the kernel's first instruction. That takes care of steps 1 to 3.

Why do it this way? A virtual machine doesn't have a motherboard to initialize or a menu to display. Firecracker already knows which kernel to run. Skipping the firmware and the bootloader makes the VM start faster and leaves less code to attack. It also means that the kernel and the guest disk are separate files, so you can replace one without touching the other. This is important for SPACE. A template supplies the disk and only records which kernel it needs. The kernel itself is already waiting on the worker.

So, the kernel isn't on the guest disk. What is?

## 📀 Guest Disks and Btrfs Copy-on-Write Snapshots 📀

Let's ask the guest what's mounted at `/`.

```console
$ scripts/sbx sh hello 'findmnt -no SOURCE,FSTYPE /'
/dev/vda ext4
```

The root filesystem is ext4 on a device called `/dev/vda`. Firecracker presents a file called `rootfs.ext4` to the guest as a virtual block device, and the guest kernel mounts the filesystem at `/`.

What's on the other side of that virtual disk? Let's go back to our SSH session on the Linux host. We still have the `worker` variable we set earlier.

```console
$ docker exec "$worker" findmnt -no TARGET,SOURCE,FSTYPE /space/cache
/space/cache /dev/loop3 btrfs
```

The worker's cache is a btrfs filesystem mounted at `/space/cache` on `/dev/loop3`. Your loop device number may be different. As you may recall, a loop device makes a file look like a disk. The worker sees a btrfs filesystem on that device, while the guest sees a virtual disk backed by a file in that filesystem.

In Part #3 we saw that the worker keeps the template in a read-only btrfs subvolume. A subvolume is a tree of files that btrfs can snapshot as a unit. Each sandbox gets a writable snapshot. The guest happily writes to ext4 while btrfs on the worker takes care of sharing the underlying blocks.

![](images/shared-blocks.png)

The blocks exist only once, in the template. The dashed boxes don't hold any data. They just point to the template's blocks. Sandbox B hasn't written anything yet, so all of its blocks point to the template. Sandbox A changed block 4, so btrfs gave it a private copy with the new data. From now on, Sandbox A sees its own version and Sandbox B still sees the original.

Can we see the sharing in action? The `btrfs` command manages btrfs filesystems, and its `filesystem du` subcommand shows how much of the data is shared with other files. Let's run it on the cached template while the sandbox is running. I've left out the long filename.

```console
$ docker exec "$worker" sh -c 'btrfs filesystem du -s /space/cache/firecracker/templates/seed/*'
     Total   Exclusive  Set shared
 330.25MiB       0.00B   330.25MiB
```

All 330.25 MiB are shared with the sandbox's snapshot. Here's what I got from the same command before I created the sandbox:

```text
     Total   Exclusive  Set shared
 330.25MiB   330.25MiB       0.00B
```

The template didn't shrink by a single byte. What changed was how much of it belonged exclusively to the template. When the guest modifies a shared block, btrfs gives the changed data its own storage. That's **copy-on-write**. The guest's `df` has no way of telling you how much space the worker saved.

## 💤 Pause, Suspend and Cold Boot 💤

Suppose you have a Python program that has been crunching numbers for 3 hours and somebody trips over the power cord. What's left when the machine comes back up? The files on disk are still there. But, the program is gone, along with everything it kept in memory. Unless it went to the trouble of saving its progress to disk, you have to start over.

That's because a running program is much more than its files. Its variables live in RAM. The next instruction to execute and the values it's working on right now are in the CPU registers. None of it survives when a regular machine loses power or reboots.

A virtual machine is different. Its RAM is just memory on the host and its CPU registers are just values that KVM can hand over. So, you can freeze a VM in the middle of whatever it's doing and save **all of it** to files: the memory, the virtual CPUs, the virtual devices and the disk. This is called a **VM snapshot**. It captures the live processes, not just the files they left behind. Don't confuse it with the btrfs snapshots we just saw. Those cover only the disk.

Later, you can load the snapshot and let the VM run again. There's no boot. The kernel doesn't start over and neither do the programs. Your Python program executes the very next instruction, with its loop counter intact, as if nothing happened. It doesn't even know it was gone. The outside world does move on, though. The clock jumps forward and network connections may have been dropped in the meantime.

This gives SPACE 3 different ways to put a sandbox on hold:

- **Pause** freezes the VM in place. The processes stay in the worker's memory and pick up where they left off when you resume. It's quick, but it doesn't free any memory.
- **Suspend** takes a VM snapshot, saves it and removes the VM from the worker. It doesn't use the worker's memory or CPU anymore, and your processes still pick up where they left off when you wake it up.
- **Stop** shuts the VM down and keeps only the disk. When you start it again, it goes through a **cold boot**. Your files are there, but your processes are gone, just like the regular machine with the power cord.

Can we prove it? The guest kernel generates a random boot ID every time it boots and keeps it in memory. Let's go back to the Mac and ask for it.

```console
$ scripts/sbx sh hello 'cat /proc/sys/kernel/random/boot_id'
77154af6-e2f2-49e8-ab40-2394a02a1c40
```

If the ID is the same after you bring the sandbox back, the kernel never rebooted and its memory survived. If the ID is different, it started from scratch.

In [Part #2](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2) I left a marker file in the guest and compared the boot ID before and after two different operations. I repeated the experiment for this post. Both times the file survived. When I suspended the sandbox and woke it up, the boot ID stayed the same. When I stopped it and started it again, the boot ID changed. A pause would have preserved the boot ID too, because the VM never leaves the worker's memory.

When we get to replacing workers, the question won't be whether your file survived. It'll be whether another worker can get the right disk, memory and machine state and run them on a compatible CPU. You'd like your calculation to continue where it left off.

Alright. You made it!

## ⏭️ What's Next ⏭️

- **#5:** We'll build a template from an OCI image and connect the dots between the guest kernel, the runtime and startup services.
- **#6–7:** We'll explore a worker node and then pick apart one running sandbox.
- **#8–11:** We'll meet the control plane and see how SPACE tracks state, picks workers and keeps sandboxes ready.
- **#12–13:** We'll follow creation and restore from the API to a working guest.
- **#14–15:** We'll drain a worker and replace a group of nodes without leaving anybody's state behind.

## 🏠 Take Home Points 🏠

- Linux is a kernel plus a user space. A container brings its own user space and shares the host's kernel. A VM brings both.
- Almost everything is a file. You used the same few commands to inspect processes, devices, memory limits and namespaces.
- Namespaces control what a process can see. Cgroups control how much it can use.
- A file path leads to a mount point, a filesystem, a device and finally the storage, which can be just another file. That's how many sandboxes can share the blocks of one template when using btrfs.
- Our lab is an OS turducken with 3 user spaces and 2 kernels. KVM and Firecracker give each sandbox its own kernel, and that's the boundary that protects the host.
- A disk snapshot saves your files. A VM snapshot saves your running processes and VM state too, so a suspended sandbox picks up exactly where it left off.

If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python:

📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)

🇫🇮 Näkemiin! 🇫🇮
