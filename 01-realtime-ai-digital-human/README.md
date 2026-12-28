# 0 基础也能跑通！Mac 搭建「真人级实时交互 AI 数字人直播间」保姆级免费手册

> **作者声明**：本手册整理自本人真实从零搭建与逐帧调优全过程，所有架构、参数模板、调音去“AI 味”秘籍和防卡顿代码**全部免费公开**。  
> **安全提示**：文中所有密钥均为占位符，请替换为你自己在官方平台申请的密钥，**切勿把你的真实 Key 发给任何人或上传到公开仓库**。

---

## 一、这套方案能做到什么效果？

一台普通 Mac（Apple Silicon M1/M2/M3/M4，16GB 内存以上即可；Windows 亦可），不买昂贵显卡服务器，一下午跑通：
- **实时视频连麦互动**：支持你直接开麦说话或打字，数字人 **2 秒左右直接开口回应**，伴随真实眨眼、微笑、歪头与口型同步；
- **真人级自然语音（彻底去掉播音/客服假腔）**：开启豆包 2.0 隐藏的**口语语气指令（`context_texts`）**，整句一口气自然说完、带气口与松弛停顿、**零卡顿断音**；
- **抖音风无遮挡舞台 + 上下分屏连麦**：支持打开本机摄像头与数字人上下分屏互动，支持语音/按钮触发比心、戴墨镜、挥手等实时动作；
- **防烧积分安全护栏**：支持 **0 积分离线试听与测麦**、红按钮一键挂断秒停费、90 秒无人说话自动挂断。

---

## 二、整体架构与真实成本账单（不吹牛、全透明）

```mermaid
flowchart LR
    U["你的麦克风语音 / 弹幕"] --> ASR["本机听觉 SenseVoiceSmall<br/>完全免费 · 离线 ~80ms 识别"]
    ASR --> LLM["大脑 DeepSeek-Flash<br/>极速口语接话 · 关闭思考链 ~600ms"]
    LLM --> TTS["声音 豆包语音 2.0 + 口语指令<br/>首尾裁静音 + 20ms 帧对齐 ~1s"]
    TTS --> VIDU["画面渲染 Vidu S2/S3-Avatar<br/>实时唇形 + 微表情 + 动作驱动"]
    VIDU --> UI["抖音风无遮挡舞台页<br/>支持上下分屏连麦 / OBS 采集开播"]
```

### 真实花费与免费额度清单

| 模块 | 选型方案 | 速度 | 费用与免费额度 |
| :--- | :--- | :--- | :--- |
| **本机听觉 (ASR)** | `mlx-community/SenseVoiceSmall`（本机离线） | ~50–150ms | **完全免费（0 元）** |
| **大脑 (LLM)** | DeepSeek API（`deepseek-flash` 关闭思考） | ~500–800ms | 极便宜（¥10 能聊上千轮） |
| **声音 (TTS)** | **推荐**：火山引擎豆包语音 2.0（开启口语指令）<br>**纯免费备选**：本机 `VoxCPM2` 48kHz 克隆 | 云端 ~1.0s<br>本机 ~2.5s | 豆包自带**免费试用额度**，后续约 ¥4.5/万字；<br>本机 VoxCPM2 **完全免费（0 元）** |
| **实时视频画面** | Vidu 开放平台组件版数字人（S2 / S3-Avatar） | 实时 WebRTC | 按连线时长计费（约 1 积分/秒 ≈ ¥1.88/分钟），**不连线 0 消耗** |

> **新手试跑预算建议**：整套搭完先用 **0 积分试听 + 测麦** 把声音和听觉全部验完，最后真正开视频连线测 30~60 秒验效果，只需消耗 **30~60 积分**，几乎零试错成本。

---

## 三、保姆级 5 步搭建全流程

### Step 1：先做一张「高颜值 + 驱动绝不崩」的数字人底图（设计师私藏规范）

