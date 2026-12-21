# Phase 13 · Tools and protocols

> How models call your code safely: function calling, MCP servers and clients, A2A, Agent Skills, plus a reverse-engineering track.

[← Phase 12](12-multimodal-ai.md) · [Study guide](../README.md) · [Next: Phase 14 →](14-agent-engineering.md) · [Official phase page](../../phases/13-tools-and-protocols/)

**Needs:** Phase 11 (calling an LLM API). **Unlocks:** Phases 14 and 17.

<!-- fast-track: 01 02 04 05 06 07 08 09 10 15 16 19 20 22 24 -->

This phase has four parts. Parts 1 to 3 are core. Part 4 (lessons 32 to 45,
reverse engineering) is its own optional track; the repo has a dedicated tutor
for it (`/learn-reverse-engineering`). For focused study use `/learn-mcp` or
`/learn-agent-skills`.

## The big idea

A model can only produce text. A **tool** is a contract that lets that text
safely become an action: a name, a description, and a JSON schema for the
arguments. Your code checks the arguments, runs the function, and feeds the
result back. **MCP** standardizes this so any app can use any tool server
without custom glue. **Agent Skills** package instructions, scripts and
resources that an agent loads only when needed.

## Picture it

One tool call, end to end (L01 to L03):

```mermaid
sequenceDiagram
    participant U as User
    participant App as Your app
    participant M as Model
    participant T as Tool (your function)
    U->>App: "What's the weather in Pune?"
    App->>M: message + tool schemas
    M-->>App: tool_call get_weather(city="Pune")
    App->>App: validate args against schema
    App->>T: get_weather("Pune")
    T-->>App: {"temp_c": 31}
    App->>M: tool result
    M-->>App: "It's 31°C in Pune."
    App-->>U: answer
```

How MCP is wired (L06 to L09):

```mermaid
flowchart LR
    subgraph Host["Host app (IDE, chat app, agent)"]
        LLM["LLM"] <--> C1["MCP client"]
        LLM <--> C2["MCP client"]
    end
    C1 <-- "JSON-RPC over stdio" --> S1["MCP server: files<br/>tools · resources · prompts"]
    C2 <-- "JSON-RPC over HTTP" --> S2["MCP server: GitHub"]
    S2 --> API["GitHub API"]
    GW["Gateway and registry<br/>L17, L30"] -. "approves which servers" .-> C2
```

Where attacks come in, and the lessons that defend each point (L15, L16, L26):

```mermaid
flowchart LR
    A["Poisoned tool description"] --> Agent
    B["Malicious content in a tool result"] --> Agent
    C["Stolen or over-broad token"] --> Agent
    Agent["Agent"] --> D["Least privilege, OAuth 2.1, PKCE"]
    Agent --> E["Pin and review server versions"]
    Agent --> F["Treat tool output as data, not instructions"]
```

How an Agent Skill loads (progressive disclosure, L24):

```mermaid
flowchart LR
    Start["Agent starts"] --> Cat["Reads only each skill's name<br/>and one-line description"]
    Cat --> Match{"Task matches<br/>a skill?"}
    Match -- "yes" --> Body["Load the SKILL.md body"] --> Files["Load scripts or references<br/>only if the steps need them"]
    Match -- "no" --> Skip["Nothing else loaded"]
```

## Lesson map

