Safe SPACE #02. Slug: safe-space-02-your-first-sandbox.

Title: Safe SPACE #2 - Your First Sandbox

Series: Safe SPACE: Agents in a Box. Installment #2 of 13 (Act I — Hands-On User Workflow).

Audience: Engineers building or running AI agents, platform/Kubernetes engineers exploring microVM sandboxes, and readers following the hands-on `space-on-kind` lab from Part #1.

Bottom line: In Part #1 we stood up a multi-node SPACE-on-KinD cluster over SSH and confirmed four worker nodes were healthy with zero sandboxes running. In Part #2 we tour SPACE's API surfaces, see firsthand why driving raw REST + async operation polling + base64 SSE streams with `curl` gets old fast, switch to the `scripts/sbx` CLI wrapper, boot a Firecracker microVM in ~1-2 seconds, inspect guest isolation and default-deny egress, compare all three non-destructive ways to park a sandbox (`pause`/`resume`, `suspend`/`restore`, and `stop`/`start` — plus polymorphic `wake`), and crack open the Versity S3 Gateway (`:8333`) to inspect the zstd-compressed snapshot files of a hibernated VM.

Series continuity & Part #1 link:
- Series index right after `![](images/hero.png)`:
  1. [Safe SPACE #1 - Agents in a Box](<Part #1 published Medium URL — fallback to https://the-gigi.github.io/gigi-zone/posts/2026/11/safe-space-01-agents-in-a-box/ until final Medium URL is confirmed>)
  2. Safe SPACE #2 - Your First Sandbox (this post)
- Keep all series references aligned with the 13-part arc established in `safe-space-01-agents-in-a-box.md` (#2 Your First Sandbox, #3 Building Custom Templates, #4 Worker Node Internals, #5 Inside a Running Sandbox, #6 Cluster Control Plane Overview, #7 Cluster-Level State Management, #8 Sandbox Placement, #9 Warm Pools, #10 Sandbox Creation Play-by-Play, #11 Sandbox Wake and Restore Play-by-Play, #12 Draining a Sandbox Node, #13 Blue-Green Node Group Rollouts).

Categories: ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]
(Note: `gzctl` sends the first 5 categories as Medium tags.)

Closing greeting: Dutch. Flag emoji 🇳🇱. `🇳🇱 Tot ziens, vrienden! 🇳🇱`

Pre-drafting lab prep note (for `the-gigi/space-on-kind`):
- `space-on-kind/scripts/sbx` currently matches `pause|resume|suspend|wake` in its command router (`case "${1:-}"`) and rejects `exec` on non-`running` states with hints only for `paused` and `suspended`. Before capturing the `stop`/`start`/`restore` terminal transcript for drafting, extend `scripts/sbx` in `space-on-kind` with `stop|start|restore` (and a `stopped` hint in `cmd_exec`) — or show `:stop` / `:start` / `:restore` via `sbx` if updated, falling back to `curl` if kept minimal.

Section outline:

1. Hook + bolded quote + `<!--more-->` + `![](images/hero.png)` + Series index
   - Hook (3-5 sentences, 3-4 emoji): At the end of Part #1 we had a full SPACE-on-KinD cluster humming on a Linux KVM host, tunnelled cleanly back to a Mac, and zero sandboxes running 👾. Today we take the bubble wrap off: we'll map out SPACE's APIs, see why raw `curl` takes five requests just to run `uname`, and let a tiny CLI handle the plumbing so we can focus on the fun parts 🛠️. We'll boot an isolated [Firecracker](https://firecracker-microvm.github.io/) microVM from the `seed` template, watch default-deny egress stop outbound traffic cold 🔒, test all three ways to park and revive a sandbox (`pause`/`resume`, `suspend`/`restore`, and `stop`/`start`), and crack open a hibernated VM's compressed memory and btrfs delta on disk 🔬.
   - Bolded quote: **"Talk is cheap. Show me the code."** ~ Linus Torvalds
   - `<!--more-->`
   - `![](images/hero.png)`
   - Series intro + numbered inline list linking Part #1 and marking Part #2 as `(this post)`. Remind cold readers in one sentence that [SPACE](https://github.com/perplexityai/SPACE) (**Sandboxed Platform for Agentic Code Execution**) runs every sandbox in its own Firecracker microVM and that all commands below run on a Mac through the [the-gigi/space-on-kind](https://github.com/the-gigi/space-on-kind) SSH tunnel (`scripts/tunnel.sh <space-host> --status`).

2. ## 🧭 SPACE's APIs: Why You Don't Want to Type Raw `curl` All Day 🧭
   - Orient the reader on SPACE's HTTP surfaces (`docs/api/index.md`, `docs/ecw.md`) using three `###` subsections written as prose paragraphs (no bullets, no markdown tables):
     - `### Native /v1 API`: SPACE's primary REST + SSE/WebSocket contract across `:8080` (control plane) and `:8090` (data plane), divided into three stability tiers via custom OpenAPI vendor extension `x-space-m1-status` (`m1-supported` at `/openapi-m1.json` for the frozen 14-operation Milestone 1 SDK baseline; `incubating` at `/openapi.json` enabled by default with `:stop`, `:start`, `:resume`, `:restore`, `:kill`, `/stats`, `/network-policy`, `/templates`, and file endpoints; `incubating-hidden` at `/openapi-full.json` gated off by default for `:checkpoint`, `:rollback`, `/snapshots`).
     - `### Admin API (/admin/api/v1)`: cross-org operator routes on `:8080` used by the Web UI (`:3000`) and cluster administrators (node inventory, drain controls, `:force-stop`).
     - `### E2B Compatibility Wrapper (ECW)`: separate compatibility surface for existing E2B SDK callers (`e2b==2.21.1`) where E2B `pause`/`resume` translate to SPACE `suspend`/`restore` and `sandbox.kill()` maps to `delete` (no resident-memory `pause`/`resume` or `stop`/`start`). New integrations should target native `/v1`.
   - Show **why raw `curl` is cumbersome** by walking through the exact 5-step ceremony required just to boot one sandbox and run `uname -srm` (`SANDBOX.md`, `docs/first-sandbox.md`):
     1. Mint a bearer token via `POST /auth/v1/sessions` on `:8080`.
     2. `POST /v1/sandboxes` with `Authorization: Bearer $SPACE_API_TOKEN` and a mandatory `Idempotency-Key: create-$(uuidgen)` -> returns `202 Accepted` with `{operation_id, sandbox_id}`, *not* a running VM.
     3. Poll `GET /v1/operations/$OP` in a loop until `.state == "succeeded"`.
     4. `POST /v1/sandboxes/$SBX/commands` on `:8080` with another `Idempotency-Key` -> creates a `proc_...` session and returns `attach.events_url` plus a separate **session-scoped** `attach.token` (creating the command alone doesn't start execution!).
     5. Open an SSE stream with `curl -sN` against `:8090` (**data plane**, using `$attach_token`, not `$SPACE_API_TOKEN`), strip `data: ` prefixes, base64-decode `stdout` and `stderr` frames separately, and check `process_exited.exit_code` (because HTTP 200 or `event: closed` alone isn't success).
     - Note the 1-request SSE attach shortcut (`Accept: text/event-stream` on command creation) and SPACE's zero-dependency `examples/first_sandbox.py`, then contrast that whole shell pipeline with two clean commands via `scripts/sbx`:
       ```bash
       scripts/sbx create hello
       scripts/sbx exec hello -- uname -srm
       ```
   - Explain what `scripts/sbx` (`the-gigi/space-on-kind/scripts/sbx`) buys us for the rest of the post: cached login (`~/.space-on-kind/api-token`, `0600`), automatic `Idempotency-Key` generation, `wait_op` polling, name/prefix resolution, and base64 SSE demuxing with real exit codes.

3. ## 🚀 Creating and Probing Your First Sandbox 🚀
   - Quick tunnel check (`scripts/tunnel.sh <space-host> --status`), then `scripts/sbx create hello` + `scripts/sbx ls` showing `STATE: running` in ~1-2 seconds (`SANDBOX.md`).
   - Probe inside the guest microVM:
     ```bash
     scripts/sbx exec hello -- sh -c 'uname -srm; . /etc/os-release; echo "$PRETTY_NAME"; nproc; free -m | head -2; df -h / | tail -1; id; hostname'
     ```
     Walk through what the output proves (flat bullet list — NO markdown tables!):
     - **Own kernel**: `Linux 6.1.155+ x86_64` inside a dedicated Firecracker microVM, isolated from the host kernel.
     - **Guest OS & user**: `Ubuntu 26.04.1 LTS`, hostname `space-sandbox`, running as unprivileged `uid=2000(user)` (`/home/user`), not `root`.
     - **Default shape**: 2 vCPUs, ~985 MiB RAM, and a 438 MiB copy-on-write root filesystem (~102 MiB free) cloned from `seed:latest`.
     - Note why `sh -c` is explicit: SPACE takes an `argv` array, not an implicit shell string, so shell operators/pipes only happen when you ask for a shell.
   - Show separate `stdout` / `stderr` demuxing and exit-code propagation:
     ```bash
     scripts/sbx exec hello -- sh -c 'echo to-stdout; echo to-stderr >&2; exit 3'; echo "exit=$?"
     ```
   - Show live process inspection and termination (`scripts/sbx ps` and `scripts/sbx kill`):
     - Commands default to a `30s` server-side deadline in `scripts/sbx exec` (exceeding `--timeout` stops the command with exit code `124`).
     - Run `scripts/sbx exec --timeout 600s hello -- sleep 300 &`, inspect with `scripts/sbx ps hello` (`proc_...`, guest `PID`, `sleep 300`), kill it with `scripts/sbx kill hello <proc_id>`, and observe exit code `137`.

4. ## 🔒 Default-Deny Egress, Live Stats, and the Web UI 🔒
   - Test outbound network access from inside the sandbox:
     ```bash
     scripts/sbx exec hello -- curl -sS --max-time 5 https://example.com; echo "exit=$?"
     ```
     Show `curl: (28) Resolving timed out after 5001 milliseconds` (`exit=28`).
   - Inspect the effective policy via `scripts/sbx policy hello` (`default_action: "deny"`, empty `allow`/`deny` rules). Link SPACE's public [egress profiles guide](https://github.com/perplexityai/SPACE/blob/main/docs/egress-profiles.md) and tease Part #5 where we'll inspect `space-netgtw-svc` inside the worker's network namespace.
   - Inspect live cgroup and network telemetry via `scripts/sbx stats hello` (`cpu_max`, `memory_max`, `memory_current`, `pids_max`, `pids_current`, `cpu_usage_usec`, `net_gateway_reachable`, `tcp_denied_connections`, `bytes_forwarded`).
   - Show the Web UI (`http://127.0.0.1:3000` -> **Sandboxes** list and **Sandbox detail** page with lifecycle buttons, policy viewer, one-shot **Command** box, and interactive **Terminal** shell inside the VM), using `images/ui-sandboxes.png` and `images/ui-sandbox.png` copied from `space-on-kind/docs/images/`. Transition sentence leading into the lifecycle buttons visible right at the top of that detail page (`pause`, `suspend`, `stop`, `kill`, `delete`).

5. ## ⏸️ Three Ways to Park a Sandbox: Pause, Suspend, and Stop ⏸️
   - Lay out all three non-destructive dormant states, their exact paired inverse actions, and how polymorphic `:wake` fits in (prose + flat bullets + `images/diagram-lifecycle-states.png`, NO markdown table!):
     - **Pause <-> Resume** (`:pause` / `:resume`): freezes Firecracker's vCPUs in place. The microVM stays resident in worker RAM holding its placement and memory — frees zero node capacity, unfreezes almost instantly, preserves both RAM and disk (`boot_id` unchanged).
     - **Suspend <-> Restore** (`:suspend` / `:restore`): captures the entire live VM (guest RAM, CPU/device registers, and incremental writable rootfs diff) to object storage and tears the microVM off the worker node, freeing compute completely. Restoring rehydrates the exact running VM (`boot_id`, processes, and disk unchanged), even on a different worker node.
     - **Stop <-> Start** (`:stop` / `:start`, plus `:kill` for an immediate ungraceful stop without a guest flush): flushes the guest and shuts down the Firecracker VM *without* saving memory, while keeping its writable filesystem (`keep_filesystem: true`). Starting boots a fresh kernel over that preserved disk — disk files survive, while RAM state is wiped and `/proc/sys/kernel/random/boot_id` changes.
     - **Polymorphic `:wake`**: why did the M1 baseline include `:pause`, `:suspend`, and `:wake` instead of `:start`, `:resume`, and `:restore`? Because `:wake` is SPACE's state-agnostic "bring it back to `running`" verb — it automatically dispatches `start` if `stopped`, `resume` if `paused`, or `restore` if `suspended` (`path_contract.rs`).
   - Call out the `:resume` vs. `:restore`/`:wake` gotcha (`SANDBOX.md`): never call `:resume` on a `suspended` sandbox — the API doesn't reject it, so it falls through a slow ~84s recovery path with zero output instead of `:restore` / `:wake`'s ~2.4s snapshot restore. Show how `scripts/sbx` guards against this.
   - Hands-on proof comparing **Suspend -> Restore/Wake** vs. **Stop -> Start**:
     1. Write `/home/user/marker` and print `/proc/sys/kernel/random/boot_id`.
     2. `suspend` -> verify `exec` is refused while dormant -> `restore` (or `wake`) -> print `/home/user/marker` and `boot_id`: **identical `boot_id`** (~2.4s), proving the exact running kernel was hibernated and resumed.
     3. `stop` -> `start` (or `wake`) -> print `/home/user/marker` and `boot_id`: `/home/user/marker` is **still there on disk**, while **`boot_id` is brand new**, proving `stop`/`start` kept the rootfs delta and cold-booted a fresh VM.
   - Cover **idle auto-lifecycle**: by default every sandbox gets `idle_timeout: "21600s"` (6 hours) and `idle_action: "suspend"`, enforced by the worker node's `sandbox-manager` checking deadlines every 5 seconds. Demonstrate overriding at creation time (`scripts/sbx create lazy --idle-timeout 15m`, inspect with `jq`, then `scripts/sbx rm lazy`).

6. ## 🗄️ Where Does a Suspended MicroVM Go? 🗄️
   - Demystify local snapshot storage: there's no AWS account involved. On KinD, SPACE's `space-object-store` chart runs [Versity S3 Gateway](https://github.com/versity/versitygw) (`versitygw`) on port `8333` (forwarded through `tunnel.sh`), speaking real SigV4 S3 so SPACE's Rust object-store client runs unmodified against two buckets: `snapshots` and `templates`.
   - Explain the immutable S3 key layout (`SANDBOX.md`):
     ```text
     snapshots/suspend_snapshots/<shard>/<sandbox-uuid>/<snapshot-uuidv7>/
     ```
     - `<shard>` is 2 hex characters derived from the sandbox ID (spreads S3 prefix load in cloud deployments; plain directory on KinD).
     - `<sandbox-uuid>` strips the `sbx_` prefix, and `<snapshot-uuidv7>` is minted fresh on every suspend so new suspends never overwrite prior snapshots.
   - Detail the 4 zstd-compressed files inside each snapshot directory (flat bullet list, NO markdown table!):
     - `memfile` (~29.4 MiB compressed for a lightly touched 1 GiB VM): guest physical memory.
     - `binfile` (~2.5 KiB): Firecracker VMM device and vCPU register state.
     - `rootfs.btrfs-send` (~92.4 KiB): incremental `btrfs send` stream holding *only* blocks modified since the `seed` template subvolume.
     - `metadata.json` (~810 Bytes): Firecracker version (`1.15.1`), template (`seed`), `size_bytes`, `rootfs_size_bytes`, and `created_at`.
   - Walk through inspecting the bucket from the Mac with `aws --endpoint-url http://127.0.0.1:8333` (`localadmin` / `localadmin-dev-secret`, region `us-east-1`) and piping `metadata.json` through `zstd -dc | jq`.
   - Peek at the plain backing files inside the gateway pod (`kubectl` flags `-n`, `--kubeconfig`, and `--context` LAST before `--` per house convention!):
     ```bash
     kubectl exec deploy/space-object-store -n space --kubeconfig ~/.kube/space-on-kind.yaml --context kind-space-local -- \
       ls -la /data/snapshots/suspend_snapshots/<shard>/<sandbox-uuid>/<snapshot-uuidv7>
     ```
     Remind readers: look, don't touch — PostgreSQL still points at those objects for the next `restore`/`wake`, and clean up at the end with `scripts/sbx rm hello`.
   - Diagram: `images/diagram-suspend-snapshot.png` showing a running Firecracker microVM splitting on `suspend` into the 4 zstd artifacts (`memfile`, `binfile`, `rootfs.btrfs-send`, `metadata.json`) in Versity S3 Gateway (`:8333`), freeing the worker node, and rehydrating on `restore`/`wake` with the same `boot_id`.

7. ## ⏭️ What's Next ⏭️
   - 5 concise bullets teasing upcoming installments:
     - **Safe SPACE #3 — Building Custom Templates**: moving beyond `seed` on `builder` nodes with custom packages, startup commands, and immutable template releases.
     - **Worker Node & Running Sandbox Internals (#4-#5)**: `docker exec`-ing onto a KinD worker to inspect its 9 node daemons, btrfs subvolumes, containerd shim, Firecracker chroot jail, `spaced` over vsock, and `space-netgtw-svc`.
     - **Control Plane, State, Placement & Warm Pools (#6-#9)**: how PostgreSQL desired state, leader-elected controllers, placement, and pre-booted `pool-role=warm` microVMs work together.
     - **Create & Wake/Restore Play-by-Plays (#10-#11)**: tracing `POST /v1/sandboxes` and same-node vs. cross-node `:wake` / `:restore` across every service hop.
     - **Stateful Node Drain & Blue-Green Node Group Rollouts (#12-#13)**: evacuating live sandboxes and rolling worker capacity without dropping agent sessions.

8. ## 🏠 Take Home Points 🏠
   - Raw SPACE `/v1` calls separate async idempotent control-plane operations (`:8080`) from session-scoped base64 SSE output streams (`:8090`) across M1-supported and incubating OpenAPI tiers — great for SDKs and agent runtimes, tedious by hand, and wrapped cleanly by `scripts/sbx`.
   - Every SPACE sandbox boots its own Firecracker microVM (`Linux 6.1.155+`, unprivileged `uid=2000`, copy-on-write rootfs) in ~1-2 seconds with outbound network egress denied by default.
   - SPACE gives you three non-destructive ways to park a sandbox: `pause`/`resume` freezes vCPUs in node RAM, `suspend`/`restore` snapshots RAM + registers + incremental `btrfs send` diffs to S3 and frees the node (preserving `boot_id`), and `stop`/`start` drops RAM while keeping the writable rootfs (cold-booting a fresh `boot_id`).
   - `:wake` is the state-agnostic umbrella action that dispatches `start`, `resume`, or `restore` based on the sandbox's current state — never call `:resume` on a `suspended` sandbox.
   - On KinD, Versity S3 Gateway (`:8333`) stores real SigV4 S3 snapshots as four plain zstd files on disk (`memfile`, `binfile`, `rootfs.btrfs-send`, `metadata.json`), letting you inspect every byte of a hibernated microVM from your Mac.

9. Book plug (default AI book: `Design Multi-Agent AI Systems Using MCP and A2A`) + Dutch closing greeting: `🇳🇱 Tot ziens, vrienden! 🇳🇱`

Tone & safety rules:
- Use contractions throughout prose ("don't", "can't", "isn't", "it's", "doesn't"). Never use the words "honest" or "honestly".
- Never use markdown tables anywhere in the post (Medium breaks them). Render API tiers, guest-environment facts, lifecycle comparisons, and snapshot file breakdowns as clean flat bullet lists or code blocks.
- Sweep H2/H3 headings for `--` and wrap any CLI flags, commands, or script paths in backticks so Medium doesn't turn `--` into an em-dash.
- Keep `kubectl` targeting flags (`-n`, `--kubeconfig`, `--context`) last (and right before `--` on `kubectl exec`).
- Public-only check: strictly stick to public `perplexityai/SPACE`, `space.docs.perplexity.ai`, and `the-gigi/space-on-kind` (`SANDBOX.md` + `scripts/sbx`). Use `<space-host>` and `/Users/you/...` in every snippet and output block.

Images to include / generate when drafting:
- `hero.png` (generate): Vibrant, playful cartoon illustration on a light background: an engineer at a MacBook typing a one-line `sbx` command that pops open a glowing transparent cube labeled `sbx_hello` (containing a tiny Linux penguin, terminal window, and padlock on an outbound network pipe), while next to it a tangled scroll of `curl` headers goes into a recycling bin and a hibernated cube zips into a neat `zstd` parcel sliding onto an S3 shelf.
- `ui-sandboxes.png` (copy from `~/git/space-on-kind/docs/images/ui-sandboxes.png`): Real SPACE Web UI screenshot showing two running sandboxes with runtime, state, node, and age.
- `ui-sandbox.png` (copy from `~/git/space-on-kind/docs/images/ui-sandbox.png`): Real SPACE Web UI sandbox detail screenshot showing lifecycle buttons (`pause`, `suspend`, `stop`, `kill`, `delete`), command output, and interactive terminal session.
- `diagram-lifecycle-states.png` (generate): Clean xkcd-style hand-drawn state diagram on a light background showing `running` with its three reversible dormant loops — `pause` <-> `resume` ("vCPUs frozen, stays in node RAM, same `boot_id`"), `suspend` <-> `restore` ("RAM + btrfs diff -> S3 `:8333`, node freed, same `boot_id`"), and `stop` (or `kill`) <-> `start` ("VM off, RAM dropped, rootfs kept, new `boot_id`") — plus a dashed `:wake` umbrella arrow ("dispatches `start` | `resume` | `restore`") and `rm` -> `deleted`.
- `diagram-suspend-snapshot.png` (generate): Clean xkcd-style hand-drawn diagram on a light background showing a live Firecracker microVM splitting on `suspend` into four zstd-compressed artifacts inside `s3://snapshots/suspend_snapshots/<shard>/<sbx>/<snap>/` (`memfile` 29.4 MiB, `binfile` 2.5 KiB, `rootfs.btrfs-send` 92.4 KiB, `metadata.json` 810 B) on Versity S3 Gateway (`:8333`).
