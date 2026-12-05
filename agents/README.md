# Local Ollama Model Catalog — Overview

This catalog defines the local models available through the **Ollama** provider on this
machine (MacBook Pro 32GB M1 Pro). Entries list the parameters OpenClaw uses to route
requests (`contextWindow`, `maxTokens`, `thinkingLevelMap`, `reasoning`, `input`).

## Overview table

| Model | Input | Params | Context | Reasoning | Speed (32GB M1 Pro, est.) | RAM (GB) |
|-------|-------|--------|---------|-----------|---------------------------|----------|
| `llama3.1:8b` | text | 8B | 128K | — | ~45–70 tok/s | ~5–6 |
| `llama3.2:12b` | text | 12B | 128K | — | ~30–45 tok/s | ~8 |
| `llama3.3:70b` | text | 70B | 128K | — | **does not fit 32GB** | 40+\* |
| `llama3.2-vision:11b` | text, image | 11B | 128K | — | ~25–40 tok/s | ~9 |
| `qwen2.5:7b` | text | 7B | 128K | — | ~45–70 tok/s | ~5–6 |
| `qwen2.5:14b` | text | 14B | 128K | — | ~30–40 tok/s | ~10 |
| `mistral:7b` | text | 7B | 32K | — | ~45–70 tok/s | ~5 |
| `gemma2:9b` | text | 9B | 8K | — | ~35–55 tok/s | ~7 |
| `gemma4:latest` (E4B) | text, image, audio | ~4.5B eff | 128K | ✓ | ~30–50 tok/s | ~6 |
| `qwen3.6:latest` (35B) | text, image | ~35B MoE | 256K | ✓ | ~12–20 tok/s | ~24–26\* |
| `inkling-2-mini:latest` | text, image | 26B / 5.4B act | 1M | ✓ | ~8–14 tok/s | ~21–23\* |
| `mimo-v2.6:latest` | text, image | 9B | 256K | ✓ | ~30–45 tok/s | ~7–9 |
| `lfm3:latest` | text | 1.73B | 256K | ✓ | ~80–120 tok/s | ~1–2 |

\* `llama3.3:70b`, `qwen3.6:latest`, `inkling-2-mini:latest` approaches/exceed 32GB —
`70b` won't run in RAM (weights ~40GB); the other two fit but leave little headroom
(reduce `num_ctx` when running alongside other work).

**Legend:** Reasoning = model supports Ollama native thinking (`/think`); "—" = not
thinking-capable. "Params" = total (or active-for-MoE) parameters.

---

## Catalog files (by family)

| File | Family | Models |
|------|--------|--------|
| `ai-llama.json` | Llama | `llama3.1:8b`, `llama3.2:12b`, `llama3.3:70b`, `llama3.2-vision:11b` |
| `ai-qwen.json` | Qwen | `qwen2.5:7b`, `qwen2.5:14b`, `qwen3.6:latest` |
| `ai-mistral.json` | Mistral | `mistral:7b` |
| `ai-gemma.json` | Gemma | `gemma2:9b`, `gemma4:latest` |
| `ai-other.json` | Independent families | `inkling-2-mini:latest`, `mimo-v2.6:latest`, `lfm3:latest` |

> **Speed & memory figures are estimates.** Context windows, input modalities, parameter
> counts, reasoning capability, and model file sizes are validated against the Ollama
> library pages and registry manifests. Token/s and RAM are reasoned projections for a
> 32GB M1 Pro (~200 GB/s unified-memory bandwidth) based on each model's architecture
> (dense vs. MoE, active parameters, layer looping). Real throughput varies with context
> length and quantisation.

---

## llama3.1:8b — Llama 3.1 8B

- **Input:** `text`
- **Parameters:** 8B (dense)
- **Use cases / strengths:** General-purpose instruction following, summarisation,
  classification, and lightweight agentic/tool use. The 8B is the fast, mid-capacity workhorse
  of the Llama 3.1 family; runs fully in memory on a 32GB Mac.
