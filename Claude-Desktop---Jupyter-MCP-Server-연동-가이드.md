# Claude Desktop + Jupyter MCP Server 연동 가이드

## 환경
- **로컬**: 맥미니 M2 Pro (macOS)
- **원격 서버**: `<USER>@<SERVER_IP> -p <PORT>`
- **Docker 컨테이너**: `ptgpu-claude` (이미지: `myptgpu/cuda-jupyterlab-claude:1.0`)
- **Jupyter 포트**: 도커 내부 8888 → 서버 8888 → 로컬 8888 (SSH 터널)

---

## 1. 사전 준비

### Python 가상환경 및 jupyter-mcp-server 설치 (맥미니 로컬)
```bash
python3 -m venv ~/.venvs/jupyter-mcp
source ~/.venvs/jupyter-mcp/bin/activate
pip install jupyter-mcp-server
```

---

## 2. Docker 컨테이너 설정 (원격 서버)

### jupyter-collaboration 설치 및 이미지 커밋
`jupyter-mcp-server`가 JupyterLab과 통신하려면 `jupyter-collaboration` 패키지가 **반드시** 필요합니다.

```bash
# 컨테이너 실행
bash ~/mybin/ptclaudedocker.sh

# jupyter-collaboration 설치
docker exec ptgpu-claude pip install jupyter-collaboration

# 이미지로 커밋 (재시작해도 유지되도록)
docker commit ptgpu-claude myptgpu/cuda-jupyterlab-claude:1.0
```

### 재시작 스크립트 (`~/mybin/ptclaudedocker.sh`)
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

> ⚠️ `-e JUPYTER_TOKEN=YOUR_TOKEN` 환경변수만으로는 토큰이 적용되지 않습니다. 반드시 `--NotebookApp.token=YOUR_TOKEN`을 직접 하드코딩해야 합니다.

---

## 3. SSH 터널 설정 (맥미니 로컬)

```bash
ssh -fN -L 8888:localhost:8888 <USER>@<SERVER_IP> -p <PORT>
```

터널 확인:
```bash
curl -s http://localhost:8888/api/status -H "Authorization: token YOUR_TOKEN"
# {"connections": 0, "kernels": 0, ...} 가 나오면 정상
```

---

## 4. Claude Desktop 설정 (맥미니 로컬)

### 설정 파일 열기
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

> ⚠️ **중요**: `env`로 `SERVER_URL`, `TOKEN` 등 환경변수를 넘기는 방식은 동작하지 않습니다. 반드시 `args`로 직접 옵션을 넘겨야 합니다. `jupyter-mcp-server`는 `SERVER_URL` 환경변수를 무시하고 기본값 `localhost:8888`을 사용합니다.

---

## 5. 매번 사용 전 체크리스트

1. **원격 서버에서 Docker 컨테이너 실행 중인지 확인**
```bash
docker container ls | grep ptgpu-claude
```

2. **맥미니에서 SSH 터널 실행 중인지 확인**
```bash
ps aux | grep "ssh -fN -L 8888"
# 없으면:
ssh -fN -L 8888:localhost:8888 <USER>@<SERVER_IP> -p <PORT>
```

3. **Claude Desktop 실행 → Connectors에서 jupyter 파란불 확인**

4. **브라우저에서 작업할 노트북 열어두기** (필수!)
```
http://localhost:8888
token: YOUR_TOKEN
```

> ⚠️ 브라우저에서 노트북이 열려있어야 Claude가 셀을 실행할 수 있습니다. 닫혀있으면 collaboration 세션이 없어서 실행 불가.

---

## 6. 파일명 주의사항

`[7]notebook.ipynb` 처럼 **대괄호가 포함된 파일명**은 MCP에서 URL 인코딩 문제로 접근이 안 됩니다.

```bash
# 해결: 파일명에서 대괄호 제거
mv "[7]best-train.ipynb" "claude-best-train.ipynb"
```

---

## 7. MCP Timeout 이슈 (중요!)

### 문제
Claude Desktop의 MCP 클라이언트 사이드 타임아웃이 **약 60초**로 하드코딩되어 있습니다. 장시간 학습처럼 오래 걸리는 셀은 MCP 연결이 끊기면서 학습도 같이 종료됩니다.

