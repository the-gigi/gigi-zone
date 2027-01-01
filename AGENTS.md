## Project Overview

This is a Hugo static site blog (The Gigi Zone) using the Ananke theme, deployed to GitHub Pages via GitHub Actions.

## Common Commands

```bash
# Local development server
hugo serve

# Create a new post (adjust year/month/slug)
hugo new content content/posts/2026/01/new-post/index.md

# Create the images dir (adjust year/month/slug)
mkdir content/posts/2026/01/new-post/images
```

## Content Structure

Posts live in `content/posts/<YEAR>/<MONTH>/<SLUG>/index.md`. Each post directory can contain an `images/` subdirectory for post-specific assets.

### Front Matter Format (TOML)

```toml
+++
title = 'Post Title'
date = 2026-01-18T10:00:00-08:00
categories = ["Category1", "Category2"]
+++
```

- No need for `draft = true`. When ready to publish just push
- Use `<!--more-->` to mark the excerpt cutoff point
- Categories should be existing ones when applicable (check recent posts for examples)

## Writing Style Guide (Based on Existing Posts)

### Voice and Tone
- Conversational, first-person, confident; explain as a peer.
- Mix technical rigor with light humor and occasional asides.
- Use emoji sparingly but consistently in section headers.
- Consider opening with a short quote or one-liner to set tone.

### Structure and Flow
- Start with a clear framing: problem, constraints, and why it matters.
- Use many H2 sections to chunk the narrative.
- Favor a problem -> options -> decision -> steps -> recap arc.
- Break up long walls of text with diagrams. When a diagram ends a subsection, add a lead-in sentence transitioning to the next subsection so the reader isn't dropped cold into a new heading.

### CCDD Series Structure
The Claude Code Deep Dive (CCDD) series follows a consistent structure:
1. Hook paragraph (2-4 sentences, sprinkle 3-4 emoji naturally in the text) + bolded quote + `<!--more-->` + hero image
2. Series index:
   Use a numbered list linking all previous articles when the series is still short enough to keep inline.
   For later installments, replace the long inline list with a short note linking to the full series list.
3. Content sections with emoji-bookend H2 headers (`## 🔌 Title 🔌`)
4. `## ⏭️ What's Next ⏭️` — bullet list of upcoming series topics
5. `## 🏠 Take Home Points 🏠` — 4-5 concise bullets distilling the post
6. Closing greeting in a foreign language wrapped in flag emoji

