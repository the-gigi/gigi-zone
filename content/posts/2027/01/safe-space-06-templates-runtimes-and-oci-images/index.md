+++
title = 'Safe SPACE #6 - Templates, Runtimes and OCI Images'
date = 2027-01-01T16:50:00-08:00
categories = ["AIAgent", "Firecracker", "Kubernetes", "Security", "OpenSource", "KinD"]
+++

You already have a container image 🐳. It has your favorite Python version, a bunch of dependencies and of course your code. SPACE doesn't run containers, though. It runs its Firecracker microVMs 🔥, and a microVM wants a disk, a kernel and a template to get started. Do you have to start over? Nope. Today you'll turn a stock Python image into a sandbox template 🛠️, make a server start at boot and find out what the template expects from the machine it runs on 🔗.

**"The nice thing about standards is that you have so many to choose from."** ~ Andrew S. Tanenbaum

<!--more-->

![](images/hero.png)

This is Part #6 of **Safe SPACE: Agents in a Box**. Here's how we got here:

1. [Safe SPACE #1 - Agents in a Box](https://medium.com/@the.gigi/safe-space-1-agents-in-a-box-1ab28d1a68cc)
2. [Safe SPACE #2 - Your First Sandbox](https://medium.com/@the.gigi/safe-space-2-your-first-sandbox-8aa2127583c2)
3. [Safe SPACE #3 - Building Custom Templates](https://medium.com/@the.gigi/safe-space-3-building-custom-templates-0234641737fe)
4. [Safe SPACE #4 - Linux Primer Part 1: Core Concepts](https://medium.com/@the.gigi/safe-space-4-linux-primer-part-1-core-concepts-74814eaad056)
5. [Safe SPACE #5 - Linux Primer Part 2: Containers and MicroVMs](https://medium.com/@the.gigi/safe-space-5-linux-primer-part-2-containers-and-microvms-e6fc84312645)
6. Safe SPACE #6 - Templates, Runtimes and OCI Images (you're here)

After two parts of Linux, we're back to [SPACE](https://github.com/perplexityai/SPACE) proper. You'll need the [space-on-kind](https://github.com/the-gigi/space-on-kind) lab from Part #1. Everything below was verified against SPACE commit [`077f55a`](https://github.com/perplexityai/SPACE/commit/077f55a7db954391e43fab32337c247b670b94b7) using `space-on-kind` tag [`space-077f55a`](https://github.com/the-gigi/space-on-kind/tree/space-077f55a). If your lab is older, update it first, because building from an image through the Admin API is new.

## 🐳 What's Missing from a Container Image 🐳

When people say "Docker image" they usually mean an **OCI image**. [OCI](https://opencontainers.org/) stands for Open Container Initiative, the group that standardized the [format](https://github.com/opencontainers/image-spec), so the same image runs on Docker, Kubernetes and plenty of other tools. An image contains two things: a filesystem, packed in layers, and some settings, such as which command to run.

We'll use the official Python 3.15 image. Let's see what it has to offer. Run these on your Linux host, or anywhere you have Docker.

First, pull the image so `docker inspect` can read it (`-q` skips the download progress bars).

```console
$ docker pull -q python:3.15-slim-trixie
docker.io/library/python:3.15-slim-trixie
```

Now check which command it runs. `docker inspect` prints the details of an image, and the `-f` flag picks out the part you care about.

```console
$ docker inspect -f '{{json .Config.Cmd}}' python:3.15-slim-trixie
["python3"]
```

The image starts `python3` and that's it. What does PID 1 look like in a container?

```console
$ docker run --rm python:3.15-slim-trixie cat /proc/1/comm
cat
```

PID 1 is `cat`, because that's the command you asked for. In a container, your program is the whole system. There's no `systemd` running around starting services. It's not even installed.

```console
$ docker run --rm python:3.15-slim-trixie sh -c 'command -v systemctl || echo missing'
missing
```

`command -v` tells you where a program lives, or fails if there's no such program. One more check: who do you run as inside this container? The `id` command prints the current user and group IDs.

```console
$ docker run --rm python:3.15-slim-trixie id
uid=0(root) gid=0(root) groups=0(root)
```

You're `root` by default, with no unprivileged sandbox user set up.

None of this is a problem for a container. The host takes care of everything else. But, as we saw in Part #5, a microVM boots its own kernel, and that kernel needs a PID 1 that can bring up a whole system. SPACE also needs `spaced`, its agent inside the guest, which receives your commands and runs them. An image that knows how to run `python3` and nothing else isn't going to cut it.

## 🧬 How SPACE Turns an Image into a Template 🧬

SPACE already has a template with all the missing pieces. It's the `seed`. So, when you ask for a template based on an image, the builder combines the two:

1. It pulls the image and copies its files to a fresh ext4 disk.
2. It adds a **guest bundle** from `seed`: `systemd`, `spaced`, `sudo`, the `user` account and the libraries they need.
3. It boots the disk in a temporary builder VM and runs the steps in your recipe, if you have any.
4. It shuts down the VM and publishes a template release, just like the ones we built in Part #3.

![](images/diagram-oci-template-overlay.png)

What you get is a bit of a hybrid. The distribution, the packages and your files come from the image. The machinery that boots the VM and talks to SPACE comes from `seed`.

One thing gets left behind. The builder ignores the image's `ENTRYPOINT` and `CMD`, the settings that say what to run. We'll take care of it soon. First, let's see if this thing boots.

## 🛠️ Hands-On: From a Python Image to a Sandbox 🛠️

Switch to your Mac with the tunnel up and go to the `space-on-kind` directory. You'll need the same two variables as in Part #3. If the API returns a 401, run `scripts/sbx login` and set them again.

```bash
export SPACE_API_URL=http://127.0.0.1:8080
export SPACE_API_TOKEN=$(cat ~/.space-on-kind/api-token)
```

We're going to call the Admin API several times, so let's wrap `curl` in a small function that takes care of the headers.

```bash
admin() {
  local endpoint=$1
  shift
  curl -sS -H "Authorization: Bearer $SPACE_API_TOKEN" \
    -H "Content-Type: application/json" \
    "$SPACE_API_URL/admin/api/v1/$endpoint" "$@"
}
```

Register the template. As you may recall, this only creates a name in the catalog. The `jq` command extracts the name from the JSON response.

```console
$ admin templates -d '{"name": "py-oci", "description": "Python 3.15 container image"}' | jq -r .name
py-oci
```

Now for the recipe. Let's put the temporary files in a scratch directory so they don't clutter your `space-on-kind` checkout. `mktemp -d` creates a fresh temporary directory and prints its path.

```bash
WORK_DIR=$(mktemp -d)
```

In Part #3, the `origin` was `from_template`. This time it's `from_oci_image`.

```bash
echo '{
  "publish_tags": ["latest"],
  "recipe": {
    "metadata": {"description": "The official Python 3.15 image as a sandbox"},
    "build_config": {"disk_bytes": 2147483648},
    "origin": {
      "from_oci_image": {"image": "docker.io/library/python:3.15-slim-trixie"}
    },
    "steps": []
  }
}' > "$WORK_DIR/py-oci.json"
```

That's the whole thing. The disk size is 2 GiB and there are no steps, because everything we need is already in the image. You could add the same steps we used in Part #3, such as installing packages or copying files.

Builds run in the background. Let's define a `build` function that submits a recipe, which starts a build job and checks on the job every 2 seconds and prints the result. It uses the `admin` function we defined earlier to hit the SPACE admin API, and `jq` to parse the JSON responses. If the build fails, it prints the error message.

```bash
build() {
  local name=$1 resp job
  resp=$(admin "templates/$name/builds" --data-binary "@$WORK_DIR/$name.json") || return 1
  job=$(jq -er .job_id <<<"$resp" 2>/dev/null) || { echo "$resp"; return 1; }
  while :; do
    resp=$(admin "templates/$name/builds/$job")
    case $(jq -r .state <<<"$resp") in
      queued|pending|running) sleep 2 ;;
      *) jq '{state, content_hash, error}' <<<"$resp"; return ;;
    esac
  done
}
```

Let's build the template release.

```console
$ build py-oci
{
  "state": "succeeded",
  "content_hash": "blake3:0097c21fadcb6dbcb57ad2c1b4584f36f7e817e6ee2fce63295d6e59b414b4ab",
  "error": null
}
```

It took 14 seconds on my machine, including the time to download the image. Now, let's create a sandbox from it.

```console
$ scripts/sbx create oci1 --template py-oci:latest
creating sbx_01a2c944-6f19-7082-a9b8-3ecf36cbc479...
sbx_01a2c944-6f19-7082-a9b8-3ecf36cbc479
```

Did we get our image? As you recall `seed` is based on Ubuntu. Let's see which guest OS our sandbox is running:

```console
$ scripts/sbx sh oci1 'grep ^PRETTY_NAME= /etc/os-release'
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
```

Yes! It's Debian. Let's see if Python is available.

```console
$ scripts/sbx sh oci1 'python3 --version'
Python 3.15.3
```

Straight from the image. Now let's look for the parts that came from `seed`. PID 1 first. It's supposed to be `systemd`, which starts the services that make the sandbox work.

```console
$ scripts/sbx sh oci1 'cat /proc/1/comm'
systemd
```

Yep. Now, let's check the user. The image ran as `root`, but `seed` added an unprivileged user called `user`. Let's see who you are.

```console
$ scripts/sbx sh oci1 'id'
uid=2000(user) gid=2000(user) groups=2000(user),27(sudo)
```

Instead of `root`, you're now the unprivileged `user` account (UID 2000) that SPACE added from `seed`.

Finally, the kernel.

```console
$ scripts/sbx sh oci1 'uname -r'
6.1.155+
```

It's the same guest kernel we met in Part #5. But, a container image doesn't have a kernel (the whole point that makes it lightweight is that it shares the host kernel). So, it had to come from somewhere else. We'll see where in a moment, when we look at the template's manifest.

You now have a Debian container image running as a virtual machine inside a SPACE sandbox. But, is it doing anything? The image was supposed to run `python3`. Every process has its name in `/proc/<pid>/comm`, so you can search all of them.

```console
$ scripts/sbx sh oci1 'cat /proc/[0-9]*/comm | grep python || echo nothing'
nothing
```

As you can see nobody ran the image's command. So, we just have a Debian sandbox with Python installed sitting there and doing nothing. That's not very useful. Let's fix that next.

First, a few words about private images. The builder can pull public images out of the box. Private ones are limited to Amazon ECR repositories that whoever operates your SPACE cluster [explicitly allowed](https://space.docs.perplexity.ai/guide/configuration.html).

## 🚀 Start Your Server at Boot with `set_runtime()` 🚀

You could create the sandbox and then make another API call to start your server. It works, but every caller has to remember to do it, and the server isn't there until somebody does. It's better if the sandbox shows up with the server already running.

SPACE has a recipe step for that called `set_runtime`. You list up to 16 programs, and SPACE turns each one into a `systemd` service. You met those in Part #5. There's no special SPACE process manager to learn.

Why doesn't SPACE just convert an OCI image's `CMD` or `ENTRYPOINT` into a `set_runtime` app automatically? Most base images set `CMD` to an interactive shell or REPL, like `["python3"]` here or `["/bin/bash"]` in Ubuntu. Running that under `systemd` with no terminal would hit EOF and crash-loop on boot. Even for app images, `CMD` and `ENTRYPOINT` don't carry what a microVM startup service needs: an unprivileged user, a readiness probe, a startup timeout, or multiple services running side by side. Making startup apps explicit avoids all of that.

Let's see how it works. Here's a tiny web server that uses only the Python standard library. It returns a greeting, and `/ready` tells you it's up.

```bash
echo 'import json
import platform
from http.server import BaseHTTPRequestHandler, HTTPServer


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = {"ready": True} if self.path == "/ready" else {
            "hey": "Yeah, it works!",
            "python": platform.python_version(),
        }
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(json.dumps(body).encode())


HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()' > "$WORK_DIR/server.py"
```

The recipe takes files in Base64, a way to write any file as plain text. The `tr` command removes the line breaks some versions of `base64` add.

```bash
SERVER_B64=$(base64 < "$WORK_DIR/server.py" | tr -d '\n')
```

Now we'll build a second template, `py-http`, on top of `py-oci`. The first step copies the server and the last one declares it as a startup app. `set_runtime` always has to be the last step.

In production, you'd usually bake `server.py` into your own OCI image with a Dockerfile `COPY` and push it to a registry, so your SPACE recipe is just `from_oci_image` plus `set_runtime` with no `copy` step at all. Because SPACE's builder pulls from a registry rather than your local Docker daemon, we'll use a `copy` step on top of `py-oci` here so you don't have to push a custom image just to follow along.

```bash
echo '{
  "publish_tags": ["latest"],
  "recipe": {
    "metadata": {"description": "A small HTTP server that starts at boot"},
    "origin": {"from_template": {"base": "py-oci:latest"}},
    "steps": [
      {"copy": {"dest": "/opt/app/server.py", "inline_bytes_base64": "'"$SERVER_B64"'"}},
      {"set_runtime": {
        "schema_version": 1,
        "apps": [{
          "name": "http",
          "command": ["/usr/local/bin/python3", "-u", "/opt/app/server.py"],
          "user": "user",
          "working_directory": "/home/user",
          "startup_timeout_secs": 30,
          "readiness": {
            "type": "exec",
            "command": ["/usr/local/bin/python3", "-c",
              "import urllib.request as r; r.urlopen(\"http://127.0.0.1:8000/ready\", timeout=2)"]
          }
        }]
      }}
    ]
  }
}' > "$WORK_DIR/py-http.json"
```

The app has a name, a command and the user that runs it. The `readiness` part is a command that keeps running until it succeeds, which means the server is ready, or until 30 seconds go by. You'd normally use `curl` here, but the slim image doesn't have it. Python is right there, so we'll use Python.

Let's register the template and build it.

```console
$ admin templates -d '{"name": "py-http", "description": "HTTP server that starts at boot"}' | jq -r .name
py-http
```

```console
$ build py-http
{
  "state": "succeeded",
  "content_hash": "blake3:4b04282f3a5ff7dbd2d80938069e624faa1d2396c052348317ec92c7760e5afe",
  "error": null
}
```

Alright, time to check out our new `py-http` template with a fresh sandbox.

```console
$ scripts/sbx create web1 --template py-http:latest
creating sbx_01a2c944-9957-75c9-aa7a-c66aa883a6af...
sbx_01a2c944-9957-75c9-aa7a-c66aa883a6af
```

Now, we can access the server inside the sandbox. The `-c` flag lets you pass Python code directly on the command line.

```console
$ scripts/sbx sh web1 'python3 -c "import urllib.request as r; print(r.urlopen(\"http://127.0.0.1:8000/\").read().decode())"'
{"hey": "Yeah, it works!", "python": "3.15.3"}
```

The server was up before you asked. Let's see what `systemd` thinks about it. The service is called `space-runtime@http.service`, after the name of the app. In Part #5 we couldn't talk to the guest's `systemd` as a regular user, so we'll use `sudo`, which runs a command as root.

```console
$ scripts/sbx sh web1 'sudo systemctl show space-runtime@http.service -p ActiveState -p MainPID -p NRestarts'
ActiveState=active
MainPID=311
NRestarts=0
```

It's running as PID 311 and it never restarted. Let's kill it and see if it recovers. `systemctl kill` sends a signal to a service, and the `KILL` signal doesn't give the process a chance to object.

```console
$ scripts/sbx sh web1 'sudo systemctl kill -s KILL space-runtime@http.service'
```

No output. `systemd` waits 2 seconds before it restarts a crashed app, so give it a moment and ask again.

```console
$ scripts/sbx sh web1 'sudo systemctl show space-runtime@http.service -p ActiveState -p MainPID -p NRestarts'
ActiveState=active
MainPID=329
NRestarts=1
```

Yep. New PID, one restart, back in business. If the app keeps crashing, `systemd` gives up after 5 starts in 30 seconds. If it exits cleanly, `systemd` assumes it's done and leaves it alone.

If you want to see what's configured, SPACE leaves a readable copy of your declaration in the guest.

```console
$ scripts/sbx sh web1 'sudo head -8 /etc/space/apps/runtime.toml'
schema_version = 1

[[apps]]
name = "http"
command = ["/usr/local/bin/python3", "-u", "/opt/app/server.py"]
user = "user"
working_directory = "/home/user"
startup_timeout_secs = 30
```

By the way, the usual way to read a service's log is the `journalctl` command. You won't find it here. The Python image doesn't include it, and the guest bundle brings only what SPACE needs. That's the flip side of starting from a slim image. If you need it, you can just install it in a recipe step.

What happens when you build a third template on top of `py-http`? The server doesn't run during the build. SPACE keeps startup apps off in the builder VM, so they don't get in the way while you install things.

![](images/diagram-native-template-runtime.png)

There are 3 more things you should know before you put this to work:

- **Running doesn't mean ready.** The sandbox is `running` as soon as `spaced` answers. It doesn't wait for your apps. The server was up by the time I called it, but if yours takes a while to load, the client should retry.
- **Children inherit startup apps.** A template built from `py-http` starts the same server. If it has its own `set_runtime`, that one replaces the whole list. If you don't want any startup apps, use a `clear_runtime` step.
- **No secrets here.** A startup app doesn't get the environment variables or secrets you set for a specific sandbox. That's a good thing. SPACE can take a snapshot of a running VM and create many sandboxes from it, and you don't want them all to share a secret that was sitting in memory.

So, the image provides the files and `set_runtime` provides the processes. But, we still have to explain where the kernel came from.

## 🔗 What a Template Needs from the Worker 🔗

The word "runtime" is working overtime in this article. In `set_runtime` it means the programs that run inside the guest. It's also the name for the program that runs the guest itself, in our case Firecracker. From here on we're talking about the second one.

In Part #3 I told you to keep an eye on the `execution` block in the template's `manifest.json`. Let's finally look at it. The manifest is stored next to the template's disk, in a directory named after its hash in S3 (or compatible storage layer). You can use the `aws` command to list the directory, because the lab's object storage speaks the same protocol as S3. These are the lab's default credentials.

```bash
export AWS_ACCESS_KEY_ID=localadmin AWS_SECRET_ACCESS_KEY=localadmin-dev-secret
export AWS_DEFAULT_REGION=us-east-1 AWS_ENDPOINT_URL=http://127.0.0.1:8333
```

Let's list the `py-http` template's directory. `PRE` stands for prefix (S3's equivalent of a folder), `blake3:` is the hash algorithm, and the rest is the digest of the template's disk.

```console
$ aws s3 ls s3://templates/templates/py-http/
                           PRE blake3:4b04282f3a5ff7dbd2d80938069e624faa1d2396c052348317ec92c7760e5afe/
```

Let's copy the hash and print the manifest. The `-` tells `aws s3 cp` to dump the file to the terminal instead of saving it.

```console
$ HASH=blake3:4b04282f3a5ff7dbd2d80938069e624faa1d2396c052348317ec92c7760e5afe
$ aws s3 cp "s3://templates/templates/py-http/$HASH/manifest.json" - | jq .execution
{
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
      "version": "6.1.155",
      "digest": "sha256:e20e46d0c36c55c0d1014eb20576171b3f3d922260d9f792017aeff53af3d4f2",
      "format": "vmlinux"
    }
  ]
}
```

There's our kernel. It isn't in the image and it isn't on the template's disk. The template only says which one it needs, and the worker supplies it. The digest leaves no room for interpretation. It's not "some 6.1 kernel". It's this exact file.

If you go back to the `seed` manifest from Part #3, you'll find the same digest. `py-oci` got its kernel reference from `seed` and `py-http` got it from `py-oci`. Whatever you build on top of a template inherits its kernel.

What about the rest of the block? It depends on how the sandbox starts:

- **Cold boot** starts the guest from its disk. The worker must provide the same kernel, the same type of guest (Linux on x86_64) and the same kind of runtime. The Firecracker version may be different, so you can upgrade Firecracker without rebuilding all your templates.
- **Restore** continues from a VM snapshot, with a kernel that's already running in memory. The snapshot is tied to the software and hardware that produced it, so Firecracker has to understand its format, and the CPU has to be compatible too.

![](images/diagram-template-runtime-bindings.png)

There's one more check. `spaced` in the guest has to understand the SPACE services on the worker. The template's `metadata.json` records the `spaced` version it was built with (`0.8.4` in this case) and a compatibility family (`0.8`), so SPACE can tell if the two sides speak the same language.

You can also bring your own kernel. A template built from scratch can name a kernel by version and SHA-256 digest, and every template built on top of it inherits that choice. The catch is that this exact kernel has to be installed on every worker that runs those templates. Most people never need it.

Let's clean up. Keep the templates and delete the sandboxes.

```console
$ for name in oci1 web1; do scripts/sbx rm "$name"; done
deleted sbx_01a2c944-6f19-7082-a9b8-3ecf36cbc479
deleted sbx_01a2c944-9957-75c9-aa7a-c66aa883a6af
```

## ⏭️ What's Next ⏭️

- **#7–8:** We'll explore a worker node and then pick apart one running sandbox.
- **#9–12:** We'll meet the control plane and see how SPACE tracks state, picks workers and keeps sandboxes ready.
- **#13–14:** We'll follow creation and restore from the API to a working guest.
- **#15–16:** We'll drain a worker and replace a group of nodes without leaving anybody's state behind.

## 🏠 Take Home Points 🏠

- You can turn a container image into a SPACE template. It keeps its distribution, packages and files.
- SPACE adds what a VM needs and an image doesn't have: `systemd`, `spaced` and a standard user.
- `ENTRYPOINT` and `CMD` are ignored. Use `set_runtime` to say what starts at boot.
- Startup apps are regular `systemd` services. They restart when they crash, but a running sandbox doesn't mean your app is ready.
- The kernel comes from the worker node. The template records exactly which one it needs.
- A cold boot can use a different Firecracker version. A restore is much pickier.

If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python:

📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)

🇳🇴 På gjensyn, venner! 🇳🇴
