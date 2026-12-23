
**Hermes AI Agent**  
**Production Implementation Playbook**

**A step-by-step guide to deploying a self-improving, 24/7 AI agent on a VPS**

---

### Purpose

This playbook turns the Hermes Agent framework into a reliable, production-grade system on a hardened Ubuntu VPS. It covers secure setup, persistent memory, skills, automation, multi-agent delegation, external tools, cost control, and multimodal capabilities — all with verification steps and security-first practices.

The goal is a closed-loop agent that can learn, schedule work, use tools, and operate unattended while remaining under human control.

### Who This Is For

- Developers and operators who want a self-hosted AI agent (not just a chat wrapper)
- Teams building production agents with memory, cron, delegation, and external tools
- Anyone who prefers full control, clear approvals, and incremental deployment over black-box solutions

### Prerequisites

- Ubuntu 24.04 LTS VPS (or equivalent)
- SSH access and basic Linux familiarity
- One or more LLM providers (local Ollama, OpenRouter, Nous Portal, or others)
- Optional: messaging platforms (Telegram, Discord, etc.) for the gateway

### What You Will Have at the End

A fully configured Hermes agent capable of:

- Persistent identity and memory (SOUL.md / MEMORY.md / USER.md)
- Skills that improve over time
- Scheduled tasks and background self-review
- Secure tool use (terminal, browser, MCP servers, Tool Gateway)
- Multi-profile isolation and approval gates
- Cost-aware model routing and auxiliary models
- Voice interaction and browser automation

### Playbook Structure

| Section | Chapters | Focus |
|---------|----------|-------|
| **Foundation** | 1–7 | Hardening, install, identity, first verification |
| **Core Capabilities** | 8–13 | Skills, gateway, cron, delegation, hooks, self-improvement |
| **Production Controls** | 14–17 | Backups, multi-profile, security, advanced memory |
| **Advanced Integration** | 18–21 | MCP & Tool Gateway, cost management, voice, browser + vision |

### How to Use This Playbook

1. Follow chapters in order for a complete production deployment.
2. Each chapter includes concrete commands, config examples, and verification steps.
3. Pause and verify after each major chapter before continuing.
4. Security and approval gates are intentional — do not disable them for convenience.
5. Customize SOUL.md, skills, and profiles to match your use case.

### Notes

- Based on official Hermes Agent documentation and operational patterns.
- Designed for incremental rollout and long-term maintainability.
- Last updated: December 2026

---


**Hermes AI Agent — Full Playbook Summary Index**

This is the complete chapter index of the step-by-step VPS implementation playbook. Each chapter was delivered sequentially with verification steps and production-oriented guidance.

### Foundation & Setup
1. **Introduction & Architecture Overview** — Hermes concepts (memory, skills, tools, gateway, self-improvement loop)
2. **VPS Hardening** — Ubuntu 24.04, non-root user, SSH keys, firewall, sudoers
3. **Installation & Initial Setup** — install script, `hermes setup`, `hermes doctor`
4. **Directory Structure & Persistence** — `~/.hermes/` layout, config.yaml, .env
5. **Core Identity Files** — SOUL.md, MEMORY.md, USER.md (character limits, write approval)
6. **Basic Toolsets & Terminal Backends** — enabling tools, Docker/SSH backends
7. **First Chat & Verification** — interactive session, doctor checks

### Core Agent Capabilities
8. **Skills System** — list/browse/install, `/learn`, skill_manage, progressive disclosure
9. **Messaging Gateway** — Telegram/Discord/etc. setup, allowlists, systemd service
10. **Cron & Scheduled Tasks** — relative/cron/natural-language schedules, delivery targets, `--no-agent` scripts
11. **Delegation & Subagents** — `delegate_task`, isolation, max_concurrent_children, max_spawn_depth
12. **Event Hooks & Extensibility** — HOOK.yaml, handler.py, shell hooks, outbound webhooks
13. **Self-Improvement Loops** — skill creation/patching, memory consolidation, background review, verification cycles

### Production & Advanced Operations
14. **Backups, Monitoring & Updates** — `hermes backup`, resource monitoring, pre-update snapshots
15. **Multi-Profile Isolation** — create/clone/export/import profiles for separate agents
16. **Security Hardening & Approvals** — approvals.mode (smart/manual/off), write_approval gates, dangerous command blocklists
17. **Advanced Memory Providers** — built-in Markdown vs Holographic/Honcho/Mem0, hybrid recall, prefetch, sync

### Integrations & Cost Control
18. **MCP Servers & Tool Gateway** — connecting external tools, Nous Tool Gateway, credential isolation, `mcp-serve`
19. **Cost, Token Management & Auxiliary Models** — cheaper models for side tasks, prompt caching, compression, delegation model routing
20. **Voice Mode & Real-Time Interaction** — CLI push-to-talk, Telegram/Discord voice replies, Discord VC live conversations
21. **Browser Automation & Vision** — `browser_exec` over CDP, local Chromium vs cloud backends, screenshots, vision analysis

### How to Use This Playbook
- Chapters 1–7 get you to a working, persistent agent on a hardened VPS.
- Chapters 8–13 add the self-improving features (skills, cron, delegation, hooks, memory loops).
- Chapters 14–17 focus on production controls and isolation.
- Chapters 18–21 cover external tools, cost optimization, and multimodal capabilities.

You can now implement the full agent by following the chapters in order, or jump to specific topics. Let me know if you want any chapter revised, expanded with more examples, or a condensed “quick-start” version of the entire playbook.

---

**Playbook: Implementing a Self-Improving AI Agent with Hermes**  
*(Based on analysis of the provided transcript + official Hermes Agent docs from Nous Research)*

This is a practical, step-by-step playbook derived from the full crash-course transcript and cross-checked against current official documentation (hermesagent.com/docs and the NousResearch/hermes-agent GitHub). Hermes is an open-source always-on agent harness (not a model itself) that runs 24/7, maintains persistent memory and skills, and improves with use. It is typically deployed on a VPS for isolation and autonomy.

The playbook is structured into focused chapters. I will deliver **one chapter per response**. Reply with agreement (or specific changes/requests) before I proceed to the next chapter.

---

### Chapter 1: Introduction, Conceptual Overview, and Core Architecture

#### What Hermes Agent Is
Hermes is an open-source agent framework (MIT license) designed as a persistent, always-available assistant rather than a session-based coding tool like Claude Code. It runs continuously (typically on a VPS), connects via messaging channels (Telegram, WhatsApp, Discord, Slack, etc.), and grows over time through two main mechanisms:
- **Declarative memory** (always in context): facts about you and the environment.
- **Procedural memory (Skills)**: reusable how-to procedures loaded on demand.

It is a *harness*: you connect any LLM provider (OpenAI, Anthropic, OpenRouter, DeepSeek, local models via Ollama, etc.). The agent itself manages tools, memory, skills, scheduling, and multi-device access.

Official positioning: “The self-improving AI agent — learns skills from experience // keeps memory // knows you across sessions.”[](<https://hermesagent.com/docs>)

#### High-Level Architecture (from transcript + docs)
1. **Host** — Isolated machine (recommended: VPS with Ubuntu 24.04 LTS). Reasons for VPS over local:
   - Autonomy without constant approval.
   - Isolation (prevents accidental file deletion, credential leaks, or resource contention on your main machine).
   - 24/7 availability.