```mermaid
flowchart TB
    subgraph P1["Part 1: Tool calling"]
        direction LR
        L01["01 Tool interface"] --> L02["02 Function calling"] --> L03["03 Parallel, streaming"] --> L04["04 Structured output"] --> L05["05 Schema design"]
    end
    subgraph P2["Part 2a: MCP core"]
        direction LR
        L06["06 MCP basics"] --> L07["07 Server"] --> L08["08 Client"] --> L09["09 Transports"] --> L10["10 Resources, prompts"] --> L11["11 to 14 Sampling,<br/>elicitation, tasks, apps"]
    end
    subgraph P2b["Part 2b: MCP in production"]
        direction LR
        L15["15 Security"] --> L16["16, 18 Authorization"] --> L17["17 Gateways, registries"] --> L28["28 to 31 Contracts, reliability,<br/>supply chain, conformance"]
    end
    subgraph P2c["Part 2c: Around MCP"]
        direction LR
        L19["19 A2A"] --> L20["20 OpenTelemetry"] --> L21["21 LLM routing"] --> L23["23 Capstone ecosystem"]
    end
    subgraph P3["Part 3: Agent Skills"]
        direction LR
        L22["22 Skills and SDKs"] --> L24["24 Discovery"] --> L25["25 Invocation"] --> L26["26 Permissions, sandboxes"] --> L27["27 Evals, packaging"]
    end
    subgraph P4["Part 4: Reverse engineering (optional track)"]
        direction LR
        L32["32 ELF anatomy"] --> L33["33 Disassembly"] --> L34["34 Lifting"] --> L35["35 Evidence"] --> L36["36 Rebuild and prove"] --> L37["37 to 45 Landscape, conventions,<br/>idioms, linking, types, dynamic,<br/>bytecode, diffing, AI-assisted"]
    end
    P1 --> P2 --> P2b --> P2c --> P3 -.-> P4
```

## Key words

