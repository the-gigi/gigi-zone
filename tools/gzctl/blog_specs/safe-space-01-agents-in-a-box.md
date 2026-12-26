Safe SPACE #01. Slug: safe-space-01-agents-in-a-box.

Title: Safe SPACE #1 - Agents in a Box

Series: Safe SPACE: Agents in a Box. This is the inaugural post.

Audience: Engineers building or running AI agents, platform/Kubernetes engineers curious how Firecracker microVM sandboxes fit onto Kubernetes, and readers of CCDD/KUDD who want to see what happens underneath an agent's `bash` tool.

Bottom line: AI agents that execute arbitrary code shouldn't share your host kernel or have open network access by default. SPACE (Sandboxed Platform for Agentic Code Execution, Apache 2.0 at https://github.com/perplexityai/SPACE) runs every agent sandbox inside its own Firecracker microVM behind an HTTP + SSE API. Installment #1 introduces SPACE, explains why an Apple Silicon Mac can't run SPACE's x86_64 KVM stack directly, and sets up a complete local SPACE-on-KinD lab driven from a Mac over SSH using https://github.com/the-gigi/space-on-kind so readers can follow every future post hands-on.

Personal angle & disclosure:
- State transparently in the intro: Gigi is one of the engineers working on SPACE at Perplexity, and everything in this series comes strictly from the public Apache-2.0 repository (https://github.com/perplexityai/SPACE), the public docs (https://space.docs.perplexity.ai/guide/index.html), and hands-on experiments on a local KinD cluster via https://github.com/the-gigi/space-on-kind.
- Frame the motivation as curiosity + learning by taking things apart: building a personal `space-on-kind` lab to drive SPACE from a Mac and poke at every layer (API, node daemons, containerd shim, Firecracker jail, btrfs CoW disks, object-store snapshots).

Series arc (for continuity across installments — keep all titles literal and crystal clear about sandboxing and cluster internals; no outer-space metaphors and no E2B in titles; every topic below is verified present in public `perplexityai/SPACE`):
- Act I — Hands-On User Workflow:
  1. Safe SPACE #1 - Agents in a Box (this post — Medium: https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc): Why agents need microVMs, what open-source SPACE is, why Apple Silicon needs a Linux KVM host, and standing up SPACE on KinD from a Mac (`SETUP.md`).
  2. Safe SPACE #2 - Your First Sandbox (`safe-space-02-your-first-sandbox` — Medium: https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2): Creating sandboxes with `scripts/sbx` and raw REST/SSE, command sessions, stdout/stderr + exit codes, default-deny egress, live cgroup/network stats, pause/resume vs. suspend/wake, idle auto-suspend, and opening up the local object store to inspect a suspended VM's memory and disk snapshot (`SANDBOX.md`).
  3. Safe SPACE #3 - Building Custom Templates (`safe-space-03-building-custom-templates`): What constitutes a SPACE template (`rootfs.ext4.zst`, `manifest.json`, `metadata.json`, plus `seed`'s baked-in `spaced-svc` and `space.target` guest bundle), how `builder` nodes construct custom templates inside disposable 20 GiB Firecracker VMs, first contact with `space-admin-cli` + `/admin/api/v1`, lazy worker pulls, digest pinning, and instant tag rollbacks (`node/templates.md`).
  4. Safe SPACE #4 - Linux Primer Part 1: Core Concepts (`safe-space-04-linux-primer` — Medium: https://medium.com/@the.gigi/safe-space-4-linux-primer-part-1-core-concepts-74814eaad056): Kernel and distributions, processes, file descriptors, devices, filesystems, namespaces, networking and cgroups.
  5. Safe SPACE #5 - Linux Primer Part 2: Containers and MicroVMs (`safe-space-05-from-containers-to-microvms` — Medium draft, not published yet: https://medium.com/@the.gigi/e6fc84312645): KinD vs. production, systemd, KVM and Firecracker, guest boot, btrfs copy-on-write disks and VM snapshots.
  6. Safe SPACE #6 - Templates, Runtimes and OCI Images (`safe-space-06-templates-runtimes-and-oci-images`): Runtime & snapshot compatibility bindings (`manifest.json` `execution` — cold-boot portability across runtime versions vs. snapshot coupling + `spaced_compatibility_family`), external host-staged `vmlinux` and custom `[guest_kernel]` SHA-256 pins, foreground boot services via `set_runtime` (`docs/native-template-runtime.md`), and building microVM templates from OCI container images (`from = "oci-image"`).
- Act II — Node and MicroVM Internals:
  7. Safe SPACE #7 - Worker Node Internals (`safe-space-07-worker-node-internals`): Climbing onto a KinD worker node — node pools, the 9 node services, per-daemon Unix users & SQLite databases, btrfs template subvolumes, and how the containerd shim turns a `pause` pod into a Firecracker microVM (`NODE_INTERNALS.md` + `node/`).
  8. Safe SPACE #8 - Inside a Running Sandbox (`safe-space-08-inside-a-running-sandbox`): Dissecting one live sandbox end-to-end — Firecracker's chroot jail, UIDs and cgroups, 3.66 MiB copy-on-write btrfs rootfs, `spaced` over vsock, and `space-netgtw-svc` enforcing egress inside `sns-000001` (`SANDBOX_INTERNALS.md` + `sandbox/`).
- Act III — Cluster Control Plane and End-to-End Traces:
  9. Safe SPACE #9 - Cluster Control Plane Overview (`safe-space-09-cluster-control-plane-overview`): High-level cluster topology — management API vs. command-stream data plane, cluster controller, `infra` services (PostgreSQL, Redis, object storage, UI), and Kubernetes vs. direct worker adapters (`docs/architecture.md`).
  10. Safe SPACE #10 - Cluster-Level State Management (`safe-space-10-cluster-level-state-management`): Desired-state reconciliation in PostgreSQL, asynchronous lifecycle operations, leader-elected dispatching vs. inline execution, and node-to-control-plane reconciliation (`docs/architecture.md` + `node/state.md`).
  11. Safe SPACE #11 - Sandbox Placement (`safe-space-11-sandbox-placement`): How sandboxes get scheduled across worker nodes and node pools (`docs/architecture.md`).
  12. Safe SPACE #12 - Warm Pools (`safe-space-12-warm-pools`): Pre-booted `pool-role=warm` pods with paused microVMs and reserved sandbox IDs, `warm_pool_policies` / `kubernetes_pool_configs` / `kubernetes_pool_slots`, `FOR UPDATE SKIP LOCKED` claiming, rolling pools across template releases, template-delete `409` guards, and node-local base snapshots in direct mode (`docs/warm-pools.md`, `docs/space/design/warm-pools.md`, `docs/base-snapshots.md`).
  13. Safe SPACE #13 - Sandbox Creation Play-by-Play (`safe-space-13-sandbox-creation-play-by-play`): Tracing a user request from `POST /v1/sandboxes` all the way to a running Firecracker microVM with `spaced` ready and an attached command stream.
  14. Safe SPACE #14 - Sandbox Wake and Restore Play-by-Play (`safe-space-14-sandbox-wake-and-restore`): Tracing `wake` end-to-end for both same-node local snapshot restore and cross-node restore from object storage, including restore source selection, leases, and dispatch fences.
- Act IV — Day-2 Fleet Operations:
  15. Safe SPACE #15 - Draining a Sandbox Node (`safe-space-15-draining-a-sandbox-node`): Why `kubectl drain` breaks stateful microVMs, how SPACE's cluster-controller drain pipeline evacuates resident sandboxes, guards in-flight snapshot uploads, and gates node termination.
  16. Safe SPACE #16 - Blue-Green Node Group Rollouts (`safe-space-16-blue-green-node-group-rollouts`): Why native EKS rolling updates drop sandboxes, launch-template pinning, and zero-loss node replacement across two Managed Node Groups (`rollout-mng` cohorts).
  17. Optional bonus topic: Egress Profiles and Network Policy (`docs/egress-profiles.md`). (Keep E2B Compatibility Wrapper out of titles — mention it only briefly in prose as a migration path.)

Categories: ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]
(Note: gzctl sends the first 5 categories as Medium tags.)