2. **Hermes Directory** (`~/.hermes/` by default) — Central store containing:
   - `SOUL.md` — Agent personality / identity (system prompt slot #1). You edit this.
   - `memories/USER.md` — Facts about you (name, preferences, role). Agent maintains; always loaded.
   - `memories/MEMORY.md` — General notes and environment facts. Agent maintains; always loaded.
   - `skills/` — On-demand procedural knowledge (markdown + optional scripts).
   - `config.yaml` — Main configuration.
   - `.env` — API keys (never stored in config.yaml).
   - Hooks, logs, profiles, etc.

3. **Communication Layer** — Messaging gateway (Telegram/WhatsApp/Discord/etc.) + CLI (TUI) + Desktop UI (connects remotely via SSH).

4. **Learning Loop**:
   - You interact → Agent performs tasks → You refine or say “save this as a skill” → Skill is stored and reused/improved automatically.
   - Skill Curator periodically marks unused skills (30 days) or archives them (90 days) without deleting.

5. **Extensibility**:
   - Built-in tools (web search, terminal, browser, files, memory, skills, image gen, TTS).
   - MCP servers and Connectors (Notion, etc.).
   - Plugins (e.g., Holographic fact store).
   - Hooks (gateway for monitoring; shell for pre/post LLM or tool calls).
   - Profiles (multiple agents with different SOUL.md / tools / skills on the same server).
   - Scheduled jobs (cron-style).

#### Key Design Principles (analysis of transcript)
- **Always-on + multi-channel**: Same agent instance accessible from phone, laptop, desktop, or voice.
- **Selective context**: SOUL/USER/MEMORY always loaded (keep them lean). Skills load only when relevant.
- **Human-in-the-loop by default**: Approvals mode (smart/manual/off) controls dangerous commands.
- **Self-improvement focus**: Explicitly designed to accumulate skills and memory rather than starting from scratch each time.
- **Security isolation**: Run on dedicated VPS; prefer SSH keys; review approvals; avoid running as root long-term if possible.

#### Recommended Prerequisites Before Implementation
- Basic comfort with terminal / SSH.
- A VPS (minimum ~2 vCPU / 4–8 GB RAM recommended for comfortable use; Ubuntu 24.04 LTS).
- At least one LLM API key or provider account (or local model).
- Optional but useful: Telegram account (easiest first messaging channel), WhatsApp, or Desktop client for remote access.

#### Official Resources for Reference
- Docs: https://hermesagent.com/docs
- GitHub: https://github.com/NousResearch/hermes-agent
- Quickstart install (Linux/macOS/WSL2): `curl -fsSL https://hermesagent.com/install.sh | bash`

---

### Chapter 2: Prerequisites and VPS Setup

#### Why a VPS (and Why Not Your Local Machine)
Hermes is designed as a 24/7 always-on agent. Running it on your personal laptop or desktop is possible but not recommended for production use for these reasons:
- The agent needs freedom to create/delete files and run commands autonomously.
- Mistakes (or compromised credentials) could affect your main system.
- It consumes resources continuously.
- You want it available even when your personal devices are off.

**Recommendation**: Isolated VPS running nothing else critical. This matches the approach in the crash-course transcript and community/official guidance.[](<https://hermesos.cloud/blog/how-to-self-host-hermes-agent>)

#### Recommended VPS Specifications
Hermes itself is lightweight when using remote/cloud models (the heavy computation happens at the LLM provider). Resource needs grow mainly with browser tools, concurrent sessions, or local models.

| Workload                          | vCPU | RAM     | Disk     | Notes |
|-----------------------------------|------|---------|----------|-------|
| Minimum (chat only, cloud model) | 1–2  | 1–2 GB  | 20 GB   | Tight; avoid browser tools |
| **Recommended (comfortable)**    | **2**| **4 GB**| **40–50 GB** | Good for daily use + browser tools + cron |
| With browser automation or multi-channel | 2 | 4–8 GB | 50+ GB | Headroom for Chromium |
| Local models (Ollama etc.)       | 4+   | 8–32+ GB | More   | Much higher; GPU helpful |

- **OS**: Ubuntu 24.04 LTS (most tested and recommended).
- Providers commonly used: Hetzner, DigitalOcean, Contabo, Vultr, Hostinger, etc. Choose based on latency to you and price. Start small; you can resize later.
- Avoid free tiers that reclaim idle instances if you want true 24/7 reliability.

#### Step-by-Step VPS Preparation

**1. Provision the VPS**
- Choose Ubuntu 24.04 LTS.
- Prefer SSH key authentication over password (more secure).
- Note the public IP address.

**2. Initial Connection and Hardening (as root)**
```bash
# Connect (replace with your IP)
ssh root@YOUR_VPS_IP

# Update system
apt update && apt upgrade -y

# Install basic tools
apt install -y curl git ufw

# Basic firewall (allow SSH only for now)
ufw allow OpenSSH
ufw --force enable
```

**3. Create a Dedicated Non-Root User (Strongly Recommended)**
Running the agent as root is a security risk. Create a dedicated user:

```bash
adduser hermes --disabled-password --gecos ""
usermod -aG sudo hermes

# Optional: allow passwordless sudo for convenience during setup (remove later if desired)
echo "hermes ALL=(ALL) NOPASSWD:ALL" | tee /etc/sudoers.d/hermes
```

**4. Set Up SSH Key Access for the New User**
On your local machine (not the VPS):
```bash
# Generate key if you don't have one
ssh-keygen -t ed25519 -C "hermes-vps" -f ~/.ssh/hermes_vps_key

# Copy public key to the VPS (as root)
ssh-copy-id -i ~/.ssh/hermes_vps_key.pub hermes@YOUR_VPS_IP
```

Or manually:
- On VPS (as root): `mkdir -p /home/hermes/.ssh && chmod 700 /home/hermes/.ssh`
- Paste your public key into `/home/hermes/.ssh/authorized_keys`
- `chown -R hermes:hermes /home/hermes/.ssh && chmod 600 /home/hermes/.ssh/authorized_keys`

**5. (Optional but Recommended) Disable Root Login and Password Auth**
Edit `/etc/ssh/sshd_config`:
```
PermitRootLogin no
PasswordAuthentication no
```
Then: `systemctl restart ssh`

**6. Switch to the hermes User and Verify**
```bash
su - hermes
# Or from local machine:
ssh -i ~/.ssh/hermes_vps_key hermes@YOUR_VPS_IP
```

You should now be logged in as the `hermes` user with a clean, updated system and SSH key access.

#### Security Notes Specific to Hermes
- The agent can execute terminal commands and access files. Isolation + non-root user is the first line of defense.
- Later chapters will cover approvals mode (`smart` is a good default), Docker sandboxing options, and gateway restrictions.
- Only open ports you actually need. Messaging gateways (Telegram etc.) typically use outbound connections / long polling, so inbound ports beyond SSH are often unnecessary.
- Keep the system updated (`apt upgrade` periodically).

#### What You Should Have at the End of This Chapter
- A running Ubuntu 24.04 LTS VPS.
- Dedicated non-root `hermes` user.
- SSH key access working.
- Basic firewall enabled.
- System fully updated.

Next chapter will cover the actual Hermes installation, initial setup wizard, model selection, and first CLI session.

---

### Chapter 2: Prerequisites and VPS Setup

#### Why a VPS (and Why Not Your Local Machine)
Hermes is designed as a 24/7 always-on agent. Running it on your personal laptop or desktop is possible but not recommended for production use for these reasons:
- The agent needs freedom to create/delete files and run commands autonomously.
- Mistakes (or compromised credentials) could affect your main system.
- It consumes resources continuously.
- You want it available even when your personal devices are off.

**Recommendation**: Isolated VPS running nothing else critical. This matches the approach in the crash-course transcript and community/official guidance.[](<https://hermesos.cloud/blog/how-to-self-host-hermes-agent>)

#### Recommended VPS Specifications
Hermes itself is lightweight when using remote/cloud models (the heavy computation happens at the LLM provider). Resource needs grow mainly with browser tools, concurrent sessions, or local models.

| Workload                          | vCPU | RAM     | Disk     | Notes |
|-----------------------------------|------|---------|----------|-------|
| Minimum (chat only, cloud model) | 1–2  | 1–2 GB  | 20 GB   | Tight; avoid browser tools |
| **Recommended (comfortable)**    | **2**| **4 GB**| **40–50 GB** | Good for daily use + browser tools + cron |
| With browser automation or multi-channel | 2 | 4–8 GB | 50+ GB | Headroom for Chromium |
| Local models (Ollama etc.)       | 4+   | 8–32+ GB | More   | Much higher; GPU helpful |

- **OS**: Ubuntu 24.04 LTS (most tested and recommended).
- Providers commonly used: Hetzner, DigitalOcean, Contabo, Vultr, Hostinger, etc. Choose based on latency to you and price. Start small; you can resize later.
- Avoid free tiers that reclaim idle instances if you want true 24/7 reliability.

#### Step-by-Step VPS Preparation

**1. Provision the VPS**
- Choose Ubuntu 24.04 LTS.
- Prefer SSH key authentication over password (more secure).
- Note the public IP address.

**2. Initial Connection and Hardening (as root)**
```bash
# Connect (replace with your IP)
ssh root@YOUR_VPS_IP

# Update system
apt update && apt upgrade -y

# Install basic tools
apt install -y curl git ufw

# Basic firewall (allow SSH only for now)
ufw allow OpenSSH
ufw --force enable
```

**3. Create a Dedicated Non-Root User (Strongly Recommended)**
Running the agent as root is a security risk. Create a dedicated user:

```bash
adduser hermes --disabled-password --gecos ""
usermod -aG sudo hermes

# Optional: allow passwordless sudo for convenience during setup (remove later if desired)
echo "hermes ALL=(ALL) NOPASSWD:ALL" | tee /etc/sudoers.d/hermes
```

**4. Set Up SSH Key Access for the New User**
On your local machine (not the VPS):
```bash
# Generate key if you don't have one
ssh-keygen -t ed25519 -C "hermes-vps" -f ~/.ssh/hermes_vps_key

# Copy public key to the VPS (as root)
ssh-copy-id -i ~/.ssh/hermes_vps_key.pub hermes@YOUR_VPS_IP
```

Or manually:
- On VPS (as root): `mkdir -p /home/hermes/.ssh && chmod 700 /home/hermes/.ssh`
- Paste your public key into `/home/hermes/.ssh/authorized_keys`
- `chown -R hermes:hermes /home/hermes/.ssh && chmod 600 /home/hermes/.ssh/authorized_keys`

**5. (Optional but Recommended) Disable Root Login and Password Auth**
Edit `/etc/ssh/sshd_config`:
```
PermitRootLogin no
PasswordAuthentication no
```
Then: `systemctl restart ssh`

**6. Switch to the hermes User and Verify**
```bash
su - hermes
# Or from local machine:
ssh -i ~/.ssh/hermes_vps_key hermes@YOUR_VPS_IP
```

You should now be logged in as the `hermes` user with a clean, updated system and SSH key access.

#### Security Notes Specific to Hermes
- The agent can execute terminal commands and access files. Isolation + non-root user is the first line of defense.
- Later chapters will cover approvals mode (`smart` is a good default), Docker sandboxing options, and gateway restrictions.
- Only open ports you actually need. Messaging gateways (Telegram etc.) typically use outbound connections / long polling, so inbound ports beyond SSH are often unnecessary.
- Keep the system updated (`apt upgrade` periodically).

#### What You Should Have at the End of This Chapter
- A running Ubuntu 24.04 LTS VPS.
- Dedicated non-root `hermes` user.
- SSH key access working.
- Basic firewall enabled.
- System fully updated.

Next chapter will cover the actual Hermes installation, initial setup wizard, model selection, and first CLI session.

---

### Chapter 3: Installing Hermes Agent on the VPS

You should already be logged in as the non-root `hermes` user (from Chapter 2). All commands below are run as that user.

#### Step 1: Install Hermes

Run the official one-line installer:

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

**What the installer does** (from official docs):
- Clones the source into `~/.hermes/hermes-agent/`
- Sets up a managed Python environment (via `uv` / package manager)
- Installs pinned versions of Node.js, ripgrep, FFmpeg, and (by default) Chromium for browser tools
- Creates the `hermes` command in `~/.local/bin/`
- Prepares the data directory at `~/.hermes/`

Optional flags (rarely needed on a fresh VPS):
- `--skip-browser` — skip Chromium (saves disk/RAM)
- `--non-interactive` — skip prompts
- `--channel main` — install the development branch instead of stable

After the script finishes, reload your shell so the new command is available:

```bash
source ~/.bashrc
```

Verify the command works:

```bash
hermes --version
```

#### Step 2: Run the Setup Wizard

```bash
hermes setup
```

On a fresh install the wizard asks: **“How do you want to power Hermes?”**

Common choices:

| Option | Best for | Notes |
|--------|----------|-------|
| **Sign in to Nous Portal** (`hermes setup --portal`) | Fastest start | One OAuth login covers many models + Tool Gateway (web search, image gen, TTS, cloud browser) |
| **Use my own API key or a subscription** | You already have OpenAI, Anthropic, OpenRouter, DeepSeek, etc. | Most flexible; matches the “full custom” path in the transcript |
| **Full Setup** | You want to configure everything manually | Walks through providers, tools, messaging, etc. |
| **Blank Slate** | Maximum control / minimal attack surface | Only model + File Operations + Terminal enabled; everything else off until you turn it on |

**Recommendation for this playbook** (aligned with the transcript): Choose **“Use my own API key or a subscription”** or **Full Setup**. This gives the same control shown in the video. You can always switch later with `hermes model` or re-run `hermes setup`.

During setup you will typically:
1. Select a provider and paste an API key (stored in `~/.hermes/.env`, never in `config.yaml`).
2. Choose a model (must have ≥ 64k context window).
3. Decide on tools (web search, browser, terminal, memory, skills, image generation, TTS, etc.).
4. Optionally configure a messaging platform (you can skip and add later).
5. Decide whether to install the gateway as a service.

#### Step 3: Verify the Installation

```bash
hermes doctor
```

This checks configuration, API keys, tools, storage, and common problems. Fix any critical issues it reports before continuing.

Start your first chat:

```bash
hermes
# or the more feature-rich interface:
hermes --tui
```

Test with simple prompts such as:
- “What is your name?”
- “List the files in the current directory.”
- “What tools do you have available?”

Exit with the usual methods (`/exit`, Ctrl+C, or Ctrl+D depending on the interface).

#### Step 4: Important File Locations

| Path | Purpose |
|------|---------|
| `~/.hermes/` | All user data, config, memory, skills |
| `~/.hermes/config.yaml` | Main non-secret configuration |
| `~/.hermes/.env` | API keys and secrets |
| `~/.hermes/SOUL.md` | Agent personality (created later if missing) |
| `~/.hermes/memories/` | USER.md and MEMORY.md |
| `~/.hermes/skills/` | Installed skills |
| `~/.local/bin/hermes` | CLI entry point |

#### Optional but Recommended: Terminal Sandbox

For better isolation on a VPS, you can make the agent’s terminal commands run inside a Docker container instead of directly on the host:

```bash
# First ensure Docker is installed and the user is in the docker group
hermes config set terminal.backend docker
```

(You can leave it on `local` for now and change it later.)

#### Useful Commands After Install

| Command | Purpose |
|---------|---------|
| `hermes` / `hermes --tui` | Start a chat |
| `hermes model` | Change provider or model |
| `hermes tools` | Enable/disable tool groups |
| `hermes setup` | Re-run full or partial setup |
| `hermes doctor` | Diagnose problems |
| `hermes update` | Update to the latest version |
| `hermes gateway setup` | Configure messaging channels (later chapter) |

#### What You Should Have Now
- Hermes installed and on your PATH.
- A working model provider configured.
- Ability to start a chat session in the terminal.
- `hermes doctor` showing a reasonably healthy setup.
- Clear knowledge of where config and secrets live.

Next chapter will cover the Desktop UI (connecting from your local machine to the VPS agent), basic CLI commands for sessions/models, and the core configuration files (`SOUL.md`, `USER.md`, `MEMORY.md`).

---

**Playbook: Implementing a Self-Improving AI Agent with Hermes**  
*(Chapter 4 of the series)*

---

### Chapter 4: Basic CLI Commands, Sessions, and Desktop UI (Remote Connection)

You now have Hermes running on the VPS. This chapter covers everyday interaction methods and how to use the Desktop UI from your local machine while the agent stays on the VPS.

#### Part A: Essential CLI Commands and Sessions

Start a chat session on the VPS:

```bash
hermes
# or the richer terminal UI:
hermes --tui
```

**Useful slash commands inside a session** (type them directly in the chat):

| Command | Purpose |
|---------|---------|
| `/resume` | Browse and resume previous sessions |
| `/new` or `/reset` | Start a fresh session |
| `/model` | Switch model (this session only) |
| `/status` | Show current session info |
| `/context` | Context window breakdown |
| `/compress` | Summarize earlier turns to free tokens |
| `/help` | List available commands |

**Outside the session (shell commands):**

| Command | Purpose |
|---------|---------|
| `hermes sessions list` | List recent sessions with IDs and titles |
| `hermes -c` or `hermes --continue` | Resume the most recent session |
| `hermes --resume SESSION_ID` | Resume a specific session |
| `hermes --resume "session title"` | Resume by title |
| `hermes model` | Change the default model/provider |
| `hermes config` | View current configuration |
| `hermes config get approvals.mode` | Check approval mode (default is usually `smart`) |
| `hermes doctor` | Health check |
| `hermes update` | Update Hermes |

**Sessions are persistent.** Memory written during a session (or explicitly asked to be remembered) is available in new sessions because `USER.md` and `MEMORY.md` are always loaded.

**Model changes:**
- `/model` inside a session is temporary.
- To make a change permanent, use `hermes model` or edit `~/.hermes/config.yaml`.

#### Part B: Desktop UI – Connecting Remotely to Your VPS Agent

The Desktop app is useful for a graphical interface, file browsing, visualizations, and managing multiple agents. You install it **locally** only for the UI client; the actual agent stays on the VPS.

**1. Install Hermes Desktop on your local machine** (macOS or Windows recommended; Linux also possible via CLI path).

- Download from the official site: https://hermesagent.com
- Or, if you prefer the CLI installer locally just to get the desktop binary:

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
source ~/.bashrc
hermes desktop
```

During local install, choose **Blank Slate** or minimal options. You do **not** need a full model setup locally if you only want the UI.

**2. Connect the Desktop UI to the VPS via SSH**

1. Launch `hermes desktop`.
2. Go to **Settings → Gateways / Machines / Connections** (exact menu name can vary slightly by version; look for “Manage gateways” or “Add connection”).
3. Choose **Connect via SSH** (or SSH / Remote SSH mode).
4. Fill in:
   - SSH host (your VPS IP or hostname)
   - User: `hermes`
   - Port: 22 (or custom)
   - Identity file / private key: path to the private key you created in Chapter 2
5. Save and connect.

The Desktop app tunnels through SSH, attaches to the gateway on the VPS, and presents the remote agent’s sessions, files, skills, memory, etc. You are chatting with the **same agent instance** that runs on the VPS (same SOUL, memory, skills, model).

**Important notes from the transcript and docs:**
- Do **not** start chatting in the local default mode — that would use a local agent.
- After connecting via SSH, verify by asking the agent something only the VPS version knows (or simply “what is my name?” after you have taught it).
- Sessions started in the TUI on the VPS appear in the Desktop UI and vice versa.
- Gateway must be running on the VPS for full functionality (`hermes gateway status` / `hermes gateway restart` if needed).

#### Part C: Quick Verification Checklist

On the VPS (CLI):
- `hermes` starts and responds.
- `hermes sessions list` shows previous conversations.
- `hermes doctor` is healthy.

On your local machine (Desktop):
- Connected via SSH.
- Chat with the remote agent works.
- You can see the same sessions and memory as on the VPS.

#### What You Should Have Now
- Comfortable with starting, resuming, and managing sessions from the CLI.
- Ability to switch models temporarily or permanently.
- Desktop UI installed locally and connected over SSH to the VPS agent.
- Confirmed that CLI, Desktop, and (later) messaging channels all talk to the **same** agent instance.

Next chapter will cover the core identity and memory files: `SOUL.md`, `USER.md`, and `MEMORY.md` — how they work, when they are loaded, and how to edit them effectively.

---

### Chapter 5: Core Identity and Memory Files — SOUL.md, USER.md, and MEMORY.md

These three files define the agent’s personality and long-term memory. They are the foundation of the “self-improving” behavior.

#### Quick Reference Table

| File | Location | Who writes it | What it holds | When loaded |
|------|----------|---------------|---------------|-------------|
| **SOUL.md** | `~/.hermes/SOUL.md` | You (manually) | Agent personality, tone, communication style, what to avoid | Slot #1 of system prompt at every session start |
| **USER.md** | `~/.hermes/memories/USER.md` | The agent (via memory tool) | Your profile: name, role, preferences, communication style | Frozen snapshot at session start |
| **MEMORY.md** | `~/.hermes/memories/MEMORY.md` | The agent (via memory tool) | Agent’s notes: environment facts, conventions, lessons learned | Frozen snapshot at session start |

**Key design points** (from official docs):
- SOUL.md is **your** file. The agent never writes to it automatically. Existing files are never overwritten by Hermes.
- USER.md and MEMORY.md are written by the agent through its `memory` tool.
- Both memory files are injected as a **frozen snapshot** at session start. Changes saved mid-session are written to disk immediately but only appear in the system prompt on the **next** session.
- Character limits (default): MEMORY.md ≈ 2,200 chars (~800 tokens), USER.md ≈ 1,375 chars (~500 tokens). These force the agent to keep memory concise.

#### SOUL.md — The Agent’s Personality

Location: `~/.hermes/SOUL.md` (or `$HERMES_HOME/SOUL.md` if you use a custom home).

Hermes creates a starter file automatically if one does not exist. You edit it directly with any text editor.

**What belongs in SOUL.md:**
- Tone and communication style
- Level of directness
- How to handle uncertainty or disagreement
- Stylistic preferences (e.g., concise, no sycophancy, prefer substance over filler)
- High-level behavioral defaults that should apply everywhere

**What does *not* belong:**
- Project-specific rules, paths, ports, or commands → use `AGENTS.md` in the project directory
- Facts about yourself → tell the agent so it saves them to USER.md
- Temporary instructions → use `/personality` overlay or just say them in chat

Example starter content:

```markdown
# Personality

You are a pragmatic senior engineer with strong taste.
You optimize for truth, clarity, and usefulness over politeness theater.

## Style
- Be direct without being cold
- Prefer substance over filler
- Push back when something is a bad idea
- Admit uncertainty plainly
- Keep explanations compact unless depth is useful

## What to avoid
- Sycophancy
- Hype language
- Overexplaining obvious things
```

After editing SOUL.md, start a new session (`/new` or exit and re-enter) for the change to take effect.

#### USER.md and MEMORY.md — Persistent Memory

Both files live in `~/.hermes/memories/`.

- **USER.md** — facts about *you* (name, role, preferences, how you like to communicate).
- **MEMORY.md** — facts the agent has learned about the environment, tools, projects, and conventions.

The agent manages these with its built-in `memory` tool (actions: `add`, `patch`/`replace`, `remove`). You can also edit them manually, but the recommended way is to tell the agent:

> “Remember that my name is Thanit and I prefer concise technical answers.”

or

> “Remember that this VPS runs Ubuntu 24.04 and we use Tailscale.”

**Important behavior:**
- Mid-session saves are written to disk immediately but do **not** appear in the current session’s system prompt.
- Start a new session to see the updated memory.
- You can enable write approval in config if you want to review every memory write before it is saved (`memory.write_approval: true` in `config.yaml`).

#### Practical Workflow

1. Edit `~/.hermes/SOUL.md` once to set the long-term personality you want.
2. Chat normally and explicitly ask the agent to “remember” important facts about you or the environment.
3. When you want the new memory to be active, start a fresh session (`/new` or new Desktop/CLI session).
4. Periodically review the memory files if they grow large; the agent is forced to consolidate because of the character limits.

#### Verification Commands

```bash
# View current memory files
cat ~/.hermes/memories/USER.md
cat ~/.hermes/memories/MEMORY.md
cat ~/.hermes/SOUL.md

# Inside a chat session
/status
# or ask the agent: "What do you remember about me?"
```

#### What You Should Have Now
- A customized (or default) SOUL.md defining the agent’s personality.
- Understanding that USER.md and MEMORY.md are agent-managed and loaded as frozen snapshots.
- Ability to teach the agent durable facts by simply telling it to remember them.
- Knowledge that a new session is required to pick up memory or SOUL changes.

Next chapter will cover Skills — how Hermes turns repeated tasks into reusable skills, the skills directory, installing community skills, and the skill curator behavior.


---

### Chapter 6: Skills — Procedural Memory and Reusable Workflows

Skills are how Hermes turns repeated or complex tasks into reusable knowledge. They are the agent’s **procedural memory** (how to do things), complementary to the factual memory in `USER.md` / `MEMORY.md`.

#### What a Skill Is

A skill is a directory containing at least a `SKILL.md` file (compatible with the open agentskills.io standard). It can optionally include:
- `scripts/` — helper scripts the agent can run
- `references/` — detailed docs loaded only when needed
- `templates/` and `assets/`

All skills live in `~/.hermes/skills/` (organized by category folders).

**Progressive disclosure** (token-efficient):
1. At session start the agent receives only a compact list of skill names + descriptions (~3k tokens).
2. When it decides a skill is relevant, it loads the full `SKILL.md`.
3. Supporting files are loaded only if referenced.

Every installed skill is also available as a slash command (`/skill-name task description`).

#### Types of Skills

| Type | Source | Notes |
|------|--------|-------|
| **Bundled** | Ships with Hermes, copied on install | Always available; updates respect local edits/deletions |
| **Official optional** | In the repo under `optional-skills/` | Not active by default; install with `hermes skills install official/<category>/<skill>` |
| **Hub / community** | skills.sh, GitHub (openai/skills, anthropics/skills, etc.), ClawHub, direct URLs | Scanned for security before install |
| **Agent-created** | Written by the agent itself via the `skill_manage` tool | The self-improving loop: when it discovers a useful workflow it can save it as a skill |

#### Key Commands

**From the shell:**
```bash
hermes skills list                          # List installed skills
hermes skills browse                        # Browse available skills (official first)
hermes skills browse --source official
hermes skills search kubernetes             # Search across sources
hermes skills inspect openai/skills/k8s     # Preview before installing
hermes skills install official/research/arxiv
hermes skills install openai/skills/k8s
hermes skills install https://example.com/SKILL.md --name my-skill
hermes skills update                        # Update hub-installed skills
hermes skills uninstall skill-name
```

**Inside a chat session:**
```
/skills
/skills browse
/skills search docker
/skills install official/productivity/google-workspace
/ascii-art Make a banner that says HELLO
/plan Design a REST API for a todo app
```

Installed skills become available in **new sessions**. Use `/new` or `/reset` to pick them up immediately, or add `--now` where supported.

#### How the Agent Learns Skills Itself

When the agent figures out a non-trivial workflow (or you correct it), it can call its `skill_manage` tool to create or update a skill. This is the core of the self-improving behavior described in the original transcript.

A background curator process periodically reviews agent-created skills and can archive unused ones (they are not permanently deleted).

#### Skills vs Memory (Quick Reminder)

| | Skills | Memory (USER.md / MEMORY.md) |
|---|--------|------------------------------|
| **Content** | How to do something (procedures) | Facts, preferences, environment notes |
| **Loading** | On demand (progressive disclosure) | Always injected at session start (frozen snapshot) |
| **Size** | Can be large | Strictly capped (thousands of characters) |
| **Rule of thumb** | If you’d put it in a reference document → skill | If you’d put it on a sticky note → memory |

#### Practical Next Steps

1. List what you already have: `hermes skills list` or `/skills`.
2. Browse and install 1–2 official or hub skills relevant to your work (e.g., github, research, docker, or coding-related).
3. Test them with a slash command.
4. In a real session, when the agent solves something non-trivial, ask: “Save this as a skill for next time.”

#### What You Should Have Now
- Understanding of the skills directory and progressive disclosure.
- Ability to list, browse, search, and install skills from official and community sources.
- Knowledge that the agent can create its own skills as procedural memory.
- Clear distinction between skills and the memory files from Chapter 5.

Next chapter will cover Tools, MCP servers, connectors, and plugins — the building blocks that skills and the agent use to take real actions.

---

### Chapter 7: Tools, Toolsets, MCP Servers, Connectors, and Plugins ###

This chapter covers how Hermes Agent gains capabilities beyond its core loop. Tools are the functions the agent can call. Toolsets group them. MCP servers, the Nous Tool Gateway, connectors, and plugins extend that surface. On a VPS the goal is the same as earlier chapters: give the agent enough power to improve itself (via skills, memory, and verified actions) while keeping the blast radius small.[](<https://hermesagent.com/docs/user-guide/features/tools>)

### Tools and Toolsets

A tool is a single callable function (for example `read_file`, `terminal`, `web_search`, `memory`). A toolset is a named bundle of tools. Enabling a toolset makes every tool in it available. Every tool belongs to exactly one toolset.[](<https://hermesagent.com/docs/reference/toolsets-reference>)

Common core toolsets include:

- `file` — `read_file`, `write_file`, `patch`, `search_files`
- `terminal` — `terminal`, `process_manage`
- `web` / `search` — `web_search`, `web_extract`
- `browser` — browser automation tools
- `memory`, `skills`, `todo`, `session_search`, `cronjob`, `code_execution`, `delegation`, `clarify`, `connections`
- Platform presets such as `hermes-cli` (full interactive set) and messaging variants

Composite toolsets exist for common jobs (for example `debugging` expands to file + terminal + web; `coding` is broader).[](<https://hermesagent.com/docs/reference/toolsets-reference>)

View and configure them:

```bash
hermes tools                  # interactive per-platform UI
hermes chat --toolsets "web,terminal,file,memory,skills"
```

In `~/.hermes/config.yaml` you can set platform defaults under `toolsets` or `platform_toolsets`. Dynamic toolsets appear at runtime for each enabled MCP server (`mcp-<server>`) and for plugins that register tools.[](<https://hermesagent.com/docs/user-guide/features/tools>)

On a VPS, start narrow. Prefer `hermes-cli` or an explicit list that includes `memory`, `skills`, `file`, and `terminal` only when needed. Use the `safe` toolset for research-only sessions. Terminal backends can be local, Docker, SSH, or cloud options (Modal, Daytona, etc.) — set `terminal.backend` in config.yaml and keep non-interactive shell init clean so agent commands do not hang.[](<https://hermesagent.com/docs/user-guide/features/tools>)

### MCP Servers

MCP (Model Context Protocol) lets Hermes consume tools from external processes or remote endpoints without writing native Hermes tools. Support ships with the standard install.[](<https://hermesagent.com/docs/user-guide/features/mcp>)

Add a server:

```bash
hermes mcp add filesystem --command npx --args -y @modelcontextprotocol/server-filesystem /home/hermes/projects
hermes mcp add deepwiki --url https://mcp.deepwiki.com/mcp
hermes mcp add linear --url https://mcp.linear.app/mcp --auth oauth
```

The CLI connects, lists tools, and lets you select which ones to expose. Selection is stored as `tools.include` (or you can use `tools.exclude` with globs). You can also edit `mcp_servers` directly in `~/.hermes/config.yaml`.[](<https://hermesagent.com/docs/user-guide/features/mcp>)

Example stdio entry:

```yaml
mcp_servers:
  filesystem:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/hermes/projects"]
    tools:
      include: ["read_file", "list_directory"]
```

HTTP/OAuth servers use a `url` key plus optional `auth: oauth` and headers. Secrets stay in `~/.hermes/.env` and are referenced with `${VAR}`.[](<https://hermesagent.com/docs/reference/mcp-config-reference>)

Registered tools appear as `mcp__<server>__<tool>` (for example `mcp__github__create_issue`). Each server also creates a runtime toolset `mcp-<server>`. Discovery happens at startup or on `/reload mcp`. You can manage servers from chat via the `manage_connections` tool (with user approval).[](<https://hermesagent.com/docs/user-guide/features/mcp>)

Security notes for a VPS:

- Prefer filtered include lists over loading every tool.
- Restrict filesystem roots.
- Avoid unfiltered servers with destructive actions.
- stdio servers run as child processes under the Hermes user; review what they can reach.

Hermes can also run as an MCP server (via the `mcp-serve` plugin) so other clients can talk to its messaging conversations and selected tools.[](<https://hermesagent.com/marketplace/mcp-serve>)

### Nous Tool Gateway

Paid Nous Portal subscribers get the Tool Gateway: web search/extract, image generation, text-to-speech, and cloud browser automation routed through Nous infrastructure. No separate Firecrawl, FAL, OpenAI TTS, or Browser Use accounts are required.[](<https://hermesagent.com/docs/user-guide/features/tool-gateway>)

Enable it:

```bash
hermes setup --portal          # OAuth + provider + gateway
# or
hermes model                   # switch provider, then accept gateway
# or per-tool
hermes tools                   # pick "Nous Subscription" for specific tools
```

Routing is per-tool. You can mix gateway and your own keys. Check status with `hermes portal info`, `hermes portal tools`, or `hermes status --full`. Image models are chosen once in `hermes tools` and stored in config.[](<https://hermesagent.com/docs/user-guide/features/tool-gateway>)

On a VPS this is often the simplest way to give the agent research and media tools without managing extra credentials.

### Connectors

Connectors are hosted apps (Gmail, etc.) reached through the Nous gateway. The agent can connect them via `manage_connections` after you approve. Multiple named accounts per app are supported (for example `home` and `work`). The agent must specify the account when more than one is active. You manage accounts in the Desktop app, TUI (`/connectors`), CLI (`hermes connectors`), or Nous Portal. Agents can be restricted from specific connectors via config.[](<https://hermesagent.com/docs/user-guide/features/tool-gateway>)

### Plugins

Plugins extend Hermes with tools, hooks, CLI commands, messaging platforms, memory providers, and more without modifying core. They are discovered from `~/.hermes/plugins/`, project-local directories (when enabled), and entry points. Catalog plugins are reviewed and pinned to a specific commit.[](<https://hermesagent.com/docs/user-guide/features/plugin-catalog>)

```bash
hermes plugins search memory
hermes plugins install <name>          # catalog entry at reviewed pin
hermes plugins enable <name>
hermes plugins list
hermes plugins update <name>
hermes plugins remove <name>
```

You can also install from a git repo (`hermes plugins install owner/repo`). Installing does not automatically enable; you are prompted or can pass `--enable`. Official examples include Home Assistant, Spotify, and various memory or platform plugins. Desktop plugins (for the native app) are separate.[](<https://hermesagent.com/docs/user-guide/features/plugin-catalog>)

### Practical Recommendations for a Self-Improving Agent on a VPS

1. Baseline toolsets: enable `memory`, `skills`, `file`, `session_search`, and a controlled `terminal` or Docker backend. Add `web` via the Tool Gateway if you have a Nous subscription.
2. Add MCP servers only for specific external systems (filesystem restricted to project dirs, a narrow GitHub or Linear surface, etc.). Filter aggressively.
3. Prefer the Tool Gateway for search, images, TTS, and browser when possible — fewer credentials to manage on the VPS.
4. Install plugins deliberately (memory providers, extra platforms, observability). Review what each registers.
5. Use `hermes tools` and `/tools` (or Desktop Connections) to audit what is actually available in a session.
6. Keep the non-root `hermes` user, Docker isolation where useful, and SSH key auth from earlier chapters. Tool execution still happens under that user.

With tools, MCP, the gateway, connectors, and plugins configured, the agent has a controlled set of actions it can take. The next chapters typically cover putting that together into a working self-improvement loop (skills creation, memory updates, and verification).

---

### Chapter 8: Skills System — Procedural Memory & Self-Improvement ###

Skills are the core self-improving mechanism in Hermes. They turn repeatable multi-step workflows into reusable procedural memory. The agent loads only name + short description by default (progressive disclosure), then full instructions only when needed. This keeps the context window lean even with dozens or hundreds of skills.

Skills live in `~/.hermes/skills/` (or per-profile). Bundled ones seed on install, hub/agent-created ones go to the same place. Compatible with the agentskills.io open standard.[](<https://hermesagent.com/docs/user-guide/features/skills>)

### 1. Explore What You Already Have
```bash
hermes skills list
hermes skills list --source builtin
hermes skills browse --source official
```

In chat:
```
/skills
What skills do you have?
```

Or force the skills toolset:
```bash
hermes chat --toolsets skills -q "List your skills and describe three useful ones"
```

### 2. Use Skills (Slash Commands)
Every skill becomes a slash command:
```
/architecture-diagram sketch the request flow
/github create a PR for the auth refactor
/arxiv find recent papers on speculative decoding
```

Stack up to 5:
```
/github /test-driven-development fix issue #123 and open a PR
```

Just `/skillname` loads it and lets the agent ask for details.

### 3. Create Skills the Easy Way — `/learn`
After finishing a useful multi-step task (or from docs/URL/notes):
```
/learn how I just deployed the staging server
/learn https://docs.example.com/api/quickstart
/learn the REST client in ~/projects/acme-sdk, focus on auth + pagination
```

The agent authors a standards-compliant `SKILL.md` (≤60-char description by default, proper sections, Hermes-tool framing). Large sources become knowledge-base skills with `references/` files loaded on demand.[](<https://hermesagent.com/docs/user-guide/features/skills>)

Enable write approval first (recommended for production):
```bash
# In config or via hermes config
# skills.write_approval: true
```

Then review pending skills before they activate.

### 4. Manual Skill Creation
```bash
mkdir -p ~/.hermes/skills/devops/my-deploy
```

Create `~/.hermes/skills/devops/my-deploy/SKILL.md`:
```markdown
---
name: my-deploy
description: Deploy a Node.js app to staging with Docker and health checks
version: 1.0.0
metadata:
  hermes:
    tags: [docker, deploy, node]
    category: devops
    requires_toolsets: [terminal]
---

# Deploy Staging

## When to Use
When the user asks to deploy the app to staging.

## Steps
1. Check git status and pull latest.
2. Build Docker image.
3. Run health check.
4. Confirm success and report URL.
```

Restart or start a new session. Name in frontmatter must match folder name or it is silently skipped.

### 5. Install from Skills Hub / Marketplace
```bash
hermes skills search kubernetes
hermes skills inspect openai/skills/k8s
hermes skills install openai/skills/k8s
hermes skills install official/security/1password
```

Security scan runs automatically. High-severity findings block unless `--force`. Desktop marketplace links also work via `hermes://skill/install?...`.

### 6. Key Management Commands
```bash
hermes skills check          # see upstream updates
hermes skills update
hermes skills opt-out        # stop seeding new bundled skills (nothing deleted)
hermes skills opt-out --remove   # also remove unmodified bundled ones
hermes skills reset          # reset bundled to original
```

Agent can also create/edit via the `skill_manage` tool (after enough tool calls or explicit request). Background curator periodically cleans unused skills.

### 7. Verification & Best Practices
- Start a fresh session (`/new` or `hermes`) after adding skills — the index is snapshotted at session start.
- Keep descriptions ≤60 characters (configurable via `skills.index_desc_limit`) so the Level-0 index stays small.
- Prefer `/learn` for real workflows you just did — the agent captures the exact steps, pitfalls, and tool calls that worked.
- Use conditional activation (`requires_toolsets`, `fallback_for_toolsets`) so skills only appear when relevant tools are enabled.
- For security: turn on `skills.write_approval`, review pending skills, and prefer Docker/SSH terminal backend when skills run shell commands.

**Next chapter preview (Chapter 9):** Messaging Gateway & Multi-Channel (Telegram, Discord, Slack, etc.) — one agent, same memory/skills, many surfaces.

---

### Chapter 9: Messaging Gateway — One Agent, Many Surfaces ###

The gateway is a single long-running process that connects your Hermes agent to 20+ platforms (Telegram, Discord, Slack, WhatsApp, Signal, Email, Matrix, Mattermost, Microsoft Teams, Feishu/Lark, Home Assistant, and more). The same SOUL, memory files, skills, and sessions are shared across every channel. Cron jobs, voice replies, and background processes also flow through it.[](<https://hermesagent.com/docs/user-guide/messaging>)

### 1. Prerequisites
- Hermes already installed and working in CLI (`hermes doctor` clean).
- A model provider configured (`hermes model` or `hermes setup --portal`).
- For 24/7 VPS use: the gateway should run as a service (covered below).

### 2. Interactive Setup (Recommended)
```bash
hermes gateway setup
```
Arrow-key wizard shows which platforms are already configured, walks you through credentials, and offers to start/restart the gateway when finished. Credentials go to `~/.hermes/.env`; enable flags go to `config.yaml` under `platforms.<name>.enabled`.

### 3. Quick Start with Telegram (Easiest Platform)
1. In Telegram, message **@BotFather** → `/newbot` → choose name and username ending in `bot`. Copy the token (`1234567890:AAH...`).
2. Get your numeric user ID from **@userinfobot**.
3. Run the wizard and select Telegram, or manually edit:
   ```bash
   # ~/.hermes/.env
   TELEGRAM_BOT_TOKEN=1234567890:AAH...
   TELEGRAM_ALLOWED_USERS=123456789
   ```
4. Enable if needed in `~/.hermes/config.yaml`:
   ```yaml
   platforms:
     telegram:
       enabled: true
   ```

**Security note**: Always set an allowlist. Without it the gateway refuses messages by default. Never enable open access on a VPS that can run shell commands.

### 4. Other Common Platforms (Same Pattern)
| Platform     | Credentials needed                          | Notes                                      |
|--------------|---------------------------------------------|--------------------------------------------|
| Discord      | Bot token + Message Content Intent enabled | Invite bot to server; optional guild/channel filters |
| Slack        | `xoxb-` bot token + `xapp-` app token (Socket Mode) | Use `hermes slack manifest --write` for the app manifest |
| WhatsApp     | QR / session via bridge or Cloud API      | Longer setup; good for non-Telegram users |
| Signal       | signal-cli + phone number                  | Highest privacy                            |

Run `hermes gateway setup` for any of them — the wizard knows the required fields.

### 5. Run the Gateway
Foreground (debugging):
```bash
hermes gateway
```

As a persistent service (recommended for VPS):
```bash
hermes gateway install          # user service (systemd on Linux / launchd on macOS)
sudo loginctl enable-linger $USER   # Linux: survive logout
hermes gateway start
hermes gateway status
```

System-wide boot service (Linux only):
```bash
sudo hermes gateway install --system
```

Useful commands:
```bash
hermes gateway stop
hermes gateway restart
hermes gateway status --system
```

Logs: `~/.hermes/logs/gateway.log`

### 6. Using It from Chat
Once the gateway is running, message your bot. Common slash commands work the same as CLI (`/new`, `/resume`, `/skills`, `/model`, etc.).

In groups the agent can stay silent unless mentioned. It supports intentional silence tokens (`[SILENT]`, `NO_REPLY`) for hooks and automation so it does not spam.

Per-platform toolsets exist (`hermes-telegram`, `hermes-discord`, etc.) so you can restrict capabilities by channel if desired.

### 7. Verification Checklist
- `hermes gateway status` shows the platform as connected.
- Send a test message from the allowed user → agent replies.
- Start a new session on the platform and confirm memory/skills are available.
- Trigger a simple skill (`/skills` or a known slash command).
- Check that non-allowlisted users are rejected.

### 8. Production Tips for VPS
- Prefer the user service + `enable-linger` over foreground processes.
- After `hermes update`, restart the gateway so it picks up the new unit file.
- Keep allowlists tight. Use DM pairing (`hermes pairing approve`) as an alternative for temporary access.
- For heavier isolation, combine with the Docker or SSH terminal backend (configured earlier).
- Monitor `gateway.log` and consider the built-in event-loop watchdog on Linux.

**Next chapter preview (Chapter 10):** Scheduled Tasks (Cron) — natural-language or cron-expression jobs that run autonomously, deliver results to any platform, and support skills/memory.

---

### Chapter 10: Scheduled Tasks (Cron) — Autonomous, Recurring Work ###

Cron jobs let Hermes run tasks on a schedule without you being present. The gateway’s scheduler ticks every 60 seconds, starts a fresh agent session for each due job, optionally injects skills, and delivers the result to any configured platform (or local/inbox). Jobs are stored in `~/.hermes/cron/jobs.json`.

**Critical requirement**: the gateway must be running (`hermes gateway` or the installed service). CLI-only sessions do not fire cron jobs.

### 1. Schedule Formats
| Format | Example | Behavior |
|--------|---------|----------|
| Relative delay | `30m`, `2h`, `1d` | One-shot |
| Interval | `every 2h`, `every 30m` | Recurring |
| Natural language | `every weekday at 9am`, `daily at 7:30` | Recurring (agent translates) |
| Cron expression | `0 9 * * 1-5` | Standard 5-field |
| ISO timestamp | `2026-12-25T09:00:00Z` | One-shot |

### 2. Create Jobs
**In chat** (easiest):
```
/cron add "every 2h" "Check server status and report only if something is wrong"
/cron add "0 9 * * 1-5" "Morning brief: calendar, inbox summary, top AI news" --deliver telegram
/cron add "every 1h" "Summarize new feed items" --skill blogwatcher
```

**CLI**:
```bash
hermes cron create "every 2h" "Check server status" --name "server-check" --deliver telegram
hermes cron create "0 9 * * 1" "Weekly AI digest under 500 words" --skill research --deliver telegram
hermes cron create "every 1h" "Use both skills" --skill blogwatcher --skill maps --name "combo"
```

**Natural language** (agent uses `cronjob_manage` tool):
```
Every morning at 9am, check Hacker News for AI news and send me a summary on Telegram.
```

### 3. Delivery Options
- `origin` (default on messaging) — back to the chat that created the job
- `telegram`, `discord`, `slack`, etc. — specific platform home channel
- `local` — save to local file only
- `inbox` — Desktop/Web Inbox as an unread session you can reply to

### 4. Skills, Workdir & Model Control
Attach skills so the job loads procedural memory:
```bash
hermes cron create "0 9 * * *" "Audit open PRs" --skill github --workdir /home/hermes/projects/acme
```

Model resolution at fire time: per-job pin → `cron.model` in config → main agent model.  
Pin the current model: `--pin`. Set a fleet default: `hermes config set cron.model <name>`.

### 5. No-Agent (Script-Only) Mode — Zero LLM Cost
Perfect for watchdogs that should stay silent unless something is wrong:
```bash
cat > ~/.hermes/scripts/memory-watchdog.sh << 'EOF'
#!/usr/bin/env bash
RAM_PCT=$(free | awk '/^Mem:/ {printf "%d", $3 * 100 / $2}')
if [ "$RAM_PCT" -ge 85 ]; then
  echo "⚠ RAM ${RAM_PCT}% on $(hostname)"
fi
EOF
chmod +x ~/.hermes/scripts/memory-watchdog.sh

hermes cron create "every 5m" --no-agent --script memory-watchdog.sh --deliver telegram --name "memory-watchdog"
```
Empty stdout = silent (no message delivered).

### 6. Management Commands
```bash
hermes cron list                  # all jobs, state, next run
hermes cron status                # scheduler alive?
hermes cron run <job_id>          # trigger immediately (async)
hermes cron pause <job_id>
hermes cron resume <job_id>
hermes cron edit <job_id> --schedule "every 4h"
hermes cron remove <job_id>
hermes cron doctor                # health check
hermes cron notepad <job_id> set cursor 42   # small persistent state between runs
```

In chat: `/cron list`, `/cron run <id>`, `/cron pause <id>`, etc.

### 7. Important Behaviors & Safety
- Every run starts with a **fresh session**. Prompts must be fully self-contained — the job cannot see previous chats or “what we discussed yesterday.”
- Cron sessions cannot create more cron jobs (prevents runaway loops).
- Preflight validation checks credentials, skills, and delivery targets before spending tokens. Failures set `blocked_config` and alert once.
- Catch-up window exists for missed fires (configurable per job).
- Use `hermes cron notepad` for small cursors/state between runs.

### 8. Verification
1. Confirm gateway is running: `hermes gateway status`
2. Create a short one-shot: `/cron add "2m" "Say hello and confirm you ran"`
3. Watch it fire and deliver.
4. Check `hermes cron list` and logs if needed.
5. Test a skill-backed or no-agent job.

**Production tip for VPS**: Keep the gateway as a systemd user service. After any `hermes update`, restart the gateway so the scheduler picks up changes. Prefer self-contained prompts and no-agent scripts for high-frequency cheap checks.

**Next chapter preview (Chapter 11):** Delegation & Subagents — spawn isolated child agents for parallel work, restricted toolsets, and context isolation so large tasks don’t flood your main session.

---

**Chapter 11: Delegation & Subagents — Parallel Isolated Work**

`delegate_task` spawns child agents that each get a fresh conversation, their own terminal session, and the parent’s enabled toolsets. Only the final summary returns to the parent — intermediate tool calls never enter your context window. This is the main way to keep large or parallel work from flooding the main session.[](<https://hermesagent.com/docs/guides/delegation-patterns>)

### 1. When to Use It
**Good candidates**
- Reasoning-heavy subtasks (debugging, code review, research synthesis)
- Parallel independent workstreams
- Tasks that would generate large intermediate data
- Fresh-context work where you want no bias from prior conversation

**Use something else**
- Single tool call → call the tool directly
- Mechanical multi-step pipelines → `execute_code`
- Tasks that need user clarification → children cannot use `clarify`
- Long-running durable work that must survive restarts → cron instead

### 2. Single Task Example
Ask naturally:
```
Review the authentication module at src/auth/ for security issues.
Check for SQL injection, JWT problems, password handling, and session management.
Fix anything you find and run the tests.
```

The agent will typically call something equivalent to:
```
delegate_task(
  goal="Review src/auth/ for security issues and fix any found",
  context="""Project at /home/hermes/webapp. Python 3.11, Flask, PyJWT, bcrypt.
  Auth files: src/auth/login.py, src/auth/jwt.py, src/auth/middleware.py
  Test command: pytest tests/auth/ -v
  Focus on SQL injection, JWT validation, password hashing, session management.
  Fix issues and verify tests pass."""
)
```

### 3. Parallel Batch
```
Research these three topics in parallel and give me a short structured summary of each:
1. Current state of WebAssembly outside the browser
2. RISC-V server chip adoption
3. Practical quantum computing applications
```

Or explicit batch form (up to the concurrency limit):
```
delegate_task(tasks=[
  {"goal": "Research WebAssembly outside the browser", "context": "Focus on runtimes, WASI, cloud/edge use cases"},
  {"goal": "Research RISC-V server chips", "context": "Focus on shipping chips, cloud providers, software ecosystem"},
  {"goal": "Research practical quantum computing", "context": "Focus on error correction, real use cases, key companies"}
])
```

### 4. Critical Rule — Context Isolation
Subagents start with a completely fresh conversation. They know **nothing** about your prior chat.  
You must put everything they need into `goal` + `context`: absolute paths, error messages, project structure, constraints, test commands, and expected output format.  
“Fix the bug we were discussing” will fail.

### 5. Configuration (`~/.hermes/config.yaml`)
```yaml
delegation:
  max_concurrent_children: 10     # default; floor 1, no hard ceiling
  max_spawn_depth: 1              # 1 = flat (children cannot delegate further)
  # max_iterations: null          # null = unlimited; set positive int to cap turns
  # orchestrator_enabled: false   # force all children to be leaves
```

- Children inherit the parent’s enabled toolsets (they cannot widen them).
- Leaf children (default) cannot call `delegate_task`, `clarify`, `memory`, `send_message`, `cronjob_manage`, or `desktop_project`.
- Raise `max_spawn_depth` only when you intentionally want nested orchestration (cost multiplies).

### 6. Best-Practice Patterns
- **Gather then analyze**: use `execute_code` for cheap mechanical data collection, then one `delegate_task` for the reasoning step.
- **Multi-file work**: split across children that touch different files; reconcile shared files yourself afterward.
- **Verification**: treat summaries as claims. Re-run tests or inspect the diff yourself.
- For cost control on fleets of simple tasks, set a positive `max_iterations`.

### 7. Verification
1. Start a session with the needed toolsets enabled (e.g. web + terminal + file).
2. Ask for a small parallel research task (3 topics).
3. Confirm intermediate tool calls stay out of your main context and only summaries return.
4. Check that a deliberately vague request fails or produces poor results — then improve the context you supply.

**Production notes for VPS**
- Delegation is process-local and tied to the owning session. Session close, `/new`, or process restart can cancel in-progress children. Use cron for work that must survive.
- On a constrained VPS, keep `max_concurrent_children` modest (4–8) to avoid memory/CPU spikes.
- Combine with Docker/SSH terminal backend for stronger isolation.

**Next chapter preview (Chapter 12):** Event Hooks & Extensibility — run custom code at key lifecycle points (tool calls, session start/end, message delivery, etc.) for logging, guardrails, alerts, and custom behavior.

---

### Chapter 12: Event Hooks & Extensibility ###

Hermes has four complementary hook systems that let you run custom code at key lifecycle points without modifying core code. Errors in hooks are isolated and logged — a broken hook never crashes the agent.[](<https://hermesagent.com/docs/user-guide/features/hooks>)

### 1. The Four Systems

| System | Where declared | Runs in | Best for |
|--------|----------------|---------|----------|
| **Gateway hooks** | `HOOK.yaml` + `handler.py` in `~/.hermes/hooks/<name>/` | Gateway only | Logging, alerts, external webhooks |
| **Plugin hooks** | `ctx.register_hook()` inside a plugin | CLI + Gateway | Tool interception, metrics, guardrails |
| **Shell hooks** | `hooks:` block in `config.yaml` pointing at scripts | CLI + Gateway + Desktop/TUI | Drop-in scripts, blocking, formatting |
| **Outbound webhooks** | `hooks.outbound:` list in `config.yaml` | CLI + Gateway | Push signed events to external HTTP endpoints |

### 2. Gateway Hooks (Simplest for VPS Logging/Alerts)

Create a directory under `~/.hermes/hooks/`:

```bash
mkdir -p ~/.hermes/hooks/activity-logger
```

**HOOK.yaml**
```yaml
name: activity-logger
description: Log agent activity
events:
  - agent:start
  - agent:end
  - agent:step
  - session:start
  - command:*
```

**handler.py**
```python
import json
from datetime import datetime
from pathlib import Path

LOG = Path.home() / ".hermes" / "logs" / "activity.jsonl"

async def handle(event_type: str, context: dict):
    LOG.parent.mkdir(parents=True, exist_ok=True)
    entry = {
        "ts": datetime.now().isoformat(),
        "event": event_type,
        **context,
    }
    with open(LOG, "a") as f:
        f.write(json.dumps(entry) + "\n")
```

Restart the gateway. The handler function must be named `handle`. It receives `event_type` and a `context` dict. Both sync and async work.

**Useful gateway events**
- `gateway:startup`, `session:start` / `session:end` / `session:reset`
- `agent:start` / `agent:step` / `agent:end`
- `command:*` (any slash command)
- `reaction:added` / `reaction:removed` (Slack)

**Trust model**: Placing a valid `HOOK.yaml` + `handler.py` is the opt-in. Review the code before you put it there — the hook runs with the same privileges as the gateway.

### 3. Shell Hooks (No Python Required)

In `~/.hermes/config.yaml`:
```yaml
hooks:
  pre_tool_call:
    - matcher: "terminal|execute_code"   # optional regex
      command: "~/.hermes/agent-hooks/audit-tool.sh"
  post_tool_call:
    - command: "~/.hermes/agent-hooks/log-result.sh"
```

Scripts receive a JSON payload on stdin and communicate via exit codes / stdout. Exit code 2 can block a tool call (Claude Code / Cursor compatible).

### 4. Plugin Hooks & Outbound Webhooks

- **Plugin hooks**: Register from a plugin’s `register(ctx)` with `ctx.register_hook("pre_tool_call", callback)`. Full power for guardrails and transforms (e.g. `pre_tool_call` can block or modify args; `transform_tool_result` can rewrite results).
- **Outbound webhooks**: Configure endpoints that receive signed JSON when selected events fire:
  ```yaml
  hooks:
    outbound:
      - name: metrics
        url: https://your-endpoint.example.com/hermes
        events: [post_tool_call, on_session_end]
        secret_env: HERMES_OUTBOUND_SECRET
  ```

### 5. Practical Examples for Self-Improving / Production Agents

- **Long-task alert** (gateway hook on `agent:step`): notify Telegram when iteration count exceeds a threshold.
- **Command usage logger** (gateway hook on `command:*`): track which skills/slash commands are used.
- **Tool audit** (shell or plugin `pre_tool_call` / `post_tool_call`): log or restrict sensitive commands.
- **BOOT.md pattern**: community approach — a gateway hook on `gateway:startup` that spawns a one-shot agent run of a checklist stored in `~/.hermes/BOOT.md`.
- **External integration**: outbound webhook or gateway hook that POSTs session/agent events to your monitoring system.

### 6. Verification
1. Create a minimal gateway hook that logs `session:start` and `agent:start`.
2. Restart the gateway: `hermes gateway restart`.
3. Send a message to your bot and confirm the log file is written.
4. Check gateway logs for any hook loading or execution errors.
5. Test a shell hook that simply echoes the tool name (non-blocking first).

**Production notes**
- Gateway hooks only load in the gateway process — perfect for 24/7 VPS monitoring.
- Prefer fail-open for most logging hooks; use fail-closed carefully for security guardrails.
- Keep hooks lightweight — heavy work should be offloaded (e.g. queue to another process).
- After `hermes update`, restart the gateway so new hooks are discovered.

**Next chapter preview (Chapter 13):** Advanced Self-Improvement Loops — combining persistent memory, agent-created skills, cron, delegation, and hooks into closed-loop improvement (reflection, skill refinement, risk registers, verification).

---

### Chapter 13: Advanced Self-Improvement Loops ###

Hermes improves by writing files, not by changing model weights. The closed loop is: observe a multi-step workflow → distill a reusable skill or memory entry → reuse it on later tasks → refine from corrections or failures. Skills are procedural memory (how to do something); MEMORY.md / USER.md are declarative facts. Both are snapshotted at session start.[](<https://hermesagent.com/docs/user-guide/features/memory>)

### 1. Core Mechanisms

| Mechanism | What it stores | Trigger | Tool / command |
|-----------|----------------|---------|----------------|
| **Skills** | Step-by-step procedures, pitfalls, verification | After complex task, error recovery, user correction, or background review | `skill_manage` (create/patch/edit), `/learn`, `/refine` |
| **Memory** | Short facts about environment, conventions, user prefs | Proactively or on nudge | `memory` tool (add/patch/remove) |
| **Session search** | Past conversation traces | On demand | Built-in FTS5 |
| **Background review** | Optional post-turn analysis | After turns (configurable cadence) | Automatic or `/refine` |

Skills live as `SKILL.md` under `~/.hermes/skills/` (agentskills.io format) and load only when relevant (progressive disclosure). Memory files have hard character limits (MEMORY.md ≈ 2,200 chars, USER.md ≈ 1,375).

### 2. Practical Closed-Loop Setup on VPS

1. **Enable the basics** (already covered in earlier chapters):
   - Memory files exist and are non-empty.
   - Skills directory is writable.
   - Prefer `skills.write_approval: true` and `memory.write_approval: true` initially so you can review what the agent writes (`/skills pending`, `/memory pending`).

2. **Force skill capture on real work**:
   ```
   /learn the workflow we just used to deploy the service
   ```
   or simply finish a multi-step task and let the agent call `skill_manage`.

3. **Scheduled reflection** (cron from Chapter 10):
   ```bash
   hermes cron create "every day at 2am" \
     "Review yesterday’s sessions and skills. Patch any skills that had workarounds. Consolidate MEMORY.md. List any risks or incomplete tasks." \
     --deliver telegram
   ```

4. **Verification loop** (use hooks + cron):
   - Gateway or shell hook on `post_tool_call` / `agent:end` logs outcomes.
   - A daily cron job that re-runs a verification skill (e.g., “run the smoke tests for the last skill you created”).

5. **Delegation for parallel refinement**:
   Spawn children to review different skills or analyze session logs in parallel, then synthesize improvements.

### 3. Recommended Configuration Snippets

```yaml
# ~/.hermes/config.yaml excerpts
memory:
  write_approval: true          # stage until you approve
skills:
  write_approval: true
  creation_nudge_interval: 10   # or 15; 0 disables nudge
auxiliary:
  background_review:
    enabled: true
    # provider/model: cheaper model optional for review only
```

After approving a few skills and memory entries, you can relax `write_approval` once you trust the pattern.

### 4. Example Self-Improvement Cycle

1. User asks for a non-trivial task (e.g., “set up a new Docker service with health checks”).
2. Agent solves it, hits one dead-end, finds a workaround.
3. Agent (or background review) creates/patches a skill containing the working steps + the pitfall.
4. Next similar request loads the skill → fewer tokens, higher success rate.
5. Nightly cron reviews recent skills and memory, patches stale advice, and reports via Telegram.
6. Human occasionally runs `/skills list` and `/journey` to inspect and prune.

### 5. Risk Controls for Production

- Always start with write approval gates.
- Use character limits and session boundaries (`/new` at natural points) so memory stays focused.
- Prefer skills for procedures; reserve MEMORY.md for durable facts that every session needs.
- Combine with hooks (Chapter 12) for audit trails of every skill/memory write.
- For stronger isolation, run the agent under a restricted user and review staged files before approval.

### 6. Verification
1. Complete a multi-step task and confirm a new or patched skill appears (`hermes skills list` or `ls ~/.hermes/skills`).
2. Check memory files grew appropriately and stay under limits.
3. Start a fresh session (`/new`) and confirm the skill is available and the memory snapshot reflects the latest entries.
4. Run a scheduled reflection job and verify it reports useful updates.

**Next chapter preview (Chapter 14):** Production Hardening & Monitoring — backups of `~/.hermes`, resource limits, log rotation, health checks, update strategy, and disaster recovery for a 24/7 VPS agent.

---

### Chapter 14: Production Hardening & Monitoring ###

A 24/7 VPS agent needs reliable backups, controlled updates, resource awareness, and simple health checks. Hermes stores all user state (config, memory, skills, sessions, cron jobs, keys) under `~/.hermes/`. The code itself is separate and can be reinstalled.[](<https://everpod.ai/guides/update-hermes-agent>)

### 1. Backup Strategy

**Full portable backup**
```bash
# Create a timestamped zip of the entire Hermes home
hermes backup
# or explicit path + keep last N
hermes backup -o ~/backups/hermes-$(date +%F).zip -k 7
```

The archive includes config, `.env`, memory, skills, sessions, cron jobs, and credentials. Treat it as sensitive. Store copies off the VPS (another host, object storage, or encrypted volume).

**Quick pre-update snapshot**
```bash
hermes backup --quick --label pre-upgrade
# or force full backup on update
hermes update --backup
```

In `config.yaml` you can make full backups automatic before updates:
```yaml
updates:
  pre_update_backup: full   # default is quick; off disables
```

**Restore**
```bash
hermes import ~/backups/hermes-2026-12-23.zip
```
Test restores on a non-production home directory first. Absolute paths in cron jobs or config may need adjustment after migration (`hermes cron doctor` helps).

**Recommended schedule (cron, `--no-agent`)**
```bash
# Nightly full backup, keep 7
hermes cron create "every day at 2am" --no-agent --script "hermes backup -k 7 > /dev/null"

# Morning check that a recent backup exists
hermes cron create "every day at 8am" --no-agent --script \
  'find ~ -maxdepth 1 -name "hermes-backup-*.zip" -mtime -1 | grep -q . || echo "No fresh Hermes backup"'
```

### 2. Update Strategy

```bash
hermes update --check          # see if behind
hermes update --plan           # preview services that will restart
hermes update                  # apply (creates pre-update snapshot by default)
hermes update --backup         # force full zip first
hermes doctor                  # verify after update
hermes gateway status          # confirm messaging is up
```

Source installs track the stable channel by default. After update, restart the gateway if it does not restart automatically. Keep at least one known-good backup before major updates.

### 3. Health Checks & Monitoring

Run regularly (manually or via cron):
```bash
hermes doctor
hermes gateway status
hermes cron list
```

Useful checks:
- Disk space (session DB and logs grow)
- Memory / CPU of the gateway process
- Recent errors in `~/.hermes/logs/`
- Cron job success (use `--deliver` or hooks to alert)

Example lightweight watchdog script (from earlier chapters) can also watch disk and gateway process.

### 4. Resource Limits & Hardening

- Run as the non-root `hermes` user (Chapter 2).
- Prefer Docker or SSH terminal backend for stronger isolation.
- Set reasonable concurrency:
  ```yaml
  delegation:
    max_concurrent_children: 4   # lower on small VPS
  ```
- Monitor open files / processes; Hermes applies a soft `nofile` limit on long-running surfaces.
- Rotate or truncate large logs under `~/.hermes/logs/` if they grow unbounded.
- Restrict network exposure (ufw, Tailscale, allowlists already covered).

### 5. Disaster Recovery Checklist

1. Off-site backup of the latest `hermes backup` zip.
2. Documented restore steps (tested once).
3. Known-good version pin or snapshot before updates.
4. Gateway service managed by systemd so it restarts on reboot.
5. Alert path (Telegram/Discord) for backup failure, high disk, or gateway down.

### 6. Verification
1. Create a backup and confirm the zip contains `config.yaml`, `memories/`, `skills/`, and `.env`.
2. Copy the zip off the VPS.
3. Run `hermes update --check` and `hermes doctor`.
4. Confirm a scheduled backup job appears in `hermes cron list` and produces a fresh zip.

**Next chapter preview (Chapter 15):** Multi-Profile & Team Use — running multiple isolated agents on one VPS, profile export/import, shared vs private data, and basic multi-user considerations.

---

### Chapter 15: Multi-Profile & Team Use ###

A profile (also called an agent in the docs) is a fully isolated Hermes home directory. Each one has its own `config.yaml`, `.env`, `SOUL.md`, memories, skills, sessions, cron jobs, and state database. This lets you run a coding assistant, a personal bot, a research agent, or separate agents for different people on the same VPS without mixing state.[](<https://hermesagent.com/docs/user-guide/profiles>)

### 1. Critical Rule
Never point two running agent processes at the same home directory. Both write memory; each loads the other’s writes at the next session start, so state compounds into something neither of you configured. Use separate profiles. If agents need shared facts, use an external memory provider instead of sharing a home.

### 2. Quick Start

```bash
# Create a blank profile + shell alias
hermes profile create coder

# Configure it (or inherit keys/model)
coder setup
coder chat

# Or use the -p flag from anywhere
hermes -p coder chat
hermes -p coder doctor
```

The alias (`coder`) is created in `~/.local/bin` and works with every subcommand.

### 3. Creation Options

| Command | What it copies |
|---------|----------------|
| `hermes profile create name` | Blank + bundled skills; inherits current keys/model (bot tokens left out) |
| `hermes profile create name --clone` | config, .env, SOUL.md, skills, MEMORY.md + USER.md (fresh sessions & cron) |
| `hermes profile create name --clone-all` | Almost everything except session history, state.db, and cron jobs |
| `hermes profile create name --clone-from other` | Clone from a specific source |
| `--no-credentials` | Start with no keys/model (run setup afterward) |
| `--isolated-auth` | Copy logins instead of sharing root auth.json |

Messaging channels (bot tokens, allowlists) are never cloned by default — a bot token can only belong to one agent. Configure each profile’s own bots.

### 4. Management Commands

```bash
hermes profile list
hermes profile show coder
hermes profile use coder          # sticky default for this shell
hermes profile rename coder dev
hermes profile export coder -o coder.tar.gz
hermes profile import coder.tar.gz --name restored
```

**Export vs full backup**
- `hermes profile export` → single profile as `.tar.gz`, credentials stripped (safe to share).
- `hermes backup` → entire Hermes home including keys (for full migration).

### 5. Gateways & Services
One messaging gateway process can serve multiple profiles (multiplex). Creating a new profile while a gateway is running can bring its bots live without a full restart. Each profile still keeps its own tokens, allowlists, cron jobs, and sessions. Use different bot tokens per profile to avoid conflicts.

Persistent services (systemd) should target the correct profile home or use the `-p` flag / alias.

### 6. Team / Multi-User Patterns on a VPS

- One OS user (`hermes`) owns all profiles; use OS permissions + profile isolation rather than multiple system accounts if you want simplicity.
- Give each team member or role its own profile (`alice`, `ops`, `research`).
- Export a profile (credentials stripped) and import it on another machine for onboarding.
- For shared procedural knowledge, publish skills to a git repo or use agent distributions (`hermes profile install github.com/org/agent-distro`).
- Never share `.env` or `auth.json` across untrusted users.

### 7. Verification
1. Create a test profile: `hermes profile create test --clone`.
2. Confirm `hermes profile list` shows it and the alias works (`test chat`).
3. Make a memory or skill change in the new profile and verify it does not appear in the default profile.
4. Export and re-import the profile to confirm portability.
5. Check that a gateway can see both profiles without token conflicts.

**Next chapter preview (Chapter 16):** Security Hardening & Risk Controls — write approval gates, tool restrictions, secret handling, content guards, and practical risk registers for a production self-improving agent.

---

### Chapter 16: Security Hardening & Risk Controls ###

Hermes uses a defense-in-depth model. For a production self-improving agent on a VPS, the most important controls are command approvals, write gates on memory/skills, file-write protections, and isolation. Prompt instructions in SOUL.md are guidance only — runtime gates enforce boundaries.[](<https://hermesagent.com/docs/user-guide/security>)

### 1. Dangerous Command Approval

Configured in `config.yaml`:

```yaml
approvals:
  mode: smart          # smart (default) | manual | off
  timeout: 300         # seconds; unanswered = deny (fail-closed)
  cron_mode: deny      # what cron jobs do on dangerous commands
  single_query_mode: deny
  unattended_mode: deny
  deny:                # always-blocked patterns (survive even YOLO)
    - "rm -rf *"
    - "git push --force*"
    - "*curl*|*sh*"
```

- **smart** (default): auxiliary model auto-approves low-risk, auto-denies clear danger, escalates uncertain cases.
- **manual**: always prompt on flagged commands.
- **off**: equivalent to `--yolo` (use only in trusted/disposable environments).

Hardline blocklist (always on, no override): `rm -rf /`, fork bombs, `mkfs` on root devices, etc.

Permanent allowlist entries are written to `config.yaml` when you choose “Always”. Review them periodically.

### 2. Memory & Skill Write Gates

Default is off (writes happen immediately). Turn them on for production:

```yaml
memory:
  write_approval: true
skills:
  write_approval: true
  # optional: skills.guard_agent_created: true
```

With the gates on:
- Interactive sessions prompt inline.
- Background / messaging / cron stages the change under `~/.hermes/pending/`.
- Review with:
  ```
  /memory pending
  /memory approve <id>
  /memory reject <id>
  /skills pending
  /skills diff <id>
  /skills approve <id>
  ```

These gates cover the dedicated `memory` and `skill_manage` tools. They do not block generic `write_file` / `patch` or shell commands.

### 3. File Write Safety

- Protected-path denylist always blocks writes to credential stores, `~/.ssh/`, `~/.aws/`, `/etc/sudoers`, Hermes `.env`, etc. (no prompt, no override).
- Optional sandbox: set `HERMES_WRITE_SAFE_ROOT` to restrict `write_file`/`patch` to listed prefixes. Official Docker image sets it to `/opt/data`. Do not set this casually on a VPS if you still want the agent to edit its own skills/cron.

### 4. Isolation & Least Privilege

- Prefer Docker (or SSH) terminal backend over local.
- Keep the agent under the non-root `hermes` user.
- Use separate profiles for high-risk or credential-free work (`hermes profile create risky --no-credentials`).
- Gateway allowlists + DM pairing already limit who can talk to the agent.
- MCP servers marked `trust: untrusted` require consent for write operations (skipped under YOLO).

### 5. Practical Risk Register (Recommended)

| Risk | Control | Notes |
|------|---------|-------|
| Destructive shell command | approvals.mode + hardline blocklist | Fail-closed on timeout |
| Poisoned memory/skill | write_approval gates + periodic review | Stage & approve |
| Secret leakage | Protected paths + redact_secrets | Never commit .env |
| Unauthorized access | Gateway allowlists + OS user | Separate profiles |
| Unattended dangerous action | cron_mode / unattended_mode: deny | Default |
| Supply-chain skill | Manual review before install | Scanner is advisory |

### 6. Recommended Production Baseline

```yaml
approvals:
  mode: smart
  cron_mode: deny
  unattended_mode: deny
memory:
  write_approval: true
skills:
  write_approval: true
security:
  redact_secrets: true
```

Run `hermes doctor` after changes. Test a dangerous command and a memory write to confirm gates behave as expected.

### 7. Verification
1. Confirm `approvals.mode` and write gates in `hermes config`.
2. Trigger a flagged command and verify prompt or deny.
3. Make a memory or skill change and confirm it appears in `/memory pending` or `/skills pending`.
4. Check that protected paths (e.g. `.env`) cannot be overwritten via `write_file`.

**Next chapter preview (Chapter 17):** Advanced Memory Providers & External Knowledge — switching from built-in files to external providers, vector stores, and hybrid memory strategies for larger or multi-agent setups.

---

### Chapter 17: Advanced Memory Providers & External Knowledge ###

Built-in memory is two curated Markdown files (`MEMORY.md` and `USER.md`) loaded as a frozen snapshot at the start of each session. They are intentionally small (default ~2200 and ~1375 characters) and work well for standing facts and preferences. External memory providers add unbounded or semantic recall alongside them. Only one external provider can be active at a time; the built-in files always remain active.[](<https://hermesagent.com/docs/user-guide/features/memory-providers>)

### 1. How External Providers Work

When a provider is active, Hermes automatically:
1. Injects provider context into the system prompt.
2. Prefetches relevant memories before each turn (background, non-blocking).
3. Syncs conversation turns to the provider after each response.
4. Extracts memories on session end (where the provider supports it).
5. Mirrors built-in memory writes to the provider.
6. Registers provider-specific tools so the agent can search/store/manage memories.

Secrets are scrubbed before data reaches a provider (same scrub as chat/cron delivery, plus extra URL credential masking).

### 2. Quick Start

```bash
hermes memory setup      # interactive picker + configuration
hermes memory status     # see what is active
hermes memory off        # disable external provider (built-in unchanged)
```

Or set manually in `config.yaml`:
```yaml
memory:
  provider: holographic   # or honcho, hindsight, mem0, openviking, etc.
```

Install the plugin first from the catalog:
```bash
hermes plugins install holographic
# then hermes memory setup or hermes plugins → select Memory Provider
```

### 3. Provider Comparison (High-Level)

| Provider | Storage | Best for | Notes |
|----------|---------|----------|-------|
| **Holographic** | Local SQLite | Free, local, no keys | HRR-style queries, trust scoring; simplest start |
| **OpenViking** | Self-hosted | Filesystem hierarchy, tiered loading | Free (AGPL), needs server |
| **Honcho** | Cloud or self-hosted | Multi-agent user modeling | Dialectic reasoning, peer cards |
| **Mem0** | Cloud / self-hosted / OSS | Automatic fact extraction | Server-side dedupe |
| **Hindsight** | Cloud or local | Knowledge-graph + reflect | Synthesis step |
| **Supermemory** | Cloud / local | Semantic memory | Context fencing |
| Others (ByteRover, RetainDB, community) | Varies | Experimental / specialized | Check support status |

Community plugins (e.g. Chronicle, Nyx, OpenLTM, Qdrant-memory) also exist and follow the same “one active provider” rule.

### 4. Recommended Starting Path

1. Stay on built-in memory until you hit the character limits or need semantic recall across many sessions.
2. Start with **Holographic** (local, zero extra services) or a self-hosted option if you already run vector/graph stores.
3. Run `hermes memory setup` and test with a few facts that should survive a `/reset` or new session.
4. Confirm `hermes memory status` shows the provider as active.
5. Keep `memory.write_approval: true` (Chapter 16) so external writes can still be reviewed.

### 5. Hybrid Strategy Tips

- Built-in files = high-priority standing facts the agent should always see.
- External provider = larger searchable history, extracted facts, or cross-session modeling.
- Session search (`session_search` tool) remains available for exact past messages regardless of provider.
- For multi-profile setups, some providers (e.g. Honcho) support per-agent peers while sharing a user workspace.
- Prefer local/self-hosted providers on a VPS when data residency or cost matters.

### 6. Verification
1. `hermes memory status` shows the chosen provider as active.
2. Store a distinctive fact via the agent, start a new session, and confirm it can be recalled.
3. Check that built-in `MEMORY.md` / `USER.md` still load and that write-approval (if enabled) still stages changes.
4. Inspect provider logs or storage location to confirm data is being written.

**Next chapter preview (Chapter 18):** MCP Servers & Tool Gateway — connecting external tools, Nous Tool Gateway, credential isolation, and safe MCP patterns for production.

---

### Chapter 18: MCP Servers & Tool Gateway ###

MCP (Model Context Protocol) lets Hermes connect to external tool servers so the agent can use tools that already exist elsewhere (GitHub, databases, filesystems, internal APIs, etc.). Tools are discovered at startup or on `/reload mcp` and appear with the prefix `mcp__<server>__<tool>`.[](<https://hermesagent.com/docs/user-guide/mcp>)

### 1. Quick Start

MCP support ships with the standard install. Add a server in `~/.hermes/config.yaml` or via CLI:

```bash
# CLI (recommended — lists tools and lets you select)
hermes mcp add filesystem --command npx --args -y @modelcontextprotocol/server-filesystem /home/hermes/projects

# Remote HTTP example
hermes mcp add deepwiki --url https://mcp.deepwiki.com/mcp

# OAuth-protected remote
hermes mcp add linear --url https://mcp.linear.app/mcp --auth oauth
```

Or edit `config.yaml` directly:
```yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/hermes/projects"]
    tools:
      include: ["read_file", "list_directory"]   # optional whitelist
```

After adding, start a new session or run `/reload mcp`. Test with:
```bash
hermes mcp test filesystem
```

### 2. Tool Filtering & Safety

- **Whitelist** (`tools.include`) or **blacklist** (`tools.exclude`) with exact names or globs.
- Each server creates a runtime toolset named `mcp-<server>` that you can enable/disable per platform.
- Stdio servers receive a filtered environment (credentials are not automatically passed).
- Prefer narrow scope (e.g., filesystem limited to one project directory) over broad access.
- For production, review every MCP server’s permissions before enabling write tools.

You can also manage servers from chat via the `manage_connections` tool (with approval).

### 3. Nous Tool Gateway (Managed Tools)

Paid Nous Portal subscribers can route common tools through Nous infrastructure so you do not need separate API keys for:
- Web search & extract
- Image generation
- Text-to-speech
- Cloud browser automation

Enable per tool with `use_gateway: true` in the relevant config section (or via `hermes setup --portal`). The gateway works across CLI and messaging platforms.

### 4. Running Hermes as an MCP Server

The official `mcp-serve` plugin lets other MCP clients (Claude Code, Cursor, Codex, etc.) talk to your Hermes instance:

```bash
hermes plugins install mcp-serve
```

Client config example:
```json
{
  "mcpServers": {
    "hermes": {
      "command": "hermes",
      "args": ["mcp-serve"]
    }
  }
}
```

Use `-p <profile>` to serve a specific profile. By default it exposes messaging conversations; add `--tools` for additional Hermes tools.

### 5. Production Recommendations

- Start with one narrow, read-heavy server (filesystem scoped to a project, documentation, or a read-only API).
- Keep secrets in `.env` and reference them with `${VAR}` so they never appear in `config.yaml`.
- Prefer HTTP/OAuth servers for remote services; use stdio only for trusted local processes.
- Combine with Chapter 16 gates (approvals, write approval) so MCP write tools still require confirmation when needed.
- On a VPS, ensure Node/`npx` or the required runtime is installed for stdio servers, and that network egress is allowed for HTTP servers.
- Restart the gateway after config changes if tools do not appear.

### 6. Verification
1. `hermes mcp test <server>` succeeds and lists expected tools.
2. In a chat session, ask the agent to use a tool from the new server.
3. Confirm filtered tools do not appear and that secrets are not leaked into MCP subprocess environments.
4. Check `hermes doctor` and gateway status after adding servers.

**Next chapter preview (Chapter 19):** Cost, Token Management & Auxiliary Models — controlling spend, using cheaper models for auxiliary tasks, prompt caching, and practical cost-saving patterns for a 24/7 agent.

---

### Chapter 19: Cost, Token Management & Auxiliary Models ###

Hermes is free (MIT), but model API usage dominates the bill for a 24/7 agent. Every turn resends a large fixed prefix (system prompt + tool definitions + memory/skills snapshots). Prompt caching and routing side-work to cheaper models are the two biggest levers.[](<https://hermesagent.com/docs/user-guide/configuring-models>)

### 1. Auxiliary Models (Highest-Impact Savings)

Auxiliary tasks (compression, vision, title generation, approval scoring, voice replies, etc.) default to `auto` — they use your main model. On expensive reasoning models this adds real cost.

Set cheaper models explicitly in `~/.hermes/config.yaml`:

```yaml
auxiliary:
  title_generation:
    provider: openrouter
    model: google/gemini-3-flash-preview   # or any cheap flash model
  vision:
    provider: openrouter
    model: google/gemini-2.5-flash
  compression:
    provider: openrouter
    model: openai/gpt-4o-mini               # or deepseek/deepseek-chat
  approval:
    provider: openrouter
    model: google/gemini-3-flash-preview
```

Use `hermes model` → Show auxiliary to configure interactively. Each task can also have its own `fallback_chain`.[](<https://hermesagent.com/docs/user-guide/configuration>)

**Rule of thumb**: title generation, compression, and approval scoring almost never need your main model.

### 2. Prompt Caching

Hermes enables Anthropic-style prompt caching automatically on compatible endpoints (native Anthropic, OpenRouter Claude routes, and some others). Cache hits are typically billed at ~10% of the uncached input rate.

Practical tips:
- Keep the start of the prompt stable. Changing SOUL.md, MEMORY.md, skills, or toolsets invalidates the cache for subsequent calls.
- Avoid mid-conversation `/model` switches unless necessary — they force a full re-read.
- Default TTL is often 5 minutes; `cache_ttl: "1h"` or `"auto"` can help human-paced sessions (check your provider’s exact behavior).
- Check cache effectiveness with `/usage` in a session.

### 3. Context Compression

When conversation length approaches the context window threshold (default ~50%), Hermes compresses older turns with an auxiliary model and keeps a protected tail.

Relevant config (under the compression section):
- `threshold` — fraction of context window that triggers compression
- `target_ratio` / `protect_last_n` — how much recent history to keep

Point the compression auxiliary model at something cheap and fast.

### 4. Delegation & Subagents

Parallel subagents often consume the majority of tokens in a complex run. Configure a cheaper model for delegated work:

```yaml
delegation:
  model: "openrouter/google/gemini-3-flash-preview"   # or similar
```

Limit `max_concurrent_children` and `max_spawn_depth` (Chapter 11) to control explosion.

### 5. Other Cost Controls

- **Toolsets**: Enable only the toolsets a platform or task needs. Fewer tool schemas = smaller prefix on every call.
- **Provider routing** (OpenRouter): Prefer cheaper providers with `provider_routing.sort: "price"`.
- **Fallback providers**: Set a cheaper fallback chain so capacity errors do not fail the whole run.
- **Nous Tool Gateway**: Routes web, image, TTS, and browser tools through one subscription (pay-as-you-use against your Portal credits).
- **Cron jobs**: Give long-running or frequent jobs an explicit cheap model so they do not inherit an expensive chat model.
- **Session length**: Prefer bounded sessions or explicit compression over letting context grow indefinitely.
- **Monitoring**: Use `/usage`, gateway logs, and provider dashboards. Set budget alerts on your provider account.

### 6. Recommended Production Pattern for a 24/7 VPS Agent

| Task              | Recommended model type          | Why                     |
|-------------------|---------------------------------|-------------------------|
| Main chat         | Strong reasoning model          | Quality                 |
| Compression       | Fast/cheap chat model           | High volume             |
| Title generation  | Flash / mini                    | Trivial task            |
| Vision            | Cheap vision model              | If main lacks vision    |
| Approval scoring  | Flash / mini                    | Frequent, low stakes    |
| Delegation        | Cheaper than main               | Parallel token burn     |
| Cron / background | Explicit cheap model            | Runs unattended         |

### 7. Verification
1. After setting auxiliary models, run a long session and check `/usage` — compression and title calls should show the cheap model.
2. Confirm cache hit rates on multi-turn sessions.
3. Review a day of cron and gateway logs for unexpected expensive model usage.
4. Compare provider billing before/after the changes.

**Next chapter preview (Chapter 20):** Voice Mode & Real-Time Interaction — enabling voice input/output, Discord VC, and practical patterns for voice-first or multi-modal agents.

---

### Chapter 20: Voice Mode & Real-Time Interaction ###

Hermes supports full voice interaction across the CLI, Telegram, Discord (text + voice channels), and the desktop app. You can speak to the agent, receive spoken replies, and run live conversations in Discord voice channels.[](<https://hermesagent.com/docs/user-guide/features/voice-mode>)

### 1. Prerequisites

- Hermes installed and responding to text first.
- LLM provider configured.
- For CLI microphone + playback: `pip install "hermes-agent[voice]"` (or the equivalent PM path).
- System packages on Ubuntu/Debian: `portaudio19-dev`, `ffmpeg`, `libopus0` (and `espeak-ng` if using NeuTTS).
- For Discord voice channels: messaging extra (includes `discord.py[voice]`).
- STT/TTS credentials in `~/.hermes/.env` as needed. Local Faster-Whisper needs no key. Nous Portal can supply OpenAI TTS via the Tool Gateway.

### 2. CLI Interactive Voice

Start the CLI (`hermes` or `hermes --tui`) and enable voice:

```
/voice on
/voice tts          # toggle spoken replies
/voice status
```

**How it works**:
1. Press `Ctrl+B` (configurable) — beep, recording starts.
2. Speak; a live level bar shows input.
3. After ~3 seconds of silence the recording auto-stops (two beeps).
4. Audio is transcribed and sent to the agent.
5. If TTS is on, the reply is spoken; recording restarts automatically for continuous conversation.

Useful config (`~/.hermes/config.yaml`):
```yaml
voice:
  record_key: "ctrl+b"
  max_recording_seconds: 120
  auto_tts: false
  concise_responses: true          # short spoken answers
  silence_duration: 3.0
```

### 3. Gateway Voice Replies (Telegram & Discord)

Once the messaging gateway is running, the agent can send spoken audio alongside text replies. Voice messages sent to the bot are transcribed and answered normally.

Commands inside chat:
- `/voice on` / `/voice off` / `/voice tts`

### 4. Discord Voice Channels (Live Conversation)

The bot can join a Discord voice channel, listen to users, transcribe speech, run the normal agent pipeline, and speak replies back into the channel.

**Required Discord permissions**: Connect, Speak (Use Voice Activity recommended). Enable the necessary privileged intents in the Developer Portal.

In a text channel where the bot is present:
```
/voice join
/voice leave
/voice status
```

Transcripts appear in the associated text channel. Keep `DISCORD_ALLOWED_USERS` tight and test in a dedicated channel first.

### 5. STT & TTS Providers

**Speech-to-Text**:
- Local Faster-Whisper (default on supported platforms, free, private).
- Cloud: Groq, OpenAI, etc. (faster, billed).

**Text-to-Speech**:
- Edge TTS (free default).
- ElevenLabs, OpenAI TTS (via Tool Gateway or own key), MiniMax, NeuTTS, Piper, and others.
- Streaming TTS is supported for lower latency on compatible providers.

Configure via `hermes tools` or directly in config.

### 6. Production Tips for a VPS

- CLI voice mode requires a machine with a microphone and speakers (or a desktop client connected to the VPS). It is less practical on a headless VPS.
- Discord VC and Telegram/Discord voice replies work well from a VPS — the heavy lifting stays on the server while clients provide audio.
- Prefer local STT when privacy matters; use cloud STT for speed on modest hardware.
- Enable `concise_responses: true` so spoken answers stay short.
- Monitor resource use: local Whisper models consume CPU/RAM. On a small VPS prefer cloud STT or a lightweight model.
- Combine with allowlists and approval gates (Chapter 16) so voice commands cannot bypass security controls.

### 7. Verification
1. CLI: `/voice on`, press `Ctrl+B`, speak a short request, confirm transcription and (optional) spoken reply.
2. Telegram/Discord: send a voice message and confirm the bot replies with text + audio when enabled.
3. Discord VC: `/voice join` in a test channel, speak, confirm the bot transcribes and speaks back.
4. Check `hermes doctor` and gateway logs for missing dependencies or credential errors.

**Next chapter preview (Chapter 21):** Browser Automation & Vision — cloud vs local browser backends, screenshot/vision workflows, and safe patterns for web interaction.

---

## Chapter 21: Browser Automation & Vision ###

The `browser` toolset gives the agent a real web browser. The main tool is `browser_exec`, which runs model-written Python against the browser over the Chrome DevTools Protocol (CDP). Companion tools handle raw CDP commands, dialogs, and credential-safe form filling.[](<https://hermesagent.com/docs/user-guide/features/browser>)

### 1. When to Use the Browser

Prefer `web_search` or `web_extract` for simple information retrieval — they are faster and cheaper. Use the browser when the agent must **interact** with a page (click, fill forms, handle dynamic content, log in, or take visual evidence).

### 2. Core Tools

| Tool            | Purpose |
|-----------------|---------|
| `browser_exec`  | Drive the browser with Python helpers (`new_tab`, `goto_url`, `wait_for_load`, `page_info`, `js`, `fill_input`, `click_at_xy`, `capture_screenshot`, `cdp`) |
| `browser_cdp`   | Send a raw CDP command (only when a CDP endpoint is available) |
| `browser_dialog`| Accept or dismiss native JS dialogs |
| `browser_vault` | Fill saved logins, cards, addresses, and 2FA codes without secrets entering the conversation |

`browser_exec` requires the `terminal` toolset. Browser state (tabs, cookies) persists across calls; Python variables do not. Named `session` values isolate concurrent work.

### 3. Browser Backends

Choose via `hermes tools` → Browser Automation or config:

- **Local Chromium (default)** — Hermes launches its own headless Chromium with a fresh profile. No API key. Works on headless VPS. Install with `hermes pm install chromium` if missing.
- **Cloud browsers** — Nous Tool Gateway (paid subscription), Browser Use cloud, Browserbase, Firecrawl, or browser-provider plugins. Better for anti-bot, proxies, and CAPTCHA handling.
- **Lightpanda** — Lightweight text-first engine for constrained machines.
- **Your own browser** — Attach to a running Chrome/Brave/Chromium/Edge with `/browser connect` or a CDP URL.
- **Real profile (opt-in)** — Managed copy of your everyday profile (logins included).

Example local options in `config.yaml`:
```yaml
browser:
  headed: false                  # true = visible window (desktop only)
  inactivity_timeout: 120
  user_data_dir: ""              # empty = fresh profile each session
```

### 4. Screenshots & Vision

- On vision-capable models, `capture_screenshot()` attaches the image to the tool result so the model can inspect it directly.
- Text-only models are guided to work text-first; they can still pass a saved path to `vision_analyze`.
- On messaging platforms you can ask the agent to send you the screenshot — it arrives as a native image attachment.
- Screenshots are useful for CAPTCHAs, complex layouts, charts, or visual verification.

### 5. Practical Patterns

**Simple extraction**:
```python
new_tab("https://github.com/trending/python")
wait_for_load()
print(js("[...document.querySelectorAll('article h2 a')].slice(0, 10).map(a => a.textContent.trim())"))
```

**Form filling** (with vault for secrets):
Use `browser_vault` to list and fill saved credentials so secrets never appear in the conversation.

**Hybrid routing**: Prefer cloud for public sites and local Chromium for localhost/LAN when the terminal backend can reach them.

### 6. Production Recommendations for a VPS

- Default local Chromium works well on a headless VPS and keeps everything self-contained.
- Use cloud backends (Nous Tool Gateway or Browser Use) when sites block headless browsers or require residential proxies / CAPTCHA solving.
- Disable the `browser` toolset on platforms where you do not want web interaction (`hermes tools disable browser --platform telegram`).
- Keep approval gates active (Chapter 16) for any write or high-risk actions the agent might take via the browser.
- Monitor resource use — Chromium can be memory-heavy; set a reasonable `inactivity_timeout` and prefer cloud for heavy workloads.
- For unattended cron jobs, test the chosen backend thoroughly; some cloud sessions have timeouts.

### 7. Verification
1. Enable the browser toolset and confirm `browser_exec` is available in a session.
2. Ask the agent to open a simple page, extract text, and take a screenshot.
3. Confirm the screenshot is attached or analyzable.
4. Test both local Chromium and (if configured) a cloud backend.
5. Check logs and resource usage after a few browsing sessions.

This completes the core playbook chapters derived from the Hermes transcript and official documentation. You now have a sequential, production-oriented guide covering installation through advanced capabilities for a self-improving 24/7 agent on a VPS.

--- END ---