| Term | In one line |
|---|---|
| [Function calling](../../glossary/terms.md#function-calling) | The model returns a structured request to run one of your functions |
| [Tool contract](../../glossary/terms.md#tool-contract) | The name, description, input schema and output promise of a tool |
| [JSON-RPC](../../glossary/terms.md#json-rpc) | A tiny request/response message format; MCP is built on it |
| [MCP](../../glossary/terms.md#mcp-model-context-protocol) | An open protocol connecting AI apps to tool and data servers |
| [Stateless MCP](../../glossary/terms.md#stateless-mcp) | MCP where each request carries what it needs, so servers scale easily |
| [Agent skill](../../glossary/terms.md#agent-skill) | A folder with a SKILL.md and helper files an agent loads on demand |
| [Progressive disclosure](../../glossary/terms.md#progressive-disclosure) | Show the model a summary first and the details only when needed |
| [Prompt injection](../../glossary/terms.md#prompt-injection) | Text that tries to override the app's instructions |
| [Least privilege](../../glossary/terms.md#least-privilege) | Give each tool and token only the access it truly needs |
| [Trace](../../glossary/terms.md#trace) | The recorded tree of steps, calls and timings for one request |

## You know this phase when you can

- [ ] Write a tool schema whose name and description make misuse unlikely.
- [ ] Build a small MCP server and connect a client to it over stdio.
- [ ] Explain the difference between MCP tools, resources and prompts.
- [ ] Name three MCP attack paths and a defense for each.
- [ ] Explain why skills use progressive disclosure instead of loading everything.

## Lessons

<!-- LESSONS:START (generated by study-guide/scripts/build.py, do not edit) -->

45 lessons, ~76 h in total. ★ marks the fast track: 15 lessons, ~18 h.

| | # | Lesson | Type | Time | Open |
|---|---|---|---|---|---|
| ★ | 01 | [The Tool Interface — Why Agents Need Structured I/O](../../phases/13-tools-and-protocols/01-the-tool-interface/) | Learn | 45 minutes | [read](../../phases/13-tools-and-protocols/01-the-tool-interface/docs/en.md) · [code](../../phases/13-tools-and-protocols/01-the-tool-interface/code/) |
| ★ | 02 | [Function Calling Deep Dive — OpenAI, Anthropic, Gemini](../../phases/13-tools-and-protocols/02-function-calling-deep-dive/) | Build | 75 minutes | [read](../../phases/13-tools-and-protocols/02-function-calling-deep-dive/docs/en.md) · [code](../../phases/13-tools-and-protocols/02-function-calling-deep-dive/code/) |
|  | 03 | [Parallel Tool Calls and Streaming with Tools](../../phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/) | Build | 75 minutes | [read](../../phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/docs/en.md) · [code](../../phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/code/) |
| ★ | 04 | [Structured Output — JSON Schema, Pydantic, Zod, Constrained Decoding](../../phases/13-tools-and-protocols/04-structured-output/) | Build | 75 minutes | [read](../../phases/13-tools-and-protocols/04-structured-output/docs/en.md) · [code](../../phases/13-tools-and-protocols/04-structured-output/code/) |
| ★ | 05 | [Tool Schema Design — Naming, Descriptions, Parameter Constraints](../../phases/13-tools-and-protocols/05-tool-schema-design/) | Learn | 45 minutes | [read](../../phases/13-tools-and-protocols/05-tool-schema-design/docs/en.md) · [code](../../phases/13-tools-and-protocols/05-tool-schema-design/code/) |
| ★ | 06 | [MCP Fundamentals: Stateless Requests and JSON-RPC](../../phases/13-tools-and-protocols/06-mcp-fundamentals/) | Learn | 55 minutes | [read](../../phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md) · [code](../../phases/13-tools-and-protocols/06-mcp-fundamentals/code/) · [quiz](../../phases/13-tools-and-protocols/06-mcp-fundamentals/quiz.json) |
| ★ | 07 | [Building an MCP Server: Stateless Python and TypeScript](../../phases/13-tools-and-protocols/07-building-an-mcp-server/) | Build | 85 minutes | [read](../../phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md) · [code](../../phases/13-tools-and-protocols/07-building-an-mcp-server/code/) · [quiz](../../phases/13-tools-and-protocols/07-building-an-mcp-server/quiz.json) |
| ★ | 08 | [Building an MCP Client: Discovery, Routing, and Dual-Era Fallback](../../phases/13-tools-and-protocols/08-building-an-mcp-client/) | Build | 85 minutes | [read](../../phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md) · [code](../../phases/13-tools-and-protocols/08-building-an-mcp-client/code/) · [quiz](../../phases/13-tools-and-protocols/08-building-an-mcp-client/quiz.json) |
| ★ | 09 | [MCP Transports: stdio and Stateless Streamable HTTP](../../phases/13-tools-and-protocols/09-mcp-transports/) | Learn | 65 minutes | [read](../../phases/13-tools-and-protocols/09-mcp-transports/docs/en.md) · [code](../../phases/13-tools-and-protocols/09-mcp-transports/code/) · [quiz](../../phases/13-tools-and-protocols/09-mcp-transports/quiz.json) |
| ★ | 10 | [MCP Resources and Prompts: Addressable Context for Stateless Servers](../../phases/13-tools-and-protocols/10-mcp-resources-and-prompts/) | Build | 60 minutes | [read](../../phases/13-tools-and-protocols/10-mcp-resources-and-prompts/docs/en.md) · [code](../../phases/13-tools-and-protocols/10-mcp-resources-and-prompts/code/) · [quiz](../../phases/13-tools-and-protocols/10-mcp-resources-and-prompts/quiz.json) |
|  | 11 | [MCP Model Input: Sampling Migration and Stateless MRTR](../../phases/13-tools-and-protocols/11-mcp-sampling/) | Build | 75 minutes | [read](../../phases/13-tools-and-protocols/11-mcp-sampling/docs/en.md) · [code](../../phases/13-tools-and-protocols/11-mcp-sampling/code/) · [quiz](../../phases/13-tools-and-protocols/11-mcp-sampling/quiz.json) |
|  | 12 | [Explicit Scope and Stateless Elicitation](../../phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/) | Build | 60 minutes | [read](../../phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/docs/en.md) · [code](../../phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/code/) · [quiz](../../phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/quiz.json) |
|  | 13 | [MCP Tasks Extension: Durable Work on a Stateless Core](../../phases/13-tools-and-protocols/13-mcp-async-tasks/) | Build | 90 minutes | [read](../../phases/13-tools-and-protocols/13-mcp-async-tasks/docs/en.md) · [code](../../phases/13-tools-and-protocols/13-mcp-async-tasks/code/) · [quiz](../../phases/13-tools-and-protocols/13-mcp-async-tasks/quiz.json) |
|  | 14 | [MCP Apps on the Stateless Protocol](../../phases/13-tools-and-protocols/14-mcp-apps/) | Build | 75 minutes | [read](../../phases/13-tools-and-protocols/14-mcp-apps/docs/en.md) · [code](../../phases/13-tools-and-protocols/14-mcp-apps/code/) · [quiz](../../phases/13-tools-and-protocols/14-mcp-apps/quiz.json) |
| ★ | 15 | [MCP Security: Poisoned Metadata, Routing, and MRTR State](../../phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/) | Learn | 60 minutes | [read](../../phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/docs/en.md) · [code](../../phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/code/) · [quiz](../../phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/quiz.json) |
| ★ | 16 | [MCP Authorization: CIMD, Issuer Binding, PKCE, and Step-Up](../../phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/) | Build | 90 minutes | [read](../../phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md) · [code](../../phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/code/) · [quiz](../../phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/quiz.json) |
|  | 17 | [Stateless MCP Gateways and Registry Admission](../../phases/13-tools-and-protocols/17-mcp-gateways-and-registries/) | Learn | 75 minutes | [read](../../phases/13-tools-and-protocols/17-mcp-gateways-and-registries/docs/en.md) · [code](../../phases/13-tools-and-protocols/17-mcp-gateways-and-registries/code/) · [quiz](../../phases/13-tools-and-protocols/17-mcp-gateways-and-registries/quiz.json) |
|  | 18 | [MCP Auth in Production: Issuer-Bound Enrollment and Tokens](../../phases/13-tools-and-protocols/18-mcp-auth-production/) | Build | 90 minutes | [read](../../phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md) · [code](../../phases/13-tools-and-protocols/18-mcp-auth-production/code/) · [quiz](../../phases/13-tools-and-protocols/18-mcp-auth-production/quiz.json) |
| ★ | 19 | [A2A — Agent-to-Agent Protocol](../../phases/13-tools-and-protocols/19-a2a-protocol/) | Build | 75 minutes | [read](../../phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md) · [code](../../phases/13-tools-and-protocols/19-a2a-protocol/code/) |
| ★ | 20 | [OpenTelemetry GenAI — Tracing Tool Calls End-to-End](../../phases/13-tools-and-protocols/20-opentelemetry-genai/) | Build | 75 minutes | [read](../../phases/13-tools-and-protocols/20-opentelemetry-genai/docs/en.md) · [code](../../phases/13-tools-and-protocols/20-opentelemetry-genai/code/) |
|  | 21 | [LLM Routing Layer — LiteLLM, OpenRouter, Portkey](../../phases/13-tools-and-protocols/21-llm-routing-layer/) | Learn | 45 minutes | [read](../../phases/13-tools-and-protocols/21-llm-routing-layer/docs/en.md) · [code](../../phases/13-tools-and-protocols/21-llm-routing-layer/code/) |
| ★ | 22 | [Agent Skills: Portable Contract and Runtime Boundary](../../phases/13-tools-and-protocols/22-skills-and-agent-sdks/) | Build | 90 minutes | [read](../../phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md) · [code](../../phases/13-tools-and-protocols/22-skills-and-agent-sdks/code/) · [quiz](../../phases/13-tools-and-protocols/22-skills-and-agent-sdks/quiz.json) |
|  | 23 | [Capstone: Stateless Tool Ecosystem](../../phases/13-tools-and-protocols/23-capstone-tool-ecosystem/) | Build | 120 minutes | [read](../../phases/13-tools-and-protocols/23-capstone-tool-ecosystem/docs/en.md) · [code](../../phases/13-tools-and-protocols/23-capstone-tool-ecosystem/code/) · [quiz](../../phases/13-tools-and-protocols/23-capstone-tool-ecosystem/quiz.json) |
| ★ | 24 | [Skill Discovery and Progressive Disclosure](../../phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/) | Build | 105 minutes | [read](../../phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/docs/en.md) · [code](../../phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/code/) · [quiz](../../phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/quiz.json) |
|  | 25 | [Skill Invocation and Routing](../../phases/13-tools-and-protocols/25-skill-invocation-and-routing/) | Build | 105 minutes | [read](../../phases/13-tools-and-protocols/25-skill-invocation-and-routing/docs/en.md) · [code](../../phases/13-tools-and-protocols/25-skill-invocation-and-routing/code/) · [quiz](../../phases/13-tools-and-protocols/25-skill-invocation-and-routing/quiz.json) |
|  | 26 | [Skill Permissions, Sandboxes, and Trust](../../phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/) | Build | 120 minutes | [read](../../phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md) · [code](../../phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/code/) · [quiz](../../phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/quiz.json) |
|  | 27 | [Skill Evals, Packaging, and Portability](../../phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/) | Build | 150 minutes | [read](../../phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/docs/en.md) · [code](../../phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/code/) · [quiz](../../phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/quiz.json) |
|  | 28 | [MCP Tool Contracts and Content](../../phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/) | Build | 120 minutes | [read](../../phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/docs/en.md) · [code](../../phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/code/) · [quiz](../../phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/quiz.json) |
|  | 29 | [MCP Reliability, Cancellation, and Flow Control](../../phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/) | Build | 120 minutes | [read](../../phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/docs/en.md) · [code](../../phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/code/) · [quiz](../../phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/quiz.json) |
|  | 30 | [MCP Registry Supply Chain: Admission, Drift, and Rollback](../../phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/) | Build | 90 minutes | [read](../../phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md) · [code](../../phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/code/) · [quiz](../../phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/quiz.json) |
|  | 31 | [MCP Conformance Engineering: Versioning, Evidence, and Operations](../../phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/) | Build | 100 minutes | [read](../../phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/docs/en.md) · [code](../../phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/code/) · [quiz](../../phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/quiz.json) |
|  | 32 | [Program Anatomy: An ELF Reader From Scratch](../../phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/) | Build | 120 minutes | [read](../../phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md) · [code](../../phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/code/) · [quiz](../../phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/quiz.json) |
|  | 33 | [Disassembly and Control Flow: From Bytes to a Graph You Can Check](../../phases/13-tools-and-protocols/33-disassembly-and-control-flow/) | Build | 150 minutes | [read](../../phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md) · [code](../../phases/13-tools-and-protocols/33-disassembly-and-control-flow/code/) · [quiz](../../phases/13-tools-and-protocols/33-disassembly-and-control-flow/quiz.json) |
|  | 34 | [Lifting to Pseudocode: IR, SSA, and Structuring From Scratch](../../phases/13-tools-and-protocols/34-lifting-to-pseudocode/) | Build | 150 minutes | [read](../../phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md) · [code](../../phases/13-tools-and-protocols/34-lifting-to-pseudocode/code/) · [quiz](../../phases/13-tools-and-protocols/34-lifting-to-pseudocode/quiz.json) |
|  | 35 | [Evidence, Confidence, and Unknowns in Binary Analysis](../../phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/) | Build | 105 minutes | [read](../../phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/docs/en.md) · [code](../../phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/code/) · [quiz](../../phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns/quiz.json) |
|  | 36 | [Rebuild and Prove Equal: Differential Tests, Byte Comparison, and the Evidence Loop](../../phases/13-tools-and-protocols/36-rebuild-and-prove-equal/) | Build | 110 minutes | [read](../../phases/13-tools-and-protocols/36-rebuild-and-prove-equal/docs/en.md) · [code](../../phases/13-tools-and-protocols/36-rebuild-and-prove-equal/code/) · [quiz](../../phases/13-tools-and-protocols/36-rebuild-and-prove-equal/quiz.json) |
|  | 37 | [The Reverse Engineering Landscape: History, Tool Families, and How a Decompiler Is Built](../../phases/13-tools-and-protocols/37-the-reverse-engineering-landscape/) | Build | 150 minutes | [read](../../phases/13-tools-and-protocols/37-the-reverse-engineering-landscape/docs/en.md) · [code](../../phases/13-tools-and-protocols/37-the-reverse-engineering-landscape/code/) · [quiz](../../phases/13-tools-and-protocols/37-the-reverse-engineering-landscape/quiz.json) |
|  | 38 | [Calling Conventions and Stack Frames: System V, Windows x64, and AArch64](../../phases/13-tools-and-protocols/38-calling-conventions-and-stack-frames/) | Build | 140 minutes | [read](../../phases/13-tools-and-protocols/38-calling-conventions-and-stack-frames/docs/en.md) · [code](../../phases/13-tools-and-protocols/38-calling-conventions-and-stack-frames/code/) · [quiz](../../phases/13-tools-and-protocols/38-calling-conventions-and-stack-frames/quiz.json) |
|  | 39 | [Compiler Idioms: What Optimization Does to Your Code and How to Read It Back](../../phases/13-tools-and-protocols/39-compiler-idioms-and-optimization/) | Build | 150 minutes | [read](../../phases/13-tools-and-protocols/39-compiler-idioms-and-optimization/docs/en.md) · [code](../../phases/13-tools-and-protocols/39-compiler-idioms-and-optimization/code/) · [quiz](../../phases/13-tools-and-protocols/39-compiler-idioms-and-optimization/quiz.json) |
|  | 40 | [Linking, Loading, and Stripped Binaries: PLT, GOT, Imports, Fixups, and Function Identification](../../phases/13-tools-and-protocols/40-linking-loading-and-stripped-binaries/) | Build | 160 minutes | [read](../../phases/13-tools-and-protocols/40-linking-loading-and-stripped-binaries/docs/en.md) · [code](../../phases/13-tools-and-protocols/40-linking-loading-and-stripped-binaries/code/) · [quiz](../../phases/13-tools-and-protocols/40-linking-loading-and-stripped-binaries/quiz.json) |
|  | 41 | [Recovering Data and Types: Structs, Arrays, C++ Objects, and DWARF](../../phases/13-tools-and-protocols/41-recovering-data-and-types/) | Build | 140 minutes | [read](../../phases/13-tools-and-protocols/41-recovering-data-and-types/docs/en.md) · [code](../../phases/13-tools-and-protocols/41-recovering-data-and-types/code/) · [quiz](../../phases/13-tools-and-protocols/41-recovering-data-and-types/quiz.json) |
|  | 42 | [Dynamic Analysis of Your Own Program: Debuggers, Traces, and Confirming Static Claims](../../phases/13-tools-and-protocols/42-dynamic-analysis-of-your-own-program/) | Build | 130 minutes | [read](../../phases/13-tools-and-protocols/42-dynamic-analysis-of-your-own-program/docs/en.md) · [code](../../phases/13-tools-and-protocols/42-dynamic-analysis-of-your-own-program/code/) · [quiz](../../phases/13-tools-and-protocols/42-dynamic-analysis-of-your-own-program/quiz.json) |
|  | 43 | [Beyond Native Code: Python, JVM, .NET, and WebAssembly Bytecode](../../phases/13-tools-and-protocols/43-bytecode-and-managed-formats/) | Build | 150 minutes | [read](../../phases/13-tools-and-protocols/43-bytecode-and-managed-formats/docs/en.md) · [code](../../phases/13-tools-and-protocols/43-bytecode-and-managed-formats/code/) · [quiz](../../phases/13-tools-and-protocols/43-bytecode-and-managed-formats/quiz.json) |
|  | 44 | [Binary Diffing and Symbolic Execution: Matching Functions and Solving for Inputs](../../phases/13-tools-and-protocols/44-binary-diffing-and-symbolic-execution/) | Build | 150 minutes | [read](../../phases/13-tools-and-protocols/44-binary-diffing-and-symbolic-execution/docs/en.md) · [code](../../phases/13-tools-and-protocols/44-binary-diffing-and-symbolic-execution/code/) · [quiz](../../phases/13-tools-and-protocols/44-binary-diffing-and-symbolic-execution/quiz.json) |
|  | 45 | [AI-Assisted Reverse Engineering: LLM Decompilers, Analysis Agents, and Ground Truth](../../phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/) | Build | 140 minutes | [read](../../phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/docs/en.md) · [code](../../phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/code/) · [quiz](../../phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering/quiz.json) |

<!-- LESSONS:END -->

**Related cheatsheets:** [Tool calling](../../cheatsheets/tool-calling.md) ·
[Structured outputs](../../cheatsheets/structured-outputs.md) ·
[MCP](../../cheatsheets/mcp.md) ·
[MCP server build](../../cheatsheets/mcp-server-build.md) ·
[MCP security and auth](../../cheatsheets/mcp-security-auth.md) ·
[Agent skills](../../cheatsheets/agent-skills.md) ·
[A2A](../../cheatsheets/a2a.md) ·
[Reverse engineering](../../cheatsheets/reverse-engineering.md)
