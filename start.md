# Realtime-chat 启动说明

## 1) 进入项目目录

```bash
cd /root/Realtime-chat/Realtime-chat
```

## 2) 启动后端服务（必须）

```bash
python RealtimeSTT_server2.py
```

- WebSocket 文本通道: `ws://<服务器IP>:9001`
- WebSocket 音频通道: `ws://<服务器IP>:9002`

## 3) 启动前端页面（可选，推荐）

```bash
python -m http.server 8090 --bind 0.0.0.0
```

- 浏览器访问: `http://<服务器IP>:8090`

## 4) 启动 WebUI（可选）

```bash
python webui.py --host 0.0.0.0 --port 8089
```

- 浏览器访问: `http://<服务器IP>:8089`

---

## 后台运行（screen）

### 后端

```bash
screen -dmS rstt_server bash -lc 'cd /root/Realtime-chat/Realtime-chat && python RealtimeSTT_server2.py'
```

### 前端静态页

```bash
screen -dmS rstt_frontend bash -lc 'cd /root/Realtime-chat/Realtime-chat && python -m http.server 8090 --bind 0.0.0.0'
```

### WebUI

```bash
screen -dmS rstt_webui bash -lc 'cd /root/Realtime-chat/Realtime-chat && python webui.py --host 0.0.0.0 --port 8089'
```

### 常用 screen 命令

```bash
screen -ls
screen -r rstt_server
```

- 退出会话不停止进程: `Ctrl+A` 然后按 `D`

---

## 进程检查与停止

### 检查

```bash
pgrep -af 'RealtimeSTT_server2.py|http.server 8090|webui.py'
```

### 停止

```bash
pkill -f RealtimeSTT_server2.py
pkill -f 'http.server 8090'
pkill -f 'webui.py --host 0.0.0.0 --port 8089'
```

## 备注

- 当前语音合成为阿里云 CosyVoice，API Key 读取路径: `/root/apikey.txt`
- 语音输出文件默认在: `/root/Realtime-chat/Realtime-chat/out/`
