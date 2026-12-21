# Study Guide: the whole course, one picture at a time

This folder is a beginner-friendly layer on top of the course. It does not
replace any lesson. It gives you a map, a picture of each phase, the words you
need, and a place to tick off what you have done.

| Start here | What it gives you |
|---|---|
| [The big map](#the-big-map) | How all 20 phases connect, in one diagram |
| [How to study one lesson](#how-to-study-one-lesson) | A 6-step loop that works for every lesson |
| [Pick a route](#pick-a-route) | Full course, fast track, or a goal-based route |
| [Phase guides](#phase-guides) | One page per phase: the idea, diagrams, key words, self-check, lesson list |
| [Starter glossary](GLOSSARY.md) | About 100 terms in plain English, in the order you meet them |
| [Progress tracker](PROGRESS.md) | A checkbox for every one of the 542 lessons |

## The big map

Read it top to bottom. Each box is a phase. An arrow means "learn this first".
The colours group phases into six stages.

```mermaid
flowchart TB
    P0["0 · Setup and tooling"]
    P1["1 · Math foundations"]
    P2["2 · Classic machine learning"]
    P3["3 · Deep learning core"]

    P4["4 · Computer vision"]
    P5["5 · NLP"]
    P6["6 · Speech and audio"]

    P7["7 · Transformers"]
    P8["8 · Generative AI"]
    P9["9 · Reinforcement learning"]
    P10["10 · LLMs from scratch"]

    P11["11 · LLM engineering"]
    P12["12 · Multimodal AI"]
    P13["13 · Tools and protocols"]

    P14["14 · Agent engineering"]
    P15["15 · Autonomous systems"]
    P16["16 · Multi-agent systems"]

    P17["17 · Infrastructure and production"]
    P18["18 · Ethics, safety, alignment"]
    P19["19 · Capstone projects"]

    P0 --> P1 --> P2 --> P3
    P1 --> P9
    P3 --> P4 & P5 & P6
    P5 --> P7
    P3 --> P7
    P7 --> P8 & P10
    P4 --> P12
    P7 --> P12
    P10 --> P11
    P11 --> P13 --> P14
    P14 --> P15 & P16
    P11 --> P17
    P13 --> P17
    P10 --> P18
    P9 --> P10
    P15 & P16 & P17 & P18 --> P19

    classDef found fill:#e8f0ff,stroke:#3553ff,color:#111
    classDef modal fill:#e9f7ef,stroke:#1e8449,color:#111
    classDef core fill:#fff4e0,stroke:#d68910,color:#111
    classDef build fill:#fdecea,stroke:#c0392b,color:#111
    classDef agent fill:#f4ecf7,stroke:#7d3c98,color:#111
    classDef ship fill:#eeeeee,stroke:#333,color:#111
    class P0,P1,P2,P3 found
    class P4,P5,P6 modal
    class P7,P8,P9,P10 core
    class P11,P12,P13 build
    class P14,P15,P16 agent
    class P17,P18,P19 ship
```

The six stages in one sentence each:

1. **Foundations (0 to 3).** Tools, the math, classic ML, and neural networks built by hand.
2. **Senses (4 to 6).** How models see images, read text, and hear audio.
3. **The modern core (7 to 10).** Transformers, generative models, reinforcement learning, and a GPT you train yourself.
4. **Building with LLMs (11 to 13).** Prompts, RAG, fine-tuning, multimodal models, tool calling, and MCP.
5. **Agents (14 to 16).** Models that act in loops, run for hours, and work in teams.
6. **Shipping it (17 to 19).** Serving, cost, safety, and full projects.

### The same story as a stack

Every layer is built from the one below it. When something higher up confuses
you, the answer is usually one layer down.

```mermaid
flowchart BT
    A["Numbers: vectors, matrices, gradients, probability"]
    B["Learning: loss, gradient descent, backprop"]
    C["Architectures: CNNs, RNNs, attention, transformers"]
    D["Large language models: tokens, pretraining, SFT, RLHF"]
    E["LLM apps: prompts, context, RAG, tools, evals"]
    F["Agents: loop, memory, planning, workbench"]
    G["Production: serving, cost, observability, safety"]
    A --> B --> C --> D --> E --> F --> G
```

## How to study one lesson

Every lesson folder has the same parts: `docs/en.md` (the explainer),
`code/` (runnable code, often in several languages), `quiz.json` (6 questions),
and `outputs/` (something reusable you keep). Use them in this loop:

```mermaid
flowchart LR
    R["1 · Read the problem and concept<br/>in docs/en.md"] --> P["2 · Predict<br/>what the code will print"]
    P --> Run["3 · Run the code<br/>python3 code/main.py"]
    Run --> B["4 · Break it<br/>change one number, rerun"]
    B --> Q["5 · Quiz<br/>answer quiz.json without peeking"]
    Q --> K["6 · Keep<br/>one line in your notes and tick PROGRESS.md"]
    Q -- "missed 2 or more" --> R
```

Small habits that make it stick:

- **Say it out loud first.** Before reading the code, explain the lesson's idea
  in two sentences. If you can't, re-read "The Concept".
- **Draw the diagram yourself.** Each phase guide has diagrams. Close the page
  and redraw one from memory. That is the fastest test of understanding.
- **One lesson, one note.** Write one line: "X works by Y, and it breaks when Z."
- **Use the tutor.** If you use Claude Code in this repo, type `/learn` for the
  next lesson taught step by step, `/check-understanding 3` for a phase quiz,
  or `/find-your-level` to skip what you already know.

## Pick a route

```mermaid
flowchart TD
    S{"What do you want?"} -->|"Understand everything<br/>from the ground up"| Full["Full course<br/>all 542 lessons in order<br/>about 580 hours before capstones"]
    S -->|"See the whole picture fast,<br/>then go deep later"| Fast["Fast track<br/>★ lessons only<br/>about 250 hours before capstones"]
    S -->|"Build LLM apps<br/>and agents soon"| Apps["Builder route<br/>0 → 1 (★) → 3 (★) → 7 → 10 (★) → 11 → 13 → 14 → 17"]
    S -->|"Train and understand models"| Models["Model route<br/>0 → 1 → 2 → 3 → 5 → 7 → 10 → 8"]
```

- **Full course.** Go phase by phase. The lessons' own time estimates add up
  to about 580 hours before capstones (the course ROADMAP says ~330; your pace
  will differ). At 10 hours a week that is roughly a year; at 20 hours a week,
  about 7 months.
- **Fast track (recommended first pass).** Do only the ★ lessons in each phase
  guide, about 250 hours. They are the lessons later phases lean on most. At
  10 hours a week that is about 6 months. Come back for the rest when a later
  lesson points to it.
- **Goal routes.** The course also ships career routes in
  [learning-paths/](../learning-paths/) (applied AI engineer, agentic AI
  engineer, and more). Use them after the fast track.

A sample week at 8 hours: two lessons on weekday evenings (about 1 hour each),
one longer "build" lesson on the weekend (3 hours), and 1 hour on Sunday to
redraw that phase's diagrams and redo missed quiz questions.

## Phase guides

| # | Phase | What you can do after it |
|---|---|---|
| 0 | [Setup and tooling](phases/00-setup-and-tooling.md) | Run any lesson on your machine, use Git, Docker, a GPU and API keys |
| 1 | [Math foundations](phases/01-math-foundations.md) | Read the math in ML papers: vectors, gradients, probability |
| 2 | [Classic machine learning](phases/02-ml-fundamentals.md) | Train, evaluate and debug a model without deep learning |
| 3 | [Deep learning core](phases/03-deep-learning-core.md) | Build and train a neural network from scratch, then in PyTorch |
| 4 | [Computer vision](phases/04-computer-vision.md) | Classify, detect and segment images; know how image generators work |
| 5 | [NLP](phases/05-nlp-foundations-to-advanced.md) | Turn text into numbers, and know where attention came from |
| 6 | [Speech and audio](phases/06-speech-and-audio.md) | Build speech-to-text, text-to-speech and a voice assistant |
| 7 | [Transformers](phases/07-transformers-deep-dive.md) | Write a transformer from scratch and explain every part |
| 8 | [Generative AI](phases/08-generative-ai.md) | Explain and build VAEs, GANs and diffusion models |
| 9 | [Reinforcement learning](phases/09-reinforcement-learning.md) | Train agents from reward, up to PPO and RLHF |
| 10 | [LLMs from scratch](phases/10-llms-from-scratch.md) | Tokenize, pretrain, fine-tune, align and quantize your own GPT |
| 11 | [LLM engineering](phases/11-llm-engineering.md) | Ship a real LLM app with RAG, tools, evals and guardrails |
| 12 | [Multimodal AI](phases/12-multimodal-ai.md) | Explain how models read images, video and audio together |
| 13 | [Tools and protocols](phases/13-tools-and-protocols.md) | Build tool calls, MCP servers and clients, and Agent Skills |
| 14 | [Agent engineering](phases/14-agent-engineering.md) | Build reliable agents and the workbench they run in |
| 15 | [Autonomous systems](phases/15-autonomous-systems.md) | Keep long-running agents safe with budgets, gates and rollback |
| 16 | [Multi-agent systems](phases/16-multi-agent-and-swarms.md) | Design teams of agents and know how they fail |
| 17 | [Infrastructure and production](phases/17-infrastructure-and-production.md) | Serve models fast and cheap, and run them like a service |
| 18 | [Ethics, safety, alignment](phases/18-ethics-safety-alignment.md) | Find and defend against the ways AI systems go wrong |
| 19 | [Capstone projects](phases/19-capstone-projects.md) | Build portfolio projects end to end |

## Keeping this guide up to date

The lesson tables in each phase guide and the whole of
[PROGRESS.md](PROGRESS.md) are generated from the lessons themselves. After you
pull new lessons from the original course, run:

```bash
python3 study-guide/scripts/build.py
```

It refreshes the tables, keeps your ticks, and checks that every link and
glossary anchor in this folder still works.
