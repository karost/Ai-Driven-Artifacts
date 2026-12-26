# Setup llama.cpp PlayBook 

this is seting on my notebook lennovo y520 ram 16GB and VRAM 4GB

## 1. Install windows 11 and update all patch 

## 2. Enable WSL  

in Windows Features turn on :
- Virtual Machine Platform
- Windows Subsystem for Linux
( no need to select Hyper-V)
then restart windows and begin install WSL 

## 3. Install WSL

On power shell (ps)
check current WSL status
```sh
# check current WSL status
wsl --list --verbose
wsl -l -v

# list of valid distributions that can be installed
wsl --list --online

# list ubuntu 24.04
wsl --install -d Ubuntu-24.04
# during install will setup user and password 

wsl --update

wsl --list --verbose
```

## 4. Install Nvidia Driver on Windows ( Do not install on WSL)
you must ask ai chat for what Nvidia Driver match your GPU cards and CUDA driver version

here from ai chat reply : 
For a Lenovo Legion Y520 with GTX 1050 Ti (Pascal, Compute Capability 6.1) the safe, working path is still CUDA Toolkit 12.x (preferably the latest 12.9 if available, or 12.6) paired with an R580-branch driver. CUDA 13.x and newer drop offline compilation + library support for anything below Turing (CC 7.5), so they will not target your GPU

1. Driver  
    Install the newest available GeForce Security Update / R580-branch driver for the GTX 1050 Ti (Notebook). Do not install any 590+ Game Ready driver.  
    Check with `nvidia-smi` after install — you should see a 580.x version.

2. CUDA Toolkit    
- Preferred: CUDA 12.9 (or the newest 12.x still listed in the archive).
- Solid alternative: CUDA 12.6.
- CUDA 11.8 still works and is more conservative for older pre-built wheels.  
        Download from the official CUDA Toolkit Archive → Windows → x86_64 → your Windows version → exe (local).  
        During install choose Custom, uncheck the bundled Display Driver so it does not overwrite your R580 driver, keep the Development and Runtime components.

	Nvidia driver  install on windows 11
	CUDA driver install on WSL ubuntu


## 5. Update and Install  WSL package

In WSL
```sh

sudo apt update && sudo apt upgrade -y

sudo apt install -y build-essential cmake git wget curl vim 

# Verify the GPU is visible from WSL:
nvidia-smi
```

## 6. Install Cuda Tool kit in WSL
```

# 1.Add NVIDIA repository keyring
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.debsudo dpkg -i cuda-keyring_1.1-1_all.debsudo apt update

# 2. Install only the toolkit (NO driver)
sudo apt install -y cuda-toolkit-12-8
```

#### Set environment variables (important) in WSL
```
echo 'export CUDA_HOME=/usr/local/cuda-12.8' >> ~/.bashrcecho 'export PATH=$CUDA_HOME/bin:$PATH' >> ~/.bashrc

echo 'export LD_LIBRARY_PATH=$CUDA_HOME/lib64:/usr/lib/wsl/lib:$LD_LIBRARY_PATH' >> ~/.bashrc

source ~/.bashrc
```
#### Verify CUDA installation in WSL
```
nvcc --version
nvidia-smi
```

## 7. Build llama.cpp with CUDA support

```
# 1. Clone the repository

cd ~
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

# 2. Configure with CUDA + Pascal architecture (CC 6.1)

cmake -B build \  
	-DGGML_CUDA=ON \  
	-DCMAKE_CUDA_ARCHITECTURES="61" \  
	-DCMAKE_BUILD_TYPE=Release

# 3. Build (use all CPU cores)

cmake --build build --config Release -j$(nproc)
```

#### Verify the build
```
./build/bin/llama-cli --version

# or
ls build/bin/
```

## 8. Download models in WSL and run with llama.cpp

```
mkdir -p ~/models
cd ~/models

wget -O Hermes-3-Llama-3.2-3B-Q4_K_M.gguf \  "https://huggingface.co/bartowski/Hermes-3-Llama-3.2-3B-GGUF/resolve/main/Hermes-3-Llama-3.2-3B-Q4_K_M.gguf"

```

###  Start `llama-server` (OpenAI-compatible API) in WSL

