# Blog post topics


## This time it's different

Historically, when new technology rolled in it displaced some existing jobs, but humans as a species always found new jobs to do. The big debate is if this time it's different. Spoiler alert - it is.

AI is or very soon will be better than humans at everything. If you doubt that then we have a whole other discussion on our hands.

It all boils down to Jevon's paradox. The more efficient a technology becomes the more it is used. If AI augments humans capabilities, so each human is orders of magnitude more productive then it actually means that companies have incentive to hire even more humans that can take advantage of AI and be super productive. It also makes sense that each such human wizard wielding AI agents and generating unforetold treasures will be highly compensated.

Here is my hot take - No!

Whatever human insight, orchestration, judgment, taste, creativity, and empathy that is required to do a job today will be done better by AI in the near future. 

The HITL (human in the loop) is already a major friction point in many jobs. The more efficient AI becomes the less humans are needed to do the same job. 

The hand waving argument is that humans will be pushed higher and higher in the abstraction stack and will be able to multi task and work on multiple projects using teams of agents.

This is all true. Augmented humans can do all that

OK, I can hear you quoting the dude from the mythological [Big Lebowski](https://www.youtube.com/watch?v=4LGX8TbvGew): "Yeah, well, you know, that's just, like, uh, your opinion, man."

Very true. It is just my opinion. However, I base it on very concrete progress in my field of software engineering, and I'm pretty sure that the same forces apply to any field.

So, let's break it down. What does a software engineer's job entail, how much of it can be done by AI, what does it take for AI to do the things I do today? When that happens, what higher-level role can I switch to?



















## You are worthless

You are worthless. You and me both. You me and everyone else are worthless. AI is better than all of us at everything! OK, maybe not today. but in a year or two


It's a unique situation. Jevon's paradox applies to AI too. But, what is the 10% that requires a human judgment? AI can reason better than humans (Gold at math olympiad), it can search and synthesize data better than humans, it is more creative (just ask it for 10 ideas on anything), it can even be more emphatic, patient and adopt its communication style to each human (see growth in AI companions).

So, I agree that new kind of jobs will be created, but who is better to perform these jobs? humans or AI?

Even today's AI agents can perform better than humans if you just give them access to the data and tools and systems in many jobs (see GDPEval).

The last moat of humans is trust and control, in case the AI hallucinates or gets out of control and you need a human to notice and remediate the situation. The so-called human in the loop. But, again AI will be better at that as well. This is not a case of the fox guarding the henhouse as you may think. You can have a separate AI (separate context window, separate model) guard the acting AI. You can have a quorum of multiple AIs vetting each action of current AI. It will be  much more reliable than human review and approval.

When you realize that AI will keep improving exponentially then the days of human labor are numbered regardless of how many new jobs are created.


## 2037

Comedy club where AI standup comedian is making fun of humans worrying about C timestamp wrapping around when AI agents
translated all C code to Rust in March 2027 and by May 2027 replaced all operating systems with new ΩS (Omega System).

## AI Agents are people (at the moment)

If you recall I claimed not too long ago that AI agents are not real, so how come I recognize them as people. That
appears to be the mother of all 180s. Unless... I believe that people are not real, which to a certain degree I am! But,
there is another possibility which can reconcile all three claims:

- AI agents are not real
- AI agents are people
- People are real

By slightly modifying the third claim to be *Some* people are real. So, you, me and Arnold Schwarzenegger are real (I
think), but AI agents are not real. Lots of other unreal people like fictional characters, imaginary friends and
ghosts (this is open to debate by some real people).

Ok. With that almost completely irrelevant side quest out of the way let's see why AI agents are people. First, remember
that what we call agents are actually a bundle of system prompts and tools provided to some LLM to actually do stuff.
So, we need to look at LLMs and what makes them people. Well, there a bunch of good reasons:

1.Pre-trained on human data
2.Post-trained by humans (RLHF)
3.Perform RAG (retrival augmented generation) on human data
4.Conduct conversations with humans
5.Most importantly they behave like humans (when interacting with humans)

All, but the last one will change. LLMs will be trained more and more on synthetic data or public real data that itself
was generated by LLMs. The post-training will be done by other models that better reflect human-ess (if you don't buy
that, just wait). The RAG will be done on AI generated content and AI agents will hve many more interactions with other
AI agents than with humans.

But, when talking to humans they will continue to present themselves as humans because that's what is optimal for the
human users.

OK. Cool story, bro. What your point?

Alright, let's focus on AI coding agents at the beginning of 2026 (with the pace of progress it's super important to
qualify every statement with the date). They behave like excited and super-motivated human interns. They'll hapilly stay
up all night and generate mountains of code. But, their judgment will be faulty. They'll miss the big picture. They'll
perform tasks partially. They will not exercise best practices and overall in a big project they can cause a lot of
problems without supervision.

So, are we just waiting for better models? Nope. We can teach the young intern, by providing the agents proper access to
architecture docs, establishing workflows and guardrails and enabling the agents to learn from the accumulated body of
knowledge.

