<html><head></head><body><h1>Claude Desktop + Jupyter MCP Server 연동 가이드</h1>
<blockquote>
<p>이 가이드는 실제 삽질을 통해 완성된 문서입니다. 순서대로 따라하면 됩니다.</p>
# Claude Desktop + Jupyter MCP Server 연동 가이드

> 이 가이드는 실제 삽질을 통해 완성된 문서입니다. 순서대로 따라하면 됩니다.

## 환경

| 항목 | 내용 |
|------|------|
| 로컬 | 맥미니 M2 Pro (macOS) |
| 원격 서버 | `shong@210.219.33.32 -p 7774` |
| Docker 이미지 | `myptgpu/cuda-jupyterlab-claude:1.0` |
| Docker 컨테이너 | `ptgpu-claude` |
| 포트 구조 | 도커 8888 → 서버 7777 → 로컬 7777 (SSH 터널) |

---

## 1. 맥미니 로컬 환경 세팅

### Python 버전 정리 (삽질 주의!)

Homebrew로 Python을 관리하면 여러 버전이 충돌할 수 있습니다.  
**Python 3.11 하나만 깔끔하게 쓰는 걸 권장합니다.**

```bash
# 현재 설치된 Python 확인
brew list | grep python

# 불필요한 버전 제거 (3.12, 3.14 등)
brew uninstall --ignore-dependencies python@3.12 python@3.14

# Python 3.11 설치
brew install python@3.11

# 확인
python3.11 --version
# Python 3.11.15
```

> ⚠️ **pipx 삽질 주의**: `brew install pipx`를 하면 Homebrew가 자동으로 `python@3.14`를 dependency로 끌고 옵니다. pipx는 쓰지 마세요. 가상환경으로 직접 설치하는 게 훨씬 깔끔합니다.

> ⚠️ **pip 삽질 주의**: Homebrew Python 환경에서 `pip3 install`을 하면 `externally-managed-environment` 에러가 납니다. 반드시 가상환경(venv)을 만들어서 설치해야 합니다.

### jupyter-mcp-server 설치 (가상환경 방식)

```bash
# 가상환경 생성
python3.11 -m venv ~/.venvs/jupyter-mcp

# 가상환경 활성화
source ~/.venvs/jupyter-mcp/bin/activate

# 설치
pip install jupyter-mcp-server

# 설치 경로 확인 (Claude Desktop 설정에 필요)
which jupyter-mcp-server
# /Users/shongscience/.venvs/jupyter-mcp/bin/jupyter-mcp-server
```

---

## 2. 원격 서버 Docker 설정

### Claude 전용 Docker 이미지 생성

기존에 쓰던 컨테이너를 건드리지 않고, Claude 전용 이미지를 새로 만듭니다.

```bash
# 기존 컨테이너 기반으로 새 이미지 커밋
docker commit ptgpu myptgpu/cuda-jupyterlab-claude:1.0
```

### jupyter-collaboration 설치 및 이미지 업데이트

> ⚠️ **중요**: `jupyter-mcp-server`가 JupyterLab과 통신하려면 반드시 `jupyter-collaboration` 패키지가 필요합니다. 없으면 `quote_from_bytes() expected bytes` 에러가 납니다.

```bash
# 컨테이너 실행 (토큰 하드코딩)
docker run -d \
  --name ptgpu-claude \
  --gpus all \
  -p 7777:8888 \
  -e JUPYTER_TOKEN=claudetoken123 \
  myptgpu/cuda-jupyterlab-claude:1.0

# jupyter-collaboration 설치
docker exec ptgpu-claude pip install jupyter-collaboration

# 변경사항 이미지로 커밋 (재시작해도 유지)
docker commit ptgpu-claude myptgpu/cuda-jupyterlab-claude:1.0
```

### 재시작 스크립트 (`~/mybin/ptclaudedocker.sh`)

```bash
#!/bin/bash
docker run -d \
  --name ptgpu-claude \
  --gpus all \
  -p 7777:8888 \
  -e JUPYTER_TOKEN=claudetoken123 \
  myptgpu/cuda-jupyterlab-claude:1.0
```

```bash
chmod +x ~/mybin/ptclaudedocker.sh
```

---

## 3. SSH 터널 설정 (맥미니 로컬)

```bash
# 포그라운드 실행 (터미널 하나 차지)
ssh -N -L 7777:localhost:7777 shong@210.219.33.32 -p 7774

# 또는 백그라운드 실행
ssh -fN -L 7777:localhost:7777 shong@210.219.33.32 -p 7774
```

터널 확인:

```bash
curl -s http://localhost:7777/api/status
# {"connections": 0, "kernels": 0, ...} 가 나오면 정상
```

---

## 4. Claude Desktop 설정

### 설정 파일 열기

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
        "--jupyter-url", "http://localhost:7777",
        "--jupyter-token", "claudetoken123",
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

> ⚠️ **삽질 주의**: `env`로 환경변수를 넘기는 방식(`SERVER_URL`, `TOKEN`)은 동작하지 않았습니다. 반드시 `args`로 옵션을 직접 넘겨야 합니다.

### Claude Desktop 재시작

설정 저장 후 Claude Desktop을 완전히 종료하고 재시작합니다.  
입력창 옆 커넥터 아이콘 클릭 → **jupyter 파란불** 확인 ✅

---

## 5. 매번 사용 전 체크리스트

**1. 원격 서버에서 Docker 컨테이너 실행 확인**
```bash
docker container ls | grep ptgpu-claude
# 없으면:
ptclaudedocker.sh
```

**2. 맥미니에서 SSH 터널 실행 확인**
```bash
ps aux | grep "ssh.*7777"
# 없으면:
ssh -fN -L 7777:localhost:7777 shong@210.219.33.32 -p 7774
```

**3. Claude Desktop → 커넥터 아이콘 → jupyter 파란불 확인**

**4. 브라우저에서 작업할 노트북 열어두기**
```
http://localhost:7777
token: claudetoken123
```

---

## 6. 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `Connection error to localhost:7777` | SSH 터널 미실행 | `ssh -fN -L 7777:localhost:7777 ...` 실행 |
| `Forbidden` | Jupyter 토큰 불일치 | 도커 실행 시 토큰 하드코딩 확인 |
| `quote_from_bytes() expected bytes` | `jupyter-collaboration` 미설치 | `docker exec ... pip install jupyter-collaboration` 후 commit |
| `not found in jupyter server` | 노트북 파일 없음 | JupyterLab에서 노트북 새로 생성 |
| 셀 추가되나 실행 안 됨 | 브라우저에서 노트북 미열림 | JupyterLab에서 해당 노트북 열기 |
| `externally-managed-environment` | Homebrew Python에 직접 pip 설치 시도 | venv 만들어서 설치 |
| pipx가 python@3.14 끌고 옴 | Homebrew pipx dependency 문제 | pipx 쓰지 말고 venv 직접 사용 |

---

## 7. 동작 확인

Claude Desktop 채팅창에서:

```
test.ipynb 노트북 열고 print("hello world") 셀 추가해서 실행해줘
```

JupyterLab에서 실행 결과 `hello world` 출력 확인 ✅
