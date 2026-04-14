# Claude Desktop + Jupyter MCP Server Integration Guide

## Environment
- **Local**: Mac Mini M2 Pro (macOS)
- **Remote Server**: `<USER>@<SERVER_IP> -p <PORT>`
- **Docker Container**: `ptgpu-claude` (image: `myptgpu/cuda-jupyterlab-claude:1.0`)
- **Jupyter Port**: Docker internal 8888 → Server 8888 → Local 8888 (SSH tunnel)

---

## 1. Prerequisites

### Create Python virtual environment and install jupyter-mcp-server (local Mac Mini)
```bash
python3 -m venv ~/.venvs/jupyter-mcp
source ~/.venvs/jupyter-mcp/bin/activate
pip install jupyter-mcp-server
```

---

## 2. Docker Container Setup (Remote Server)

### Install jupyter-collaboration and commit the image
`jupyter-mcp-server` **requires** the `jupyter-collaboration` package to communicate with JupyterLab.

```bash
# Start the container
bash ~/mybin/ptclaudedocker.sh

# Install jupyter-collaboration
docker exec ptgpu-claude pip install jupyter-collaboration

# Commit the image (so it persists after restart)
docker commit ptgpu-claude myptgpu/cuda-jupyterlab-claude:1.0
```

### Startup script (`~/mybin/ptclaudedocker.sh`)
```bash
#!/bin/bash
docker run -d \
  --name ptgpu-claude \
  --gpus all \
  --ipc=host \
  -p 8888:8888 \
  -v /home/<USER>/work/dockerworkdir/pytorch:/app \
  -v /mnt/raid5:/data \
  -v /mnt/data/<USER>/dockerdata:/mydata \
  -e JUPYTER_TOKEN=YOUR_TOKEN \
  myptgpu/cuda-jupyterlab-claude:1.0 \
  bash -c "jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --NotebookApp.token=YOUR_TOKEN --allow-root"
```

> ⚠️ Setting `-e JUPYTER_TOKEN=YOUR_TOKEN` alone does not apply the token. You must hardcode `--NotebookApp.token=YOUR_TOKEN` directly in the command.

---

## 3. SSH Tunnel Setup (Local Mac Mini)

```bash
ssh -fN -L 8888:localhost:8888 <USER>@<SERVER_IP> -p <PORT>
```

Verify tunnel:
```bash
curl -s http://localhost:8888/api/status -H "Authorization: token YOUR_TOKEN"
# {"connections": 0, "kernels": 0, ...} means success
```

---

## 4. Claude Desktop Configuration (Local Mac Mini)