## Rust is a Mad Genius - Intro

Rust is the best language ever. These are fighting words. I know. Alright, let's narrow the scope a bit and say that Rust is the best language for building robust systems software for experienced software engineers. Rust is a mad genius. It is a language that is designed to be safe, fast, and concurrent. It is also language that is designed to be ergonomic.

This is the genius part. The mad part or I should rather say the maddening part is that it has some properties that can drive you crazy such pedantic compiler errors, the the ownership model, long compile times and huge binaries.

On top of that it's stellar design make for a very steep learning curve.

In this series of posts I will explore the design of Rust by comparing it to other languages and why it's a great languages for use with AI agents.

Just to give you a taste of what's to come, let's see how many high-level concepts and design patterns are involved in handling errors with Rust. We'll do the deep dive in the next post, but here are three valid ways to fetch a web page with proper error handling:

```rust
use reqwest::blocking::get;
fn fetch_page(url: &str) -> Result<String, reqwest::Error> {
    let response = match get(url) {
        Ok(resp) => resp,
        Err(e) => return Err(e),
    };
    let body = match response.text() {
        Ok(text) => text,
        Err(e) => return Err(e),
    };
    Ok(body)
}
```

```rust
use reqwest::blocking::get;

fn fetch_page(url: &str) -> Result<String, reqwest::Error> {
    let response = get(url).ok_or_else(|| reqwest::Error::new(reqwest::StatusCode::INTERNAL_SERVER_ERROR, "Failed to fetch page"))?;
    let body = response.text().ok_or_else(|| reqwest::Error::new(reqwest::StatusCode::INTERNAL_SERVER_ERROR, "Failed to read response body"))?;
    Ok(body)
}
```

```rust
use reqwest::blocking::get;

fn fetch_page(url: &str) -> Result<String, reqwest::Error> {
    let response = get(url)?;
    let body = response.text()?;
    Ok(body)
}
```



## Rust is a Mad Genius - Error Handling 

Explain Rust's error handling philosophy and how it differs from other languages. Discuss the use of `Result` and `Option` types, pattern matching, and the importance of explicit error handling in building robust applications.

Especially compare to Go's error handling philosophy and how it differs from Rust's. Discuss the use of `error` type, multiple return values, and the importance of explicit error handling in building robust applications.

Cover my rejected proposal for Go 2 error handling:
https://gist.github.com/the-gigi/3c1acfc521d7991309eec140f40ccc2b


## Explore pi.dev

The minimal agentic harness

https://pi.dev

(pi.dev doubles as the first testing ground for the [dictator] voice-mode project below.)

## Dictator - a general-purpose local voice mode for the focused app

Build **dictator**: a standalone Rust program that turns speech into keystrokes for whatever app currently holds keyboard focus. It isn't tied to any one app. Hold a hotkey, talk, and the transcribed text is injected into the focused window. It's a local, focus-aware dictation layer that lives outside every app instead of being baked into one.

The premise is that voice input shouldn't be a per-app feature. Most tools don't have it, and the ones that do each reinvent it. dictator does it once, at the OS level, so any program that accepts typed input gets voice for free. Terminal AI coding agents are the sweet-spot use case, since you're already describing intent in prose most of the time.

Repo: https://github.com/the-gigi/dictator

### The all-Rust pipeline (callback to Auto Web Login)

