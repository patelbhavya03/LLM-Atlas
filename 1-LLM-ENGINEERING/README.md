# 🧠 Large Language Models & LLM Engineering (2026 Edition)

[⬅️ Return to Main Directory](../README.md)

[![Curriculum](https://img.shields.io/badge/CURRICULUM-LLM%20ENGINEERING-blue?style=for-the-badge)](#-complete-learning-roadmap)
[![Research](https://img.shields.io/badge/FOCUS-RESEARCH%20PAPERS-purple?style=for-the-badge)](./RESEARCH-PAPERS/)
[![Framework](https://img.shields.io/badge/FRAMEWORK-PyTorch-ee4c2c?style=for-the-badge&logo=pytorch)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](../LICENSE)

A structured, research-first learning vault for understanding **Large Language Models from mathematical foundations to modern reasoning systems**. This directory brings together a progressive curriculum, original research papers, implementation exercises, visual learning tools, and trusted documentation.

The goal is not to collect links or passively watch tutorials. The goal is to understand the research, derive the important mechanisms, implement core ideas, and critically evaluate results.

---

## 🧭 Complete Learning Roadmap

```mermaid
flowchart TD
    A["01 · Mathematics for LLMs"] --> B["02 · Neural Networks & Deep Learning"]
    B --> C["03 · NLP, Tokenization & Embeddings"]
    C --> D["04 · Transformer Architecture"]
    D --> E["05 · LLM Pretraining"]
    E --> F["06 · Fine-Tuning & Alignment"]
    F --> G["07 · Reasoning Models"]
    G --> H["08 · Inference & Optimization"]
    H --> I["09 · RAG & Vector Databases"]
    I --> J["10 · Agents & Tool Use"]
    J --> K["11 · Evaluation, Safety & Research"]
```

---

## 📚 Curriculum & Curated Resources

### 01. Mathematics for LLMs — The Foundation

- **Primary Goal:** Build the mathematical intuition required to understand neural networks, attention, optimization, and language-model training.
- **Key Concepts:** Vectors, matrices, matrix multiplication, dot products, derivatives, gradients, chain rule, probability distributions, conditional probability, logarithms, entropy, and cross-entropy.
- **Study Resources:**
  - [3Blue1Brown — Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra) — Visual intuition for vectors, matrices, and transformations.
  - [3Blue1Brown — Essence of Calculus](https://www.3blue1brown.com/topics/calculus) — Visual intuition for derivatives and integrals.
  - [Khan Academy — Linear Algebra](https://www.khanacademy.org/math/linear-algebra) — Structured practice.
  - [StatQuest](https://www.youtube.com/@statquest) — Probability, statistics, and machine-learning explanations.

### 02. Neural Networks & Deep Learning

- **Primary Goal:** Understand how neural networks learn through forward propagation, loss computation, backpropagation, and optimization.
- **Key Concepts:** Perceptrons, MLPs, activation functions, loss functions, computational graphs, backpropagation, SGD, Adam, regularization, and normalization.
- **Study Resources:**
  - [PyTorch Tutorials](https://pytorch.org/tutorials/) — Implement and train neural networks.
  - [Dive into Deep Learning](https://d2l.ai/) — Interactive deep-learning textbook.
  - [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) — Build neural networks step by step.

### 03. NLP, Tokenization & Embeddings

- **Primary Goal:** Understand how text becomes numerical representations that language models can process.
- **Key Concepts:** NLP evolution, n-grams, RNNs, LSTMs, subword tokenization, BPE, WordPiece, token IDs, embedding matrices, and positional information.
- **Study Resources:**
  - [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/) — Tokenizers, Transformers, datasets, and NLP workflows.
  - [The Illustrated Word2vec](https://jalammar.github.io/illustrated-word2vec/) — Visual introduction to word embeddings.
  - [Sentence Transformers Documentation](https://www.sbert.net/) — Embedding models and semantic search.

### 04. Transformer Architecture

- **Primary Goal:** Understand the original Transformer architecture and how modern GPT-style decoder-only models are built.
- **Key Concepts:** Scaled dot-product attention, self-attention, cross-attention, query/key/value matrices, multi-head attention, positional encoding, residual connections, layer normalization, encoder-decoder, causal masking, and decoder-only architectures.
- **Foundational Paper:**
  - [Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762) — Vaswani et al.
- **Study Resources:**
  - [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/) — Line-by-line annotated implementation.
  - [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — Visual explanation of the architecture.
  - [The Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/) — Visual explanation of GPT-style language models.

### 05. LLM Pretraining

- **Primary Goal:** Understand how large language models are trained on large text corpora.
- **Key Concepts:** Data curation, deduplication, filtering, tokenizer training, next-token prediction, causal language modeling, loss masking, batching, learning-rate schedules, checkpoints, distributed training, and scaling laws.
- **Study Resources:**
  - [Stanford CS336 — Language Modeling from Scratch](https://cs336.stanford.edu/) — Technical course on building language models.
  - [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/index) — Model and training APIs.
  - [nanoGPT](https://github.com/karpathy/nanoGPT) — A compact GPT training implementation to study.

### 06. Fine-Tuning & Alignment

- **Primary Goal:** Understand how pretrained models are adapted to follow instructions and align with preferences.
- **Key Concepts:** Supervised fine-tuning (SFT), instruction datasets, parameter-efficient fine-tuning (PEFT), LoRA, QLoRA, preference data, reward models, RLHF, DPO, and evaluation.
- **Study Resources:**
  - [Hugging Face PEFT](https://huggingface.co/docs/peft/index) — Parameter-efficient fine-tuning.
  - [TRL Documentation](https://huggingface.co/docs/trl/index) — Post-training and alignment methods.
  - [LoRA Paper (2021)](https://arxiv.org/abs/2106.09685)
  - [Direct Preference Optimization (2023)](https://arxiv.org/abs/2305.18290)

### 07. Reasoning Models

- **Primary Goal:** Study methods that improve multi-step problem solving and reasoning behavior, including inference-time and training-time approaches.
- **Key Concepts:** Chain-of-thought prompting, inference scaling, test-time compute, process and outcome supervision, reinforcement learning with verifiable rewards (RLVR), GRPO, and distillation.
- **Study Resources:**
  - [Let's Verify Step by Step (2023)](https://arxiv.org/abs/2305.20050)
  - [DeepSeek-R1 (2025)](https://arxiv.org/abs/2501.12948)
  - [DeepSeekMath (2024)](https://arxiv.org/abs/2402.03300)
  - [OpenAI Spinning Up](https://spinningup.openai.com/en/latest/) — Reinforcement-learning foundations.

### 08. Inference & Optimization

- **Primary Goal:** Understand how trained LLMs generate tokens efficiently and how inference systems reduce latency and memory use.
- **Key Concepts:** Greedy decoding, sampling, temperature, top-k, top-p, KV cache, quantization, batching, speculative decoding, throughput, latency, and serving.
- **Study Resources:**
  - [vLLM Documentation](https://docs.vllm.ai/)
  - [Hugging Face Text Generation](https://huggingface.co/docs/transformers/main/en/generation_strategies)
  - [llama.cpp](https://github.com/ggml-org/llama.cpp)

### 09. RAG & Vector Databases

- **Primary Goal:** Connect language models to external knowledge and understand retrieval-grounded generation.
- **Key Concepts:** Document parsing, chunking, embeddings, vector similarity, approximate nearest neighbors, retrieval, reranking, context construction, and RAG evaluation.
- **Study Resources:**
  - [Original RAG Paper (2020)](https://arxiv.org/abs/2005.11401)
  - [Sentence Transformers](https://www.sbert.net/)
  - [Chroma Documentation](https://docs.trychroma.com/)
  - [FAISS](https://github.com/facebookresearch/faiss)

### 10. Agents & Tool Use

- **Primary Goal:** Understand systems in which LLMs select tools, interact with external systems, and execute multi-step tasks.
- **Key Concepts:** Tool/function calling, structured outputs, planning, state, memory, orchestration, agent loops, and evaluation.
- **Study Resources:**
  - [ReAct Paper (2022)](https://arxiv.org/abs/2210.03629)
  - [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/)
  - [Model Context Protocol](https://modelcontextprotocol.io/)

### 11. Evaluation, Safety & Research

- **Primary Goal:** Learn to measure model quality, test reliability, identify limitations, and read research critically.
- **Key Concepts:** Perplexity, benchmark design, reasoning evaluation, human evaluation, hallucination, robustness, bias, red-teaming, safety, reproducibility, and ablation studies.
- **Study Resources:**
  - [HELM](https://crfm.stanford.edu/helm/latest/)
  - [EleutherAI Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness)
  - [Papers with Code](https://paperswithcode.com/)

---

## 📄 Foundational Research Papers

| Paper | Year | Area | Link |
|---|---:|---|---|

1. [Attention Is All You Need](https://arxiv.org/abs/1706.03762) ⭐ — Transformer Architecture
2. [GPT-1: Improving Language Understanding by Generative Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf) ⭐ — Generative Pretraining
3. [GPT-2: Language Models are Unsupervised Multitask Learners](https://d4mucfpksywv.cloudfront.net/better-language-models/language-models.pdf) ⭐ — Language Modeling and Task Transfer
4. [Adam: A Method for Stochastic Optimization](https://arxiv.org/abs/1412.6980) — Optimizer
5. [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385) — Residual Connections
6. [Understanding Deep Learning Requires Rethinking Generalization](https://arxiv.org/abs/1611.03530) — Generalization
7. [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) — Model Size, Data and Compute
8. [Training Language Models to Follow Instructions with Human Feedback](https://arxiv.org/abs/2203.02155) — Instruction Following and RLHF


See the [Research Papers Directory](./RESEARCH-PAPERS/README.md) for reading notes and additional papers.

---

## 🛠️ Tools & Visual Learning

| Tool | Purpose | Link |
|---|---|---|
| The Illustrated Transformer | Visual Transformer explanation | [Open](https://jalammar.github.io/illustrated-transformer/) |
| The Annotated Transformer | Code walkthrough | [Open](https://nlp.seas.harvard.edu/annotated-transformer/) |
| Hugging Face | Models, datasets, tokenizers, demos | [Open](https://huggingface.co/) |
| PyTorch | Deep-learning framework | [Open](https://pytorch.org/) |
| Papers with Code | Papers and implementations | [Open](https://paperswithcode.com/) |
| LLM Visualizer | To be added after your direct link is shared | [Tools index](./TOOLS-AND-VISUALIZERS/README.md) |

Browse [Tools & Visualizers](./TOOLS-AND-VISUALIZERS/README.md) for the dedicated directory. Add each tool with its direct URL, purpose, useful features, and limitations.

---

## 🧪 Implementation & Research Workflow

For every major topic:

1. **Understand the problem:** Identify what earlier methods could not do.
2. **Read the paper:** Start with the abstract, introduction, architecture figures, method, experiments, and limitations.
3. **Understand the math:** Derive key equations and tensor shapes.
4. **Visualize:** Use diagrams or interactive tools to inspect data flow.
5. **Implement:** Build a small, testable version in Python/PyTorch.
6. **Evaluate:** Compare outputs against expected behavior or a baseline.
7. **Document:** Record sources, assumptions, results, and unresolved questions.

### Paper note template

Use [`RESEARCH-PAPERS/PAPER-NOTE-TEMPLATE.md`](./RESEARCH-PAPERS/PAPER-NOTE-TEMPLATE.md) for every paper. Separate:
- What the authors claim
- What the experiments demonstrate
- Your own interpretation
- What you have independently reproduced

---

## 📁 Directory Guide

| Folder | Contents |
|---|---|
| [`CURRICULUM/`](./CURRICULUM/README.md) | Ordered topic checklist and learning roadmap |
| [`RESEARCH-PAPERS/`](./RESEARCH-PAPERS/README.md) | Foundational papers, reading notes, and paper template |
| [`TOOLS-AND-VISUALIZERS/`](./TOOLS-AND-VISUALIZERS/README.md) | Research-paper visualizers and interactive learning tools |
| [`IMPLEMENTATIONS/`](./IMPLEMENTATIONS/README.md) | From-scratch Python/PyTorch experiments |
| [`PROJECTS/`](./PROJECTS/README.md) | Larger applied LLM engineering projects |
| [`RESOURCES/`](./RESOURCES/README.md) | Courses, documentation, datasets, and reference links |

---

[⬅️ Return to Main Directory](../README.md)
