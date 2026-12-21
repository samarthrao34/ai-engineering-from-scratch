# Starter glossary

About 100 words you need, in plain English, in the order the course
introduces them. Each term links to its full entry in the course glossary
([glossary/terms.md](../glossary/terms.md)), which adds "why it matters",
"in practice" and "common confusion" notes. For popular misconceptions, see
[glossary/myths.md](../glossary/myths.md).

How to use it: read one stage before starting it, and come back when a lesson
uses a word faster than it explains it. Cover the right column and try to
define each term yourself as a quick review.

```mermaid
flowchart LR
    A["Foundations<br/>Phases 0 to 3"] --> B["Senses<br/>4 to 6"] --> C["Modern core<br/>7 to 10"] --> D["Building with LLMs<br/>11 to 13"] --> E["Agents<br/>14 to 16"] --> F["Shipping<br/>17 to 19"]
```

## Foundations (Phases 0 to 3)

| Term | Plain English | Phase |
|---|---|---|
| [Tensor](../glossary/terms.md#tensor) | A box of numbers with any number of dimensions | 1 |
| [Matrix transformation](../glossary/terms.md#matrix-transformation) | Multiplying by a matrix stretches, rotates or squashes space | 1 |
| [Eigenvalue](../glossary/terms.md#eigenvalue) | How much a matrix stretches along a direction it doesn't turn | 1 |
| [SVD](../glossary/terms.md#singular-value-decomposition-svd) | Any matrix = rotate, stretch, rotate | 1 |
| [Gradient](../glossary/terms.md#gradient) | The direction of steepest increase of the loss | 1 |
| [Gradient descent](../glossary/terms.md#gradient-descent) | Walk downhill on the loss, one small step at a time | 1 |
| [SGD](../glossary/terms.md#stochastic-gradient-descent-sgd) | Gradient descent using a small random batch each step | 1 |
| [Bayes' theorem](../glossary/terms.md#bayes-theorem) | Update a belief with new evidence | 1 |
| [Information theory](../glossary/terms.md#information-theory) | The math of surprise: entropy, cross-entropy, KL | 1 |
| [Cross-entropy](../glossary/terms.md#cross-entropy) | How surprised the model is by the true answer | 1 |
| [Cosine similarity](../glossary/terms.md#cosine-similarity) | Do two vectors point the same way? | 1 |
| [Feature](../glossary/terms.md#feature) | One input column the model sees | 2 |
| [Parameter](../glossary/terms.md#parameter) | A number the model learns | 2 |
| [Hyperparameter](../glossary/terms.md#hyperparameter) | A setting you choose before training, like learning rate | 2 |
| [Linear regression](../glossary/terms.md#linear-regression) | Fit a line to predict a number | 2 |
| [Logistic regression](../glossary/terms.md#logistic-regression) | Fit a line, squash to a probability | 2 |
| [Decision tree](../glossary/terms.md#decision-tree) | A learned flowchart of yes/no questions | 2 |
| [Random forest](../glossary/terms.md#random-forest) | Many decision trees voting | 2 |
| [Dataset split](../glossary/terms.md#dataset-split) | Separate train, validation and test data | 2 |
| [Overfitting](../glossary/terms.md#overfitting) | Memorizing the training set | 2 |
| [Underfitting](../glossary/terms.md#underfitting) | Too simple to catch the pattern | 2 |
| [Bias-variance tradeoff](../glossary/terms.md#bias-variance-tradeoff) | Simple misses; flexible chases noise | 2 |
| [Precision and recall](../glossary/terms.md#precision--recall) | Right when it flags; finds what's there | 2 |
| [Data leakage](../glossary/terms.md#data-leakage) | Test data sneaking into training | 2 |
| [Distribution shift](../glossary/terms.md#distribution-shift) | Live data drifts away from training data | 2 |
| [Weight](../glossary/terms.md#weight) | A learned multiplier inside a network | 3 |
| [Activation function](../glossary/terms.md#activation-function) | The bend between layers | 3 |
| [ReLU](../glossary/terms.md#relu) | max(0, x), the default bend | 3 |
| [Loss function](../glossary/terms.md#loss-function) | One number for "how wrong" | 3 |
| [Backpropagation](../glossary/terms.md#backpropagation) | Chain rule backwards to get every gradient | 3 |
| [Autograd](../glossary/terms.md#autograd) | Automatic backprop | 3 |
| [Optimizer](../glossary/terms.md#optimizer) | Turns gradients into weight updates | 3 |
| [AdamW](../glossary/terms.md#adamw) | The default optimizer for transformers | 3 |
| [Learning rate](../glossary/terms.md#learning-rate) | Step size; the most important knob | 3 |
| [Warmup](../glossary/terms.md#warmup) | Start with a tiny learning rate and ramp up | 3 |
| [Batch size](../glossary/terms.md#batch-size) | Examples per gradient step | 3 |
| [Epoch](../glossary/terms.md#epoch) | One pass through all training data | 3 |
| [Dropout](../glossary/terms.md#dropout) | Randomly switch off units while training | 3 |
| [Regularization](../glossary/terms.md#regularization) | Anything that discourages memorizing | 3 |

## Senses (Phases 4 to 6)

| Term | Plain English | Phase |
|---|---|---|
| [CNN](../glossary/terms.md#cnn-convolutional-neural-network) | Sliding filters that find local patterns | 4 |
| [ResNet](../glossary/terms.md#resnet) | Skip connections that let very deep nets train | 4 |
| [Transfer learning](../glossary/terms.md#transfer-learning) | Reuse a pretrained model for a new task | 4 |
| [Data augmentation](../glossary/terms.md#data-augmentation) | Make more training data by flipping, cropping, recolouring | 4 |
| [Semantic segmentation](../glossary/terms.md#semantic-segmentation) | A class label for every pixel | 4 |
| [Vision Transformer](../glossary/terms.md#vision-transformer-vit) | Image patches treated as tokens | 4 |
| [Contrastive learning](../glossary/terms.md#contrastive-learning) | Pull matching pairs together, push others apart | 4 |
| [Tokenization](../glossary/terms.md#tokenization) | Cutting text into model-sized pieces | 5 |
| [BPE](../glossary/terms.md#byte-pair-encoding-bpe) | Build a vocabulary by merging frequent pairs | 5 |
| [TF-IDF](../glossary/terms.md#tf-idf) | Weight words that are frequent here, rare elsewhere | 5 |
| [Embedding](../glossary/terms.md#embedding) | A vector that places meaning in space | 5 |
| [Attention](../glossary/terms.md#attention) | Look at every input and mix the relevant ones | 5 |
| [BM25](../glossary/terms.md#bm25) | Classic keyword search score | 5 |
| [ASR](../glossary/terms.md#automatic-speech-recognition-asr) | Speech to text | 6 |
| [VAD](../glossary/terms.md#voice-activity-detection-vad) | Is someone speaking right now? | 6 |

## Modern core (Phases 7 to 10)

| Term | Plain English | Phase |
|---|---|---|
| [Transformer](../glossary/terms.md#transformer) | Stacked attention and feed-forward blocks | 7 |
| [Self-attention](../glossary/terms.md#self-attention) | Tokens in a sequence attend to each other | 7 |
| [Softmax](../glossary/terms.md#softmax) | Scores into weights that sum to 1 | 7 |
| [Autoregressive](../glossary/terms.md#autoregressive) | Generate one token at a time | 7 |
| [KV cache](../glossary/terms.md#kv-cache) | Save past keys and values to speed up generation | 7 |
| [MoE](../glossary/terms.md#moe-mixture-of-experts) | Many experts, few active per token | 7 |
| [VAE](../glossary/terms.md#vae-variational-autoencoder) | Autoencoder with a smooth, sampleable latent space | 8 |
| [GAN](../glossary/terms.md#gan-generative-adversarial-network) | Forger versus detective | 8 |
| [Diffusion model](../glossary/terms.md#diffusion-model) | Generate by removing noise step by step | 8 |
| [Latent space](../glossary/terms.md#latent-space) | Compressed space where similar things sit close | 8 |
| [RLHF](../glossary/terms.md#rlhf-reinforcement-learning-from-human-feedback) | Fine-tune with a reward learned from people | 9 |
| [Token](../glossary/terms.md#token) | The unit an LLM reads and writes | 10 |
| [Logits](../glossary/terms.md#logits) | Raw scores before softmax | 10 |
| [Perplexity](../glossary/terms.md#perplexity) | How confused the model is by real text | 10 |
| [Temperature](../glossary/terms.md#temperature) | Randomness knob for sampling | 10 |
| [SFT](../glossary/terms.md#sft-supervised-fine-tuning) | Train on good prompt-answer examples | 10 |
| [DPO](../glossary/terms.md#dpo-direct-preference-optimization) | Learn from chosen vs rejected answers, no reward model | 10 |
| [Quantization](../glossary/terms.md#quantization) | Fewer bits per weight, smaller and faster | 10 |
| [LLM](../glossary/terms.md#llm-large-language-model) | A big transformer trained to predict the next token | 10 |

## Building with LLMs (Phases 11 to 13)

| Term | Plain English | Phase |
|---|---|---|
| [System prompt](../glossary/terms.md#system-prompt) | Standing instructions for every turn | 11 |
| [Few-shot](../glossary/terms.md#few-shot) | A few worked examples in the prompt | 11 |
| [Chain of thought](../glossary/terms.md#chain-of-thought-cot) | Reason step by step before answering | 11 |
| [Context window](../glossary/terms.md#context-window) | How many tokens fit at once | 11 |
| [Context engineering](../glossary/terms.md#context-engineering) | Choosing what goes into the window | 11 |
| [RAG](../glossary/terms.md#rag-retrieval-augmented-generation) | Retrieve documents, then answer from them | 11 |
| [Chunking](../glossary/terms.md#chunking) | Split documents into retrievable pieces | 11 |
| [Vector database](../glossary/terms.md#vector-database) | A store you search by vector similarity | 11 |
| [Reranker](../glossary/terms.md#reranker) | Re-order search results with a sharper model | 11 |
| [LoRA](../glossary/terms.md#lora-low-rank-adaptation) | Cheap fine-tuning with small add-on matrices | 11 |
| [Hallucination](../glossary/terms.md#hallucination) | Confident but unsupported output | 11 |
| [LLM-as-a-judge](../glossary/terms.md#llm-as-a-judge) | A model grades outputs with a rubric | 11 |
| [Guardrails](../glossary/terms.md#guardrails) | Checks that block unsafe input or output | 11 |
| [Vision-language model](../glossary/terms.md#vision-language-model-vlm) | An LLM that can see images | 12 |
| [Modality](../glossary/terms.md#modality) | A kind of data: text, image, audio, video | 12 |
| [Function calling](../glossary/terms.md#function-calling) | Model asks your code to run a function | 13 |
| [MCP](../glossary/terms.md#mcp-model-context-protocol) | Standard plug between AI apps and tool servers | 13 |
| [JSON-RPC](../glossary/terms.md#json-rpc) | The message format MCP speaks | 13 |
| [Agent skill](../glossary/terms.md#agent-skill) | A loadable folder of instructions and scripts | 13 |
| [Prompt injection](../glossary/terms.md#prompt-injection) | Text that hijacks your instructions | 13 |

## Agents (Phases 14 to 16)

| Term | Plain English | Phase |
|---|---|---|
| [Agent](../glossary/terms.md#agent) | An LLM choosing its own steps in a loop | 14 |
| [ReAct](../glossary/terms.md#react) | Alternate thinking and acting | 14 |
| [Agent harness](../glossary/terms.md#agent-harness) | The program that runs the agent loop | 14 |
| [Agent memory](../glossary/terms.md#agent-memory) | What the agent keeps between steps | 14 |
| [Verification gate](../glossary/terms.md#verification-gate) | A check that must pass before "done" | 14 |
| [Reviewer agent](../glossary/terms.md#reviewer-agent) | A second agent that grades the work | 14 |
| [Human-in-the-loop](../glossary/terms.md#human-in-the-loop-hitl) | A person approves risky steps | 15 |
| [Sandbox](../glossary/terms.md#sandbox) | An isolated place to act safely | 15 |
| [Durable execution](../glossary/terms.md#durable-execution) | Resume after a crash instead of restarting | 15 |
| [Handoff](../glossary/terms.md#handoff) | Pass the conversation to another agent | 16 |
| [Swarm](../glossary/terms.md#swarm) | Many agents with no central boss | 16 |

## Shipping (Phases 17 to 19)

| Term | Plain English | Phase |
|---|---|---|
| [Prefill](../glossary/terms.md#prefill) | Reading the whole prompt at once | 17 |
| [Continuous batching](../glossary/terms.md#continuous-batching) | Swap requests in and out of the batch every step | 17 |
| [TTFT](../glossary/terms.md#time-to-first-token-ttft) | Wait before the first token appears | 17 |
| [Goodput](../glossary/terms.md#goodput) | Throughput that meets the latency target | 17 |
| [Model router](../glossary/terms.md#model-router) | Send each request to the cheapest capable model | 17 |
| [Semantic cache](../glossary/terms.md#semantic-cache) | Reuse answers for same-meaning questions | 17 |
| [Canary release](../glossary/terms.md#canary-release) | Roll out to a few users first | 17 |
| [SLO](../glossary/terms.md#service-level-objective-slo) | The reliability target you promise | 17 |
| [Observability](../glossary/terms.md#observability) | Seeing what the system did and why | 17 |
| [Alignment](../glossary/terms.md#alignment) | The system pursues what we intend | 18 |
| [Goodhart's law](../glossary/terms.md#goodharts-law) | A target measure stops being a good measure | 18 |
| [Jailbreak](../glossary/terms.md#jailbreak) | Input that bypasses safety training | 18 |
| [Red teaming](../glossary/terms.md#red-teaming) | Attack your own system first | 18 |
| [Defense in depth](../glossary/terms.md#defense-in-depth) | Several independent safety layers | 18 |
| [Evaluation](../glossary/terms.md#evaluation-eval) | Repeatable scoring on fixed cases | 19 |
| [Pass@k](../glossary/terms.md#passk) | At least one of k tries passes | 19 |
