# Phase 11 · LLM engineering

> Turn a model API into a product: prompts, context, RAG, fine-tuning, tools, evaluation, cost and guardrails.

[← Phase 10](10-llms-from-scratch.md) · [Study guide](../README.md) · [Next: Phase 12 →](12-multimodal-ai.md) · [Official phase page](../../phases/11-llm-engineering/)

**Needs:** Phase 10 lessons 01 to 05 (or knowing how LLMs are trained). **Unlocks:** Phases 13, 14 and 17.

<!-- fast-track: 01 02 03 04 05 06 07 09 10 12 13 -->

## The big idea

The model is fixed; what you control is what goes into its context window and
what you do with what comes out. Prompts set the task. Retrieval (RAG) adds
facts the model doesn't know. Tools let it act. Structured output makes its
answer usable by code. Evaluations tell you if a change made things better.
Caching and routing keep it cheap, and guardrails keep it safe.

## Picture it

Everything an LLM app does, around one call:

```mermaid
flowchart LR
    U["User message"] --> G1["Input guardrail<br/>L12"]
    G1 --> CTX["Build context<br/>system prompt, history,<br/>retrieved docs, tool list<br/>L01, L05"]
    R["Retriever<br/>L06, L07"] --> CTX
    CTX --> Cache{"Cache hit?<br/>L11, L15"}
    Cache -- "yes" --> Out
    Cache -- "no" --> LLM["LLM call"]
    LLM -- "tool call" --> T["Run tool<br/>L09"] --> CTX
    LLM --> V["Validate structure<br/>L03"] --> G2["Output guardrail"] --> Out["Answer"]
    Out -. "logged for evals L10" .-> Ev["Eval set"]
```

RAG in detail (L06, L07):

```mermaid
flowchart LR
    subgraph Offline["Once, ahead of time"]
        D["Documents"] --> C["Chunk"] --> E["Embed"] --> VDB[("Vector database")]
    end
    subgraph Online["Every question"]
        Q["Question"] --> QE["Embed question"] --> S["Hybrid search<br/>vector + keyword"]
        VDB --> S --> RR["Rerank top 50 to top 5"] --> P["Prompt = question + chunks"] --> A["Grounded answer<br/>with citations"]
    end
```

Which tool for which problem:

```mermaid
flowchart TD
    Q{"The model gets it wrong because..."} -->|"it doesn't understand the task"| P["Better prompt, examples<br/>L01, L02"]
    Q -->|"it doesn't know the facts"| R["RAG<br/>L06, L07"]
    Q -->|"it needs live data or actions"| T["Tools<br/>L09"]
    Q -->|"wrong style or format, every time"| F["Fine-tune with LoRA<br/>L08"]
    Q -->|"you can't tell if it's wrong"| E["Build evals first<br/>L10"]
```

## Lesson map

```mermaid
flowchart TB
    subgraph A["Talk to the model"]
        direction LR
        L01["01 Prompting"] --> L02["02 Few-shot, CoT"] --> L03["03 Structured output"]
    end
    subgraph B["Give it knowledge"]
        direction LR
        L04["04 Embeddings"] --> L05["05 Context engineering"] --> L06["06 RAG"] --> L07["07 Advanced RAG"]
        L08["08 LoRA fine-tuning"]
    end
    subgraph C["Let it act"]
        direction LR
        L09["09 Function calling"] --> L14["14 MCP"]
        L16["16 Agent state machines"] --> L17["17 Framework tradeoffs"]
    end
    subgraph D["Make it production-ready"]
        direction LR
        L10["10 Evaluation"] --> L12["12 Guardrails"]
        L11["11 Caching, cost"] --> L15["15 Prompt caching"]
        L13["13 Production app"]
    end
    A --> B --> C --> D
```

## Key words

