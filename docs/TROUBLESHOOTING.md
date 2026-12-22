# 踩坑排障全记录（Troubleshooting）

把一块 `ESP32-S3-BOX-3` 打磨到“稳定连网、不卡顿、不爆音、秒应答、不断句、不乱码”，我们在真实硬件上踩过 8 个非常有代表性的坑。全部记录在此，帮你省下几天排查时间。

---

## 坑 1：插上电脑完全识别不到串口（`/dev/ttyACM0` 不出现）

- **现象**：把盒子插到官方附带的扁底座（`ESP32-S3-BOX-3-DOCK`）上，再用 USB-C 线连电脑，屏幕能亮，但 `ls /dev/ttyACM* /dev/ttyUSB*` 什么都没有。
- **根因**：
  1. 扁底座（`DOCK`）背面的 USB-C 口**只接了 5V 供电，没有数据线**；
  2. 部分随机附带或普通充电线是**纯充电线**（无 D+/D- 数据线）。
- **解决**：
  - 刷机时把盒子从底座拔下来，用**确认带数据传输功能的 USB-C 线**（或雷电线）直接插到**白色主机侧面的 USB-C 接口**，Linux 下立刻会出现 `/dev/ttyACM0`（USB VID:PID `303a:1001`）。
  - 刷完一次之后，以后全部走 `./scripts/ota-update.sh <IP>` 无线升级，再也不用拔线。

---

## 坑 2：信号满格（-38 dBm），但说话播报“一顿一顿”卡顿

- **现象**：盒子离路由器很近，Wi-Fi 信号极强，但播报回复时声音断断续续、卡顿掉帧。
- **根因**：ESPHome 默认开启 `wifi: power_save_mode: LIGHT`。实测 Ping 盒子会出现周期性的 **`121–129 ms` 抖动尖峰**，把默认的 `100 ms` 音频 DMA 缓冲区瞬间饿空，造成爆裂/卡顿。
- **解决**（已固化在 `esphome/cici-box3.yaml`）：
  1. 关闭 Wi-Fi 省电：`wifi: power_save_mode: NONE`（实测 Ping 立刻从 `125 ms` 降到稳定 **`3.5–8 ms`**，0% 丢包）；
  2. 加大音频与媒体缓冲：`box_speaker: buffer_duration: 500ms`，`speaker_media_player: buffer_size: 2000000`（充分利用 16 MB PSRAM）。

---

## 坑 3：声音调大后严重爆音、破音、听不清

- **现象**：把 `volume_max` 调到 `0.95` 后，HA 里滑块拉高，声音反而糊成一片滋滋响。
- **根因**：BOX-3 内置 1W 迷你喇叭 + `ES8311` DAC 的物理不失真上限就在 `0.80` 左右，超过后功放与振膜进入削波失真区。
- **解决**（已固化在 `esphome/cici-box3.yaml`）：
  - 在 `audio_dac` 中将 `volume_max` 硬锁死为 **`0.80`**。此时在 Home Assistant 里把媒体音量滑到 `90%–95%`（映射 `0.785` 硬件增益），既足够洪亮，又保证绝不破音。

---

## 坑 4：喊完 `"Hi Cici"` 屏幕变了，但本地 `"我在。"` 提示音完全不出声

- **现象**：唤醒成功后屏幕切了表情、也开始听说话了，但预先编进固件的 `wozai.flac`（"我在。"）根本没播出来。
- **根因**：ESPHome 的 `media_player.speaker.play_on_device_media_file` 是**异步启动**的；原逻辑紧接着就执行 `wait_until: not media_player.is_announcing`，此时播放器还没来得及进入 `announcing` 状态就被瞬间跳过，立刻调用 `voice_assistant.start` 抢走了共享的 I2S 总线，把 `"我在。"` 直接掐死。
- **解决**（已固化在 `esphome/cici-box3.yaml`）：
  - 引入全局状态锁 `wake_ack_playing`，唤醒触发后先 `micro_wake_word.stop` → `wait_until: not microphone.is_capturing` → 播放 `wozai_sound` → 先 `wait_until: media_player.is_announcing` 确认真的开播 → 再 `wait_until: not is_announcing && not speaker.is_playing` 等播完 → 最后才启动 `voice_assistant.start`。
  - 同理，在 `on_stt_vad_end` 播放思考提示音 `thinking_sound` 前也加上 `wait_until: not microphone.is_capturing`。

---

## 坑 5：对话时屏幕上下出现两条白色豆腐块（`□□□□□□`）

- **现象**：思考和回复界面上下各有一条白框，里面显示的全是竖长条豆腐块，还挡住了桌宠的头顶和下巴；日志里不断刷 `[W][font:205]: Codepoint ... not found`。
- **根因**：ESPHome 上游 BOX-3 模板只内嵌了拉丁英文字体 `Figtree`（`GF_Latin_Core`），不含任何汉字字形；并且它按 31 **字节** 截断文本，还会把 UTF-8 中文从中间劈开。
- **解决**（已固化在 `esphome/cici-box3.yaml`）：
  - 2.4 寸屏（`320×240`）原本一行也显示不下完整句子，直接从 `thinking_page` 和 `replying_page` 移除上下两行白框文字栏，换来**满屏无遮挡的桌宠表情**，同时彻底消灭字形缺失警告。
  - 若确实需要显示中文，可在 `font:` 中嵌入精简 3500 常用汉字 TTF（BOX-3 有 16 MB Flash 空间足够）并将截断改为 UTF-8 字符边界安全截断。

