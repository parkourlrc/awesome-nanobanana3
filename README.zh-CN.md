# Awesome Nano Banana 3

[English](README.md) | **简体中文**

Nano Banana 3 相关资源合集，收录官方文档、教程、开发工具、提示词库、案例与评测。

Nano Banana 3 是 Google DeepMind 于 2026 年 12 月 8 日发布的图像模型，API 模型名为 `gemini-nano-banana-3`。这一代的主要变化是支持对象级局部编辑、原生透明背景、图层拆分、可编辑 SVG 和 8K 放大。

收录标准是链接可访问、内容可复现。与 NB3 没有直接关系、但仍有参考价值的 NB2 / NB Pro 资源会标注说明。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#许可证)

## 目录

- [推广](#推广)
- [模型信息](#模型信息)
- [主要能力](#主要能力)
- [官方资源](#官方资源)
- [教程与文档](#教程与文档)
- [工具与 SDK](#工具与-sdk)
- [提示词库](#提示词库)
- [案例与作品](#案例与作品)
- [文章与评测](#文章与评测)
- [基准测试](#基准测试)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 推广

> 本段为推广内容，不影响清单的收录标准。

[bestapi.fugue.pro](https://bestapi.fugue.pro) 是一个 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

第三方服务，使用前请自行确认可用性、密钥处理方式和计费规则。

## 模型信息

| 项目 | 信息 |
| --- | --- |
| 模型 ID | `gemini-nano-banana-3` |
| 发布 | 2026-12-08，Google DeepMind |
| 分辨率 | 原生 1K / 2K，可放大至 4K / 8K |
| 参考图 | 最多 14 张 |
| 宽高比 | 14 种，包含 1:4、4:1、1:8、8:1 |
| 价格 | 1K 约 $0.034，2K 约 $0.050，4K 约 $0.113，8K 约 $0.340；Batch 五折 |
| 可用性 | Gemini API 付费层；Gemini App、Google Pics、Flow、AI Studio 等产品陆续开放 |
| 水印 | SynthID 与 C2PA，无法关闭 |

## 主要能力

- **对象级编辑**：通过点选、拖拽、涂鸦或文字描述指定区域，只修改该区域，其他部分保持不变。
- **透明背景**：输出 RGBA PNG，alpha 范围为 0–255，支持半透明。
- **图层与矢量**：可将平面图拆分为多个图层，也可通过 `svg_layering` 输出带文本和分组的 SVG。
- **多轮编辑**：使用 `previous_interaction_id` 在上一轮结果上继续修改，保持构图和风格一致。
- **放大**：使用 `task="upscale"` 将 2K 图像放大至 4K 或 8K，放大时不能同时传文字提示词和宽高比。

## 官方资源

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)：发布公告，介绍新能力、可用产品和开放时间。
- [Nano Banana 3 — Google DeepMind](https://deepmind.google/models/nano-banana/nano-banana-3/)：模型介绍、交互示例和创作者作品。
- [Gemini API 图像生成文档](https://ai.google.dev/gemini-api/docs/image-generation)：请求格式、宽高比、分辨率、参考图和多轮编辑参数。
- [Gemini API 价格页](https://ai.google.dev/gemini-api/docs/pricing)：按 token 和按张计费，包含 Batch 折扣。
- [Google AI Studio](https://aistudio.google.com/)：在浏览器中测试模型和参数，不需要写代码。
- [Google Pics × Nano Banana 3](https://blog.google/products-and-platforms/products/workspace/nano-banana-google-pics/)：Pics、Docs、Slides 和 Drive 中的图层编辑与去背功能。
- [Gemini 新图像体验（官方德文博客）](https://blog.google/intl/de-de/produkte/suchen-entdecken/nano-banana-3/)：Gemini 应用中的新图库、模板、自定义风格和批量生成。
- [ComfyUI 节点说明](https://comfyui-wiki.com/en/news/2026-12-08-nano-banana-3)：ComfyUI 合作节点和三个工作流模板的使用方法。
- [google-gemini/demolab](https://github.com/google-gemini/demolab)：官方示例仓库，包含 `nano-banana-parallax` 技能和资源管线。
- [Vercel AI Gateway](https://vercel.com/changelog/gemini-nano-banana-3-now-available-on-ai-gateway)：通过 AI Gateway 调用该模型。

## 教程与文档

- [Nano Banana is back（Google AI 官方文章）](https://dev.to/googleai/nano-banana-is-back-with-everything-you-asked-for-and-even-more-3d6l)：透明背景、图层、SVG、8K、遮罩和直接放大的代码示例。
- [Nano Banana 3 in Practice](https://dev.to/codingcatdev/nano-banana-3-in-practice-layer-decomposition-editable-svgs-hard-masks-and-8k-on-the-gemini-2o1k)：图层拆分、可编辑 SVG、硬遮罩和 8K 的完整示例，附带代码仓库。
- [Precise AI image editing prompt structure](https://www.nano-banana.live/blog/prompt-structure-precise-ai-image-editing.html)：编辑类提示词的四段式写法：主体、改动、保留、限制。
- [Gemini API Quickstart](https://github.com/google-gemini/veo-3-nano-banana-gemini-api-quickstart)：官方 Gemini API 示例。目前主要使用 NB2 和 NB Pro，替换模型 ID 后可用于 NB3。

## 工具与 SDK

以下项目多在发布后几天内跟进，调用前请确认请求中的模型 ID 和参数。

- [ComfyUI PR #18295](https://github.com/comfyanonymous/ComfyUI/pull/18295)：NB3 节点和三个工作流模板，已合并到 ComfyUI 主仓库。
- [ffroliva/gflow-cli](https://github.com/ffroliva/gflow-cli)：Google Flow 的命令行和 MCP 工具，支持 Veo 与 Nano Banana 系列。
- [shinpr/mcp-image](https://github.com/shinpr/mcp-image)：图像生成 MCP 服务，已加入 `nano-banana-3`。
- [bunnymarcus/nano-banana-3-api](https://github.com/bunnymarcus/nano-banana-3-api)：Python、Node.js 和 cURL 调用示例。
- [Anil-matcha/Nano-Banana-3-API](https://github.com/Anil-matcha/Nano-Banana-3-API)：MuAPI 客户端。作者说明 NB3 尚未在 MuAPI 上线，示例仍使用 NB Pro。
- [CloudAI-X/nano-banana-3-best-practices](https://github.com/CloudAI-X/nano-banana-3-best-practices)：Agent Skill，说明不同任务该用哪些参数。
- [smixs/visual-skills](https://github.com/smixs/visual-skills)：面向 Agent 的分镜和视觉提示技能包。
- [kingbootoshi/nano-banana-2-skill](https://github.com/kingbootoshi/nano-banana-2-skill)：NB2 的绿幕透明处理 CLI。NB3 原生透明不可用时可以作为替代方案。

## 提示词库

- [PicoTrex/Awesome-Nano-Banana-images](https://github.com/PicoTrex/Awesome-Nano-Banana-images)：NB1 和 NB Pro 的案例合集，按主题分类。
- [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)：NB Pro 提示词库，支持多语言检索。
- [ZeroLu/awesome-nanobanana-pro](https://github.com/ZeroLu/awesome-nanobanana-pro)：NB Pro 精选清单。
- [glidea/banana-prompt-quicker](https://github.com/glidea/banana-prompt-quicker)：提示词检索和套用工具，覆盖 Nano Banana 与 Banana Pro。
- [VigoZhao/AI-Visual-Prompt-Cookbook](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook)：JSON 格式的视觉提示词合集。
- [xianyu110/awesome-nanobananapro-prompts](https://github.com/xianyu110/awesome-nanobananapro-prompts)：中文 NB Pro 案例，附带效果图。
- [dongyubin/Awesome-AI-Images-Prompts](https://github.com/dongyubin/Awesome-AI-Images-Prompts)：多个图像模型的提示词合集，可用于对照。
- [kibovrwa/nano-banana-3-prompts](https://github.com/kibovrwa/nano-banana-3-prompts)：NB3 提示词模板和写法说明。
- [hx23840/Awesome-Nano-Banana-3](https://github.com/hx23840/Awesome-Nano-Banana-3)：NB3 案例和在线 playground。

## 案例与作品

- [A Day in Seoul](https://github.com/bzantium/seoul-nano-banana-3)：8:1 比例的 8K 首尔长图，仓库包含生成流程和查看器。
- [Unflatten](https://github.com/BoazCohenJ/unflatten)：把一张海报拆成 6 层，并补全被遮挡的部分。
- [playbanana3](https://github.com/xikhar/playbanana3)：用分层、深度和分割图搭建 3D 场景。

## 文章与评测

- [TechCrunch：Google's new image model brings non-destructive editing](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/)：介绍分层编辑和产品定位。
- [Android Authority：Nano Banana 3 features and availability](https://www.androidauthority.com/google-gemini-nano-banana-3-3743990/)：功能、订阅和地区可用性。
- [IT之家：谷歌发布 Nano Banana 3](http://m.toutiao.com/group/7717066378431201792/)：中文发布报道，包含开放范围和订阅门槛。
- [华尔街见闻：谷歌改写 AI 成图创作逻辑](https://news.qq.com/rain/a/20261209A03S6U00)：从产品竞争角度分析这次更新。
- [GDE：Nano Banana 3, what changed](https://dev.to/gde/nano-banana-3-what-changed-whats-new-1le8)：对比 NB3 与前代在文字、图层和多轮编辑上的差异。
- [Google 开源 Nano Banana Parallax 技能](https://aicrier.com/post/0k0ervwhom75kn82xavf)：介绍官方 parallax 技能和资源管线。

## 基准测试

- [xSAVIKx/nano-banana-benchmark](https://github.com/xSAVIKx/nano-banana-benchmark)：11 个提示词、6 个模型的延迟、成本和通过率对比。
- [Benchmarking Google Nano Banana models](https://serhiichuk.dev/blog/benchmarking-google-nano-banana-image-models/)：NB 系列基准测试文章和对比查看器。

## 参与贡献

欢迎提交 PR。请确认链接可访问，并在说明中写清资源与 NB3 的关系。只涉及 NB2 或 NB Pro 的项目也可以收录，但需要在描述中注明。失效链接会定期清理。

## 许可证

本清单采用 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/)。引用文章、图片和商标的版权归原作者所有。“Nano Banana”和“Gemini”是 Google 的商标，本项目为社区维护，与 Google 无隶属关系。
