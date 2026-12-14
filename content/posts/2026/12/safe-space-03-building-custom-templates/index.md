+++
title = 'Safe SPACE #3 - Building Custom Templates'
date = 2026-12-06T18:00:00-08:00
categories = ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]
+++

In Part #2 we booted an isolated [Firecracker](https://firecracker-microvm.github.io/) microVM from `seed:latest` in under two seconds, ran our first commands, and found a pretty bare Linux environment 📦. Out of the box, `seed` gives you a 438 MiB root disk with ~102 MiB free, no `pip3`, `git`, or `jq`, and default-deny network egress that stops `apt-get` cold 🔒. That's a feature, not an oversight: an AI agent sandbox shouldn't burn thirty seconds and open outbound internet access installing toolchains on every cold boot. Today we'll build a template with the tools we need 🛠️, publish a second version, and roll back without rebuilding anything 🏗️.

**"Give me six hours to chop down a tree and I will spend the first four sharpening the axe."** ~ Attributed to Abraham Lincoln

<!--more-->

![](images/hero.png)

This is Part #3 of the **Safe SPACE** series, where we explore [SPACE](https://github.com/perplexityai/SPACE) (**Sandboxed Platform for Agentic Code Execution**) — Perplexity's open-source platform for running untrusted agent workloads inside hardware-isolated [Firecracker](https://firecracker-microvm.github.io/) microVMs.

