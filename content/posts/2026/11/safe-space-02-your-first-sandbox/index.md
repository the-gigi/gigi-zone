+++
title = 'Safe SPACE #2 - Your First Sandbox'
date = 2026-11-29T18:00:00-08:00
categories = ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]
+++

At the end of Part #1 we had a full SPACE-on-KinD cluster humming on a Linux KVM host, tunnelled cleanly back to a Mac, and zero sandboxes running 👾. Today  we'll map out SPACE's APIs, see why raw `curl` takes five requests just to run a simple shell command, and show a tiny CLI handle the plumbing so we can focus on the fun parts 🛠️. We'll boot an isolated [Firecracker](https://firecracker-microvm.github.io/) microVM from the `seed` template, watch default-deny egress stop outbound traffic cold 🔒, test different ways to park and revive a sandbox, and take a quick peek at snapshots of a suspended VM 🔬.

**"Talk is cheap. Show me the code."** ~ Linus Torvalds

<!--more-->

![](images/hero.png)

This is Part #2 of the **Safe SPACE** series, where we explore [SPACE](https://github.com/perplexityai/SPACE) (**Sandboxed Platform for Agentic Code Execution**) — Perplexity's open-source platform that runs every agent sandbox inside its own [Firecracker](https://firecracker-microvm.github.io/) microVM. All commands below run on a Mac against the [space-on-kind](https://github.com/the-gigi/space-on-kind) lab we stood up in Part #1.

