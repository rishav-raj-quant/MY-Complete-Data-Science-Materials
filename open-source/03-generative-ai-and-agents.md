# Generative AI, Agents and Model Infrastructure

This catalogue separates model foundations, agent/application frameworks, inference infrastructure and fast-moving examples. Learn the underlying concepts before adopting an agent framework.

## Major labs and technology-company projects

| Project | Publisher / owner | What to study |
|---|---|---|
| [Codex](https://github.com/openai/codex) | OpenAI | Coding-agent workflows and software task automation |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | OpenAI | Agent orchestration, tools and handoffs |
| [Claude Code](https://github.com/anthropics/claude-code) | Anthropic | Terminal-based coding-agent workflows |
| [Anthropic Skills](https://github.com/anthropics/skills) | Anthropic | Reusable skill examples and agent instructions |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Google | Terminal-based AI assistant and tool workflows |
| [Google Skills](https://github.com/google/skills) | Google | Reusable skill examples |
| [Hugging Face Transformers](https://github.com/huggingface/transformers) | Hugging Face | Model loading, tokenization, training and inference |
| [Hugging Face Skills](https://github.com/huggingface/skills) | Hugging Face | Model- and dataset-oriented agent skills |
| [PyTorch](https://github.com/pytorch/pytorch) | PyTorch Foundation | Deep-learning foundations |
| [JAX](https://github.com/jax-ml/jax) | JAX ecosystem | Accelerated numerical computing |
| [LiteRT](https://github.com/google-ai-edge/LiteRT) | Google AI Edge | On-device ML inference |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Microsoft | AI application integration and orchestration |
| [AutoGen](https://github.com/microsoft/autogen) | Microsoft | Multi-agent application patterns; check current project guidance |
| [ONNX](https://github.com/onnx/onnx) | ONNX ecosystem | Model interchange and deployment interoperability |

## RAG, agents and application frameworks

| Project | Publisher / owner | What to study |
|---|---|---|
| [LangChain](https://github.com/langchain-ai/langchain) | LangChain | Components for LLM applications |
| [LangGraph](https://github.com/langchain-ai/langgraph) | LangChain | Stateful agent workflows and control flow |
| [LlamaIndex](https://github.com/run-llama/llama_index) | LlamaIndex | Data ingestion, retrieval and RAG |
| [Haystack](https://github.com/deepset-ai/haystack) | deepset | Modular search and RAG pipelines |
| [DSPy](https://github.com/stanfordnlp/dspy) | Stanford NLP | Programming and optimizing LM pipelines |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Infinity / RAGFlow | Document-centric retrieval and RAG |
| [MCP Servers directory](https://github.com/punkpeye/awesome-mcp-servers) | Community | Discover MCP server examples; audit each server separately |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl | Crawling and extracting web content for AI/data workflows |
| [Browser Use](https://github.com/browser-use/browser-use) | Browser Use | Browser automation for agents |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Crawl4AI community | Web crawling for AI and data projects |
| [Vercel AI SDK](https://github.com/vercel/ai) | Vercel | AI application interfaces and streaming in web apps |
| [LiteLLM](https://github.com/BerriAI/litellm) | BerriAI | Unified model-provider gateway patterns |

## Local and high-throughput inference

| Project | Publisher / owner | What to study |
|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | Ollama | Running models locally |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | ggml community | Quantized local inference |
| [vLLM](https://github.com/vllm-project/vllm) | vLLM community | High-throughput LLM serving |
| [SGLang](https://github.com/sgl-project/sglang) | SGLang community | Efficient serving and structured generation |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA | GPU-optimized model inference |
| [Triton Inference Server](https://github.com/triton-inference-server/server) | NVIDIA | Serving multiple model types |
| [DeepSpeed](https://github.com/microsoft/DeepSpeed) | Microsoft | Distributed and memory-efficient model training |
| [MLX](https://github.com/ml-explore/mlx) | Apple | ML on Apple silicon |

## Community agent projects to study carefully

- [OpenClaw](https://github.com/openclaw/openclaw) — open agent platform and integrations.
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) — agent workflows and tool use.

These projects can illustrate emerging agent designs. Before running any agent with access to files, shell commands, browser sessions or credentials, inspect permissions, sandboxing, network access, telemetry, dependencies and security advisories. Do not connect a new agent to personal or work accounts just to experiment.

## Suggested practical order

1. Understand tokens, embeddings, context windows, sampling, tool calls and model evaluation.
2. Build a small retrieval pipeline with a small document set.
3. Add retrieval evaluation, citations, refusal tests and prompt-injection tests.
4. Use one orchestration framework—LangGraph or LlamaIndex is enough to start.
5. Add a small, allow-listed tool interface; log every tool call.
6. Serve a local model with Ollama, then study vLLM when throughput matters.
7. Add Docker, authentication, rate limits, cost monitoring and observability.

## Suggested project

Build a **public-document research assistant** using non-confidential policy or financial reports. Show source passages, measure retrieval quality, test unsupported questions, log token/cost usage and make tool permissions read-only by default.

An agent that can act is not automatically better than a deterministic workflow. Prefer the simplest architecture that meets the task reliably.