Everything below was verified against SPACE commit [`725115a`](https://github.com/perplexityai/SPACE/commit/725115aded7f95252f5f9898c993f31ff65a0af5) using `space-on-kind` tag [`space-725115a`](https://github.com/the-gigi/space-on-kind/tree/space-725115a).

Installments:

1. [Safe SPACE #1 - Agents in a Box](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc)
2. [Safe SPACE #2 - Your First Sandbox](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2)
3. Safe SPACE #3 - Building Custom Templates (this post)

## 🔌 Connecting to the Lab 🔌

I'm running the commands from my Mac against the [space-on-kind](https://github.com/the-gigi/space-on-kind) lab from Part #1. Replace `<space-host>` with the SSH alias or `user@host` you use for your Linux machine.

```bash
> cd ~/git/space-on-kind
> scripts/tunnel.sh <space-host>
> scripts/tunnel.sh <space-host> --status
```

Running `tunnel.sh` starts the SSH tunnel or leaves it alone if it's already running. With `--status`, it checks the forwarded services. We'll use the API on port `8080` for the catalog and object storage on port `8333` to inspect the files.

We'll use `curl` to talk to the API. In Part #2, `scripts/sbx` logged us in as `root@local` and saved the session token in `~/.space-on-kind/api-token`. If you're starting here, run `scripts/sbx login` first. Then set these variables in the shell you'll use for the rest of the walkthrough:

```bash
export SPACE_API_URL=http://127.0.0.1:8080
SPACE_API_TOKEN=$(cat ~/.space-on-kind/api-token)
export SPACE_API_TOKEN
```

If you get HTTP 401, run `scripts/sbx login` again and reload the token into `SPACE_API_TOKEN`.

## 🧬 What Constitutes a SPACE Template? 🧬

A Docker image gives a container its userspace. The container shares the host's kernel. In our Firecracker lab, each sandbox boots its own kernel, and a template release supplies the root filesystem and the metadata SPACE needs to boot the guest. The guest sees its root disk as `/dev/vda`. How the worker stores that disk is a separate question.

Why was `seed` so tiny in Part #2 (`438M` total, `102M` free)? As SPACE's [seed template guide](https://github.com/perplexityai/SPACE/blob/725115aded7f95252f5f9898c993f31ff65a0af5/templates/firecracker/seed/README.md) explains, building `seed` starts from Canonical's GPG-verified Ubuntu 26.04 Minimal Cloud squashfs, strips out cloud bloat (`cloud-init`, `apparmor`, `unattended-upgrades`), installs just six base packages (`openssh-server`, `sudo`, `curl`, `ca-certificates`, `procps`, and `iproute2`), injects SPACE's guest control-plane binaries, shrinks the `ext4` image down to its minimum block count with `resize2fs -M`, and pads **100 MiB** of free headroom on top.

Let's explore `seed` from both the outside and the inside so nothing about templates stays abstract.

### Exploring `seed` from the outside (catalog + S3 bundle)

Let's use that token to query the tenant-facing `/v1/templates/seed` endpoint with `curl` and `jq`:

```bash
seed=$(curl -fsS -H "Authorization: Bearer $SPACE_API_TOKEN" \
  "$SPACE_API_URL/v1/templates/seed")
SEED_HASH=$(printf '%s\n' "$seed" | jq -er '
  .variants[] | select(.runtime == "firecracker" and .arch == "x86_64") | .content_hash')
printf '%s\n' "$seed" | jq .
```

```text

{
  "name": "seed",
  "description": "Minimal Ubuntu Firecracker seed (local build)",
  "variants": [
    {
      "reference": "seed@sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f",
      "content_hash": "sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f",
      "runtime": "firecracker",
      "arch": "x86_64",
      "built_at": "2026-10-25T04:45:05Z",
      "artifact_size_bytes": 472432640,
      "has_base_snapshot": false,
      "base_snapshot_size_bytes": null,
      "snapshots": [],
      "resources": {
        "vcpu": null,
        "memory_mib": null,
        "disk_mib": null
      }
    }
  ],
  "created_at": "2026-10-25T04:45:49.78Z",
  "updated_at": "2026-10-25T04:45:49.78Z"
}
```

That `variants` entry tells us `seed` targets `firecracker` on `x86_64`, resolves to immutable reference `seed@sha256:ee5dd061...`, and weighs ~450.5 MiB (`472,432,640` bytes) as a raw `ext4` image. Your hashes and release IDs can differ from mine. The commands below use values from your cluster, not the sample output.

Our lab stores the template files in [Versity S3 Gateway](https://github.com/versity/versitygw), running inside the cluster and forwarded to `http://127.0.0.1:8333` by `tunnel.sh`. Using the local dev credentials (`localadmin` / `localadmin-dev-secret`), we can list `s3://templates/templates/seed/` directly from our Mac with the AWS CLI:

```bash
> AWS_ACCESS_KEY_ID=localadmin AWS_SECRET_ACCESS_KEY=localadmin-dev-secret \
  AWS_DEFAULT_REGION=us-east-1 \
  aws --endpoint-url http://127.0.0.1:8333 \
  s3 ls s3://templates/templates/seed/ --recursive --human-readable

2026-10-24 21:45:49  959 Bytes templates/seed/sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f/manifest.json
2026-10-24 21:45:49  969 Bytes templates/seed/sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f/metadata.json
2026-10-24 21:45:49  450.5 MiB templates/seed/sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f/rootfs.ext4
```

In the revision we're running, `space-build-manager` publishes **three files** per release. The `seed` we just listed came from the lab's bootstrap job, so there's one difference worth pointing out:

- **Root filesystem:** The KinD bootstrap job uploads the raw `rootfs.ext4` it built locally. It bypasses the regular builder's compression step. When we build `py-tools`, we'll see `rootfs.ext4.zst` instead.
- **`manifest.json`:** lists the artifacts and their digests. The builder uploads it last. For a compressed release, it records sizes and digests for both the compressed and uncompressed images. The bootstrap job publishes the raw image, so its manifest lists just one disk artifact:

```bash
> AWS_ACCESS_KEY_ID=localadmin AWS_SECRET_ACCESS_KEY=localadmin-dev-secret \
  AWS_DEFAULT_REGION=us-east-1 \
  aws --endpoint-url http://127.0.0.1:8333 \
  s3 cp "s3://templates/templates/seed/$SEED_HASH/manifest.json" - | jq .

{
  "schema_version": 2,
  "execution": {
    "runtime": {
      "kind": "firecracker",
      "version": "1.15.1"
    },
    "guest": {
      "os": "linux",
      "architecture": "x86_64"
    },
    "state_format": {
      "format": "firecracker-snapshot",
      "version": "9.0.0"
    },
    "components": [
      {
        "kind": "kernel",
        "role": "boot",
        "version": "legacy-e20e46d0c36c",
        "digest": "sha256:e20e46d0c36c55c0d1014eb20576171b3f3d922260d9f792017aeff53af3d4f2",
        "format": "vmlinux"
      }
    ]
  },
  "name": "seed",
  "content_hash": "sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f",
  "build_date": "2026-10-25T04:45:42Z",
  "runtime": "fc",
  "arch": "x86_64",
  "config": {},
  "bootable_artifact": "rootfs.ext4",
  "files": {
    "rootfs.ext4": {
      "digest": "sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f",
      "size": 472432640
    }
  }
}
```

- **`metadata.json`:** records what base image or parent template produced this release (`ubuntu-26.04-minimal-cloudimg-amd64.squashfs`), when it was built, `spaced_version` (`"0.8.0"`), `spaced_compatibility_family` (`"0.8"`), `steps_count`, `disk_size_mb`, and the build VM shape. Keep an eye on that `execution` block in `manifest.json` and `spaced_compatibility_family` in `metadata.json` — we'll unpack the full contract between templates, runtimes, and custom guest kernels in Part #4.

### From S3 to the worker's disk

Each sandbox needs its own writable root disk. Installing a package in one sandbox shouldn't change the template or affect another sandbox built from it.

In SPACE commit `725115a`, the worker uses btrfs copy-on-write snapshots to keep those writes separate. On a cache miss, the worker downloads the release from S3, verifies the hashes, and decompresses the disk image if needed. It keeps the base image in a read-only btrfs subvolume under `/space/cache/firecracker/templates/<name>/<hash>/`.

For each new sandbox, the worker takes a writable snapshot of that subvolume. The snapshot initially shares disk blocks with the cached image. As the guest writes to its disk, btrfs allocates new blocks for the changes. Firecracker presents the snapshot's `rootfs.ext4` to the guest as `/dev/vda`.

Here's the path for a builder-published release:

![](images/diagram-template-s3-to-worker.png)

Let's switch from the worker's view of the disk to the files the guest sees inside it.

### A quick glance inside `seed`'s `rootfs.ext4`

What distinguishes a SPACE template's `rootfs.ext4` from a plain Ubuntu disk image? We'll save the full tour of a live sandbox's runtime processes, cgroup slices, vsock link, and network namespace for **Safe SPACE #6 — Inside a Running Sandbox**, so let's just boot a quick `probe` sandbox from `seed:latest` and glance at the static files baked onto disk:

```bash
> scripts/sbx create probe
> scripts/sbx sh probe '
echo "--- /boot ---"
ls -la /boot
echo "--- spaced ---"
ls -lh /usr/local/bin/spaced /usr/local/bin/spaced-svc
head -n 1 /etc/spaced/version /etc/spaced/compatibility-family
echo "--- default target ---"
sudo systemctl get-default
'
```

Here's what comes back:

```text
creating sbx_01a24d72-2bde-7073-8cb5-a0000f4aaa79...
sbx_01a24d72-2bde-7073-8cb5-a0000f4aaa79
--- /boot ---
total 14756
drwxr-xr-x  2 root root     4096 Oct 25 04:45 .
drwxr-xr-x 23 root root     4096 Oct 25 04:45 ..
-rw-r--r--  1 root root 15105648 Apr 17  2026 microcode.cpio
--- spaced ---
-rwxr-xr-x 1 root root 3.7M Oct 25 04:45 /usr/local/bin/spaced
-rwxr-xr-x 1 root root  14M Oct 25 04:45 /usr/local/bin/spaced-svc
==> /etc/spaced/version <==
0.8.0

==> /etc/spaced/compatibility-family <==
0.8
--- default target ---
space.target
```

Here are 3 things to notice about the `seed` image:

- **No guest kernel inside `/boot`.** `/boot` only holds CPU microcode (`microcode.cpio`), with zero `vmlinuz` or `initramfs` files. Firecracker doesn't run GRUB; the host worker boots an uncompressed `vmlinux` ELF binary (`sha256:e20e46d0...` from `manifest.json`) straight into guest RAM and attaches `rootfs.ext4` as `/dev/vda`.
- **SPACE's guest agent (`spaced-svc` and `/etc/spaced/*`).** `/usr/local/bin/spaced-svc` and `/etc/spaced/{version,compatibility-family}` are baked into every template so the host can run commands and move files over Firecracker's virtio-vsock without touching guest networking.
- **Guest setup and boot.** The seed builder creates the unprivileged account `user` (UID 2000) with a workspace at `/home/user/workspace`. It installs the builder's SSH public key in `authorized_keys` and enables `ssh.socket`. At boot, systemd starts `space.target` instead of Ubuntu's general-purpose `multi-user.target`. Socket activation starts the SSH service when the builder connects.

If you're not familiar with all this low-level Linux boot stuff, just keep reading. You won't need it to follow the rest of the article. I plan to cover it in a separate post outside the Safe SPACE series.

![](images/diagram-template-anatomy.png)

Now that we know what files constitute a template release, let's see how SPACE builds custom ones on dedicated `builder` nodes without ever letting untrusted build traffic onto sandbox workers.

## 🏗️ Builder Nodes, Recipes, and First Contact with the Admin API 🏗️

Remember the node pool layout we checked at the end of Part #1? Let's list our KinD nodes again with their `space.pplx.net/node-pool` label:

```bash
> kubectl get nodes -L space.pplx.net/node-pool --kubeconfig ~/.kube/space-on-kind.yaml --context kind-space-local

NAME                        STATUS   ROLES           AGE   VERSION   NODE-POOL
space-local-control-plane   Ready    control-plane   42d   v1.34.0
space-local-worker          Ready    <none>          42d   v1.34.0   sandbox
space-local-worker2         Ready    <none>          42d   v1.34.0   sandbox
space-local-worker3         Ready    <none>          42d   v1.34.0   infra
space-local-worker4         Ready    <none>          42d   v1.34.0   builder
space-local-worker5         Ready    <none>          42d   v1.34.0   builder
```

`space-local-worker4` and `space-local-worker5` belong to the `builder` pool. Unlike the sandbox workers, they don't carry the `node.kubernetes.io/space-enabled=true` label. They run many of the same services, including `sandbox-manager`, `template-manager`, and `volume-manager`. They also run `build-manager`, which executes build recipes and publishes the resulting releases.

Couldn't we just run the build recipe inside a regular sandbox with an egress policy that allows access to package repositories? Sure. But running the recipe is only part of the job. Once the recipe finishes, somebody needs to extract the resulting filesystem, compact it, hash it, compress it, upload it to object storage, and register a new template release with the control plane.

That's the job of `build-manager`. It requires additional host-level privileges and template publication permissions that regular sandbox workers don't need. Running it on dedicated builder nodes also keeps resource-intensive build operations from competing with user sandboxes for CPU and disk I/O.

Let's see what happens when we submit a build recipe.

- **1. Boot a disposable Firecracker build VM:** `build-manager` resolves the base template and boots a VM with 4 vCPUs and 4 GiB of RAM by default. Our recipe requests a 2 GiB disk. If we omit the disk size, the build VM gets 20 GiB. The build VM can reach public package repositories, but the gateway blocks private networks, link-local addresses, and cloud metadata.
- **2. Run recipe steps over SSH:** Once `ssh.socket` answers on `169.254.0.21`, `build-manager` connects with its builder key (`sandbox_ed25519`) and executes each step in your recipe inside the guest VM — installing packages, writing files, and running verification commands.
- **3. Synchronous flush and VM teardown:** Before stopping the build VM, `build-manager` runs `sync; sync` inside the guest so page-cache writeback finishes cleanly before Firecracker exits, copies the resulting `rootfs.ext4` (`cp --reflink=auto`), and deletes the disposable VM.
- **4. Compact, pad headroom, hash, compress, and publish:** On the host side, `build-manager` runs `e2fsck -fy` and `resize2fs -M` to shrink the `ext4` filesystem down to its tightest block count, adds **512 MiB** of transfer headroom, computes the cryptographic content hash (`blake3` for the compacted, uncompressed `rootfs.ext4`), compresses the disk with `zstd` (level 3) into `rootfs.ext4.zst`, uploads `metadata.json` and `rootfs.ext4.zst` to `s3://templates/templates/<name>/<hash>/`, writes `manifest.json` last, and registers the immutable release in PostgreSQL. The build VM's network access doesn't carry over to the template's default egress policy.

![](images/diagram-template-build-pipeline.png)

Before we fire off our first build, let's clarify three concepts that show up everywhere in SPACE's template model, and then check out the API endpoints that drive them.

### Templates, releases, and tags

Let's distinguish 3 concepts:

- **Template (`py-tools`):** the named catalog entry holding metadata, default network policy (`closed` unless attached to an egress profile), and optional default auto-lifecycle settings.
- **Template release:** an immutable build of a template for a particular runtime and architecture. Building `py-tools` again with different contents gives us a new release without changing the old one.
- **Tag (`latest`, `v1`, `prod`):** a human-friendly mutable pointer attached to a release. Passing `py-tools:latest` resolves the tag to its current digest **at sandbox-creation time**, whereas `py-tools@blake3:...` selects a specific release regardless of where `latest` points.

How do we tell which bytes we got? Look at the release’s `content_hash`. In our KinD lab, the digest for `seed` starts with `sha256:`, while the one we’ll see for `py-tools` starts with `blake3:`. The prefix tells us which algorithm to use to verify the contents.

### Checking out the Admin API (`/admin/api/v1`) and `space-admin-cli`

In Part #2 we used the tenant API to run sandboxes. We can browse the catalog at `/v1/templates`, but we'll use the Admin API under `/admin/api/v1` to register a template, submit builds, and move tags.

The `curl` examples work with the variables we set at the beginning. If you don't have Rust installed, skip ahead to the endpoint list. If you'd like to try the operator CLI too, install `space-admin-cli` from the pinned commit:

```bash
cargo install --git https://github.com/perplexityai/SPACE --rev 725115a pplx-space-admin-cli --locked
```

`space-admin-cli login --print-token` authenticates against `SPACE_API_URL`, verifies that your account (`root@local` / `password` in `space-on-kind`) holds `organization_admin` access in the cluster's managing `Local` org, and prints a bearer token you can use across both `space-admin-cli` and `curl`:

```bash
> SPACE_API_TOKEN="$(printf 'password\n' | space-admin-cli login --print-token --email root@local --password-stdin)"
> export SPACE_API_TOKEN
```

Why put `export` on its own line? If the login fails, the assignment returns the login command's exit status. With `export SPACE_API_TOKEN="$(...)"`, Bash reports the status of `export` instead, so a failed login can look like a success.

Now let's list the nodes:

```bash
> space-admin-cli list-nodes --json | jq '[.[] | {id: .id[0:8], name, role, state}]'

[
  {
    "id": "7d71586c",
    "name": "space-local-worker4",
    "role": "builder",
    "state": "ready"
  },
  {
    "id": "c5f3ee89",
    "name": "space-local-worker5",
    "role": "builder",
    "state": "ready"
  },
  {
    "id": "2d4303a9",
    "name": "space-local-worker",
    "role": "worker",
    "state": "ready"
  },
  {
    "id": "d281308d",
    "name": "space-local-worker2",
    "role": "worker",
    "state": "ready"
  }
]
```

For templates, `space-admin-cli template build <seed|code-runtime>` and `space-admin-cli template status <seed|code-runtime> <job-id>` build and monitor SPACE's two embedded system templates via `/admin/api/v1/system-templates/{name}/builds`.

`space-admin-cli` doesn't have subcommands for custom organization templates yet, so we'll need to use the Admin REST API:

- **`POST /admin/api/v1/templates`** registers a new template catalog entry (`{"name": "...", "description": "..."}`).
- **`POST /admin/api/v1/templates/{name}/builds`** submits an inline build `recipe` plus optional `publish_tags` (`["latest", "v1"]`) and returns `202 Accepted` with `{"job_id": "...", "template_name": "..."}`.
- **`GET /admin/api/v1/templates/{name}/builds/{job_id}`** polls a build job through `queued` -> `running` -> `succeeded` (or `failed` with `.error`) and returns the published `content_hash`.
- **`GET /admin/api/v1/template-releases`** lists every immutable release across templates along with its `id`, `content_hash`, `tags`, and active `warm_pools`.
- **`PUT /admin/api/v1/template-releases/{release_id}/tag`** with `{"tag": "latest"}` moves `latest` to that release.

### What can go into a build recipe?

If this sounds a lot like a Dockerfile, you're right. Both describe how to prepare a filesystem by installing packages, copying files, and running commands. A SPACE recipe also describes how to configure a bootable microVM template, including its disk size, base template, and startup services. If you already have a Dockerfile, you can build an OCI image and use it as a starting point. We'll explore that in Part #4.

An inline JSON build recipe has three main sections:

- **`origin`:** specifies the starting point. We'll start with `seed:latest` and later use `py-tools:v1` as the base for `v2`.
- **`build_config`:** sets the build VM's CPU and memory (`vcpu`, `memory_bytes`). When you specify `disk_bytes`, it sets both the build VM's disk size and the size the worker expands the filesystem to before booting a sandbox.
- **`steps`:** an ordered array of build actions executed sequentially inside the builder VM.

Each entry in `steps` picks one action type:

- **`package_install`:** runs `"apt"`, `"pip"`, `"npm"`, or `"npm_global"` over a `packages` list.
- **`copy`:** writes `inline_bytes_base64` to `dest` inside the guest (with optional `owner` and `mode`) to bake configuration files or scripts into the image.
- **`run`:** executes `command` as `user` (`"root"` or `"user"`) to compile assets, set permissions, or run smoke checks so broken builds fail before publishing.
- **`env` and `env_refs`:** `env` writes literal values to `/etc/environment`. A `run` step can request an operator-approved value through `env_refs`. The builder sends it over SSH's standard input for that step without storing the value in the recipe. The command can still print it or save it to disk. See [build environment exports](https://github.com/perplexityai/SPACE/blob/725115aded7f95252f5f9898c993f31ff65a0af5/templates/firecracker/seed/README.md#build-environment-exports).
- **`playwright_install`:** pre-bakes headless browser binaries (`chromium`, `firefox`, `webkit`) and their OS dependencies.

## 🔨 Hands-On: Building `py-tools` with `space-admin-cli` and the Admin API 🔨

Let's check what our `probe` sandbox (running `seed:latest`) actually has installed right now:

```bash
> scripts/sbx sh probe '
python3 --version
for bin in pip3 git jq sqlite3 rg node; do
  printf "%-8s -> %s\n" "$bin" "$(command -v "$bin" || echo MISSING)"
done
df -h / | tail -1
'

Python 3.14.4
pip3     -> MISSING
git      -> MISSING
jq       -> MISSING
sqlite3  -> MISSING
rg       -> MISSING
node     -> MISSING
/dev/root       438M  322M  102M  76% /
```

Ubuntu 26.04 Minimal Cloud ships a bare `python3` interpreter (`Python 3.14.4`), while `pip3`, `git`, `jq`, `sqlite3`, `rg`, and `node` are all absent — and with `102M` free on `/dev/root` plus default-deny egress, you couldn't install them at runtime even if you wanted to.

Let's build a custom `py-tools` template with `python3-pip`, `jq`, `sqlite3`, `git`, and a **2 GiB** root filesystem (`2,147,483,648` bytes).

### Step 1 — Register `py-tools` via the Admin API

Let's register `py-tools` with the Admin API. This creates the catalog entry, not a disk image.

```bash
curl -fsS -X POST "$SPACE_API_URL/admin/api/v1/templates" \
  -H "Authorization: Bearer $SPACE_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "py-tools",
    "description": "Python pip + CLI tools on 2 GiB rootfs"
  }' | jq .
```

SPACE creates the catalog record in PostgreSQL with default-deny egress already attached:

```text
{
  "name": "py-tools",
  "org_id": "00000000-0000-0000-0000-000000000001",
  "description": "Python pip + CLI tools on 2 GiB rootfs",
  "default_auto_lifecycle": null,
  "network_policy": {
    "version": "v1",
    "egress": {
      "default_action": "deny",
      "allow": [],
      "deny": []
    }
  },
  "created_at": "2026-12-06T22:22:32.309566Z",
  "updated_at": "2026-12-06T22:22:32.309566Z"
}
```

Let's take a quick detour into PostgreSQL and see what we just registered. In our KinD lab, we can access the database from the Mac without installing `psql` or forwarding another port. We use the kubeconfig that `scripts/tunnel.sh` wrote earlier to connect to the KinD cluster. Then `kubectl exec` runs everything after `--` inside the `postgres` container of the `space-postgres-0` pod.

Here we're running `psql` as `spaceuser` against the `spacedb` database. The `-c` flag tells `psql` to run our query and exit:

```bash
> kubectl exec space-postgres-0 -c postgres \
  --kubeconfig ~/.kube/space-on-kind.yaml \
  -n space --context kind-space-local \
  -- psql -U spaceuser -d spacedb -c "
    SELECT t.name, t.desired_state,
           t.network_policy_json #>> '{egress,default_action}' AS egress,
           count(r.id) AS releases
    FROM templates t
    LEFT JOIN template_releases r ON r.template_name = t.name
    GROUP BY t.id
    ORDER BY t.name;"
```

```text
   name   | desired_state | egress | releases
----------+---------------+--------+----------
 py-tools | present       | deny   |        0
 seed     | present       | deny   |        1
(2 rows)
```

The `LEFT JOIN` keeps `py-tools` in the results even though it doesn't have a matching row in `template_releases` yet. We registered the template and got a default-deny egress policy, but unlike `seed`, `py-tools` has **zero releases**. We can't boot a sandbox from it until we build one.

### Step 2 — Submit the `v1` build via raw `curl` and watch `build-manager` work

Later we'll check which version of `py-tools` a sandbox is running by reading `/etc/space-template-info`. For our first build, that file will contain a single line: `version=v1`. The `copy` step expects the file contents in Base64, so let's encode the line, including its trailing newline:

```bash
V1_INFO_B64=$(printf 'version=v1\n' | base64)
```

Now let's write the build request to `py-tools-v1-req.json`. We leave `EOF` unquoted so the shell expands `$V1_INFO_B64` in the JSON. The last step runs the installed tools as the unprivileged `user` and fails the build if any of the checks fail.

```bash
cat > py-tools-v1-req.json <<EOF
{
  "publish_tags": ["latest", "v1"],
  "recipe": {
    "metadata": {
      "description": "Python pip + CLI tools on 2 GiB rootfs (v1)"
    },
    "build_config": {
      "disk_bytes": 2147483648
    },
    "origin": {
      "from_template": {
        "base": "seed:latest"
      }
    },
    "steps": [
      {
        "display_name": "Install CLI and Python packages",
        "package_install": {
          "manager": "apt",
          "packages": ["jq", "sqlite3", "git", "python3-pip"]
        }
      },
      {
        "display_name": "Stamp template version",
        "copy": {
          "dest": "/etc/space-template-info",
          "inline_bytes_base64": "$V1_INFO_B64"
        }
      },
      {
        "display_name": "Verify installed tools",
        "run": {
          "user": "user",
          "command": "python3 --version && pip3 --version && jq --version && sqlite3 --version && git --version"
        }
      }
    ]
  }
}
EOF
```

Let's submit the recipe and save the job ID. In this revision, the Admin API doesn't use `Idempotency-Key` to deduplicate template registrations, build submissions, or tag updates. If you lose the response, check the builder logs before submitting the same recipe again.

```bash
build=$(curl -fsS -X POST "$SPACE_API_URL/admin/api/v1/templates/py-tools/builds" \
  -H "Authorization: Bearer $SPACE_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @py-tools-v1-req.json)
printf '%s\n' "$build" | jq .
JOB_ID=$(printf '%s\n' "$build" | jq -er '.job_id | select(length > 0)')
```

We'll use the same function for both builds. If polling fails, rerun `wait_for_build "$JOB_ID"` in the same shell. It only reads the job's status.

```bash
wait_for_build() {
  local job_id="$1" build_status state
  [[ -n "$job_id" ]] || { echo "Missing job ID" >&2; return 1; }
  while :; do
    build_status=$(curl -fsS -H "Authorization: Bearer $SPACE_API_TOKEN" \
      "$SPACE_API_URL/admin/api/v1/templates/py-tools/builds/$job_id") || return 1
    state=$(printf '%s\n' "$build_status" | jq -er .state) || return 1
    echo "state=$state"
    case "$state" in
      queued|running) sleep 2 ;;
      *)
        printf '%s\n' "$build_status" | jq .
        [[ "$state" == "succeeded" ]]
        return $?
        ;;
    esac
  done
}

wait_for_build "$JOB_ID" && rm -f py-tools-v1-req.json
```

Roughly twenty seconds later, the job transitions from `running` to `succeeded` and hands back our immutable BLAKE3 digest:

```text
{
  "job_id": "01a24d73-9dae-7711-a39f-babebad4f586",
  "template_name": "py-tools"
}
state=running
state=running
...
state=succeeded
{
  "job_id": "01a24d73-9dae-7711-a39f-babebad4f586",
  "template_name": "py-tools",
  "state": "succeeded",
  "content_hash": "blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f",
  "error": null
}
```

Let's check both builder pods. With a label selector, `kubectl logs` defaults to the last 10 lines per pod. We need `--tail=-1` to get the whole 30-minute window. We'll use the same logs twice, so let's put the command in a shell function:

```bash
builder_logs() {
  kubectl logs -l app.kubernetes.io/component=build-manager -c build-manager \
    --since=30m --tail=-1 --kubeconfig ~/.kube/space-on-kind.yaml \
    -n space --context kind-space-local
}
```

First, let's pull out the human-readable progress messages. We'll keep the tool versions from our verification step and skip the package lists from `apt`:

```bash
builder_logs | grep -E \
  -e '^===|^  (Base|VM|Steps|Resolved base|Location|Size|Content hash):' \
  -e '^Booting build VM|^SSH ready|^Shutting down build VM' \
  -e '^Python |^pip |^jq-|^[0-9]+[.][0-9]+[.][0-9]+ |^git version ' \
  -e '^Shrinking rootfs|^Adding [0-9]+ MiB artifact headroom|^Resizing the filesystem'
```

Here's an excerpt from my run, with the resize paths shortened:

```text
=== Building template 'py-tools' from recipe '<inline:py-tools>' ===
  Base: seed@sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f
  VM:   4 vCPU, 4096 MiB RAM
  Steps: 3
  Resolved base: seed@sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f
Booting build VM in namespace sns-000000 (sandbox 0b865d10)...
SSH ready.
=== Step 1/3: apt-install (4 packages) ===
=== Step 2/3: copy payload ===
=== Step 3/3: run ===
...
=== All steps completed, finalizing template ===
Shutting down build VM...
Shrinking rootfs to minimum size...
Resizing the filesystem on .../rootfs.ext4 to 197783 (4k) blocks.
Adding 512 MiB artifact headroom for storage/transfer...
Resizing the filesystem on .../rootfs.ext4 to 328960 (4k) blocks.
=== Template 'py-tools' built successfully ===
  Location: /space/cache/firecracker/templates/py-tools/build.importing.01a24d73-9dae-7711-a39f-babebad4f586/
  Size:     1285 MiB
  Content hash: blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f
```

The builder resolved `seed:latest` to a specific digest, booted a VM with 4 vCPUs and 4 GiB of RAM, and waited for SSH. It installed the packages, copied our version file, and ran the version checks as `user` before shutting down the VM.

### Why resize the filesystem twice?

Our recipe requested a **2 GiB** disk. That's how much room the build VM gets and how much we'll see inside the sandbox. We don't need to ship all that free space to every worker.

- **First resize:** `resize2fs -M` shrinks the filesystem as far as it can. Each block is 4 KiB, so 197,783 blocks divided by 256 blocks per MiB gives us 772.59 MiB.
- **Second resize:** The builder adds 512 MiB of headroom and rounds up to the next whole MiB. That gives us 1,285 MiB, or 328,960 blocks. That's the `Size` in the log.

The builder hashes that uncompressed disk image and compresses it with `zstd` for upload. The resulting `rootfs.ext4.zst` object was **245.1 MiB** in my run. When a worker fetches the release, it decompresses the image and expands the filesystem back to 2 GiB. The block counts and compressed size can vary between builds.

The progress messages can include other builds. To check our specific job, let's pick its completion event out of the JSON log lines. `fromjson?` skips the plain-text lines:

```bash
builder_logs | jq -R --arg id "$JOB_ID" 'fromjson? |
  select(.job_id == $id and .message == "build job completed") |
  {job_id, template_id, result, duration_ms}'
```

Check that `result` is `success` and compare `duration_ms` with the time we spent polling. If the build ran more than 30 minutes ago, increase `--since` in `builder_logs`.

### Step 3 — Boot a sandbox from `py-tools:latest` and verify

Let's launch `py1` from our brand-new template and inspect its disk, tools, digest pin, and network policy:

```bash
> scripts/sbx create py1 --template py-tools:latest
> scripts/sbx sh py1 '
cat /etc/space-template-info
df -h /
pip3 --version
jq --version
sqlite3 --version
git --version
'

creating sbx_01a24d74-d33e-7639-9c76-d136a1c8bc48...
sbx_01a24d74-d33e-7639-9c76-d136a1c8bc48
version=v1
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       2.0G  596M  1.4G  31% /
pip 25.1.1 from /usr/lib/python3/dist-packages/pip (python 3.14)
jq-1.8.1
3.46.1 2024-08-13 09:16:08 c9c2ab54ba1f5f46360f1b4f35d849cd3f080e6fc2b6c60e91b16c63f69aalt1 (64-bit)
git version 2.53.0
```

The guest reports **2.0 GiB total with 1.4 GiB free** on `/dev/root`. That's the disk size we requested with `build_config.disk_bytes`. We also have `pip 25.1.1`, `jq 1.8.1`, `sqlite3 3.46.1`, and `git 2.53.0` without installing anything at startup.

Now let's check `py1`'s sandbox record and egress policy:

```bash
> scripts/sbx get py1 | jq '{id, name, state, template, template_digest}'
> scripts/sbx policy py1

{
  "id": "sbx_01a24d74-d33e-7639-9c76-d136a1c8bc48",
  "name": "py1",
  "state": "running",
  "template": "py-tools",
  "template_digest": "blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f"
}
{
  "version": "v1",
  "egress": {
    "default_action": "deny",
    "allow": [],
    "deny": []
  }
}
```

The build VM could download packages. `py1` starts with default-deny egress and records the digest it booted from. Let's save that digest now so we can boot the same release after we move `latest`.

```bash
V1_HASH=$(scripts/sbx get py1 | jq -er .template_digest)
```

## 🏷️ Worker Caching, Digest Pinning, and Rollbacks 🏷️

Let's peek at `s3://templates/templates/py-tools/` in Versity S3 to see what `space-build-manager` published:

```bash
> AWS_ACCESS_KEY_ID=localadmin AWS_SECRET_ACCESS_KEY=localadmin-dev-secret \
  AWS_DEFAULT_REGION=us-east-1 \
  aws --endpoint-url http://127.0.0.1:8333 \
  s3 ls "s3://templates/templates/py-tools/$V1_HASH/" --recursive --human-readable

2026-12-06 14:22:51    1.1 KiB templates/py-tools/blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f/manifest.json
2026-12-06 14:22:51    1.0 KiB templates/py-tools/blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f/metadata.json
2026-12-06 14:22:52  245.1 MiB templates/py-tools/blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f/rootfs.ext4.zst
```

The builder compressed the 1,285 MiB disk image down to **245.1 MiB**. Publishing `py-tools` to S3 didn't push the image to every worker. In our lab, a worker downloads the release when it first needs it. Let's check which worker cached `py-tools` using `/admin/api/v1/nodes/templates` and `kubectl`:

```bash
> curl -sS -H "Authorization: Bearer $SPACE_API_TOKEN" \
    "$SPACE_API_URL/admin/api/v1/nodes/templates" | \
    jq '[.[] | select(.node.role == "worker") | {node: .node.name, cached: [.builds[].name]}]'

[
  {
    "node": "space-local-worker",
    "cached": [
      "py-tools",
      "seed"
    ]
  },
  {
    "node": "space-local-worker2",
    "cached": [
      "seed"
    ]
  }
]
```

`py1` ran on `space-local-worker`, and that's where we found `py-tools`. The second worker didn't have a cached copy. Let's check the labels `space-node-ctl` added to the first worker:

```bash
> kubectl get nodes -l space.pplx.net/node-pool=sandbox --show-labels --kubeconfig ~/.kube/space-on-kind.yaml --context kind-space-local | tr ',' '\n' | grep -E 'space-local-worker|template-build'

space-local-worker    Ready    <none>   42d   v1.34.0   beta.kubernetes.io/arch=amd64
kubernetes.io/hostname=space-local-worker
space.pplx.net/template-build-py-tools-f1f780eebbaec43e89955140=true
space.pplx.net/template-build-seed-569d881a634ce261f2c5d271=true
space-local-worker2   Ready    <none>   42d   v1.34.0   beta.kubernetes.io/arch=amd64
kubernetes.io/hostname=space-local-worker2
space.pplx.net/template-build-seed-569d881a634ce261f2c5d271=true
```

That `space.pplx.net/template-build-py-tools-f1f780eebbaec43e89955140=true` label lets SPACE's placement logic prefer warm caches on subsequent `py-tools` sandboxes instead of triggering redundant cold pulls across the fleet.

### Shipping `v2` incrementally, testing digest immutability, and rolling `:latest` back

Instead of starting from `seed:latest` again, let's use `py-tools:v1` as our base, install `ripgrep` (`rg`), and publish the result as `v2` and `latest`.

```bash
V2_INFO_B64=$(printf 'version=v2\n' | base64)

cat > py-tools-v2-req.json <<EOF
{
  "publish_tags": ["latest", "v2"],
  "recipe": {
    "metadata": {
      "description": "Python pip + CLI tools + ripgrep on 2 GiB rootfs (v2)"
    },
    "build_config": {
      "disk_bytes": 2147483648
    },
    "origin": {
      "from_template": {
        "base": "py-tools:v1"
      }
    },
    "steps": [
      {
        "display_name": "Install ripgrep",
        "package_install": {
          "manager": "apt",
          "packages": ["ripgrep"]
        }
      },
      {
        "display_name": "Stamp template version v2",
        "copy": {
          "dest": "/etc/space-template-info",
          "inline_bytes_base64": "$V2_INFO_B64"
        }
      },
      {
        "display_name": "Verify rg",
        "run": {
          "user": "user",
          "command": "rg --version"
        }
      }
    ]
  }
}
EOF
```

Now submit the second recipe and reuse our polling function:

```bash
JOB_ID=$(curl -fsS -X POST "$SPACE_API_URL/admin/api/v1/templates/py-tools/builds" \
  -H "Authorization: Bearer $SPACE_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @py-tools-v2-req.json | jq -er '.job_id | select(length > 0)') &&
  wait_for_build "$JOB_ID" && rm -f py-tools-v2-req.json
```

The new release has its own digest. Let's list the releases and check that `latest` now points to `v2`. We'll filter the digest tags out of the `TAGS` column because we're already printing the digest separately:

```bash
> curl -sS -H "Authorization: Bearer $SPACE_API_TOKEN" \
    "$SPACE_API_URL/admin/api/v1/template-releases" | \
    jq -r '
      ["RELEASE_ID","TEMPLATE","TAGS","DIGEST"],
      (.[] | [
        .id,
        .template_name,
        ([.tags[] | select(test("^(sha256|blake3):") | not)] | join(",")),
        .content_hash
      ]) | @tsv' | column -t

RELEASE_ID                            TEMPLATE  TAGS       DIGEST
01a24d75-df01-7f53-abc8-a67128600983  py-tools  latest,v2  blake3:722a39f13d2febea87008627414a460e3bf5015e96905e7e8dbf429c6278f02c
01a24d73-ee9f-7569-948b-164190c39b28  py-tools  v1         blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f
01a17161-1453-79d0-8bda-5c703c6b8d3f  seed      latest     sha256:ee5dd0619b297475fae0b27ae9fddca84d5ef4564d1e3f1c2902c243b871655f
```

Open `http://127.0.0.1:3000/dashboard/templates` in your browser and you can see the entire picture in one place — **Rolling Warm Pool Policies**, **Template Releases** (`py-tools` `v2` + `v1` and `seed`), **Templates** (`2.1 GB`, `g1(closed)`), and **Node Availability** showing green chips on the `builder` nodes (`space-local-worker4`, `space-local-worker5`) that built each release alongside blue chips on the `sandbox` workers caching them:

![](images/ui-templates.png)

Let's check 3 behaviors:

1. **Existing sandboxes never silently drift when `:latest` moves — even across a full `stop` and cold `start`:**

```bash
> scripts/sbx stop py1
> scripts/sbx start py1
> scripts/sbx exec py1 -- cat /etc/space-template-info

sbx_01a24d74-d33e-7639-9c76-d136a1c8bc48: stopped
sbx_01a24d74-d33e-7639-9c76-d136a1c8bc48: running
version=v1
```

2. **New sandboxes pick up `:latest` (`v2`), while historical releases stay directly bootable by `@digest`:**

```bash
> scripts/sbx create py2 --template py-tools:latest
> scripts/sbx sh py2 'cat /etc/space-template-info && rg --version | head -n 1'
> scripts/sbx create py-pinned --template "py-tools@$V1_HASH"
> scripts/sbx exec py-pinned -- cat /etc/space-template-info

creating sbx_01a24d76-2149-72fb-8132-2a4fc8305836...
sbx_01a24d76-2149-72fb-8132-2a4fc8305836
version=v2
ripgrep 15.1.0
creating sbx_01a24d76-36a8-7301-aaa2-e025c05ff9eb...
sbx_01a24d76-36a8-7301-aaa2-e025c05ff9eb
version=v1
```

3. **Rolling back is a tag update. We don't need to rebuild anything.**

The tagging endpoint takes a release ID, not a digest. Let's find the release whose name and content hash match the template we booted `py1` from:

```bash
V1_RELEASE_ID=$(curl -fsS -H "Authorization: Bearer $SPACE_API_TOKEN" \
  "$SPACE_API_URL/admin/api/v1/template-releases" |
  jq -er --arg hash "$V1_HASH" '
    .[] | select(.template_name == "py-tools" and .content_hash == $hash) | .id')
```

Now move `latest` back to that release:

```bash
curl -fsS -X PUT "$SPACE_API_URL/admin/api/v1/template-releases/${V1_RELEASE_ID:?Missing v1 release ID}/tag" \
  -H "Authorization: Bearer $SPACE_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"tag": "latest"}' | jq .
```

```text
{
  "id": "01a24d73-ee9f-7569-948b-164190c39b28",
  "template_name": "py-tools",
  "runtime": "fc",
  "content_hash": "blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f",
  "tags": [
    "blake3:1d3c69a482540ca8d54ecf6a1cc821b0a1d668e5afe2cf6cd966f964a555717f",
    "latest",
    "v1"
  ],
  "warm_pools": [],
  "created_at": "2026-12-06T22:22:53.084637Z"
}
```

New sandboxes that request `py-tools:latest` will get `v1` again. `py2` still runs `v2`.

If an active warm pool references a release, deleting the template with `DELETE /admin/api/v1/templates/{name}` returns `409 Conflict`. Drain the pool first.

Let's clean up today's test sandboxes while leaving `hello` from Part #2 parked safely in `suspended`:

```bash
> for name in probe py1 py2 py-pinned; do scripts/sbx rm "$name"; done

deleted sbx_01a24d72-2bde-7073-8cb5-a0000f4aaa79
deleted sbx_01a24d74-d33e-7639-9c76-d136a1c8bc48
deleted sbx_01a24d76-2149-72fb-8132-2a4fc8305836
deleted sbx_01a24d76-36a8-7301-aaa2-e025c05ff9eb
```

## ⏭️ What's Next ⏭️

- **Safe SPACE #4 — Templates, Runtimes and OCI Images**: unpacking how a single template release cold-boots across multiple compatible runtime versions while binding guest kernels (`[guest_kernel]`), Firecracker snapshot formats, and `spaced` compatibility families in `manifest.json`, starting foreground guest apps at boot with `set_runtime`, and building templates directly from OCI container images (`from = "oci-image"`).
- **Worker Node & Running Sandbox Internals (#5–#6)**: `docker exec`-ing onto a KinD `sandbox` worker node to inspect its nine node daemons, btrfs copy-on-write subvolumes, custom containerd shim, Firecracker chroot jail, `spaced` over vsock, and `space-netgtw-svc`.
- **Control Plane, State, Placement & Warm Pools (#7–#10)**: how PostgreSQL desired state, leader-elected controllers, placement (including those `template-build` cache labels!), and pre-booted warm pools coordinate across the cluster.
- **Create & Wake/Restore Play-by-Plays (#11–#12)**: tracing `POST /v1/sandboxes` and same-node vs. cross-node `:wake` / `:restore` hop by hop across every service and snapshot file.
- **Stateful Node Drain & Blue-Green Node Group Rollouts (#13–#14)**: evacuating live microVMs and rolling worker capacity across node groups without dropping agent sessions.

## 🏠 Take Home Points 🏠

- A template release supplies the guest's root filesystem and boot metadata. In our lab, the builder publishes `rootfs.ext4.zst`, `metadata.json`, and `manifest.json` to S3. The host supplies the kernel separately.
- Dedicated `builder` nodes (`space-builder-build-manager`) execute JSON build recipes over SSH inside disposable Firecracker microVMs with outbound internet access, synchronously flush (`sync; sync`), compact (`e2fsck` + `resize2fs -M` + 512 MiB headroom), `zstd`-compress, and publish releases to S3 — while runtime sandboxes booted from the result still start with `default_action: "deny"`.
- `space-admin-cli` handles operator login (`login --print-token`), node and warm-pool management, and system-template builds (`template build seed|code-runtime`), while `/v1/templates` serves the read-only tenant catalog and `/admin/api/v1/templates...` plus `/admin/api/v1/template-releases...` expose custom recipe builds and tag management over plain JSON REST.
- In our lab, only the worker that ran `py1` cached `py-tools`. Node labels tell the scheduler which workers already have a release.
- Moving `latest` changes which release new sandboxes get. Existing sandboxes keep their original digest, even across a stop and start.

If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python (unrelated to SPACE or Perplexity):

📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)

🇫🇷 À bientôt, les amis ! 🇫🇷