### Safe SPACE Series Structure
The **Safe SPACE: Agents in a Box** series explores the open-source [SPACE](https://github.com/perplexityai/SPACE) (Sandboxed Platform for Agentic Code Execution) stack hands-on using the [space-on-kind](https://github.com/the-gigi/space-on-kind) lab:
- **Title & slug convention:**
  - Installment #1: `title = 'Safe SPACE #1 - Agents in a Box'` (`safe-space-01-agents-in-a-box`)
  - Installment #2+: `title = 'Safe SPACE #N - <Subtitle>'` (`safe-space-NN-<slug>`)
  - Keep post subtitles crystal clear and literal about sandboxing, nodes, microVMs, and cluster internals (e.g. `Your First Sandbox`, `Building Custom Templates`, `Worker Node Internals`, `Inside a Running Sandbox`, `Cluster Control Plane Overview`, `Cluster-Level State Management`, `Sandbox Placement`, `Warm Pools`, `Sandbox Creation Play-by-Play`, `Sandbox Wake and Restore Play-by-Play`, `Draining a Sandbox Node`, `Blue-Green Node Group Rollouts`). Don't use outer-space/astronomy metaphors in post titles (occasional light wordplay inside body prose is fine), and don't headline E2B compatibility in a title (treat ECW only as a brief migration note inside prose when relevant).
  - Spec files in `tools/gzctl/blog_specs/`: `safe-space-NN-<slug>.md`
- **Post structure:**
  1. Hook paragraph (3-5 sentences, sprinkle 3-4 emoji naturally; spell out "Sandboxed Platform for Agentic Code Execution" and Firecracker microVMs early for cold readers) + bolded quote + `<!--more-->` + `![](images/hero.png)`
  2. Series banner & index: introduce the **Safe SPACE: Agents in a Box** series and list previous installments inline as a numbered list (or link the full Medium series list once long)
  3. Content sections with emoji-bookend H2 headers (`## 📦 Title 📦`), no markdown tables
  4. `## ⏭️ What's Next ⏭️` — 4-6 bullets teasing upcoming installments
  5. `## 🏠 Take Home Points 🏠` — 4-6 concise bullets distilling the post
  6. Default AI book plug (`Design Multi-Agent AI Systems Using MCP and A2A`)
  7. Closing greeting in a foreign language wrapped in flag emoji
- **Architectural & operational level — no source-code file paths:** Explain SPACE through services/daemons, CLI commands, API endpoints, configuration/manifest fields, on-disk artifacts, and user-facing documentation — never cite internal repository source-code files (such as `crates/.../*.rs`, `infra/.../*.sh`, or internal Rust type/function names) in posts or blog specs. Looking at individual source files is too granular for the series.
- **Public-source boundary (mandatory):** Every architectural detail, command, path, and output must come strictly from the public Apache-2.0 [perplexityai/SPACE](https://github.com/perplexityai/SPACE) repo, [public SPACE docs](https://space.docs.perplexity.ai/guide/index.html), and [the-gigi/space-on-kind](https://github.com/the-gigi/space-on-kind) — never from non-public deployments, internal tooling, or unmerged changes. Use generic host/path placeholders (`<space-host>`, `/Users/you/...`) in commands and pasted output.

### Book Plug
Every post should include a book plug after Take Home Points and before the closing greeting. The book is series-dependent.

**Default (most series, including CCDD, Safe SPACE, PEP Talk, standalone posts):**

```
If you enjoyed this post, check out my book where I build an agentic AI framework from scratch with Python:

📖  [Design Multi-Agent AI Systems Using MCP and A2A](https://www.amazon.com/Design-Multi-Agent-Systems-Using-MCP/dp/1806116472)
```

**Kubectl Deep Dive (KUDD) series:**

```
If you enjoyed this post, check out my book on running Kubernetes at scale:

📖  [Mastering Kubernetes](https://www.amazon.com/Kubernetes-operate-world-class-container-native-systems/dp/1804611395)
```

### Technical Depth
- Be practical and step-by-step; include tradeoffs and failure modes.
- Use concrete examples, commands, and config snippets.
- Prefer diagrams/screenshots for architecture, workflows, and results.

### Formatting Conventions
- Include `<!--more-->` after the hook/intro.
- Use image assets under the post's `images/` folder.
- Every post must have `images/hero.png` referenced right after `<!--more-->`. Mandatory for all series (CCDD, KUDD, Safe SPACE, PEP Talk, standalone).
- Keep headings short; emoji-wrapped headers are a house style.
- Never use markdown tables. They don't render properly on Medium. Use prose, lists, or side-by-side code blocks instead.
- Prefer `echo '...' > file` over `cat > file <<'EOF'` heredocs in shell snippets whenever the content doesn't contain single quotes.

### Content Cadence Patterns
- Long-form deep dives are common (1.5k+ words).
- Series are encouraged (multi-part explorations of a theme).

### Reference Examples
- Blue/Green Upgrade for Postgres on AWS RDS (tone + diagrams + recap)
- The Art and Science of Kubernetes Bin Packing (depth + visuals)
- Auto Web Login (Parts I-IV) (series structure + step-by-step)

## Blog Specs

When planning a new article, start by writing a blog spec in `tools/gzctl/blog_specs/`. The spec file captures the article's scope, key content points, and series-specific format notes before drafting begins. Name specs after the post slug (e.g. `pep-talk-02-pep-701.md`). The spec is then used as input to `gzctl draft` or as a reference when writing the post manually.

## Tools & Agent Skills

- `gzctl` lives at `tools/gzctl/gzctl.py`. Always run it with `uv run tools/gzctl/gzctl.py` (it uses PEP 723 inline dependencies).
- Repo-local skills live canonically under `.agents/skills/` (read natively by Codex and other `AGENTS.md`-aware runtimes) with symlinks under `.claude/skills/` for Claude Code:
  - `draft-post` (`/draft-post` or `$draft-post`): draft a new Hugo post from a title and spec, including TOML front matter and generated images.
  - `publish-post` (`/publish-post` or `$publish-post`): verify GitHub Pages image deployment and heading formatting, then push a Medium draft via `gzctl publish-py`.

## Deployment

- Automatic on push to `main` branch via GitHub Actions
- Always run `hugo serve` locally to verify before pushing
- CI uses Hugo v0.122.0 (extended)

## Medium Publishing Gotchas

The `gzctl publish-py` command pushes posts to Medium as drafts. A few things bite that you only learn the hard way:

- **Images need GitHub Pages live first.** `gzctl` rewrites relative `![](images/...)` paths to absolute URLs on `the-gigi.github.io/gigi-zone/...`. If you `git push` and immediately run `publish-py`, Medium's image importer races the Pages deploy and the hero image silently 404s. **Always wait for the Pages deploy to finish before publishing to Medium.** Verify with `curl -I https://the-gigi.github.io/gigi-zone/posts/<path>/images/hero.png` returning 200.
- **`--` in H2/H3 headings becomes em-dash on Medium.** Markdown like `## kubectl get --raw` renders as `kubectl get—raw`. Sweep for `--` in headings before publishing and wrap the affected token in backticks (e.g. `` ## 🪶 `kubectl get --raw` 🪶 ``). Code-formatted text bypasses Medium's smart-quote pass.
- **Spaced ` - ` in body prose** is already handled by `gzctl` (inserts a zero-width space after the hyphen). No action needed.
- Re-publishing creates a **new** draft each time (Medium API can't update). If you re-publish after edits, delete the stale draft from Medium manually.
- **Articles on Medium are free (not paywalled).** Don't prepend a "Read this article for free on The Gigi Zone" banner when converting or publishing to Medium.

## Customizations

- `static/custom.css` - site-wide CSS customizations
- `layouts/` - Hugo template overrides
- Theme is a git submodule at `themes/ananke`
- Giscus comments are enabled (configured in `hugo.toml`)
