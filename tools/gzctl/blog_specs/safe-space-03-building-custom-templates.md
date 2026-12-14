Safe SPACE #03. Slug: safe-space-03-building-custom-templates.

Title: Safe SPACE #3 - Building Custom Templates

Series: Safe SPACE: Agents in a Box. Installment #3 of 14 (Act I — Hands-On User Workflow, part 3 of 4; template runtime bindings, `set_runtime` boot apps, custom guest kernels, and OCI-image templates follow in #4).

Audience: Engineers building or running AI agents, platform/Kubernetes engineers exploring microVM sandboxes, and readers following the hands-on `space-on-kind` lab from Parts #1 and #2.

Bottom line: In Part #2 we booted our first Firecracker sandbox from `seed:latest` and hit two deliberate walls: `seed` is a stripped-down Ubuntu 26.04 rootfs with ~102 MiB of free disk and bare-bones tooling (no `pip3`, `git`, `jq`, `sqlite3`, `ripgrep`, or `node`), and default-deny egress (`default_action: "deny"`) blocks `apt-get` or `pip` at runtime anyway. In Part #3 we unpack what constitutes a SPACE template and explore `seed` firsthand (in S3 and on disk inside `rootfs.ext4`), see how dedicated `builder` nodes (`worker4` and `worker5`) construct templates inside disposable Firecracker VMs, log into SPACE's **Admin API** (`/admin/api/v1`) with `space-admin-cli` to build a custom `py-tools` template via REST, and test lazy worker pulls, digest pinning, and instant tag rollbacks.

