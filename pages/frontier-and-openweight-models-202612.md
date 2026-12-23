---
title: Frontier and openweight models 202612
slug: frontier-and-openweight-models-202612
author: ''
created: '2026-12-18T11:46:30Z'
updated: '2026-12-23T10:00:25Z'
tags: []
summary: ''
status: draft
---
# 1. Proprietary frontier models

These are primarily accessed through hosted services or APIs rather than downloaded for self-hosting.

Models are ordered approximately by capability within each provider.

| Provider | Model | Tier | Estimated scale |
|---|---|---|---|
| **OpenAI** | GPT-6.3 Astra | Flagship | XL |
| | GPT-6.2 Sol | High-performance | Large |
| | GPT-6.1 Terra | Balanced | Medium |
| | GPT-6 Luna | Efficient | Small |
| **Anthropic** | Claude Fable / Mythos 5.2 | Frontier+ | XL |
| | Claude Opus 5.5 | Flagship | XL |
| | Claude Sonnet 5.5 | Balanced | Large |
| | Claude Haiku 5.5 | Efficient | Small |
| **Google** | Gemini 4 Argon | Frontier+ | XL |
| | Gemini 4 Carbon | Flagship | XL |
| | Gemini 4 Neon | High-performance | Large |
| | Gemini 4 Hydrogen | Balanced | Medium |
| | Gemini 3.5 Flash-Lite | Efficient | Small |
| **xAI** | Grok 4.7 | Flagship | XL |
| | Grok 4.3 | General-purpose | Large |
| **Meta** | Muse Spark Contemplating | Advanced reasoning | XL* |
| | Muse Spark 1.1 | Flagship | Large* |
| **Microsoft** | MAI Code 2 | Frontier coding | Large |
| | MAI Code 2 Flash | Efficient coding | Small |
| **Alibaba** | Qwen4-Max | Flagship | XL |
| | Qwen3.7-Plus | Balanced | Large |
| | Qwen3.8-Flash | Efficient | Small |
| **Cohere** | Command A+ | Enterprise flagship | Large |
| | Command A | Enterprise | Medium |
| | Command R7B | Efficient | Small |

Sources: OpenAI, Anthropic, Google, Microsoft, Alibaba, xAI and Cohere official model documentation.

* Meta's classifications are particularly approximate.

---

# 2. Open-weight models

These models have downloadable weights, allowing deployment outside the original provider's hosted service, subject to their licences.

For this table, I've included published parameter counts where available.

**B = billion parameters; T = trillion parameters.**

| Provider | Model | Total parameters | Active parameters | Relative tier |
|---|---|---:|---:|---|
| **DeepSeek** | V4 Pro | 1.6T | 49B | XL |
| | V4.1 Flash | Not verified | Not verified | Medium |
| **Mistral AI** | Large 4 | 1.05T | 52B | XL |
| | Mistral 5 Flash | 422B | 24B | Large |
| | Small 4 | 119B | 6.5B | Medium |
| | Mistral 5 Nano | 95B | 6.7B | Small |
| **Alibaba** | Qwen3.8-Max | 2.4T | Not disclosed | XL† |
| | Qwen4-35B-A3B | 35B | 3B | Small |
| **Meta** | Llama 4 Maverick | 400B | 17B | Large |
| | Llama 4 Scout | 109B | 17B | Medium |
| | Llama 3.1 70B | 70B | 70B | Medium |
| | Llama 3.1 8B | 8B | 8B | Small |
| **Microsoft** | Phi-4 Reasoning Vision | 15B | 15B | Small |
| | Phi-4 Reasoning | 14B | 14B | Small |
| | Phi-4 Mini | 3.8B | 3.8B | Tiny |

Sources: DeepSeek, Mistral, Meta, Alibaba and Microsoft model specifications.

† **Correction to the classification:** Qwen3.8-Max is an enormous model, but I haven't verified that its weights are publicly downloadable. It should be treated as *provisionally listed*, rather than confirmed open-weight.

Likewise, the XL/Large/Medium/Small descriptions are approximate capability categories, not parameter-count thresholds.
