# WyomingBridge（独立社区快照）

> **说明**：本目录是从 Aiursoft 内部仓库 `InternalImages/WyomingBridge` 拷贝并适配公开 `python:3.12-slim` 基础镜像的独立快照，目的是方便社区在 `git clone` 本仓库后无需任何私有镜像即可通过 `docker compose up -d --build` 一键复现。本快照不保证与内部仓库实时同步。

## 核心能力

1. **内置 0 显存极速纯离线基座（`matcha-zh-en`）**：
   - 纯本地离线默认底座，零外网依赖；镜像构建时自动下载 `sherpa-onnx` 的 `matcha-icefall-zh-en` 与 `vocos-16khz-univ.onnx` 权重；
   - 纯 CPU 运行，短句合成耗时约 `0.10–0.14s`，长句自动按标点分句流式推流；
   - 内置 Markdown / Home Assistant 实体 ID 清理、驼峰词自动拆分（`ProArt → Pro Art`、`GitHub → Git Hub`）与缩写展开，避免回落本地时出现 OOV 吞词。
2. **可选顺手提质音色（`edge-xiaoyi` + 4 小时异常熔断回落本地）**：
   - 借助社区逆向的免费 Edge Read Aloud 非官方接口（`edge-tts`，`zh-CN-XiaoyiNeural`、`24 kHz`，**仅供个人自用学习**）：如果它恰好可用，就顺手提升中英混读音质；
   - **4 小时断路器保护**：若首包超过 `4.0s`、总耗时超过 `10.0s` 或遇任何断网/限流/接口变更，立刻拉黑该接口 **4 小时**（`EDGE_TTS_COOLDOWN_SECONDS=14400`），**当句无缝回落**至本地 `Matcha-Icefall zh-en`（重采样对齐 `24 kHz` 保证不断流），满 4 小时自动探活；若想完全禁止访问外网，将 `TTS_VOICE=matcha-zh-en` 或 `EDGE_TTS_ENABLED=false` 即可。
3. **可选上游 OpenAI 兼容 STT / TTS 桥接**：
   - 如已有自建 WhisperX（`/v1/audio/transcriptions`）或自定义克隆音色 TTS（`/v1/audio/speech` + `/api/voices`），只需在环境变量中填入 `STT_BASE_URL` / `TTS_BASE_URL` 即可通过同一个 `10400` 端口统一暴露给 Home Assistant。

## 本地运行单元测试

```bash
python3 -m unittest discover -s . -p "test_*.py" -v
```
