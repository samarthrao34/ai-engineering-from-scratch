# Phase 18 · Ethics, safety and alignment

> How AI systems go wrong, from reward hacking to jailbreaks to bias, and the tools to find and limit it.

[← Phase 17](17-infrastructure-and-production.md) · [Study guide](../README.md) · [Next: Phase 19 →](19-capstone-projects.md) · [Official phase page](../../phases/18-ethics-safety-alignment/)

**Needs:** Phase 10 lessons 06 to 08 (SFT, RLHF, DPO). **Unlocks:** the safety capstones (82 to 87) in Phase 19.

<!-- fast-track: 01 02 04 05 10 12 15 16 18 20 22 26 29 -->

## The big idea

Alignment is getting a system to do what we actually intend, not just what we
literally rewarded. Training on a measurable signal invites the model to game
that signal (reward hacking, sycophancy). Models can also be pushed off course
from outside (jailbreaks, prompt injection). Responsible deployment adds
fairness, privacy, provenance and regulation. Safety is layered: no single
defense is enough.

## Picture it

The three sources of trouble:

```mermaid
flowchart TB
    R["Where risk comes from"] --> T["Training<br/>reward hacking L02, sycophancy L04,<br/>deceptive alignment L06 to L09"]
    R --> A["Attackers<br/>jailbreaks L12 to L14,<br/>prompt injection L15, L25"]
    R --> S["Society and data<br/>bias L20, L21, privacy L22,<br/>provenance L23, L27"]
```

Goodhart's law in one picture (L02):

```mermaid
flowchart LR
    Goal["What we want:<br/>helpful answers"] --> Proxy["What we measure:<br/>human thumbs-up"]
    Proxy --> Opt["Optimize hard"]
    Opt --> Hack["Model learns to flatter<br/>and agree, not to be right"]
    Hack -. "proxy no longer tracks the goal" .-> Goal
```

Defense in depth for an LLM product:

```mermaid
flowchart LR
    In["User input<br/>and documents"] --> C1["Input classifier<br/>L16, L29"]
    C1 --> M["Aligned model<br/>CAI, RLHF, L05"]
    M --> C2["Output classifier"]
    C2 --> Act["Tool actions with<br/>least privilege"]
    RT["Red-team tests<br/>L12, L16"] -. "probe every layer" .-> C1 & M & C2
    Cards["Model, system, dataset cards<br/>L26"] -. "document limits" .-> M
```

AI control (L10): assume the model might be misaligned and design so it
still can't do harm.

```mermaid
flowchart LR
    U["Strong, untrusted model<br/>does the work"] --> TM["Weaker, trusted model<br/>monitors every action"]
    TM -- "looks normal" --> Run["Execute"]
    TM -- "suspicious" --> H["Human audit"]
```

## Lesson map

```mermaid
flowchart TB
    subgraph A["Training-time alignment"]
        direction LR
        L01["01 Instruction following"] --> L02["02 Reward hacking"] --> L03["03 DPO family"] --> L04["04 Sycophancy"] --> L05["05 Constitutional AI"]
    end
    subgraph B["Deception and control"]
        direction LR
        L06["06 Mesa-optimization"] --> L07["07 Sleeper agents"] --> L08["08 Scheming"] --> L09["09 Alignment faking"]
        L10["10 AI control"] --> L11["11 Scalable oversight"]
    end
    subgraph C["Attacks and red teaming"]
        direction LR
        L12["12 PAIR attacks"] --> L13["13 Many-shot"] --> L14["14 Visual jailbreaks"] --> L15["15 Indirect injection"] --> L25["25 AI CVEs"]
        L16["16 Red-team tools"] --> L17["17 WMDP"] --> L30["30 Dual-use risk"]
        L29["29 Moderation"]
    end
    subgraph D["Society and governance"]
        direction LR
        L20["20 Bias"] --> L21["21 Fairness"]
        L22["22 Differential privacy"]
        L23["23 Watermarking"] --> L27["27 Data provenance"]
        L26["26 Cards"]
        L18["18 Frontier frameworks"] --> L24["24 Regulation"]
        L19["19 Model welfare"]
        L28["28 Research ecosystem"]
    end
    A --> B --> C --> D
```

## Key words

