# Phase 10 · LLMs from scratch

> Build the full life of a language model: tokenizer, data, pretraining, fine-tuning, alignment, evaluation, quantization and serving.

[← Phase 9](09-reinforcement-learning.md) · [Study guide](../README.md) · [Next: Phase 11 →](11-llm-engineering.md) · [Official phase page](../../phases/10-llms-from-scratch/)

**Needs:** Phase 5, and Phase 7 for the model-building lessons. **Unlocks:** Phases 11, 17 and 18.

<!-- fast-track: 01 02 03 04 06 07 08 10 11 12 13 -->

## The big idea

An LLM is a transformer trained to predict the next token on a huge amount of
text. That one task teaches it grammar, facts and some reasoning, but the
result is a text completer, not an assistant. Supervised fine-tuning teaches
it to follow instructions. Preference training (RLHF or DPO) teaches it which
answers people prefer. Then evaluation, quantization and inference tricks make
it measurable, small and fast.

## Picture it

The life of an LLM:

```mermaid
flowchart LR
    D["Raw text<br/>L03 data pipeline"] --> T["Tokenizer<br/>L01, L02"]
    T --> PT["Pretraining<br/>predict the next token<br/>L04, L05"]
    PT --> B["Base model<br/>completes text"]
    B --> SFT["SFT<br/>instruction examples<br/>L06"]
    SFT --> PO["Preference tuning<br/>RLHF L07, DPO L08, CAI L09"]
    PO --> C["Chat model"]
    C --> E["Evaluate<br/>L10"]
    C --> Q["Quantize<br/>L11"] --> I["Serve fast<br/>L12"]
```

What "predict the next token" looks like:

```mermaid
flowchart LR
    In["The cat sat on the"] --> M["Model"] --> P["Probabilities over vocabulary<br/>mat 0.41 · floor 0.18 · sofa 0.09 · ..."]
    P --> S["Sample with temperature, top-p"] --> O["mat"]
    O -. "append and repeat" .-> In
```

RLHF versus DPO (L07, L08):

```mermaid
flowchart TB
    Pref["Pairs: chosen answer vs rejected answer"]
    Pref --> R1["RLHF: train reward model"] --> R2["Run PPO against it<br/>(4 models in memory)"]
    Pref --> D1["DPO: one classification-style loss<br/>directly on the model<br/>(no reward model, no RL)"]
```

## Lesson map

```mermaid
flowchart TB
    subgraph A["Build and pretrain"]
        direction LR
        L01["01 Tokenizers"] --> L02["02 Build a tokenizer"] --> L03["03 Data pipelines"] --> L04["04 Pretrain a mini GPT"] --> L05["05 Distributed training"]
        L34["34 Gradient checkpointing"]
    end
    subgraph B["Make it an assistant"]
        direction LR
        L06["06 SFT"] --> L07["07 RLHF"] --> L08["08 DPO"] --> L09["09 Constitutional AI"]
    end
    subgraph C["Measure and shrink"]
        direction LR
        L10["10 Evaluation"] --> L11["11 Quantization"] --> L12["12 Inference optimization"] --> L13["13 Full pipeline"]
    end
    subgraph D["Frontier architectures"]
        direction LR
        L14["14 Open model walkthroughs"] --> L20["20 DeepSeek-V3"]
        L15["15 EAGLE-3"] --- L25["25 Speculative decoding"]
        L16["16 Differential attention"]
        L17["17 Sparse attention"]
        L18["18 Multi-token prediction"]
        L19["19 DualPipe"]
        L21["21 Jamba, SSM hybrid"]
        L22["22 Async inference"]
    end
    A --> B --> C --> D
```

## Key words