Everything lives in one self-contained Rust binary, no Hammerspoon and no shell glue. This is a callback to [Auto Web Login Part 4](https://github.com/the-gigi/auto-web-login), where I already used the `enigo` crate to simulate mouse and keyboard input from Rust to defeat a JavaScript-hostile password form. `enigo` is exactly the primitive dictator's inject step needs, so part of it is already written in spirit.

Each stage maps to one maintained crate:
- **Global push-to-talk hotkey** with `global-hotkey`. Its `HotKeyState::Pressed` / `Released` events give real hold-to-talk (key-up matters, which is why a keydown-only daemon like skhd can't do this cleanly). `hotkey-listener` wraps it in an even simpler PTT API.
- **Mic capture** with `cpal` (cross-platform audio input) writing a WAV via `hound`. Shelling out to `sox` is a fine first step before going pure-Rust.
- **Local speech-to-text in-process** with `whisper-rs` (Metal feature for GPU on Apple Silicon). The model runs inside the binary, so there's no external process to spawn and no stdout to parse.
- **Injection** with `enigo`: `enigo.text("...")` types straight into the focused window, or pair `arboard` (clipboard) with a synthetic Cmd+V for long transcripts.

Design call worth stating up front: inject the text but don't auto-press Enter. Voice transcription makes mistakes, so leave the final keystroke to the human. That single choice is the difference between a toy and something usable.

### Testing grounds

pi.dev is the first proving ground, precisely because it's a minimal terminal harness with no built-in voice. But dictator is app-agnostic, so the post tests it against a spread of terminal AI coding agents to prove the focus-injection approach generalizes:
- **pi.dev** - the minimal harness, first target
- **Claude Code** - Anthropic's CLI agent
- **Codex** - OpenAI's CLI agent
- **OpenCode** - the open-source alternative

Same binary, four apps, zero per-app configuration. That's the whole pitch.

### Why it's a good Rust learning project

It exercises the three things that trip up Rust beginners, all in the service of a tool you'd use daily. The `cpal` audio callback runs on its own thread and pushes samples into a buffer the main thread reads, which forces `Arc<Mutex<Vec<f32>>>` and teaches shared-state-across-threads for real. The hotkey thread signaling start/stop to the recorder thread is a natural `std::sync::mpsc` channel, teaching `Send` / `Sync` and share-by-communicating. And `whisper-rs` is a safe wrapper over a C++ library, so you see how Rust boxes `unsafe` at the FFI edge without writing the `unsafe` yourself. Ownership, concurrency, and FFI in a few hundred lines.

### The hard parts and the escape hatch

On macOS the global hotkey / event tap wants the main thread's CFRunLoop while recording runs off-thread, plus three permissions (Microphone, Accessibility, Input Monitoring). Expect permission whack-a-mole on first run. If the event-loop plumbing fights back, a fallback is to let Hammerspoon own the hotkey and shell out to a smaller Rust binary that only does whisper plus inject. This ties into a recurring [Auto Web Login] theme: reach for a small Rust binary when OS automation gets stubborn.

For comparison, off-the-shelf tools already do focus-aware dictation: VoiceInk (open source, local), superwhisper, and MacWhisper run whisper locally, while Wispr Flow does it in the cloud. dictator's angle is that building it yourself is a few hundred lines of Rust, fully local, and you own every part of the pipeline.

Crates to reference: `enigo`, `global-hotkey` / `hotkey-listener`, `cpal`, `hound`, `whisper-rs` (or `whisper-cpp-plus` for streaming + VAD), `arboard`.

## Python concurrency

- asyncio
- threading
- multiprocessing
- concurrent.futures
- concurrent.interpreters

## Python-ish languages

- Cython
- PyPy
- Mojo
- Interoperability with CPython
- honorable mention - Nuitka

## AI-6

Implement k8s-ai in Golang and/or rust with only MCP support.

## Dynamic MCP

https://www.philschmid.de/mcp-cli
[Anthropic Tool Search Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)
https://code.claude.com/docs/en/mcp#scale-with-mcp-tool-search
ENABLE_TOOL_SEARCH in https://code.claude.com/docs/en/settings

## Kubectl Deep Dive

A new series exploring Kubernetes through the lens of kubectl. Assumes the reader knows
kubectl basics. Focus on interesting, less-common, or commonly misunderstood corners.
All posts run on local kind clusters.

- #01 Be KinD — kind setup, single-node and multi-node clusters (in progress)
- Talking to the raw Kubernetes API: `kubectl proxy`, `kubectl get --raw`, `curl`
- Server-side apply vs client-side apply, field managers, conflicts, force
- How does `kubectl port-forward` actually work? (SPDY/websocket internals)
- Watches, `kubectl wait`, and why `--wait` beats `sleep`
- Multi-cluster magic with vcluster
- Stdin manifests: `echo '<manifest>' | kubectl apply -f -`
- `kubectl plugins` and the krew ecosystem
- JSONPath, custom-columns, go-template: output sorcery
- `kubectl explain` and the live OpenAPI schema
- `kubectl debug`: ephemeral containers, node debug, copy-pod-and-modify
- `kubectl proxy` vs `kubectl port-forward`
- Discovery: `api-resources`, `api-versions`, shortnames, categories
- Dry-run modes: `--dry-run=client` vs `=server`
- The three flavors of `kubectl patch` (strategic merge, JSON patch, merge patch)
- `kubectl auth can-i` and `--as` impersonation
- kubeconfig mechanics: `KUBECONFIG` merging, contexts/users/clusters as separate objects
- `kubectl cp` internals (it shells out to `tar`)
- `kubectl events` (the dedicated command) vs `get events`
- `kubectl exec` internals: SPDY/websockets, TTY allocation
- Field selectors vs label selectors and their server-side limits
- `kubectl diff` and how it uses the SSA machinery
- `kubectl edit`: `$KUBECTL_EDITOR`, the temp-file dance, silent no-ops

## Pause and Resume Kubernetes Pods

## Kubernetes Node Group Architecture

## Kubernetes Leader Election

## Kubernetes Resource Fine-tuning

## Kubernetes Hot Take - CRDs are Considered Harmful

High-cardinality CRDs and the operators that manage them are bad news for large-scale clusters.
They pile pressure on the API server (watches, list/relist storms, etcd object counts) and end up
treating Kubernetes as a general-purpose database, which it isn't. For your own internal systems,
a real DB is almost always the right home for that state.

Where CRDs *do* shine: publishing lifecycle logic for products you want others to install and run
in their own clusters (operators as a distribution mechanism). The CRD is a contract for an
ecosystem, not a substitute for `CREATE TABLE`.

- API server / etcd pressure from high-cardinality CRs
- Watch fan-out and resync costs
- "Everything is a CRD" vs. "the right tool is a DB"
- When CRDs are the right answer: shipping operators to other people's clusters

## Configuration Files Considered Harmful (Sort of)

There is nothing like a good "<Blank> is considered Harmful" essay to exasperate the unwashed masses of anguished
software engineers toiling over their keyboards.

????

- Using direct Programming language structures
- Embedding configuration
- Hybrid (overrides)
- Dynamic configuration
- Env vars and command-line args

- Dishonorable mention - JSON as config

When config files shine.

## Mastering Docker

- Small images
- Minimal layers
- CMD and/or ENTRYPOINT
- shell vs. exec

https://www.docker.com/blog/docker-best-practices-choosing-between-run-cmd-and-entrypoint

## direnv - Per-Directory Environment Magic

Automatically configure your shell environment when entering a directory. Examples: switching gh accounts per repo (`GH_TOKEN`), activating Python venvs, setting cloud project/region, loading secrets, configuring tool versions. How .envrc works, security model (allowlisting), integration with shell and editors.

## AppleScript vs. JXA

## Prompt Engineering (the old kind)

https://github.com/the-gigi/dotfiles/blob/master/components/prompt.sh

https://github.com/the-gigi/dotfiles/blob/master/rcfiles/.p10k.zsh

## The CLI is the API

Especially for AI agents

- kubectl
- aws
- gcloud
- az
- psql

## Fuzz-Emoji - Polyglot Fun

- Python
- Golang
- Rust

## Fuzz-emoji in the cloud

- AWS Lambda
- Google Cloud Functions
- Azure Functions

## Knative functions

Fuzz-emoji in Kubernetes

## Free as in Tier

Already implemented on Cloudflare stack: 
- https://github.com/the-gigi/free-as-in-tier

Explore other cloud providers and their free tiers.
- https://cloud.google.com/free/docs/free-cloud-features#free-tier
- 

## Bazel Cache Cleanup for Git Worktrees

TIL: git worktrees take up a LOT of disk space in bazel cache. Each worktree gets its own workspace cache, and these can
accumulate when worktrees are deleted without cleaning up the cache.

### Checking Bazel Cache

```bash
# List all bazel workspace caches and their source paths
for dir in /private/var/tmp/_bazel_gigi/*/; do
  if [[ -f "${dir}DO_NOT_BUILD_HERE" ]]; then
    workspace=$(head -1 "${dir}DO_NOT_BUILD_HERE" 2>/dev/null)
    size=$(du -sh "$dir" 2>/dev/null | cut -f1)
    echo "$size: $workspace"
  fi
done
```

### Identifying Orphan Caches

Orphan caches are workspace caches where the original directory no longer exists:

```bash
# Find orphaned bazel workspace caches
for dir in /private/var/tmp/_bazel_gigi/*/; do
  if [[ -f "${dir}DO_NOT_BUILD_HERE" ]]; then
    workspace=$(head -1 "${dir}DO_NOT_BUILD_HERE" 2>/dev/null)
    if [[ ! -d "$workspace" ]]; then
      size=$(du -sh "$dir" 2>/dev/null | cut -f1)
      echo "ORPHAN ($size): $workspace -> $dir"
    fi
  fi
done
```

### Cleanup Strategy

1. `delete-worktree` script + `/delete-worktree` Claude command
   - Deletes the git worktree
   - Deletes the branch
   - Cleans up the associated bazel workspace cache

2. Periodic cleanup of orphaned caches
   - Run the orphan detection script periodically
   - Safe to delete - no rebuild cost for deleted worktrees

## PEP Talk Series Backlog

- PEP 750 - Template Strings (Python 3.14)
- PEP 703 - Making the GIL Optional (free-threaded Python)
- PEP 684 - Per-Interpreter GIL
- PEP 572 - Assignment Expressions (walrus operator)
- PEP 718 - Subscriptable Functions

## Python f-strings

Explore the recent innovations like comments, str(), repr() and ascii() and async
https://docs.python.org/3/reference/lexical_analysis.html#f-strings

Compare to other languages

| Language                  | Equivalent to Python f-string      | Syntax Example                       | Example Output |
|---------------------------|------------------------------------|--------------------------------------|----------------|
| **C/C++**                 | `sprintf` or `std::format` (C++20) | `std::format("Hello, {}!", name);`   | `Hello, Gigi!` |
| **Java**                  | `String.format`                    | `String.format("Hello, %s!", name);` | `Hello, Gigi!` |
| **JavaScript/TypeScript** | Template literals                  | `` `Hello, ${name}!` ``              | `Hello, Gigi!` |
| **Go**                    | `fmt.Sprintf`                      | `fmt.Sprintf("Hello, %s!", name)`    | `Hello, Gigi!` |
| **Rust**                  | `format!` macro                    | `format!("Hello, {}!", name);`       | `Hello, Gigi!` |
| **Ruby**                  | String interpolation with `#{}`    | `"Hello, #{name}!"`                  | `Hello, Gigi!` |
| **C#**                    | String interpolation with `$`      | `$"Hello, {name}!"`                  | `Hello, Gigi!` |


## AI Agents in the Docker ecosystem

https://www.docker.com/blog/run-claude-code-with-docker/?utm_source=tldrdevops

## Kubernetes MutatingAdmissionPolicy — CEL-Based Pod Mutation Without a Webhook Server

K8s 1.32+ ships a new resource type, `MutatingAdmissionPolicy`, that lets you write pod-mutation rules in pure CEL (Common Expression Language) without deploying a webhook server. No TLS, no Deployment, no `caBundle` dance — just a policy object and a binding.

Real-world use case from SPACE: a repeatable rollout smoke-test needs a small batch of "smoke" sandbox pods to tolerate an isolation taint and carry a specific nodeSelector, while regular user-create pods remain unaffected. A `MutatingAdmissionPolicy` bound to the `sandboxes` namespace with a CEL match expression on a pod label does this in ~20 lines of YAML.

Contrast with the traditional path (full webhook server + cert-manager + `MutatingWebhookConfiguration` registration) and show why CEL-based mutation is the right default for simple in-cluster policies.

Cover:
- The `MutatingAdmissionPolicy` + `MutatingAdmissionPolicyBinding` API shape
- CEL match conditions and mutation expressions (`applyConfiguration` with JSON patch)
- Scoping to a namespace, label selector, or specific resource
- Feature availability: alpha in 1.32, GA in 1.?? — check the gate name and how to enable it on EKS
- When to still use a full webhook (complex mutation logic, cross-resource decisions, non-CEL languages)

## AG-UI - Agentic UI Generation

Explore AG-UI for agent-driven UI generation. How agents produce UIs dynamically, the protocol/spec, integration patterns, and where it shines vs. traditional templated UIs.

## MCP Apps - Interactive UIs Served by MCP Servers

MCP grew from a data/tool protocol into an application-delivery protocol. With MCP Apps an MCP server returns not just text/JSON, but a real interactive UI the host (ChatGPT, Claude, etc.) renders inline in a sandboxed iframe — and that UI can call back into the server's tools. The framing: plain MCP is "model ↔ tools"; MCP Apps is "model ↔ tools ↔ a UI surface the user drives directly," with the server now owning a slice of the frontend.

What firmed up (verify dates/numbers at write time — this moves fast):
- **Released 2026-01-26 as the first official MCP extension** — not a proposal anymore. The previously-parallel efforts (Anthropic's community proposal + OpenAI's Apps SDK) **converged into one standard**, co-authored by Anthropic + OpenAI core maintainers and the MCP-UI community working group (Ido Salomon & Liad Yosef).
- **SEP-1865**. Spec lives in its own repo `modelcontextprotocol/ext-apps` (spec dated 2026-01-26), not the core spec repo.
- UI resources use the **`ui://`** URI scheme, MIME type **`text/html+mcp`**; a tool links to its UI template via the **`_meta`** field; UI↔host talk over standard MCP JSON-RPC across a postMessage bridge.
- Security: mandatory iframe sandboxing, pre-declared templates, auditable messages, user consent.
- Still in flux: protocol discrepancies between MCP Apps and OpenAI's Apps SDK being reconciled (ext-apps #201) — same lineage, not yet byte-for-byte identical.

Angle / concrete demo: extend the quote MCP server from the "Custom MCP Server Architecture" talk (`~/git/summit-ai-mcp-demo`) into an MCP App — a `ui://` resource that renders the quote as a styled card with a "new quote" button that calls `get_quote` again. Shows the jump from "tool returns text" to "tool returns a live widget." Tie-in to the related [AG-UI] and [Dynamic MCP] topics, and to the security/sandboxing tension (untrusted server-supplied HTML/JS).

Sources:
- https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/
- https://github.com/modelcontextprotocol/ext-apps/
- https://github.com/modelcontextprotocol/modelcontextprotocol/pull/1865
- https://developers.openai.com/apps-sdk/concepts/mcp-server

## Career Advice to Software Engineers (in the Age of AI)

What does a software engineer do when AI might do every SWE task better than any human within a year or two? Honest framing: it's genuinely hard to say. It's possible AI handles all SWE tasks better than any human as early as the end of this year, given a couple more model generations and a proper harness. The open question isn't capability, it's role: do human SWEs become redundant, or does the human role get elevated to managing fleets of AI SWE agents?

The key insight is that capability and adoption are two different curves. Even when AI *can* replace humans in a role (SWE included), adoption takes years. It lands first at the most innovative companies and brand-new companies, and trails everywhere else. So "AI can do it" and "your job is gone tomorrow" aren't the same statement.

The one thing that's clear: the SWEs who survive and flourish are the ones who embrace AI and become 10x-100x more productive with it. Not the ones who wait to see how it shakes out.

- Capability curve vs. adoption curve: why "AI *can* do X" lags "X is automated in practice" by years
- Redundant vs. elevated: the fork between "no humans needed" and "humans manage fleets of agents"
- Where it hits first: innovative companies and new companies, then everyone else
- The survivor profile: embrace AI, become 10x-100x more productive, don't wait
- Counterpoint / tie-in to [You are worthless] - is "elevated to managing agents" a real moat or a transitional comfort?
- What's the concrete advice? Skills to build now, habits to drop, how to actually get to 10x

## The Phantom Pods That Guard a Node's Secret Resource (KUDD)

Sometimes CPU and memory aren't what actually limits how many pods a node can hold. There's a scarcer resource in play, one the kubelet knows nothing about, and if a pod lands on a node that's already exhausted it, the pod doesn't run. It gets scheduled and then dies at startup with a resource-exhausted error, which is the worst of both worlds: the scheduler thought there was room, the pod churns, and the user waits for nothing.

The fix is a trick that feels almost like sleight of hand. You teach the scheduler to count the invisible thing by advertising it as a custom "extended resource" on the Node's `.status.capacity`. Then every pod that consumes one of these hidden units carries a resource request for exactly `1` of it. The pods themselves do nothing with that number; the request is pure bookkeeping, a token the pod holds so the scheduler stops packing once the node's declared supply runs out. A pod that requests a resource it never touches, sitting there as a placeholder for something the pod represents but isn't. That's the mystery to unfold slowly in the post.

The mechanics are the real content, and they're genuinely tricky:
- **Extended resources vs. everything else.** How opaque integer / extended resources differ from CPU/memory (whole numbers only, no overcommit, request must equal limit) and why that constraint is exactly what you want for a hard per-node cap.
- **Writing to a Node you don't own.** The kubelet owns `.status`, and it rewrites standard resources on every heartbeat. To add your own field and have it survive, you server-side-apply to the `/status` subresource with a dedicated field manager and `force`, so your extended resource coexists with the kubelet's and persists across status refreshes. This is the part everyone gets wrong first.
- **Who computes the number.** A small per-node controller sets the cap. Cover both flavors: a static operator-configured ceiling vs. a dynamically computed one, and the tradeoffs.
- **Scheduler behavior.** Show that once `sum(requests) == capacity`, the node is full for that resource even if CPU/mem are 90% idle, and how `kubectl describe node` surfaces the custom resource under Capacity/Allocatable/Allocated.
- **The failure mode you're preventing.** Contrast with the naive approach (let the pod schedule anywhere, fail at boot) and quantify the churn cost.

Tie-in to the max-pods-per-node / ENI density angle: the usual story is "network/IP is the real ceiling, not CPU." This is the generalization: *any* finite node-local pool (a warm pool of pre-provisioned somethings, a license count, a device slot) can be the true bottleneck, and extended resources are how you make the scheduler respect it. Demo on kind with a toy controller that advertises `example.com/widgets: 4` on each node and a Deployment whose pods each request one, then scale past capacity and watch pods go Pending with `Insufficient example.com/widgets`.

**Why run this on Kubernetes at all, instead of just managing a fleet of instances directly?** This is the objection worth confronting head-on, because at first glance the whole thing looks like fighting the platform. If the real unit of work is a heavyweight thing pinned to a machine, and you're already writing a per-node controller and a custom capacity resource, why not skip Kubernetes and run your own scheduler over a raw pool of EC2/GCE instances? The honest answer is that you'd be rebuilding a large chunk of Kubernetes badly. What you get by staying on the node:
- **A scheduler you don't have to write.** Bin-packing, affinity/anti-affinity, taints/tolerations, spread constraints, priority and preemption are all real, subtle, and already there. The extended resource plugs your one exotic constraint into that existing machinery instead of reimplementing placement from scratch.
- **One control plane, one API.** The workload is a Pod. It gets the same `kubectl`, the same RBAC, the same events, logs, metrics, and lifecycle hooks as everything else. Your on-call already knows how to inspect it. A bespoke fleet manager is a second control plane with its own auth, its own audit story, its own 3am failure modes.
- **The reconcile loop is free.** Node dies, pods reschedule. Controller crashes, it resumes from cluster state, not from an in-memory fleet map you have to persist and recover yourself. Self-healing is the default, not a feature you build.
- **The ecosystem comes along.** Autoscalers, network policy, service mesh, secrets, admission control, cost tooling, GitOps. Everything that already speaks Pod works on your workload for free.
- **Draining, cordoning, rollouts.** Blue/green node rollouts, graceful eviction, disruption budgets are solved primitives. On a raw fleet you re-invent every one of them.

The counter-case, stated fairly so the post isn't a puff piece: if the workload is truly monolithic (one giant thing per machine, no packing, no sharing), Kubernetes is mostly overhead and a thin fleet manager might genuinely be simpler. The K8s bet pays off precisely when you want to *pack* these units, mix them with ordinary workloads on shared nodes, and inherit the whole operational toolbox. The extended-resource trick is what makes packing safe once you've taken that bet.

Keep it mysterious in the intro: open with a node that has tons of free CPU and memory but flatly refuses to schedule the next pod, and let the reader wonder what's blocking it before revealing the phantom resource.

## In-Place Blue/Green Node Rollout (KUDD)

You need to replace every node in a cluster: new AMI, new kernel, bigger instance type, a CNI upgrade that only takes on fresh boot. The stateless answer is boring, cordon and drain and let Deployments reschedule. The interesting problem is doing it *in place*, inside one live cluster, with zero downtime, when the workloads aren't cattle you can kill freely. That's the post.

"In-place blue/green" means you don't spin up a second cluster and cut DNS over. You stand up a green set of nodes right beside the blue set in the same cluster, migrate the running workloads across, then delete blue. The whole dance is orchestrated with primitives Kubernetes already gives you, and the trick is wiring them together so a pod lands on green and never accidentally drifts back to blue.

The mechanics, which are the real content:
- **Cohorts via label + taint.** Give each generation a cohort label (say `rollout-cohort=green`) and a matching `NoSchedule` taint. Blue nodes carry the old cohort, green the new. Nothing schedules onto green until a pod both tolerates green's taint and carries node affinity selecting green's label. This is how you steer placement precisely instead of hoping the scheduler picks right.
- **Required affinity + toleration as a matched pair.** Show why you need *both*: the toleration lets the pod onto tainted green nodes, the required node affinity forbids it from landing anywhere else. One without the other leaks pods onto the wrong cohort.
- **Cordon then drain the blue side.** Standard, but cover the sharp edges: PodDisruptionBudgets gating eviction, `--ignore-daemonsets`, terminationGracePeriod, and what actually happens to a pod mid-eviction.
- **The stateful wrinkle, which is where it gets hard.** For a long-lived workload you can't just delete the pod and let a controller recreate it somewhere fresh, because the state would be lost. The migration becomes suspend the workload, snapshot its state to remote storage, then recreate it on the green cohort and restore. Cover the source-node affinity trick: while a workload is suspended you can *prefer* its original node so a quick resume stays local, then drop that preference once it has to move for real.
- **Draining a stateful pod safely** without a ReplicaSet to catch it: the controller doing the rollout owns the suspend/restore lifecycle, the drain just triggers it.
- **Tear-down and the point of no return.** Once green holds everything, delete the blue node group. Cover how to verify green is truly drained-of-nothing before you pull the trigger, and how to roll back if green misbehaves partway (you still have blue until the last step, that's the whole safety argument for blue/green over rolling).

Contrast with the two alternatives so the reader knows when to reach for this:
- **Rolling node upgrade** (managed node group rolls one node at a time): simpler, but no clean rollback and workloads bounce repeatedly as the roll marches through.
- **Whole-cluster blue/green** (new cluster, migrate, DNS cut): maximum isolation, maximum cost and complexity, and stateful migration across clusters is a nightmare.
- **In-place blue/green** sits in the middle: one cluster, one control plane, atomic-ish cutover, real rollback, at the cost of running double node capacity during the overlap.

Tie-ins: the cohort taint/toleration machinery is the same primitive family as the [MutatingAdmissionPolicy] smoke-test topic and the [phantom pods] extended-resource topic (all three are "teach the scheduler something it doesn't know by default"). Demo on kind: two node pools labeled blue/green with taints, a workload pinned to blue, then run the cohort flip and watch pods migrate green-ward while a control pod stays put.

## Local Cloud Emulators After the LocalStack Paywall

LocalStack's Community edition sunset in March 2026: basic local AWS emulation now needs a `LOCALSTACK_AUTH_TOKEN` and the last free release is frozen (no more security updates). That broke a lot of CI pipelines, dev loops, and `terraform validate` workflows that quietly depended on "spin up S3/DynamoDB/SQS locally for free." Time to survey what's left.

The hook: local emulation is one of those things you don't think about until the free tier vanishes, and it turns out the landscape is way more fragmented than "just use LocalStack." The AWS story got a fresh free option overnight; GCP and Azure never had a single LocalStack-shaped tool and instead ship a pile of per-service emulators.

**AWS — the new free contender:**
- **Floci** (`floci.io`, `github.com/floci-io/floci`) — the reason to write this now. Free, open-source, Quarkus native binary, drop-in on port 4566 (same as LocalStack, so `AWS_ENDPOINT_URL` swaps with zero code changes). Claims ~24ms cold start vs LocalStack's ~6s, 68 services incl. S3/DynamoDB/SQS/SNS/Lambda/IAM/STS/KMS/Step Functions/CloudFormation/EventBridge/CloudWatch/Secrets Manager/SSM/Cognito. Java-ecosystem origin but endpoint-compatible with any SDK.
- **moto** — Python, in-process mocking, great for unit tests, less so for a running-service dev loop.
- **MinIO** — *don't reach for it anymore.* Community console gutted May 2025, repo archived "NO LONGER MAINTAINED" Feb 12 2026; the GUI now lives only in the paid AIStor. The obituary is itself worth a paragraph as a second "free tier died" data point alongside LocalStack.
- **S3-compatible object stores that filled the MinIO vacuum** — the real successor slot. **RustFS** (Rust, explicit MinIO drop-in, same API surface, MIT/Apache), **Garage** (Deuxfleurs, tiny, geo-distributed, self-hosting darling), **SeaweedFS** (fast, also does POSIX/FUSE). These are the "S3 locally, forever free" answer now that both LocalStack and MinIO pulled the ladder up. Worth a fidelity note: these emulate the S3 *API*, not the rest of AWS.
- **LocalStack itself** — still exists, still the widest coverage, just no longer free for the community path. Fair to cover the paid tiers as the "you get what you pay for" baseline.

**GCP — no single tool, a per-service kit:**
- `gcloud beta emulators` — official emulators for Pub/Sub, Firestore, Datastore, Bigtable, Spanner.
- Firebase Local Emulator Suite (Auth, Firestore, Functions, Realtime DB, Storage).
- `fake-gcs-server` — third-party GCS emulator.

**Azure — also per-service:**
- **Azurite** — official Blob/Queue/Table storage emulator (the old Storage Emulator's successor).
- **Cosmos DB emulator** (Linux container now, not just Windows).
- Azure Functions Core Tools for local function runs.

Angle: (1) why local emulation matters (fast feedback, offline dev, cheap CI, no cloud bill for tests), (2) the LocalStack paywall as the forcing function, (3) fidelity vs. speed vs. coverage tradeoffs — an emulator is never the real cloud, and knowing where it lies to you (IAM enforcement, eventual consistency, quotas, region behavior) is the actual skill, (4) the endpoint-override pattern (`AWS_ENDPOINT_URL`, `STORAGE_EMULATOR_HOST`, Azurite connection string) that makes all of these swappable. Concrete demo: same Terraform / SDK snippet run against Floci for AWS, gcloud emulators for GCP, Azurite for Azure, side by side.

Sources:
- https://floci.io/
- https://github.com/floci-io/floci
- https://floci.io/blog/introducing-floci/
- https://cloud.google.com/sdk/gcloud/reference/beta/emulators
- https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite

## How Linux Works Inside a MicroVM

Subtitle: From a kernel image and a filesystem to a running sandbox

Standalone, unnumbered companion to Safe SPACE: Agents in a Box. Publish 2–3 days before Safe SPACE #3 - Building Custom Templates. Tease #3 at the end, then add a reciprocal link once it's live. In #3, link here just before the tour of `seed`'s root filesystem.

Hook: I give you 2 files, `vmlinux` and `rootfs.ext4`, and a machine with Firecracker. Can you boot Linux? Where's Ubuntu? If there's no kernel in `/boot`, how did Linux get into memory? And how can I run a command in the guest without giving it a network interface?

Write for engineers who use Docker and Kubernetes daily but have never booted a kernel themselves. Follow one machine from those 2 files to its first command. Introduce terms as we need them, not as a glossary. No prior reading or SPACE installation required.

Target 2,500–2,800 words, **3,000 max**. Budget: 2,700 words.

1. **The 2-file puzzle (150).** Open with the questions above.
2. **What's in a Linux OS? (350)** Separate the kernel, userspace, and distribution. Where do Ubuntu and your applications fit?
3. **How does Linux boot? (500)** Trace a conventional boot through firmware, GRUB, the kernel, optional initramfs, and mounting `/`. Explain ELF, `vmlinux` vs. `vmlinuz`, what lives in `/boot`, and how one file can hold an ext4 filesystem.
4. **Who starts everything else? (400)** PID 1, systemd services and targets, masking, socket activation, and why a sandbox uses `space.target`. Explain UID 2000 and the builder's SSH public key.
5. **From hardware to a Firecracker microVM (500).** Distinguish host and guest OSes and kernels. Show where KVM and Firecracker fit. Replay boot with direct kernel loading and the guest disk at `/dev/vda`. Solve the missing-kernel puzzle.
6. **How does the host talk to the guest? (450)** Introduce virtio devices for disk, networking, and vsock. Follow one command to the guest agent and back. Contrast that path with SSH during a template build.
7. **Why isn't this just a container? (350)** Compare shared vs. separate kernels. Return to the 3 observations from #3 about `/boot`, the guest agent, and the boot profile. Can the reader now explain each one?

Use 5 diagrams: Linux layers, conventional boot, host/guest boundaries, direct boot vs. GRUB, and the command round trip. Keep commands short (`file`, `readelf`, `systemctl`). Save cgroups, namespaces, storage internals, networking, and snapshots for later.
