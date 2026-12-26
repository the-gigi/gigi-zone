+++
title = 'Safe SPACE #5 - Linux Primer Part 2: Containers and MicroVMs'
date = 2026-12-25T15:45:00-08:00
categories = ["Linux", "Firecracker", "AIAgent", "Kubernetes", "Security", "OpenSource"]
+++

In Part #4 we poked around a Linux machine 🐧 and learned about processes, file descriptors, filesystems, namespaces and cgroups. Now it's time to put them to work. SPACE (Sandboxed Platform for Agentic Code Execution) runs code written by AI agents inside a Firecracker microVM. How do you get from an ordinary Linux shell to one of those? One layer at a time 🪆. Today we'll step into a container 📦, meet the virtual machine that keeps the agent's code contained and see what happens to a running program when its sandbox goes to sleep 💤.

**"Any problem in computer science can be solved with another level of indirection."** ~ David Wheeler

<!--more-->

![](images/hero.png)

This is Part #5 of **Safe SPACE: Agents in a Box**. Here's how we got here:

1. [Safe SPACE #1 - Agents in a Box](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc)
2. [Safe SPACE #2 - Your First Sandbox](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2)
3. [Safe SPACE #3 - Building Custom Templates](https://medium.com/@the.gigi/safe-space-3-building-custom-templates-0234641737fe)
4. [Safe SPACE #4 - Linux Primer Part 1: Core Concepts](https://medium.com/@the.gigi/safe-space-4-linux-primer-part-1-core-concepts-74814eaad056)
5. Safe SPACE #5 - Linux Primer Part 2: Containers and MicroVMs (you're here)

This is the second half of the Linux primer. If terms like namespace, cgroup, block device or mount point don't ring a bell, start with [Part #4](https://medium.com/@the.gigi/safe-space-4-linux-primer-part-1-core-concepts-74814eaad056). Here's what we'll cover today:

- Kubernetes Inside Docker
- Linux Namespaces on a KinD Worker
- systemd Services and Targets
- KVM and Firecracker
- The OS Turducken, Lab vs. Production
- Guest Kernel and Boot Target
- How the Guest Boots
- Guest Disks and Btrfs Copy-on-Write Snapshots
- Pause, Suspend and Cold Boot

## 🐳 Kubernetes Inside Docker 🐳

David Wheeler's quote at the top has a famous punchline that people like to add: "...except for the problem of too many levels of indirection." Consider yourself warned. The level of inception in this part is going to be massive. If you've seen the movie [Inception](https://en.wikipedia.org/wiki/Inception), where the crew enters a dream within a dream within a dream, you know the drill. We're about to do the same thing with Linux. If you get lost, there's a map in the turducken section.

I'm using the [SPACE-on-KinD lab from Part #1](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc) with a running `seed` sandbox like the one we created in [Part #2](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2). If you don't have the lab running, you can follow along with my output.

Before we go in, let's be clear about what belongs to SPACE and what belongs to our lab. KinD stands for Kubernetes in Docker, and it means exactly that. A Kubernetes cluster is made of nodes, and a node is normally a machine. KinD fakes the machines. Each node in the cluster is actually a Docker container running on the Linux host. As far as Kubernetes is concerned, it's a node like any other. It runs pods, and the pods run their own containers from their own images. Yes, those are containers inside a container. We've barely started and we're already two dreams deep.

![](images/kind-cluster.png)

This is a great way to run a whole cluster on one machine, but it's strictly a development setup. **SPACE doesn't need KinD or Docker.** In production, a worker node is a whole Linux machine. There's no Docker container in the middle. Whenever you see `docker exec` in this post, we're just getting into our make-believe machine. On a production worker you'd run the same command directly on the node.

## 📦 Linux Namespaces on a KinD Worker 📦

Start by opening an SSH session to the Linux host, just like last time:

```bash
ssh <space-host>
```

You'll use `docker exec` to run a few commands inside one of the node containers. Which one? Look for the worker running Firecracker, the program that runs our sandbox's virtual machine. We'll get to know it better soon. In the loop below, `docker ps` lists the running containers and `awk` picks out the Firecracker process.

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

Now we can ask the worker the same questions we asked the host in Part #4. Which kernel is it running?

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

On the host we got `4026537871`, `4026537872` and `4026533241`. All three identifiers are different. The kernel release isn't. We know the worker shares the host kernel because of how KinD runs the node, not because the version strings match. In general, two different machines can run the same kernel version. In this case, Docker containers share the host kernel. A production worker is its own machine, so it runs its own kernel.

![](images/namespaces.png)

The container is a KinD thing, but the namespaces aren't. Kubernetes uses them for every pod, in production too. Now that we've found `systemd`, let's put it to work.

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

You could simulate every CPU instruction in software, but that would be painfully slow. Modern CPUs can run guest code directly and hand control back to the host when the guest does something that needs attention. **KVM** (Kernel-based Virtual Machine) is the part of the Linux kernel that puts this CPU feature to use. It exposes it to programs through a file of course. It's a character device called `/dev/kvm`. Let's check it on the Linux host itself, not in the worker.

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

But, KVM is only half the story. It takes care of the CPU and memory. Somebody still has to set up the VM, load the guest kernel and provide the virtual disk and network card. That's the job of a **virtual machine monitor** (VMM). SPACE runs [Firecracker](https://firecracker-microvm.github.io/), a small VMM that creates lightweight VMs called **microVMs**. It's an ordinary Linux process on the worker with a PID, file descriptors and a cgroup, just like the ones we looked at in Part #4. Each sandbox gets its own Firecracker process and its own guest kernel.

Firecracker is the OG. It's the VMM SPACE started with and the one we use in our lab, but it's not the only one. SPACE was designed from the get-go to support multiple VMMs and runtimes. For example, it can also run sandboxes with [Cloud Hypervisor](https://www.cloudhypervisor.org/), another open-source VMM that uses KVM. The same goes for the layer below, which SPACE calls the **substrate**. In our lab, SPACE runs its workers through Kubernetes, but it can also manage them directly. The Linux concepts are the same either way.

How does Kubernetes fit in? Each running sandbox gets its own pod. But, instead of running your code in a regular container, SPACE's runtime launches a Firecracker microVM for that pod. SPACE's own services on the worker run in ordinary pods next to it.

## 🦃 The OS Turducken, Lab vs. Production 🦃

Let's put it all together. What we have in our lab is an **OS turducken**, 3 layers of Linux stuffed inside each other:

1. **The Linux host** is the machine you SSH into. It has its own user space and the kernel with KVM. It runs Docker.
2. **The KinD worker** is a Docker container on the host that plays the role of a Kubernetes node. It has its own user space, with `systemd` as PID 1, but no kernel of its own. It shares the host's kernel. It runs Firecracker.
3. **The guest** is a microVM created by Firecracker. It has its own user space and its own kernel. It runs your code.

![](images/os-turducken.png)

So, the lab has 3 user spaces, but only 2 kernels. The boundary between the host and the worker is made of namespaces and cgroups, enforced by the kernel they share. The boundary between the worker and the guest is a virtual machine.

In production, the middle bird is gone and there's one less dream to wake up from. The Linux host and the Kubernetes node are the same machine, and Firecracker runs right there. That's 2 user spaces and 2 kernels. You don't lose any protection, because the KinD container was never there for security. The virtual machine is what keeps the code in the sandbox away from the host's kernel, and it's there in both cases.

## 🥾 Guest Kernel and Boot Target 🥾

Let's go one level deeper, into the innermost dream. It's time to switch back to your Mac, where you have the tunnel up. From the `space-on-kind` directory, run the following commands in the guest. You should substitute the name of your sandbox for `hello`. If you skipped the earlier parts, `scripts/sbx` is the lab's small CLI for the SPACE API, and its `sh` command runs a shell script inside a sandbox (on the guest OS).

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

The worker's cache is a btrfs filesystem mounted at `/space/cache` on `/dev/loop3`. Your loop device number may be different. As you may recall from Part #4, a loop device makes a file look like a disk. The worker sees a btrfs filesystem on that device, while the guest sees a virtual disk backed by a file in that filesystem.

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

Can we prove it? The guest kernel generates a random boot ID every time it boots and keeps it in memory. In Inception, Cobb spins a top to find out if he's still dreaming. The boot ID is our spinning top. It tells you if you're still in the same dream. Let's go back to the Mac and ask for it.

```console
$ scripts/sbx sh hello 'cat /proc/sys/kernel/random/boot_id'
77154af6-e2f2-49e8-ab40-2394a02a1c40
```

If the ID is the same after you bring the sandbox back, the kernel never rebooted and its memory survived. If the ID is different, it started from scratch.

In [Part #2](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2) I left a marker file in the guest and compared the boot ID before and after two different operations. I repeated the experiment for this post. Both times the file survived. When I suspended the sandbox and woke it up, the boot ID stayed the same. When I stopped it and started it again, the boot ID changed. A pause would have preserved the boot ID too, because the VM never leaves the worker's memory.

When we get to replacing workers, the question won't be whether your file survived. It'll be whether another worker can get the right disk, memory and machine state and run them on a compatible CPU. You'd like your calculation to continue where it left off.

Alright. You made it! You can wake up now.

## ⏭️ What's Next ⏭️

- **#6:** We'll build a template from an OCI image and connect the dots between the guest kernel, the runtime and startup services.
- **#7–8:** We'll explore a worker node and then pick apart one running sandbox.
- **#9–12:** We'll meet the control plane and see how SPACE tracks state, picks workers and keeps sandboxes ready.
- **#13–14:** We'll follow creation and restore from the API to a working guest.
- **#15–16:** We'll drain a worker and replace a group of nodes without leaving anybody's state behind.

## 🏠 Take Home Points 🏠

- A container brings its own user space and shares the host's kernel. A VM brings both.
- The OS turducken, with a Docker container posing as a Kubernetes node, exists only in our KinD lab. In production, the worker node is the Linux host itself.
- KVM and Firecracker give each sandbox its own kernel. That's the boundary that protects the host, in the lab and in production.
- `systemd` runs as PID 1 in both our KinD worker and the guest. The default target tells it what to start.
- Firecracker loads the guest kernel straight into memory. No firmware and no GRUB.
- With btrfs, many sandboxes can share the blocks of one template. Only the blocks they change take up more space.
- A disk snapshot saves your files. A VM snapshot saves your running processes and VM state too, so a suspended sandbox picks up exactly where it left off.

If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python:

📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)

🇵🇹 Até logo! 🇵🇹