| Term | In one line |
|---|---|
| [Token](../../glossary/terms.md#token) | A piece of text (often part of a word) the model reads and writes |
| [Vocabulary](../../glossary/terms.md#vocabulary) | Every token the model knows, usually 30k to 200k of them |
| [Logits](../../glossary/terms.md#logits) | Raw scores for every token before softmax |
| [Perplexity](../../glossary/terms.md#perplexity) | How "confused" the model is by real text; lower is better |
| [Temperature](../../glossary/terms.md#temperature) | Higher means more random sampling, lower means safer and repetitive |
| [Nucleus sampling](../../glossary/terms.md#nucleus-sampling-top-p) | Sample only from the smallest set of tokens covering p of the probability |
| [SFT](../../glossary/terms.md#sft-supervised-fine-tuning) | Train on example prompts with good answers |
| [DPO](../../glossary/terms.md#dpo-direct-preference-optimization) | Learn from chosen and rejected answers without a reward model |
| [Quantization](../../glossary/terms.md#quantization) | Store weights in fewer bits (8, 4) to save memory and speed up |
| [Mixed precision](../../glossary/terms.md#mixed-precision) | Train in 16-bit where it's safe and 32-bit where it isn't |
| [Pipeline parallelism](../../glossary/terms.md#pipeline-parallelism) | Split the layers across GPUs and pass batches along like an assembly line |
| [Knowledge distillation](../../glossary/terms.md#knowledge-distillation) | Train a small model to copy a big model's outputs |

## You know this phase when you can

- [ ] Explain why a base model answers a question with more questions.
- [ ] Estimate the memory of a 7B model in fp16 and in 4-bit.
- [ ] Explain what the KL penalty in RLHF protects against.
- [ ] Say what perplexity measures and what it doesn't.
- [ ] Describe two ways to make generation faster without changing the model's answers.

## Lessons

<!-- LESSONS:START (generated by study-guide/scripts/build.py, do not edit) -->

24 lessons, ~33 h in total. ★ marks the fast track: 11 lessons, ~18 h.

| | # | Lesson | Type | Time | Open |
|---|---|---|---|---|---|
| ★ | 01 | [Tokenizers: BPE, WordPiece, SentencePiece](../../phases/10-llms-from-scratch/01-tokenizers/) | Build | 90 minutes | [read](../../phases/10-llms-from-scratch/01-tokenizers/docs/en.md) · [code](../../phases/10-llms-from-scratch/01-tokenizers/code/) · [quiz](../../phases/10-llms-from-scratch/01-tokenizers/quiz.json) |
| ★ | 02 | [Building a Tokenizer from Scratch](../../phases/10-llms-from-scratch/02-building-a-tokenizer/) | Build | 90 minutes | [read](../../phases/10-llms-from-scratch/02-building-a-tokenizer/docs/en.md) · [code](../../phases/10-llms-from-scratch/02-building-a-tokenizer/code/) · [quiz](../../phases/10-llms-from-scratch/02-building-a-tokenizer/quiz.json) |
| ★ | 03 | [Data Pipelines for Pre-Training](../../phases/10-llms-from-scratch/03-data-pipelines/) | Build | 90 minutes | [read](../../phases/10-llms-from-scratch/03-data-pipelines/docs/en.md) · [code](../../phases/10-llms-from-scratch/03-data-pipelines/code/) · [quiz](../../phases/10-llms-from-scratch/03-data-pipelines/quiz.json) |
| ★ | 04 | [Pre-Training a Mini GPT (124M Parameters)](../../phases/10-llms-from-scratch/04-pre-training-mini-gpt/) | Build | 120 minutes | [read](../../phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md) · [code](../../phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/) · [quiz](../../phases/10-llms-from-scratch/04-pre-training-mini-gpt/quiz.json) |
|  | 05 | [Scaling: Distributed Training, FSDP, DeepSpeed](../../phases/10-llms-from-scratch/05-scaling-distributed/) | Build | 120 minutes | [read](../../phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md) · [code](../../phases/10-llms-from-scratch/05-scaling-distributed/code/) · [quiz](../../phases/10-llms-from-scratch/05-scaling-distributed/quiz.json) |
| ★ | 06 | [Instruction Tuning (SFT)](../../phases/10-llms-from-scratch/06-instruction-tuning-sft/) | Build | 90 minutes | [read](../../phases/10-llms-from-scratch/06-instruction-tuning-sft/docs/en.md) · [code](../../phases/10-llms-from-scratch/06-instruction-tuning-sft/code/) · [quiz](../../phases/10-llms-from-scratch/06-instruction-tuning-sft/quiz.json) |
| ★ | 07 | [RLHF: Reward Model + PPO](../../phases/10-llms-from-scratch/07-rlhf/) | Build | 90 minutes | [read](../../phases/10-llms-from-scratch/07-rlhf/docs/en.md) · [code](../../phases/10-llms-from-scratch/07-rlhf/code/) · [quiz](../../phases/10-llms-from-scratch/07-rlhf/quiz.json) |
| ★ | 08 | [DPO: Direct Preference Optimization](../../phases/10-llms-from-scratch/08-dpo/) | Build | 90 minutes | [read](../../phases/10-llms-from-scratch/08-dpo/docs/en.md) · [code](../../phases/10-llms-from-scratch/08-dpo/code/) · [quiz](../../phases/10-llms-from-scratch/08-dpo/quiz.json) |
|  | 09 | [Constitutional AI and Self-Improvement](../../phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/) | Build | 45 minutes | [read](../../phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md) · [code](../../phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/) |
| ★ | 10 | [Evaluation: Benchmarks, Evals, LM Harness](../../phases/10-llms-from-scratch/10-evaluation/) | Build | 90 minutes | [read](../../phases/10-llms-from-scratch/10-evaluation/docs/en.md) · [code](../../phases/10-llms-from-scratch/10-evaluation/code/) · [quiz](../../phases/10-llms-from-scratch/10-evaluation/quiz.json) |
| ★ | 11 | [Quantization: Making Models Fit](../../phases/10-llms-from-scratch/11-quantization/) | Build | 120 minutes | [read](../../phases/10-llms-from-scratch/11-quantization/docs/en.md) · [code](../../phases/10-llms-from-scratch/11-quantization/code/) · [quiz](../../phases/10-llms-from-scratch/11-quantization/quiz.json) |
| ★ | 12 | [Inference Optimization](../../phases/10-llms-from-scratch/12-inference-optimization/) | Build | 120 minutes | [read](../../phases/10-llms-from-scratch/12-inference-optimization/docs/en.md) · [code](../../phases/10-llms-from-scratch/12-inference-optimization/code/) · [quiz](../../phases/10-llms-from-scratch/12-inference-optimization/quiz.json) |
| ★ | 13 | [Building a Complete LLM Pipeline](../../phases/10-llms-from-scratch/13-building-complete-llm-pipeline/) | Build | 120 minutes | [read](../../phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md) · [code](../../phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/) |
|  | 14 | [Open Models: Architecture Walkthroughs](../../phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/) | Learn | 45 minutes | [read](../../phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md) · [code](../../phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/) |
|  | 15 | [Speculative Decoding and EAGLE-3](../../phases/10-llms-from-scratch/15-speculative-decoding-eagle3/) | Build | 75 minutes | [read](../../phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md) · [code](../../phases/10-llms-from-scratch/15-speculative-decoding-eagle3/code/) |
|  | 16 | [Differential Attention (V2)](../../phases/10-llms-from-scratch/16-differential-attention-v2/) | Build | 60 minutes | [read](../../phases/10-llms-from-scratch/16-differential-attention-v2/docs/en.md) · [code](../../phases/10-llms-from-scratch/16-differential-attention-v2/code/) |
|  | 17 | [Native Sparse Attention (DeepSeek NSA)](../../phases/10-llms-from-scratch/17-native-sparse-attention/) | Build | 60 minutes | [read](../../phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md) · [code](../../phases/10-llms-from-scratch/17-native-sparse-attention/code/) |
|  | 18 | [Multi-Token Prediction (MTP)](../../phases/10-llms-from-scratch/18-multi-token-prediction/) | Build | 60 minutes | [read](../../phases/10-llms-from-scratch/18-multi-token-prediction/docs/en.md) · [code](../../phases/10-llms-from-scratch/18-multi-token-prediction/code/) |
|  | 19 | [DualPipe Parallelism](../../phases/10-llms-from-scratch/19-dualpipe-parallelism/) | Learn | 60 minutes | [read](../../phases/10-llms-from-scratch/19-dualpipe-parallelism/docs/en.md) · [code](../../phases/10-llms-from-scratch/19-dualpipe-parallelism/code/) |
|  | 20 | [DeepSeek-V3 Architecture Walkthrough](../../phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/) | Learn | 75 minutes | [read](../../phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md) · [code](../../phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/code/) |
|  | 21 | [Jamba — Hybrid SSM-Transformer](../../phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/) | Learn | 60 minutes | [read](../../phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md) · [code](../../phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/code/) |
|  | 22 | [Async and Hogwild! Inference](../../phases/10-llms-from-scratch/22-async-hogwild-inference/) | Build | 60 minutes | [read](../../phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md) · [code](../../phases/10-llms-from-scratch/22-async-hogwild-inference/code/) |
|  | 25 | [Speculative Decoding and EAGLE](../../phases/10-llms-from-scratch/25-speculative-decoding/) | Build | 75 minutes | [read](../../phases/10-llms-from-scratch/25-speculative-decoding/docs/en.md) · [code](../../phases/10-llms-from-scratch/25-speculative-decoding/code/) |
|  | 34 | [Gradient Checkpointing and Activation Recomputation](../../phases/10-llms-from-scratch/34-gradient-checkpointing/) | Build | 70 minutes | [read](../../phases/10-llms-from-scratch/34-gradient-checkpointing/docs/en.md) · [code](../../phases/10-llms-from-scratch/34-gradient-checkpointing/code/) |

<!-- LESSONS:END -->

**Related cheatsheets:** [GPT from scratch training](../../cheatsheets/gpt-from-scratch-training.md) ·
[Pretraining data](../../cheatsheets/pretraining-data.md) ·
[RLHF and DPO](../../cheatsheets/rlhf-dpo.md) ·
[Quantization](../../cheatsheets/quantization.md) ·
[Inference optimization](../../cheatsheets/inference-optimization.md) ·
[LLM pipeline capstone](../../cheatsheets/llm-pipeline-capstone.md)