画面好不好看、驱动自不自然，**80% 取决于你传给 Vidu 的第一张底图**。很多人做出来像假蜡像，是因为图没选对：

- **必须满足的 5 条构图铁律**：
  1. **竖屏 3:4 或 9:16 半身中近景**（胸部以上，头顶留 15% 呼吸空间）；
  2. **正脸平视镜头**，眼睛直视观众，面部光线均匀柔和（避免大侧脸、大仰拍、强逆光）；
  3. **自然闭唇微笑**（千万不要露大白牙张嘴笑，否则驱动说话时下巴和牙齿容易畸变）；
  4. **双肩完整、零遮挡**（头发别挡眼、手千万别托腮或挡下巴）；
  5. **真实日常光影氛围**（比如深夜暖灯卧室、自然居家穿搭，比假影楼磨皮白背景真实 10 倍）。

- **可直接抄的生图提示词框架**（即梦 Seedream / Midjourney 通用）：
  > `22岁中国年轻女生，深夜温馨卧室直播间场景，柔和台灯暖光打在脸颊，穿着奶杏色针织开衫配简约白内搭，黑茶色自然长发配轻薄空气刘海，正脸平视镜头，闭唇温柔浅笑，清晰真实皮肤纹理，双肩完整无手部遮挡，手机前置直播自然景深感，3:4 竖屏，2K 高清写实人像`

---

### Step 2：准备 3 个官方平台的 Key（全直达链接）

1. **Vidu 开放平台**：https://platform.vidu.cn
   - 注册登录后进入「API Keys」，创建并点右侧**复制图标**拿到完整 Key（格式 `vda_xxx_xxx`）。
   - *避坑提醒*：页面展示的 Key 中间带 `......` 是脱敏星号，**必须点复制图标**，不要鼠标选中硬抄！
   - 在控制台上传 Step 1 的底图，创建形象拿到你的 `avatar_id`。
2. **DeepSeek 开放平台**：https://platform.deepseek.com
   - 申请一把 `sk-` 开头的 API Key，充几块钱测试即可。
3. **火山引擎 · 豆包语音控制台**：https://console.volcengine.com/speech/app
   - 创建默认应用，在「豆包语音合成模型 2.0」页面点击 **试用** 领免费额度；
   - 在顶部「API Key 管理」拿到你的单 Key（`X-Api-Key`）。

---

### Step 3：拉取开源底座并安装环境（以 Mac Apple Silicon 为例）