Series continuity & links:
- Series index right after `![](images/hero.png)`:
  1. [Safe SPACE #1 - Agents in a Box](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc)
  2. [Safe SPACE #2 - Your First Sandbox](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2)
  3. Safe SPACE #3 - Building Custom Templates (this post)
- Keep version pinning explicit right above the series index (matching Part #2's pattern): note `space-on-kind` tag `space-725115a` and `perplexityai/SPACE` commit `725115a`.
- Align series references with the 14-part arc (#4 Templates, Runtimes and OCI Images, #5 Worker Node Internals, #6 Inside a Running Sandbox, #7 Cluster Control Plane Overview, #8 Cluster-Level State Management, #9 Sandbox Placement, #10 Warm Pools, #11 Sandbox Creation Play-by-Play, #12 Sandbox Wake and Restore Play-by-Play, #13 Draining a Sandbox Node, #14 Blue-Green Node Group Rollouts).

Categories: ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]
(Note: `gzctl` sends the first 5 categories as Medium tags.)

Closing greeting: French. Flag emoji 🇫🇷. `🇫🇷 À bientôt, les amis ! 🇫🇷`

Pre-drafting lab prep:
- **Use official `space-admin-cli` + raw Admin API (`curl` + `jq`)** — keep `space-on-kind/scripts/sbx` focused on `/v1/sandboxes` without custom admin subcommands.
- Set `SPACE_API_URL` in the common setup. Use the cached `sbx` token for the whole walkthrough. Optionally install `space-admin-cli` at the pinned revision, log in and list nodes.

Section outline:

1. Hook + bolded quote + `<!--more-->` + `![](images/hero.png)` + Series index
   - Hook (3-5 sentences, 3-4 emoji): In Part #2 we booted a [Firecracker](https://firecracker-microvm.github.io/) microVM from `seed:latest` in under two seconds, poked around inside, and immediately noticed how spartan that room is 📦. Out of the box, `seed` gives you 438 MiB of root disk (~102 MiB free), no `pip3`, `git`, or `jq`, and default-deny egress that stops `apt-get` cold 🔒. That's a feature, not an oversight: an agent sandbox shouldn't burn thirty seconds and open internet access installing toolchains on every cold boot. Today we'll peel open what constitutes a SPACE template, log into SPACE's Admin API with `space-admin-cli` 🛠️, and put our cluster's `builder` nodes to work shipping custom, digest-pinned template releases 🏗️.
   - Bolded quote: **"Give me six hours to chop down a tree and I will spend the first four sharpening the axe."** ~ Attributed to Abraham Lincoln
   - `<!--more-->`
   - `![](images/hero.png)`
   - Series intro + version pin note + numbered inline list linking Parts #1 and #2 and marking Part #3 as `(this post)`. Remind cold readers in one sentence that [SPACE](https://github.com/perplexityai/SPACE) (**Sandboxed Platform for Agentic Code Execution**) runs every sandbox in its own Firecracker microVM and that all commands run from a Mac over the [the-gigi/space-on-kind](https://github.com/the-gigi/space-on-kind) SSH tunnel (`scripts/tunnel.sh <space-host> --status`).
   - After the index, start the SSH tunnel before checking its status. Explain the cached token from Part #2, first-time login, and HTTP 401 before the first catalog query.
   - Separate the release model from the pinned lab's storage implementation. Group worker caching, btrfs snapshots, and the S3-to-worker diagram under their own heading.

2. ## 🧬 What Constitutes a SPACE Template? (Exploring `seed` Firsthand) 🧬
   - **Background — templates vs. OCI container images**:
     - If you live in Docker and Kubernetes all day, "template" sounds like another name for an OCI image tarball unpacked onto a shared host kernel. A SPACE template is a different beast: it's a **content-addressed microVM boot bundle** containing a formatted `ext4` block image (`/dev/vda`) plus the execution and provenance metadata needed to cold-boot a VM in ~1–2 seconds or snapshot/restore its memory safely.
     - Why `seed` is so tiny: the `seed` build starts from Canonical's GPG-verified Ubuntu 26.04 Minimal Cloud squashfs, purges cloud bloat (`cloud-init`, `apparmor`, `unattended-upgrades`), installs only `openssh-server`, `sudo`, `curl`, `ca-certificates`, `procps`, and `iproute2`, injects SPACE's guest binaries, compacts the filesystem with `resize2fs -M`, and adds **100 MiB** of free headroom — which is the exact reason `df -h /` in Part #2 showed `438M` total with `102M` free!
   - **Exploring a template from the outside (catalog + 3-file S3 bundle)**:
     - Inspect `seed` via the tenant catalog API (`curl -sS -H "Authorization: Bearer $(cat ~/.space-on-kind/api-token)" http://127.0.0.1:8080/v1/templates/seed | jq`), and show the matching Web UI **Templates** page (`images/ui-templates.png`, pointing out **Rolling Warm Pool Policies**, **Template Releases**, **Templates**, and **Node Availability**).
     - List `s3://templates/templates/seed/` on Versity S3 Gateway (`:8333`) with `aws --endpoint-url http://127.0.0.1:8333 s3 ls s3://templates/templates/seed/ --recursive` and stream `manifest.json` and `metadata.json` straight to `jq` (`aws --endpoint-url http://127.0.0.1:8333 s3 cp s3://templates/templates/seed/<hash>/manifest.json - | jq`). Walk through the three files in every template release (flat bullets, NO markdown tables!):
       1. The bootstrap job uploads the locally built `seed` image as raw `rootfs.ext4`, bypassing builder compression. For `py-tools`, the worker downloads and verifies the compressed disk, expands it to the recipe size, and takes a writable btrfs snapshot for each sandbox.
       2. `manifest.json`: the builder uploads this file last. Explain the artifact list, sizes, digests, and execution contract. Contrast the raw bootstrap image with the builder's compressed release.
       3. `metadata.json`: build provenance, guest agent compatibility, and resource sizing.
     - Diagram: `images/diagram-template-s3-to-worker.png` showing 1) 3-file S3 Object Store (`metadata.json`, `rootfs.ext4.zst`, `manifest.json`, plus note on KinD `space-seed-publish` bootstrap) -> 2) lazy pull + `zstd` decompress once per worker into `/space/cache/firecracker/templates/<name>/<hash>/` read-only btrfs subvolume (4 files including expanded `rootfs.ext4`) -> 3) instant zero-copy btrfs CoW snapshots to running sandboxes (`/dev/vda`). Transition sentence into peeking inside `rootfs.ext4`.
   - **A quick glance inside `seed`'s `rootfs.ext4` (deferring live runtime internals to Safe SPACE #6)**:
     - Boot `probe` (`scripts/sbx create probe`) for a brief look at the static files baked onto disk (`ls -la /boot`, `/usr/local/bin/{spaced,spaced-svc}`, `/etc/spaced/{version,compatibility-family}`, `systemctl get-default`), explicitly noting that we'll dive into live guest processes, cgroups, vsock, and networking in **Safe SPACE #6 — Inside a Running Sandbox**:
       1. **No guest kernel inside `/boot`**: only `microcode.cpio` — the host worker boots external `vmlinux` directly into guest RAM and mounts `rootfs.ext4` as `/dev/vda`.
       2. **Guest agent (`spaced-svc` + `/etc/spaced/*`)**: baked into `/usr/local/bin` and `/etc/spaced` so the host talks to the guest over virtio-vsock.
       3. **Minimal `space.target`, `uid=2000` `user`, and builder SSH hook**: stripped-down systemd boot target plus `ssh.socket` and builder `authorized_keys` so `build-manager` can execute recipe steps on derived builds.
   - Diagram: `images/diagram-template-anatomy.png` showing **Host Worker Assets** (`manifest.json`, `metadata.json`, external `vmlinux` ELF direct boot) and **Baked Into Template `rootfs.ext4`** (`/boot` `microcode.cpio` only, `/usr/local/bin/spaced-svc` + `/etc/spaced/*`, `space.target` + `ssh.socket`, and `user (uid=2000)` + builder `authorized_keys`). Transition sentence into how builder nodes construct new releases and how the Admin API exposes them.

