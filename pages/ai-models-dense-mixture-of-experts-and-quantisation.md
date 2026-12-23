---
title: 'AI models: dense, mixture of experts and quantisation'
slug: ai-models-dense-mixture-of-experts-and-quantisation
author: ''
created: '2026-12-23T13:20:24Z'
updated: '2026-12-23T13:20:24Z'
tags: []
summary: ''
status: draft
---
A plain-English guide to how AI models are built and packaged: dense models, mixture of experts (MoE) models, quantisation, and how to read an open-weight model name.

## The short version

An AI model is a collection of parameters — numbers that encode learned patterns. How those parameters are arranged and how they are stored determines how the model runs.

Three ideas matter most:

- **Dense models** use all their parameters for every token.
- **Mixture of experts (MoE) models** use only a small part of their parameters for each token.
- **Quantisation** stores the parameters in fewer bits, making the model smaller and faster, at a small cost to quality.

## Dense models

A dense model uses every parameter for every token it processes.

Analogy:

> A dense model is like a full orchestra: every musician plays every note.

Dense models are simple to understand and run. Every parameter is active, so the model is predictable. The trade-off is that they are expensive to run: a 70 billion parameter dense model needs to use all 70 billion parameters for every token.

Example: `gemma4:12b` — a 12 billion parameter dense model.

## Mixture of experts (MoE) models

An MoE model has many parameters, but only a small subset is active for each token.

Analogy:

> An MoE model is like a team of specialists. For each question, a router picks the few specialists who are best suited to answer it. The other specialists stay idle.

The model has a *router* — a small piece of the model that decides which experts to use for each token. The experts are the parts of the model that do the actual work.

Benefits:

- The model can have a very large total parameter count.
- Only a small fraction of parameters are active per token, so inference is faster and cheaper.

Trade-offs:

- The model is larger on disk (all parameters must be stored).
- The router adds complexity.
- Not all hardware handles MoE well.

Example: `inkling-2-mini:26b-a5b` — 26 billion total parameters, 5 billion active per token.

## Quantisation

Quantisation stores the parameters in fewer bits.

A full-precision parameter might use 16 bits. A quantised parameter might use 4 bits. The model is smaller, faster, and needs less memory — but the numbers are less precise, so quality can drop slightly.

Analogy:

> Quantisation is like saving a photo as a JPEG instead of a PNG. The file is smaller and loads faster, but it is slightly less detailed.

Common quantisation levels:

- `q4_K_M` — 4-bit, a common balance of quality and size.
- `q8_0` — 8-bit, higher quality, larger file.
- `q2_K` — 2-bit, very small, noticeable quality loss.

Quantisation is not the same as distillation or pruning. It does not change the model's architecture; it only changes how the numbers are stored.

## How to read an open-weight model name

Open-weight model names usually encode the model's size, type and quantisation.

Take `inkling-2-mini:26b-a5b`:

- `inkling-2-mini` — the model family and variant.
- `26b` — 26 billion total parameters.
- `a5b` — 5 billion active parameters per token. The `a` stands for "active".

This is an MoE model: 26 billion parameters total, 5 billion active.

Take `qwen4:35b-a3b-q4_K_M`:

- `qwen4` — the model family.
- `35b` — 35 billion total parameters.
- `a3b` — 3 billion active parameters per token.
- `q4_K_M` — quantised to 4-bit, with a specific quantisation method.

This is also an MoE model, quantised.

Take `gemma4:12b`:

- `gemma4` — the model family.
- `12b` — 12 billion parameters.

No `a` suffix, so this is a dense model: all 12 billion parameters are active.

## A quick reference table

| Name | Total | Active | Type | Quantised |
|---|---|---|---|---|
| `inkling-2-mini:26b-a5b` | 26B | 5B | MoE | No |
| `qwen4:35b-a3b-q4_K_M` | 35B | 3B | MoE | Yes (4-bit) |
| `gemma4:12b` | 12B | 12B | Dense | No |

## Key points to remember

1. **Dense models use all their parameters for every token.**
2. **MoE models use only a small subset of parameters per token.**
3. **Quantisation stores parameters in fewer bits, making the model smaller and faster.**
4. **Model names usually encode size, type and quantisation.**
5. **An `a` suffix means active parameters — the model is MoE.**
6. **No `a` suffix means dense.**