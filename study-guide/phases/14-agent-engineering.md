# Phase 14 · Agent engineering

> Build agents that work: the loop, memory, planning, frameworks, evaluation, and the workbench that makes them reliable.

[← Phase 13](13-tools-and-protocols.md) · [Study guide](../README.md) · [Next: Phase 15 →](15-autonomous-systems.md) · [Official phase page](../../phases/14-agent-engineering/)

**Needs:** Phases 11 and 13. **Unlocks:** Phases 15, 16 and most capstones.

<!-- fast-track: 01 02 03 06 07 12 13 19 26 27 28 30 31 32 37 38 39 -->

This is the largest phase. It has four parts: agent patterns (01 to 18),
measuring and securing agents (19 to 30), the agent workbench (31 to 42), and
shaping the work before you build (43 to 54).

## The big idea

An agent is an LLM in a loop: look at the situation, decide, call a tool, see
the result, repeat until done. The loop is easy. Reliability is hard. Most
failures come not from the model being "dumb" but from what surrounds it:
unclear instructions, missing context, no way to check its own work. So the
second half of the phase builds the **workbench**: instructions, memory,
scope, feedback, verification gates and a separate reviewer.

## Picture it

The agent loop (L01):

```mermaid
flowchart LR
    G["Goal"] --> O["Observe<br/>context, memory, last result"]
    O --> T["Think<br/>LLM decides next step"]
    T --> D{"Done?"}
    D -- "no" --> A["Act<br/>call a tool"] --> R["Result"] --> O
    D -- "yes" --> F["Final answer"]
    B["Budget and step limit"] -. "stop if exceeded" .-> T
```

Pick the simplest pattern that works (L12, L28):

```mermaid
flowchart TD
    Q{"Can you write the steps<br/>in advance?"} -- "yes" --> W["Workflow<br/>prompt chain, router, parallel"]
    Q -- "no" --> Q2{"One agent with tools<br/>is enough?"}
    Q2 -- "yes" --> SA["Single agent loop"]
    Q2 -- "no" --> MA["Orchestrator and workers<br/>Phase 16"]
```

Memory, like a computer (L07 to L09):

```mermaid
flowchart LR
    CW["Context window<br/>like RAM: small, fast"] <-- "page in and out" --> LT["Long-term store<br/>like disk: vector, graph, key-value"]
    CW --> Core["Core memory blocks<br/>always kept: user, task"]
    Sleep["Sleep-time compute<br/>tidy memory between sessions"] --> LT
```

The agent workbench (L31 to L42): everything around the model that makes it reliable.

```mermaid
flowchart TB
    subgraph WB["Workbench"]
        I["Instructions as constraints<br/>L33"] --> Init["Init scripts<br/>L35"]
        Init --> Sc["Scope contract<br/>L36"]
        Sc --> Loop["Agent works"]
        Loop --> FB["Runtime feedback<br/>tests, linters L37"]
        FB --> Loop
        Loop --> VG["Verification gates<br/>L38"]
        VG --> RV["Separate reviewer agent<br/>L39"]
        RV -- "rejected" --> Loop
        Mem["Repo memory and state<br/>L34"] <--> Loop
        RV -- "approved" --> HO["Handoff notes for next session<br/>L40"]
    end
```

## Lesson map

```mermaid
flowchart TB
    subgraph A["Part 1: Patterns, 01 to 18"]
        direction LR
        A1["01 Loop · 02 Plan-execute<br/>03 Reflexion · 04 Tree search<br/>05 Self-refine · 06 Tools"]
        A2["07 to 10 Memory and skills<br/>11 Planning"]
        A3["12 Simple workflows · 13 Graphs<br/>14 Actors · 15 Role crews<br/>16 to 18 SDKs and runtimes"]
        A1 --> A2 --> A3
    end
    subgraph B["Part 2: Measure and secure, 19 to 30"]
        direction LR
        B1["19, 20 Benchmarks<br/>21 Computer use · 22 Voice"]
        B2["23, 24 Observability<br/>25 Debate"]
        B3["26 Failure modes<br/>27 Prompt injection<br/>28 Orchestration<br/>29 Runtimes · 30 Eval-driven dev"]
        B1 --> B2 --> B3
    end
    subgraph C["Part 3: Workbench, 31 to 42"]
        direction LR
        C1["31 Why models fail · 32 Minimal workbench<br/>33 Instructions · 34 Memory<br/>35 Init · 36 Scope"]
        C2["37 Feedback · 38 Gates<br/>39 Reviewer · 40 Handoff<br/>41 Real repo · 42 Capstone"]
        C1 --> C2
    end
    subgraph D["Part 4: Shape the work, 43 to 54"]
        direction LR
        D1["43 Frame the task · 44 Plan from evidence<br/>45 Delegate · 46 Corrections become system fixes"]
        D2["47 Outcomes first · 48 Real workflow<br/>49 Riskiest assumption · 50 Smallest slice<br/>51 Specs · 52 Metrics · 53 Prototype or production<br/>54 Feedback ratchet"]
        D1 --> D2
    end
    A --> B --> C --> D
```