- **Context size:** 128K (`contextWindow`/`contextTokens` = 131072), `maxTokens` = 8192
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** ~45–70 token/s
- **Memory requirement:** ~5–6 GB

## llama3.2:12b — Llama 3.2 12B

- **Input:** `text`
- **Parameters:** 12B (dense)
- **Use cases / strengths:** Higher-quality general reasoning and instruction following than
  8B while still fitting comfortably in 32GB. Good default for chat, analysis, and tool use
  when you want more headroom than the 8B. (Text-only — the 12B is not the vision variant.)
- **Context size:** 128K (`contextWindow`/`contextTokens` = 131072), `maxTokens` = 8192
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** ~30–45 token/s
- **Memory requirement:** ~8 GB

## llama3.3:70b — Llama 3.3 70B

- **Input:** `text`
- **Parameters:** 70B (dense)
- **Use cases / strengths:** Frontier-class reasoning, coding, and long-form generation.
  Strongest of the Llama set (85.2% MMLU-class reasoning), suited for offline high-quality
  work.
- **Context size:** 128K (`contextWindow`/`contextTokens` = 131072), `maxTokens` = 8192
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** **won't run** — weights alone (~40GB at Q4) exceed 32GB
  RAM; would need heavy offload with severe slowdown.
- **Memory requirement:** 40+ GB (does not fit; use only on a larger host/GPU)

## llama3.2-vision:11b — Llama 3.2 Vision 11B

- **Input:** `text`, `image`
- **Parameters:** 11B (dense, vision encoder)
- **Use cases / strengths:** Multimodal — image captioning, visual Q&A, document/screenshot
  understanding, OCR-adjacent tasks. The vision-capable Llama 3.2 variant (text-only 12B is a
  separate entry).
- **Context size:** 128K (`contextWindow`/`contextTokens` = 131072), `maxTokens` = 8192
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** ~25–40 token/s (image encode adds latency)
- **Memory requirement:** ~9 GB

## qwen2.5:7b — Qwen 2.5 7B

