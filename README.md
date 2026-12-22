# CiciBox

> **一个跑在你桌面（或墙面 86 盒）上的开源 AI 语音桌宠——基于 ESP32-S3-BOX-3 + Happier，全本地唤醒、全链路流式开口，可替代传统云端智能音箱（如小爱同学）。**

![CiciBox RoboEyes 活眼睛预览](docs/assets/cici-roboeyes-preview.png)

CiciBox 将乐鑫 **ESP32-S3-BOX-3** 改造成一台 **全本地、零云端录音、首句即播、可扩展任意工具能力的 AI 语音桌宠**：

- **直连真正有“大脑”的 AI Agent**：通过本仓库内置的独立流式网关 **`CiciBoxGateway`** 与 [LightHappier](https://github.com/aiursoftweb/lighthappier) 直连 [Happier](https://github.com/happier-dev/happier) 会话——手机、电脑与桌宠共享同一个持续在线的 AI 助手。
- **不绑定单一智能家居平台**：桌宠语音链路本身**零 Home Assistant 依赖**。只要给你的 Happier AI Agent 配上 Home Assistant API（或其他工具/技能），就能用自然语言控全屋设备、查传感器历史与功耗；就算 Home Assistant 宕机，桌宠依然照常在线，甚至可以对着盒子让 AI 帮你远程修 Home Assistant。
- **硬件级隐私唤醒**：自研精修的 `"Hi Cici"` 片上唤醒词模型（`microWakeWord` v2，仅 `61 KB`）7×24 运行在 ESP32-S3 芯片本地。待机时**零音频字节离开设备**，机身另带物理静音断麦键。
- **0 显存本地兜底 + 社区接口顺手提质 + 全链路真·流式开口**：内置 `sherpa-onnx` + `Matcha-Icefall zh-en` 作为纯本地离线基座（纯 CPU **~0.1 秒**单句合成、0 显存、内置驼峰/缩写防吞词规整）；同时提供可选的 `edge-xiaoyi` 熔断增强模式——如果社区逆向的免费 Edge Read Aloud 接口（`edge-tts`）恰好可用，就顺手借它把中英混读音质拉满；一旦超时（首包 `>4s`）、断网或失效，**当句立刻拉黑外网 4 小时**并无缝回落纯本地 `Matcha-zh-en`，绝不形成硬依赖。配合 `CiciBoxGateway` 实现 **LLM SSE 实时分句 → 边合成 → HTTP Chunked 48 kHz FLAC 边下边播**。
- **RoboEyes 风格“活眼睛”丝滑动画**：受 [FluxGarage/RoboEyes](https://github.com/FluxGarage/RoboEyes) 启发，告别静态 PNG 贴图，纯黑底（`#000000`）霓虹青（`#00F0FF`）**15 FPS 实时程序化矢量变形引擎**——涵盖 7 种情绪（待机随机眨眼与 3D 透视偷瞄、静置 60 秒斜眼皮打瞌睡、竖长椭圆倾听、一大一小好奇思考、弯月笑眼蹦跳说话、倒 V 怒眉异常、微弱息瞳静音），固件体积缩减 **62%**（仅 `1.71 MB` / `21.1%` Flash）；搭配 Teams 风格 **~180 ms 极速清脆双音唤醒提示音（前静音仅 `2.2 ms`）** 与思考提示音，以及局域网 `/api/stop` 远程秒打断与 `/api/announce` 主动播报接口。

---

## 整体架构（默认：独立全链路流式直连）

```mermaid
flowchart LR
    BOX["ESP32-S3-BOX-3\n(ESPHome + 片上 Hi Cici 唤醒\n+ 15 FPS RoboEyes 活眼睛 + 本地提示音)"]
    GW["CiciBoxGateway\n(aioesphomeapi :6053\n+ 本地 WebRTC VAD\n+ 实时分句 & 48k FLAC 流 :10401)"]
    STT["语音转文字 (STT)\nwyoming-whisper / 自建 WhisperX"]
    TTS["0 显存本地流式 TTS\nWyomingBridge (本地 Matcha-zh-en 基座\n+ 可选 edge-tts 顺手提质 / 异常熔断4h)"]
    LH["LightHappier (/v1)\nOpenAI 兼容 SSE 流式桥接"]
    HAPPIER["Happier AI 会话\n(大语言模型 + 任意工具调用)"]
    TOOLS["可选外部工具\n如 Home Assistant / 运维脚本等"]

    BOX -- "1. 唤醒后上传 16k PCM" --> GW
    GW -- "2. 本地 VAD 断句 -> Wyoming STT" --> STT
    STT -- "3. 识别文本" --> GW
    GW -- "4. SSE stream: true 提问" --> LH
    LH <--> HAPPIER
    HAPPIER -. "按需调用工具 (如控家/修 HA)" .-> TOOLS
    LH -- "5. 逐字 SSE 增量吐出" --> GW
    GW -- "6. 按标点实时分句 -> Matcha TTS (~0.08s/句)" --> TTS
    TTS -- "7. 16k PCM" --> GW
    GW -- "8. 常驻 ffmpeg -> HTTP Chunked 48k FLAC 边下边播" --> BOX
```

> **也兼容传统 Home Assistant Assist 模式**：如果你希望直接用 Home Assistant 管理语音管线，同一份 BOX-3 固件无需修改即可被 HA 自动发现（在 `backend/docker-compose.yml` 中加 `--profile ha` 即可拉起 HA）。两种模式的详细对比与时序图详见 [架构设计文档](docs/ARCHITECTURE.md)。

---

## 硬件准备

| 项目 | 建议规格 | 注意事项 |
|---|---|---|
| **主机** | **乐鑫官方 `ESP32-S3-BOX-3` 或 `ESP32-S3-BOX-3B`** | 务必选择乐鑫原版套件（16MB Flash + 16MB PSRAM + ES8311/ES7210 音频芯片）。不要购买引脚与音频芯片不同的第三方魔改板，无法直接刷入本固件。 |
| **数据线** | 带数据传输能力的 USB-C 线（普通 USB-A 转 C 数据线或全功能 C-to-C 线） | 刷机时必须**直接插在白色主机侧面的 USB-C 口**！附带的扁底座（DOCK）USB-C 口**仅支持 5V 供电，不走数据**。 |
| **后端主机** | 任意 Linux 主机 / NAS / 迷你主机（4 核 CPU + 2 GB 内存即可流畅运行） | 无需独立 GPU 即可跑满本地 `Matcha-Icefall` 极速 TTS；若有 GPU 可选配 WhisperX 获得更高中文识别精度。 |

---

## 仓库目录说明

本仓库托管**我们自研或深度定制的声明式代码、刷写脚本与避坑文档**；对于 Happier、LightHappier、Whisper、Home Assistant 等成熟外部开源项目，直接通过 Docker 拉取官方公开镜像。

```text
CiciBox/
├── LICENSE                         # MIT 开源协议
├── README.md                       # 本文件（项目介绍与一键复现指南）
├── esphome/                        # ESP32-S3-BOX-3 完整 ESPHome 声明式固件
│   ├── cici-box3.yaml              # 已调优：纯黑 15 FPS RoboEyes 活眼睛引擎、Wi-Fi 防卡顿、喇叭 0.80 防爆音、250ms 低延迟缓冲与并发唤醒音效
│   ├── sounds/                     # 本地 48kHz 单声道 FLAC 音效（默认 wake_ding.flac 极速双音 / thinking.flac / 可选 wozai.flac）
│   └── wakewords/                  # 自训精修 v2 "Hi Cici" INT8 模型（61 KB，sliding_window_size=3, cutoff=0.78）
├── scripts/                        # 零本地依赖的容器化编译/刷写/OTA/日志脚本
│   ├── compile.sh                  # 编译固件并生成 SHA256SUMS
│   ├── flash-usb.sh                # USB-C 一键首刷（自动识别 /dev/ttyACM*）
│   ├── ota-update.sh               # 无线 OTA 增量更新（~30 秒生效）
│   └── logs.sh                     # 串口或无线实时日志排查
├── backend/
│   ├── docker-compose.yml          # 一键拉起全套后端（默认独立流式网关模式；加 --profile ha 可选拉起 HA）
│   ├── .env.example                # 环境变量模板
│   ├── cicibox-gateway/            # 独立全链路流式语音网关（aioesphomeapi + VAD + 实时分句 48k FLAC 流）
│   └── wyoming-bridge/             # 深度定制的 Wyoming 极速 TTS/STT 桥接服务快照（纯 CPU 0 显存）
└── docs/
    ├── ARCHITECTURE.md             # 端到端流式架构、双模式对比与延迟拆解
    ├── WAKEWORD_TRAINING.md        # "Hi Cici" 自定义片上唤醒词训练与压测报告
    └── TROUBLESHOOTING.md          # 真实落地 10 大硬核踩坑与根治方案
```

---

## 快速复现指南

### 第 1 步：编译并 USB 首刷 BOX-3 固件

> 不需要在本机安装 Python / ESP-IDF，脚本会自动调用 `ghcr.io/esphome/esphome:latest` 容器。

```bash
git clone https://github.com/Anduin2017/CiciBox.git
cd CiciBox

# 1. 编译固件（首次拉取 ESP-IDF 约需数分钟，后续有 .cache 增量编译仅需 ~30 秒）
./scripts/compile.sh

# 2. 用带数据传输功能的 USB-C 线直接连接【白色主机侧面 USB-C 口】，一键烧录
./scripts/flash-usb.sh
```

> 若串口无法进入下载模式：按住主机侧面 **Boot** 键，点按一次 **Reset** 键后松开 Boot，再重新执行 `./scripts/flash-usb.sh`。

### 第 2 步：给 BOX-3 配网并记下局域网 IP

1. 烧录完成后设备自动重启，屏幕点亮显示 Cici 桌宠界面。
2. 手机连接热点 **`Cici Box 3 Fallback Hotspot`**（或 `cici-box-3-xxxxxx`），在配网页面选择家庭 Wi-Fi 并保存。
3. 在路由器中查看盒子分到的局域网 IP（建议为其绑定静态 IP，例如 `192.168.1.100`）。

### 第 3 步：一键启动后端全链路流式栈

```bash
cd backend
cp .env.example .env
# 编辑 .env，至少填写：
#   BOX3_IP=<盒子局域网IP>
#   CICIBOX_PUBLIC_HTTP_BASE_URL=http://<本宿主机局域网IP>:10401
#   CICIBOX_LLM_API_KEY=<你在 LightHappier 配置的 OpenAI Key>
docker compose up -d --build
```

启动后服务如下：
- **CiciBoxGateway（独立流式网关 + 控制接口）**：`http://<主机IP>:10401`（自动连接 `BOX3_IP:6053`）
- **WyomingBridge（本地极速 Matcha-zh-en TTS）**：`<主机IP>:10400`
- **Wyoming Whisper（中文 STT）**：`<主机IP>:10300`
- **LightHappier（Happier → OpenAI `/v1` 流式桥接）**：`http://<主机IP>:5000`

参考 [LightHappier 文档](https://github.com/aiursoftweb/lighthappier) 配置你的 [Happier](https://github.com/happier-dev/happier) 连接、`OpenAI-Compatible API Key` 与默认会话 ID 后，即可验证连接与播报：

```bash
# 确认盒子已连上
curl http://127.0.0.1:10401/health

# 主动发一句流式语音播报测试
curl -X POST http://127.0.0.1:10401/api/announce \
  -H "Content-Type: application/json" \
  -d '{"stream":true,"text":"你好，我是你的桌面 AI 小宠物西西！现在喊我试试看吧。"}'
```

### 第 4 步：开喊对话 & 常用控制

对着盒子喊 **`Hi Cici`**（或 **`嗨西西`**）→ 盒子立刻“叮！”一声清脆双音响应、眼睛亮起倾听姿态 → 说出你的问题或指令，第一句生成好就会立刻开口播报！

- **远程一键打断闭嘴**：`curl -X POST http://<主机IP>:10401/api/stop`
- **远程调音量**：`curl -X POST http://<主机IP>:10401/api/volume -H "Content-Type: application/json" -d '{"volume":0.95}'`
- **无线 OTA 升级固件**（改表情或唤醒阈值后无需拔线）：`./scripts/ota-update.sh <BOX3的局域网IP>`
- **查看实时日志**：`./scripts/logs.sh <BOX3的局域网IP 或 /dev/ttyACM0>`

> **如需切换为 Home Assistant Assist 模式**：运行 `docker compose --profile ha up -d` 拉起 HA，停掉 `cicibox-gateway` 避免抢占 `6053` 端口，并在 HA 中添加 Wyoming（`10400`/`10300`）、[Extended OpenAI Conversation](https://github.com/jekalmin/extended_openai_conversation) 与自动发现的 `Cici Box 3`。

---

## 踩坑总结与进阶文档

- **[踩坑排障全记录（TROUBLESHOOTING.md）](docs/TROUBLESHOOTING.md)**：涵盖扁底座仅供电、Wi-Fi 省电卡顿、喇叭 `0.80` 破音、I2S 音效竞态、中文字幕豆腐块、CPU TTS 选型实测、长回复流式截断、48 kHz FLAC 流式转码、`700 ms` 尾音防吞字，以及唤醒死区提速优化等 **11 个真实问题与根治方案**。
- **[自定义唤醒词训练报告（WAKEWORD_TRAINING.md）](docs/WAKEWORD_TRAINING.md)**：如何用纯 CPU 训出 `0/23` 硬负样本误触发的专属 `microWakeWord` v2 模型。
- **[系统架构详解（ARCHITECTURE.md）](docs/ARCHITECTURE.md)**：端到端流式时序图、TTS 选型实测对比及双模式切换说明。

---

## 引用与致谢（成熟外部开源项目）

- **[Happier](https://github.com/happier-dev/happier)** & **[LightHappier](https://github.com/aiursoftweb/lighthappier)** — AI Agent 会话平台及 OpenAI 兼容 SSE `/v1` 桥接层
- **[ESPHome](https://github.com/esphome/esphome)** & **[aioesphomeapi](https://github.com/esphome/aioesphomeapi)** — 声明式 ESP32 固件框架与 Native API 协议库
- **[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)** — 高性能本地 ONNX `Matcha-Icefall zh-en` 中英语音合成引擎
- **[wyoming-faster-whisper](https://github.com/rhasspy/wyoming-faster-whisper)** — 开源 Wyoming 协议本地语音识别服务
- **[microWakeWord](https://github.com/kahrendt/microWakeWord)** — ESP32 片上 INT8 低功耗唤醒词训练与推理框架
- **[FluxGarage/RoboEyes](https://github.com/FluxGarage/RoboEyes)** — 纯黑极简流态变形机械眼睛视觉与情绪设计灵感
- **[Home Assistant](https://github.com/home-assistant/core)** & **[Extended OpenAI Conversation](https://github.com/jekalmin/extended_openai_conversation)** — 可选智能家居后端及 Assist 语音管线兼容方案

---

## 后续规划（Roadmap）

- [x] **脱离 Home Assistant 的独立全链路流式网关（`backend/cicibox-gateway/`）**：`aioesphomeapi` 直连 + WebRTC VAD + LLM SSE 实时分句 + Matcha 0 显存 TTS + HTTP Chunked 48 kHz FLAC 首句即播 + 700 ms 尾音防吞字。
- [x] **纯黑底 15 FPS 丝滑变形 `RoboEyes` 活眼睛引擎 + 极速双音唤醒**：彻底移除静态位图，所有情绪通过浮点插值连续形变，固件体积缩减 62%（`1.71 MB`）；配合 `2.2 ms` 前静音 `wake_ding.flac` 与 `sliding_window_size=3` 实现随叫随应。
- [ ] **多房间多设备协同 & 房间位置感知**：单个 `CiciBoxGateway` 同时接管多台 BOX-3（如客厅 / 书房 / 卧室），自动为对话附带来源房间上下文（在卧室说“关灯”即默认关卧室灯）、跨设备防“全屋齐声答到”唤醒仲裁、支持定向单房间或全屋广播（`/api/announce`）、以及卧室夜间定时调暗/息屏。
- [ ] **全双工 + `esp_aec` 语音打断（Barge-In）**：利用 `ES7210` 硬件回环参考通道实现说话过程中喊 `"Hi Cici"` 随时语音打断。
- [ ] **SENSOR 底座外设接入**：启用套件自带的毫米波存在雷达（人来自动亮屏、人走息屏）、温湿度传感器与红外发射器。

---

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。欢迎 Fork、魔改和提交 PR，一起做出更好玩的桌面 AI 小宠物！