### Open config file
```bash
open -a TextEdit ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

### `claude_desktop_config.json`
```json
{
  "mcpServers": {
    "jupyter": {
      "command": "/Users/<USERNAME>/.venvs/jupyter-mcp/bin/jupyter-mcp-server",
      "args": [
        "--jupyter-url", "http://localhost:8888",
        "--jupyter-token", "YOUR_TOKEN",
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

> ⚠️ **Important**: Passing environment variables like `SERVER_URL` or `TOKEN` via `env` does not work. You must pass options directly via `args`. `jupyter-mcp-server` ignores the `SERVER_URL` environment variable and falls back to `localhost:8888`.

---

## 5. Pre-session Checklist

1. **Verify Docker container is running on the remote server**
```bash
docker container ls | grep ptgpu-claude
```

2. **Verify SSH tunnel is active on Mac Mini**
```bash
ps aux | grep "ssh -fN -L 8888"
# If not running:
ssh -fN -L 8888:localhost:8888 <USER>@<SERVER_IP> -p <PORT>
```

3. **Launch Claude Desktop → Confirm jupyter shows a blue indicator in Connectors**

4. **Open the notebook you want to work on in the browser** (required!)
```
http://localhost:8888
token: YOUR_TOKEN
```

> ⚠️ The notebook must be open in the browser for Claude to execute cells. Without an open collaboration session, execution will fail.

---

## 6. Filename Restrictions

Filenames containing **square brackets** like `[7]notebook.ipynb` cause URL encoding issues and cannot be accessed via MCP.

```bash
# Fix: remove brackets from the filename
mv "[7]best-train.ipynb" "claude-best-train.ipynb"
```

---

## 7. MCP Timeout Issue (Important!)

### Problem
Claude Desktop has a **hardcoded ~60-second** client-side MCP timeout. Long-running cells such as model training will cause the MCP connection to drop, killing the process along with it.

Setting a `timeout` value in `claude_desktop_config.json` has no effect in Claude Desktop. This is a known issue with an open Feature Request on GitHub.

### Solution: Run long training jobs with nohup

`nohup` stands for **No Hang Up** — processes started with it continue running even after the terminal or MCP connection is closed.

```bash
# Run in background inside Docker
nohup python3 /app/train.py > /app/train.log 2>&1 &

# Monitor logs in real time
docker exec ptgpu-claude tail -f /app/train.log

# Monitor GPU temperature
watch -n 3 nvidia-smi

# Check process is alive
docker exec ptgpu-claude ps aux | grep train.py

# Kill the process if needed
docker exec ptgpu-claude kill <PID>
```

### What Claude + Jupyter MCP is good for

| Good fit ✅ | Poor fit ❌ |
|---|---|
| Data inspection / visualization | Long training runs (>60s) |
| Short code snippets | Loading large datasets |
| Result analysis / evaluation | Automated experiment loops |
| Model inference | |

### Recommended workflow
1. **Training**: Run `nohup python3 train.py > train.log 2>&1 &` in the background
2. **Analysis**: Once training is done, use Claude + Jupyter to load results, visualize, and evaluate

---

## 8. GPU Temperature Management (RTX 3090)

Watch out for overheating during long training runs! **When running via nohup, there are no PyTorch Lightning callbacks, so the GPU never gets a break.**

Always include a GPU sleep callback in your training script:

```python
import time
import pytorch_lightning as pl

class GPUSleepCallback(pl.Callback):
    def __init__(self, sleep_sec=30, every_n_epochs=5):
        self.sleep_sec = sleep_sec
        self.every_n_epochs = every_n_epochs

    def on_train_epoch_end(self, trainer, pl_module):
        if trainer.current_epoch % self.every_n_epochs == self.every_n_epochs - 1:
            print(f"😴 GPU cooling {self.sleep_sec}s after epoch {trainer.current_epoch}", flush=True)
            time.sleep(self.sleep_sec)
```

Register it in the Trainer:
```python
trainer = pl.Trainer(
    ...
    callbacks=[
        ...,
        GPUSleepCallback(sleep_sec=30, every_n_epochs=5),
    ],
)
```

> ⚠️ **84°C or above is dangerous** for the RTX 3090. Monitor temperature with `watch -n 3 nvidia-smi` during training.

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Connection error to localhost:8888` | SSH tunnel not running | Run `ssh -fN -L 8888:localhost:8888 ...` |
| `Forbidden` | Token mismatch or env variable not substituted | Hardcode token directly in docker run command |
| `quote_from_bytes() expected bytes` | `jupyter-collaboration` not installed | `docker exec ... pip install jupyter-collaboration` then `docker commit` |
| `not found in jupyter server` | Notebook file does not exist | Create a new notebook in JupyterLab |
| Cell added but not executed | Notebook not open in browser | Open the notebook in JupyterLab |
| MCP ignores `localhost:8888` and uses wrong port | `env` variables ignored by `jupyter-mcp-server` | Switch to `args` style config |
| MCP connection drops during training | Claude Desktop 60s hardcoded timeout | Switch to nohup script |
| GPU overheating (84°C+) | No GPUSleep callback in nohup script | Add `GPUSleepCallback` to training script |
| Two processes running simultaneously | `Popen` called multiple times | Check with `ps aux \| grep train`, kill duplicates |
| Cannot access file with square brackets in name | URL encoding issue | Remove `[]` from filename |

---

## 10. Verification

In the Claude Desktop chat:
> Open `test2.ipynb`, add a cell with `print("hello world")` and run it

Confirm `hello world` output appears in JupyterLab ✅