- **Input:** `text`
- **Parameters:** 7B (dense)
- **Use cases / strengths:** Fast general assistant and agent base; strong multilingual and
  coding support. Pairs with the 14B as the Qwen 2.5 line (no native thinking — that's Qwen3+).
- **Context size:** 128K (`contextWindow`/`contextTokens` = 131072), `maxTokens` = 8192
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** ~45–70 token/s
- **Memory requirement:** ~5–6 GB

## qwen2.5:14b — Qwen 2.5 14B

- **Input:** `text`
- **Parameters:** 14B (dense)
- **Use cases / strengths:** Higher-capacity Qwen 2.5 for demanding instruction following,
  coding, and longer outputs while staying well within 32GB.
- **Context size:** 128K (`contextWindow`/`contextTokens` = 131072), `maxTokens` = 8192
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** ~30–40 token/s
- **Memory requirement:** ~10 GB

## mistral:7b — Mistral 7B

- **Input:** `text`
- **Parameters:** 7B (dense)
- **Use cases / strengths:** Efficient, capable instruct model (Apache 2.0). Great baseline
  for tool calling and fast local agents. Note the smaller 32K native context window.
- **Context size:** 32K (`contextWindow`/`contextTokens` = 32768), `maxTokens` = 8192
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** ~45–70 token/s
- **Memory requirement:** ~5 GB

## gemma2:9b — Gemma 2 9B

- **Input:** `text`
- **Parameters:** 9B (dense)
- **Use cases / strengths:** Google DeepMind's model — strong reasoning for its size, good
  for chat and document analysis. (Gemma 2 has no native thinking; that arrives with Gemma 3/4.)
- **Context size:** 8K (`contextWindow`/`contextTokens` = 8192), `maxTokens` = 4096
- **Reasoning:** not thinking-capable
- **Expected speed (32GB M1 Pro):** ~35–55 token/s
- **Memory requirement:** ~7 GB

---

## gemma4:latest — Gemma 4 (E4B)

- **Input:** `text`, `image`, `audio` (multimodal; vision + audio encoders)
- **Parameters:** ~4.5B effective (8B with embeddings); on-device/edge optimised
- **Use cases / strengths:** Lightweight multimodal reasoning with configurable thinking
  (`<|think|>`). Strong reasoning, coding, agentic/tool use and native function calling.
  Variable image-resolution token budgets (good for OCR/document parsing).
- **Context size:** 128K (`contextWindow`/`contextTokens` = 131072), `maxTokens` = 8192
- **Reasoning:** thinking-capable (`minimal/low`→`low`, `medium`→`medium`, `high`→`high`,
  `xhigh/max`→`max`)
- **Expected speed (32GB M1 Pro):** ~30–50 token/s (small active footprint)
- **Memory requirement:** ~6 GB (model ~5.1 GB + ~0.9 GB vision projector + KV)

## qwen3.6:latest — Qwen 3.6 (35B)

- **Input:** `text`, `image` (vision, tools, thinking)
- **Parameters:** ~35B (MoE, ~23 GB file); tag hash equals `qwen3.6:35b`
- **Use cases / strengths:** Agentic coding, repository-level reasoning, frontend workflows,
  "thinking preservation" (retains reasoning context across turns to cut iterative
  development overhead). Multi-step tool use and long-horizon agent tasks.
- **Context size:** 256K (`contextWindow`/`contextTokens` = 262144), `maxTokens` = 16384
- **Reasoning:** thinking-capable (`minimal/low`→`low`, `medium`→`medium`, `high`→`high`,
  `xhigh/max`→`max`)
- **Expected speed (32GB M1 Pro):** ~12–20 token/s (MoE active-params keep it usable)
- **Memory requirement:** ~24–26 GB (23 GB weights + KV) — **tight** on 32GB; reduce
  `num_ctx` for multi-task sessions.

## inkling-2-mini:latest — Inkling 2 Mini (26B)

- **Input:** `text`, `image` (vision, tools, thinking)
- **Parameters:** 26B total / 5.4B active per token; 24 layers with 12 looped (3× per token);
  native NVFP4 (no quantisation loss); Apache 2.0
- **Use cases / strengths:** Agentic "real work" model — coding (79.2% SWE-Bench Verified),
  computer use (76.5% ScreenSpot Pro), document/visual reasoning (92.8% OmniDocBench),
  finance and deep-research agent tasks. Designed to run on 32GB+ Macs. 1M context.
- **Context size:** 1M (`contextWindow`/`contextTokens` = 1048576), `maxTokens` = 8192
- **Reasoning:** thinking-capable (`minimal/low`→`low`, `medium`→`medium`, `high`→`high`,
  `xhigh/max`→`max`)
- **Expected speed (32GB M1 Pro):** ~8–14 token/s (small active params, but layer looping adds
  per-token compute; 1M-context KV can be heavy)
- **Memory requirement:** ~21–23 GB (19–20 GB model + KV) — fits 32GB but leaves little
  headroom; keep default context short.

## mimo-v2.6:latest — MiMo-V2.6 Distill Qwen 9B

- **Input:** `text`, `image` (vision, tools, thinking)
- **Parameters:** 9B (fine-tuned from Qwen3.5-9B on MiMo-generated data; MIT license)
- **Use cases / strengths:** Code + agent workflows — understanding unfamiliar code,
  investigating failures, multi-step tool use (AutomationBench 30.3, Terminal Bench 37.1),
  visual coding from screenshots, security analysis. Matches/exceeds Qwen3.5-9B on SWE-Pro
  (44.6) while staying small and fast.
- **Context size:** 256K (`contextWindow`/`contextTokens` = 262144), `maxTokens` = 8192
- **Reasoning:** thinking-capable (`minimal/low`→`low`, `medium`→`medium`, `high`→`high`,
  `xhigh/max`→`max`)
- **Expected speed (32GB M1 Pro):** ~30–45 token/s (small dense 9B)
- **Memory requirement:** ~7–9 GB (6.6–8.7 GB model + context) — comfortable on 32GB.

## lfm3:latest — LFM3-1.7B

- **Input:** `text` (text-only; tools, thinking)
- **Parameters:** 1.73B; tri-hybrid architecture (13 gated short convolutions, 5
  sliding-window attention, 6 global attention); ~1 GB at 4-bit; LFM Open License v1.0
- **Use cases / strengths:** Local agents and specialised apps — tool calling, structured
  outputs, domain-specific single-GPU fine-tuning. Post-trained for agentic harnesses
  (Hermes Agent, Pi, OpenClaw). 17 languages. **Not** recommended for agentic coding or
  complex multi-step reasoning (too small); use retrieval/search for knowledge-heavy tasks.
- **Context size:** 256K (`contextWindow`/`contextTokens` = 262144), `maxTokens` = 8192
- **Reasoning:** thinking-capable (`minimal/low`→`low`, `medium`→`medium`, `high`→`high`,
  `xhigh/max`→`max`)
- **Expected speed (32GB M1 Pro):** ~80–120 token/s (tiny model; memory-bandwidth-bound)
- **Memory requirement:** ~1–2 GB — trivial; runs on any laptop/phone-class device.

---

## Validation notes (context / params / thinking / reasoning)

All 13 model entries were checked for internal consistency and against Ollama sources:

- **`contextWindow` == `contextTokens`** in every entry (no drift).
- **Context sizes** — from Ollama library/registry: Llama 3.1/3.2/3.3 and Llama 3.2 Vision =
  128K; Qwen 2.5 7B/14B = 128K (YaRN); Mistral 7B = 32K; Gemma 2 9B = 8K; Gemma 4 E4B = 128K;
  Qwen 3.6 / MiMo-V2.6 / LFM3 = 256K; Inkling 2 Mini = 1M.
- **`reasoning` + `thinkingLevelMap`**:
  - The 8 original models are **not** Ollama thinking-capable (no `/think`; matches `off`),
    so `reasoning: false` and the map keeps only `"off": "false"` with all levels `null` —
    correct per OpenClaw's `thinkingLevelMap` (null removes the level; non-reasoning models
    resolve to `off`).
  - The 5 new models all carry Ollama's `thinking` capability tag, so `reasoning: true` with
    the full map. Values map to Ollama's native `/think low|medium|high|max` effort
    (`minimal/low`→`low`, `medium`→`medium`, `high`→`high`, `xhigh/max`→`max`), consistent
    with "higher levels map to the highest native think effort."