## Key words

| Term | In one line |
|---|---|
| [Agent](../../glossary/terms.md#agent) | An LLM that chooses its own next steps and tools in a loop |
| [ReAct](../../glossary/terms.md#react) | Interleave reasoning text and tool actions in one loop |
| [Planning](../../glossary/terms.md#planning) | Writing the steps before doing them |
| [Agent memory](../../glossary/terms.md#agent-memory) | What the agent keeps between steps or sessions |
| [Agent harness](../../glossary/terms.md#agent-harness) | The program that runs the loop, tools, limits and logging |
| [Orchestration](../../glossary/terms.md#orchestration) | Coordinating several steps or agents |
| [Termination condition](../../glossary/terms.md#termination-condition) | The rule for when the agent must stop |
| [Scope contract](../../glossary/terms.md#scope-contract) | A written boundary of what the agent may and may not change |
| [Verification gate](../../glossary/terms.md#verification-gate) | A check that must pass before work counts as done |
| [Reviewer agent](../../glossary/terms.md#reviewer-agent) | A second agent that grades the first one's work |
| [Indirect prompt injection](../../glossary/terms.md#indirect-prompt-injection) | Malicious instructions hidden in a web page or file the agent reads |
| [Durable execution](../../glossary/terms.md#durable-execution) | Saving progress so a crashed agent resumes instead of restarting |
| [Observability](../../glossary/terms.md#observability) | Being able to see what the agent did and why, from its traces |

## You know this phase when you can

- [ ] Write a 30-line agent loop with a step limit, from memory.
- [ ] Choose workflow versus agent for three example tasks.
- [ ] Name five ways agents fail and the workbench piece that catches each.
- [ ] Explain why the builder and the reviewer should be separate.
- [ ] Write a scope contract and verification gate for a "fix this bug" task.

## Lessons

<!-- LESSONS:START (generated by study-guide/scripts/build.py, do not edit) -->

54 lessons, ~57 h in total. ★ marks the fast track: 17 lessons, ~17 h.

| | # | Lesson | Type | Time | Open |
|---|---|---|---|---|---|
| ★ | 01 | [The Agent Loop: Observe, Think, Act](../../phases/14-agent-engineering/01-the-agent-loop/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/01-the-agent-loop/docs/en.md) · [code](../../phases/14-agent-engineering/01-the-agent-loop/code/) · [quiz](../../phases/14-agent-engineering/01-the-agent-loop/quiz.json) |
| ★ | 02 | [ReWOO and Plan-and-Execute: Decoupled Planning](../../phases/14-agent-engineering/02-rewoo-plan-and-execute/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/02-rewoo-plan-and-execute/docs/en.md) · [code](../../phases/14-agent-engineering/02-rewoo-plan-and-execute/code/) · [quiz](../../phases/14-agent-engineering/02-rewoo-plan-and-execute/quiz.json) |
| ★ | 03 | [Reflexion: Verbal Reinforcement Learning](../../phases/14-agent-engineering/03-reflexion-verbal-rl/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/03-reflexion-verbal-rl/docs/en.md) · [code](../../phases/14-agent-engineering/03-reflexion-verbal-rl/code/) · [quiz](../../phases/14-agent-engineering/03-reflexion-verbal-rl/quiz.json) |
|  | 04 | [Tree of Thoughts and LATS: Deliberate Search](../../phases/14-agent-engineering/04-tree-of-thoughts-lats/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/04-tree-of-thoughts-lats/docs/en.md) · [code](../../phases/14-agent-engineering/04-tree-of-thoughts-lats/code/) · [quiz](../../phases/14-agent-engineering/04-tree-of-thoughts-lats/quiz.json) |
|  | 05 | [Self-Refine and CRITIC: Iterative Output Improvement](../../phases/14-agent-engineering/05-self-refine-and-critic/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/05-self-refine-and-critic/docs/en.md) · [code](../../phases/14-agent-engineering/05-self-refine-and-critic/code/) · [quiz](../../phases/14-agent-engineering/05-self-refine-and-critic/quiz.json) |
| ★ | 06 | [Tool Use and Function Calling](../../phases/14-agent-engineering/06-tool-use-and-function-calling/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md) · [code](../../phases/14-agent-engineering/06-tool-use-and-function-calling/code/) · [quiz](../../phases/14-agent-engineering/06-tool-use-and-function-calling/quiz.json) |
| ★ | 07 | [Agent Memory — Virtual Context and Memory Paging](../../phases/14-agent-engineering/07-memory-virtual-context-memgpt/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/07-memory-virtual-context-memgpt/docs/en.md) · [code](../../phases/14-agent-engineering/07-memory-virtual-context-memgpt/code/) · [quiz](../../phases/14-agent-engineering/07-memory-virtual-context-memgpt/quiz.json) |
|  | 08 | [Memory Blocks and Sleep-Time Compute](../../phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/docs/en.md) · [code](../../phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/code/) · [quiz](../../phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/quiz.json) |
|  | 09 | [Hybrid Memory: Vector + Graph + KV](../../phases/14-agent-engineering/09-hybrid-memory-mem0/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md) · [code](../../phases/14-agent-engineering/09-hybrid-memory-mem0/code/) · [quiz](../../phases/14-agent-engineering/09-hybrid-memory-mem0/quiz.json) |
|  | 10 | [Skill Libraries and Lifelong Learning (Voyager)](../../phases/14-agent-engineering/10-skill-libraries-voyager/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md) · [code](../../phases/14-agent-engineering/10-skill-libraries-voyager/code/) · [quiz](../../phases/14-agent-engineering/10-skill-libraries-voyager/quiz.json) |
|  | 11 | [Planning with HTN and Evolutionary Search](../../phases/14-agent-engineering/11-planning-htn-and-evolutionary/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md) · [code](../../phases/14-agent-engineering/11-planning-htn-and-evolutionary/code/) · [quiz](../../phases/14-agent-engineering/11-planning-htn-and-evolutionary/quiz.json) |
| ★ | 12 | [Anthropic's Workflow Patterns: Simple Over Complex](../../phases/14-agent-engineering/12-anthropic-workflow-patterns/) | Learn + Build | 60 minutes | [read](../../phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md) · [code](../../phases/14-agent-engineering/12-anthropic-workflow-patterns/code/) · [quiz](../../phases/14-agent-engineering/12-anthropic-workflow-patterns/quiz.json) |
| ★ | 13 | [Stateful Graph Orchestration — Durable Execution and Checkpoints](../../phases/14-agent-engineering/13-langgraph-stateful-graphs/) | Learn + Build | 75 minutes | [read](../../phases/14-agent-engineering/13-langgraph-stateful-graphs/docs/en.md) · [code](../../phases/14-agent-engineering/13-langgraph-stateful-graphs/code/) · [quiz](../../phases/14-agent-engineering/13-langgraph-stateful-graphs/quiz.json) |
|  | 14 | [The Actor Model for Agents — Async Messages and Typed Runtimes](../../phases/14-agent-engineering/14-autogen-actor-model/) | Learn + Build | 75 minutes | [read](../../phases/14-agent-engineering/14-autogen-actor-model/docs/en.md) · [code](../../phases/14-agent-engineering/14-autogen-actor-model/code/) · [quiz](../../phases/14-agent-engineering/14-autogen-actor-model/quiz.json) |
|  | 15 | [Role-Based Agent Teams — Roles, Tasks, Processes](../../phases/14-agent-engineering/15-crewai-role-based-crews/) | Learn + Build | 75 minutes | [read](../../phases/14-agent-engineering/15-crewai-role-based-crews/docs/en.md) · [code](../../phases/14-agent-engineering/15-crewai-role-based-crews/code/) · [quiz](../../phases/14-agent-engineering/15-crewai-role-based-crews/quiz.json) |
|  | 16 | [OpenAI Agents SDK: Handoffs, Guardrails, Tracing](../../phases/14-agent-engineering/16-openai-agents-sdk/) | Learn + Build | 75 minutes | [read](../../phases/14-agent-engineering/16-openai-agents-sdk/docs/en.md) · [code](../../phases/14-agent-engineering/16-openai-agents-sdk/code/) · [quiz](../../phases/14-agent-engineering/16-openai-agents-sdk/quiz.json) |
|  | 17 | [The Harness as a Library — Subagents and Session Store](../../phases/14-agent-engineering/17-claude-agent-sdk/) | Learn + Build | 75 minutes | [read](../../phases/14-agent-engineering/17-claude-agent-sdk/docs/en.md) · [code](../../phases/14-agent-engineering/17-claude-agent-sdk/code/) · [quiz](../../phases/14-agent-engineering/17-claude-agent-sdk/quiz.json) |
|  | 18 | [Production Agent Runtimes — Fast Instantiation and Typed Workflows](../../phases/14-agent-engineering/18-agno-and-mastra-runtimes/) | Learn | 45 minutes | [read](../../phases/14-agent-engineering/18-agno-and-mastra-runtimes/docs/en.md) · [code](../../phases/14-agent-engineering/18-agno-and-mastra-runtimes/code/) · [quiz](../../phases/14-agent-engineering/18-agno-and-mastra-runtimes/quiz.json) |
| ★ | 19 | [Benchmarks: SWE-bench, GAIA, AgentBench](../../phases/14-agent-engineering/19-benchmarks-swebench-gaia/) | Learn | 60 minutes | [read](../../phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md) · [code](../../phases/14-agent-engineering/19-benchmarks-swebench-gaia/code/) · [quiz](../../phases/14-agent-engineering/19-benchmarks-swebench-gaia/quiz.json) |
|  | 20 | [Benchmarks: WebArena and OSWorld](../../phases/14-agent-engineering/20-benchmarks-webarena-osworld/) | Learn | 60 minutes | [read](../../phases/14-agent-engineering/20-benchmarks-webarena-osworld/docs/en.md) · [code](../../phases/14-agent-engineering/20-benchmarks-webarena-osworld/code/) · [quiz](../../phases/14-agent-engineering/20-benchmarks-webarena-osworld/quiz.json) |
|  | 21 | [Computer Use: Claude, OpenAI CUA, Gemini](../../phases/14-agent-engineering/21-computer-use-agents/) | Learn | 60 minutes | [read](../../phases/14-agent-engineering/21-computer-use-agents/docs/en.md) · [code](../../phases/14-agent-engineering/21-computer-use-agents/code/) · [quiz](../../phases/14-agent-engineering/21-computer-use-agents/quiz.json) |
|  | 22 | [Voice Agents: Pipecat and LiveKit](../../phases/14-agent-engineering/22-voice-agents-pipecat-livekit/) | Learn | 60 minutes | [read](../../phases/14-agent-engineering/22-voice-agents-pipecat-livekit/docs/en.md) · [code](../../phases/14-agent-engineering/22-voice-agents-pipecat-livekit/code/) · [quiz](../../phases/14-agent-engineering/22-voice-agents-pipecat-livekit/quiz.json) |
|  | 23 | [OpenTelemetry GenAI Semantic Conventions](../../phases/14-agent-engineering/23-otel-genai-conventions/) | Learn + Build | 60 minutes | [read](../../phases/14-agent-engineering/23-otel-genai-conventions/docs/en.md) · [code](../../phases/14-agent-engineering/23-otel-genai-conventions/code/) · [quiz](../../phases/14-agent-engineering/23-otel-genai-conventions/quiz.json) |
|  | 24 | [Agent Observability: Langfuse, Phoenix, Opik](../../phases/14-agent-engineering/24-agent-observability-platforms/) | Learn | 45 minutes | [read](../../phases/14-agent-engineering/24-agent-observability-platforms/docs/en.md) · [code](../../phases/14-agent-engineering/24-agent-observability-platforms/code/) · [quiz](../../phases/14-agent-engineering/24-agent-observability-platforms/quiz.json) |
|  | 25 | [Multi-Agent Debate and Collaboration](../../phases/14-agent-engineering/25-multi-agent-debate/) | Learn + Build | 60 minutes | [read](../../phases/14-agent-engineering/25-multi-agent-debate/docs/en.md) · [code](../../phases/14-agent-engineering/25-multi-agent-debate/code/) · [quiz](../../phases/14-agent-engineering/25-multi-agent-debate/quiz.json) |
| ★ | 26 | [Failure Modes: Why Agents Break](../../phases/14-agent-engineering/26-failure-modes-agentic/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/26-failure-modes-agentic/docs/en.md) · [code](../../phases/14-agent-engineering/26-failure-modes-agentic/code/) · [quiz](../../phases/14-agent-engineering/26-failure-modes-agentic/quiz.json) |
| ★ | 27 | [Prompt Injection and the PVE Defense](../../phases/14-agent-engineering/27-prompt-injection-defense/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md) · [code](../../phases/14-agent-engineering/27-prompt-injection-defense/code/) · [quiz](../../phases/14-agent-engineering/27-prompt-injection-defense/quiz.json) |
| ★ | 28 | [Orchestration Patterns: Supervisor, Swarm, Hierarchical](../../phases/14-agent-engineering/28-orchestration-patterns/) | Learn + Build | 60 minutes | [read](../../phases/14-agent-engineering/28-orchestration-patterns/docs/en.md) · [code](../../phases/14-agent-engineering/28-orchestration-patterns/code/) · [quiz](../../phases/14-agent-engineering/28-orchestration-patterns/quiz.json) |
|  | 29 | [Production Runtimes: Queue, Event, Cron](../../phases/14-agent-engineering/29-production-runtimes/) | Learn | 60 minutes | [read](../../phases/14-agent-engineering/29-production-runtimes/docs/en.md) · [code](../../phases/14-agent-engineering/29-production-runtimes/code/) · [quiz](../../phases/14-agent-engineering/29-production-runtimes/quiz.json) |
| ★ | 30 | [Eval-Driven Agent Development](../../phases/14-agent-engineering/30-eval-driven-agent-development/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/30-eval-driven-agent-development/docs/en.md) · [code](../../phases/14-agent-engineering/30-eval-driven-agent-development/code/) · [quiz](../../phases/14-agent-engineering/30-eval-driven-agent-development/quiz.json) |
| ★ | 31 | [Agent Workbench Engineering: Why Capable Models Still Fail](../../phases/14-agent-engineering/31-agent-workbench-why-models-fail/) | Learn + Build | 45 minutes | [read](../../phases/14-agent-engineering/31-agent-workbench-why-models-fail/docs/en.md) · [code](../../phases/14-agent-engineering/31-agent-workbench-why-models-fail/code/) · [quiz](../../phases/14-agent-engineering/31-agent-workbench-why-models-fail/quiz.json) |
| ★ | 32 | [The Minimal Agent Workbench](../../phases/14-agent-engineering/32-minimal-agent-workbench/) | Build | 45 minutes | [read](../../phases/14-agent-engineering/32-minimal-agent-workbench/docs/en.md) · [code](../../phases/14-agent-engineering/32-minimal-agent-workbench/code/) · [quiz](../../phases/14-agent-engineering/32-minimal-agent-workbench/quiz.json) |
|  | 33 | [Agent Instructions as Executable Constraints](../../phases/14-agent-engineering/33-instructions-as-executable-constraints/) | Build | 50 minutes | [read](../../phases/14-agent-engineering/33-instructions-as-executable-constraints/docs/en.md) · [code](../../phases/14-agent-engineering/33-instructions-as-executable-constraints/code/) · [quiz](../../phases/14-agent-engineering/33-instructions-as-executable-constraints/quiz.json) |
|  | 34 | [Repo Memory and Durable State](../../phases/14-agent-engineering/34-repo-memory-and-state/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md) · [code](../../phases/14-agent-engineering/34-repo-memory-and-state/code/) · [quiz](../../phases/14-agent-engineering/34-repo-memory-and-state/quiz.json) |
|  | 35 | [Initialization Scripts for Agents](../../phases/14-agent-engineering/35-initialization-scripts/) | Build | 45 minutes | [read](../../phases/14-agent-engineering/35-initialization-scripts/docs/en.md) · [code](../../phases/14-agent-engineering/35-initialization-scripts/code/) · [quiz](../../phases/14-agent-engineering/35-initialization-scripts/quiz.json) |
|  | 36 | [Scope Contracts and Task Boundaries](../../phases/14-agent-engineering/36-scope-contracts/) | Build | 50 minutes | [read](../../phases/14-agent-engineering/36-scope-contracts/docs/en.md) · [code](../../phases/14-agent-engineering/36-scope-contracts/code/) · [quiz](../../phases/14-agent-engineering/36-scope-contracts/quiz.json) |
| ★ | 37 | [Runtime Feedback Loops](../../phases/14-agent-engineering/37-runtime-feedback-loops/) | Build | 50 minutes | [read](../../phases/14-agent-engineering/37-runtime-feedback-loops/docs/en.md) · [code](../../phases/14-agent-engineering/37-runtime-feedback-loops/code/) · [quiz](../../phases/14-agent-engineering/37-runtime-feedback-loops/quiz.json) |
| ★ | 38 | [Verification Gates](../../phases/14-agent-engineering/38-verification-gates/) | Build | 55 minutes | [read](../../phases/14-agent-engineering/38-verification-gates/docs/en.md) · [code](../../phases/14-agent-engineering/38-verification-gates/code/) · [quiz](../../phases/14-agent-engineering/38-verification-gates/quiz.json) |
| ★ | 39 | [Reviewer Agent: Separate Builder from Marker](../../phases/14-agent-engineering/39-reviewer-agent/) | Build | 55 minutes | [read](../../phases/14-agent-engineering/39-reviewer-agent/docs/en.md) · [code](../../phases/14-agent-engineering/39-reviewer-agent/code/) · [quiz](../../phases/14-agent-engineering/39-reviewer-agent/quiz.json) |
|  | 40 | [Multi-Session Handoff](../../phases/14-agent-engineering/40-multi-session-handoff/) | Build | 50 minutes | [read](../../phases/14-agent-engineering/40-multi-session-handoff/docs/en.md) · [code](../../phases/14-agent-engineering/40-multi-session-handoff/code/) · [quiz](../../phases/14-agent-engineering/40-multi-session-handoff/quiz.json) |
|  | 41 | [The Workbench on a Real Repo](../../phases/14-agent-engineering/41-workbench-for-real-repos/) | Build | 60 minutes | [read](../../phases/14-agent-engineering/41-workbench-for-real-repos/docs/en.md) · [code](../../phases/14-agent-engineering/41-workbench-for-real-repos/code/) · [quiz](../../phases/14-agent-engineering/41-workbench-for-real-repos/quiz.json) |
|  | 42 | [Capstone: Ship a Reusable Agent Workbench Pack](../../phases/14-agent-engineering/42-agent-workbench-capstone/) | Build | 75 minutes | [read](../../phases/14-agent-engineering/42-agent-workbench-capstone/docs/en.md) · [code](../../phases/14-agent-engineering/42-agent-workbench-capstone/code/) · [quiz](../../phases/14-agent-engineering/42-agent-workbench-capstone/quiz.json) |
|  | 43 | [Frame the Task Before the Agent Writes Code](../../phases/14-agent-engineering/43-frame-the-task-before-code/) | Learn + Build | 60 minutes | [read](../../phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md) · [code](../../phases/14-agent-engineering/43-frame-the-task-before-code/code/) · [quiz](../../phases/14-agent-engineering/43-frame-the-task-before-code/quiz.json) |
|  | 44 | [Build an Evidence-Backed Execution Plan](../../phases/14-agent-engineering/44-plan-from-evidence/) | Learn + Build | 65 minutes | [read](../../phases/14-agent-engineering/44-plan-from-evidence/docs/en.md) · [code](../../phases/14-agent-engineering/44-plan-from-evidence/code/) · [quiz](../../phases/14-agent-engineering/44-plan-from-evidence/quiz.json) |
|  | 45 | [Delegate Agent Work with Isolation and Merge Contracts](../../phases/14-agent-engineering/45-delegate-with-isolation/) | Learn + Build | 70 minutes | [read](../../phases/14-agent-engineering/45-delegate-with-isolation/docs/en.md) · [code](../../phases/14-agent-engineering/45-delegate-with-isolation/code/) · [quiz](../../phases/14-agent-engineering/45-delegate-with-isolation/quiz.json) |
|  | 46 | [Turn Every Agent Correction into a System Improvement](../../phases/14-agent-engineering/46-turn-feedback-into-system/) | Learn + Build | 65 minutes | [read](../../phases/14-agent-engineering/46-turn-feedback-into-system/docs/en.md) · [code](../../phases/14-agent-engineering/46-turn-feedback-into-system/code/) · [quiz](../../phases/14-agent-engineering/46-turn-feedback-into-system/quiz.json) |
|  | 47 | [Define the Outcome Before You Choose the Output](../../phases/14-agent-engineering/47-outcomes-before-output/) | Learn + Build | 60 minutes | [read](../../phases/14-agent-engineering/47-outcomes-before-output/docs/en.md) · [code](../../phases/14-agent-engineering/47-outcomes-before-output/code/) · [quiz](../../phases/14-agent-engineering/47-outcomes-before-output/quiz.json) |
|  | 48 | [Discover the Workflow People Actually Perform](../../phases/14-agent-engineering/48-discover-the-real-workflow/) | Learn + Build | 70 minutes | [read](../../phases/14-agent-engineering/48-discover-the-real-workflow/docs/en.md) · [code](../../phases/14-agent-engineering/48-discover-the-real-workflow/code/) · [quiz](../../phases/14-agent-engineering/48-discover-the-real-workflow/quiz.json) |
|  | 49 | [Map Assumptions and Resolve the Riskiest One First](../../phases/14-agent-engineering/49-map-assumptions-and-risk/) | Learn + Build | 65 minutes | [read](../../phases/14-agent-engineering/49-map-assumptions-and-risk/docs/en.md) · [code](../../phases/14-agent-engineering/49-map-assumptions-and-risk/code/) · [quiz](../../phases/14-agent-engineering/49-map-assumptions-and-risk/quiz.json) |
|  | 50 | [Choose the Smallest Slice That Can Change the Decision](../../phases/14-agent-engineering/50-choose-the-smallest-testable-slice/) | Learn + Build | 65 minutes | [read](../../phases/14-agent-engineering/50-choose-the-smallest-testable-slice/docs/en.md) · [code](../../phases/14-agent-engineering/50-choose-the-smallest-testable-slice/code/) · [quiz](../../phases/14-agent-engineering/50-choose-the-smallest-testable-slice/quiz.json) |
|  | 51 | [Write Specifications That Preserve Judgment](../../phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/) | Learn + Build | 75 minutes | [read](../../phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/docs/en.md) · [code](../../phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/code/) · [quiz](../../phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/quiz.json) |
|  | 52 | [Design Success Metrics Before the Result Exists](../../phases/14-agent-engineering/52-design-success-metrics/) | Learn + Build | 70 minutes | [read](../../phases/14-agent-engineering/52-design-success-metrics/docs/en.md) · [code](../../phases/14-agent-engineering/52-design-success-metrics/code/) · [quiz](../../phases/14-agent-engineering/52-design-success-metrics/quiz.json) |
|  | 53 | [Choose Prototype, Pilot, or Production Deliberately](../../phases/14-agent-engineering/53-prototype-pilot-or-production/) | Learn + Build | 70 minutes | [read](../../phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md) · [code](../../phases/14-agent-engineering/53-prototype-pilot-or-production/code/) · [quiz](../../phases/14-agent-engineering/53-prototype-pilot-or-production/quiz.json) |
|  | 54 | [Build a Feedback Ratchet with Ownership and Retirement](../../phases/14-agent-engineering/54-build-the-feedback-ratchet/) | Learn + Build | 75 minutes | [read](../../phases/14-agent-engineering/54-build-the-feedback-ratchet/docs/en.md) · [code](../../phases/14-agent-engineering/54-build-the-feedback-ratchet/code/) · [quiz](../../phases/14-agent-engineering/54-build-the-feedback-ratchet/quiz.json) |

<!-- LESSONS:END -->

**Related cheatsheets:** [Agent reasoning patterns](../../cheatsheets/agent-reasoning-patterns.md) ·
[Agent planning](../../cheatsheets/agent-planning.md) ·
[Agent frameworks compared](../../cheatsheets/agent-frameworks-compared.md) ·
[Agent failure modes](../../cheatsheets/agent-failure-modes.md) ·
[Eval-driven agents](../../cheatsheets/eval-driven-agents.md) ·
[Agent harness](../../cheatsheets/agent-harness.md) ·
[Agent workbench ops](../../cheatsheets/agent-workbench-ops.md)
