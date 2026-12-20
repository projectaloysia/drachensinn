# Drachensinn 声画感知技术调研

**建议先做按原片时间回查，再做自动选帧。** 保留 BV 原页的 WebM、同步 WAV、按需 JPEG，以及用户手动授权的单标签页听音。用拼图、频谱和播放状态帮助模型选择要读的部分。三个上游都没有覆盖这条完整路径，现阶段没有必要将任何一个设为必装依赖。

| 开发决策 | 依据 | 应保留的能力 |
| --- | --- | --- |
| 最先借鉴 film-matinee 的顺读、独立复查和选帧 | 本机样本前 9 秒有 180 个视频包，15 fps 时间网格只命中 135 个。仅增加输出端采样频率无法补回遗漏 | 从源视频轨按显示时间戳读取短窗口，已有 WebM 仍作通用传输载体 |
| 借鉴 Listening Bridge 对状态来源和时效的标注 | 能回答“在哪儿播放”和“位置是否可信”。它没有取得声音 | 播放器时钟、已取到的原声、歌词三者分别记录，优先使用现有浏览器时钟 |
| 有音乐需求再引入 whale-listen 的局部频谱或音符层 | 滑音、密度和候选起音能辅助定位。音符列表无法表达完整音色和说话语气 | 总能回到相同区间的原声。不因没有音符就删去任何声音 |

