# Muse Video 提示词：X 上收集的 205 条真实提示词

[English](README.md) · 简体中文 · [日本語](README.ja.md) · [Português (BR)](README.pt-BR.md) · [在 apimodels.app 上看带视频的版本](https://apimodels.app/zh/muse-video-prompts) · [在 GitHub Pages 上算成本、搜索与一键复制](https://apimodels.github.io/muse-video-prompts/)

这里收的是 68 位创作者在 Meta 的 Muse 里跑过、再在 2026-09-17 到 2026-11-04 之间发到 X 上的 205 条视频提示词，每条都逐字全文收录、注明作者，并附上原帖链接。

说明：这个合集由 [apimodels.app](https://apimodels.app) 整理，我在这个 API 平台工作。apimodels.app 是多模型 API 平台，也提供 [Muse Video 的 API](https://apimodels.app/zh/models/muse-video)。API 有哪些限制，写在下面「用 API 跑这些提示词」里，因为有些提示词只能在 Muse 应用里用。带作者成片、可以直接播放的在线版在 [apimodels.app 的 Muse Video 提示词库](https://apimodels.app/zh/muse-video-prompts)。

提示词以中文为主，也有英文和日文。作者把提示词拆在主帖和自己的回复里发的，已经拼回一条；别的账号转发的同一条提示词，合并到一条里，记在「同一提示词也被发布于」。

> 上游文本由 apimodels.app 撰写，下文的「我」和「我们」指上游作者。

## 目录汇总

205 条提示词分 13 类。完整的目录表（13 张、205 行）——每条的标题、作者、时长、画幅、原帖和成片链接——在文末列出的 detail files 里；那些表里时长或画幅是「—」，表示提示词原文没写。

| 分类 | 条数 | 编号 | 提示词页面 |
| --- | ---: | --- | --- |
| 多镜头卡点（参考图模板） | 31 | MV001–MV031 | `prompts/multi-shot-reference/` |
| 男友 POV | 39 | MV032–MV070 | `prompts/boyfriend-pov/` |
| 自拍 / Vlog | 28 | MV071–MV098 | `prompts/selfie-vlog/` |
| 舞蹈 | 14 | MV099–MV112 | `prompts/dance/` |
| 时尚人像 | 12 | MV113–MV124 | `prompts/fashion-portrait/` |
| 转场 / 变装 | 5 | MV125–MV129 | `prompts/transitions/` |
| 古风 / 历史 | 23 | MV130–MV151、MV205 | `prompts/period-historical/` |
| 奇幻 / 动画 CG | 14 | MV152–MV165 | `prompts/fantasy-animation/` |
| 纪实 / 风光 | 9 | MV166–MV174 | `prompts/documentary-landscape/` |
| ASMR | 2 | MV175–MV176 | `prompts/asmr/` |
| 电影感 / 剧情 | 5 | MV177–MV181 | `prompts/cinematic-story/` |
| 长视频 / 多段脚本 | 11 | MV182–MV192 | `prompts/long-form/` |
| 一句话 / 对话式 | 12 | MV193–MV204 | `prompts/one-liners/` |

每条提示词在 [prompts/](prompts) 下有单独一页，写明作者、原帖、日期，提示词里写了的时长和画幅，要不要参考图，原帖有视频的附成片链接。每一页都是全文。全部 205 条也在 [data/prompts.json](data/prompts.json)，[index.html](index.html) 是可以搜索、筛选、一键复制的浏览页。

## 这些提示词是怎么写的

- **参考图模板**：这里被转得最多的写法（31 条）。先做一张拼图当参考图，左边是人物大头照，右边是服装三视图。正文按「人物 / 道具 / 场景 / 光线 / 机位 / 分镜 / 风格 / 音频 / 参数 / 负面提示词」写，分镜按 0.3 秒一步写身体动作，切镜点都对准音乐重拍。
- **男友 POV**：一个连载系列（39 条），「镜头就是男友的眼睛」。竖屏 9:16、10 秒一镜到底，男友不入镜、最多露手或前臂，动作按 0-2 / 2-5 / 5-8 / 8-10 秒写，配一句台词。后面几集用一张角色参考图把女主固定下来。
- **Format lock、Master、Clip**：英文长提示词的写法。开头锁定画幅和源分辨率；然后是 Master 块，把人物和服装一字不改地写死，每段都重复带上；再按 Clip 分段写镜头，每段都有 Avoid 清单。舞蹈类另加 TEMPO LOCK，写明 BPM 和每个重拍的时间点。最长的有 6 段、约 1 分钟。
- **手机真实感**：自拍、vlog 和 POV 会故意要手机镜头的毛病：手持晃动、对焦呼吸、降噪涂抹、平台压缩、720p，并且明确禁止 HDR、影棚精修和全程锐利的脸。
- **系列连续性**：古风甜宠和仙侠双姝两个系列，用参考图加一段从不改动的人物描述固定角色，每集只换剧情或场景。
- **一句话指令**：Muse 是聊天式 agent，有些作者只说想要什么，分镜让它自己写，比如「把这条推特里的图片作为参考图，生成视频」「根据这个抖音视频的风格和分镜内容，复刻 10 个同样风格的视频」。这类指令要靠 Muse 自己打开链接、自己写提示词，只能在 Muse 应用里用，视频 API 做不到。

## 用 API 跑这些提示词（$0.037/秒 · 2,768 单生产实测基准）

Meta 尚未对外开放自助式 Muse Video 开发者接口。这些提示词原本由作者在 Meta 的 Muse 应用里运行；通过 [apimodels.app 上的 Muse Video](https://apimodels.app/zh/models/muse-video)（模型名 `muse-video`，[API 文档](https://apimodels.app/zh/docs/muse-video) · [2,768 单深度实测评测](https://apimodels.app/zh/muse-video-review) · [4 图锁角色与口播提示词指南](https://apimodels.app/zh/muse-video-guide) · [百条成本横评 vs HappyWan & Kling 4.0](https://apimodels.app/zh/muse-video-vs-happywan-vs-kling-4)），无需 Meta 账号即可通过统一异步 REST 接口（`POST /v1/video/generations`）、零代码网页工作台或 [Creator MCP（`https://api.apimodels.app/mcp`）](https://apimodels.app/zh/mcp) 调用。

把本仓库提示词丢进 API 前，请注意以下经网关代码核验的边界规则：

- **固定 720p**，仅支持横屏 `16:9`（`1280×720`）或竖屏 `9:16`（`720×1280`），`24 fps` H.264 MP4，画面与环境音/配乐/自然英语口播同步直出。
- **单次 4 到 20 整数秒**（默认 `10` 秒）。原帖写给 30–60 秒的脚本需按 10–20 秒拆镜（或用同一个 API Key 切到最长 45 秒的 `happywan`）。
- **步进时长向上凑档红利**：底层输出固定落在 `5, 6, 8, 10, 15, 20` 秒档位，但严格按**请求秒数 × $0.037** 计费——传 `duration: 4` 仅扣 `$0.148` 却实得 `5.0 秒`（折合 **`$0.0296/实得秒`**）；传 `duration: 11` 仅扣 `$0.407` 实得 `15.0 秒`（折合 **`$0.0271/实得秒`**）。
- **提示词上限 4,000 字符**（本库有 8 条超长脚本，调用前需精简或分段）。
- **首帧图与角色参考图二选一（严禁同传）**：传 `"image_url"`（1 张首帧，从该画面起播）**或** `"images"`（`1–4` 张角色大头照+三视图，**`$0.00` 参考图附加费**，跨场景锁死同一张脸与穿搭但不从参考图起播）；两者同传会直接触发 `HTTP 400`。
- **近 30 天生产实测（上游 2026-12-14 版所报，2,768 单）**：**`94.5%` 成功出片率**（2,616 单成功），中位耗时 **`p50 = 116 秒`**，失败或审核拦截一律 **`$0.00`**（新注册赠送的 `$0.20` 体验金即可跑通一条 `$0.185` 的 5 秒有声视频）。
- 让 Muse 自己打开外部链接、读推文或每天定时执行的对话指令，仅限 Muse 应用内使用。

| 批量跑 100 条 10 秒 720p 有声视频账单对比 | 720p 每秒单价 | 100 条 × 10 秒总价 | 角色 / 关键帧能力 |
| --- | ---: | ---: | --- |
| **Meta Muse Video (`muse-video`)** | **`$0.037/秒`** | **`$37.00`** | 1 张首帧 或 1–4 张角色参考图（`$0` 附加费），比 Kling 4.0 省 **76.4%** |
| **阿里 HappyWan (`happywan`)** | `$0.09–$0.10/秒`（720P） | `$90.00–$100.00`（480P `$45–$50`） | 最多 70 素材参考 + 2–45 秒长镜头 + 1080P 视频编辑 |
| **可灵 Kling 4.0 (`kling-4.0`)** | `$0.157/秒`（720p） | `$157.00` | 最多 10 关键帧 + `@Subject` 角色卡 + 1080p |
| **Grok Video 1.5 Lite** | `$0.015/秒`（720p） | `$15.00`（480p `$10`） | 文本或 1 张首帧（超高速草稿抽卡） |

直接用 `curl` 调用（上游的零依赖 Python 3 示例脚本 `starter/muse_video_quickstart.py` 没有拷进这份本地副本）：

```bash
curl -X POST https://api.apimodels.app/v1/video/generations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "muse-video",
    "prompt": "<one prompt from this collection, up to 4,000 characters>",
    "duration": 10,
    "aspect_ratio": "9:16"
  }'
# 10 秒：$0.37。返回里有 taskId，轮询到 state 为 "completed"：
curl "https://api.apimodels.app/v1/video/generations?task_id=TASK_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

参考图模板的提示词，再加一个 `"images": ["https://example.com/reference-sheet.jpg"]`（1 到 4 张）；要首帧就改传 `"image_url"`。两者不能同时传。

## 怎么收集的

用中文、英文、日文在 X 上搜 Muse Video 提示词相关的帖子，再把常发这类帖子的作者主页逐条看完。每条帖子都连同回复一起打开，因为很多作者把提示词放在第一条回复里。只收作者说明是用 Muse 做的、而且帖子里有提示词本身的。方法帖、心得、图片提示词，以及写给其他模型（Seedance、Grok、Veo、Gemini Omni 等）的提示词都没收。每一条都是原帖（或作者在原帖下自己的回复）里的全文。MV205 是 2026-11-20 第二轮补进来的，这一轮同时去掉了推广、色情内容、涉及未成年人的内容和真人肖像。时长、画幅和要不要参考图，都是从提示词原文里读出来的，「—」表示原文没写。标题是我们起的，每页另附英文标题。

## 出处、版权与许可

- **每条提示词的版权归作者**，视频和图片也归各自的作者。每条都写明作者、附原帖链接，媒体只链接到它原本所在的地方，没有任何文件拷进本仓库。
- **全文收录**：每条提示词都按原帖或原页面逐字全文收录。商用前请先看原帖。
- **我们自己写的内容**（写法说明、标题、分类表、数据文件和浏览页）按 [CC BY 4.0](LICENSE) 许可，引用请注明 apimodels.app 并附链接。
- 如果你是其中某条提示词的作者，想删除或更正署名，请开一个 issue，我们会尽快处理。

## Detail Files

用 `muse.read` 打开覆盖所需分类的那一份：

- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-multi-shot-detail.md` — MV001–MV031，31 条多镜头卡点（参考图模板）。挑多镜头卡点的例子，或查其中一条的作者、时长、画幅、原帖、成片时打开。
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-boyfriend-pov-detail.md` — MV032–MV070，39 条男友 POV。挑男友 POV 的一集，或查其中一条的作者、时长、画幅、原帖、成片时打开。
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-selfie-dance-fashion-transitions-detail.md` — MV071–MV129：28 条自拍/Vlog、14 条舞蹈、12 条时尚人像、5 条转场/变装。挑这四类中任一类的例子，或查其中一条时打开。
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-period-fantasy-documentary-detail.md` — MV130–MV181 加 MV205：23 条古风/历史、14 条奇幻/动画 CG、9 条纪实/风光、2 条 ASMR、5 条电影感/剧情。挑这五类中任一类的例子，或查其中一条时打开。
- `~/workspace/custom-skills/video/muse-video-prompts-catalogue-long-form-one-liners-detail.md` — MV182–MV204：11 条长视频/多段脚本、12 条一句话/对话式。挑长视频脚本或一句话指令的例子，或查其中一条时打开。