---

## 坑 6：AI 回复稍微长一点，说到一半就突然戛然而止

- **现象**：问一个较长的问题（比如人物生平或全屋设备总结），盒子里说到一半（例如刚念到“如果……”或“燃气热水器正常……”）就突然停住不说了。
- **排查思路**：
  1. 先用 `assist_satellite.announce` 直接给 BOX-3 推一段 53 秒超长固定文本 + 串口全程抓日志，验证盒子本身能一口气完整播完 54 秒零报错 → **排除硬件/缓冲问题**。
  2. 检查 `wyoming-bridge` 日志发现 TTS 收到的输入文本本身就只有截断后的前几十个字 → **锁定问题在对话上游（LightHappier）**。
- **根因**：上游流式代理在轮询原地更新（in-place streaming）的 Agent 消息时，若过早推进消息游标 `cursor` 而未重新拉取同一 `Seq` 的最新正文，就会误把“写了一半的草稿”当成最终回复返回给 Home Assistant。
- **解决**：更新到最新版 **`aiursoft/lighthappier:latest`**（已在 LightHappier 修复原地流式消息的完整收敛判定，并在多句长回复上验证通过）。

---

## 坑 7：纯 CPU 跑开源 TTS 延迟太高（甚至要等 10~40 秒）

- **现象**：服务器不想占用 GPU 显存，把 `Kokoro-v1.1-zh` INT8 放到 CPU 上跑，结果 20 字要 4 秒、200 字要近 40 秒，交互体验崩盘。
- **解决**：切换至 **`sherpa-onnx` + `Matcha-Icefall zh-en` + `Vocos-16kHz`**（已集成到本仓库 `backend/wyoming-bridge/`），纯 CPU 4 核即可做到短句 **`0.10–0.14 秒`**、长句按标点分句流式吐出（首包 `0.28 秒`），**0 显存占用**。

---

## 坑 8：自定义中文唤醒词误触发严重（随便说句中文就亮屏）

- **现象**：v1 初版只用 Edge-TTS 合成中文正样本，配英文官方负样本训练，结果实测对着盒子说“小爱同学”、“拉上书房的窗帘”竟然有近一半（`9/19`）误唤醒。
- **根因**：官方 25 GB 负样本以英文和环境噪声为主，模型偷懒学到了“**中文音素 / Edge-TTS 声学特征 = 唤醒**”的捷径。
- **解决**：用**完全相同的合成器和声线**批量生成 1,668 条中文硬负样本并赋予高惩罚权重（`sampling_weight: 8.0, penalty_weight: 2.0`），重训 v2 后误触发率直接降到 **`0/23`**（详见 [WAKEWORD_TRAINING.md](WAKEWORD_TRAINING.md)）。

---

## 坑 9：脱离 HA 自建直连网关时，推送 16kHz WAV 报错 `ESP_ERR_NOT_SUPPORTED`

- **现象**：使用 `aioesphomeapi` 直连 BOX-3 后，盒子成功拉取了网关返回的 `.wav` 文件，但在 `60ms` 内立刻报错退出无声音，串口日志显示 `Media reader encountered an error: ESP_ERR_NOT_SUPPORTED`。
- **根因**：`esphome/cici-box3.yaml` 中 `speaker_media_player` 的 `announcement_pipeline` 声明了 `format: FLAC`、`sample_rate: 48000`、`num_channels: 1`，固件侧只启用了对应的 **48 kHz 单声道 FLAC** 解码管线。
- **解决**（已内置在 `backend/cicibox-gateway/gateway.py`）：
  - 使用常驻 `ffmpeg`（`-probesize 32 -analyzeduration 0 -fflags +nobuffer -compression_level 0 -frame_size 1152 -flush_packets 1 -avioflags direct -ar 48000 -ac 1 -f flac`）将 Matcha 产出的 16 kHz PCM 在 ~46ms 内实时转码为 48 kHz 单声道 FLAC，并通过 HTTP Chunked 流式推给 BOX-3，同时实现**首句到达立刻开口、长回答边想边播**。

---

## 坑 10：说话末尾总是吃掉最后 1–2 个字

- **现象**：整段播报前半段都非常清晰流畅，但到最后总像被突然掐掉，吞掉结尾 1–2 个汉字。
- **根因**：
  1. `Matcha-Icefall` 输出极为紧凑，最后一个音节后仅保留 ~100ms 尾部静音；
  2. 为消除 Wi-Fi 抖动卡顿，固件中 `box_speaker: buffer_duration` 设为 `500ms`；ESPHome `speaker_media_player` 在解码器读到流末尾（EOF）切回 `IDLE` 时，会在 I2S DMA 缓冲尾部提前停播约 `400–500ms`——刚好对应中文末尾 1–2 个字。
- **解决**（已内置在 `backend/cicibox-gateway/gateway.py`）：
  - 在每段完整音频流结束前自动追加 **`700ms` 数字静音尾垫**（环境变量 `STREAM_TRAILING_SILENCE_MS`，默认 `700`）。首句起播零额外延迟，且即便硬件 DMA 尾部提前截断 `500ms`，切掉的也只是纯静音，最后一个字完整响亮。