3. ## 🏗️ Builder Nodes, Recipes, and First Contact with the Admin API 🏗️
   - **Why dedicated `builder` nodes (`worker4` and `worker5`) exist**:
     - Check our KinD cluster nodes from Part #1:
       ```bash
       kubectl get nodes -L space.pplx.net/node-pool --kubeconfig ~/.kube/space-on-kind.yaml --context kind-space-local
       ```
     - `space-local-worker4` and `space-local-worker5` carry `space.pplx.net/node-pool=builder`, omit `node.kubernetes.io/space-enabled=true` (so tenant sandboxes never land there), and run `space-builder-build-manager`. The builder handles disk preparation and publication outside the build VM. The KinD bootstrap job publishes the initial seed separately.
     - Walk through what `space-build-manager` actually does during a build:
       1. Boots a **real disposable Firecracker microVM** from the base template on a temporary rootfs sized by the recipe (2 GiB here, 20 GiB if omitted) with **outbound internet egress allowed** (minus RFC 1918 / link-local / IMDS hard-denies and any operator `SPACE_BUILDER_EGRESS_DENY_CIDRS`), connects over SSH (`sandbox_ed25519`), and runs each recipe step inside the guest.
       2. Flushes guest writes synchronously (`sync; sync`) before VM shutdown so teardown never races async writeback, copies the rootfs (`cp --reflink=auto`), and deletes the disposable build VM.
       3. Runs `e2fsck -fy` + `resize2fs -M` to shrink the ext4 image to minimum size, pads **512 MiB** of free headroom, hashes `rootfs.ext4`, compresses to `rootfs.ext4.zst` (`zstd` level 3), uploads to `s3://templates/templates/<name>/<content_hash>/`, and registers the release in PostgreSQL. Every sandbox later created from that template still boots with `default_action: "deny"`!
   - Diagram: `images/diagram-template-build-pipeline.png` showing Mac (`space-admin-cli login` + `POST /admin/api/v1/templates/<name>/builds`) -> Builder Node (`space-builder-build-manager` disposable 2 GiB Firecracker VM + SSH steps + `sync` + `resize2fs -M` + 512 MiB headroom + `zstd`) -> Versity S3 (`:8333`) + PostgreSQL (`template_releases` + tags) -> Sandbox Worker lazy pull on `sbx create`.
   - **Templates, Releases, and Tags** (flat bullets, NO markdown tables!):
     - **Template** (`py-tools`): catalog entry holding description, default network policy (`closed`), and auto-lifecycle defaults.
     - **Release**: an immutable build of a template for a particular runtime and architecture.
     - **Tag** (`latest`, `v1`): movable pointer to one release; `py-tools:latest` resolves at sandbox-creation time, whereas `py-tools@blake3:...` pins exact bytes forever.
     - After the definitions, explain how to read a content digest. Use `seed` on KinD (`sha256:`) and `py-tools` (`blake3:`) as examples. The prefix names the hash algorithm, not a type of release.
   - **Checking out the Admin API (`/admin/api/v1`) and `space-admin-cli`**:
     - Install `space-admin-cli`, run `space-admin-cli login --print-token` as `root@local` (`organization_admin` in the managing `Local` org) to populate `SPACE_API_TOKEN`, inspect `builder` vs. `worker` nodes via `space-admin-cli list-nodes`, and note `space-admin-cli template build <seed|code-runtime>` for embedded system templates vs. custom recipe builds via REST.
     - Contrast `/v1/templates` (read-only tenant catalog, `incubating` tier) with `/admin/api/v1` on `:8080`, and list the five Admin endpoints we'll drive today (flat bullets, NO markdown tables!):
       - `POST /admin/api/v1/templates` — register a template record (`name`, `description`, optional `default_auto_lifecycle` and `network_policy`).
       - `POST /admin/api/v1/templates/{name}/builds` — submit a JSON build `recipe` + optional `publish_tags`, returning `{"job_id", "template_name"}` (`202 Accepted`).
       - `GET /admin/api/v1/templates/{name}/builds/{job_id}` — poll `state` (`queued` -> `running` -> `succeeded` / `failed`) and read the resulting `content_hash`.
       - `GET /admin/api/v1/template-releases` — list immutable releases, tags, and warm-pool references across templates.
       - `PUT /admin/api/v1/template-releases/{release_id}/tag` — move `latest` to the selected release without rebuilding.
   - **Why a structured recipe instead of a `Dockerfile` + core recipe steps** (`origin.from_template`, `build_config` with `vcpu` / `memory_bytes` / `disk_bytes`, and ordered `steps`: `package_install` for `apt`/`pip`/`npm`/`npm_global`, `env` + daemon-authorized `env_refs` `SPACE_BUILD_EXPORT_<NAME>` over SSH stdin, `copy` via `inline_bytes_base64`, `run` as `root` or `user`, and `playwright_install` — noting we'll cover `from_scratch` + custom kernels, `set_runtime`, and OCI-image origins in Part #4).
     - Explain that `disk_bytes` sets the build and runtime disk size. `env_refs` applies to the requesting step, not subsequent commands. The guest can log or persist values.

4. ## 🔨 Hands-On: Building `py-tools` with `space-admin-cli` and the Admin API 🔨
   - Confirm inside `seed` (`probe`) that while Ubuntu 26.04 Minimal Cloud ships bare `python3` (`Python 3.14.4`), everyday agent tooling (`pip3`, `git`, `jq`, `sqlite3`, `rg`, `node`) is missing and `/dev/root` only has `102M` free.
   - **Step 1 — Register `py-tools` via the Admin API**:
     - At this revision, registration, build submission, and tag updates don't deduplicate via `Idempotency-Key`. Save each job ID and use one shared polling function. After a timeout check for an existing job before submitting again.
     - `POST $SPACE_API_URL/admin/api/v1/templates` using `$SPACE_API_TOKEN` creating `py-tools` (`"description": "Python pip + CLI tools on 2 GiB rootfs"`).
   - **Step 2 — Submit the `v1` build and watch `space-build-manager` live**:
     - Write `py-tools-v1-req.json` (`from_template.base: "seed:latest"`, `build_config.disk_bytes: 2147483648` for a 2 GiB runtime rootfs, `package_install` `apt` `["jq", "sqlite3", "git", "python3-pip"]`, `copy` `/etc/space-template-info` with `version=v1`, `run` verification as `user`, and `publish_tags: ["latest", "v1"]`).
     - `POST /admin/api/v1/templates/py-tools/builds`, watch builder logs on `worker4`/`worker5` (`kubectl logs -l app.kubernetes.io/component=build-manager -c build-manager --since=30m --tail=-1 --kubeconfig ~/.kube/space-on-kind.yaml -n space --context kind-space-local`), and poll `GET /admin/api/v1/templates/py-tools/builds/$JOB_ID` until `state == "succeeded"` -> capture `V1_HASH` (`blake3:...`).
     - Show the base, VM, SSH, recipe steps, tool checks, shutdown, both resize operations and their explanations, artifact size and digest. Distinguish compacted ext4 from compressed S3 bytes and runtime capacity. Check the structured completion event by job ID.
   - **Step 3 — Boot `py1` and verify**:
     - `scripts/sbx create py1 --template py-tools:latest`
     - Verify `pip3 --version`, `jq --version`, `sqlite3 --version`, `git --version`, and `/etc/space-template-info`.
     - Check `df -h /` inside `py1`: worker `template-manager` expanded the cached rootfs to **2.0 GiB** (`1.4G` free) before marking the build ready!
     - Check `scripts/sbx policy py1`: outbound egress is **still `default_action: "deny"`**, and `scripts/sbx get py1 | jq '{template, template_digest}'` shows `"py-tools"` pinned to `V1_HASH`.
     - Derive `SEED_HASH` from the catalog, `V1_HASH` from `py1`, and `V1_RELEASE_ID` from the release listing matched by name and digest. Never reuse sample hashes or UUIDs as inputs.

5. ## 🏷️ Lazy Worker Caching, Digest Pinning, and Instant Tag Rollbacks 🏷️
   - **Inspect S3 & lazy worker pulls**:
     - List `s3://templates/templates/py-tools/` on `:8333` (`rootfs.ext4.zst`, `manifest.json`, `metadata.json` under `$V1_HASH/`).
     - Explain lazy pulls: publishing to S3 doesn't push gigabytes to every worker node. Only the worker that booted `py1` pulled and expanded `py-tools` into `/space/cache/firecracker/templates/py-tools/$V1_HASH/`.
     - Verify from the Mac via `GET /admin/api/v1/nodes/templates` and `kubectl`:
       ```bash
       kubectl get nodes -l space.pplx.net/node-pool=sandbox --show-labels --kubeconfig ~/.kube/space-on-kind.yaml --context kind-space-local | tr ',' '\n' | grep template-build
       ```
       Point out `space.pplx.net/template-build-py-tools-...=true`, stamped by `space-node-ctl` so placement steers future `py-tools` sandboxes onto warm caches!
   - **Ship `v2` incrementally, test digest immutability, and roll `:latest` back**:
     - Submit `py-tools-v2-req.json` to `POST /admin/api/v1/templates/py-tools/builds` (building incrementally on `from_template.base: "py-tools:v1"` in seconds to add `ripgrep` and stamp `version=v2` in `/etc/space-template-info`, publishing `["latest", "v2"]`).
     - Inspect `GET /admin/api/v1/template-releases` with `jq` + `column -t` and show `http://127.0.0.1:3000/dashboard/templates` (`images/ui-templates.png`).
     - Prove existing sandboxes never drift: `scripts/sbx get py1` (and even `scripts/sbx stop py1 && scripts/sbx start py1`) keeps `py1` pinned to `V1_HASH` (`version=v1`)!
     - Boot `scripts/sbx create py-pinned --template "py-tools@$V1_HASH"` to prove historical digests stay directly bootable even after `:latest` moved to `v2`.
     - Demonstrate a `:latest` rollback to `v1` via `PUT /admin/api/v1/template-releases/$V1_RELEASE_ID/tag` with `{"tag": "latest"}`. Mention `DELETE /admin/api/v1/templates/{name}` returning `409 Conflict` if active warm pools reference it, and clean up `probe`, `py1`, and `py-pinned` with `scripts/sbx rm`.

6. ## ⏭️ What's Next ⏭️
   - **Safe SPACE #4 — Templates, Runtimes and OCI Images**: unpacking how a single template release cold-boots across multiple compatible runtime versions while binding guest kernels (`[guest_kernel]`), Firecracker snapshot formats, and `spaced` compatibility families in `manifest.json`, running boot-time foreground systemd apps with `set_runtime`, and how SPACE builds templates from OCI container images (`from = "oci-image"`).
   - **Worker Node & Running Sandbox Internals (#5–#6)**: `docker exec`-ing onto a KinD `sandbox` worker node to inspect its 9 daemons, btrfs subvolumes, `containerd-shim-space-v2`, Firecracker's chroot jail, `spaced` over vsock, and `space-netgtw-svc`.
   - **Control Plane, State, Placement & Warm Pools (#7–#10)**: PostgreSQL desired state, leader-elected controllers, placement (including those `template-build` labels!), and pre-booted warm pools.
   - **Create & Wake/Restore Play-by-Plays (#11–#12)**: tracing `POST /v1/sandboxes` and same-node vs. cross-node `:wake` / `:restore` hop by hop.
   - **Stateful Node Drain & Blue-Green Node Group Rollouts (#13–#14)**: evacuating live sandboxes and rolling worker capacity safely.

7. ## 🏠 Take Home Points 🏠
   - A release identifies an immutable build. In the pinned lab, distinguish the uncompressed bootstrap image from the compressed disk image the builder publishes alongside metadata and a manifest.
   - Dedicated `builder` nodes (`space-builder-build-manager`) run recipes inside disposable 2 GiB Firecracker VMs with outbound internet access, flush (`sync; sync`), compact (`e2fsck` + `resize2fs -M` + 512 MiB headroom), `zstd`-compress, and publish to `s3://templates/templates/<name>/<content_hash>/` — while sandboxes booted from the result still start with `default_action: "deny"`.
   - `space-admin-cli` handles operator login (`login --print-token`), node and warm-pool management, and system-template builds (`template build seed|code-runtime`), while `/v1/templates` exposes the read-only tenant catalog and `/admin/api/v1/templates...` plus `/admin/api/v1/template-releases...` handle custom builds and tag management over plain JSON REST.
   - Workers pull template releases lazily on first sandbox boot, expand `rootfs.ext4` to `build_config.disk_bytes`, and stamp `space.pplx.net/template-build-...=true` node labels so placement prefers warm caches.
   - Every sandbox locks in its resolved `template_digest` (`blake3:...` or `sha256:...`) at creation time, so advancing or rolling back mutable tags like `latest` never mutates live or stopped sandboxes.

8. Book plug (default AI book with the SPACE series disclaimer):
   ```markdown
   If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python (unrelated to SPACE or Perplexity):

   📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)
   ```
   + French closing greeting: `🇫🇷 À bientôt, les amis ! 🇫🇷`

Tone & safety rules:
- Use contractions throughout prose ("don't", "can't", "isn't", "it's", "doesn't"). Never use the words "honest" or "honestly".
- Never use markdown tables anywhere in the post (Medium breaks them). Render artifact breakdowns, Admin API endpoints, and recipe step types as clean flat bullet lists or code blocks.
- Sweep H2/H3 headings for `--` and wrap any CLI flags, commands, or paths in backticks so Medium doesn't turn `--` into an em-dash.
- Keep `kubectl` targeting flags (`-n`, `--kubeconfig`, `--context`) last (and right before `--` on `kubectl exec`).
- Stay at the architectural and operational level: never mention internal repository source-code file paths (`crates/.../*.rs`, `infra/.../*.sh`, etc.) or internal Rust symbol names; explain via services/daemons, CLI commands, API endpoints, on-disk artifacts, and user-facing guides.
- Public-only check: strictly stick to public `perplexityai/SPACE`, `space.docs.perplexity.ai`, and `the-gigi/space-on-kind`. Use `<space-host>` and `/Users/you/...` in every snippet and output block.

Images to include / generate when drafting:
- `hero.png` (generate): Playful xkcd-ish / vibrant cartoon illustration on a light background: a dedicated "Builder Node" workshop conveyor belt taking a tiny starter cube labeled `seed` (with just a small sprout inside), bolting on a Python snake, Git branches, and a 2 GiB disk gauge, stamping it with a wax seal labeled `blake3:...`, and sliding zstd-wrapped template crates onto an S3 shelf (`:8333`) from which worker nodes stamp out locked-down `default-deny` Firecracker sandboxes. Use “Building py-tools” in the terminal, not an sbx subcommand.
- `ui-templates.png` (copy from `~/git/space-on-kind/docs/images/ui-templates.png`, or recapture after building `py-tools` so both `seed` and `py-tools` appear): Real SPACE Web UI **Templates** page showing **Rolling Warm Pool Policies**, **Template Releases**, **Templates**, and **Node Availability**.
- `diagram-template-s3-to-worker.png` (generate): Clean xkcd-style diagram on a light background showing **From S3 Compressed Bundle to Worker Cache & Sandbox**: 1) S3 Object Store (`metadata.json`, `rootfs.ext4.zst`, `manifest.json` written last, plus note on KinD bootstrap `space-seed-publish`) -> 2) Worker Node Cache (`/space/cache/firecracker/templates/<name>/<hash>/` read-only btrfs subvolume holding `manifest.json`, `metadata.json`, `rootfs.ext4.zst`, and expanded `rootfs.ext4`) -> 3) Running Sandboxes (`instant zero-copy btrfs CoW snapshot` -> writable `/dev/vda`).
- `diagram-template-anatomy.png` (generate): Clean xkcd-style cutaway diagram on a light background showing **What Makes an ext4 Image a SPACE Template**: Left side shows **Host Worker Assets** (`manifest.json`, `metadata.json`, external `vmlinux` ELF direct boot); Right side shows **Baked Into Template `rootfs.ext4`** (`/boot` `microcode.cpio` only, `/usr/local/bin/spaced-svc` + `/etc/spaced/*`, `space.target` + `ssh.socket`, and `user (uid=2000)` + builder `authorized_keys`).
- `diagram-template-build-pipeline.png` (generate): Clean xkcd-style hand-drawn architecture diagram on a light background showing: 1) Mac (`space-admin-cli login` + `POST /admin/api/v1/templates/py-tools/builds` on `:8080`) -> 2) Builder Node (`pool=builder`, `space-builder-build-manager` boots disposable 2 GiB Firecracker VM with outbound egress, runs SSH recipe steps, then `sync; sync` + `e2fsck` + `resize2fs -M` + 512 MiB headroom + `zstd`) -> 3) Versity S3 (`s3://templates/py-tools/<hash>/`: `rootfs.ext4.zst`, `manifest.json`, `metadata.json`) & PostgreSQL (`template_releases` + `:latest` tag) -> 4) Sandbox Worker (`pool=sandbox`, lazy pull on `sbx create` -> `/space/cache/firecracker/templates/...` expanded to 2 GiB + node label `template-build-...=true`, sandbox boots with `default-deny` egress).