```
cd ~/llama.cpp

./build/bin/llama-server \  
	-m ~/models/Hermes-3-Llama-3.2-3B-Q4_K_M.gguf \  
	-ngl 8 \  
	-c 65536 \  
	-ctk q8_0 \  
	-ctv q8_0 \  
	-fa on \  
	--jinja \  
	--host 127.0.0.1 \  
	--port 8080
```

**To deliberately mix VRAM + system RAM in llama.cpp, use a partial value with `-ngl` (or `--n-gpu-layers`).**

This puts the first N layers on the GPU and leaves the rest on the CPU in system RAM.[](<https://bmdpat.com/blog/llama-cpp-n-gpu-layers-explained-2026>)

### How it works

| `-ngl` value`             | Result                                                        |
| ------------------------- | ------------------------------------------------------------- |
| `0`                       | Everything on CPU/RAM                                         |
| `1` to `total_layers - 1` | Partial: that many layers on GPU, rest on CPU/RAM             |
| `all` / `99` / `-1`       | Try full GPU offload (what you want for tiny models that fit) |
| `auto` (default)          | llama.cpp decides based on free memory                        |

Partial offload is slower because every token must still pass through the CPU-resident layers (PCIe + system RAM bandwidth is much lower than VRAM). Use it only when the model + context does not fully fit in 4 GB.[](<https://llamaperf.com/blog/model-too-big-for-vram-partial-offload>)

### Find the total number of layers

Run the model once and look in the startup log for lines like:
```
llama.block_count = 28
offloaded 20/28 layers to GPU
```
The second number (or `block_count` / `n_layer`) is the total. Typical ranges: ~24 for 1.7B, ~28 for 3B, ~32 for 7–8B.[](<https://freakyjolly.com/llama-cpp-not-using-gpu-fix/>)

### Practical commands (Windows / PowerShell)

**Force partial offload** (example: 16 layers on GPU, rest on RAM):
```powershell
llama cli -hf bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M -ngl 16 -c 2048
```

**Or with a local file:**
```powershell
llama-cli -m model.gguf --n-gpu-layers 16 --ctx-size 2048
```

**Server version:**
```powershell
llama serve -hf bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M -ngl 16 -c 2048 --host 127.0.0.1 --port 8080
```

**open the built-in web UI In your browser (Windows side)

```
http://localhost:8080
# OR

http://127.0.0.1:8080
```
---

### Tuning steps for your 4 GB card

1. Start with a high number (`-ngl 99` or `all`).
2. If it OOMs or the log shows fewer layers than you asked for, drop by 4–8 layers at a time (e.g. 24 → 20 → 16).
3. Also lower context (`-c 2048` or `1024`) to free VRAM for more layers.
4. Confirm with the log line `offloaded X/Y layers to GPU` and with `nvidia-smi` (VRAM usage should rise but not max out completely).
5. With 16 GB system RAM you have room for the spilled layers of a 3–7B model; just expect a clear speed drop compared with full GPU.

### Extra tips

- For most tiny 1–3B models on 4 GB you should still prefer `-ngl all` so nothing mixes. Partial is mainly useful if you deliberately test a larger quant or longer context that no longer fits.
- Threads (`-t`) matter more when layers are on CPU. Try `-t 4` or `-t 6` (physical cores) if partial offload is slow.
- Verbose logs if the offload line is missing: add `-v` or `--verbosity 3`.

Run a model with `-ngl 12` (or whatever number you pick) and paste the “offloaded X/Y” line from the log if you want help choosing a better split for your exact model.



Here are solid places to learn llama.cpp (installation, full GPU offload, and partial VRAM + RAM offload).

### YouTube videos

- **llama.cpp 1.0 Full Course: Run AI Models Locally for Free (Install, Chat, OpenAI API)**  
  Short practical overview of the current installer, running models, and the server/API.  
  https://www.youtube.com/watch?v=ZMcYM0ysIgk[](<https://www.youtube.com/watch?v=ZMcYM0ysIgk>)

- **How to Run Local LLMs with Llama.cpp: Complete Guide** (longer, ~1 hour)  
  Covers install/build, GGUF, quantization, running models, benchmarking, and comparison with Ollama.  
  https://www.youtube.com/watch?v=EPYsP-l6z2s[](<https://www.youtube.com/watch?v=EPYsP-l6z2s>)

- **llama.cpp: Run Local LLMs from Scratch — Complete Tutorial**  
  Walks through architecture, installation options, GGUF, quantization, CLI, and server.  
  https://www.youtube.com/watch?v=5dmXGxS5_PU[](<https://www.youtube.com/watch?v=5dmXGxS5_PU>)

- **41. llama.cpp Flags Explained: GPU Offload First**  
  Focused on `-ngl` / `--n-gpu-layers` as the most important setting and why partial offload behaves the way it does.  
  https://www.youtube.com/watch?v=t3HZEufrZ1A[](<https://www.youtube.com/watch?v=t3HZEufrZ1A>)

- **Run 22GB AI Model on a 6GB GPU (llama.cpp)** and **35B Model on 6GB GPU?**  
  Practical demos of partial offload / MoE expert offload techniques (useful for understanding the RAM+VRAM idea even if the models are larger than yours).  
  https://www.youtube.com/watch?v=3TQ3LgodE7c  
  https://www.youtube.com/watch?v=p3PFSpXtJnw[](<https://www.youtube.com/watch?v=3TQ3LgodE7c>)

### Written guides (with clear explanations + citations)

- Official source: [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) README and docs (install, CLI, server).[](<https://github.com/ggml-org/llama.cpp>)

- **llama.cpp --n-gpu-layers guide** (clear explanation of 0 / partial / all):  
  https://bmdpat.com/blog/llama-cpp-n-gpu-layers-explained-2026[](<https://bmdpat.com/blog/llama-cpp-n-gpu-layers-explained-2026>)

- **How to set GPU offload layers in llama.cpp**:  
  https://www.simplified.guide/llama-cpp/gpu-layers-set[](<https://www.simplified.guide/llama-cpp/gpu-layers-set>)

- **llama.cpp Not Using GPU? Fix Offloaded 0/33 Layers** (how to read the log and diagnose full vs partial):  
  https://freakyjolly.com/llama-cpp-not-using-gpu-fix/[](<https://freakyjolly.com/llama-cpp-not-using-gpu-fix/>)

- Partial offload overview:  
  https://llamaperf.com/blog/model-too-big-for-vram-partial-offload[](<https://llamaperf.com/blog/model-too-big-for-vram-partial-offload>)

Start with the short “1.0 Full Course” or the longer “Complete Guide” video for the big picture, then use the `--n-gpu-layers` written guide when you want to experiment with partial offload on your 4 GB card.  

If you want, I can point you to the single best video for a specific part (install only, or just the offload flags).

---

**I couldn't load the exact shared Grok conversation** (X/Grok share links aren't directly fetchable by the tools), but from our earlier thread this is about connecting **Hermes Agent** to your local **llama.cpp** server (OpenAI-compatible) on the Lenovo Y520.

### Quick setup

1. **Start the llama.cpp server** (with enough context for Hermes)

```powershell
llama serve -hf bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M -ngl all -c 16384 --host 127.0.0.1 --port 8080 --jinja
```

- Use `-c 8192` or `16384` as a practical starting point on 4 GB VRAM (full 64k is usually too big for this hardware).
- `--jinja` is important for proper tool-calling support with Hermes.
- Confirm it works: `curl http://127.0.0.1:8080/v1/models`

2. **Point Hermes at it**

**Interactive (easiest):**
```powershell
hermes model
```
- Choose **Custom endpoint** (or Local / llamacpp if offered)
- Base URL: `http://127.0.0.1:8080/v1`
- API key: leave blank or type `local` / `no-key`
- Select the model it detects (or type the exact name)

**Or edit `~/.hermes/config.yaml` directly:**
```yaml
model:
  provider: custom          # or "llamacpp"
  base_url: http://127.0.0.1:8080/v1
  default: "Llama-3.2-3B-Instruct"   # exact name from the server
  # api_key: local            # optional
```

You can also define a named provider under `providers:` if you want cleaner switching later.

3. **Restart / start a new session**
```powershell
hermes gateway restart   # if the gateway is running
# or just start a fresh Hermes chat
```

### Important notes for your hardware

- Hermes prefers **≥ 64k context**. On 4 GB VRAM this is usually unrealistic for anything beyond the tiniest models. Start with 8k–16k and reduce toolsets if needed (edit `agent.disabled_toolsets` in the config).

- Tiny models (1–3B Q4) are the practical choice here. Larger ones will force heavy RAM offload and slow tool use.

- If tool calls fail, double-check that the server was started with `--jinja` and that the model actually supports them.

- Hermes will detect a running `llama-server` on port 8080 in many setups and offer it under Local models.

### Official references
- [Hermes Local Models docs](https://hermesagent.com/docs/user-guide/local-models)
- [Hermes + llama.cpp guide](https://openclawlaunch.com/guides/hermes-agent-llamacpp)

## 9. Enable systemd so we can run llama-server as service in WSL 

### edit file /etc/wsl.conf

```
[boot]
systemd=true

[user]
default=karost

[interop]
enabled=true
appendWindowsPath=true

[automount]
options = "metadata,umask=22,fmask=11"

[network]
hostname=morrigan
generateHosts = false

```

Then from PowerShell:

powershell

```
wsl --shutdown
```

Re-open Ubuntu. Verify:

bash

```
ps -p 1 -o comm=
```

It should print `systemd`.

---

## 10.Install Hermes

Still inside the WSL Ubuntu terminal:

bash

```
curl -fsSL https://hermesagent.com/install.sh | bashsource ~/.bashrc   # or source ~/.zshrc if you use zsh
```

What the installer does:

- Clones source into `~/.hermes/hermes-agent/`
- Sets up a managed Python environment
- Installs needed tools (Node, ripgrep, FFmpeg, Chromium by default, etc.)
- Puts the `hermes` command in `~/.local/bin/`
- Creates the data directory `~/.hermes/`

Verify:

bash

```
hermes --version
which hermes
```

---

###  Run the setup wizard

bash

```
hermes setup
```

You will be asked how you want to power Hermes. Common choices:

|Option|Best for|
|---|---|
|Sign in to Nous Portal (`hermes setup --portal`)|Fastest start — one OAuth gives models + Tool Gateway (search, image gen, TTS, cloud browser)|
|Use my own API key / subscription|OpenAI, Anthropic, OpenRouter, DeepSeek, etc.|
|Full Setup|Manual control over everything|
|Blank Slate|Minimal (only model + basic file/terminal tools)|

Recommended for most people starting locally:

- “Use my own API key…” or `hermes setup --portal` if you want the Nous Tool Gateway.

During setup you typically:

1. Select provider and paste API key (keys go into `~/.hermes/.env`, never into `config.yaml`).
2. Choose a model (preferably ≥ 64k context).
3. Enable tools you want (web search, browser, terminal, memory, skills, etc.).
4. Optionally set up a messaging platform (you can skip and do it later).
5. Decide about installing the gateway as a service.

---

### Health check & first chat

bash

```
hermes doctor
```

Fix anything critical it reports.

Start chatting:

bash

```
hermes# or the richer TUI:hermes --tui
```

Useful commands right after install:

|Command|Purpose|
|---|---|
|`hermes` / `hermes --tui`|Start chat|
|`hermes model`|Change provider/model|
|`hermes tools`|Enable/disable tool groups|
|`hermes setup`|Re-run setup|
|`hermes doctor`|Diagnose issues|
|`hermes update`|Update Hermes|
|`hermes config`|View config|
|`hermes sessions list`|List sessions|
|`hermes -c` or `--continue`|Resume last session|

---

### Core identity files (from the playbook)

After first successful chat, edit these (they live under `~/.hermes/`):

- `SOUL.md` — Agent personality / system identity (you edit this).
- `memories/USER.md` — Facts about you (agent maintains; always loaded).
- `memories/MEMORY.md` — General notes / environment (agent maintains; always loaded).

Keep them lean. The agent can write to memory with approval gates (default is usually smart/manual).

You can also ask the agent directly: “Remember that my name is … and I prefer …” or “Save this as a skill”.

---

### Optional but useful next steps (adapted from playbook)

1. Messaging Gateway (Telegram is easiest)
    
    bash
    ```
    hermes gateway setup
    ```
    
    Then start/restart the gateway. With systemd enabled it can run as a user service.
    
2. Skills
    
    - Inside chat: `/learn` or ask the agent to create/save skills.
    - `hermes skills` related commands (or ask the agent).
3. Browser / Vision tools
    
    - Chromium is usually installed by the installer.
    - Test with a simple “open this page and summarize” request.
4. Local models (Ollama etc.)
    
    - If Ollama runs on Windows, networking is a bit special (localhost is not shared by default). Prefer mirrored networking on Windows 11 22H2+ or use the Windows host IP. See official docs for the exact table.
5. Keep data on the Linux side
    
    - Hermes home: `~/.hermes/`
    - Your projects: `~/code/...` or `~/projects/...`
    - Access from Windows Explorer: `\\wsl.localhost\Ubuntu\home\<your-linux-user>\`

---

### Quick verification checklist

- [ ]  `wsl --list --verbose` shows VERSION 2
- [ ]  `ps -p 1 -o comm=` → `systemd`
- [ ]  `hermes --version` works
- [ ]  `hermes doctor` is healthy
- [ ]  You can start `hermes` / `hermes --tui` and get a response
- [ ]  API key is only in `~/.hermes/.env`

---

### Official references

- WSL2 guide: [https://hermesagent.com/docs/user-guide/windows-wsl-quickstart](https://hermesagent.com/docs/user-guide/windows-wsl-quickstart)
- Main docs / install: [https://hermesagent.com/docs](https://hermesagent.com/docs)
- GitHub: [https://github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- Your original playbook (VPS-focused): [https://github.com/karost/Ai-Driven-Artifacts/blob/main/Hermes-Ai-Agent-PlayBook.md](https://github.com/karost/Ai-Driven-Artifacts/blob/main/Hermes-Ai-Agent-PlayBook.md)


---

## 1. Run `llama-server` as a systemd service in WSL

### Prerequisites

- systemd enabled (`ps -p 1 -o comm=` should show `systemd`)
- Know the absolute path to `llama-server` and the model

Find them:

bash

```
# Example – adjust to your real paths
realpath ./build/bin/llama-server
realpath ~/models/Hermes-3-Llama-3.2-3B-Q4_K_M.ggufwhoami   
# note your Linux username
```

### Create the service file

bash

```
sudo tee /etc/systemd/system/llama-server.service >/dev/null <<'EOF'
[Unit]
Description=llama.cpp OpenAI-compatible serverAfter=network.target

[Service]
Type=simple
User=karost
Group=karost
WorkingDirectory=/home/karost

# Adjust paths and flags to match what you already useExecStart=/home/karost/llama.cpp/build/bin/llama-server \  
   -m /home/karost/models/Hermes-3-Llama-3.2-3B-Q4_K_M.gguf \  
   -ngl 8 \  
   -c 65536 \  
   -ctk q8_0 \  
   -ctv q8_0 \  
   -fa on \  
   --jinja \  
   --host 127.0.0.1 \  
   --port 8080
   
Restart=on-failure
RestartSec=5
# Optional: limit resources
# MemoryMax=8G
# Logs
StandardOutput=journal
StandardError=journal
[Install]
WantedBy=multi-user.targetEOF
```

### Enable & start

bash
```
sudo systemctl daemon-reload
sudo systemctl enable --now llama-server
sudo systemctl status llama-server
```

Test:

bash
```
curl -s http://127.0.0.1:8080/v1/models | head
# or
curl -s http://127.0.0.1:8080/props
```

Useful commands:

bash
```
sudo systemctl restart llama-server
sudo journalctl -u llama-server -f    

# live logs
sudo systemctl stop llama-server
```

Tip: If you ever need Windows (or other devices) to reach it, change `--host 127.0.0.1` → `--host 0.0.0.0`. For Hermes _inside the same WSL_, `127.0.0.1` is fine and safer.

---

## Configure Hermes to use your llama-server

Because both Hermes and llama-server run inside the same WSL, use `http://127.0.0.1:8080/v1`.

### Option A – Interactive (easiest)

bash

```
hermes model
```

Choose something like:

- Custom endpoint / Local models / llamacpp
- Base URL: `http://127.0.0.1:8080/v1` (or just `http://127.0.0.1:8080` — Hermes will probe)
- API key: leave blank or put any placeholder (`local` / `no-key`)
- Model name: whatever `GET /v1/models` returns (often the filename without path, or a short id)

### Option B – Edit config (persistent)

Edit `~/.hermes/config.yaml` (structure can vary slightly by version; common working form):

yaml

```
model:  provider: llamacpp          # or "custom"  default: Hermes-3-Llama-3.2-3B-Q4_K_M   # must match what the server reports  base_url: http://127.0.0.1:8080/v1  # context_length: 65536     # optional if Hermes mis-detects
# Optional explicit provider block (wins over auto-detect)providers:  llamacpp:    base_url: http://127.0.0.1:8080/v1    model: Hermes-3-Llama-3.2-3B-Q4_K_M
```

Or via local_runtime probe (if you keep the default port 8080):

yaml

```
local_runtime:  enabled: false          # you run the server yourself  detect_ports: [8080]
```

Then:

bash

```
hermes doctor
hermes --tui
```

Ask a simple question. If tools fail, confirm the server was started with `--jinja` and enough context (`-c 65536`).

Discover exact model id:

bash

```
curl -s http://127.0.0.1:8080/v1/models | python3 -m json.tool
```

Use the `id` field that appears as `model.default`.

---

## 3. Run Hermes (gateway) “as a Windows service”

You cannot install Hermes itself as a native Windows service while it lives in WSL. Use this two-layer approach (official Hermes WSL guidance):

### Layer A – systemd inside WSL (Hermes gateway)

bash

```
hermes gateway setup
```

The wizard can install a systemd user unit so the gateway starts when WSL is up.

Manual equivalent (if you prefer):

bash

```
# After hermes gateway setup has written the unit, or create one yourself:systemctl --user daemon-reloadsystemctl --user enable --now hermes-gateway   # name may vary; check with:systemctl --user list-units | grep -i hermes
```

Check:

bash

```
hermes gateway status# orsystemctl --user status hermes-gateway
```

For the gateway to survive logout of the Linux user session, enable lingering (once):

bash

```
loginctl enable-linger $(whoami)
```

### Layer B – Keep WSL alive from Windows (Task Scheduler)

WSL shuts down when idle / no sessions. Create a Task Scheduler job that holds a process open.

1. Open Task Scheduler → Create Task.
2. General
    - Name: `WSL Keep Alive`
    - Run whether user is logged on or not (optional)
    - Run with highest privileges (optional)
3. Triggers
    - At log on (your Windows user)
    - Optionally: At startup
4. Actions
    - Program: `C:\Windows\System32\wsl.exe`
    - Arguments (replace distro name if needed):
        text
        
        ```
        -d Ubuntu --exec /bin/sh -c "sleep infinity"
        ```
        
        or for Ubuntu-24.04:
        text
        
        ```
        -d Ubuntu-24.04 --exec /bin/sh -c "sleep infinity"
        ```
        
5. Settings
    - Allow task to run on demand
    - If the running task does not end when requested → Stop
    - Execution time limit: None / disabled (very important)

After reboot / logon, WSL stays up → your `llama-server` and `hermes-gateway` systemd units stay up.

Optional extra keep-alive inside WSL (user unit):

bash

```
mkdir -p ~/.config/systemd/usertee ~/.config/systemd/user/keepwsl.service >/dev/null <<'EOF'[Unit]Description=Keep WSL instance alive
[Service]Type=oneshotExecStart=/bin/trueRemainAfterExit=yes
[Install]WantedBy=default.targetEOFsystemctl --user daemon-reloadsystemctl --user enable --now keepwsl
```

(The Windows `sleep infinity` task is still the reliable part.)

---

## Recommended order of operations

1. Enable systemd in WSL (if not already).
2. Create & start `llama-server.service` → verify `curl http://127.0.0.1:8080/v1/models`.
3. Point Hermes at it with `hermes model` or config.
4. Run `hermes doctor` and a test chat.
5. `hermes gateway setup` (systemd user unit).
6. Create the Windows Task Scheduler “WSL Keep Alive” job.
7. Reboot once and confirm both services are still running without opening a terminal.

---

## Quick verification checklist

|Check|Command|
|---|---|
|llama-server up|`curl -s http://127.0.0.1:8080/v1/models`|
|Service status|`sudo systemctl status llama-server`|
|Hermes sees model|`hermes model` / start chat|
|Gateway|`hermes gateway status`|
|WSL stays alive|Close all terminals, wait 1–2 min, then from PowerShell: `wsl -d Ubuntu --exec curl -s http://127.0.0.1:8080/v1/models`|

---

### Notes specific to your setup

- Model `Hermes-3-Llama-3.2-3B` is small; tool-calling quality will be limited compared with larger models, but the plumbing is the same.
- `-ngl 8` uses GPU layers (needs NVIDIA driver on Windows + WSL GPU support). If the service fails, check `journalctl -u llama-server -e` and try lowering `-ngl` or running CPU-only temporarily.
- Keep the GGUF and binary on the Linux filesystem (`~/...`), not under `/mnt/c/...`, for speed and stability.

If you paste the exact path to `llama-server` and the output of `curl http://127.0.0.1:8080/v1/models`, I can give you a copy-paste-ready service file and the exact `config.yaml` snippet for your model id.



do WSL ubuntu 24.04 has this kind of : 
sudo systemctl daemon-reload 
sudo systemctl enable --now llama-server 
sudo systemctl status llama-server

Thought for 3s

Yes — WSL Ubuntu 24.04 supports those exact commands, as long as systemd is enabled.

Microsoft added native systemd support to WSL2. On current Ubuntu installs (including 24.04), systemd is often already the default or only needs a one-time enable.

### Quick check (run inside Ubuntu WSL)

bash

```
ps -p 1 -o comm=
```

- If it prints `systemd` → you are good. You can use:
    
    bash   
    ```
	sudo systemctl daemon-reload
	sudo systemctl enable --now llama-server
	sudo systemctl status llama-server
    ```
    
- If it prints something else (e.g. `init`) or `systemctl` says  
    `System has not been booted with systemd as init system`  
    → enable it first (see below).

### Enable systemd (one-time, if needed)

Inside Ubuntu:

bash

```
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]systemd=true
EOF
```

Then from PowerShell / Windows Terminal:

powershell

```
wsl --shutdown
```

Re-open Ubuntu and check again:

bash

```
ps -p 1 -o comm=# should show: systemd
systemctl is-system-running# usually: running  or  degraded  (both are OK)
```

### Requirements

- WSL 2 (not WSL 1)
- Recent WSL package (Store version / updated with `wsl --update`)
- Ubuntu 24.04 packages already include `systemd` + `systemd-sysv` in normal installs

### Summary

| Item                            | On WSL Ubuntu 24.04         |
| ------------------------------- | --------------------------- |
| `sudo systemctl daemon-reload`  | Yes (with systemd)          |
| `sudo systemctl enable --now …` | Yes                         |
| `sudo systemctl status …`       | Yes                         |
| Custom `.service` units         | Yes (same as normal Ubuntu) |

So the `llama-server` systemd unit steps from the previous message work on your setup once systemd is active.

Run the `ps -p 1 -o comm=` check and paste the output if you want confirmation before creating the service.

### Fix it right now

bash

```
source ~/.bashrc# or, if you use zsh:# source ~/.zshrc
```

Then try:

bash

```
hermes --version
which hermes
```


### Also useful after this install

The wizard already:

- Set free model `nous/welcome`
- Installed user service `hermes-gateway`
- Enabled linger

So after PATH works:

bash

```
hermes gateway status
journalctl --user -u hermes-gateway -f   # optional live logs
hermes model           # switch to your local llama-server
```

### Note about a new terminal

Opening a new Ubuntu/WSL terminal usually picks up `~/.local/bin` automatically. Your current session just never reloaded the profile after install.

Run `source ~/.bashrc` first and paste the output of:

bash

```
which hermes
hermes --version
```



Select 2. Chat Completions.
bash

```
hermes --tui
```

Send a short message. If it replies, the local model path is working.

Note: Your 3B Hermes model will be limited for heavy tool use, but basic chat should work fine with this setup.

