# Awesome Nano Banana 3

**English** | [简体中文](README.zh-CN.md)

A curated list of resources for Nano Banana 3: official documentation, guides, tools, prompt libraries, examples, and reviews.

Nano Banana 3 is an image model released by Google DeepMind on December 8, 2026. Its API model ID is `gemini-nano-banana-3`. This release adds object-level editing, native transparency, layer decomposition, editable SVG output, and 8K upscaling.

Inclusion criteria: links must work and content should be reproducible. Resources built for NB2 or NB Pro are included when they are still useful, with a note in the description.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#license)

## Contents

- [Promotion](#promotion)
- [Model details](#model-details)
- [Capabilities](#capabilities)
- [Official resources](#official-resources)
- [Guides and tutorials](#guides-and-tutorials)
- [Tools and SDKs](#tools-and-sdks)
- [Prompt libraries](#prompt-libraries)
- [Examples](#examples)
- [Articles and reviews](#articles-and-reviews)
- [Benchmarks](#benchmarks)
- [Contributing](#contributing)
- [License](#license)

## Promotion

> Promotional content. It does not affect the list's inclusion criteria.

[bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

Third-party service: check availability, key handling, and billing terms before use.

## Model details

| Item | Details |
| --- | --- |
| Model ID | `gemini-nano-banana-3` |
| Release | December 8, 2026, Google DeepMind |
| Resolution | Native 1K / 2K, upscalable to 4K / 8K |
| Reference images | Up to 14 |
| Aspect ratios | 14, including 1:4, 4:1, 1:8, and 8:1 |
| Pricing | About $0.034 at 1K, $0.050 at 2K, $0.113 at 4K, and $0.340 at 8K; Batch is 50% off |
| Availability | Paid Gemini API tier; rolling out in Gemini App, Google Pics, Flow, AI Studio, and other products |
| Watermark | SynthID and C2PA, cannot be disabled |

## Capabilities

- **Object-level editing**: Select an area by tap, drag, scribble, or text prompt. Only that area changes; the rest of the image stays the same.
- **Transparency**: RGBA PNG output with alpha from 0 to 255, including semi-transparent pixels.
- **Layers and vectors**: Decompose a flat image into layers, or export an SVG with live text and named groups via `svg_layering`.
- **Multi-turn editing**: Continue from a previous result with `previous_interaction_id` while keeping composition and style consistent.
- **Upscaling**: Use `task="upscale"` to upscale a 2K image to 4K or 8K. Text prompts and aspect ratios cannot be passed in the same request.

## Official resources

- [Introducing Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/): announcement covering new capabilities, available products, and rollout timing.
- [Nano Banana 3 — Google DeepMind](https://deepmind.google/models/nano-banana/nano-banana-3/): model overview, interactive examples, and creator work.
- [Gemini API image generation docs](https://ai.google.dev/gemini-api/docs/image-generation): request format, aspect ratios, resolutions, reference images, and multi-turn editing parameters.
- [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing): token and per-image pricing, including Batch discounts.
- [Google AI Studio](https://aistudio.google.com/): test the model and parameters in the browser without writing code.
- [Google Pics × Nano Banana 3](https://blog.google/products-and-platforms/products/workspace/nano-banana-google-pics/): layer editing and background removal in Pics, Docs, Slides, and Drive.
- [New image experience in Gemini (official German blog)](https://blog.google/intl/de-de/produkte/suchen-entdecken/nano-banana-3/): new gallery, templates, custom styles, and batch generation in the Gemini app.
- [ComfyUI node guide](https://comfyui-wiki.com/en/news/2026-12-08-nano-banana-3): setup for the ComfyUI partner nodes and three workflow templates.
- [google-gemini/demolab](https://github.com/google-gemini/demolab): official examples, including the `nano-banana-parallax` skill and asset pipeline.
- [Vercel AI Gateway](https://vercel.com/changelog/gemini-nano-banana-3-now-available-on-ai-gateway): call the model through AI Gateway.

## Guides and tutorials

- [Nano Banana is back (Google AI)](https://dev.to/googleai/nano-banana-is-back-with-everything-you-asked-for-and-even-more-3d6l): code samples for transparency, layers, SVG, 8K, masks, and direct upscaling.
- [Nano Banana 3 in Practice](https://dev.to/codingcatdev/nano-banana-3-in-practice-layer-decomposition-editable-svgs-hard-masks-and-8k-on-the-gemini-2o1k): layer decomposition, editable SVG, hard masks, and 8K, with a companion code repository.
- [Precise AI image editing prompt structure](https://www.nano-banana.live/blog/prompt-structure-precise-ai-image-editing.html): a four-part editing prompt: subject, change, preserve, constraints.
- [Gemini API Quickstart](https://github.com/google-gemini/veo-3-nano-banana-gemini-api-quickstart): official Gemini API examples. Most still use NB2 and NB Pro; swap the model ID to try NB3.

## Tools and SDKs

Most of these projects shipped within days of launch. Check that the request actually uses the model ID and parameters you need.

- [ComfyUI PR #18295](https://github.com/comfyanonymous/ComfyUI/pull/18295): NB3 nodes and three workflow templates, merged into the ComfyUI repository.
- [ffroliva/gflow-cli](https://github.com/ffroliva/gflow-cli): command-line and MCP tool for Google Flow, supporting Veo and the Nano Banana series.
- [shinpr/mcp-image](https://github.com/shinpr/mcp-image): image-generation MCP server with `nano-banana-3` support.
- [bunnymarcus/nano-banana-3-api](https://github.com/bunnymarcus/nano-banana-3-api): Python, Node.js, and cURL examples.
- [Anil-matcha/Nano-Banana-3-API](https://github.com/Anil-matcha/Nano-Banana-3-API): MuAPI client. The author notes that NB3 is not yet available on MuAPI; examples still use NB Pro.
- [CloudAI-X/nano-banana-3-best-practices](https://github.com/CloudAI-X/nano-banana-3-best-practices): Agent Skill covering which parameters to use for different tasks.
- [smixs/visual-skills](https://github.com/smixs/visual-skills): storyboard and visual-prompt skill pack for agents.
- [kingbootoshi/nano-banana-2-skill](https://github.com/kingbootoshi/nano-banana-2-skill): green-screen transparency CLI for NB2, useful as a fallback when native transparency in NB3 is unavailable.

## Prompt libraries

- [PicoTrex/Awesome-Nano-Banana-images](https://github.com/PicoTrex/Awesome-Nano-Banana-images): NB1 and NB Pro examples, organized by theme.
- [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts): NB Pro prompt library with multilingual search.
- [ZeroLu/awesome-nanobanana-pro](https://github.com/ZeroLu/awesome-nanobanana-pro): curated NB Pro list.
- [glidea/banana-prompt-quicker](https://github.com/glidea/banana-prompt-quicker): prompt search and application tool covering Nano Banana and Banana Pro.
- [VigoZhao/AI-Visual-Prompt-Cookbook](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook): visual prompts in JSON format.
- [xianyu110/awesome-nanobananapro-prompts](https://github.com/xianyu110/awesome-nanobananapro-prompts): Chinese NB Pro examples with output images.
- [dongyubin/Awesome-AI-Images-Prompts](https://github.com/dongyubin/Awesome-AI-Images-Prompts): prompts for several image models, useful for comparison.
- [kibovrwa/nano-banana-3-prompts](https://github.com/kibovrwa/nano-banana-3-prompts): NB3 prompt templates and notes on why they work.
- [hx23840/Awesome-Nano-Banana-3](https://github.com/hx23840/Awesome-Nano-Banana-3): NB3 examples and an online playground.

## Examples

- [A Day in Seoul](https://github.com/bzantium/seoul-nano-banana-3): an 8:1, 8K panorama of Seoul, with the generation pipeline and a deep-zoom viewer.
- [Unflatten](https://github.com/BoazCohenJ/unflatten): splits a flat poster into six layers and fills in occluded areas.
- [playbanana3](https://github.com/xikhar/playbanana3): builds a 3D scene from layer, depth, and segmentation maps.

## Articles and reviews

- [TechCrunch: Google's new image model brings non-destructive editing](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/): covers layer-based editing and the product positioning.
- [Android Authority: Nano Banana 3 features and availability](https://www.androidauthority.com/google-gemini-nano-banana-3-3743990/): features, subscription requirements, and regional availability.
- [IT之家: Google releases Nano Banana 3](http://m.toutiao.com/group/7717066378431201792/): Chinese launch report with rollout scope and subscription limits.
- [华尔街见闻: Google rewrites the logic of AI image creation](https://news.qq.com/rain/a/20261209A03S6U00): analyzes the release from a product-competition angle.
- [GDE: Nano Banana 3, what changed](https://dev.to/gde/nano-banana-3-what-changed-whats-new-1le8): compares NB3 with earlier models on text, layers, and multi-turn editing.
- [Google open-sources the Nano Banana Parallax skill](https://aicrier.com/post/0k0ervwhom75kn82xavf): introduces the official parallax skill and asset pipeline.

## Benchmarks

- [xSAVIKx/nano-banana-benchmark](https://github.com/xSAVIKx/nano-banana-benchmark): latency, cost, and pass-rate comparison across 11 prompts and six models.
- [Benchmarking Google Nano Banana models](https://serhiichuk.dev/blog/benchmarking-google-nano-banana-image-models/): benchmark write-up and a side-by-side viewer.

## Contributing

Pull requests are welcome. Make sure the link works and state how the resource relates to NB3. Resources for NB2 or NB Pro are allowed if the description says so. Dead links are removed periodically.

## License

This list is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Copyrights for quoted articles, images, and trademarks remain with their owners. “Nano Banana” and “Gemini” are trademarks of Google. This list is community-maintained and not affiliated with Google.