- **`input` modalities** — text-only except: `llama3.2-vision:11b`, `gemma4:latest`
  (text+image+audio), and `qwen3.6:latest` / `inkling-2-mini:latest` / `mimo-v2.6:latest`
  (text+image). `lfm3:latest` is text-only.

**Result:** no catalog property required correction — the entries already matched the
validated sources and conventions.

---

## Sources

- Ollama library + registry manifests: `llama3.1`, `llama3.2`, `llama3.3`, `llama3.2-vision`,
  `qwen2.5`, `mistral`, `gemma2`, `gemma4` (`:latest` = E4B), `qwen3.6`, `inkling-2-mini`,
  `mimo-v2.6`, `lfm3`.
- Vendor model cards: Thinking Machines (Inkling 2 Mini), Xiaomi MiMo (MiMo-V2.6), H2O.ai
  (LFM3), Google DeepMind (Gemma 4 / Gemma 2), Alibaba (Qwen 3.6 / Qwen 2.5), Meta (Llama).
- OpenClaw docs (`thinkingLevelMap` semantics): `docs/plugins/manifest/models.md`,
  `docs/tools/thinking.md`, `docs/providers/ollama/model-discovery.md`.
- Speed/RAM: reasoned projections for Apple M1 Pro (32GB, ~200 GB/s) based on architecture
  and active-parameter counts.
