# Top Open Source AI Tools

A curated list of the most useful open source AI tools on GitHub, grouped by the job you need done. Every entry links to its GitHub repository.

This list covers 74 projects across running models locally, building agents, coding assistants, retrieval, evaluation, and a dedicated section for PHP, Laravel and WordPress developers.

## Contents

* [Run models locally](#run-models-locally)
* [Chat interfaces](#chat-interfaces)
* [Agent frameworks and assistants](#agent-frameworks-and-assistants)
* [Workflow and app builders](#workflow-and-app-builders)
* [AI coding tools](#ai-coding-tools)
* [MCP and tool use](#mcp-and-tool-use)
* [Models, training and fine tuning](#models-training-and-fine-tuning)
* [Image, audio and speech](#image-audio-and-speech)
* [RAG, data and vector search](#rag-data-and-vector-search)
* [Observability, evaluation and gateways](#observability-evaluation-and-gateways)
* [PHP, Laravel and WordPress](#php-laravel-and-wordpress)
* [Where to start](#where-to-start)
* [About this list](#about-this-list)

## Run models locally

Engines and apps for running open models on your own hardware.

* [Jan](https://github.com/janhq/jan): An offline, ChatGPT style desktop app that runs on your machine.
* [llama.cpp](https://github.com/ggml-org/llama.cpp): The C and C++ inference engine behind much of the local AI ecosystem. Strong on CPUs and Apple Silicon.
* [LocalAI](https://github.com/mudler/LocalAI): A self hosted, OpenAI compatible API for running models locally.
* [mistral.rs](https://github.com/EricLBuehler/mistral.rs): A fast LLM inference engine written in Rust.
* [MLC LLM](https://github.com/mlc-ai/mlc-llm): Compile and run language models across phones, browsers and GPUs.
* [Ollama](https://github.com/ollama/ollama): Download and run open models locally with one command and a simple API.
* [SGLang](https://github.com/sgl-project/sglang): A fast serving framework for large language and multimodal models.
* [vLLM](https://github.com/vllm-project/vllm): A high throughput inference and serving engine for GPUs.
* [whisper.cpp](https://github.com/ggml-org/whisper.cpp): Speech recognition with Whisper models in plain C and C++.

## Chat interfaces

Self hosted front ends for talking to local and hosted models.

* [LibreChat](https://github.com/danny-avila/LibreChat): A self hosted chat app with many providers, agents and plugins.
* [Open WebUI](https://github.com/open-webui/open-webui): A self hosted AI interface that works with Ollama and OpenAI compatible APIs. Check its license terms, which include branding conditions.

## Agent frameworks and assistants

Build agents that plan, call tools and automate work.

* [Agent Development Kit](https://github.com/google/adk-python): Google's code first toolkit for building and deploying agents.
* [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT): A long running project for building and running autonomous agents. Its license is split, so read it first.
* [Browser Use](https://github.com/browser-use/browser-use): Let AI agents control a web browser and complete tasks on websites.
* [CrewAI](https://github.com/crewAIInc/crewAI): Orchestrate role playing, collaborating AI agents.
* [LangChain](https://github.com/langchain-ai/langchain): A widely used framework for building applications with language models.
* [LangGraph](https://github.com/langchain-ai/langgraph): Build stateful, controllable agent workflows as graphs.
* [LlamaIndex](https://github.com/run-llama/llama_index): A data framework for connecting your own data to language models.
* [Mastra](https://github.com/mastra-ai/mastra): A TypeScript framework for agents, workflows and tools.
* [OpenAI Agents SDK](https://github.com/openai/openai-agents-python): A lightweight Python framework for multi agent workflows.
* [OpenClaw](https://github.com/openclaw/openclaw): A personal AI assistant you run on your own devices and connect to your chat apps.
* [PydanticAI](https://github.com/pydantic/pydantic-ai): A Python agent framework built around typed, validated outputs.
* [smolagents](https://github.com/huggingface/smolagents): A small library for agents that think and act in code.

## Workflow and app builders

Visual tools for building AI features without starting from scratch.

* [Dify](https://github.com/langgenius/dify): A platform for building agentic workflows and AI apps. It uses a modified license with extra conditions, so read it first.
* [Flowise](https://github.com/FlowiseAI/Flowise): A drag and drop builder for chatbots and agent flows.
* [Langflow](https://github.com/langflow-ai/langflow): A visual builder for agents and retrieval workflows.
* [n8n](https://github.com/n8n-io/n8n): Workflow automation with AI nodes. Source available under a fair code license, not a standard open source license.

## AI coding tools

Open source assistants and agents for writing and reviewing code.

* [Aider](https://github.com/Aider-AI/aider): AI pair programming in your terminal, working directly with git.
* [Cline](https://github.com/cline/cline): An autonomous coding agent that lives in your editor.
* [Codex CLI](https://github.com/openai/codex): OpenAI's coding agent for the terminal, written mostly in Rust.
* [Continue](https://github.com/continuedev/continue): An open source coding assistant for your editor and CI.
* [Gemini CLI](https://github.com/google-gemini/gemini-cli): Google's open source AI agent for the terminal.
* [Goose](https://github.com/block/goose): An extensible local AI agent that can run tasks and use tools.
* [OpenCode](https://github.com/anomalyco/opencode): An open source coding agent for the terminal that works with many model providers.
* [OpenHands](https://github.com/OpenHands/OpenHands): A platform for AI software development agents.
* [Roo Code](https://github.com/RooCodeInc/Roo-Code): A team of AI agents inside your editor.
* [Tabby](https://github.com/TabbyML/tabby): A self hosted AI coding assistant.

## MCP and tool use

The Model Context Protocol connects models to tools and data.

* [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers): A large, curated list of MCP servers.
* [Context7](https://github.com/upstash/context7): An MCP server that gives agents up to date library documentation.
* [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk): The official Python SDK for building MCP servers and clients.
* [MCP servers](https://github.com/modelcontextprotocol/servers): Reference implementations of Model Context Protocol servers.
* [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk): The official TypeScript SDK for MCP.
* [Playwright MCP](https://github.com/microsoft/playwright-mcp): An MCP server that lets agents drive a browser through Playwright.

## Models, training and fine tuning

Libraries for working with and customizing models.

* [Axolotl](https://github.com/axolotl-ai-cloud/axolotl): A tool for configuring and running fine tuning jobs.
* [Diffusers](https://github.com/huggingface/diffusers): Pretrained diffusion models for images, audio and video.
* [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory): Fine tune many language models with a unified interface.
* [PyTorch](https://github.com/pytorch/pytorch): The deep learning framework most open models are built on.
* [Transformers](https://github.com/huggingface/transformers): The standard library for pretrained models across text, vision and audio.
* [Unsloth](https://github.com/unslothai/unsloth): Faster, lower memory fine tuning of language models.

## Image, audio and speech

Generate and transcribe media with open tools.

* [ComfyUI](https://github.com/comfyanonymous/ComfyUI): A node based interface for building image and video generation workflows.
* [faster-whisper](https://github.com/SYSTRAN/faster-whisper): A faster Whisper implementation with lower memory use.
* [Stable Diffusion web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui): A browser interface for Stable Diffusion.
* [Whisper](https://github.com/openai/whisper): OpenAI's general purpose speech recognition model.

## RAG, data and vector search

Store, search and prepare data for retrieval.

* [Chroma](https://github.com/chroma-core/chroma): An open source embedding database.
* [Crawl4AI](https://github.com/unclecode/crawl4ai): A web crawler that produces clean data for language models.
* [Firecrawl](https://github.com/firecrawl/firecrawl): Turn websites into clean data for AI. Licensed under AGPL.
* [Milvus](https://github.com/milvus-io/milvus): A cloud native vector database built for scale.
* [pgvector](https://github.com/pgvector/pgvector): Vector similarity search inside PostgreSQL.
* [Qdrant](https://github.com/qdrant/qdrant): A vector database and similarity search engine written in Rust.
* [RAGFlow](https://github.com/infiniflow/ragflow): A retrieval augmented generation engine with deep document understanding.
* [Weaviate](https://github.com/weaviate/weaviate): An open source vector database with hybrid search.

## Observability, evaluation and gateways

Monitor, test and route model calls in production.

* [Arize Phoenix](https://github.com/Arize-ai/phoenix): Observability and evaluation for AI applications.
* [Langfuse](https://github.com/langfuse/langfuse): Tracing, evaluation and prompt management for LLM apps.
* [LiteLLM](https://github.com/BerriAI/litellm): Call many model providers through one OpenAI style interface, with a proxy server.
* [promptfoo](https://github.com/promptfoo/promptfoo): Test and red team prompts, agents and RAG pipelines.

## PHP, Laravel and WordPress

AI tooling for the PHP ecosystem.

* [Laravel AI SDK](https://github.com/laravel/ai): The official Laravel package for agents, text, images, audio and embeddings across providers.
* [Laravel Boost](https://github.com/laravel/boost): A Laravel focused MCP server and guidelines that help AI agents write better Laravel code.
* [Laravel MCP](https://github.com/laravel/mcp): Build MCP servers inside Laravel applications.
* [LLPhant](https://github.com/theodo-group/LLPhant): A PHP generative AI framework inspired by LangChain and LlamaIndex.
* [MCP PHP SDK](https://github.com/modelcontextprotocol/php-sdk): The official PHP SDK for the Model Context Protocol.
* [OpenAI PHP client](https://github.com/openai-php/client): A community maintained PHP client for the OpenAI API.
* [Prism](https://github.com/prism-php/prism): A fluent Laravel package for working with many LLM providers.
* [WordPress AI](https://github.com/WordPress/ai): The WordPress AI plugin that brings AI features and experiments into the editor.
* [WordPress MCP Adapter](https://github.com/WordPress/mcp-adapter): Exposes WordPress abilities to AI agents through MCP.

## Where to start

* **Try a model on your own computer:** Ollama is the simplest way in. Add Open WebUI or LibreChat if you want a chat interface.
* **Build an agent in Python:** LangGraph, the OpenAI Agents SDK and PydanticAI are good places to begin.
* **Add AI to a Laravel app:** the Laravel AI SDK is the official option. Prism and LLPhant are community alternatives.
* **Help your coding agent understand Laravel:** Laravel Boost gives agents Laravel specific tools and guidelines.
* **Automate without much code:** n8n, Flowise and Langflow let you build flows visually.

## About this list

* Compiled in November 2026 from project repositories and community roundups.
* Star counts are left out on purpose, since they go stale quickly. Open the repository to see current activity.
* "Open source" is used loosely. Some popular projects use custom, split or source available licenses. Where that is known it is noted in the entry, but always read the project's license before commercial use.
* Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). Maintained by Farjad Tahir.