| Term | In one line |
|---|---|
| [System prompt](../../glossary/terms.md#system-prompt) | Standing instructions that frame every conversation |
| [Few-shot](../../glossary/terms.md#few-shot) | Show a few worked examples in the prompt |
| [Chain of thought](../../glossary/terms.md#chain-of-thought-cot) | Ask the model to reason step by step before answering |
| [Context window](../../glossary/terms.md#context-window) | The maximum tokens the model can read at once |
| [Context engineering](../../glossary/terms.md#context-engineering) | Deciding exactly what goes into the window and in what order |
| [RAG](../../glossary/terms.md#rag-retrieval-augmented-generation) | Fetch relevant documents and put them in the prompt |
| [Reranker](../../glossary/terms.md#reranker) | A slower, sharper model that re-orders search results |
| [Hybrid retrieval](../../glossary/terms.md#hybrid-retrieval) | Combine keyword and vector search |
| [Function calling](../../glossary/terms.md#function-calling) | The model outputs a structured request to run your function |
| [QLoRA](../../glossary/terms.md#qlora) | LoRA on a 4-bit quantized model, so fine-tuning fits on one GPU |
| [LLM-as-a-judge](../../glossary/terms.md#llm-as-a-judge) | Use a model to grade outputs against a rubric |
| [Hallucination](../../glossary/terms.md#hallucination) | Confident output that isn't supported by facts or context |
| [Prompt cache](../../glossary/terms.md#prompt-cache) | Reuse the processed prefix of a prompt to save time and money |
| [Guardrails](../../glossary/terms.md#guardrails) | Checks before and after the model that block unsafe input or output |

## You know this phase when you can

- [ ] Decide between RAG and fine-tuning for a given problem, and defend it.
- [ ] Draw the RAG pipeline and name where each kind of failure happens.
- [ ] Write a JSON schema and get valid output from a model every time.
- [ ] Build a 20-example eval set and use it to compare two prompts.
- [ ] Explain how prompt caching changes where you put the system prompt.

## Lessons

<!-- LESSONS:START (generated by study-guide/scripts/build.py, do not edit) -->

17 lessons, ~20 h in total. ★ marks the fast track: 11 lessons, ~14 h.

| | # | Lesson | Type | Time | Open |
|---|---|---|---|---|---|
| ★ | 01 | [Prompt Engineering: Techniques & Patterns](../../phases/11-llm-engineering/01-prompt-engineering/) | Build | 90 minutes | [read](../../phases/11-llm-engineering/01-prompt-engineering/docs/en.md) · [code](../../phases/11-llm-engineering/01-prompt-engineering/code/) · [quiz](../../phases/11-llm-engineering/01-prompt-engineering/quiz.json) |
| ★ | 02 | [Few-Shot, Chain-of-Thought, Tree-of-Thought](../../phases/11-llm-engineering/02-few-shot-cot/) | Build | 45 minutes | [read](../../phases/11-llm-engineering/02-few-shot-cot/docs/en.md) · [code](../../phases/11-llm-engineering/02-few-shot-cot/code/) · [quiz](../../phases/11-llm-engineering/02-few-shot-cot/quiz.json) |
| ★ | 03 | [Structured Outputs: JSON, Schema Validation, Constrained Decoding](../../phases/11-llm-engineering/03-structured-outputs/) | Build | 90 minutes | [read](../../phases/11-llm-engineering/03-structured-outputs/docs/en.md) · [code](../../phases/11-llm-engineering/03-structured-outputs/code/) · [quiz](../../phases/11-llm-engineering/03-structured-outputs/quiz.json) |
| ★ | 04 | [Embeddings & Vector Representations](../../phases/11-llm-engineering/04-embeddings/) | Build | 75 minutes | [read](../../phases/11-llm-engineering/04-embeddings/docs/en.md) · [code](../../phases/11-llm-engineering/04-embeddings/code/) · [quiz](../../phases/11-llm-engineering/04-embeddings/quiz.json) |
| ★ | 05 | [Context Engineering: Windows, Budgets, Memory, and Retrieval](../../phases/11-llm-engineering/05-context-engineering/) | Build | 90 minutes | [read](../../phases/11-llm-engineering/05-context-engineering/docs/en.md) · [code](../../phases/11-llm-engineering/05-context-engineering/code/) · [quiz](../../phases/11-llm-engineering/05-context-engineering/quiz.json) |
| ★ | 06 | [RAG (Retrieval-Augmented Generation)](../../phases/11-llm-engineering/06-rag/) | Build | 90 minutes | [read](../../phases/11-llm-engineering/06-rag/docs/en.md) · [code](../../phases/11-llm-engineering/06-rag/code/) · [quiz](../../phases/11-llm-engineering/06-rag/quiz.json) |
| ★ | 07 | [Advanced RAG (Chunking, Reranking, Hybrid Search)](../../phases/11-llm-engineering/07-advanced-rag/) | Build | 90 minutes | [read](../../phases/11-llm-engineering/07-advanced-rag/docs/en.md) · [code](../../phases/11-llm-engineering/07-advanced-rag/code/) · [quiz](../../phases/11-llm-engineering/07-advanced-rag/quiz.json) |
|  | 08 | [Fine-Tuning with LoRA & QLoRA](../../phases/11-llm-engineering/08-fine-tuning-lora/) | Build | 75 minutes | [read](../../phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md) · [code](../../phases/11-llm-engineering/08-fine-tuning-lora/code/) · [quiz](../../phases/11-llm-engineering/08-fine-tuning-lora/quiz.json) |
| ★ | 09 | [Function Calling & Tool Use](../../phases/11-llm-engineering/09-function-calling/) | Build | 75 minutes | [read](../../phases/11-llm-engineering/09-function-calling/docs/en.md) · [code](../../phases/11-llm-engineering/09-function-calling/code/) · [quiz](../../phases/11-llm-engineering/09-function-calling/quiz.json) |
| ★ | 10 | [Evaluation & Testing LLM Applications](../../phases/11-llm-engineering/10-evaluation/) | Build | 45 minutes | [read](../../phases/11-llm-engineering/10-evaluation/docs/en.md) · [code](../../phases/11-llm-engineering/10-evaluation/code/) · [quiz](../../phases/11-llm-engineering/10-evaluation/quiz.json) |
|  | 11 | [Caching, Rate Limiting & Cost Optimization](../../phases/11-llm-engineering/11-caching-cost/) | Build | 45 minutes | [read](../../phases/11-llm-engineering/11-caching-cost/docs/en.md) · [code](../../phases/11-llm-engineering/11-caching-cost/code/) · [quiz](../../phases/11-llm-engineering/11-caching-cost/quiz.json) |
| ★ | 12 | [Guardrails, Safety & Content Filtering](../../phases/11-llm-engineering/12-guardrails/) | Build | 45 minutes | [read](../../phases/11-llm-engineering/12-guardrails/docs/en.md) · [code](../../phases/11-llm-engineering/12-guardrails/code/) · [quiz](../../phases/11-llm-engineering/12-guardrails/quiz.json) |
| ★ | 13 | [Building a Production LLM Application](../../phases/11-llm-engineering/13-production-app/) | Build (Capstone) | 120 minutes | [read](../../phases/11-llm-engineering/13-production-app/docs/en.md) · [code](../../phases/11-llm-engineering/13-production-app/code/) · [quiz](../../phases/11-llm-engineering/13-production-app/quiz.json) |
|  | 14 | [Model Context Protocol (MCP)](../../phases/11-llm-engineering/14-model-context-protocol/) | Build | 75 minutes | [read](../../phases/11-llm-engineering/14-model-context-protocol/docs/en.md) · [code](../../phases/11-llm-engineering/14-model-context-protocol/code/) · [quiz](../../phases/11-llm-engineering/14-model-context-protocol/quiz.json) |
|  | 15 | [Prompt Caching and Context Caching](../../phases/11-llm-engineering/15-prompt-caching/) | Build | 60 minutes | [read](../../phases/11-llm-engineering/15-prompt-caching/docs/en.md) · [code](../../phases/11-llm-engineering/15-prompt-caching/code/) · [quiz](../../phases/11-llm-engineering/15-prompt-caching/quiz.json) |
|  | 16 | [Agent State Machines — Graphs, Nodes, Checkpoints](../../phases/11-llm-engineering/16-langgraph-state-machines/) | Build | 75 minutes | [read](../../phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md) · [code](../../phases/11-llm-engineering/16-langgraph-state-machines/code/) · [quiz](../../phases/11-llm-engineering/16-langgraph-state-machines/quiz.json) |
|  | 17 | [Agent Framework Tradeoffs — Graph, Role, and Actor Orchestration](../../phases/11-llm-engineering/17-agent-framework-tradeoffs/) | Learn | 45 minutes | [read](../../phases/11-llm-engineering/17-agent-framework-tradeoffs/docs/en.md) · [code](../../phases/11-llm-engineering/17-agent-framework-tradeoffs/code/) · [quiz](../../phases/11-llm-engineering/17-agent-framework-tradeoffs/quiz.json) |

<!-- LESSONS:END -->

**Related cheatsheets:** [Prompt engineering](../../cheatsheets/prompt-engineering.md) ·
[Context engineering](../../cheatsheets/context-engineering.md) ·
[RAG](../../cheatsheets/rag.md) ·
[RAG in production](../../cheatsheets/rag-production.md) ·
[LoRA fine-tuning](../../cheatsheets/lora-fine-tuning.md) ·
[LLM evaluation](../../cheatsheets/llm-evaluation.md) ·
[LLM cost and caching](../../cheatsheets/llm-cost-caching.md) ·
[Production LLM app](../../cheatsheets/production-llm-app.md)
