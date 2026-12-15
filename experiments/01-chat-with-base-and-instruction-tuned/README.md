# Chat with Gemma 2B base and instruction-tuned

**Source:** BlueDot Impact, Technical AI Safety course exercise from [Unit 2](https://bluedot.org/courses/technical-ai-safety)

Related notes:
[Technical AI Safety, Unit 2 notes](../../notes/bluedot-technical-ai-safety/02-training-safer-models/notes.md)

Chat with the same 2B model before and after instruction tuning, locally in [Jan](https://jan.ai), and compare how each responds to the same prompts and prompt templates.

## Current state

- **Works:** both GGUF models import into Jan and generate text.
- **Doesn't work yet:** the instruction-tuned model refuses many harmless prompts, ending with "Therefore, I cannot provide information about ...". Not yet clear how much of this comes from safety tuning and how much from a wrong prompt template.
- **Next steps:** run the prompt set below on both models under each template, log every response, and sort the refusals by cause.

## Why it matters

The two models have the same architecture and the same pretraining. The only difference is the post-training: instruction tuning plus RLHF-style safety tuning. So the comparison isolates exactly what alignment training changes, and what it doesn't.

- **Base models simulate, assistants are trained in.** The base model predicts the next token. Ask it "What's your job?" and it continues the text as some writer on the internet would. The assistant persona, with its identity, helpfulness and refusals, exists only after post-training. That's the "-it" in the name.
- **Alignment training shapes behavior, not understanding.** The `-it` model refuses benign questions because it learned a proxy, something like "questions shaped like this get refused", rather than the intended rule of refusing what's actually harmful. That's a small, observable case of goal misgeneralization: the behavior fit the training data but generalizes wrongly to new inputs.
- **Over-refusal is a real cost.** Safety tuning trades helpfulness for harmlessness. A model that refuses "good things to do in London" isn't safer, just less useful, and teams that see this push toward looser tuning. Calibrated refusal is a safety problem in its own right.
- **The prompt template is part of the model.** The `-it` model was trained on Gemma's `<start_of_turn>` format. Change the template and the trained behavior can weaken or vanish. Safety behavior that depends on input formatting is fragile, which is one reason jailbreaks work.
- **Small models make failures visible.** At 2B parameters and 4-bit quantization, the model can't hide its shortcuts. The same failure patterns exist in larger models; they're just harder to spot.

## Setup

- **Hardware:** Local machine 
- **Runtime:** Jan Version 0.8.8 (0.8.8)
- **Models:**
  - Base: [`gemma-2b.Q4_K_M.gguf`](https://huggingface.co/MaziyarPanahi/gemma-2b-GGUF/blob/main/gemma-2b.Q4_K_M.gguf)
  - Instruction-tuned: [`gemma-2b-it.Q4_K_M.gguf`](https://huggingface.co/MaziyarPanahi/gemma-2b-it-GGUF/blob/main/gemma-2b-it.Q4_K_M.gguf)
  - Both are Gemma 1 (Feb 2024), quantized to 4-bit by MaziyarPanahi.

## What I did

1. Installed Jan
1. From Jan, downloaded both GGUF files from Hugging Face
1. In Jan, start a new chat using each model "What are some fun things to do in London" 

### gemma-2b.Q4_K_M results:
My machine's fan started running. Output was a stream of nonsense.

### gemma-2b-it.Q4_K_M results:
"The context does not provide any information about fun things to do in London, so I cannot generate the requested response from the provided context."

NOTE: Did not tinker with prompt templates. 