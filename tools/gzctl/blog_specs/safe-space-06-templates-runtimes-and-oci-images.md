Safe SPACE #06. Slug: safe-space-06-templates-runtimes-and-oci-images.

Title: Safe SPACE #6 - Templates, Runtimes and OCI Images

Series: Safe SPACE: Agents in a Box. Installment #6 of 16. It returns to SPACE after the two-part Linux primer (#4-#5) and finishes the template story from #3. #7 moves to the worker node.

Audience: Engineers who build or run AI agents and already have container images. Kubernetes background helps. Readers who followed #1-#3 can run everything in the space-on-kind lab.

The question: You already have a container image that runs your service. Can it become a SPACE sandbox?

Bottom line: Yes, but an image is only a filesystem plus some settings. SPACE adds the guest services a VM needs, ignores the image's `ENTRYPOINT` and `CMD`, and lets you declare startup apps that become systemd services. The finished template also records which kernel and runtime it was built for.

One running example, in three moves:
1. Turn `docker.io/library/python:3.15-slim-trixie` into a template, `py-oci`.
2. Notice that nothing from the image starts. Build a child template, `py-http`, that starts a small HTTP server at boot.
3. Read the template's manifest to see what it needs from the worker.

Series index (right after the hero image; the version pin goes just above it):
  1. [Safe SPACE #1 - Agents in a Box](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc)
  2. [Safe SPACE #2 - Your First Sandbox](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2)
  3. [Safe SPACE #3 - Building Custom Templates](https://medium.com/@the.gigi/safe-space-3-building-custom-templates-0234641737fe)
  4. [Safe SPACE #4 - Linux Primer Part 1: Core Concepts](https://medium.com/@the.gigi/safe-space-4-linux-primer-part-1-core-concepts-74814eaad056)
  5. [Safe SPACE #5 - Linux Primer Part 2: Containers and MicroVMs](https://medium.com/@the.gigi/safe-space-5-linux-primer-part-2-containers-and-microvms-e6fc84312645)
  6. Safe SPACE #6 - Templates, Runtimes and OCI Images (this post)

Version pin: space-on-kind tag `space-077f55a`, SPACE commit `077f55a7db954391e43fab32337c247b670b94b7`.

Categories: ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]

Closing greeting: Norwegian. `🇳🇴 På gjensyn, venner! 🇳🇴`

Section outline:

1. Hook, bolded quote, `<!--more-->`, hero image, series index
   - Open with the question above. You have an image that works, and SPACE (Sandboxed Platform for Agentic Code Execution) runs Firecracker microVMs, not containers. What happens to the image?
   - Quote: **"The nice thing about standards is that you have so many to choose from."** ~ Andrew S. Tanenbaum.
   - One sentence of setup: the tunnel is up and `scripts/sbx login` has run, as in #3.

2. ## 🐳 What's Missing from a Container Image 🐳
   - OCI (Open Container Initiative) is the standard image format Docker builds. An image holds filesystem layers and settings such as `ENTRYPOINT`, `CMD` and `WORKDIR`.
   - Recall from #5: a container borrows the host's kernel, while a microVM boots its own and needs a PID 1 that can run a whole system. Link back; don't re-explain.
   - Hands-on, one command per block: run the image locally and show that `systemctl` and UID 2000 aren't there. Explain why SPACE needs each one.

3. ## 🧬 How SPACE Turns an Image into a Template 🧬
   - The builder pulls the image and copies its files onto a fresh ext4 disk.
   - It adds a guest bundle taken from `seed`: systemd, `spaced`, `sudo`, the UID 2000 `user` account, and the libraries they need.
   - It boots the result in a temporary builder VM, runs the recipe steps, then publishes a normal template release.
   - What survives: the image's distro and packages. The guest is Debian trixie with Python 3.15, although `seed` is Ubuntu.
   - What doesn't: `ENTRYPOINT` and `CMD`. This sets up section 5.
   - Diagram: `images/diagram-oci-template-overlay.png`. End with a sentence leading into the build.

4. ## 🛠️ Hands-On: From a Python Image to a Sandbox 🛠️
   - Build through the native Admin API with a new recipe origin, `from_oci_image`. It isn't in SPACE yet: https://github.com/perplexityai/SPACE/pull/3957 adds it. Don't publish before it merges and the lab moves to a version that has it.
   - Build `py-oci`, create a sandbox, then check one thing per block: `/etc/os-release` (Debian trixie), `python3 --version` (3.15), `id user` (UID 2000), `ps -p 1 -o comm=` (systemd).
   - Finish by looking for the image's own command. It isn't running.
   - Private images: public ones work as they are. Private Amazon ECR repositories must be allowed by the operator. One sentence and a docs link.

5. ## 🚀 Start Your Server at Boot with `set_runtime` 🚀
   - Why not start it with an API call after each create? It adds a round trip, and every caller has to remember it.
   - `set_runtime` is the last step of a recipe. It lists up to 16 foreground apps, and SPACE writes one systemd service for each. #5 covered services and targets, so link back.
   - Hands-on: build `py-http` from `py-oci` through the Admin API, reusing the register, build and poll flow from #3.
     - `copy` a small Python server to `/opt/app/server.py`. It listens on `127.0.0.1:8000`, returns JSON at `/` and 200 at `/ready`.
     - `set_runtime` declares app `http`, run as `user`, with an `exec` readiness probe.
     - The slim image has no `curl` and its Python is in `/usr/local/bin`, so the probe and the checks use Python with absolute paths.
   - Create `web1`, then one command per block: call the server, check the service with `sudo systemctl show`, and read the declaration in `/etc/space/apps/`. `journalctl` isn't in the slim image, so mention that instead of using it. One sentence introducing each unfamiliar command.
   - Kill the server process and watch systemd restart it.
   - Three rules worth knowing:
     - A sandbox can report `running` before your app is ready. Clients should retry.
     - A child template inherits its parent's apps. A new `set_runtime` replaces the whole set, and `clear_runtime` removes it.
     - Don't put per-sandbox secrets in startup apps. They don't receive them, and a snapshot copies the app's memory.
   - Startup apps stay off while a template is being built, so the parent's server doesn't run during a child's build.
   - Diagram: `images/diagram-native-template-runtime.png`. End with a sentence leading into the manifest.

6. ## 🔗 What a Template Needs from the Worker 🔗
   - Start with the word "runtime", which now has two meanings: the apps you start inside the guest, and Firecracker, which runs the guest. This section is about the second.
   - Pay off the `execution` block #3 told readers to watch. Show it for `py-http`: Firecracker version, snapshot format, guest platform, kernel version and digest.
   - The kernel isn't in the image or on the template's disk. The worker supplies it, and the digest says exactly which one. Compare `seed` and `py-http` to show that the child inherited it.
   - Cold boot and restore have different rules. A cold boot needs the same guest platform, runtime family and kernel, but the Firecracker version may differ. Restoring a memory snapshot resumes the kernel that was already running, so it needs a compatible snapshot format and host too.
   - `metadata.json` adds the `spaced` compatibility family, which keeps the host and guest agents speaking the same protocol. One sentence.
   - Custom kernels, one short paragraph: a from-scratch build can pin its own kernel by version and SHA-256, templates built on it inherit the pin, and the workers must have that exact kernel. No hands-on.
   - Diagram: `images/diagram-template-runtime-bindings.png`.
   - Clean up `web1` and the `py-oci` sandbox. Keep both templates.

7. ## ⏭️ What's Next ⏭️
   - **#7-8:** Explore a worker node, then pick apart one running sandbox.
   - **#9-12:** Meet the control plane and see how SPACE tracks state, picks workers and keeps sandboxes ready.
   - **#13-14:** Follow creation and restore from the API to a working guest.
   - **#15-16:** Drain a worker and replace a group of nodes without losing state.

8. ## 🏠 Take Home Points 🏠
   - A container image can become a SPACE template. It keeps its distro and packages.
   - SPACE adds what a VM needs: systemd, `spaced` and a standard user.
   - `ENTRYPOINT` and `CMD` are ignored. Declare startup apps with `set_runtime`.
   - Startup apps are systemd services. A running sandbox doesn't mean your app is ready yet.
   - The kernel comes from the worker, and the template records exactly which one it needs.

9. Default AI book plug, then the Norwegian greeting.

Left out on purpose:
- How `code-runtime` is built and its supply-chain checks. It's a different meaning of "runtime" and doesn't help answer the question.
- Building a custom kernel, builder credentials, updating `spaced` in place, and base-snapshot startup policies.
- KVM, Firecracker, systemd and copy-on-write basics. #5 covers them.

Verified on 2026-12-30 on a fresh lab running SPACE `077f55a` (after PR #3957 merged) with the updated `space-on-kind` installer: every command block in the draft passed verbatim on `python:3.15-slim-trixie`.

Before publishing:
- Review and commit/push `gigi-zone`.

Writing rules for this post:
- Prefer "you". Use "I" only for something specific to Gigi, and "we" for camaraderie.
- One command and its output per block, with the explanation before or after. Say what the output teaches.
- Add a short sentence for every command that isn't as well known as `ls`.
- The KinD layers are a lab setup, not a SPACE requirement. Say so if the builder node comes up.
- No markdown tables, source-code paths or internal symbol names. Public sources only. Use `<space-host>` and `/Users/you/...`.
- No `--` in headings unless it's in backticks. `kubectl` always gets an explicit `--context`.
- Medium rejected #4 over a literal `curl` command with a localhost URL in the text. Check for that pattern before publishing.

Sources:
- https://space.docs.perplexity.ai/guide/native-template-runtime.html
- https://space.docs.perplexity.ai/guide/execution-environments.html
- https://space.docs.perplexity.ai/guide/configuration.html
- https://github.com/perplexityai/SPACE/blob/main/docs/ecw.md

Images (xkcd-style, light background):
- `hero.png`: a friendly shipping whale being fitted with a microVM backpack holding a kernel chip, a systemd gear and a small robot agent.
- `diagram-oci-template-overlay.png`: container image files plus the guest bundle from `seed`, merged onto one ext4 disk, booted in a builder VM, published as a template release.
- `diagram-native-template-runtime.png`: two panels. During the build, startup apps are off. At sandbox boot, `spaced` is ready first, then the `http` service starts and passes its probe.
- `diagram-template-runtime-bindings.png`: a template release with its needs (kernel, Firecracker, snapshot format, `spaced` family) matched against what the worker provides, with cold boot and restore shown separately.