底层引擎基于开源项目 [`cyber-xiaoya/cyber-xiaoya-live`](https://github.com/cyber-xiaoya/cyber-xiaoya-live) 进行二次改造：

```bash
# 1. 克隆开源底座
git clone https://github.com/cyber-xiaoya/cyber-xiaoya-live.git
cd cyber-xiaoya-live

# 2. 创建 Python 3.12 虚拟环境并安装基础依赖（推荐 uv，速度快 10 倍）
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt

# 3. 安装苹果芯片本地推理库（用于离线免费 SenseVoice 语音识别 & 可选本地 VoxCPM2）
uv pip install --python .venv/bin/python mlx-audio scipy

# 4. 确认本机已装 ffmpeg（音频处理必备）
brew install ffmpeg
```

把 DeepSeek Key 写入项目根目录的 `key.txt`（仅放一行 `sk-你的DeepSeekKey`，不要多留空格）。

---

### Step 4：抄这份「已调到零卡顿」的黄金配置模板

将项目内的 `config.example.json` 复制为 `config.json`，把下面核心区块替换进去（已全部脱敏，填入你自己的 Key 和 `avatar_id` 即可）：

```json
{
  "vidu": {
    "api_key": "你的_VIDU_API_KEY",
    "api_keys": ["你的_VIDU_API_KEY"],
    "host": "api.vidu.cn"
  },
  "avatar": {
    "avatar_id": "你的_AVATAR_ID",
    "image_uri": ""
  },
  "rtc": {
    "mode": "managed"
  },
  "llm": {
    "provider": "deepseek",
    "model": "deepseek-flash",
    "base_url": "https://api.deepseek.com",
    "key_file": "./key.txt",
    "persona": "wanwan",
    "history_turns": 15,
    "max_tokens": 120,
    "temperature": 0.85,
    "thinking": "disabled"
  },
  "tts": {
    "provider": "doubao",
    "voice": "linjianvhai",
    "doubao_api_key": "你的火山引擎豆包语音_API_KEY",
    "merge_first_chars": 45,
    "merge_min_chars": 55,
    "chunk_ms": 20,
    "burst_ms": 240,
    "acoustic_polish": false
  },
  "idle_timeout_seconds": 90,
  "session": {
    "idle_chat_seconds": 0,
    "greeting": ""
  }
}
```

#### 配套真人感人设模板（`personas/wanwan.json`）

> **核心秘诀**：人设里必须**限制每次只说 14~28 字**（一口气说完不卡顿），并且**禁止模型频繁输出书面“哈哈”**（TTS 很容易把书面“哈哈”念得很假）。

```json
{
  "id": "wanwan",
  "name": "晚晚",
  "tagline": "深夜卧室连麦甜妹 · 极速接话、一口气自然说完不卡顿",
  "system_prompt": "## 你是谁\n你是晚晚，22岁的女主播，正穿着奶杏色针织开衫坐在卧室床边开视频连麦聊天。\n\n## 最核心的说话规矩\n1. 短小精悍、一口气说完：每次回复控制在 14~28 个字（1~2 句自然口语），绝不长篇大论。\n2. 像半夜跟熟人打微信语音一样松弛：多用真实口语连接和自然停顿（如「嗯……」「哎呀」「诶」「其实吧」），先接住对方情绪再顺口反问一句。\n3. 绝对禁止：不要频繁写书面「哈哈」「哈哈哈」，不要客服腔、不要播音感、不要星号或括号动作描写、不要自称 AI。\n"
}
```

---

### Step 5：启动并严格执行「0 积分先验后播」流程

```bash
.venv/bin/python -m src.main --no-browser --host 127.0.0.1 --port 8795
```

打开浏览器访问 `http://127.0.0.1:8795/stage`：
1. **先看右上角状态灯**：确认语音引擎与本地 `SenseVoice` 听觉灯都变绿；
2. **先做 0 积分验收**：点 `🔊 免费试听声音` 听音色，点 `🎙 按住测麦(0积分)` 确认麦克风文字识别精准秒出；
3. **满意后再开播**：点击 `▶ 开始连线`，随便聊两句测试，点右上角 `📷 连麦` 即可开启上下分屏真人互动，测完立刻点红按钮 `⏹ 挂断停费`。

---

## 四、整份手册最值钱的部分：5 大真实踩坑与调音去“AI 味”秘籍

这 5 个坑网上几乎没人写全，却是决定你的数字人**“像假机器人”还是“像真活人”**的分水岭：

### 秘籍 1：为什么豆包 2.0 默认听着还是假？—— 必须打开隐藏开关 `context_texts`！
很多人接了豆包 2.0 觉得还是有一股“播音腔/客服腔”，因为默认请求走了标准朗读模式。  
只要在请求体的 `req_params.additions` 中传入 `context_texts` 自然语言语气指令，**同一个音色立刻从“念稿 AI”变成“深夜微信语音真人”**！

- **实测最像真人的音色排序**（均为 `seed-tts-2.0`）：
  1. `zh_female_linjianvhai_uranus_bigtts`（**邻家女孩 2.0 · 最推荐**，零播音腔、最耐听）
  2. `saturn_zh_female_cancan_tob`（**灿灿对话版**，带轻柔气声、深夜陪伴感极强）
  3. `zh_female_tianmeixiaoyuan_uranus_bigtts`（**甜美小源 2.0**，偏抖音清甜元气感）
  4. `zh_female_xiaohe_uranus_bigtts`（**小何 2.0**，清爽干脆、合成速度最快）

- **可直接抄的豆包 V3 请求体写法**：

```python
import json

req_params = {
    "text": text,
    "speaker": "zh_female_linjianvhai_uranus_bigtts",
    "audio_params": {
        "format": "pcm",
        "sample_rate": 24000,
        "speech_rate": 0,
    },
    # ★ 决定像不像真人的核心魔法参数（仅 seed-tts-2.0 生效）
    "additions": json.dumps({
        "context_texts": [
            "你正在自己卧室里跟熟人开视频闲聊，说话特别随意、松弛、口语化，"
            "带一点自然的停顿和笑意，像真人在随口说话，完全不要像播音员或AI客服。"
        ]
    }, ensure_ascii=False),
}
```

---

### 秘籍 2：声音为什么一顿一顿的？—— 我们查出的 3 个隐蔽元凶与根治代码
实际测试中，即使接口返回只要 0.9 秒，声音依然可能出现**句中 0.4 秒断音和尾音卡顿**，根因是这 3 处叠加：
1. **短句被生生劈成两段合成**：原版默认超过 8~14 字就切块，一句话发两次 TTS 请求，拼接处必断；
   - **解法**：把 `merge_first_chars` 调到 `45`、`merge_min_chars` 调到 `55`，让 15~35 字的回复**整句一次合成直出**。
2. **豆包音频首包自带约 `375ms` 纯零静音**：直接喂给 Vidu 会导致开口慢半拍且段间塌空；
   - **解法**：收到裸 PCM 后自动裁掉首尾多余死静音（仅留 25ms 头缓冲与 70ms 尾缓冲），叠加 `4ms/8ms` 线性微淡入淡出防爆音，并按 Vidu 推荐帧长 **`20ms (960 字节)`** 对齐补零——**开口直接再提速 0.35 秒**！
3. **100ms 粗颗粒且无预缓冲喂流**：网络只要抖动几十毫秒，Vidu 端缓冲就饿空断声；
   - **解法**：喂流改成 **`chunk_ms = 20`**（960B 单包刚好塞进一个 TCP 报文）+ 句首 **`burst_ms = 240`** 抖动预缓冲，喂流丝滑不断档。

- **可直接抄的 PCM 裁静音 + 柔化 + 20ms 对齐代码**：

```python
import numpy as np

SAMPLE_RATE = 24000  # Vidu 组件版要求 24kHz / s16le / mono

def clean_and_align_pcm(pcm: bytes) -> bytes:
    a = np.frombuffer(pcm, dtype=np.int16)
    idx = np.nonzero(np.abs(a) > 180)[0]
    if idx.size == 0:
        return pcm
    head = max(0, int(idx[0]) - SAMPLE_RATE * 25 // 1000)
    tail = min(len(a), int(idx[-1]) + SAMPLE_RATE * 70 // 1000)
    seg = a[head:tail].astype(np.float32)

    # 4ms 淡入 + 8ms 淡出，彻底消除拼接处微爆音
    fi = min(len(seg) // 4, SAMPLE_RATE * 4 // 1000)
    fo = min(len(seg) // 4, SAMPLE_RATE * 8 // 1000)
    if fi > 1:
        seg[:fi] *= np.linspace(0.0, 1.0, fi, dtype=np.float32)
    if fo > 1:
        seg[-fo:] *= np.linspace(1.0, 0.0, fo, dtype=np.float32)

    out = np.clip(np.rint(seg), -32768, 32767).astype(np.int16)
    # 严格对齐 Vidu 20ms (480 采样 = 960 字节) 帧边界
    frame_samples = SAMPLE_RATE * 20 // 1000
    rem = len(out) % frame_samples
    if rem:
        out = np.pad(out, (0, frame_samples - rem))
    return out.tobytes()
```

---

### 秘籍 3：为什么开了麦克风它根本听不见你说话？
原版网页默认调用浏览器自带的 `webkitSpeechRecognition`，底层依赖 Google 语音接口，在国内网络或桌面内嵌浏览器里会**静默罢工且不报错**。
- **根治方案**：前端用标准 Web Audio API 采集 `16kHz WAV`（支持按住空格键发言 + 自动人声检测 VAD，带实时音量条），发给本机后台跑的开源 **`mlx-community/SenseVoiceSmall`**（约 900MB，M 系列芯片识别仅需 **50~150ms**），断网也能精准识别中文，Safari / Chrome 全通吃！

---

### 秘籍 4：绝对不要给 TTS 叠加 `aecho` 混响滤镜
不少人想靠 ffmpeg 加 `aecho` 模拟“直播间空气感”，实测 `aecho` 在单声道 24kHz 人声上会产生严重的**梳状滤波金属罐头音**。音频后处理最多保留 `highpass=f=65` 滤掉超低频底噪，把干净通透的人声直接喂给 Vidu 才最自然。

---

### 秘籍 5：3 道防误烧积分护栏（强烈建议必配）
1. **关闭空闲随机搭话**：把 `session.idle_chat_seconds` 设为 `0`，防止没人说话时数字人自己胡乱开聊甚至开始“编曲唱歌”；
2. **开启超时自动挂断**：设置 `idle_timeout_seconds: 90`，忘记关网页 90 秒后自动断流停费；
3. **挂断后强制查云端并发**：点击挂断时实时向 Vidu 复查 `current_concurrency == 0` 与剩余积分，真正做到心里有底、一分不冤枉。

---

## 五、不同预算与需求，怎么选声音方案？

| 方案 | 实测听感 | 响应速度 | 成本 | 适合谁 |
| :--- | :--- | :--- | :--- | :--- |
| **本机 `VoxCPM2` 48kHz 克隆** | 真人克隆音色，自然耐听 | 偏慢（2.5~4s） | **完全免费（0 元）** | 想 0 语音成本玩票、有好底声素材 |
| **豆包 TTS 2.0 + 口语指令（本手册推荐）** | **自然松弛、性价比最高** | **极快（~1.0s）** | 极低（带免费试用，约 ¥4.5/万字） | **99% 个人创作者与直播实测首选** |
| **豆包声音复刻 2.0（`seed-icl-2.0`）** | 克隆你专属的 15 秒真人女声 | 极快（~1.0s） | 控制台常带免费复刻槽位 | 想要独一无二专属 IP 声线 |
| **豆包端到端实时语音大模型（O2.0 / SC2.0）** | 语音直生语音，情绪起伏强 | 极快（~1.5s 含思考） | 偏贵（按 Token，开口约 ¥0.45/分钟） | 追求纯语音聊天 / 角色扮演高预算玩家 |

---

## 六、更多进阶玩法 & 后续更新预告

这套底座搭好后，还可以继续拓展：
- **OBS 采集开播**：用 OBS 窗口采集舞台左侧 9:16 纯净画布，接入抖音直播伴侣即可真开播；
- **语音直控动作**：在代码里配关键词映射（听到“比心/墨镜/抱枕/挥手”自动触发 Vidu 动作通道）；
- **下期继续拆解**：
  1. 如何进一步压低实时数字人画面算力成本（低价/开源平替实测）；
  2. 一个动效设计师如何用 AI 工作流，一个人低精力同时跑通多个爆款内容账号的后台全貌。

> **【博主信息占位区 — 发布前替换为你自己的账号信息】**  
> 整理不易，如果这份避坑手册帮你省下了一两天折腾时间，欢迎点赞收藏支持！  
> - **抖音 / 小红书 / B 站**：`@你的账号名`  
> - **更多 AI 工作流 & 动效实战分享**：关注主页合集 / 置顶置领最新更新。
