# Phase 17 · Infrastructure and production

> Serve models fast and cheap, roll changes out safely, and run AI like any other critical service.

[← Phase 16](16-multi-agent-and-swarms.md) · [Study guide](../README.md) · [Next: Phase 18 →](18-ethics-safety-alignment.md) · [Official phase page](../../phases/17-infrastructure-and-production/)

**Needs:** Phases 11 and 13. Phase 10 lessons 11 and 12 help. **Unlocks:** production capstones.

<!-- fast-track: 01 02 04 06 08 09 13 14 16 19 20 23 27 28 -->

## The big idea

Generating text has two phases with opposite needs. **Prefill** reads the
whole prompt at once and is limited by compute. **Decode** writes one token at
a time and is limited by memory bandwidth. Serving engines like vLLM win by
packing many requests together and managing the KV cache like virtual memory.
Around the engine sits normal production engineering: gateways, caching,
routing, observability, safe rollouts, security and cost control.

## Picture it

Inside one request:

```mermaid
flowchart LR
    R["Request arrives"] --> Q["Queue"] --> PF["Prefill<br/>read all prompt tokens at once<br/>sets time to first token"]
    PF --> KV[("KV cache")]
    KV --> DC["Decode<br/>one token per step<br/>sets time per output token"]
    DC --> KV
    DC --> S["Stream tokens to user"]
```

The production stack:

```mermaid
flowchart TB
    App["Your app"] --> GW["AI gateway<br/>keys, rate limits, fallbacks<br/>L19"]
    GW --> Cache{"Prompt or semantic cache<br/>L14"}
    Cache -- "miss" --> Router["Model router<br/>cheap model first<br/>L16"]
    Router --> API["Managed API<br/>L01, L02"]
    Router --> Self["Self-hosted engine<br/>vLLM, SGLang<br/>L04, L06, L28"]
    Self --> K8s["GPU autoscaling<br/>L03"]
    GW -. "traces, cost, quality" .-> Obs["Observability<br/>L13"]
```

Ship a change safely (L20, L21):

```mermaid
flowchart LR
    New["New model or prompt"] --> Sh["Shadow<br/>copy of live traffic,<br/>answers not shown"] --> Ca["Canary<br/>1% of users"] --> AB["A/B test<br/>measure the metric"] --> Full["100%"]
    Ca -- "error budget burned" --> RB["Roll back"]
```

The metrics that matter (L08):

```mermaid
flowchart LR
    TTFT["TTFT<br/>time to first token<br/>feels responsive?"] --- TPOT["TPOT<br/>time per output token<br/>reads smoothly?"] --- GP["Goodput<br/>requests per second<br/>that meet the SLO"] --- P99["p99 latency<br/>the slowest 1%"]
```

## Lesson map

```mermaid
flowchart TB
    subgraph A["Buy or host"]
        direction LR
        L01["01 Managed platforms"] --> L02["02 Economics"] --> L28["28 Engine selection"]
    end
    subgraph B["Serving engine internals"]
        direction LR
        L04["04 vLLM, PagedAttention"] --> L06["06 Prefix cache"] --> L17["17 Disaggregated prefill/decode"] --> L18["18 KV offloading"]
        L05["05 EAGLE-3"]
        L07["07 Hardware compile, FP8"]
        L09["09 Quantization"]
    end
    subgraph C["Scale and place"]
        direction LR
        L03["03 GPU autoscaling"] --> L10["10 Cold starts"] --> L11["11 Multi-region"]
        L12["12 Edge inference"]
    end
    subgraph D["Cost"]
        direction LR
        L14["14 Caching"] --> L15["15 Batch APIs"] --> L16["16 Routing"] --> L27["27 FinOps"]
    end
    subgraph E["Operate"]
        direction LR
        L08["08 Metrics"] --> L13["13 Observability"] --> L22["22 Load testing"]
        L19["19 Gateways"] --> L20["20 Canary"] --> L21["21 A/B tests"]
        L23["23 SRE"] --> L24["24 Chaos"]
        L25["25 Security"] --> L26["26 Compliance"]
        L29["29 Demo interfaces"]
    end
    A --> B --> C --> D --> E
```

## Key words

