+++
title = 'Safe SPACE #1 - Agents in a Box'
date = 2026-11-26T18:00:00-08:00
categories = ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]
+++

Welcome to **Safe SPACE: Agents in a Box** 👾, a new hands-on series exploring [SPACE](https://github.com/perplexityai/SPACE) (**Sandboxed Platform for Agentic Code Execution**), Perplexity's Open-Source platform for running untrusted agent code inside isolated [Firecracker](https://firecracker-microvm.github.io/) microVMs . Full disclosure: I'm one of the engineers working on SPACE at Perplexity. So, why am I writing this series? Because throughout my career I couldn't talk about all the cool stuff I built. Now, I finally work on an awesome project that is also open source. The goal is to give you a deep understanding of how SPACE works, how to run it safely, and how to build your own agentic applications on top of it.

Everything in this series comes strictly from the public open-source repository, the [public SPACE documentation](https://space.docs.perplexity.ai/guide/index.html), and live experiments you can reproduce yourself 🔬. Over the coming installments we're going to drive SPACE from the outside and then look inside and see what's going on under the cover 🛠️.

**"Good fences make good neighbors."** ~ Robert Frost

<!--more-->

![](images/hero.png)

This is the inaugural post in the **Safe SPACE** series. Our playground is going to be a local [KinD](https://kind.sigs.k8s.io/) lab you can poke, break, and rebuild at will using the companion repo [the-gigi/space-on-kind](https://github.com/the-gigi/space-on-kind). Before we start launching sandboxes and inspecting node internals, let's look at why agents broke the container status quo, what SPACE puts in its place, and how to stand up the lab from a Mac.

## 📦 Why Containers Aren't Enough for Agents 📦

For the past decade, Linux containers have been the default unit of compute. That bargain made sense when the code inside the container was code *your own team* wrote, reviewed, and built in CI. Namespaces and cgroups keep well-behaved microservices out of each other's hair, and sharing a single host Linux kernel keeps startup fast and density high.

AI agents flip the threat model upside down. An agent with code-execution tools doesn't just run static application code. It runs code synthesized on the fly from user prompts, fetched web pages, untrusted repos, and freshly installed packages. Treating that workload like an ordinary microservice leaves two massive holes:

- **A shared host kernel.** Every standard container on a Linux worker makes syscalls directly into the same host kernel. One kernel vulnerability, a leaky `/proc` or `/sys` mount, or an overly generous capability set turns a prompt injection inside one agent task into a host compromise across every workload on that node.
- **Permissive outbound networking.** Typical Kubernetes pods wake up able to reach cluster services, cloud instance metadata endpoints, and the public internet unless you configure and maintain tight network policies everywhere. An agent trying exfiltrate secrets only needs one open socket.

Classic cloud VMs solve the kernel-sharing problem with hardware virtualization, but waiting 30 to 60 seconds for an EC2 instance to boot per agent turn destroys interactive latency and it's expansive. We want to run multiple agents on the same instance to utilize its resources efficiently, but we also want serious isolation, where each agent gets a real Linux kernel and a minimal virtual device model so even if it trashes its own environment it doesn't compromise the host, the network or other agents running in other sandboxes.

That's' why [Firecracker](https://firecracker-microvm.github.io/) microVMs have become the gold standard for agent sandboxes. Originally built at AWS for Lambda and Fargate, Firecracker uses Linux [KVM](https://linux-kvm.org/) hardware virtualization to give *every single sandbox* its own dedicated guest Linux kernel and minimal virtual device model, while still booting in a fraction of a second and restoring from snapshots even faster. When you pair a microVM boundary with copy-on-write root filesystems and default-deny network egress you get a secure and efficient sandbox for your agents that can scale.

## 🛸 What is SPACE Actually? 🛸

Firecracker gives you a fast, minimalist Virtual Machine Monitor (VMM), not a multi-node sandbox platform. You still need templates, image caching, copy-on-write disks, guest command streaming, pause/suspend/wake snapshots, placement across worker nodes, network policy enforcement, and an API to access all this goodness.

That's what [SPACE](https://github.com/perplexityai/SPACE) provides out of the box. The platform itself is written in Rust, while your agent harness or application talks to it over plain HTTP and Server-Sent Events (SSE).

At a high level, SPACE revolves around four core building blocks:

- **Templates** define the starting root filesystem for a sandbox. A fresh install ships with a minimal Ubuntu `seed` template, and builder nodes can build and publish custom templates with your own runtimes and tools baked in.
- **Sandboxes** are isolated Firecracker microVM instances booted from a template (or restored from a snapshot). Each sandbox gets its own guest kernel, its own writable copy-on-write filesystem, and closed outbound networking by default that an operator may open by configuring a fine-grained egress profile.
- **Sessions and Processes** run commands inside a live sandbox. SPACE separates the management control plane (`:8080`) from the streaming data plane (`:8090`): you ask the API to start or attach to a sandbox, receive a short-lived session-scoped token, and stream `stdin`, `stdout`, `stderr`, and exit codes over SSE.
- **Asynchronous Operations** track state transitions cleanly. Creating, pausing, resuming, suspending to object storage, waking, and deleting sandboxes are modeled as reconcilable lifecycle operations backed by PostgreSQL at the cluster-level and SQLite on each node, rather than brittle fire-and-forget RPCs.

The open-source repository ships with batteries included: Kubernetes and local KinD deployment manifests, a web UI, an operator CLI, warm pools and base snapshots for low-latency starts, per-sandbox network gateway daemons, and even an optional E2B Compatibility Wrapper (ECW) if you're migrating existing E2B SDK clients onto SPACE.

SPACE isn't hard-wired to Kubernetes or to a single hypervisor, either. On the orchestration side, the control plane supports both a **Kubernetes substrate** (where each active sandbox maps to a scheduled pod) and a **direct mode** that talks straight to worker services without Kubernetes pods in the middle. On the execution side, SPACE's runtime and environment model is pluggable: alongside Firecracker (`fc`), the open-source codebase already ships a [Cloud Hypervisor](https://www.cloudhypervisor.org/) (`ch`) adapter capable of booting both Linux guests and UEFI Windows guests, reserves a `gvisor` (`gv`) runtime slot in its API and domain schema, and models `HostPlatform` and `GuestPlatform` separately across Linux, Windows, and macOS. In this series, though, we're going to stay laser-focused on **Linux + KinD + Firecracker** — the battle-tested default path where we can watch Kubernetes scheduling, containerd shims, and KVM microVMs work together end to end.

![](images/diagram-space-overview.png)

Seeing the architecture on paper (well, on screen unless you printed it) is nice. But, getting the stack it up and running is even better. But, first let's address an elephant 🐘 in the room.

## 🍎 The Apple Silicon Catch (Why Not All on the Mac?) 🍎

In [KUDD #1](https://the-gigi.github.io/gigi-zone/posts/2026/05/kubectl-deep-dive-01-be-kind/), spinning up a multi-node KinD cluster on a MacBook took one `brew install kind` and thirty seconds inside Docker Desktop or OrbStack. You may be tempted to do the same with SPACE.

Unfortunately, it doesn't work. The reason is pure CPU and hypervisor support. In our setup SPACE runs each sandbox in a Firecracker microVM *inside* a KinD worker container, *inside* Docker. That stack needs both `/dev/kvm` hardware virtualization and `x86_64`.An Apple Silicon Mac can't give you both at once:

- **Local Mac container runtimes run an `arm64` VM.** Docker Desktop, OrbStack, Colima, and Rancher Desktop all run Linux containers inside a lightweight Linux VM on macOS. On Apple Silicon, that Linux VM is `arm64`.
- **Nested virtualization on M3+ still yields `arm64` KVM.** Even if you turn on nested virtualization in Colima or [UTM](https://getutm.app/) on an M3 or newer chip, the `/dev/kvm` exposed inside the guest is `arm64`, not `x86_64`.
- **Software emulation has no KVM.** UTM can emulate an `x86_64` machine via QEMU's Tiny Code Generator (TCG), which gives you the right instruction set without hardware KVM — meaning Firecracker won't run, and compiling SPACE's Rust workspace under emulation would take ages.

One solution is to divide and conquer:

- **A Linux `x86_64` host with `/dev/kvm`** does all the heavy lifting: Docker, KinD, [Tilt](https://tilt.dev/), Rust compilation, containerd shims, and the Firecracker microVMs themselves.
- **Your Mac stays completely lightweight.** You don't need Docker Desktop, KinD, Helm, or Tilt running on macOS at all. Your Mac drives everything over a single SSH tunnel using `kubectl`, `curl`, your browser, and a small `scripts/sbx` helper CLI.

![](images/diagram-mac-ssh-kind.png)

With that split in mind, the first step is picking where that Linux `x86_64` host lives and wiring up passwordless SSH.

## 🖥️ Picking a Linux Host & SSH Setup 🖥️

The first bring-up compiles SPACE's Rust workspace and runs roughly sixty pods across a six-node KinD cluster, so a free-tier cloud micro instances won't cut it (they lack nested virtualization, RAM, and disk). Here's what your Linux host needs:

- **OS and CPU:** `x86_64` Linux, preferably `apt`-based (Ubuntu 24.04 LTS or Debian) with non-interactive `sudo`.
- **Virtualization and kernel devices:** `/dev/kvm` readable and writable by your user, plus `/dev/net/tun`, loop devices, and `btrfs` support (all standard on mainstream distro kernels).
- **Docker:** a working Docker daemon that permits privileged containers (KinD worker nodes run containerd and Firecracker inside privileged containers).
- **Sizing:** 8+ vCPUs, 32 GiB RAM recommended, and at least 30 GiB of free disk space for Docker's data root and your home directory (100 GiB gives you plenty of breathing room).

Here are some options in case you're not sure where to get one:

- **A Linux machine you already own:** Any spare `x86_64` desktop, workstation, or mini PC on your desk with VT-x / AMD-V enabled in BIOS. 
- **GCP Compute Engine:** An Intel instance type such as `n2-standard-8` created with `--enable-nested-virtualization`. Watch out for two GCP gotchas: `e2-*` instance types and AMD instance types don't support nested virtualization. 
- **AWS EC2:** An Intel instance (`c8i` or `m8i`) launched with `--cpu-options NestedVirtualization=enabled`, or any `.metal` instance where KVM is native.
- **Hetzner Dedicated (AX line):** A physical root server with native KVM billed monthly.

Once your host is reachable, set up an SSH key and alias on your Mac so every script in `space-on-kind` can reach it by a single name (`<space-host>`):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/space-on-kind -C space-on-kind
ssh-copy-id -i ~/.ssh/space-on-kind.pub <your-user>@<ip-or-dns-name>
```

Add an entry to `~/.ssh/config` on your Mac (swap `<space-host>` for whatever short alias you like):

```text
Host <space-host>
    HostName <ip-or-dns-name>
    User <your-user>
    IdentityFile ~/.ssh/space-on-kind
    IdentitiesOnly yes
    ServerAliveInterval 15
```

Sanity-check that non-interactive SSH succeeds with zero prompts:

```bash
ssh <space-host> true
```

Once that returns cleanly, you're one command away from a full SPACE cluster.

## ⚙️ One-Command Setup with `space-on-kind` ⚙️

Clone [`space-on-kind`](https://github.com/the-gigi/space-on-kind) on your Mac and kick off the installer:

```bash
git clone --branch space-725115a https://github.com/the-gigi/space-on-kind.git
cd space-on-kind
scripts/install.sh --space-host <space-host>
```

`--branch space-725115a` pins the companion repo to the tag this post was written against: [`space-725115a`](https://github.com/the-gigi/space-on-kind/tree/space-725115a) installs SPACE commit [`725115a`](https://github.com/perplexityai/SPACE/commit/725115aded7f95252f5f9898c993f31ff65a0af5) from October 24, 2026. SPACE moves fast, so this keeps your lab matching what you read here; the repo's [Which SPACE version](https://github.com/the-gigi/space-on-kind/blob/space-725115a/SETUP.md#which-space-version) section shows how to move to a newer SPACE.

You can also export `SPACE_HOST=<space-host>` (for instance via `direnv`) if you get tired of typing the flag. Under the hood, `scripts/install.sh` runs an idempotent pipeline across both machines:

1. **Mac client tools (`scripts/mac-install.sh`):** Checks your Mac's `PATH` for `kubectl`, `jq`, `aws`, and `zstd`, installing only what's missing via Homebrew.
2. **Host preflight (`--check-only` supported):** Copies `scripts/host-install.sh` to `~/.space-on-kind/` on the Linux host and validates CPU architecture, `/dev/kvm` permissions, `/dev/net/tun`, loop devices, `btrfs`, free disk space, and a throwaway privileged Docker container *before* installing anything. If a prerequisite is missing, it stops immediately and tells you exactly what to fix.
3. **Resilient bring-up inside `tmux`:** Starts (or reattaches to) a `tmux` session named `space-install` on the host so a flaky WiFi connection or closed laptop lid mid-compile never aborts the build. Inside that session it clones `perplexityai/SPACE` into `~/SPACE`, runs SPACE's prerequisite installer (KinD, kubectl, Helm, Tilt, Go), stages Firecracker and the guest kernel, spins up the KinD cluster under `tilt up`, and verifies the `seed` template plus a `root@local` login.

Every step is safe to rerun — existing tools are kept and an already-running cluster is reused.

Once `install.sh` finishes, open the SSH tunnel from your Mac:

```bash
scripts/tunnel.sh <space-host>
```

That single background tunnel forwards five HTTP/UI ports from the Linux host straight to `127.0.0.1` on your Mac, plus writes a dedicated kubeconfig at `~/.kube/space-on-kind.yaml` pointing at the forwarded KinD API server:

- **`127.0.0.1:8080`** — SPACE Management API
- **`127.0.0.1:8090`** — SPACE Data Plane (command execution and SSE output streams)
- **`127.0.0.1:3000`** — SPACE Web UI
- **`127.0.0.1:8333`** — Local S3-compatible object storage (templates and VM snapshots)
- **`127.0.0.1:10350`** — Tilt UI (live build and deployment dashboard)
- **Random local port** — KinD Kubernetes API server via `~/.kube/space-on-kind.yaml`

Run `--status` to verify every single endpoint answers from your Mac:

```text
$ scripts/tunnel.sh <space-host> --status
[tunnel] tunnel to <space-host> is up; checking endpoints:
[tunnel]   ok    API             http://127.0.0.1:8080/healthz
[tunnel]   ok    Data-plane      http://127.0.0.1:8090/healthz
[tunnel]   ok    UI              http://127.0.0.1:3000/login
[tunnel]   ok    Object-storage  http://127.0.0.1:8333/healthz
[tunnel]   ok    Tilt-UI         http://127.0.0.1:10350/
[tunnel]   ok    KinD-API        kubectl --kubeconfig /Users/you/.kube/space-on-kind.yaml
[tunnel] all endpoints answer
```

If you want to shut down the tunnel type `scripts/tunnel.sh <space-host> --stop`. It tears the local forwards down cleanly.

Alright, we got a Linux host with SPACE installed. We established a secure SSH tunnel from our Mac. We verified every endpoint answers. Now, let's take explore what's going on there.

## 🔍 Exploring the UI, API, and Nodes 🔍

Let's take a quick look at the SPACE control plane (separate from the k8s control plane), the templates, and the node pools.

First, open `http://127.0.0.1:3000` in your browser and sign in with the default local credentials (`root@local` / `password`). You'll find one organization (`Local`), zero sandboxes so far, the pre-built `seed` Ubuntu Firecracker template under **Templates**, and four registered KinD worker nodes under **Nodes**:

![](images/ui-nodes.png)

Notice the **Role** badges in that screenshot: two nodes are `worker` (where sandboxes run) and two are `builder` (where custom templates get built). Let's verify the exact same truth from the command line through the REST API.

Mint a bearer token against `http://127.0.0.1:8080/auth/v1/sessions`:

```bash
export SPACE_API_URL=http://127.0.0.1:8080
export SPACE_API_TOKEN="$(
  jq -nc '{email: "root@local", password: "password"}' |
    curl -s -H 'Content-Type: application/json' --data-binary @- \
      "$SPACE_API_URL/auth/v1/sessions" |
    jq -r .token
)"
```

Now query who you are and inspect the `seed` template metadata:

```text
$ curl -s -H "Authorization: Bearer $SPACE_API_TOKEN" $SPACE_API_URL/auth/v1/me |
    jq '{email: .user.email, role: .user.role, org: .org.name, substrate}'
{
  "email": "root@local",
  "role": "organization_admin",
  "org": "Local",
  "substrate": "k8s"
}

$ curl -s -H "Authorization: Bearer $SPACE_API_TOKEN" $SPACE_API_URL/v1/templates |
    jq '.data[] | {name, description, variants: [.variants[] | {runtime, arch, artifact_size_bytes}]}'
{
  "name": "seed",
  "description": "Minimal Ubuntu Firecracker seed (local build)",
  "variants": [
    {
      "runtime": "firecracker",
      "arch": "x86_64",
      "artifact_size_bytes": 472432640
    }
  ]
}
```

Finally, peek underneath SPACE at the Kubernetes substrate using the kubeconfig `tunnel.sh` wrote for us, surfacing the `space.pplx.net/node-pool` label:

```text
$ kubectl get nodes -L space.pplx.net/node-pool --kubeconfig ~/.kube/space-on-kind.yaml --context kind-space-local
NAME                        STATUS   ROLES           AGE   VERSION   NODE-POOL
space-local-control-plane   Ready    control-plane   25m   v1.34.0
space-local-worker          Ready    <none>          24m   v1.34.0   sandbox
space-local-worker2         Ready    <none>          24m   v1.34.0   sandbox
space-local-worker3         Ready    <none>          24m   v1.34.0   infra
space-local-worker4         Ready    <none>          24m   v1.34.0   builder
space-local-worker5         Ready    <none>          24m   v1.34.0   builder
```

As you can see the cluster divides responsibility across four node pools:

- **`control-plane`** (`space-local-control-plane`) runs Kubernetes itself (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`).
- **`infra`** (`space-local-worker3`) hosts SPACE's control plane and backing services: `space-api`, `space-data-plane`, `space-cluster-controller`, PostgreSQL, Redis, the S3-compatible object store, and the web UI.
- **`builder`** (`space-local-worker4`, `space-local-worker5`) handles building custom sandbox templates into Firecracker-ready rootfs artifacts.
- **`sandbox`** (`space-local-worker`, `space-local-worker2`) is where user sandboxes actually land — using SPACE's custom `space-kind-node` image with a custom containerd shim that turns a Kubernetes pod into a jailed Firecracker microVM.

Those two `sandbox` worker containers are where the real magic happens, and we now have direct `kubectl`, HTTP API, and SSH access to inspect every single byte of it in addition to built-in web UI.

## ⏭️ What's Next ⏭️

Now that our lab is up and every endpoint is answering on `127.0.0.1`, here's what we'll cover in the future:

- **Your First Sandbox:** Creating microVMs with `scripts/sbx` and raw `curl` + SSE, streaming command output, testing default-deny egress, pausing vs. suspending to object storage, and inspecting compressed VM snapshots on disk.
- **Building Custom Templates:** Moving beyond `seed` by building custom templates on `builder` nodes with extra packages, foreground startup apps, and content-addressed releases.
- **Worker Node & MicroVM Internals:** `docker exec`-ing onto a `sandbox` worker node to inspect its nine node services, SQLite state, btrfs copy-on-write subvolumes, custom containerd shim, Firecracker chroot jail, and `spaced` talking over vsock.
- **Cluster Control Plane, Placement, and Warm Pools:** How the management API, PostgreSQL desired-state reconciliation, cluster controller, placement, and pre-booted warm pools coordinate across the cluster.
- **Creation & Wake/Restore Play-by-Play:** Tracing `POST /v1/sandboxes` all the way to an interactive command session, then tracing `wake` for both fast same-node restores and cross-node restores from object storage.
- **Draining Nodes & Blue-Green Node Group Rollouts:** Why naive `kubectl drain` breaks stateful microVMs, how SPACE evacuates sandboxes safely, and how to roll worker node groups across two Managed Node Groups without losing active work.

## 🏠 Take Home Points 🏠

- AI agents execute code synthesized dynamically from untrusted inputs, which makes shared-kernel containers and open pod egress a dangerous default.
- Open-source [SPACE](https://github.com/perplexityai/SPACE) (Apache-2.0) runs every agent sandbox inside its own hardware-virtualized Firecracker microVM behind a language-agnostic HTTP and SSE API.
- Apple Silicon Macs can't supply `x86_64` `/dev/kvm`, so pairing a Linux `x86_64` KVM host with a lightweight SSH tunnel keeps your Mac clean while giving Firecracker native hardware virtualization.
- [`the-gigi/space-on-kind`](https://github.com/the-gigi/space-on-kind) automates host preflight, resilient `tmux`-backed installation, and local port forwarding in two idempotent scripts (`install.sh` and `tunnel.sh`).
- A SPACE-on-KinD cluster separates `control-plane`, `infra`, `builder`, and `sandbox` node pools so it behaves like a real multi-pool deployment right inside Docker.

If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python (unrelated to SPACE or Perplexity):

📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)

🇯🇵 またね、みんな！🇯🇵
