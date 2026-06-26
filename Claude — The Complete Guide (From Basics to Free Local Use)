> A simple, beginner-friendly guide covering what Claude is, the full Claude ecosystem (Claude Code, Cowork, Skills, Agents, MCP, etc.), and — most importantly — how to run Claude Code for **free** using local open-source models (like MiniMax M2, Qwen2.5-Coder, DeepSeek-Coder) through Ollama.

---

## Table of Contents

1. [What is Claude?](#1-what-is-claude)
2. [The Claude Ecosystem (Beyond the Chatbot)](#2-the-claude-ecosystem-beyond-the-chatbot)
3. [Why You Should Care](#3-why-you-should-care)
4. [Claude Code — The Developer's Best Friend](#4-claude-code--the-developers-best-friend)
5. [The Problem: Claude Code is Paid](#5-the-problem-claude-code-is-paid)
6. [The Free Solution — Use Claude Code with Local Models via Ollama](#6-the-free-solution--use-claude-code-with-local-models-via-ollama)
7. [Step-by-Step Setup (Windows / macOS / Linux)](#7-step-by-step-setup-windows--macos--linux)
8. [Recommended Free Models](#8-recommended-free-models)
9. [Hardware Requirements](#9-hardware-requirements)
10. [Bonus — Use Ollama Cloud Models (Bigger Models, Free Tier)](#10-bonus--use-ollama-cloud-models-bigger-models-free-tier)
11. [Other Free Alternatives to Claude Code](#11-other-free-alternatives-to-claude-code)
12. [Tips, Tricks, and Common Mistakes](#12-tips-tricks-and-common-mistakes)
13. [FAQ](#13-faq)
14. [Resources](#14-resources)

---

## 1. What is Claude?

**Claude** is an AI assistant made by a company called **Anthropic**. Think of it as a very smart chatbot that can:

- Answer questions
- Write essays, emails, code, stories
- Summarize documents
- Solve math and logic problems
- Look at images and PDFs

Most people only use Claude through the chat window on [claude.ai](https://claude.ai). But that is just **5% of what Claude can do**.

> If you only chat with Claude, you are only using 5% of its power.

The other 95% is a **full ecosystem of tools** that can automate real work — your work.

---

## 2. The Claude Ecosystem (Beyond the Chatbot)

Here is the full Claude family:

| Tool | What it does | Who it is for |
|------|--------------|---------------|
| **Claude (chat)** | The normal chatbot at claude.ai | Everyone |
| **Claude Code** | A coding agent that lives in your terminal. Reads your files, edits code, runs commands | Developers, but useful for anyone who works with files |
| **Cowork** | Claude controls your desktop, does tasks on your computer automatically | Office workers, business users |
| **Skills** | Custom workflows you teach Claude to follow | Teams, power users |
| **Agents SDK** | Build your own AI agents powered by Claude | Developers building products |
| **MCP (Model Context Protocol)** | Connect Claude to external tools (Google Drive, Slack, Jira, your database) | Everyone |
| **Claude in VS Code / JetBrains** | Claude inside your code editor | Developers |
| **Claude on the Web (claude.ai/code)** | Run coding tasks in the browser from any device | Everyone |
| **Sub-agents** | Multiple Claudes working as a team on one task | Advanced users |
| **Hooks** | Auto-run shell commands before/after Claude actions | Developers |
| **CLAUDE.md** | A memory file Claude reads at the start of every session | Everyone |

### The Big Picture

Claude is **not just a chatbot**. It is an **AI workforce** that can:

- Browse the web
- Read your files
- Run code
- Use a browser
- Analyze data
- Control your computer

Anything you do sitting in front of a computer, Claude can do **10x faster and more accurately**.

---

## 3. Why You Should Care

If you only use Claude for chatting, you are leaving **time and money on the table**.

Real automation happens when Claude can:
- Read and edit your business files
- Run scripts on your computer
- Fill out forms, move data, generate reports
- Test code, deploy apps, fix bugs
- Watch logs and alert you

This is where you get the **real value of AI** — automating the boring stuff so you can focus on what matters.

---

## 4. Claude Code — The Developer's Best Friend

**Claude Code** is the most popular piece of the ecosystem. It is a CLI tool (a program you run in your terminal) that acts like an AI pair programmer.

### What Claude Code Can Do

```bash
# Just describe what you want in plain English
claude "add a login page with Google OAuth"
claude "fix the bug in user.service.ts"
claude "write tests for the auth module and run them"
claude "commit my changes with a descriptive message"
```

Claude Code will:
1. Read your entire codebase
2. Plan the change
3. Edit multiple files
4. Run the tests
5. Fix any failures
6. Make the commit

### Where Claude Code Runs

- **Terminal** (any OS)
- **VS Code** (extension)
- **JetBrains** (IntelliJ, PyCharm, WebStorm)
- **Desktop app** (Mac, Windows)
- **Web** (browser — claude.ai/code)

### Install Claude Code (Paid Version)

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex

# Homebrew (Mac)
brew install --cask claude-code
```

Then `cd` into any project and run:

```bash
claude
```

You'll be asked to log in. After that, you are ready.

---

## 5. The Problem: Claude Code is Paid

To use the **official Claude Code**, you need:

- A **Claude subscription** (Pro, Max, Team, or Enterprise), **OR**
- An **Anthropic Console account** with API credits

Both cost money.

**The good news:** Claude Code is an **agent shell**. It speaks to any model that follows the Anthropic API format. Anthropic does not officially list Ollama as a supported provider, but the community has built **routers and proxies** that translate the API calls so you can plug in **any local open-source model**.

That's how you run Claude Code for **completely free**.

---

## 6. The Free Solution — Use Claude Code with Local Models via Ollama

### The Idea

1. Install **Ollama** → a tool that runs large language models on your own computer.
2. Download an **open-source model** (like Qwen2.5-Coder, DeepSeek-Coder, or MiniMax M2).
3. Install a small piece of glue called **Claude Code Router (CCR)**.
4. Tell Claude Code to talk to CCR instead of Anthropic.
5. Now Claude Code runs on your machine, using your free local model.

### Architecture

```
┌─────────────┐         ┌──────────────────┐         ┌──────────────┐
│ Claude Code │ ──────► │ Claude Code      │ ──────► │ Ollama       │
│ (terminal)  │  HTTP   │ Router (CCR)     │  HTTP   │ (local LLM)  │
└─────────────┘         └──────────────────┘         └──────────────┘
   You type                 Translates API             Runs the model
   commands                 format                    on your PC
```

---

## 7. Step-by-Step Setup (Windows / macOS / Linux)

### Step 1 — Install Ollama

Ollama is the program that runs models locally. It's free and open source.

**macOS:**
```bash
brew install ollama
```

**Linux / WSL:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Windows:**
Download the installer from [https://ollama.com/download](https://ollama.com/download).

Start the Ollama service:

```bash
ollama serve
```

Verify it works:

```bash
curl http://127.0.0.1:11434
```

You should see `Ollama is running`.

### Step 2 — Pull a Coding Model

Pick a model that fits your hardware (see the next section for guidance). For most users:

```bash
# 8 GB RAM / VRAM
ollama pull qwen2.5-coder:7b

# 16 GB RAM / VRAM (recommended)
ollama pull qwen2.5-coder:14b

# 24 GB+ VRAM (best quality)
ollama pull qwen2.5-coder:32b
```

Test it:

```bash
ollama run qwen2.5-coder:7b "write a Python function that reverses a string"
```

The model is now running at `http://127.0.0.1:11434/v1` with an OpenAI-compatible API.

### Step 3 — Install Claude Code

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

Verify:

```bash
claude --version
```

### Step 4 — Install Claude Code Router (CCR)

CCR is the glue that translates Claude Code's API calls into OpenAI-compatible calls that Ollama understands.

```bash
npm install -g @musistudio/claude-code-router
```

Verify:

```bash
ccr --version
```

### Step 5 — Configure CCR with Ollama

Create the config file at `~/.claude-code-router/config.json` (macOS/Linux) or `%APPDATA%\Claude Code Router\config.json` (Windows):

```json
{
  "providers": [
    {
      "name": "ollama",
      "baseUrl": "http://127.0.0.1:11434/v1",
      "apiKey": "ollama",
      "protocol": "openai_chat_completions",
      "models": [
        "qwen2.5-coder:14b",
        "qwen2.5-coder:32b",
        "llama3.3:70b",
        "deepseek-coder-v2"
      ]
    }
  ],
  "router": {
    "default": "ollama,qwen2.5-coder:14b",
    "background": "ollama,qwen2.5-coder:7b",
    "think": "ollama,deepseek-coder-v2",
    "longContext": "ollama,llama3.3:70b",
    "webSearch": "ollama,qwen2.5-coder:14b"
  }
}
```

**What each routing rule does:**

| Rule | What it controls | Suggested model |
|------|------------------|-----------------|
| `default` | Normal tasks | `qwen2.5-coder:14b` |
| `background` | Lightweight helper tasks | `qwen2.5-coder:7b` |
| `think` | Hard reasoning tasks | `deepseek-coder-v2` |
| `longContext` | Tasks with huge file context | `llama3.3:70b` |
| `webSearch` | Web-related tasks | `qwen2.5-coder:14b` |

### Step 6 — Start the Router

Start Ollama first, then start CCR:

```bash
# Terminal 1 — Ollama (if not already running as a service)
ollama serve

# Terminal 2 — Claude Code Router
ccr start
```

CCR exposes a local gateway at `http://127.0.0.1:3456`.

### Step 7 — Launch Claude Code Through the Router

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:3456 claude
```

That's it. You are now using Claude Code with a free local model.

### Optional: Make It Permanent

Add to your shell profile (`~/.bashrc`, `~/.zshrc`, or PowerShell `$PROFILE`):

```bash
export ANTHROPIC_BASE_URL=http://127.0.0.1:3456
```

Now every `claude` command uses your local model automatically.

---

## 8. Recommended Free Models

| Model | Size | RAM/VRAM needed | Quality | Best for |
|-------|------|-----------------|---------|----------|
| **Qwen2.5-Coder 1.5B** | 1.5B | 4 GB | ★★ | Fast autocomplete |
| **Qwen2.5-Coder 7B** | 7B | 8 GB | ★★★ | Balanced (default starter) |
| **Qwen2.5-Coder 14B** | 14B | 16 GB | ★★★★ | **Recommended sweet spot** |
| **Qwen2.5-Coder 32B** | 32B | 24 GB | ★★★★★ | Best open-source quality |
| **DeepSeek-Coder-V2 Lite** | 16B (MoE, 2.4B active) | 16 GB | ★★★★ | Fast + smart (MoE) |
| **Llama 3.3 70B** | 70B | 48 GB | ★★★★★ | Long context, general tasks |
| **MiniMax M2** | varies | varies | ★★★★ | General purpose, multilingual |

### Model Recommendation by Task

| Task | Best model |
|------|------------|
| Quick autocomplete / Tab completion | `qwen2.5-coder:1.5b-base` |
| Daily coding assistant | `qwen2.5-coder:14b` |
| Hard debugging / planning | `deepseek-coder-v2` or `qwen2.5-coder:32b` |
| Reading large codebases | `llama3.3:70b` |
| Multilingual / non-English | `MiniMax M2` |
| Reasoning / math | `deepseek-r1:32b` |

### 🌥️ Cloud Models (No Hardware Needed!)

If your laptop is weak or you want bigger models, Ollama can run these on **their GPUs** (free tier + paid). See [section 10](#10-bonus--use-ollama-cloud-models-bigger-models-free-tier) for full details.

| Model | Size | Notes |
|-------|------|-------|
| **gpt-oss:20b** | 20B | OpenAI's open-weight model, great reasoning |
| **deepseek-v4-flash** | 284B (13B active) | Cheap + smart MoE, 1M context |
| **qwen3-coder:30b** | 30B | Alibaba's coding specialist |
| **gemma4:31b** | 31B | Google's frontier-level generalist |
| **deepseek-v4-pro** ⭐ | Frontier MoE | 1M context, Claude-rival quality (Pro tier) |
| **qwen3-coder:480b** ⭐ | 480B | Top open-source coding model (Pro tier) |

> **Note on MiniMax models:** The exact string `MiniMax-M3` does not correspond to a real public model. Use `MiniMax-M2` (or `MiniMax-M2-Plus`) from the Ollama library if you want a MiniMax model. If a newer model is released, check [https://ollama.com/library](https://ollama.com/library).

---

## 9. Hardware Requirements

| Tier | RAM | VRAM (GPU) | Best model |
|------|-----|------------|------------|
| **Basic** | 8 GB | None (CPU only) | 7B models, slow |
| **Good** | 16 GB | 8 GB | 14B models, comfortable |
| **Great** | 32 GB | 16 GB | 32B models, fast |
| **Beast** | 64 GB+ | 24 GB+ (RTX 4090) | 70B models, top quality |

### CPU-Only Is Fine

You don't need a fancy GPU. Ollama will run on CPU alone — just slower. For 7B models, expect roughly 5–15 tokens/sec on a modern laptop CPU. For 14B models, 3–8 tokens/sec.

### Speed Up with GPU

If you have an NVIDIA GPU, Ollama automatically uses it. Apple Silicon Macs use the GPU automatically too.

---

## 10. Bonus — Use Ollama Cloud Models (Bigger Models, Free Tier)

Running models locally is great, but it is **limited by your hardware**. A 70B+ model with great reasoning usually needs a $2,000+ GPU.

**Ollama Cloud** solves this. Ollama now runs a hosted version of itself — the same `ollama` CLI you already installed can pull and run models on **their GPUs**, not yours. You get access to massive frontier-class models for free (with rate limits).

### Why This Matters

| Local models | Ollama Cloud models |
|--------------|---------------------|
| Limited by your RAM/VRAM | Run on Ollama's data-center GPUs |
| 7B–32B realistic on a laptop | Up to 480B parameters available |
| 100% offline | Needs internet |
| Free forever | Free tier + paid tiers |
| Slower on CPU | Fast (server-grade GPUs) |

The killer feature: **the command is identical**. You type `ollama pull deepseek-v4-pro` and it works — whether the model runs locally or in Ollama's cloud. Ollama decides automatically.

### Ollama Cloud Pricing (as of 2026)

| Plan | Price | Cloud models | Concurrency | Notes |
|------|-------|--------------|-------------|-------|
| **Free** | $0 | ✅ Yes | 1 model at a time | Great for learning & small projects |
| **Pro** | $20/mo or $200/yr | ✅ Yes, larger models | 3 concurrent | 50x more usage than free |
| **Max** | $100/mo | ✅ Yes, biggest models | 10 concurrent | 5x more than Pro |
| **Team** | Coming soon | ✅ Yes | — | Shared usage, SSO, MDM |

- Limits are measured in **GPU time**, not tokens.
- Session limits reset every 5 hours, weekly limits every 7 days.
- Free tier gets email alerts at 90% of limit.
- **Privacy**: prompts and responses are never logged or trained on.

### How to Enable Ollama Cloud

1. **Create a free account** at [ollama.com/signin](https://ollama.com/signin).
2. **Sign in inside the CLI**:
   ```bash
   ollama signin
   ```
3. **Browse cloud models** at [ollama.com/search?c=cloud](https://ollama.com/search?c=cloud) — every model tagged "cloud" runs on their servers.
4. **Pull a cloud model** (same command as local):
   ```bash
   ollama pull deepseek-v4-pro
   ollama run deepseek-v4-pro "explain this error: ..."
   ```

That's it. Ollama detects the model is cloud-enabled and routes the request automatically. Your local CLI, their GPU.

### Cloud Models Worth Trying (Free Tier)

| Model | Size | Type | Best for |
|-------|------|------|----------|
| **gpt-oss:20b** | 20B | Reasoning | Quick daily coding tasks |
| **deepseek-v4-flash** | 284B (13B active) | MoE reasoning | Fast + smart on a budget |
| **qwen3-coder:30b** | 30B | Coding | Code generation, debugging |
| **gemma4:31b** | 31B | General | Multimodal, balanced quality |
| **nemotron-3-super** | 120B (12B active) | MoE | Reasoning at low active cost |

**Pro tier unlocks bigger ones:**

| Model | Size | Why it's worth it |
|-------|------|-------------------|
| **deepseek-v4-pro** | Frontier MoE | 1M-token context, 3 reasoning modes — Claude-rival quality |
| **qwen3-coder:480b** | 480B | Top open-source coding model on the planet |
| **kimi-k2.7-code** | Moonshot AI | Built specifically for agentic coding |
| **glm-5** | 744B (40B active) | Massive MoE, strong generalist |

### Using Ollama Cloud Models with Claude Code

This is the best part — **your Claude Code Router config from Step 5 already works**. Just add the cloud models to the `models` array:

```json
{
  "providers": [
    {
      "name": "ollama",
      "baseUrl": "http://127.0.0.1:11434/v1",
      "apiKey": "ollama",
      "protocol": "openai_chat_completions",
      "models": [
        "qwen2.5-coder:14b",
        "deepseek-v4-pro",
        "qwen3-coder:480b",
        "gpt-oss:120b"
      ]
    }
  ],
  "router": {
    "default": "ollama,qwen2.5-coder:14b",
    "background": "ollama,gpt-oss:20b",
    "think": "ollama,deepseek-v4-pro",
    "longContext": "ollama,deepseek-v4-pro",
    "webSearch": "ollama,qwen3-coder:480b"
  }
}
```

Restart CCR, and Claude Code will pull from Ollama — which intelligently routes big models to the cloud and small ones locally.

### Recommended Hybrid Setup (Local + Cloud)

| Task | Source | Model |
|------|--------|-------|
| Quick edits, autocomplete | **Local** | `qwen2.5-coder:7b` (free, instant) |
| Daily coding | **Local** | `qwen2.5-coder:14b` (free, private) |
| Hard debugging | **Cloud** | `deepseek-v4-pro` (free tier) |
| Huge codebase review | **Cloud** | `deepseek-v4-pro` (1M context) |
| Reasoning / planning | **Cloud** | `gpt-oss:120b` or `deepseek-v4-pro` |

This way your **free local tier handles the routine stuff**, and the **cloud free tier handles the hard stuff** — no money spent.

### Tips for Cloud Models

1. **Pull first, then run.** `ollama pull` caches the model metadata so the first `run` is fast.
2. **Watch your GPU-time quota** at [ollama.com/settings](https://ollama.com/settings) — heavy models eat it fast.
3. **Stick to free tier models for learning.** Most users never exceed the free quota.
4. **Use `ollama list`** to see what's installed and whether it's local or cloud.
5. **Cloud models still respect your prompts.** Same quality, same format, same privacy promise.

---

## 11. Other Free Alternatives to Claude Code

If the CCR + Ollama setup feels too complex, these tools give you a similar "AI coding agent" experience with native local-model support:

| Tool | What it is | Link |
|------|------------|------|
| **Continue.dev** | Open-source VS Code / JetBrains extension, works with Ollama out of the box | [continue.dev](https://continue.dev) |
| **Cline** | VS Code AI agent extension, supports Ollama | [github.com/cline/cline](https://github.com/cline/cline) |
| **Aider** | Terminal-based AI pair programmer, supports local models | [aider.chat](https://aider.chat) |
| **OpenHands** | Open-source AI software engineer | [github.com/All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands) |
| **OpenCode** | Terminal AI coding tool | [opencode.ai](https://opencode.ai) |
| **Cursor** (local mode) | Fork of VS Code with local model support | [cursor.com](https://cursor.com) |

If your only goal is "AI coding assistant, free, local," **Continue + Ollama** is the lowest-friction path. If you specifically want **Claude Code's agentic features** (planning, multi-file edits, tool use), use the CCR setup above.

---

## 11. Tips, Tricks, and Common Mistakes

### Tips

1. **Start small.** Begin with `qwen2.5-coder:7b` to make sure everything works, then scale up.
2. **Use a `.coderabbit.yaml` or `CLAUDE.md`** in your project root to give Claude persistent context (coding style, library preferences, etc.).
3. **Run Ollama as a service** so it starts automatically with your OS.
4. **Use background tasks** for big refactors — let the model run while you do other work.
5. **Set up `git`** before you start. Claude Code can commit, branch, and open PRs.
6. **Be specific in your prompts.** "Fix the bug" is bad. "Fix the NPE in UserService.getUser when the id is null" is good.

### Common Mistakes

- ❌ **Forgetting to start Ollama.** If Claude Code hangs, check `curl http://127.0.0.1:11434`.
- ❌ **Pulling a model too big for your RAM.** Ollama will crash or freeze. Check the table above.
- ❌ **Expecting Claude-quality output from a 7B model.** Local models are ~80–90% of cloud quality. Manage expectations.
- ❌ **Skipping the config file.** CCR will fall back to defaults that may not match your setup.
- ❌ **Using very long context.** Local models have ~32K context. Past that, quality drops fast.
- ❌ **Not setting `ANTHROPIC_BASE_URL`.** Without it, Claude Code still tries to call Anthropic and asks you to log in.

---

## 12. FAQ

### Is this really free?

Yes. Ollama is free, the models are open source, Claude Code Router is open source, and Claude Code's CLI is free to install. You only pay if you use Anthropic's API or want premium features like web/cloud sync.

### What about Ollama Cloud — is that free too?

Yes, **Ollama Cloud has a free tier** that lets you run massive models (up to 480B) on Ollama's GPUs at no cost, with sensible rate limits. See [section 10](#10-bonus--use-ollama-cloud-models-bigger-models-free-tier) for the full breakdown.

### Will my code leave my computer?

For **local models**: No. Everything runs locally, no data is sent anywhere. For **Ollama Cloud models**: prompts go to Ollama's servers, but they explicitly state data is never logged or trained on. For sensitive code, stick to local.

### Do I need an Anthropic account?

For this local setup: **no**. For the paid cloud version: yes.

### Will local models be as good as real Claude?

Honestly, **no**. Claude is a frontier model. Local 14B–32B models are ~80–90% as good for coding. They make more mistakes, especially on complex multi-file tasks. But they are **free, private, and offline**, which is a fair trade-off.

### Can I switch between local and paid?

Yes. Just unset `ANTHROPIC_BASE_URL` and run `claude` normally to use the paid version.

### Will my code leave my computer?

No. Everything runs locally. No data is sent anywhere. This is a huge win for companies that handle private code.

### Does this work on Windows?

Yes. Use PowerShell for the install commands, and put the config in `%APPDATA%\Claude Code Router\config.json`.

### What about Apple Silicon Macs?

Works great. Ollama uses the Apple GPU automatically and is fast.

### Can I use a remote Ollama server?

Yes. Just change `baseUrl` in the CCR config to point at your remote server (`http://192.168.1.100:11434/v1`, for example).

---

## 13. Resources

### Official Docs

- **Claude Code overview** — [code.claude.com/docs/en/overview](https://code.claude.com/docs/en/overview)
- **Claude Code third-party integrations** — [code.claude.com/docs/en/third-party-integrations](https://code.claude.com/docs/en/third-party-integrations)
- **Ollama website** — [ollama.com](https://ollama.com)
- **Ollama Cloud** — [ollama.com/cloud](https://ollama.com/cloud)
- **Ollama cloud models catalog** — [ollama.com/search?c=cloud](https://ollama.com/search?c=cloud)
- **Ollama model library** — [ollama.com/library](https://ollama.com/library)

### Key GitHub Repos

- **Claude Code Router** — [github.com/musistudio/claude-code-router](https://github.com/musistudio/claude-code-router)
- **Ollama** — [github.com/ollama/ollama](https://github.com/ollama/ollama)
- **Qwen2.5-Coder** — [github.com/QwenLM/Qwen2.5-Coder](https://github.com/QwenLM/Qwen2.5-Coder)
- **DeepSeek-Coder-V2** — [github.com/deepseek-ai/DeepSeek-Coder-V2](https://github.com/deepseek-ai/DeepSeek-Coder-V2)

### Further Reading

- [Self-Hosted AI Coding Agent: Ollama + Continue Guide 2026](https://www.web3aiblog.com/blog/self-hosted-ai-coding-agent-ollama-continue-2026)
- [Best Local Coding LLM in 2026: Qwen2.5-Coder vs DeepSeek-Coder-V2 vs Codestral](https://runaihome.com/blog/best-local-coding-llm-2026/)
- [Run Your Own AI Coding Assistant on a $300 Server](https://markaicode.com/self-hosted-ai-coding-assistant-home-lab/)
- [Local AI for Privacy: Air-Gapped Code Assistant](https://markaicode.com/local-ai-privacy-air-gapped-code-assistant/)

---

## TL;DR — Quick Recipe

```bash
# 1. Install Ollama
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5-coder:14b

# 2. (Optional) Sign in to Ollama Cloud for free big models
ollama signin
ollama pull deepseek-v4-pro

# 3. Install Claude Code
curl -fsSL https://claude.ai/install.sh | bash

# 4. Install Claude Code Router
npm install -g @musistudio/claude-code-router

# 5. Write config (~/.claude-code-router/config.json)
#    ... see Step 5 above ...

# 6. Start it all
ollama serve          # Terminal 1
ccr start             # Terminal 2
ANTHROPIC_BASE_URL=http://127.0.0.1:3456 claude   # Terminal 3
```

**You now have Claude Code running on your laptop, for free, with no API key — using local models for instant work and Ollama Cloud for the heavy lifting.** 🎉

---

*Last updated: June 2026*
