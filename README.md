<div align="center">

# 🍌 Awesome Nano Banana 3

**谷歌 Nano Banana 3（`gemini-nano-banana-3`）资源精选：官方文档、上手教程、工具与 SDK、提示词库、作品案例与实测文章。**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Model](https://img.shields.io/badge/model-gemini--nano--banana--3-facc15?style=flat-square)](#)
[![Released](https://img.shields.io/badge/released-2026--12--08-3ddc97?style=flat-square)](#)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](#license)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-ff69b4?style=flat-square)](#contributing)

</div>

Nano Banana 3 把“重新生成整张图”改成了**分层编辑工作流**：点选一个对象、只改那一块，背景自动补全；需要时导出原生透明 PNG、分层文件或可编辑 SVG，最高 8K。

这份清单只收**能直接用**的东西，并逐条标注它和 NB3 的关系：

`✅ 原生支持` · `🟡 兼容 / 前代能力` · `⏳ 待核验`

---

## Contents

- [为什么是现在](#为什么是现在)
- [一眼看懂](#一眼看懂)
- [Official](#official)
- [Guides & Tutorials](#guides--tutorials)
- [Tools & SDKs](#tools--sdks)
- [Prompt Libraries](#prompt-libraries)
- [Showcases](#showcases)
- [Articles & Reviews](#articles--reviews)
- [Benchmarks](#benchmarks)
- [Contributing](#contributing)
- [License](#license)

---

## 为什么是现在

- **只改一个对象**：轻点、拖拽、涂鸦或一句描述锁定对象，其余构图、光线、人物保持不变；改海报标题不会破版。
- **真透明，不是棋盘格**：直接输出 4 通道 RGBA PNG，支持玻璃、烟雾等半透明，做贴纸/图标/游戏素材不用再去背。
- **图层与矢量交付**：一张平面图拆成背景、元素、文字；`svg_layering` 返回带活文本和命名分组的 SVG，可在 Figma / Illustrator 继续改。
- **8K 且同价**：原生 1K / 2K，可放大到 4K / 8K；API 价格与 NB 2.1 持平，8K 单张约 $0.340。

## 一眼看懂

`gemini-nano-banana-3` · 2026-12-08 发布 · 原生 1K/2K → 放大 4K/8K · 最多 14 张参考图 · 14 种宽高比 · API 仅付费层 · SynthID + C2PA 强制开启

> 所有图片都会带不可见的 SynthID 水印和 C2PA 来源凭证，无法关闭；正式商用前请告知客户。

---

## Official

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) — 谷歌官方发布公告：对象级编辑、透明背景、图层、SVG、8K 与全球开放范围。 `✅`
- [Nano Banana 3 — Google DeepMind](https://deepmind.google/models/nano-banana/nano-banana-3/) — 模型主页：交互式编辑、矢量图形、创作者 Demo 与大量原始 Prompt。 `✅`
- [Gemini API 图像生成文档](https://ai.google.dev/gemini-api/docs/image-generation) — 请求结构、宽高比/分辨率表、参考图与多轮编辑的官方口径。 `✅`
- [Gemini API 价格页](https://ai.google.dev/gemini-api/docs/pricing) — 按 token 与按张计费；图像模型没有免费层级。 `✅`
- [Google AI Studio](https://aistudio.google.com/) — 不写代码验证 NB3 的透明、图层、SVG 与 8K 参数。 `✅`
- [Google Pics × NB3](https://blog.google/products-and-platforms/products/workspace/nano-banana-google-pics/) — Pics / Docs / Slides / Drive 里的图层编辑、一键去背与对象替换。 `✅`
- [Gemini 新图像体验（官方德文）](https://blog.google/intl/de-de/produkte/suchen-entdecken/nano-banana-3/) — 新图库、模板、`@style` 自定义风格、一次生成 4/10 张图的细节。 `✅`
- [ComfyUI 官方节点说明](https://comfyui-wiki.com/en/news/2026-12-08-nano-banana-3) — 两个合作节点、三套模板，14 张参考图、真 alpha、图层与 8K。 `✅`
- [google-gemini/demolab](https://github.com/google-gemini/demolab) — 官方开源技能库；首日上线 `nano-banana-parallax`：RGBA 图层 → Node.js 资源管线 → Playwright 验收。 `✅` · 5.5k★ · Apache-2.0
- [Vercel AI Gateway](https://vercel.com/changelog/gemini-nano-banana-3-now-available-on-ai-gateway) — 用 `google/gemini-nano-banana-3` 在 JS 应用里直接调用。 `✅`

---

## Guides & Tutorials

- [Nano Banana is back（Google AI 官方工程长文）](https://dev.to/googleai/nano-banana-is-back-with-everything-you-asked-for-and-even-more-3d6l) — 最完整的一手代码：RGBA、图层、SVG、8K、硬遮罩、直接放大与计费。 `✅`
- [Nano Banana 3 in Practice](https://dev.to/codingcatdev/nano-banana-3-in-practice-layer-decomposition-editable-svgs-hard-masks-and-8k-on-the-gemini-2o1k) — 图层拆解、可编辑 SVG、硬遮罩、8K 的可跑示例，附 TS/Python/REST 仓库。 `✅`
- [Prompt structure: four clauses](https://www.nano-banana.live/blog/prompt-structure-precise-ai-image-editing.html) — 主体 → 改动 → 保留 → 护栏的四段式编辑 Prompt，跨代通用。 `🟡`
- [Google Gemini API Quickstart](https://github.com/google-gemini/veo-3-nano-banana-gemini-api-quickstart) — 官方示例仓，当前以 NB2/Pro 为主，换模型 ID 即可跑 NB3。 `🟡` · 339★ · Apache-2.0

---

## Tools & SDKs

> 发布次日，第三方封装质量参差。标 `⏳` 的项目请先确认请求里真的是 `gemini-nano-banana-3`；只改名字不等于支持透明、图层、SVG 等新参数。

- [ComfyUI PR #18295](https://github.com/comfyanonymous/ComfyUI/pull/18295) — 同日合并的 NB3 合作节点：文生图、图片编辑、图层拆解三套模板。 `✅`
- [ffroliva/gflow-cli](https://github.com/ffroliva/gflow-cli) — Google Flow 的 MCP / CLI，从 Claude Code、Cursor、Codex 或终端调 Veo 与 Nano Banana。 `🟡` · 1.8k★ · MIT
- [shinpr/mcp-image](https://github.com/shinpr/mcp-image) — 带提示词优化与质量预设的图像 MCP，仓库已标注 `nano-banana-3`。 `✅` · 199★ · MIT
- [bunnymarcus/nano-banana-3-api](https://github.com/bunnymarcus/nano-banana-3-api) — Python / Node.js / cURL 三套客户端示例，覆盖 NB3、Pro 与 2.1。 `🟡` · 403★ · MIT
- [Anil-matcha/Nano-Banana-3-API](https://github.com/Anil-matcha/Nano-Banana-3-API) — MuAPI 客户端；作者明确标注 NB3 尚未在该平台上线，示例仍走 NB Pro。 `⏳` · 420★ · MIT
- [CloudAI-X/nano-banana-3-best-practices](https://github.com/CloudAI-X/nano-banana-3-best-practices) — Agent Skill：按任务选透明/遮罩/图层/SVG/放大，并列出官方文档里的坑。 `✅`
- [smixs/visual-skills](https://github.com/smixs/visual-skills) — 面向 Agent 的影视导演技能包，含分镜、场面调度与 Nano Banana 提示语法。 `🟡` · 854★ · CC-BY-4.0
- [kingbootoshi/nano-banana-2-skill](https://github.com/kingbootoshi/nano-banana-2-skill) — NB2 时代的绿幕透明 CLI；在 NB3 原生 alpha 不可用时是个回退方案。 `🟡` · 423★

---

## Prompt Libraries

- [PicoTrex/Awesome-Nano-Banana-images](https://github.com/PicoTrex/Awesome-Nano-Banana-images) — NB1/NB Pro 时代最大的创意案例合集之一，适合找构图、光线与风格灵感。 `🟡` · 24.2k★
- [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) — 万条级 NB Pro 提示词库，16 种语言，带预览图，适合检索。 `🟡` · 14.0k★
- [ZeroLu/awesome-nanobanana-pro](https://github.com/ZeroLu/awesome-nanobanana-pro) — 偏“精选”的 NB Pro 清单，结构清楚，适合作为本仓库的前代参照。 `🟡` · 10.4k★
- [glidea/banana-prompt-quicker](https://github.com/glidea/banana-prompt-quicker) — 提示词快速检索与套用工具，覆盖 Nano Banana / Banana Pro / AI Studio。 `🟡` · 2.4k★
- [VigoZhao/AI-Visual-Prompt-Cookbook](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook) — 即插即用的 JSON 风格提示词，覆盖 GPT Image 2 与 Nano Banana Pro。 `🟡` · 965★
- [xianyu110/awesome-nanobananapro-prompts](https://github.com/xianyu110/awesome-nanobananapro-prompts) — 908+ 中文案例，附效果图与在线图库，适合电商与海报场景。 `🟡` · 818★
- [dongyubin/Awesome-AI-Images-Prompts](https://github.com/dongyubin/Awesome-AI-Images-Prompts) — 横跨 GPT Image、Nano Banana、即梦、Seedream 的提示词合集，适合风格对照。 `🟡` · 310★
- [kibovrwa/nano-banana-3-prompts](https://github.com/kibovrwa/nano-banana-3-prompts) — 小而实用的 NB3 提示词模式集，按官方模板改写并解释为什么有效。 `✅`
- [hx23840/Awesome-Nano-Banana-3](https://github.com/hx23840/Awesome-Nano-Banana-3) — 另一份 NB3 清单，11 个案例，附 8K / 透明 PNG 展示与在线 playground。 `✅` · 1★ · MIT

---

## Showcases

- [A Day in Seoul](https://github.com/bzantium/seoul-nano-banana-3) — 87,048×10,880 px 的 8:1 一日首尔手卷，含生成管线、深缩放查看器与十则民间故事彩蛋。 `✅`
- [Unflatten](https://github.com/BoazCohenJ/unflatten) — 一张平面海报拆成 6 层，补全所有遮挡区；可倾斜、拖出气球、拉开图层。 `✅`
- [playbanana3](https://github.com/xikhar/playbanana3) — 把 NB3 的分层、深度、法线、分割图还原成可环绕的 3D 场景。 `✅` · 17★

---

## Articles & Reviews

- [TechCrunch: non-destructive editing with layers](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/) — 把 NB3 放进专业图像编辑市场：分层、非破坏性编辑、50 亿张累计生成。 `✅`
- [Android Authority: features & availability](https://www.androidauthority.com/google-gemini-nano-banana-3-3743990/) — 清楚列出新能力、Gemini 改版、Flow 批处理与各地可用范围。 `✅`
- [IT之家：谷歌发布 Nano Banana 3](http://m.toutiao.com/group/7717066378431201792/) — 中文完整稿，能力、开放范围、水印与订阅门槛一目了然。 `✅`
- [华尔街见闻：谷歌改写 AI 成图创作逻辑](https://news.qq.com/rain/a/20261209A03S6U00) — 竞争重心从“生成质量”转向“编辑精度 + 工作流整合”。 `✅`
- [GDE: What Changed? What's New?](https://dev.to/gde/nano-banana-3-what-changed-whats-new-1le8) — 用海报文字、图层与多轮编辑做对照，指出“精确”到底提升在哪。 `✅`
- [Google 开源 Nano Banana Parallax 技能](https://aicrier.com/post/0k0ervwhom75kn82xavf) — 拆解官方 day-1 技能：原生 alpha、Node.js 资源管线与 WCAG 对比度验收。 `✅`

---

## Benchmarks

- [xSAVIKx/nano-banana-benchmark](https://github.com/xSAVIKx/nano-banana-benchmark) — 11 个 Prompt、65 次调用，对比 NB1 / Pro / 2 / Lite / 2.1 / 3 的延迟、成本与通过率。 `✅`
- [Benchmarking Google Nano Banana models](https://serhiichuk.dev/blog/benchmarking-google-nano-banana-image-models/) — 配套评测文章与可交互的 before/after 查看器。 `✅`

---

## Contributing

欢迎补充 NB3 的教程、工具、作品与实测数据。提交前请确认：

1. **标明与 NB3 的关系**：`✅` 原生 / `🟡` 兼容 / `⏳` 待核验，不接受“挂名 NB3”。
2. **给出可复现证据**：代码、请求示例或 Demo，不接受纯营销页。
3. **标注核验日期与许可证**；死链、付费墙、纯引流站直接拒。
4. **一条 PR 只加一个资源**，并在描述里写清“为什么它值得被放进这份清单”。

格式：

```markdown
- [名称](链接) — 一句话说明它是什么、为什么值得看。 `✅` · 星标 · 许可证
```

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本清单采用 **CC0-1.0**，可自由复制、修改与商用。引用文章、图片与商标版权归原作者；“Nano Banana”“Gemini”为 Google 商标，本项目为独立社区清单，与 Google 无隶属或背书关系。

<div align="center">

**[⬆ 回到顶部](#contents)**

</div>
