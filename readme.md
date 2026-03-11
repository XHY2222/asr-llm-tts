# Realtime-chat 实习项目说明（ASR + LLM + TTS）

## 1. 项目定位

本项目是一个**实时语音对话系统**，核心目标是将用户语音输入转换为可理解的文本，再通过大模型生成回答，并最终合成为语音返回给用户，形成完整的“听-想-说”闭环。

项目适合用于：

- 语音助手原型验证
- 企业知识问答（可结合 RAG）
- 多端语音交互 Demo（浏览器/WebSocket）

---

## 2. 核心能力

- **ASR（语音识别）**：基于 RealtimeSTT / faster-whisper，支持实时音频分段识别。
- **LLM（对话推理）**：支持 OpenAI 兼容接口，完成问答生成。
- **TTS（语音合成）**：支持 Edge-TTS、Aliyun CosyVoice、GPT-SoVITS。
- **WebUI 配置面板**：基于 NiceGUI，可视化配置模型、API、语音参数并启动服务。
- **WebSocket 通信**：文本与音频通道分离，支持浏览器实时交互。

---

## 3. 端到端工作逻辑

用户语音进入系统后，主流程如下：

1. 客户端通过 WebSocket 将音频帧发送到服务端（默认文本通道 `9001`，音频通道 `9002`）。
2. 服务端进行重采样（统一到 16k）并送入 `AudioToTextRecorder`。
3. ASR 输出完整句子后，进入对话层。
4. 对话层先判断是否命中新松知识库关键词：
   - 命中：走 RAG + ReAct Agent（检索知识片段后回答）。
   - 未命中：走普通 LLM 对话。
5. 得到文本回复后，按标点进行句段处理并触发 TTS。
6. TTS 生成音频文件，服务端将文本与音频（Base64）回传客户端播放。

这条链路实现了“实时识别 -> 语义推理 -> 语音回播”的完整闭环。

---

## 4. 技术实现与代码结构

主要目录（应用主目录在 `/root/Realtime-chat/Realtime-chat`）：

- `RealtimeSTT_server2.py`：主服务入口（推荐）
  - WebSocket 服务
  - ASR/LLM/TTS 编排
  - 新松 RAG 与 Agent 路由
- `webui.py`：NiceGUI 控制台
  - 配置管理（读写 `config.json`）
  - 启停后端脚本
- `config.json`：系统配置中心
  - 模型、接口、参数、前端主题等
- `RealtimeSTT/`：实时语音识别核心模块
- `utils/`：配置、日志、TTS、RAG、在线检索等功能模块
- `tests/`：脚本式测试与示例

---

## 5. 当前技术框架

### 后端

- Python 3.10+
- asyncio + threading（并发处理连接与音频任务）
- websockets（双通道实时通信）

### 语音识别（ASR）

- RealtimeSTT
- faster-whisper（支持本地模型与 GPU/CPU 推理）

### 大模型（LLM）

- OpenAI SDK（兼容接口模式）
- 智谱 ZhipuAI SDK
- 可扩展至私有推理服务

### 语音合成（TTS）

- Edge-TTS
- Aliyun CosyVoice（使用）
- GPT-SoVITS

### 前端与配置

- NiceGUI（WebUI）
- JSON 配置驱动（`config.json`）

---

## 6. 当前实现特点

- 已完成语音对话主链路搭建，具备可运行、可演示能力。
- 已支持多种 LLM/TTS 后端切换，便于不同场景部署。
- 已接入企业知识问答能力（新松 RAG + Agent）。
- 已提供可视化配置界面，降低调试与部署门槛。
- 在工程上完成了日志、目录初始化、配置持久化等基础能力。

---

## 7. 未来改进方案（重点）

### 方案目标

将系统从“API 驱动的对话系统”升级为“本地可控、低延迟、可流式反馈”的语音智能体。

### 7.1 Token 转流式输出（Streaming）

当前建议改造为：LLM 一边生成 token，一边分段触发 TTS 与前端展示。

预期收益：

- 降低首字延迟（TTFT）
- 提升对话体感流畅度
- 支持“边说边播”

实施要点：

- LLM 接口改为 `stream=True` 或本地推理流式回调。
- 增加增量文本缓冲器（按标点/长度阈值切片）。
- TTS 支持分段异步合成和顺序播放队列。
- 此处可以使用vllm进行部署

### 7.2 模型不再使用 API（本地化部署）

将核心模型迁移至本地推理，减少外部依赖。

预期收益：

- 数据隐私更可控
- 成本更稳定
- 离线/弱网环境可运行

实施要点：

- 引入本地推理服务（如 vLLM / llama.cpp / transformers + FastAPI）。
- 统一抽象 LLM/TTS Provider 接口，做到“配置切换，无需改业务流程”。

### 7.3 LLM 升级为 Qwen3.5-4B

规划将当前 API 模型替换为本地 `Qwen3.5-4B`。

建议方向：

- 保留 system prompt、top_p、temperature 等参数映射，兼容现有配置。

### 7.4 TTS 升级为 Qwen CosyVoice

规划将语音合成主链路统一到 `Qwen CosyVoice`（本地推理版本）。

建议方向：

- 支持流式语音合成与实时播放。
- 统一输出格式（如 16k/24k PCM 或 MP3），减少前端兼容成本。

---

## 8. 建议的落地路线图

1. **第一阶段：流式化改造**
   - 完成 LLM token 流式输出
   - 完成分段 TTS 与播放队列
2. **第二阶段：模型本地化**
   - 接入 Qwen3.5-4B 本地推理
   - 替换外部 API 依赖
3. **第三阶段：语音能力升级**
   - 接入 Qwen CosyVoice 本地 TTS
   - 优化延迟、稳定性、并发能力

---

## 9. 运行方式（简版）

在 `/root/Realtime-chat/Realtime-chat` 下运行：

```bash
python webui.py
```

或直接启动后端：

```bash
python RealtimeSTT_server2.py
```

可以直接交给ai Realtime-chat/start.md 启动服务
---

## 10. 总结

这个项目已经完成了 ASR + LLM + TTS 的实时语音对话基础闭环，并具备配置化、可扩展、多后端兼容的工程基础。下一步重点是**流式输出**与**模型本地化**：

- LLM 使用 **Qwen3.5-4B**
- TTS 使用 **Qwen CosyVoice**

通过这两项升级，可以显著提升系统响应速度、稳定性和可控性，更适合实习成果展示与后续产品化迭代。