`claude_desktop_config.json`에 `timeout` 값을 설정해도 Claude Desktop에서는 무시되며, 이는 현재 GitHub에 Feature Request로 등록된 알려진 이슈입니다.

### 해결: 장시간 학습은 nohup 스크립트로 실행

`nohup`은 **No Hang Up**의 약자로, 터미널/MCP 연결이 끊겨도 프로세스가 계속 실행됩니다.

```bash
# 도커 안에서 백그라운드로 실행
nohup python3 /app/train.py > /app/train.log 2>&1 &

# 로그 실시간 확인
docker exec ptgpu-claude tail -f /app/train.log

# GPU 온도 모니터링
watch -n 3 nvidia-smi

# 프로세스 확인
docker exec ptgpu-claude ps aux | grep train.py

# 프로세스 종료
docker exec ptgpu-claude kill <PID>
```

### Claude + Jupyter MCP 적합한 용도

| 적합 ✅ | 부적합 ❌ |
|---|---|
| 데이터 확인 / 시각화 | 장시간 학습 (>60초) |
| 짧은 코드 테스트 | 대용량 데이터 로딩 |
| 결과 분석 / 평가 | 반복 실험 자동화 |
| 모델 추론 (inference) | |

### 권장 워크플로우
1. **학습**: `nohup python3 train.py > train.log 2>&1 &` 로 백그라운드 실행
2. **분석**: 학습 완료 후 Claude + Jupyter로 결과 불러와서 시각화/평가

---

## 8. GPU 온도 관리 (RTX 3090)

장시간 학습 시 GPU 과열 주의! **nohup으로 실행할 때는 PyTorch Lightning 콜백이 없으면 쿨다운이 없어서 과열될 수 있습니다.**

학습 스크립트에 반드시 GPUSleep 콜백을 포함하세요:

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

Trainer에 등록:
```python
trainer = pl.Trainer(
    ...
    callbacks=[
        ...,
        GPUSleepCallback(sleep_sec=30, every_n_epochs=5),
    ],
)
```

> ⚠️ RTX 3090 기준 **84도 이상은 위험**합니다. 학습 중 `watch -n 3 nvidia-smi`로 온도를 모니터링하세요.

---

## 9. 트러블슈팅

| 증상 | 원인 | 해결 |
|---|---|---|
| `Connection error to localhost:8888` | SSH 터널 미실행 | `ssh -fN -L 8888:localhost:8888 ...` 실행 |
| `Forbidden` | Jupyter 토큰 불일치 또는 환경변수 치환 안 됨 | 도커 실행 시 토큰 하드코딩 확인 |
| `quote_from_bytes() expected bytes` | `jupyter-collaboration` 미설치 | `docker exec ... pip install jupyter-collaboration` 후 `docker commit` |
| `not found in jupyter server` | 노트북 파일 없음 | JupyterLab에서 노트북 새로 생성 |
| 셀 추가되나 실행 안 됨 | 브라우저에서 노트북 미열림 | JupyterLab에서 해당 노트북 열기 |
| MCP가 `localhost:8888` 무시하고 다른 포트 접속 | `env` 방식 환경변수 무시됨 | `args` 방식으로 변경 |
| 학습 중 MCP 연결 끊김 | Claude Desktop 60초 하드코딩 타임아웃 | nohup 스크립트로 전환 |
| GPU 과열 (84도+) | GPUSleep 콜백 없이 nohup 실행 | 스크립트에 `GPUSleepCallback` 추가 |
| 프로세스 2개 중복 실행 | `Popen`을 여러 번 호출 | `ps aux \| grep train` 확인 후 중복 `kill` |
| 파일명 대괄호 접근 불가 | URL 인코딩 문제 | 파일명에서 `[]` 제거 |

---

## 10. 동작 확인

Claude Desktop 채팅창에서:
> `test2.ipynb` 노트북 열고 `print("hello world")` 셀 추가해서 실행해줘

JupyterLab에서 실행 결과 `hello world` 출력 확인 ✅