[基线与对照](#baseline) · [whale-listen](#whale) · [film-matinee](#film) · [Listening Bridge](#bridge) · [实测与开销](#checks) · [复用与许可](#reuse) · [实施顺序与验证](#plan)

## 证据口径和版本

调查日期为 2026-12-20（UTC+8）。沿 [Lutopia 项目索引](https://lutopia.app/companion/) 和 [上游目录](https://github.com/DasterProkio/awesome-ai-companion/tree/0dc88ba76c1d936a71723d7f70466419e3c4a33c) 交叉定位。三个原仓库分别为 [migratorywhale/whale-listen](https://github.com/migratorywhale/whale-listen)、[idleprocesscc/film-matinee](https://github.com/idleprocesscc/film-matinee) 和 [yoruuuchan/listening-bridge](https://github.com/yoruuuchan/listening-bridge)。以下源码链接固定到查阅的提交。Issues、PR 和发布页会变化。

| 项目 | 版本与提交（提交日用 UTC） | 目录定位与问题记录 |
| --- | --- | --- |
| Drachensinn | [0.6.2 · 1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19](https://github.com/projectaloysia/drachensinn/commit/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19) · 12-19 | 本机 `codex/windows-work`、本地 main 与查询时 GitHub 默认分支一致。调查开始时工作树干净 |
| whale-listen | [0.2.0 · ffc2985fcd8345f5cab14a9b29e04df979700ebc](https://github.com/migratorywhale/whale-listen/commit/ffc2985fcd8345f5cab14a9b29e04df979700ebc) · 11-22 | [目录第 362 行](https://github.com/DasterProkio/awesome-ai-companion/blob/0dc88ba76c1d936a71723d7f70466419e3c4a33c/README.md#L362) · [1 个开放 Issue](https://github.com/migratorywhale/whale-listen/issues/1) 与 [1 个合并 PR](https://github.com/migratorywhale/whale-listen/pull/2)，下文分别核查 |
| film-matinee | [0fc0123f28cb4dcde945bac37dc73cd92df6a9a9](https://github.com/idleprocesscc/film-matinee/commit/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9) · 07-26 | [目录第 465 行](https://github.com/DasterProkio/awesome-ai-companion/blob/0dc88ba76c1d936a71723d7f70466419e3c4a33c/README.md#L465) · [所有状态 Issues](https://api.github.com/repos/idleprocesscc/film-matinee/issues?state=all&per_page=100) 与 [PR](https://api.github.com/repos/idleprocesscc/film-matinee/pulls?state=all&per_page=100) 均为空 |
| Listening Bridge | [0.1.1 · de011bc8a87505f28dbe541816d9b580420386c4](https://github.com/yoruuuchan/listening-bridge/commit/de011bc8a87505f28dbe541816d9b580420386c4) · 11-13 | [目录第 478 行](https://github.com/DasterProkio/awesome-ai-companion/blob/0dc88ba76c1d936a71723d7f70466419e3c4a33c/README.md#L478) · [所有状态 Issues](https://api.github.com/repos/yoruuuchan/listening-bridge/issues?state=all&per_page=100) 与 [PR](https://api.github.com/repos/yoruuuchan/listening-bridge/pulls?state=all&per_page=100) 均为空 |

**〔源码〕** 表示从固定版本的执行路径、配置或测试定义确认。**〔本轮实测〕** 表示本机运行或对公开数据复算。**〔既有记录〕** 是仓库之前的开发实验或用户反馈。**〔作者说明〕** 包括作者和 Issue 提交人的描述。**〔推断〕** 包含按参数估算的成本和工程建议。空问题列表不能证明兼容性。未安装、运行三个外部项目，未调用外部模型、查询私人会话或上传用户媒体。

<a id="baseline"></a>
## 1. Drachensinn 当前能交付什么

### 1.1 输入、编码与传输〔源码〕

**自动 BV 路径。** [extension/bili-source.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/bili-source.js#L5-L82) 从播放器已请求的资源中识别音频和画面候选，按 BV 和分 P 识别页面。视频准备时再用公开分集信息核对 cid、时长和音画对应关系。请求省略凭证，拒绝重定向。整条压缩音轨最多 48 MiB，先解码为 16 kHz 并混成单声道。当前限制 20 分钟，遇到受保护的播放器或不支持的流会退出，部分失败静默处理。[来源匹配及清理](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/bili-source.js#L137-L181) · [准入与错误处理](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/bili-source.js#L214-L301)

- **耳。** [extension/timeline.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/timeline.js#L4-L34) 以 PCM 为基准，通常每段 9 秒，余尾小于 3 秒时合并。按需预览和只读字段使用独立 PCM16 WAV。默认分批生成整条音轨的 WAV 列表，单段一个 Base64 字段，和视频分块规则不同。[生成循环](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/timeline.js#L103-L155)
- **眼。** [extension/encode.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/encode.js#L8-L82) 用 Mediabunny 和 WebCodecs，视频源按 Range 读取，要求 206 及完整范围，源上限 512 MiB，读取缓存 12 MiB。按原片时间查询 **15 fps** 固定网格，最长边 640、短边至多 360，独立编码 VP9 目标 240 kbps，音频从同一 PCM 重采样到 48 kHz 编成 32 kbps Opus。每段片内时间归零。[采样与编码](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/encode.js#L84-L135)
- **传输。** [extension/eye.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/eye.js#L120-L220) 发布 `drachenauge/1` 清单，保留当前及相邻段的压缩字节，预取下一段。当前段按每块 190,000 个 Base64 字符输出，核对段号、代次、顺序、长度和 SHA-256。播放进度和正在读取的段互相独立。校验能发现错块，不能证明页面来源可信。页面脚本也能读这些字段。参考[扩展作用域](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/manifest.json#L8-L15)和[接收器的重组与临时文件清理](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/skills/drachensinn/scripts/receive.mjs#L14-L116)。
- **帧。** [extension/frames.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/frames.js#L3-L99) 从已编码的 WebM 每秒取一帧，或按片内秒定位。JPEG 数据 URL 通过降质量控制在 190,000 字符以内。`sourceMs` 已加段起点，指向命中的 WebM 帧在原片时间轴上的位置。此处提高采样率无法找回转码前已丢弃的帧。

**手动共听路径。** 用户选定 Chrome 标签页并启动后，[worker.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/worker.js#L56-L139) 用 tabCapture，监听播放器事件并每 250 ms 采时钟。[offscreen.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/offscreen.js#L62-L103) 经 AudioWorklet 写入 16 kHz 单声道环形缓冲，[默认 30 秒，可选 5–300 秒](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/duration.js#L1-L4)。[buffer.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/extension/buffer.js#L62-L131) 在跳转、恢复、变速等情况下隔断旧数据，音频末端与时钟锚点相差超过 1.5 秒时不推算片内位置。共享打开后经 [Windows 命名管道](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/src/native.js#L5-L30) 或 [回环 WebSocket](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/src/bridge.js#L12-L25) 按请求读取。可能包含同标签页的其他声音。自动 BV 路径不需要启动它。

**〔推断〕** 此处的“原生”指模型收到可听的声音和可看的像素。现有链路仍有混单声道、降采样、缩放、重编码和宿主二次采样。恢复原帧率、原分辨率、原始码流是三项不同目标。16 kHz 的音频带宽上限约 8 kHz，后续上采样不能恢复高频和立体声。

### 1.2 宿主边界

| 宿主 | 已确认的交付路径 | 不能由此推定 |
| --- | --- | --- |
| ChatGPT 网页及 Windows Work | 〔源码〕网页版有扩展即可尝试，前提是会话能使用装有扩展的外部 Chrome 及媒体工具。Windows 桌面辅以[插件清单](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/plugin.json) 与 [技能](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/skills/drachensinn/SKILL.md#L10-L31) 引导官方 Chrome 工具读页面。〔既有记录〕网页用户反馈成功，覆盖未知。Windows Work 实测反馈首段 0–9 秒 JPEG 与 WAV 同轮取得，无需本地 Node 或 FFmpeg。[记录](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/EXPERIMENT.md#L3-L13) | 插件不增加宿主解码权限。首段成功不代表直接解码了 WebM、已看完全片或可以后台常驻 |
| Codex 与视频工具 | 〔既有记录〕真实 BV 的首、尾段曾在同机交接后取得画面和音频。两条 BV 共 23 段的全部读回、解码来自独立开发验证。[桌面实验](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/EXPERIMENT.md#L17-L30) · [覆盖范围](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/EXPERIMENT.md#L45-L71) | 文件可解码、工具已返回媒体、模型已理解是三个层次。宿主不同，工具、文件系统和媒体支持可不同 |
| 本地 MCP / Windows Companion | 〔源码〕[src/server.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/src/server.js#L13-L67) 使用 stdio。`hear_latest` 只读已授权的完整窗口，返回 WAV 音频块与计时 JSON。[`watch_bilibili`](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/src/desktop-video.js#L21-L82) 只给 URL 时返回操作说明，配合元数据、一次性表单和收据交接临时 WebM | 不能自行录音、下载 BV 或把本机路径变成远端文件。表单有效 5 分钟，文件正常至多 10 分钟，单段至多 4 MiB，最多 8 个待处理收据。另有 [yt-dlp + FFmpeg 备用播放器](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/src/watch.js#L39-L81) |

### 1.3 能力对照〔源码归纳〕

| 维度 | Drachensinn | whale-listen | film-matinee | Listening Bridge |
| --- | --- | --- | --- | --- |
| 入口 | BV 原页、授权标签页、备用播放器 | 本地音频文件 | 本地视频或 URL 下载 | Windows 或 Android 媒体会话 |
| 实际交给模型的内容 | 同轴声画、WAV、JPEG 或本机文件引用 | 调用方提供音符 JSON、统计文本或频谱 PNG | 读片 MCP 提供选帧拼图、文本及批注，可仅有文本 | 曲目信息、时间线、事件与可选歌词 |
| 时间依据 | PCM 边界、显示时间戳或手动播放锚点 | 预测事件秒数、频谱时间格 | 媒体秒数、采样网格、字幕时间码与游标 | 播放器上报位置、速率、锚点年龄、歌词时间戳 |
| 原声 / 连续运动 | 可交付有声片段，实际覆盖取决于宿主 | 无原声交付 | 播放器能播视频，读片 MCP 无可听音轨或连续视频 | 均无 |
| 主要代价 | 浏览器转码、整轨 PCM 和 Base64、宿主工具调用 | 本地音高模型或 FFT、长 JSON / 大图 | FFmpeg 扫描、图片、文本、磁盘与可选识别 | 常驻服务、手机后台连接、外部查词与隐私授权 |

<a id="whale"></a>
## 2. whale-listen · 音符与连续频谱分别擅长什么

### 2.1 数据从哪里来〔源码〕

[README](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/README.md#L3-L52) 面向能读文本或看图片的 AI。[pyproject.toml](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/pyproject.toml#L1-L20) 要求 Python ≥3.10，列出 Basic Pitch、ONNX Runtime、pretty-midi、SciPy、librosa、NumPy 和 Pillow，版本多为下限。两个入口均为文件型 CLI，未见 MCP、持续音频输入或 LLM 客户端。音频默认在本地处理，之后给谁看文件取决于调用方。[作者列出的运行环境](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/README.md#L122-L129) 为 macOS / Linux、依赖约 200 MB，Windows 兼容性和实际安装体积待验证。单独运行 `whale_see.py` 只用 NumPy、librosa、Pillow，安装整个项目仍会拉入音高模型相关依赖。

| 入口 | 实际算法与输出 | 解读限制 |
| --- | --- | --- |
| [whale_listen.py · convert](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/whale_listen.py#L15-L81) | 兼容旧 SciPy 接口，优先使用 Basic Pitch 包内 `nmp.onnx`，否则回退包的默认模型。预测返回的 PrettyMIDI 直接写 .mid。各乐器 notes 被打平，按起点排序后写 JSON，含整数 MIDI 音高、音名、起止秒、持续时间和 velocity，时间保留三位小数 | 记录精度不等于预测误差。JSON 没有保留波形、声道、分轨、弯音曲线、逐帧置信或说话内容。MIDI 可能保留更多演奏事件，也不能还原原音色 |
| [whale_listen.py · analyze](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/whale_listen.py#L84-L174) | 打印音域、常用音、力度与时长统计，每 10 秒统计起音数，每 15 秒给音高均值和范围。以簇中首个起音为基准，严格小于 50 ms 的至少两个音组成一组。取相邻音符间隔大于 0.5 秒的前五个最长空隙 | `--analyze` 把摘要打印到标准输出，未并入音符 JSON。没有 BPM 跟踪、拍号、重音序列或和弦根音与性质识别。分解和弦可被漏掉，两个同时发声的来源可被错合 |
| [whale_see.py · spectrogram_db / render](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/whale_see.py#L24-L86) | librosa 转 22,050 Hz 单声道。4096 点 Hann 窗、256 点步长，实数 FFT 取幅度转 dB。默认 40–6000 Hz 对数频率，1700×520 绘图区按时间抽列，以分位数和最多 70 dB 范围映射亮度，输出 PNG | 窗宽约 186 ms，步长约 11.6 ms。亮度按图归一化，不能直接比较两图音量。谐波与滑音可见，缺少相位、立体声和声源归属。默认频带还裁掉两端 |

**关键依赖的实际含义。** 以满足版本约束的 [Spotify Basic Pitch 源码](https://github.com/spotify/basic-pitch/blob/9991303bba609a3b93089d13ec80d1d495083596/README.md#L10-L18) 为例，作者建议单件乐器优先。[predict](https://github.com/spotify/basic-pitch/blob/9991303bba609a3b93089d13ec80d1d495083596/basic_pitch/inference.py#L414-L463) 默认最短音参数 127.70 ms，MIDI 初始速度 120 是默认参数。[音符强度](https://github.com/spotify/basic-pitch/blob/9991303bba609a3b93089d13ec80d1d495083596/basic_pitch/note_creation.py#L415-L434) 来自模型帧激活均值，[写 MIDI](https://github.com/spotify/basic-pitch/blob/9991303bba609a3b93089d13ec80d1d495083596/basic_pitch/note_creation.py#L238-L250) 时映射到 0–127。不要把它解释成声压、演奏力度实测或测出的 BPM。上游未锁死这一依赖版本。

### 2.2 哪些描述经不起直接使用

- **〔源码 + 推断〕** `duration_sec` 取按起音排序的最后一项的结束时间，再舍入到 0.1 秒。前面仍有长音或末尾有环境声时会截短。若 A 持续 0–5 秒，B 在 1–1.1 秒，C 在 2 秒开始，算法会报告 0.9 秒空隙，A 实际仍在持续。即使取区间并集，也只能叫“未检出音符”。
- **〔本轮实测〕** 独立解析 [async.json](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/examples/async.json#L1-L13)，原文件 52,362 字节、354 项，按现有算法最长事件空隙为 [97.249–106.671 秒](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/examples/async.json#L1813-L1828)。[humpback.json](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/examples/humpback.json#L1-L5) 声明时长 19 秒，[最后一音](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/examples/humpback.json#L166-L174) 结束于 17.019 秒，按当前函数会得到 17.0 秒。示例和现版输出有差异，不能据此推断录音的真实时长。未运行音高模型。
- **〔作者说明〕** [PR #2](https://github.com/migratorywhale/whale-listen/pull/2) 已合并。作者称合成滑音只留下两段短音符。在有背景音乐的鲸声录音中，64 个预测音符全部来自音乐，三处滑音还要人复听确认。[原录音未随仓库提供](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/README.md#L85-L102)。[Issue #1](https://github.com/migratorywhale/whale-listen/issues/1) 的歌词来自第三方 fork 加入的 faster-whisper，包含中文同音误识反馈，主仓库的 [CLI 参数](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/whale_listen.py#L177-L207) 没有该功能。

### 2.3 对 Drachenohr 的价值〔推断〕

旋律清楚的片段可按问题请求音高变化和起音候选。歌声颤音、滑音、警笛可配短频谱定位，再复听对应 WAV。鼓点、气声、掌声、笑声和环境噪声即使有能量也可能没有可用音符。复杂混音没有分离或可靠的主唱归属，平均音高可能随伴奏变化。判断音色、语气和谁在唱时保留原声，并交代混单声道的限制。

频谱函数一次构造全部帧的索引矩阵。在 64 位整数下，按 `(1 + floor(秒数 × 22050 / 256)) × 4096 × 8` 估算，仅索引 9 秒约 24.25 MiB，20 分钟约 3.15 GiB，还未计 FFT 等数据。固定 1700 列画整片时每列约 0.71 秒。建议只对指定的 2–9 秒做分块分析，沿用 16 kHz 时间基准。输出少量带原片时间的候选和来源，频谱按需返回。纯文本宿主可读这些候选，但不能据此宣称听过。


<a id="film"></a>
## 3. film-matinee · 用拼图定位，回原片看细节

### 3.1 从片源到拼图〔源码〕

[README](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/README.md#L13-L45) 描述两条工作流。Python 生成器用 FFprobe / FFmpeg，配合 [requirements.txt](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/requirements.txt) 中的 NumPy、Pillow、aiohttp、MCP 1.x。另有本机 Range 播放器和浏览器示例。这两条路径返回的媒体不同。

1. **取源。** [tools/film_matinee_source.py](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_source.py#L217-L305) 对 URL 先经 yt-dlp 探测并下载缓存，浏览器 Cookie 需指定。后台任务可在前几张图生成后开始读，首图仍依赖源文件。[`film_open`](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_mcp.py#L1108-L1152) 默认请求高度上限 720，候选时间窗上限 420 秒、目标 16 格、4×4、不显式限制总张数。直接调用 [生成 CLI](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L2117-L2174) 时分别为 600 秒、最多 3 张。常规最小窗口 60 秒，尾段及局部精读另算。
2. **候选画面。** [tools/generate_film_matinee_core.py · sample_visual_frames](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L641-L724) 通过 FFmpeg 的 fps、缩放和补边滤镜默认每秒生成一张 64×36 RGB24 小图。按起点加序号乘步长估算时间，未逐张保存原流 PTS。预估原始候选缓冲超过 500 MiB 即拒绝。此值只约束这一块内存。
3. **切镜与选择。** [画面统计](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L544-L624) 比较全局色差、亮度、对比度、边缘、像素运动及 4×4 局部变化，暗场还考虑纹理。默认 [切点阈值](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L753-L813) 取变化量第 90 百分位和“中位数加 1.35 倍离散度”的较小者，离散度为上四分位数减中位数且至少为 1。切点默认间隔至少 4 秒，超过 18 秒的长段再拆。结合 [代表帧与短事件](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L825-L934)、动作、边界和长空档补帧，优先保留钉选时间，再按分数、时间距离和视觉相似性 [去重并限量](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1191-L1303)。这是启发式的代表画面选择，不能解释人物或剧情。
4. **决定片段并回取图像。** [process_sheet](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1985-L2063) 先在候选窗选帧，据目标数量缩短窗口，再用实际区间重选。每个选中时间 [另起 FFmpeg 抓一帧 PNG](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1306-L1335)，失败会填黑图。[抓取尺寸](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1963-L1982) 默认 460×260，单格名义尺寸 230×130。按 [排版](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1674-L1788) 与 [默认参数](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L2198-L2224)，带音量条的满四行图推算为 1600×838。保留时间、色带、字幕锚点和音量条，完整文字另存 sidecar。
5. **音频信号。** [sample_audio_levels / annotate_audio_events](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1338-L1426) 把第一音轨转成 **400 Hz** 单声道 PCM，每 250 ms 算 RMS，再开根、增益、限幅。用 ±0.5 秒峰值和 ±2 秒背景比较，给瞬态附近的画面加分。400 Hz 的采样率会丢掉大部分语音和音乐频段。[`_chunk_response`](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_mcp.py#L834-L900) 只返回文本和可选图片，图片缺失时仍能返回文字。音量条不能作为听过原声的凭据。

**〔推断〕** 适合压缩场景概览，字幕锚点和色带能帮助回查。不适合证明快速动作、嘴形、微表情或切镜精确时刻。1 秒候选间隔内完全出现又消失的事件可能不留任何视觉候选。不同镜头中的同色画面可能被去重，闪光可能造成误报。频繁逐帧 seek、候选窗口重叠与 OCR 会增加 CPU、解码和磁盘成本。图像减少不保证 token 同比例减少，密集对白的 sidecar 也会占上下文。

### 3.2 时间轴、字幕和可选识别〔源码〕

- URL [人工字幕优先，再看自动轨](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_source.py#L100-L117)，按语言选择。本地先找同名外挂，再试[容器内文本轨](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_source.py#L430-L466)。[解析器](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L184-L339) 处理 ASS、SSA、SRT、VTT 和偏移。相交判断两端含等号，紧贴分界点的字幕可能重复。请求区间、字轨和音量图共享秒数坐标，没有独立的声画漂移校正或逐帧对嘴保证。
- 缺原字幕时可用 [macOS Vision / Swift](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_ocr.py#L60-L101) 探测和读取烧录字幕。默认 2 fps、底部 34%、宽 960。OCR 与原字幕共用字幕区但标明来源和可用置信度，[音频转写另列](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1791-L1829)。当前 Windows 端无法原样运行该 Vision 桥。
- [自动策略](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L2264-L2346) 有非 OCR 原字幕时跳过自动转写，否则 `auto` 只用已安装并缓存的 Whisper，默认 medium。显式 `local` 可下载模型，显式 Groq/OpenAI 会发音频给服务，存在费用和隐私成本。[后端选择和音频提取](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_asr.py#L93-L180) · [API 请求](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_asr.py#L276-L319)
- [跨段 ASR](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L1871-L1946) 默认左右各取 1.5 秒上下文，以中点决定归属并按文本和时间去重。值得移植的是跨界证据归属规则。Drachensinn 应保留原始起止时间和所有相交引用，展示时去重，避免截掉跨段台词的前后半句。

### 3.3 线性阅读、精读与共同观影

**〔源码〕** [stdio 入口](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_reader_mcp.py#L11-L17) 启动时检查过期缓存。默认 24 小时未访问的 URL 原片符合清理条件，运行中的作业有[保护检查](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_cache.py#L281-L318)。定期清理需要另配调度。拼图、侧文件、进度和批注会留下，源文件删除后无法直接重取精读画面。[保留范围](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/README.md#L71-L77)

- [film_start / film_next / film_chunk / film_locate](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_mcp.py#L1573-L1656) 支持顺读、指定段、时间码和侧文搜索。[游标](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_mcp.py#L666-L699) 按 manifest 保存下一位置、代次与上一段结束时间，进程首次装载时若代次变化可按时间重定位。顺读先写游标再组装响应。它记住了进度，不能保证图像送达、说话人关系延续或模型看完了这一段。共用 manifest 的读取者还要考虑共用游标。
- [film_focus_range](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_mcp.py#L1216-L1390) 把最长 300 秒的局部复查看作单独任务，主游标不动。balanced 以 0.75 秒间隔找候选、目标 16 格。dense 以 0.5 秒间隔找候选、目标 20 格。后者常规帧去重仍有至少 1 秒间距。**2 fps 指筛选前的候选频率，实际交付的代表帧更稀疏。**
- [film_note / film_reply](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/film_matinee_mcp.py#L1659-L1719) 按分段和时间记录共享批注、回复。[示例 viewer](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/frontend/film-matinee-viewer.html#L463-L474) 每 2.5 秒轮询。另一路 [server.py](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/server.py#L176-L246) 提供本机 Range 流和区间字幕，[播放器](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/frontend/film-matinee-player.js#L159-L174) 读播放时间和当前截图。这支持围绕同一时间点讨论，未实现多端播放时钟锁定或向模型连续推流。
- 最接近扩展的是 [examples/frontend/film-matinee-visual-context.js](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/frontend/film-matinee-visual-context.js#L1400-L1629)。默认回看 90 秒，最多缓存 20 项，支持 `nextFrom` 并返回文本和整张图的 Base64。它依赖自有接口和[独立 video 元素跳转](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/frontend/film-matinee-visual-context.js#L175-L225)，受可寻址性和跨域读取限制。[示例限制](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/VISUAL_CONTEXT.md#L157-L162) 也说明浏览器原型与 Python 版音量条有差异。

**〔源码〕** 由于没有公开工单，额外核对了 [Windows 路径兼容提交](https://github.com/idleprocesscc/film-matinee/commit/5c2ff9182823f9fa225bac04e946a07a35486ae8) 与 [跨平台批注锁提交](https://github.com/idleprocesscc/film-matinee/commit/d61439d9b8d10d44d37dd27e51a30cf4556dd44d)。这些修复涉及路径与并发，不表示各宿主均已验证。

**〔推断〕** 直接把每个 Drachensinn WebM 喂给生成器会遇到 [小于 1 MiB 默认拒绝](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tools/generate_film_matinee_core.py#L2084-L2103)，仓库里首尾片段常低于阈值。普通入口有 `allow_small_video`，上述 focus 构造命令未传同一开关。短片还会丢失全片绝对时间和跨段上下文。若需要离线整片预览，可在独立环境对已授权完整文件试用。网页路径优先复用已有解码器与 PCM。


<a id="bridge"></a>
## 4. Listening Bridge · 持续同步的是播放器状态

**〔源码〕** [src/listening_bridge/context.py](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/context.py#L153-L208) 在完整结果中将 `audio_perception` 设为 null，健康检查报告 `audio_capture=false`。默认摘要还会省略部分字段。三种来源均未发现传输 PCM、编码音频或系统输出录音的实现。**曲目来自播放器，歌词来自查词服务，声音必须另有已授权的媒体路径。**

### 4.1 设备与时间

| 链路 | 采集与刷新〔源码〕 | 误差及部署影响〔推断〕 |
| --- | --- | --- |
| Windows | [media_session.py](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/media_session.py#L296-L339) 通过 WinRT 的 [GSMTC](https://learn.microsoft.com/en-us/uwp/api/windows.media.control.globalsystemmediatransportcontrolssession) 取活动会话。订阅会话、媒体、播放与时间线变化，并以默认 0.5 秒超时轮询。[选源逻辑](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/media_session.py#L404-L459) 优先 Apple Music，可能选到暂停会话 | 0.5 秒是本机监测等待时间，不能当作模型端延迟。窗口焦点、浏览器标签、系统会话可能分别指向不同媒体 |
| Android 应用 | [AndroidManifest.xml](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/android-app/AndroidManifest.xml#L7-L50) 申请通知监听授权、前台服务等，无 RECORD_AUDIO。[SessionMirror.java](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/android-app/src/dev/yoru/listeningbridge/SessionMirror.java#L60-L74) 调 [getActiveSessions](https://developer.android.com/reference/android/media/session/MediaSessionManager)，注册控制器回调。[快照](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/android-app/src/dev/yoru/listeningbridge/SessionMirror.java#L146-L275) 枚举各活跃会话，带目标标记、包名、媒体 ID、曲名、艺人、专辑、时长和播放状态等，优先 Apple Music | 获取通知监听权限的范围较宽。[监听器](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/android-app/src/dev/yoru/listeningbridge/MediaListenerService.java#L8-L32) 用于判断授权。即使无声音，曲名、应用和播放时间也可能暴露习惯。生产方案只应上送用户指定来源 |
| Android 调试通道 | [android_session.py](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/android_session.py#L314-L345) 另有 ADB 推送 helper 并运行 app_process 的管道入口，使用同类会话快照 | 适于开发验证，依赖调试授权，不宜成为普通用户的配对步骤 |

[Windows 快照](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/media_session.py#L88-L179) 用当前位置和上次更新墙钟，[Android 快照](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/android_session.py#L93-L169) 用手机自身的 elapsedRealtime 与播放状态更新时刻之差。仅 playing 且锚点有效时才按“上报位置 + 锚点年龄 × 倍速”外推。速率缺省取 1 并标注，已知时长时限制上界。有效锚点年龄不超过 30 秒可标 high。这个标签不能证明可做毫秒级同步。手机发出后的网络等待、查词耗时和播放器自身延迟都可能造成误差。

[事件队列](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/media_session.py#L183-L196) 最多 20 条，读取时剔除超过 600 秒的事件。移动端最近一次切歌或开始播放后 750 ms 内，或关键字段不全时，进入 [settling](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/context.py#L318-L363) 并[延后查词](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/context.py#L111-L146)。应借鉴“换曲期间暂不关联”，保留 Drachensinn 对跳播和时钟失效更严格的缓冲隔离。

### 4.2 通信、权限和歌词

**〔源码〕手机到服务。** [BridgeService.java](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/android-app/src/dev/yoru/listeningbridge/BridgeService.java#L124-L244) 在前台维持 WebSocket，失败以 2–60 秒退避，发送设备信息及会话 JSON。Python [phone_session.py](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/phone_session.py#L53-L132) 用设备 Bearer 认证，心跳 30 秒、等待 20 秒，新连接替换旧连接。端口默认回环 8777。Android 清单允许明文流量，跨网部署需自行保证 WSS/TLS。主动读取还会 [请求新快照，最多等待 3 秒](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/android_session.py#L238-L300)。一台服务器只选一个来源，尚无多设备时钟仲裁。

**〔源码〕服务到宿主。** [server.py](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/server.py#L196-L208) 在回环 8768 的 `/mcp` 提供无状态 Streamable HTTP。[工具](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/server.py#L65-L121) 分为 `get_listening_context` 的 summary/full 和 `control_playback` 的暂停、恢复、上一首、下一首。控制后[重新观察状态](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/media_session.py#L355-L386)。服务器可持续维护状态，模型仍需在宿主允许时调用。手机已连接、MCP 可访问、模型能后台主动发言是三件独立的事。远程 ChatGPT 示例另有 [单用户 OAuth 网关](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/gateway/gateway.mjs#L64-L103)，不能把回环 HTTP 当成随处可达的插件入口。

**〔源码〕歌词不是从音频中识别的。**

- [context.py 配置](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/context.py#L212-L253) 默认 LRCLIB，提供密钥时可增加 Musixmatch。缓存未命中时，[get/search](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/lyrics.py#L784-L856) 会发送歌名、艺人、时长及可选专辑。没有合适同步结果时才尝试已配置的次级来源。查询会话本身可能触发联网。可选 [SQLite](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/storage.py#L12-L66) 保存身份及候选，默认 30 天是读缓存的有效期，不保证物理清除。
- [候选筛选](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/lyrics.py#L123-L258) 检查标题、版本、歌手或专辑和标识冲突，时长差不超过 2 秒。该容差衡量曲目匹配，不是歌词逐句同步精度。[解析 LRC](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/lyrics.py#L267-L374) 支持 offset 与一行多个时间戳。无同步歌词、器乐或缺关键元数据时没有可靠的当前句。
- 只有 Android/phone 且 [时间线高可信](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/lyrics.py#L662-L679) 才按时间二分估计当前句。摘要默认请求前后三行、各可选 0–5 行。Windows 的当前句保留为空，仅提供邻近前后各至多两行。当前句距起点达到 12 秒会[降低可信度](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/src/listening_bridge/lyrics.py#L1183-L1220)，活动句的对齐置信最高为 medium。歌词不能证明歌手真的唱到了这一句。

**〔作者说明〕** [旧版 SPEC](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/SPEC.md#L107-L117) 记录 100 首中 30 首严格命中、2 首确认器乐，歌词起唱验证未通过。这里的 32% 属于早期样本，不能外推至当前实现。旧文档的单一来源与当前可选次级服务有差异。[v0.1.1 发布说明](https://github.com/yoruuuchan/listening-bridge/releases/tag/v0.1.1) 称 9 月 11 日手机至 ChatGPT 的链路曾跑通。[README](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/README.md#L276-L286) 同时列出后台保活和单连接限制。这些材料没有验证音频采集。

**〔源码 + 推断〕部署。** [pyproject.toml](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/pyproject.toml#L5-L24) 指定 Python 3.12、MCP 2.1.1、websockets 15.0.1、httpx 及 Windows WinRT 包，与 film-matinee 的 MCP <2 约束冲突，若试用应隔离环境。Android 是 Java 前台应用，[构建脚本](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/android-app/build.ps1#L73-L103) 最低 API 30、目标 35，使用仓库所带 Java-WebSocket 等 JAR。[网关](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/gateway/package.json#L8-L18) 另需 Node ≥22.19 且 <27、Express、SQLite 和 MCP SDK。无需额外感知模型，仍有设备权限、耗电、联网和保管令牌的成本。


<a id="checks"></a>
## 5. 本轮验证与成本边界

在 Windows 上使用仓库已有的 Node 26.12.1、Mediabunny 1.66.8 和 FFmpeg 2025-05-07（1b643e3f65），仅分析 [仓库自带演示](../demo/scenes.webm) 及测试数据。实验输出在内存中计数。以下没有测量模型理解质量。

### 5.1 漏帧发生在哪一步〔本轮实测〕

FFprobe 显示 960×432、VP9、20 fps，480 帧，显示时间从 0 到 23,950 ms，间隔 50 ms。Mediabunny `EncodedPacketSink` 枚举的关键包在 0、6、12、18 秒。以 `getPacket(i / rate)` 查询前 9 秒并按命中时间去重，结果如下。

| 查询方法 | 不同源视频包 | 能说明什么 |
| --- | ---: | --- |
| 枚举起点落入 [0, 9) 的包 | 180 | 该固定帧率样本的参考集合 |
| 20 次/秒 | 180 | 仅对此样本恰好对齐 |
| 15 次/秒 | 135 | 未命中 45 个，含 150、350、550 ms 等 |
| 1 次/秒 | 9 | 适合作为概览，单帧事件可能完全遗漏 |

这是对包时间的查询，未用 Chrome 重跑 WebCodecs，更没有声称 45 帧均有可见差异。另把完整源片按比例缩放、补黑至 64×36 RGB，按源顺序计算相邻帧所有通道平均绝对差。最大值 50.43/255 在 12.000 秒，次高 2.47，命中[生成器设置的场景交界](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/demo/generate.py#L139-L150)。只验证了一个强切换，未验证闪光、渐变或人物表情。

**〔推断〕** 15 fps 后补读更多 JPEG 无法恢复这 45 个未命中的源包。应在 `encode.js` 的原始轨上分出一条受限精读路径。当前依赖已导出 [CanvasSink](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/src/build.js#L7-L18)。顺序读取可用 [canvases(start, end)](https://mediabunny.dev/guide/media-sinks)，稀疏访问可用 `canvasesAtTimestamps`。可变帧率时按每帧的实际时间和持续时长判断覆盖，不能用平均 fps 乘时间推定精确帧号。

### 5.2 拼图省多少传输〔本轮实测〕

同一文件前 9 秒，保持宽高比。FFmpeg 抽帧后用相同 MJPEG 质量参数编码，统计每个 JPEG 的 `4 × ceil(字节数 / 3)` 再求和，不含数据 URL 前缀、标签和包装。拼图只有图像，无边框、文字和色带。比较对象是本机编码的代理样本，不是上游实际 PNG 或 Chrome 的质量自适应 JPEG。

| 采样与排版 | 图像数 | JPEG 总字节 | Base64 总字符 | 最长单图字符 |
| --- | ---: | ---: | ---: | ---: |
| 1 fps，320×144 | 9 | 60,679 | 80,916 | 9,188 |
| 同尺寸，3×3 拼图 | 1 | 58,094 | 77,460 | 77,460 |
| 每格 160×72，3×3 拼图 | 1 | 21,179 | 28,240 | 28,240 |
| 1 fps，640×288 | 9 | 155,100 | 206,812 | 23,632 |
| 同尺寸，3×3 拼图 | 1 | 152,398 | 203,200 | 203,200 |
| 15 fps，320×144 | 135 | 902,885 | 1,204,028 | 9,316 |
| 20 fps，320×144 | 180 | 1,203,672 | 1,605,140 | 9,316 |

**〔推断〕** 同尺寸 320 档拼图把图像对象从 9 个降到 1 个，字符只减少约 4.3%。每格长宽减半后相对九张 320 档图节省约 65.1%，丢失的正是小字和微表情细节。640 档合图在本次质量下超出现有 JPEG 单图预算，分开却能逐张通过。优先限制总像素与单图大小，再决定是否合图。Base64 字符、宿主传输字节、工具调用次数和视觉 token 应分开测，不能据此报告 token 降幅。

**复现要点。** 在仓库根目录运行 `node --test tests/buffer.test.js`。用 FFprobe 读取 `frame=best_effort_timestamp_time`。对 JPEG 实验，以下 Node ES 模块片段复算时间网格和两行 320 档对照。它按本次 FFmpeg 输出的 JPEG 结束标记计数，只用于该样本。画面变化实验用 `scale=64:36:force_original_aspect_ratio=decrease,pad=64:36:(ow-iw)/2:(oh-ih)/2,format=rgb24` 和 `-fps_mode passthrough` 输出原始像素。

```js
import { execFileSync } from 'node:child_process';
import { readFileSync } from 'node:fs';
import { Input, BufferSource, WEBM, EncodedPacketSink } from 'mediabunny';

const file = 'demo/scenes.webm';
const input = new Input({ source: new BufferSource(readFileSync(file)), formats: [WEBM] });
const sink = new EncodedPacketSink(await input.getPrimaryVideoTrack());
for (const rate of [1, 15, 20]) {
  const pts = new Set();
  for (let i = 0; i < 9 * rate; i++) {
    const packet = await sink.getPacket(i / rate);
    if (packet) pts.add(packet.timestamp);
  }
  console.log(rate, pts.size);
}
input.dispose();

for (const vf of ['fps=1,scale=320:144', 'fps=1,scale=320:144,tile=3x3']) {
  const data = execFileSync('ffmpeg', [
    '-nostdin', '-v', 'error', '-ss', '0', '-t', '9', '-i', file, '-an', '-vf', vf,
    '-c:v', 'mjpeg', '-q:v', '4', '-threads', '1', '-f', 'image2pipe', 'pipe:1'
  ]);
  let start = 0, chars = 0;
  while (start < data.length) {
    const marker = data.indexOf(Buffer.from([255, 217]), start);
    if (marker < 0) throw Error('Incomplete JPEG');
    chars += 4 * Math.ceil((marker + 2 - start) / 3);
    start = marker + 2;
  }
  console.log(vf, data.length, chars);
}
```

### 5.3 音频、缓冲与长片

- **〔本轮实测〕** [tests/buffer.test.js](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/tests/buffer.test.js) 的 18 项均通过，覆盖暂停、恢复、倍速、过期锚点、跳播、环形缓冲和工作线程迟到数据。测试使用模拟时钟，没有验证真实设备跨网同步。
- **〔本轮实测 + 计算〕** 调用仓库 `snapshot` 得到 9 秒 WAV 为 288,044 字节，即 384,060 个 Base64 字符。实际调用 `partition(1200000)` 得到 134 段。按每毫秒 32 字节加每段 44 字节 WAV 头计算，20 分钟合计 38,405,896 字节，逐段编码为 51,208,040 字符。单声道 Float32 PCM 另需约 73.2 MiB。此为数据量，未测浏览器峰值内存。短尾合并、PCM 与 DOM 生命周期影响真实峰值。
- **〔既有记录〕** 141.077 秒样本的 16 段 WebM 共 46 块、7,222,548 字符。[本机顺读约 11.60 秒](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/EXPERIMENT.md#L60-L66) 只包含读取与校验，未算模型与远端传输。**〔推断〕** 长片优先处理整条音轨解码和 WAV 常驻，再评估延长时限。拼图只影响视觉分支，无法解决这些成本。


<a id="reuse"></a>
## 6. 可以直接用什么，哪些应当自己实现〔推断〕

这里的“直接使用”指有相应运行环境时可独立调用上游工具或拿样例做测试。现有扩展不能直接加载 Python 模块，也不应把未经审查的远程脚本放到用户的 BV 页面。

| 项目 | 可独立使用 | 值得局部移植或重写 | 暂不采用 |
| --- | --- | --- | --- |
| whale-listen | [4.4 秒三音和双滑音合成器](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/examples/make_glide_example.py#L33-L50) 与 JSON 作为测试依据。有本地 Python 环境时可对授权 WAV 运行 `whale-see`、`whale-listen`，显式指定临时输出 | 用已有 PCM 做短窗频谱、事件定位和分窗摘要。结果记来源及原片时间 | 默认捆绑 Basic Pitch、整片频谱、全量音符进上下文，或用音符空隙裁声音 |
| film-matinee | 有完整本地授权文件时可独立试用生成 CLI 或 stdio 阅读器，复用 [精读](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tests/test_focus.py) 与 [进度](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/tests/test_mcp_progress.py) 测试场景 | 浏览器 JS 的 [变化阈值与切点](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/frontend/film-matinee-visual-context.js#L495-L561)、[去重与排序](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/frontend/film-matinee-visual-context.js#L853-L953)、[排版](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/examples/frontend/film-matinee-visual-context.js#L1080-L1157) 可提取改写。这些是内部函数，需要适配样本字段、配置、时间单位和许可证 | 搬入整套下载、隐藏播放器、持久缓存和共享聊天注入。拒绝把抓帧失败的黑图当真实画面。保留现有原声与传输校验 |
| Listening Bridge | 在已有部署且允许查词时，可让支持 Streamable HTTP 的客户端单独调用 `get_listening_context`。已有 [手机会话测试](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/tests/test_android_session.py) 和 [歌词边界用例](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/tests/test_mobile_lyrics_context.py) 可作规格参考 | 元数据来源、估计时间和置信度、短期事件队列、换歌等待、控制后回读。按需求移植 LRC 解析 | 默认开启跨网服务、聚合所有应用、固定偏好 Apple Music、自动控制播放。不能拿手机歌词替代另一个设备的声音 |

### 许可与交付条件〔源码〕

三仓根许可证均为 MIT。复制或分发代码或其重要部分时保留适用版权和许可声明，建议随源码和二进制分发包一起保留完整许可。只在调研中引用接口、另写实现和复制原始实现要分开记录。

- [whale-listen LICENSE](https://github.com/migratorywhale/whale-listen/blob/ffc2985fcd8345f5cab14a9b29e04df979700ebc/LICENSE) © 2026 migratorywhale。Basic Pitch 另有 [Apache-2.0 文本](https://github.com/spotify/basic-pitch/blob/9991303bba609a3b93089d13ec80d1d495083596/LICENSE)。若分发模型或依赖，逐项核实权重、依赖和示例数据来源。优先使用可自行合成的测试音。
- [film-matinee LICENSE](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/LICENSE) © 2026 film-matinee contributors。[NOTICE](https://github.com/idleprocesscc/film-matinee/blob/0fc0123f28cb4dcde945bac37dc73cd92df6a9a9/NOTICE) 另列 claude-video 的 Bradley Bonanno MIT 声明和 clove-cinema 来源。移植相关部分时保留适用上游声明。FFmpeg 构建、yt-dlp、识别模型及片源内容的许可分别核对。
- [Listening Bridge LICENSE](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/LICENSE) © 2026 Yoru。OAuth 网关还含 [Waishnav 的 MIT 声明](https://github.com/yoruuuchan/listening-bridge/blob/de011bc8a87505f28dbe541816d9b580420386c4/gateway/VENDOR-NOTICES.md)。第三方歌词的使用、缓存和再展示条件另行确认。Drachensinn 已在 [构建脚本](https://github.com/projectaloysia/drachensinn/blob/1ba83fcf3d6be4e889c1aecc4f7c4476f7032c19/src/build.js#L1-L31) 中为 Mediabunny 复制 MPL-2.0 文本，新增实质代码应同步检查浏览器 ZIP 与 Windows 安装包的声明。

<a id="plan"></a>
## 7. 推荐实施顺序、最小验证和停止条件〔推断〕

排序优先覆盖现有网页与 Work 用户，其次看可验证的原声画收益、改动面及新增依赖。成本为相对工作量。以下均为拟议改动，未写入功能代码。

| 顺序 | 收益 / 成本 / 前置条件 | 最小改动和验收 |
| --- | --- | --- |
| 1 · 原片区间与独立复查 | 高 / 低至中 / 无新依赖 | 在 `extension/timeline.js` 用清单计算左闭右开的片内交集，`eye.js` 增加按原片起止读取与返回顺读处。`bili-source.js` 创建来源代次，WAV、WebM、帧共享。更新 `skills/drachensinn/SKILL.md` 的读取记录。8.5–10 秒取第 1 段 8.5–9 和第 2 段 0–1，不动播放器，换 P 或重载拒绝旧结果 |
| 2 · 短区间源帧精读 | 高 / 中 / 原视频轨仍可读取 | 在 `extension/encode.js` 的 `open` 后复用原轨，按请求创建有界 CanvasSink。`frames.js` 加“源帧”入口，保留现有 WebM 取帧作回退。首版每次 1 秒、最多 30 帧，超过预算返回续读时间。用同一时间窗 WAV。遇到源过期或解码失败明确降级，不能用 15 fps 补帧冒充源帧 |
| 3 · 带时间的选帧概览 | 高 / 中 / 依赖 1，可先在现有 WebM 上验证 | 在 `frames.js` 先对当前段做低清小图与相邻差分，叠加 PCM 瞬态候选，保留首尾、用户指定时刻和最大间隔，再选 4–9 格。每格带实际时间，可进入 2。总字符超限时拆图。若与等量均匀抽样相比没有减少关键遗漏，保留简单方案 |
| 4 · 长片与共同观影 | 高 / 中至高 / 先完成 1，扩大时限另需音频分窗 | `eye.js` 区分播放处、顺读处和复查处。只在用户请求时报告上次以来的增量，批注按媒体、分 P、原片毫秒存放。`timeline.js` 试验只给当前及相邻段生成 WAV 内容，保留全片索引。`bili-source.js` 后续再验证音频按需解复用与精确对齐。未解决整轨 PCM、长距离读取和权限前保持 20 分钟限制 |
| 5 · 实时共听状态 | 已用桌面共享者收益高 / 中 / 仅已授权本机路径 | 复用 `worker.js`、`offscreen.js`、`buffer.js` 的时钟。先在 `src/server.js` 现有返回中区分缓存时间、估计媒体时间和未知状态。若另做只读状态查询，同步扩展 `src/bridge.js`、`src/native.js` 及 Windows 消息协议。只在用户明确要求其他播放器时考虑独立 GSMTC 客户端 |
| 6 · 音乐细读 | 专项中等 / 低至中 / 可直接用 PCM | 先以自带 WAV 验证短时频谱增益，再决定是否加入本地 Worker。分块计算、限制列数、跨 9 秒边界加半窗上下文，最后裁回请求区间。默认不安装音高模型。无语音或音乐任务时不产生额外图片 |
| 7 · 手机协同 | 场景有限 / 高 / Android、网络与设备信任 | 第一版仅接指定设备的只读状态，按设备标识、会话、曲目、序号和有效期丢弃过期消息。断开即显示离线。歌词、控制和真实音频分别授权。没有手机音轨时只报告手机在播放什么 |

### 让宿主记住哪些事实

例如一次普通 BV 请求有 16 段，工具只返回首段 9 秒原声和逐秒 9 张图。页面可以声明“16 段可定位”，工具记录“收到 0–9 秒音频及 0、1、…、8 秒的图像”。模型按实际检查到的内容作答。不能把游标、预取或文件校验当作视觉与声音已读的证明。

建议在**调用端**按本次会话记录媒体身份、来源代次、已返回音频区间并集、采样帧实际原片时间、失败区间和下次顺读位置。页面只声明已经准备的内容。局部精读返回后恢复原位置，失败保留重试点。上一段只携带少量未解决问题、必要的画面引用和跨界对白时间。BV 换 P、同页换源、手动共享跳播或设备切换时停止沿用旧证据。默认不持久化原声、画面和歌词。

### 尚待实测的关键假设

| 假设 | 最小对照与决策条件 |
| --- | --- |
| 按原始 PTS 枚举在浏览器上可用 | 测 20/24/30/60 fps、可变帧率、B 帧、非零首帧、非关键帧起点及跨段。与 FFprobe 的显示时间和实际帧内容比对，检查区间开头已在显示的上一帧。分页不能漏帧或重复，换源立即取消。记录峰值内存、Range 字节、首帧延迟和声画偏移 |
| 动态抽帧改善理解 | 同片、同图像像素预算、同音频区间，对比均匀取帧、选帧拼图和局部源帧。用一闪即逝的小字、暗场、硬切、渐变、无声动作和画外音，分别量漏检、错报、回查次数、宿主实际 token 与延迟。无稳定增益就不默认开启 |
| 宿主能可靠续读 | 在网页、Windows Work、Codex 本地视频工具和纯文本 MCP 分别测同一片段。刻意缺一块、撤回授权、只返回音频或图像、跨会话丢失路径。只认实际收到的通道。宿主不支持推送时以手动询问或显式读取为准 |
| 频谱能提高听辨准确性 | 盲测原声、原声加谱图、原声加音符三组，覆盖合成滑音、对白、清唱、复杂伴奏和环境声。按起点误差、滑音方向、错归声源及额外上下文比较。没有可复现收益时只保留外部实验 |
| 播放状态适合跨设备协作 | 实机测双播放器、跳播、暂停、倍速、网络延时、后台休眠、换曲后旧歌词迟到。记录设备时间、服务器到达时间与模型读取时间。若不能可靠判定同一版本或音源，禁止把另一端的 WAV、歌词和时间拼接为同一事实 |
| 长片运行成本可控 | 先在 20 分钟上限内测首段、乱序回看、全片顺读与退出释放。比较默认双输出、仅 WebM、按需 WAV 的内存、长任务、失败率和首段延迟。保持原页无额外安装、无新外发，确认稳定后再单独评估放宽上限 |

**第一轮建议只交付顺读与精读分离、短窗源帧和相应回归测试。** 这三项首先解决“找到正确时刻、看清原来可能漏掉的画面、仍能回到对应原声”，也给后续评估拼图与音乐辅助提供可比较的基线。
