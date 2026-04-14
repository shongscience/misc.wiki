# Claude Desktop + Jupyter MCP Server Integration Guide

> This guide was written based on real-world experience (including plenty of trial and error). Follow the steps in order.

## Environment

| Item | Details |
|------|---------|
| Local | Mac Mini M2 Pro (macOS) |
| Remote Server | `shong@210.219.33.32 -p 7774` |
| Docker Image | `myptgpu/cuda-jupyterlab-claude:1.0` |
| Docker Container | `ptgpu-claude` |
| Port Structure | Docker 8888 → Server 8888 → Local 8888 (SSH Tunnel) |

---

## 1. Local Mac Mini Setup

### Sorting Out Python Versions (Watch Out for Pitfalls!)

Managing Python with Homebrew can lead to version conflicts.  
**We strongly recommend using only Python 3.11.**

```bash
# Check currently installed Python versions
brew list | grep python

# Remove unnecessary versions (e.g. 3.12, 3.14)
brew uninstall --ignore-dependencies python@3.12 python@3.14

# Install Python 3.11
brew install python@3.11

# Verify
python3.11 --version
# Python 3.11.15
```

> ⚠️ **pipx pitfall**: Running `brew install pipx` causes Homebrew to automatically pull in `python@3.14` as a dependency, which breaks things. **Don't use pipx.** Installing via a virtual environment directly is much cleaner.

> ⚠️ **pip pitfall**: Running `pip3 install` in a Homebrew Python environment throws an `externally-managed-environment` error. Always create a virtual environment (venv) first.

### Installing jupyter-mcp-server (via venv)

```bash
# Create virtual environment
python3.11 -m venv ~/.venvs/jupyter-mcp

# Activate virtual environment
source ~/.venvs/jupyter-mcp/bin/activate

# Install
pip install jupyter-mcp-server

# Confirm install path (needed for Claude Desktop config)
which jupyter-mcp-server
# /Users/shongscience/.venvs/jupyter-mcp/bin/jupyter-mcp-server
```

---

## 2. Remote Server Docker Setup

### Create a Dedicated Docker Image for Claude

Rather than modifying your existing container, create a separate image dedicated to Claude.

```bash
# Commit existing container as a new image
docker commit ptgpu myptgpu/cuda-jupyterlab-claude:1.0
```

### Install jupyter-collaboration and Commit the Image

> ⚠️ **Important**: `jupyter-mcp-server` requires `jupyter-collaboration` to communicate with JupyterLab. Without it, you'll get a `quote_from_bytes() expected bytes` error.

```bash
# Run the container (with hardcoded token)
docker run -d \
  --name ptgpu-claude \
  --gpus all \
  -p 8888:8888 \
  -e JUPYTER_TOKEN=YOUR_TOKEN_HERE \
  myptgpu/cuda-jupyterlab-claude:1.0

# Install jupyter-collaboration inside the container
docker exec ptgpu-claude pip install jupyter-collaboration

# Commit changes so they persist after restart
docker commit ptgpu-claude myptgpu/cuda-jupyterlab-claude:1.0
```

### Restart Script (`~/mybin/ptclaudedocker.sh`)

```bash
#!/bin/bash
docker run -d \
  --name ptgpu-claude \
  --gpus all \
  -p 8888:8888 \
  -e JUPYTER_TOKEN=YOUR_TOKEN_HERE \
  myptgpu/cuda-jupyterlab-claude:1.0
```

```bash
chmod +x ~/mybin/ptclaudedocker.sh
```

---

## 3. SSH Tunnel Setup (Local Mac Mini)

```bash
# Foreground (occupies one terminal window)
ssh -N -L 8888:localhost:8888 shong@210.219.33.32 -p 7774

# Or background
ssh -fN -L 8888:localhost:8888 shong@210.219.33.32 -p 7774
```

Verify the tunnel is working:

```bash
curl -s http://localhost:8888/api/status
# Should return: {"connections": 0, "kernels": 0, ...}
```

---

## 4. Claude Desktop Configuration

### Open the Config File

```bash
open -a TextEdit ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

### `claude_desktop_config.json`

```json
{
  "mcpServers": {
    "jupyter": {
      "command": "/Users/shongscience/.venvs/jupyter-mcp/bin/jupyter-mcp-server",
      "args": [
        "--jupyter-url", "http://localhost:8888",
        "--jupyter-token", "YOUR_TOKEN_HERE",
        "--document-id", "test.ipynb"
      ]
    }
  },
  "preferences": {
    "coworkScheduledTasksEnabled": true,
    "ccdScheduledTasksEnabled": true,
    "sidebarMode": "chat",
    "coworkWebSearchEnabled": true
  }
}
```

> ⚠️ **Pitfall**: Passing config via `env` variables (`SERVER_URL`, `TOKEN`) did **not** work. You must pass options directly via `args`.

### Restart Claude Desktop

After saving the config, fully quit and relaunch Claude Desktop.  
Click the connector icon near the input box → confirm **jupyter is lit up blue** ✅

---

## 5. Pre-Session Checklist

**1. Confirm Docker container is running on the remote server**
```bash
docker container ls | grep ptgpu-claude
# If not running:
ptclaudedocker.sh
```

**2. Confirm SSH tunnel is active on local Mac Mini**
```bash
ps aux | grep "ssh.*8888"
# If not running:
ssh -fN -L 8888:localhost:8888 shong@210.219.33.32 -p 7774
```

**3. Claude Desktop → Connector icon → jupyter blue light ✅**

**4. Open your notebook in the browser**
```
http://localhost:8888
token: YOUR_TOKEN_HERE
```

---

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Connection error to localhost:8888` | SSH tunnel not running | Run `ssh -fN -L 8888:localhost:8888 ...` |
| `Forbidden` | Token mismatch | Verify hardcoded token in Docker run command |
| `quote_from_bytes() expected bytes` | `jupyter-collaboration` not installed | Run `docker exec ... pip install jupyter-collaboration` then commit |
| `not found in jupyter server` | Notebook file doesn't exist | Create a new notebook in JupyterLab |
| Cell added but not executed | Notebook not open in browser | Open the notebook in JupyterLab |
| `externally-managed-environment` | Tried to pip install into Homebrew Python directly | Create and use a venv instead |
| pipx pulls in python@3.14 | Homebrew pipx dependency issue | Skip pipx entirely, use venv directly |

---

## 7. Verification

In the Claude Desktop chat window, type:

```
Open test.ipynb, add a cell with print("hello world"), and run it.
```

Confirm `hello world` output appears in JupyterLab ✅
