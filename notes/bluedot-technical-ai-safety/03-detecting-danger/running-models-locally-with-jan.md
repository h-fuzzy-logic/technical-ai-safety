# Running Models Locally with Jan

*A field guide from one afternoon of trial and error. Written December 2026, so model names and versions will age fast.*

**Goal:** summarize a few PDFs on a 48 GB laptop. Fully local, open weights, no cloud API.

**What worked for me:** gpt-oss-20b.

---

## 1. How much machine you need

### Know your real memory budget

The model's weights *plus* the context cache have to fit in usable memory, which is less than your total RAM.

- **Apple Silicon:** the GPU can use only part of unified memory by default, about 75% on larger machines. On a 48 GB Mac, plan on **about 36 GB** for the model and its cache.
- **NVIDIA GPUs:** GPU memory (VRAM) is the limit. Whatever doesn't fit in VRAM spills to system RAM and runs much slower.
- **CPU only:** it works, just slowly.

Leave 15 to 20% free for the OS, Jan itself and your other apps.

### Estimate weight size before you download

```
weights (GB) ≈ total params (billions) × bits per weight ÷ 8
```

**Quant** is short for quantization: storing each weight with fewer bits so the model is smaller and needs less memory, at a small cost in quality. In a name like Q4_K_M, **Q4** means about 4 bits per weight, **K** is a newer rounding method that keeps more accuracy, and **M** means medium (S and L are smaller and larger variants). One GGUF repo usually offers several quants of the same model; you download one.

| Quant | Approx. bits/weight | 30B model |
|---|---|---|
| Q4_K_M | ~4.5 to 5 | ~17 to 19 GB |
| Q6_K | ~6.5 | ~25 GB |
| Q8_0 | ~8.5 | ~32 GB |
| BF16 | 16 | ~60 GB |

**Rule of thumb:** Q4_K_M is the default trade-off. Go up to Q6 or Q8 only when you have memory left over *after* reserving space for context.

**Total parameters set the memory needed; active parameters set the speed.** A mixture-of-experts (MoE) model such as gpt-oss-20b (3.6B active) needs memory for all its weights but runs much faster and cooler on a laptop than a dense model of the same size.

---

## 2. Estimating context from the text you want to summarize

### Converting text to tokens

| Rule | Approximation |
|---|---|
| English words → tokens | words × 1.3 |
| Characters → tokens | chars ÷ 4 |
| Dense text page | ~500 to 750 tokens |
| Slide or sparse page | ~100 to 300 tokens |

Scanned or image-heavy PDFs can come out much larger (if the model reads the images) or near zero (if no text is extracted). Check what the extractor actually produced.

### The budget

```
context needed = system prompt
               + attached documents
               + chat history (every prior turn in this thread)
               + reasoning tokens (thinking models)
               + output length
               + 25% headroom
```

**Worked example from this test:** three PDFs needed **11,366 tokens** of input.

- Input: ~11.4K
- Reasoning (low effort): ~1 to 3K
- Summary output: ~1.5 to 3K
- System prompt: <1K
- Subtotal: ~16 to 18K, plus headroom = ~21K

**Setting:** **32,768**, the next standard size up. Jan defaults to 8,192, so change it per model, then restart the model and open a new chat.

### Context costs memory too

The context cache grows linearly with context length:

```
cache bytes ≈ 2 × layers × KV heads × head dim × bytes per value × tokens
```

**Illustrative:** a model with 48 layers, 8 KV heads, head dim 128 and an f16 cache uses ~0.19 MB per token. That's **~6 GB at 32K** and **~25 GB at 128K**. Your model's config file has the real numbers.

- Don't set context to the model's maximum "just in case." Size it for the job; 32K covers most multi-document summaries.
- If memory is tight, set the **KV cache type to q8_0** in Jan's llama.cpp settings, which roughly halves the cache.

---

## 3. Choosing a model safely from Hugging Face

### How to read a repo path

`huggingface.co/<owner>/<repo>`. For example, `huggingface.co/unsloth/Muse-Glimmer-30B-GGUF` means "Unsloth's GGUF conversion of Meta's Muse Glimmer 30B." It is **not** Meta's own upload.

### Who to trust

| Source type | Examples | Notes |
|---|---|---|
| The model maker | `meta-llama`, `openai`, `ibm-granite`, `thinkingmachines` | Original weights, usually safetensors. Often not GGUF. |
| llama.cpp project | `ggml-org` | Reference GGUFs that track standard llama.cpp support. |
| Established converters | `unsloth`, `bartowski`, `lmstudio-community` | Widely used. Check which engine build their files target. |
| Random accounts | anything else | Higher risk. Watch for look-alike names (`meta-lIama`, `0penai`). |

### Safety checklist

1. **Prefer GGUF or safetensors.** Both formats only store data, unlike old PyTorch `.bin`/`.pt` pickle files, which can run code when loaded. Jan only loads GGUF anyway.
2. **Still keep your engine updated.** "Data only" files have still triggered parsing bugs in llama.cpp in the past, and patches ship in new builds.
3. **Check the model card.** It should link to the original model, name the license, and list quant files and sizes. A thin card with no link back to the original model is a red flag.
4. **Check downloads and activity.** Popular converters' files get tens of thousands of downloads and active discussion threads. Read the Discussions tab for known problems.
5. **Check the license** if you'll use outputs at work. Apache 2.0 and MIT are simple. Custom licenses may restrict commercial use or require attribution.
6. **Check compatibility with your engine.** The same model can ship in several GGUF layouts. For example, Unsloth's root-folder Inkling 2 Mini files only load in Unsloth's own llama.cpp; the `ggml-org` files work in standard llama.cpp.
7. **Consider provenance policy.** Some orgs restrict models by origin country or vendor for compliance reasons. Decide this up front, then filter.
8. **Don't paste setup commands from random READMEs.** Prefer the model card's commands from the maker or the converter, or your app's built-in import.

---

## Sources

- [Jan docs: Model parameters](https://jan.ai/docs/model-parameters)
- [Jan docs: llama.cpp engine settings](https://www.jan.ai/docs/desktop/local-engine/llama-cpp)
- [Unsloth: Run Inkling 2 Mini locally](https://unsloth.ai/docs/models/inkling-2-mini)
- [Computing for Geeks: Inkling 2 Mini GGUF layouts](https://computingforgeeks.com/run-inkling-2-mini-locally/)