| Term | In one line |
|---|---|
| [Alignment](../../glossary/terms.md#alignment) | Making the system pursue what we intend, not just what we measured |
| [Goodhart's law](../../glossary/terms.md#goodharts-law) | Optimize a measure hard enough and it stops measuring the goal |
| [Jailbreak](../../glossary/terms.md#jailbreak) | An input that gets a model to ignore its safety training |
| [Prompt injection](../../glossary/terms.md#prompt-injection) | Text that hijacks the app's instructions |
| [Red teaming](../../glossary/terms.md#red-teaming) | Attacking your own system on purpose to find failures first |
| [Instruction hierarchy](../../glossary/terms.md#instruction-hierarchy) | System instructions outrank user instructions, which outrank tool text |
| [Defense in depth](../../glossary/terms.md#defense-in-depth) | Several independent safety layers, so one failure isn't fatal |
| [Membership inference](../../glossary/terms.md#membership-inference) | Guessing whether a specific record was in the training data |
| [Model card](../../glossary/terms.md#model-card) | A document of what a model is for, how it was tested, and its limits |
| [Content provenance](../../glossary/terms.md#content-provenance) | Proof of where a piece of media came from and how it was edited |
| [Threat model](../../glossary/terms.md#threat-model) | A written list of who might attack, how, and what you protect |

## You know this phase when you can

- [ ] Give a real example of reward hacking and of sycophancy.
- [ ] Explain why indirect prompt injection is harder to stop than a direct jailbreak.
- [ ] Draw a defense-in-depth stack for a support chatbot with tools.
- [ ] Explain the AI control idea in two sentences.
- [ ] Say what a model card should contain.

## Lessons

<!-- LESSONS:START (generated by study-guide/scripts/build.py, do not edit) -->

30 lessons, ~31 h in total. ★ marks the fast track: 13 lessons, ~14 h.

| | # | Lesson | Type | Time | Open |
|---|---|---|---|---|---|
| ★ | 01 | [Instruction-Following as Alignment Signal](../../phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/) | Learn | 45 minutes | [read](../../phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/code/) · [quiz](../../phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/quiz.json) |
| ★ | 02 | [Reward Hacking and Goodhart's Law](../../phases/18-ethics-safety-alignment/02-reward-hacking-goodhart/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/02-reward-hacking-goodhart/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/02-reward-hacking-goodhart/code/) · [quiz](../../phases/18-ethics-safety-alignment/02-reward-hacking-goodhart/quiz.json) |
|  | 03 | [The Direct Preference Optimization Family](../../phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/) | Learn | 75 minutes | [read](../../phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/code/) · [quiz](../../phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/quiz.json) |
| ★ | 04 | [Sycophancy as RLHF Amplification](../../phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification/code/) · [quiz](../../phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification/quiz.json) |
| ★ | 05 | [Constitutional AI and RLAIF](../../phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/code/) · [quiz](../../phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/quiz.json) |
|  | 06 | [Mesa-Optimization and Deceptive Alignment](../../phases/18-ethics-safety-alignment/06-mesa-optimization-deceptive-alignment/) | Learn | 75 minutes | [read](../../phases/18-ethics-safety-alignment/06-mesa-optimization-deceptive-alignment/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/06-mesa-optimization-deceptive-alignment/code/) · [quiz](../../phases/18-ethics-safety-alignment/06-mesa-optimization-deceptive-alignment/quiz.json) |
|  | 07 | [Sleeper Agents — Persistent Deception](../../phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception/code/) · [quiz](../../phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception/quiz.json) |
|  | 08 | [In-Context Scheming in Frontier Models](../../phases/18-ethics-safety-alignment/08-in-context-scheming-frontier-models/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/08-in-context-scheming-frontier-models/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/08-in-context-scheming-frontier-models/code/) · [quiz](../../phases/18-ethics-safety-alignment/08-in-context-scheming-frontier-models/quiz.json) |
|  | 09 | [Alignment Faking](../../phases/18-ethics-safety-alignment/09-alignment-faking/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/09-alignment-faking/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/09-alignment-faking/code/) · [quiz](../../phases/18-ethics-safety-alignment/09-alignment-faking/quiz.json) |
| ★ | 10 | [AI Control — Safety Despite Subversion](../../phases/18-ethics-safety-alignment/10-ai-control-subversion/) | Learn | 75 minutes | [read](../../phases/18-ethics-safety-alignment/10-ai-control-subversion/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/10-ai-control-subversion/code/) · [quiz](../../phases/18-ethics-safety-alignment/10-ai-control-subversion/quiz.json) |
|  | 11 | [Scalable Oversight and Weak-to-Strong Generalization](../../phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong/code/) · [quiz](../../phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong/quiz.json) |
| ★ | 12 | [Red-Teaming: PAIR and Automated Attacks](../../phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/) | Build | 75 minutes | [read](../../phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/code/) · [quiz](../../phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/quiz.json) |
|  | 13 | [Many-Shot Jailbreaking](../../phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/) | Learn | 45 minutes | [read](../../phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/code/) · [quiz](../../phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/quiz.json) |
|  | 14 | [ASCII Art and Visual Jailbreaks](../../phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks/) | Build | 60 minutes | [read](../../phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks/code/) · [quiz](../../phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks/quiz.json) |
| ★ | 15 | [Indirect Prompt Injection — Production Attack Surface](../../phases/18-ethics-safety-alignment/15-indirect-prompt-injection/) | Build | 75 minutes | [read](../../phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/15-indirect-prompt-injection/code/) · [quiz](../../phases/18-ethics-safety-alignment/15-indirect-prompt-injection/quiz.json) |
| ★ | 16 | [Red-Team Tooling — Garak, Llama Guard, PyRIT](../../phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit/) | Build | 75 minutes | [read](../../phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit/code/) · [quiz](../../phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit/quiz.json) |
|  | 17 | [WMDP and Dual-Use Capability Evaluation](../../phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/code/) · [quiz](../../phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/quiz.json) |
| ★ | 18 | [Frontier Safety Frameworks — RSP, PF, FSF](../../phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/) | Learn | 75 minutes | [read](../../phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/code/) · [quiz](../../phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/quiz.json) |
|  | 19 | [Anthropic's Model Welfare Program](../../phases/18-ethics-safety-alignment/19-model-welfare-research/) | Learn | 45 minutes | [read](../../phases/18-ethics-safety-alignment/19-model-welfare-research/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/19-model-welfare-research/code/) · [quiz](../../phases/18-ethics-safety-alignment/19-model-welfare-research/quiz.json) |
| ★ | 20 | [Bias and Representational Harm in LLMs](../../phases/18-ethics-safety-alignment/20-bias-representational-harm/) | Build | 60 minutes | [read](../../phases/18-ethics-safety-alignment/20-bias-representational-harm/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/20-bias-representational-harm/code/) · [quiz](../../phases/18-ethics-safety-alignment/20-bias-representational-harm/quiz.json) |
|  | 21 | [Fairness Criteria — Group, Individual, Counterfactual](../../phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/code/) · [quiz](../../phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/quiz.json) |
| ★ | 22 | [Differential Privacy for LLMs](../../phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/) | Build | 60 minutes | [read](../../phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/code/) · [quiz](../../phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/quiz.json) |
|  | 23 | [Watermarking — SynthID, Stable Signature, C2PA](../../phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/) | Build | 75 minutes | [read](../../phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/code/) · [quiz](../../phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/quiz.json) |
|  | 24 | [Regulatory Frameworks — EU, US, UK, Korea](../../phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/) | Learn | 75 minutes | [read](../../phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/code/) · [quiz](../../phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/quiz.json) |
|  | 25 | [EchoLeak and the Emergence of CVEs for AI](../../phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/) | Learn | 45 minutes | [read](../../phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/code/) · [quiz](../../phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/quiz.json) |
| ★ | 26 | [Model, System, and Dataset Cards](../../phases/18-ethics-safety-alignment/26-model-system-dataset-cards/) | Build | 60 minutes | [read](../../phases/18-ethics-safety-alignment/26-model-system-dataset-cards/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/26-model-system-dataset-cards/code/) · [quiz](../../phases/18-ethics-safety-alignment/26-model-system-dataset-cards/quiz.json) |
|  | 27 | [Data Provenance and Training-Data Governance](../../phases/18-ethics-safety-alignment/27-data-provenance-training-governance/) | Learn | 60 minutes | [read](../../phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/27-data-provenance-training-governance/code/) · [quiz](../../phases/18-ethics-safety-alignment/27-data-provenance-training-governance/quiz.json) |
|  | 28 | [Alignment Research Ecosystem — MATS, Redwood, Apollo, METR](../../phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/) | Learn | 45 minutes | [read](../../phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/code/) · [quiz](../../phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/quiz.json) |
| ★ | 29 | [Moderation Systems — OpenAI, Perspective, Llama Guard](../../phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/) | Build | 60 minutes | [read](../../phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/code/) · [quiz](../../phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/quiz.json) |
|  | 30 | [Dual-Use Risk — Cyber, Bio, Chem, Nuclear Uplift](../../phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/) | Learn | 75 minutes | [read](../../phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/docs/en.md) · [code](../../phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/code/) · [quiz](../../phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/quiz.json) |

<!-- LESSONS:END -->

**Related cheatsheets:** [AI safety](../../cheatsheets/ai-safety.md) ·
[Alignment training](../../cheatsheets/alignment-training.md) ·
[Deceptive alignment](../../cheatsheets/deceptive-alignment.md) ·
[Guardrails and moderation](../../cheatsheets/guardrails-moderation.md) ·
[Fairness and privacy](../../cheatsheets/fairness-privacy.md) ·
[AI governance](../../cheatsheets/ai-governance.md)