Closing greeting: Japanese. Flag emoji 🇯🇵. "Mata ne, minna! (またね、みんな！)" (fresh rotation; recent posts used German, Greek, Latin, Italian, Swedish, Welsh, Finnish).

Section outline:

1. Hook + bolded quote + <!--more--> + hero.png + Series intro
   - Hook (4-5 sentences, 3-4 emoji): Giving an LLM agent a `bash` tool on your laptop or inside a plain Docker container feels magical right up until it `rm -rf`s the wrong mount, probes your cloud metadata endpoint, or tickles a kernel bug 💥. Welcome to **Safe SPACE: Agents in a Box**, a new hands-on series exploring [SPACE](https://github.com/perplexityai/SPACE) — **Sandboxed Platform for Agentic Code Execution**, Perplexity's Apache-2.0 platform for running untrusted agent code inside isolated Firecracker microVMs 📦. Full disclosure: I'm one of the developers working on SPACE, and in this series we're going to dissect the public open-source stack layer by layer on a local [KinD](https://kind.sigs.k8s.io/) cluster 🔬.
   - Bolded quote: **"Good fences make good neighbors."** ~ Robert Frost
   - `<!--more-->`
   - `![](images/hero.png)`
   - Series intro paragraph: Establish **Safe SPACE: Agents in a Box** as a multi-part hands-on tour powered by the companion repo [the-gigi/space-on-kind](https://github.com/the-gigi/space-on-kind) so readers on macOS can run every single command themselves.

2. ## 📦 Why Containers Aren't Enough for Agents 📦
   - Traditional microservices run code *you* wrote; AI agents run code *synthesized on the fly* from untrusted prompts, scraped web pages, and third-party packages.
   - Plain containers share the host Linux kernel (one kernel CVE or misconfigured mount away from host escape) and in most setups start with wide-open egress.
   - Full cloud VMs isolate well, but waiting 30-60 seconds per agent task kills interactive loops.
   - Enter Firecracker microVMs: hardware virtualization via Linux KVM, dedicated guest kernel per sandbox, minimal device model, fast boot/snapshot restore, plus copy-on-write filesystems and default-deny networking.

3. ## 🏗️ What SPACE Actually Is 🏗️
   - High-level tour grounded strictly in <https://github.com/perplexityai/SPACE> and <https://space.docs.perplexity.ai/guide/index.html>:
     - Written in Rust, Apache-2.0 licensed, driven over a clean HTTP API + SSE data plane (your app doesn't need to be in Rust; Python stdlib or `curl` works).
     - Core nouns: **Template** (starting rootfs environment, like `seed`), **Sandbox** (an isolated Firecracker microVM instance with its own kernel and writable CoW filesystem), **Session / Process** (commands attached over a separate data-plane stream with session-scoped tokens), and **Operations** (async lifecycle transitions: create, pause/resume, suspend/wake, delete).
     - Mention batteries included in the open-source repo: Kubernetes + KinD support, web UI, operator CLI, warm pools, base snapshots, operator egress profiles, and an E2B Compatibility Wrapper (ECW).
     - Add one paragraph on substrate & runtime pluggability (strictly public facts): SPACE supports both a Kubernetes substrate and a Kubernetes-free **direct mode** (`docs/architecture.md`), and its execution layer is pluggable (`Firecracker`, `Cloud Hypervisor` for Linux and UEFI Windows guests, a `gvisor` runtime slot in the schema, and separate `HostPlatform`/`GuestPlatform` identities across Linux, Windows, and macOS in `docs/execution-environments.md`), while making clear that this series targets **Linux + KinD + Firecracker**.
   - Diagram: `images/diagram-space-overview.png` (Your Agent/App -> SPACE Control Plane API & Data Plane -> Worker Node -> Firecracker MicroVMs from Template). Transition sentence leading into the local lab problem.

4. ## 🍎 The Apple Silicon Catch (Why Not All on the Mac?) 🍎
   - In KUDD #1 (`Be KinD`), `kind create cluster` ran right inside Docker Desktop/OrbStack on the Mac. Why doesn't that work for SPACE?
   - Walk through the exact 3 constraints from `space-on-kind/SETUP.md` (in prose/bullets, NO markdown tables!):
     1. SPACE runs each sandbox in a Firecracker microVM inside a KinD node container, which requires `/dev/kvm` AND `x86_64` in SPACE's local setup.
     2. Docker Desktop, OrbStack, Colima, and Rancher Desktop on Apple Silicon run an `arm64` Linux VM. Even on M3+ chips with nested virtualization enabled, `/dev/kvm` is `arm64`, not `x86_64`.
     3. QEMU software emulation (`x86_64` TCG under UTM) has no KVM, so Firecracker can't run and compiling SPACE's Rust workspace would crawl.
   - The clean split in `space-on-kind`:
     - **Linux x86_64 host with `/dev/kvm`** runs Docker, KinD, Tilt, and SPACE.
     - **Your Mac** stays clean (no Docker, KinD, or Tilt needed locally!) and drives everything over an SSH tunnel (`kubectl`, `curl`, browser UI, Tilt UI).
   - Diagram: `images/diagram-mac-ssh-kind.png` (Mac laptop with browser/kubectl/CLI -> SSH tunnel forwarding 8080, 8090, 3000, 8333, 10350, K8s API -> x86_64 Linux KVM host -> Docker -> KinD nodes -> Firecracker microVMs).

5. ## 🖥️ Picking a Linux Host & SSH Setup 🖥️
   - Summarize host requirements from `SETUP.md` (x86_64 Ubuntu/Debian, `/dev/kvm` rw, `/dev/net/tun` + loop + btrfs, privileged Docker, 8+ vCPUs / 32 GiB RAM / 30-100 GiB disk because the first bring-up compiles SPACE's Rust workspace).
   - Briefly cover the 4 practical options in prose/list (NO markdown table):
     - Spare x86_64 Linux box / mini PC on your desk (VT-x / AMD-V on, Ubuntu 24.04 LTS — free and native KVM). Also give a quick nod to the Arch/Omarchy notes in `SETUP.md` (`pacman -S --needed jq lsof unzip`, `docker` + `kvm` groups, excluding Docker/`~/.kind-data` from btrfs root snapshots).
     - GCP Compute Engine Intel `n2-standard-8` with `--enable-nested-virtualization` (note the gotcha: E2 and AMD shapes don't support nested virt; stop between sessions).
     - AWS EC2 Intel `c8i`/`m8i` with `NestedVirtualization=enabled` or `.metal`.
     - Hetzner dedicated AX line if keeping a box up full-time.
   - SSH config snippet using `<space-host>` placeholder (`ssh-keygen -t ed25519 -f ~/.ssh/space-on-kind`, `~/.ssh/config` block, `ssh <space-host> true`).

6. ## ⚙️ One-Command Setup with `space-on-kind` ⚙️
   - Clone `https://github.com/the-gigi/space-on-kind` and run:
     ```bash
     scripts/install.sh --space-host <space-host>
     ```
   - Explain what `install.sh` orchestrates (idempotently, inside a `tmux` session named `space-install` so dropped WiFi never kills the Rust build):
     1. Installs lightweight Mac client tools if missing (`kubectl`, `jq`, `aws`, `zstd`).
     2. Preflights the Linux host before touching anything (`--check-only` supported): CPU arch, `/dev/kvm`, loop/tun/btrfs, free disk, and a throwaway privileged container test.
     3. Clones `perplexityai/SPACE`, installs KinD/Helm/Tilt/Go prerequisites, stages Firecracker + the guest kernel, spins up the multi-node KinD cluster under Tilt, and verifies the `seed` template + `root@local` login.
   - Open the SSH tunnel from the Mac and verify all 6 endpoints:
     ```bash
     scripts/tunnel.sh <space-host>
     scripts/tunnel.sh <space-host> --status
     ```
     Include the real `--status` output from `SETUP.md` (using `/Users/you/.kube/space-on-kind.yaml`, never a real username path):
     - `8080` API (`/healthz`)
     - `8090` Data plane (`/healthz`)
     - `3000` Web UI (`/login`)
     - `8333` Object storage (`/healthz`)
     - `10350` Tilt UI
     - KinD API via `~/.kube/space-on-kind.yaml`

7. ## 🔍 Exploring the UI, API, and Nodes 🔍
   - Quick victory lap from the Mac *before* creating our first sandbox (saving sandbox creation for #2):
     - Web UI at `http://127.0.0.1:3000` (`root@local` / `password`): `Local` org, `seed` Ubuntu template, worker/builder nodes reporting in.
     - Authenticating against `http://127.0.0.1:8080/auth/v1/sessions` with `curl` + `jq` to grab a bearer token.
     - Peeking at the KinD node topology via `kubectl`:
       ```bash
       kubectl get nodes -L space.pplx.net/node-pool --kubeconfig ~/.kube/space-on-kind.yaml --context kind-space-local
       ```
       Point out the 4 roles (`control-plane`, `infra`, `builder`, `sandbox`) — teasing how those `sandbox` worker containers actually launch Firecracker microVMs inside Docker.

8. ## ⏭️ What's Next ⏭️
   - 6 concise bullets previewing the arc of **Safe SPACE: Agents in a Box** (keep it crisp without listing all 13 titles verbatim):
     - **Your First Sandbox**: creating microVMs with `scripts/sbx` and raw `curl` + SSE, streaming commands, default-deny egress, pause/resume vs. suspend/wake, and inspecting zstd VM snapshots in the local object store.
     - **Building Custom Templates**: moving beyond `seed` on `builder` nodes with custom packages, foreground startup apps, and content-addressed releases.
     - **Node & Sandbox Internals**: `docker exec`-ing onto a worker node to inspect its 9 daemons, SQLite state, btrfs CoW subvolumes, containerd shim, Firecracker jail, and `spaced` over vsock.
     - **Cluster Control Plane, Placement, and Warm Pools**: how the API, PostgreSQL desired state, cluster controller, placement, and pre-booted warm pools fit together.
     - **Creation & Wake/Restore Play-by-Play**: tracing a user request end-to-end from HTTP call to a live command session, plus same-node vs. cross-node snapshot restore.
     - **Stateful Node Drain & Blue-Green MNG Rollouts**: evacuating live sandboxes safely without dropping state and rolling worker node groups across two Managed Node Groups.

9. ## 🏠 Take Home Points 🏠
   - AI agents executing synthesized or untrusted code need hardware-virtualized isolation and default-deny networking, not just shared-kernel containers.
   - Open-source SPACE (Apache 2.0) runs agent sandboxes inside Firecracker microVMs managed over a language-agnostic HTTP and SSE API.
   - Apple Silicon Macs can't provide `x86_64` `/dev/kvm`, so the cleanest local setup pairs a Linux KVM host with an SSH tunnel back to your Mac.
   - `the-gigi/space-on-kind` automates the entire bring-up (`install.sh`) and local port forwarding (`tunnel.sh`) idempotently inside `tmux`.
   - Every SPACE-on-KinD cluster splits nodes into `control-plane`, `infra`, `builder`, and `sandbox` pools — ready for us to launch and dissect real microVMs in Part 2.

10. Book plug (default AI book: `Design Multi-Agent AI Systems Using MCP and A2A`) + Japanese closing greeting: `🇯🇵 Mata ne, minna! (またね、みんな！) 🇯🇵`

Tone & safety rules:
- Use contractions throughout prose ("don't", "can't", "isn't", "it's"). Never use the words "honest" or "honestly".
- Never use markdown tables anywhere in the post (Medium breaks them). Render port lists, host options, and node-pool summaries as tight bullet lists or code blocks.
- Sweep H2/H3 headings for `--` and wrap any flag tokens in backticks so Medium doesn't turn `--` into an em-dash.
- Public-only check: strictly stick to public `perplexityai/SPACE`, `space.docs.perplexity.ai`, and `the-gigi/space-on-kind`. Use `<space-host>` and `/Users/you/...` in every snippet and output block.

Images to generate when drafting:
- `hero.png`: Playful xkcd-ish cartoon illustration on a light background: an energetic little robot AI agent with wrench, bash prompt, and sparks happily tinkering inside a thick-walled, locked transparent glass security box labeled "MicroVM Sandbox", sitting inside a shipping container labeled "KinD", while an engineer (or calm cat) watches from a MacBook desk outside over an SSH cable. Warm colors, clean lines.
- `diagram-space-overview.png`: Clean light-background architecture diagram showing: "Your AI Agent / App" -> HTTP API (8080) & SSE Data Plane (8090) -> "SPACE Control Plane" -> "Sandbox Worker Node" -> isolated "Firecracker MicroVMs" cloned from a "Seed Template".
- `diagram-mac-ssh-kind.png`: Clean light-background topology diagram showing two boxes: left box "Your Mac (arm64)" with Browser (:3000, :10350), `scripts/sbx` / `curl` (:8080, :8090), and `kubectl`; arrow labeled "SSH Tunnel (`scripts/tunnel.sh`)" pointing to right box "Linux x86_64 Host (`/dev/kvm`)" containing Docker -> KinD Cluster (`infra`, `builder`, `sandbox` workers) -> Firecracker microVMs.