| Term | In one line |
|---|---|
| [Prefill](../../glossary/terms.md#prefill) | Processing the whole prompt before the first output token |
| [Decode phase](../../glossary/terms.md#decode-phase) | Generating output one token at a time |
| [Continuous batching](../../glossary/terms.md#continuous-batching) | Add and remove requests from a batch every step, not every batch |
| [Paged KV cache](../../glossary/terms.md#paged-kv-cache) | Store the KV cache in small pages so memory isn't wasted |
| [Prefix caching](../../glossary/terms.md#prefix-caching) | Reuse the KV cache for prompts that start the same way |
| [Disaggregated serving](../../glossary/terms.md#disaggregated-serving) | Run prefill and decode on separate GPUs |
| [Time to first token](../../glossary/terms.md#time-to-first-token-ttft) | How long until the user sees anything |
| [Goodput](../../glossary/terms.md#goodput) | Throughput that actually meets your latency target |
| [Model router](../../glossary/terms.md#model-router) | Send each request to the cheapest model that can handle it |
| [Semantic cache](../../glossary/terms.md#semantic-cache) | Reuse answers for questions that mean the same thing |
| [Canary release](../../glossary/terms.md#canary-release) | Give a change to a small slice of users first |
| [Service level objective](../../glossary/terms.md#service-level-objective-slo) | The reliability target you promise, like "p95 under 2 s" |
| [Error budget](../../glossary/terms.md#error-budget) | How much failure the SLO allows before you stop shipping |

## You know this phase when you can

- [ ] Explain why decode is memory-bound and prefill is compute-bound.
- [ ] Say how PagedAttention lets one GPU serve more users.
- [ ] Compute the monthly cost of a feature from tokens per request and traffic.
- [ ] Plan a canary rollout for a new prompt, with a rollback trigger.
- [ ] Explain why ordinary load tests give misleading numbers for LLM APIs.

## Lessons

<!-- LESSONS:START (generated by study-guide/scripts/build.py, do not edit) -->

29 lessons, ~31 h in total. ★ marks the fast track: 14 lessons, ~14 h.

| | # | Lesson | Type | Time | Open |
|---|---|---|---|---|---|
| ★ | 01 | [Managed LLM Platforms — Bedrock, Vertex AI, Azure OpenAI](../../phases/17-infrastructure-and-production/01-managed-llm-platforms/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/01-managed-llm-platforms/docs/en.md) · [code](../../phases/17-infrastructure-and-production/01-managed-llm-platforms/code/) · [quiz](../../phases/17-infrastructure-and-production/01-managed-llm-platforms/quiz.json) |
| ★ | 02 | [Inference Platform Economics — Fireworks, Together, Baseten, Modal, Replicate, Anyscale](../../phases/17-infrastructure-and-production/02-inference-platform-economics/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/02-inference-platform-economics/docs/en.md) · [code](../../phases/17-infrastructure-and-production/02-inference-platform-economics/code/) · [quiz](../../phases/17-infrastructure-and-production/02-inference-platform-economics/quiz.json) |
|  | 03 | [GPU Autoscaling on Kubernetes — Karpenter, KAI Scheduler, Gang Scheduling](../../phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/) | Learn | 75 minutes | [read](../../phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/docs/en.md) · [code](../../phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/code/) · [quiz](../../phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/quiz.json) |
| ★ | 04 | [Serving Engine Internals — PagedAttention, Continuous Batching, Chunked Prefill](../../phases/17-infrastructure-and-production/04-vllm-serving-internals/) | Learn | 75 minutes | [read](../../phases/17-infrastructure-and-production/04-vllm-serving-internals/docs/en.md) · [code](../../phases/17-infrastructure-and-production/04-vllm-serving-internals/code/) · [quiz](../../phases/17-infrastructure-and-production/04-vllm-serving-internals/quiz.json) |
|  | 05 | [EAGLE-3 Speculative Decoding in Production](../../phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/docs/en.md) · [code](../../phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/) · [quiz](../../phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/quiz.json) |
| ★ | 06 | [Prefix-Cache Serving — RadixAttention and KV Reuse](../../phases/17-infrastructure-and-production/06-sglang-radixattention/) | Learn | 75 minutes | [read](../../phases/17-infrastructure-and-production/06-sglang-radixattention/docs/en.md) · [code](../../phases/17-infrastructure-and-production/06-sglang-radixattention/code/) · [quiz](../../phases/17-infrastructure-and-production/06-sglang-radixattention/quiz.json) |
|  | 07 | [Hardware-Specialized Inference Compilation — FP8 and NVFP4 on Blackwell](../../phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/) | Learn | 75 minutes | [read](../../phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/docs/en.md) · [code](../../phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/code/) · [quiz](../../phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/quiz.json) |
| ★ | 08 | [Inference Metrics — TTFT, TPOT, ITL, Goodput, P99](../../phases/17-infrastructure-and-production/08-inference-metrics-goodput/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/08-inference-metrics-goodput/docs/en.md) · [code](../../phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/) · [quiz](../../phases/17-infrastructure-and-production/08-inference-metrics-goodput/quiz.json) |
| ★ | 09 | [Production Quantization — AWQ, GPTQ, GGUF K-quants, FP8, MXFP4/NVFP4](../../phases/17-infrastructure-and-production/09-production-quantization/) | Learn | 75 minutes | [read](../../phases/17-infrastructure-and-production/09-production-quantization/docs/en.md) · [code](../../phases/17-infrastructure-and-production/09-production-quantization/code/) · [quiz](../../phases/17-infrastructure-and-production/09-production-quantization/quiz.json) |
|  | 10 | [Cold Start Mitigation for Serverless LLMs](../../phases/17-infrastructure-and-production/10-cold-start-mitigation/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/10-cold-start-mitigation/docs/en.md) · [code](../../phases/17-infrastructure-and-production/10-cold-start-mitigation/code/) · [quiz](../../phases/17-infrastructure-and-production/10-cold-start-mitigation/quiz.json) |
|  | 11 | [Multi-Region LLM Serving and KV Cache Locality](../../phases/17-infrastructure-and-production/11-multi-region-kv-locality/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md) · [code](../../phases/17-infrastructure-and-production/11-multi-region-kv-locality/code/) · [quiz](../../phases/17-infrastructure-and-production/11-multi-region-kv-locality/quiz.json) |
|  | 12 | [Edge Inference — Apple Neural Engine, Qualcomm Hexagon, WebGPU/WebLLM, Jetson](../../phases/17-infrastructure-and-production/12-edge-inference/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/12-edge-inference/docs/en.md) · [code](../../phases/17-infrastructure-and-production/12-edge-inference/code/) · [quiz](../../phases/17-infrastructure-and-production/12-edge-inference/quiz.json) |
| ★ | 13 | [LLM Observability Stack Selection](../../phases/17-infrastructure-and-production/13-llm-observability/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/13-llm-observability/docs/en.md) · [code](../../phases/17-infrastructure-and-production/13-llm-observability/code/) · [quiz](../../phases/17-infrastructure-and-production/13-llm-observability/quiz.json) |
| ★ | 14 | [Prompt Caching and Semantic Caching Economics](../../phases/17-infrastructure-and-production/14-prompt-semantic-caching/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/14-prompt-semantic-caching/docs/en.md) · [code](../../phases/17-infrastructure-and-production/14-prompt-semantic-caching/code/) · [quiz](../../phases/17-infrastructure-and-production/14-prompt-semantic-caching/quiz.json) |
|  | 15 | [Batch APIs — the 50% Discount as Industry Standard](../../phases/17-infrastructure-and-production/15-batch-apis/) | Learn | 45 minutes | [read](../../phases/17-infrastructure-and-production/15-batch-apis/docs/en.md) · [code](../../phases/17-infrastructure-and-production/15-batch-apis/code/) · [quiz](../../phases/17-infrastructure-and-production/15-batch-apis/quiz.json) |
| ★ | 16 | [Model Routing as a Cost-Reduction Primitive](../../phases/17-infrastructure-and-production/16-model-routing/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/16-model-routing/docs/en.md) · [code](../../phases/17-infrastructure-and-production/16-model-routing/code/) · [quiz](../../phases/17-infrastructure-and-production/16-model-routing/quiz.json) |
|  | 17 | [Disaggregated Prefill/Decode — NVIDIA Dynamo and llm-d](../../phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/) | Learn | 75 minutes | [read](../../phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md) · [code](../../phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/code/) · [quiz](../../phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/quiz.json) |
|  | 18 | [Production Serving Stack — KV Offloading and Cache-Aware Routing](../../phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md) · [code](../../phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/code/) · [quiz](../../phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/quiz.json) |
| ★ | 19 | [AI Gateways — LiteLLM, Portkey, Kong AI Gateway, Bifrost](../../phases/17-infrastructure-and-production/19-ai-gateways/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/19-ai-gateways/docs/en.md) · [code](../../phases/17-infrastructure-and-production/19-ai-gateways/code/) · [quiz](../../phases/17-infrastructure-and-production/19-ai-gateways/quiz.json) |
| ★ | 20 | [Shadow Traffic, Canary Rollout, and Progressive Deployment for LLMs](../../phases/17-infrastructure-and-production/20-shadow-canary-progressive/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md) · [code](../../phases/17-infrastructure-and-production/20-shadow-canary-progressive/code/) · [quiz](../../phases/17-infrastructure-and-production/20-shadow-canary-progressive/quiz.json) |
|  | 21 | [A/B Testing LLM Features — GrowthBook, Statsig, and the Vibes Problem](../../phases/17-infrastructure-and-production/21-ab-testing-llm-features/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/21-ab-testing-llm-features/docs/en.md) · [code](../../phases/17-infrastructure-and-production/21-ab-testing-llm-features/code/) · [quiz](../../phases/17-infrastructure-and-production/21-ab-testing-llm-features/quiz.json) |
|  | 22 | [Load Testing LLM APIs — Why k6 and Locust Lie](../../phases/17-infrastructure-and-production/22-load-testing-llm-apis/) | Build | 75 minutes | [read](../../phases/17-infrastructure-and-production/22-load-testing-llm-apis/docs/en.md) · [code](../../phases/17-infrastructure-and-production/22-load-testing-llm-apis/code/) · [quiz](../../phases/17-infrastructure-and-production/22-load-testing-llm-apis/quiz.json) |
| ★ | 23 | [SRE for AI — Multi-Agent Incident Response, Runbooks, Predictive Detection](../../phases/17-infrastructure-and-production/23-sre-for-ai/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md) · [code](../../phases/17-infrastructure-and-production/23-sre-for-ai/code/) · [quiz](../../phases/17-infrastructure-and-production/23-sre-for-ai/quiz.json) |
|  | 24 | [Chaos Engineering for LLM Production](../../phases/17-infrastructure-and-production/24-chaos-engineering-llm/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/24-chaos-engineering-llm/docs/en.md) · [code](../../phases/17-infrastructure-and-production/24-chaos-engineering-llm/code/) · [quiz](../../phases/17-infrastructure-and-production/24-chaos-engineering-llm/quiz.json) |
|  | 25 | [Security — Secrets, API Key Rotation, Audit Logs, Guardrails](../../phases/17-infrastructure-and-production/25-security-secrets-audit/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md) · [code](../../phases/17-infrastructure-and-production/25-security-secrets-audit/code/) · [quiz](../../phases/17-infrastructure-and-production/25-security-secrets-audit/quiz.json) |
|  | 26 | [Compliance — SOC 2, HIPAA, GDPR, PCI-DSS, EU AI Act, ISO 42001](../../phases/17-infrastructure-and-production/26-compliance-frameworks/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/26-compliance-frameworks/docs/en.md) · [code](../../phases/17-infrastructure-and-production/26-compliance-frameworks/code/) · [quiz](../../phases/17-infrastructure-and-production/26-compliance-frameworks/quiz.json) |
| ★ | 27 | [FinOps for LLMs — Unit Economics and Multi-Tenant Attribution](../../phases/17-infrastructure-and-production/27-finops-llms/) | Learn | 60 minutes | [read](../../phases/17-infrastructure-and-production/27-finops-llms/docs/en.md) · [code](../../phases/17-infrastructure-and-production/27-finops-llms/code/) · [quiz](../../phases/17-infrastructure-and-production/27-finops-llms/quiz.json) |
| ★ | 28 | [Self-Hosted Serving Selection — Matching Engine to Hardware and Scale](../../phases/17-infrastructure-and-production/28-self-hosted-serving-selection/) | Learn | 45 minutes | [read](../../phases/17-infrastructure-and-production/28-self-hosted-serving-selection/docs/en.md) · [code](../../phases/17-infrastructure-and-production/28-self-hosted-serving-selection/code/) · [quiz](../../phases/17-infrastructure-and-production/28-self-hosted-serving-selection/quiz.json) |
|  | 29 | [Model Demo Interfaces — From a Function to a Shareable App](../../phases/17-infrastructure-and-production/29-model-demo-interfaces/) | Build | 90 minutes | [read](../../phases/17-infrastructure-and-production/29-model-demo-interfaces/docs/en.md) · [code](../../phases/17-infrastructure-and-production/29-model-demo-interfaces/code/) · [quiz](../../phases/17-infrastructure-and-production/29-model-demo-interfaces/quiz.json) |

<!-- LESSONS:END -->

**Related cheatsheets:** [Serving engines compared](../../cheatsheets/serving-engines-compared.md) ·
[vLLM serving](../../cheatsheets/vllm-serving.md) ·
[LLM routing and gateways](../../cheatsheets/llm-routing-gateways.md) ·
[Inference load testing](../../cheatsheets/inference-load-testing.md) ·
[Progressive delivery](../../cheatsheets/progressive-delivery.md) ·
[SRE for AI](../../cheatsheets/sre-for-ai.md) ·
[Security and compliance](../../cheatsheets/security-compliance.md)