Everything below was run with space-on-kind [`space-725115a`](https://github.com/the-gigi/space-on-kind/tree/space-725115a) on SPACE commit [`725115a`](https://github.com/perplexityai/SPACE/commit/725115aded7f95252f5f9898c993f31ff65a0af5). To follow along with the same versions, check out that tag (`git checkout space-725115a`) and rerun `scripts/install.sh --space-host <space-host> --update`.

Installments:

1. [Safe SPACE #1 - Agents in a Box](https://the-gigi.github.io/gigi-zone/posts/2026/11/safe-space-01-agents-in-a-box/)
2. Safe SPACE #2 - Your First Sandbox (this post)

## 🧭 The SPACE APIs 🧭

Before we boot anything, let's orient ourselves on SPACE's HTTP surfaces. SPACE's [API reference](https://github.com/perplexityai/SPACE/blob/725115aded7f95252f5f9898c993f31ff65a0af5/docs/api/index.md) and [E2B Compatibility Wrapper docs](https://github.com/perplexityai/SPACE/blob/725115aded7f95252f5f9898c993f31ff65a0af5/docs/ecw.md) describe three separate API surfaces.

### Native `/v1` API

The native `/v1` surface — split across the control plane (`:8080`) and the streaming data plane (`:8090`) — is SPACE's primary REST and SSE/WebSocket contract. Every operation carries a custom OpenAPI vendor extension `x-space-m1-status` (`incubating` isn't a built-in OpenAPI keyword; OpenAPI only standardizes `deprecated: true`, so SPACE uses an `x-*` extension) to divide the API into three stability tiers. 

The frozen **M1** (Milestone 1) SDK baseline (`m1-supported`, served at `/openapi-m1.json`) locks down 14 core operations: `create`, `list`, `get`, `delete`, `:pause`, `:suspend`, `:wake`, commands, processes, operation polling, and SSE event streams. SDK authors can build against a stable contract without worrying about churn. 


Alongside it, the `incubating` tier (`/openapi.json`) is live and enabled by default for every API key, adding explicit lifecycle verbs like `:stop`, `:start`, `:resume`, `:restore`, and `:kill`, plus `/stats`, `/network-policy`, `/templates`, and file endpoints. 


Finally, `incubating-hidden` (`/openapi-full.json`) covers deeper capabilities like `:checkpoint`, `:rollback`, and `/snapshots`, which stay gated off unless an organization is explicitly enabled.

### Admin API (`/admin/api/v1`)

The admin API is served on `/admin/api/v1:8080`. It  exposes cross-organization operator routes used by the Web UI (`:3000`) and cluster administrators, such as node inventory, node drain controls, and administrative overrides like `:force-stop`. Regular tenant integrations don't call these routes. They exist for operating the platform itself.

### E2B Compatibility Wrapper (ECW)

The ECW is a separate compatibility surface for existing [E2B](https://e2b.dev/) SDK callers (`e2b==2.21.1`). Under the hood, E2B `pause` and `resume` translate to SPACE `suspend` and `restore`, while `sandbox.kill()` maps to `delete`. The wrapper doesn't expose resident-memory `pause`/`resume` or `stop`/`start`. If you're migrating an existing E2B integration onto SPACE, start with the ECW, whereas new integrations should target native `/v1` directly.

### Why raw `curl` gets old fast

SPACE's native API is clean and idiomatic, but it's designed for SDKs and agent runtimes, not interactive terminal use. Let's walk through creating a sandbox and running a single command the raw way — starting from port-forwarding so nothing happens behind a curtain.

**Step 0 — Forward SPACE's ports to `127.0.0.1`:**

On the Linux KVM host (`<space-host>`), KinD's `infra` node maps `127.0.0.1:8080` (`space-api-entry` NodePort) and `127.0.0.1:8090` (`space-data-plane-entry` NodePort) onto loopback, while Tilt holds loopback port-forwards for `:3000` (Web UI) and `:8333` (Versity S3 Gateway). If you're logged into the Linux host directly, those ports already answer on `127.0.0.1`.

From your Mac, nothing is listening on `127.0.0.1` until you forward those ports over SSH. From your `space-on-kind` checkout, start the background SSH tunnel (it's idempotent, so rerunning it when the tunnel is already up is a no-op) and verify all six endpoints answer:

```bash
cd ~/git/space-on-kind
scripts/tunnel.sh <space-host>
scripts/tunnel.sh <space-host> --status
```

With the tunnel up, `--status` probes every forwarded local port and reports green across the board:

```text
[tunnel] tunnel to <space-host> is up; checking endpoints:
[tunnel]   ok    API             http://127.0.0.1:8080/healthz
[tunnel]   ok    Data-plane      http://127.0.0.1:8090/healthz
[tunnel]   ok    UI              http://127.0.0.1:3000/login
[tunnel]   ok    Object-storage  http://127.0.0.1:8333/healthz
[tunnel]   ok    Tilt-UI         http://127.0.0.1:10350/
[tunnel]   ok    KinD-API        kubectl --kubeconfig /Users/you/.kube/space-on-kind.yaml
[tunnel] all endpoints answer
```

Under the hood, `scripts/tunnel.sh` opens a background multiplexed SSH session (`ssh -f -N -M`) with `-L 127.0.0.1:<port>:127.0.0.1:<port>` for `8080`, `8090`, `3000`, `8333`, `10350`, plus KinD's API server port (and writes `~/.kube/space-on-kind.yaml`). If you're talking directly to a Kubernetes cluster without KinD's host port mappings, you can forward the control plane and data plane yourself in two background jobs or separate terminals:

```bash
kubectl port-forward svc/space-api 8080:8080 -n space --context <context>
kubectl port-forward svc/space-data-plane 8090:8090 -n space --context <context>
```

**Step 1 — Log in** and mint a bearer token (`:8080`)

```bash
export SPACE_API_URL=http://127.0.0.1:8080
export SPACE_DATA_PLANE_URL=http://127.0.0.1:8090
export SPACE_API_TOKEN="$(jq -nc '{email: "root@local", password: "password"}' | \
  curl -s -H 'Content-Type: application/json' --data-binary @- \
  "$SPACE_API_URL/auth/v1/sessions" | jq -r .token)"
```

**Step 2 — Create + poll + inspect** (`:8080`)

The `POST /v1/sandboxes` endpoint doesn't hand you a ready sandbox. It returns `{operation_id, sandbox_id}`. You have to poll `GET /v1/operations/$OP` until `.state == "succeeded"`, then `GET /v1/sandboxes/$SBX` to inspect the result. Every mutating request also requires a unique `Idempotency-Key` header so retries are safe.

```bash
created=$(jq -nc '{template: "seed:latest", runtime: "fc", name: "hello-rest"}' | \
  curl -s \
    -H "Authorization: Bearer $SPACE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -H "Idempotency-Key: create-$(uuidgen)" \
    --data-binary @- "$SPACE_API_URL/v1/sandboxes")
SBX=$(echo "$created" | jq -r .sandbox_id)
OP=$(echo "$created" | jq -r .operation_id)

curl -s -H "Authorization: Bearer $SPACE_API_TOKEN" \
  "$SPACE_API_URL/v1/operations/$OP" | jq '{kind, state}'

curl -s -H "Authorization: Bearer $SPACE_API_TOKEN" \
  "$SPACE_API_URL/v1/sandboxes/$SBX" | jq '{id, name, state, template, idle_timeout, idle_action}'
```

Once `create_sandbox` finishes, those two `GET` calls hand back the completed operation and our newly running microVM:

```text
{
  "kind": "create_sandbox",
  "state": "succeeded"
}
{
  "id": "sbx_01a1deeb-8b47-71a2-9fd1-e69358f67b4c",
  "name": "hello-rest",
  "state": "running",
  "template": "seed",
  "idle_timeout": "21600s",
  "idle_action": "suspend"
}
```

**Step 3 — Create a command session, stream SSE, decode base64** (`:8080` + `:8090`): 

The `POST /v1/sandboxes/$SBX/commands` call doesn't execute the command yet. It creates a command session and returns `session_id`, `attach.events_url`, and a **session-scoped** `attach.token` (separate from your API token). You then connect to the data plane (`:8090`) with that session token to actually start the process, and what comes back is a raw SSE stream of events: `attached`, `process_started`, base64-encoded `stdout`/`stderr` chunks, `process_exited`, and `closed`.

```bash
cmd=$(jq -nc '{command: ["uname", "-srm"], timeout: "30s"}' | \
  curl -s \
    -H "Authorization: Bearer $SPACE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -H "Idempotency-Key: cmd-$(uuidgen)" \
    --data-binary @- "$SPACE_API_URL/v1/sandboxes/$SBX/commands")

curl -sN \
  -H "Authorization: Bearer $(echo "$cmd" | jq -r .attach.token)" \
  -H 'Accept: text/event-stream' \
  "$SPACE_DATA_PLANE_URL$(echo "$cmd" | jq -r .attach.events_url)" > events.sse

cat events.sse
```

Here's the raw SSE wire transcript that comes back from the data plane on `:8090`:

```text
event: attached
data: {"type":"attached","session_id":"proc_01a1deec-0343-7796-806c-17da52ec1ad1","route_generation":2,"current_node_id":"2d4303a9-4fcd-5bac-854b-23847b0df036"}

event: process_started
data: {"type":"process_started","process_id":"proc_01a1deec-0343-7796-806c-17da52ec1ad1","pid":293}

event: stdout
data: {"type":"stdout","seq":1,"data_base64":"TGludXggNi4xLjE1NSsgeDg2XzY0Cg=="}
id: 4503599627632640

event: process_exited
data: {"type":"process_exited","process_id":"proc_01a1deec-0343-7796-806c-17da52ec1ad1","exit_code":0,"status":"exited"}

event: closed
data: {"type":"closed","reason":"backend_closed"}
```

The base64 chunk `TGludXggNi4xLjE1NSsgeDg2XzY0Cg==` decodes to `Linux 6.1.155+ x86_64`. To decode the whole transcript and check the exit code:

```bash
sed -n 's/^data: //p' events.sse | \
  jq -rj 'if .type == "stdout" or .type == "stderr"
           then (.data_base64 | @base64d)
           elif .type == "process_exited"
           then "[exit_code=\(.exit_code)]\n"
           else empty end'
```

Out comes the plain kernel banner and the guest process's exit code:

```text
Linux 6.1.155+ x86_64
[exit_code=0]
```

That's five requests, two ports, a base64 decoding pipeline, and an `Idempotency-Key` header you have to set on every mutation — just to print `uname -srm`. SPACE also ships a zero-dependency [`examples/first_sandbox.py`](https://github.com/perplexityai/SPACE/blob/725115aded7f95252f5f9898c993f31ff65a0af5/examples/first_sandbox.py) (plus a one-request `Accept: text/event-stream` command shortcut), which is handy as a reference script. For poking around interactively, though, typing all of that by hand gets old fast.

That's why I wrote [`scripts/sbx`](https://github.com/the-gigi/space-on-kind/blob/space-725115a/scripts/sbx) — a ~310-line bash CLI in `space-on-kind` designed to make working with sandboxes in the terminal fun again. 

Let's clean up the `hello-rest` sandbox and the scratch SSE file:

```bash
> rm -f events.sse
> scripts/sbx rm hello-rest

deleted sbx_01a1deeb-8b47-71a2-9fd1-e69358f67b4c
```

Then, we can run the exact same workflow in two simple lines:

```bash
> scripts/sbx create hello
> scripts/sbx exec hello -- uname -srm

creating sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c...
sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c
Linux 6.1.155+ x86_64
```

One to two seconds from submission to `running`, and `uname -srm` prints right back to your terminal. Behind the scenes, `scripts/sbx` handles: cached login (token stored in `~/.space-on-kind/api-token` at mode `0600`) with automatic 401 re-login, `Idempotency-Key` generation on every mutation, `wait_op` polling that retries for up to 180 seconds, sandbox name or ID-prefix resolution (`sbx_01a1...` and `01a1...` and `hello` all work), preflight state checks before `exec`/`resume` (so it tells you why a command can't run instead of silently hanging), and live `O`/`E`/`X` SSE demuxing that keeps `stdout` and `stderr` separate and propagates the guest process exit code back to your shell.

Note that SPACE has several internal APIs too, that we will cover later in the series.

## 🚀 Probing Your First Sandbox 🚀

Let's check `hello` in the sandbox list (if you skipped the block above, run `scripts/sbx create hello` first):

```bash
> scripts/sbx ls

ID                                        NAME   STATE    CREATED
sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c  hello  running  2026-11-15T11:12:45Z
```

Now let's probe inside the guest microVM:

```bash
> scripts/sbx sh hello 'uname -srm; . /etc/os-release; echo "$PRETTY_NAME"; nproc; free -m | head -2; df -h / | tail -1; id; hostname'

Linux 6.1.155+ x86_64
Ubuntu 26.04.1 LTS
2
               total        used        free      shared  buff/cache   available
Mem:             985         118         922           0          39         867
/dev/root       438M  322M  102M  76% /
uid=2000(user) gid=2000(user) groups=2000(user)
space-sandbox
```

What that output shows:

- **Own kernel**: `Linux 6.1.155+ x86_64` running inside a dedicated Firecracker microVM, fully isolated from the host kernel.
- **Guest OS and user**: `Ubuntu 26.04.1 LTS`, hostname `space-sandbox`, running as unprivileged `uid=2000(user)` — not root, not a container root mapped to a real UID, an actual unprivileged user at `/home/user`.
- **Default shape**: 2 vCPUs, ~985 MiB RAM, and a 438 MiB copy-on-write root filesystem cloned from `seed:latest` with ~102 MiB still free.
- **`exec` versus `sh`**: SPACE's command API takes an `argv` array, not a shell string, and `scripts/sbx exec` passes your words through as that array, the way `docker exec` and `kubectl exec` do. `scripts/sbx exec hello -- uname -srm` sends `["uname", "-srm"]` straight to the guest, no shell involved. Pipes, `;` and variable expansion need a shell, and `scripts/sbx sh` is syntactic sugar for that: `scripts/sbx sh hello '<script>'` is `scripts/sbx exec hello -- sh -c '<script>'`. The script travels as one argument, so nothing gets quoted twice, and its variables expand inside the sandbox, not on your Mac. Extra words after the script become `$1`, `$2`, and so on.

Stdout and stderr stay separate, and exit codes propagate faithfully:

```bash
> scripts/sbx sh hello 'echo to-stdout; echo to-stderr >&2; exit 3'; echo "exit=$?"
 
to-stderr
to-stdout
exit=3
```

The interleaving order of `to-stdout` and `to-stderr` isn't guaranteed when both go to the terminal — they come through separate SSE event types that `scripts/sbx` decodes independently.

You can also inspect and kill running processes. By default `scripts/sbx exec` applies a 30-second server-side deadline; pass `--timeout` to extend it:

```bash
> scripts/sbx exec --timeout 600s hello -- sleep 300 &
[1] 53178

> sleep 3
> scripts/sbx ps hello

PROCESS                                    PID  COMMAND
proc_01a1dee9-f59b-75ed-b528-cea184971a5a  310  sleep 300
```

There's `sleep 300` running inside the guest as PID 310 under session ID `proc_01a1dee9-...`. Let's kill that session from the outside and check how our local backgrounded `exec` job exits:

```bash
> scripts/sbx kill hello proc_01a1dee9-f59b-75ed-b528-cea184971a5a
> wait $!; echo "exit=$?"

killed proc_01a1dee9-f59b-75ed-b528-cea184971a5a
exit=137
```

A command killed via `scripts/sbx kill` exits with 137. A command that hits its `--timeout` deadline exits with 124.

## 🔒 Default-Deny Egress, Live Stats, and the Web UI 🔒

The sandbox has no outbound network access by default:

```bash
> scripts/sbx exec hello -- curl -sS --max-time 5 https://example.com; echo "exit=$?"

curl: (28) Resolving timed out after 5001 milliseconds
exit=28
```

Let's check out the effective egress policy:

```bash
> scripts/sbx policy hello

{
  "version": "v1",
  "egress": {
    "default_action": "deny",
    "allow": [],
    "deny": []
  }
}
```

`default_action: "deny"` with empty `allow` and `deny` lists — no rules, no egress. SPACE's [egress profiles guide](https://github.com/perplexityai/SPACE/blob/725115aded7f95252f5f9898c993f31ff65a0af5/docs/egress-profiles.md) covers how to open specific destinations. Don't worry. I won't leave you hanging. You just have to be patient. We'll go deeper on the network gateway daemon (`space-netgtw-svc`) in Part #5 when we look at the worker node's network namespace from the inside.

Live cgroup and network telemetry are available via the stats command (no need to exec into the sandbox):

```bash
> scripts/sbx stats hello

{
  "sandbox_id": "sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c",
  "cpu_max": "200000 100000",
  "memory_max": 8724152320,
  "memory_current": 6107136,
  "pids_max": 256,
  "pids_current": 12,
  "cpu_usage_usec": 132627,
  "network_tx_bytes": 0,
  "network_rx_bytes": 0,
  "net_gateway_reachable": true,
  "tcp_active_connections": 0,
  "tcp_total_connections": 0,
  "tcp_denied_connections": 0,
  "udp_active_mappings": 0,
  "bytes_forwarded": 0
}
```

`cpu_max` is a cgroup v2 `cpu.max` value (quota/period), and `memory_max`, `pids_max`, `cpu_usage_usec` come from cgroup counters on the worker node. `net_gateway_reachable`, `tcp_denied_connections`, and `bytes_forwarded` come from `space-netgtw-svc`, the per-sandbox network gateway daemon.

The Web UI at `http://127.0.0.1:3000` gives you a visual take on the same data. The **Sandboxes** list shows every sandbox with its runtime, state, node, and age:

![](images/ui-sandboxes.png)

Click a sandbox to open its detail page. Right under **Controls** you can see the full lifecycle bar — `Start`, `Wake`, `Pause`, `Resume`, `Suspend`, `Restore`, `Stop`, `Kill`, and `Delete` (with `Pause`, `Suspend`, `Stop`, `Kill`, and `Delete` active while running, and the wake-up verbs greyed out until the sandbox is dormant) — followed by the effective network policy, a one-shot **Command** box, and an interactive **Terminal** shell running directly inside the VM:

![](images/ui-sandbox.png)

Those lifecycle buttons are exactly what we're about to explore in the terminal.

## ⏸️ Three Ways to Park a Sandbox: Pause, Suspend, and Stop ⏸️

SPACE gives you three distinct non-destructive dormant states. This means you can't send commands to the sandbox until you revive it. The idea is that if you don't need to interact with your sandbox right now it's best to save some resources. The different states trade off speed vs. resource reclamation:

- **`pause` / `resume`**: freezes Firecracker's vCPUs in place. The microVM stays resident in worker RAM with its placement locked — frees zero node capacity, unfreezes almost instantly (sub-second), and preserves both RAM and disk. The `boot_id` is unchanged when you `resume`.
- **`suspend` / `restore`**: captures the entire live VM — guest RAM, CPU and device registers, and an incremental writable rootfs diff — to object storage, then tears the microVM off the worker node, freeing its CPU and memory completely. Restoring rehydrates the exact running VM (~2.4 s in this lab). The `boot_id` is unchanged, processes that were running survive the round-trip, and disk files are exactly where they were.
- **`stop` / `start`** (and `:kill` for an immediate ungraceful stop without a guest flush): shuts down the Firecracker VM *without* saving memory, while keeping its writable filesystem. Starting boots a fresh kernel over that preserved disk — disk files survive, RAM state is gone, and `/proc/sys/kernel/random/boot_id` gets a fresh UUID.

![](images/diagram-lifecycle-states.png)

**One verb to bring it back, almost**: `:wake` is SPACE's "bring it back to `running`" verb for the two reversible parks: it resumes a `paused` sandbox and restores a `suspended` one, so an agent runtime doesn't need to track which of the two it's in. It doesn't cover `stopped`, though. On a stopped sandbox the operation fails with `sandbox cannot be woken while lifecycle is stopped`, and you need `:start`. `scripts/sbx wake` checks first and points you there.

### The `resume` vs. `restore` gotcha

Here's a subtle footgun if you drive the API directly: SPACE doesn't reject `:resume` on a `suspended` sandbox — it falls through a slow ~84-second recovery path with nothing on screen, whereas `:restore` or `:wake` brings it back in ~2.4 seconds. `scripts/sbx` saves you from stepping on that rake with a preflight state check. Let's suspend `hello` and deliberately call `resume` on it:

```bash
> scripts/sbx suspend hello
> scripts/sbx resume hello

sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c: suspended
sbx: sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c is suspended, not paused; resume only unfreezes a paused sandbox. Wake it instead: scripts/sbx wake sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c
```

The first output line confirms `hello` is now parked in `suspended` (its VM snapshot is in object storage and the Firecracker process is gone). When we ask for `resume`, `scripts/sbx` spots the mismatch immediately, refuses to send the slow call, and hands us the exact `wake` command to run instead. Let's follow its advice:

```bash
> scripts/sbx wake hello

sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c: running
```

Roughly two and a half seconds later, `hello` is rehydrated from its snapshot and back in `running`, ready to take commands again.

### Hands-on proof: same `boot_id` after `suspend`/`wake`, new `boot_id` after `stop`/`start`

Linux generates a fresh random UUID in `/proc/sys/kernel/random/boot_id` every time a kernel boots, which makes it a great lie detector for whether a sandbox kept its live memory or rebooted from scratch. Pair that with a marker file in `/home/user/marker` and we can watch both RAM and disk across a full park-and-revive cycle.

**Path 1 — Suspend and wake:**

First, let's drop a `before-suspend` marker file onto the writable root filesystem and grab the running kernel's `boot_id`:

```bash
> scripts/sbx sh hello 'echo before-suspend > /home/user/marker; cat /proc/sys/kernel/random/boot_id'

0dc9b21a-2c99-4406-a32f-354c78c9f1f6
```

Keep an eye on `0dc9b21a-...` — that's the fingerprint of this live kernel instance. Now let's suspend `hello`:

```bash
> scripts/sbx suspend hello

sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c: suspended
```

Behind that one-line `suspended` status, SPACE froze Firecracker's vCPUs, streamed guest RAM, CPU/device registers, and the btrfs rootfs diff out to object storage, and tore the microVM off the worker node. If we try to run even a harmless `true` while it's parked, there's no running VM to talk to:

```bash
> scripts/sbx exec hello -- true

sbx: sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c is suspended; run: scripts/sbx wake sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c
```

`scripts/sbx` catches the dormant state up front and reminds us to wake the sandbox first. Let's wake `hello` back up and immediately read both the marker file and `boot_id`:

```bash
> scripts/sbx wake hello
> scripts/sbx sh hello 'cat /home/user/marker; cat /proc/sys/kernel/random/boot_id'

sbx_01a1dee8-dd68-7560-ba36-17888f99ba1c: running
before-suspend
0dc9b21a-2c99-4406-a32f-354c78c9f1f6
```

Look at those two lines: `before-suspend` is still on disk, and `boot_id` is `0dc9b21a-2c99-4406-a32f-354c78c9f1f6` — identical down to the last hex digit. `wake` didn't boot Linux; it loaded the saved memory and registers straight back into a fresh Firecracker process and picked up mid-stride. (`pause` + `resume` preserves the exact same `boot_id` too, since the microVM never even leaves worker RAM.)

**Path 2 — Stop and start:**

Now let's run the same test with `:stop` and `:start` from the `incubating` tier. We'll overwrite the marker file with `before-stop`, print the current `boot_id`, and power the sandbox down:

```bash
> scripts/sbx sh hello 'echo before-stop > /home/user/marker; cat /proc/sys/kernel/random/boot_id'
> scripts/sbx stop hello

ee71bb58-eae6-42d2-8bb0-8b8d44ecf0f6
sbx_01a2269b-db91-77ac-be81-0260821bf349: stopped
```

Right before shutting down, the kernel reported `ee71bb58-...`, and then `stop` terminated Firecracker without snapshotting RAM — keeping only the writable root filesystem. While `stopped`, commands can't run, and neither `resume` nor `wake` can revive it because there's no frozen VM or memory snapshot to restore:

```bash
> scripts/sbx exec hello -- true
> scripts/sbx resume hello

sbx: sbx_01a2269b-db91-77ac-be81-0260821bf349 is stopped; run: scripts/sbx start sbx_01a2269b-db91-77ac-be81-0260821bf349
sbx: sbx_01a2269b-db91-77ac-be81-0260821bf349 is stopped, not paused; resume only unfreezes a paused sandbox. Start it instead: scripts/sbx start sbx_01a2269b-db91-77ac-be81-0260821bf349
```

Both guardrails point us straight to `scripts/sbx start`, which boots a fresh kernel over our preserved root disk. Let's fire it up and see what survived:

```bash
> scripts/sbx start hello
> scripts/sbx sh hello 'cat /home/user/marker; cat /proc/sys/kernel/random/boot_id'

sbx_01a2269b-db91-77ac-be81-0260821bf349: running
before-stop
3882fd33-fc5c-4c0e-8d3a-acf3559d0846
```

`before-stop` is still sitting in `/home/user/marker` because the writable btrfs rootfs carried over intact, while `boot_id` rotated from `ee71bb58-...` to a brand-new `3882fd33-...` because `start` cold-booted a fresh Linux kernel with clean RAM. You feel that difference on the stopwatch too: `stop` took 2.3 s and `start` took ~11 s for a full cold boot, compared with ~2.4 s to `wake` a suspended sandbox.

### What happens to a command that's running

Park a sandbox while a command is streaming its output, and the three verbs behave very differently. I ran a loop that printed a line every second, with its event stream attached, and parked the sandbox under it:

![](images/diagram-running-command.png)

- **`pause` keeps the stream open.** Output pauses while the guest process sits frozen in RAM, then picks right back up on the same SSE connection as soon as you `resume` — nothing to reconnect.
- **`suspend` drops the stream, and the process survives.** The open SSE connection closes with `event: error` and `backend_stream_error` (`retryable: true`), while the guest process comes back with the same PID on `wake` because the VM's memory is restored. Reattach with the command's original stream token and `Last-Event-ID`, and output resumes at the next line with no gap and no repeats.
- **`stop` drops the stream and wipes the process.** You get the same `backend_stream_error` on the way down, and when `start` cold-boots a fresh VM with clean RAM, there's no running process left to reattach to.

Two consequences follow from that split. First, reattaching needs the stream token from when the command was created: the API has no way to issue a new one for an existing session. `scripts/sbx exec` doesn't keep it, so with the wrapper, a `suspend` ends `exec` with that error even though the process lives on. Second, `retryable: true` is accurate after a `suspend`, but not after a `stop`, where there's nothing left to retry against.

### Idle auto-lifecycle

By default every sandbox gets `idle_timeout: "21600s"` (6 hours) and `idle_action: "suspend"`, enforced by the worker node's `sandbox-manager`, which checks deadlines every 5 seconds. Let's spin up a throwaway `lazy` sandbox with a 15-minute idle timeout, inspect what the API stored, and clean it right up:

```bash
> scripts/sbx create lazy --idle-timeout 15m > /dev/null
> scripts/sbx get lazy | jq '{name, idle_timeout, idle_action}'
> scripts/sbx rm lazy

creating sbx_01a1deea-fbcd-753c-bad0-5670a89ee552...
{
  "name": "lazy",
  "idle_timeout": "900s",
  "idle_action": "suspend"
}
deleted sbx_01a1deea-fbcd-753c-bad0-5670a89ee552
```

SPACE normalized `15m` into `"900s"` alongside the default `"suspend"` idle action, and `rm` tore the test sandbox back down. If you walk away from a sandbox past its deadline, `sandbox-manager` suspends it automatically — and the next time you run `exec`, `scripts/sbx` tells you it's suspended and points you straight at `wake`.

## 🗄️ Where Does a Suspended MicroVM Go? 🗄️

There's no AWS account involved. On KinD, SPACE runs [Versity S3 Gateway](https://github.com/versity/versitygw) as a stand-in for S3, on port `8333`, and a suspend uploads the VM there as four compressed files: the guest's memory, its CPU and device state, the root filesystem's changes since the template, and a small metadata file. For an idle 1 GiB sandbox that's about 30 MiB. The node keeps a local copy too, so waking a sandbox on the same node doesn't download anything. A later installment opens the bucket up and takes the files apart.

![](images/diagram-suspend-snapshot.png)

## ⏭️ What's Next ⏭️

- **Safe SPACE #3 — Building Custom Templates**: moving beyond `seed` on `builder` nodes with custom packages, startup commands, and immutable template releases.
- **Worker Node & Running Sandbox Internals (#4–#5)**: `docker exec`-ing onto a KinD worker to inspect its 9 node daemons, btrfs subvolumes, containerd shim, Firecracker chroot jail, `spaced` over vsock, and `space-netgtw-svc`.
- **Control Plane, State, Placement & Warm Pools (#6–#9)**: how PostgreSQL desired state, leader-elected controllers, placement, and pre-booted `pool-role=warm` microVMs work together.
- **Create & Wake/Restore Play-by-Plays (#10–#11)**: tracing `POST /v1/sandboxes` and same-node vs. cross-node `:wake` / `:restore` across every service hop, including what a suspend snapshot looks like in the object store and on disk.
- **Stateful Node Drain & Blue-Green Node Group Rollouts (#12–#13)**: evacuating live sandboxes and rolling worker capacity without dropping agent sessions.

## 🏠 Take Home Points 🏠

- Raw SPACE `/v1` calls separate async idempotent control-plane operations (`:8080`) from session-scoped base64 SSE output streams (`:8090`) across M1-supported and incubating OpenAPI tiers — great for SDKs and agent runtimes, tedious by hand, and wrapped cleanly by `scripts/sbx`.
- Every SPACE sandbox boots its own Firecracker microVM (`Linux 6.1.155+`, unprivileged `uid=2000`, copy-on-write rootfs) in ~1–2 seconds with outbound network egress denied by default.
- SPACE gives you three non-destructive ways to park a sandbox: `pause`/`resume` freezes vCPUs in node RAM, `suspend`/`restore` snapshots RAM + registers + incremental `btrfs send` diffs to S3 and frees the node (preserving `boot_id`), and `stop`/`start` drops RAM while keeping the writable rootfs (cold-booting a fresh `boot_id`).
- `:wake` brings back a `paused` or `suspended` sandbox without you tracking which, but not a `stopped` one, which needs `:start`. And never call `:resume` on a `suspended` sandbox.
- Only `pause` keeps a running command's output stream connected. After `suspend` the process survives and you can reattach with its original stream token; after `stop` it's gone.

If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python (unrelated to SPACE or Perplexity):

📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)

