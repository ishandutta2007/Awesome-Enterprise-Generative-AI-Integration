<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Generative AI Integration Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Generative AI Integration

**Curated Ecosystem of Enterprise AI Gateways, Permission-Aware RAG, Agentic Workflow Orchestration, High-Throughput LLM Serving, Guardrails & LLMOps Observability**

*Last updated: December 2026*

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Generative AI Integration**. Designed for AI platform engineers, enterprise architects, CDOs, and full-stack AI developers, it covers unified OpenAI-compatible model routing, RBAC-enforced Retrieval-Augmented Generation (RAG), Model Context Protocol (MCP) tool integrations, PII/prompt-injection guardrails, and token-level cost and latency observability.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The **Enterprise Generative AI Integration** market is estimated at **$24.5B–$31.3B in 2026** (with broader enterprise AI infrastructure and application spend exceeding **$37B+**), growing at a **36%–42% CAGR**. The sector exhibits a **dual market structure**: **highly concentrated** at the foundation model and cloud hyperscaler layer (dominated by Google, Amazon, Anthropic, OpenAI, and Microsoft), yet **heavily fragmented** at the application, RAG, AI gateway, and agentic workflow layers where thousands of specialized vendors and open-source projects compete.

---

## 🏢 SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation / Market Cap) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Gemini Enterprise & Vertex AI](https://google.com)** | Enterprise AI platform integrating Gemini models natively into Google Workspace alongside Vertex AI Model Garden, Grounding with Google Search/enterprise data, and Agent Builder. | Workspace Business Starter **$7/user/mo** (annual); Gemini Enterprise Business **$21/seat/mo** | AI Studio free tier (**$0**): Flash/Flash-Lite models only, RPM/daily quotas, ~5,000 free Search grounding prompts/mo; GCP **$300 credit for 90 days** | **~$3.5T–$3.6T** market cap (Alphabet) |
| **[Amazon Bedrock](https://amazon.com)** | Fully managed AWS service offering unified API access to leading foundation models, Knowledge Bases for RAG, Bedrock Guardrails, Agents, and private VPC deployment with IAM governance. | On-demand pay-as-you-go from **~$0.035/1M input tokens** (e.g., Amazon Nova Micro/Lite); 50% off Batch mode | No permanent Bedrock free tier; AWS Free Tier covers **1M Lambda reqs/mo** & S3; limited-time promotional/hackathon credits for testing | **~$2.92T–$2.95T** market cap (Amazon) |
| **[Anthropic Claude for Enterprise](https://anthropic.com)** | Enterprise AI assistant and API platform renowned for large context windows, deep codebase/document synthesis, Artifacts, Model Context Protocol (MCP) connectors, and strict data privacy. | Pro **$20/mo** ($17/mo annual); Team **$20/seat/mo** (annual); Enterprise **~$20/seat/mo** + API usage (20+ seats) | Free forever (**$0**) with dynamic rolling **5-hour & weekly usage caps** (defaults to Sonnet models) | **~$1.8T–$2.0T+** market cap (Nasdaq: ANT) |
| **[OpenAI ChatGPT Enterprise & Enterprise API](https://openai.com)** | Enterprise generative AI platform offering SOC 2 compliance, zero data retention agreements, SSO/SCIM provisioning, custom GPTs, and high-throughput API access to reasoning and multimodal models. | Plus **$20/mo**; Business **$20/user/mo** (annual) / $25 monthly; Enterprise **~$60/user/mo** est. | Free forever (**$0**) with baseline model access and dynamic rolling **5-hour message caps** | **~$500B+** valuation |
| **[Palantir AIP (Artificial Intelligence Platform)](https://palantir.com)** | Enterprise AI operating system binding commercial and open-weight LLMs directly to organizational Ontologies, live ERP/operational data, and granular role-based security governance. | Free Developer Tier (**$0**); Production enterprise contracts custom-quoted via AIP Bootcamps | Free forever Developer Tier (**$0**) with hard-coded Control Panel resource/capacity caps (no overage charges) | **~$430B–$497B** market cap |
| **[Perplexity Enterprise Pro](https://perplexity.ai)** | AI-powered enterprise research and answer engine uniting real-time web intelligence with internal file repositories, SOC 2 security, zero data retention, and verifiable citations. | Pro **$20/mo** ($16.67/mo annual); Enterprise Pro **$40/seat/mo** ($400/seat/yr) | Free forever (**$0**): unlimited basic searches, **3 Pro Searches/day**, **1 Deep Research query/month**, auto model selection | **~$35B** valuation |
| **[Cohere](https://cohere.com)** | Enterprise-focused AI platform specializing in secure, private-cloud and VPC-deployable Command LLMs, Embed multilingual embeddings, and Rerank retrieval models for business workflows. | Production API from **$0.0375/1M input & $0.15/1M output tokens** (Command R7B); Command R **$0.15/$0.60 per 1M tokens** | Free Trial API key (**$0**): capped at **20 RPM** (chat) and **1,000 API calls/month** (non-commercial only) | **~$20.5B–$25B** valuation |
| **[Glean](https://glean.com)** | Enterprise AI work assistant and permission-aware search engine indexing 100+ workplace SaaS apps (Slack, Drive, Confluence, Jira, Salesforce) to deliver grounded answers and custom agents. | Enterprise Flex Seats **~$25–$50+/user/mo** (annual contracts typically start **~$30K–$60K/yr**) | No self-serve free tier or free public trial; sales-led demo and **paid Proof of Concept (POC)** | **~$7.2B** valuation |
| **[Writer](https://writer.com)** | Full-stack enterprise generative AI platform featuring proprietary Palmyra LLMs, Knowledge Graph RAG, brand/compliance style guardrails, and no-code AI studio apps. | Starter **$29/user/mo** (annual) or **$39/user/mo** (monthly); Enterprise custom-quoted | **14-day free trial** (no credit card) of Starter tier: max **5 users**, **1–50 GB** Knowledge Graph storage, up to **3 connectors** | **~$1.9B** valuation |
| **[Dust.tt](https://dust.tt)** | Enterprise platform for building custom AI assistants connected to internal company knowledge, structured databases, and APIs with granular workspace access controls. | Pro **$24/seat/mo** (annual) or **$30/seat/mo** (monthly) with 8,000 credits/seat/mo | **500 lifetime free credits** (one-time, no card) + **14–15 day free Pro trial** (8,000 credits/seat/mo, 1 GB storage/user) | **~$60M+** total funding (Series B; valuation undisclosed) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub Repo stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow automation platform uniting 400+ enterprise SaaS/database integrations with LangChain AI agents, vector stores, and human-in-the-loop Slack/Teams approval gates.

- **[Ollama (`ollama/ollama`)](https://github.com/ollama/ollama)** [![GitHub Repo stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Developer-favorite open-source runtime for running, packaging, and serving open-weight LLMs and embedding models locally or on private servers with a clean OpenAI-compatible REST API.

- **[Dify (`langgenius/dify`)](https://github.com/langgenius/dify)** [![GitHub Repo stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Comprehensive open-source LLM application development and agentic workflow platform featuring a visual orchestration canvas, RAG knowledge pipelines, custom API tools, and LLMOps monitoring.

- **[Open WebUI (`open-webui/open-webui`)](https://github.com/open-webui/open-webui)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers)  
  Feature-rich, self-hosted open-source AI workspace providing a ChatGPT-Enterprise-style UI with RBAC permissions, RAG document collections, web search, Pipelines plugins, and Ollama/OpenAI routing.

- **[vLLM (`vllm-project/vllm`)](https://github.com/vllm-project/vllm)** [![GitHub Repo stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  Industry-standard high-throughput open-source LLM and VLM inference serving engine delivering PagedAttention, continuous batching, and OpenAI-compatible endpoints inside private VPCs.

- **[RAGFlow (`infiniflow/ragflow`)](https://github.com/infiniflow/ragflow)** [![GitHub Repo stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=social&color=white)](https://github.com/infiniflow/ragflow/stargazers)  
  Open-source RAG engine built on deep document understanding, offering template-based chunking, grounded citations, and enterprise knowledge base workflows.

- **[Model Context Protocol Servers (`modelcontextprotocol/servers`)](https://github.com/modelcontextprotocol/servers)** [![GitHub Repo stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=social&color=white)](https://github.com/modelcontextprotocol/servers/stargazers)  
  Open-source standard and reference connector ecosystem enabling enterprise AI assistants to securely query PostgreSQL, GitHub, Slack, Google Drive, and internal REST APIs.

- **[Docling (`docling-project/docling`)](https://github.com/docling-project/docling)** [![GitHub Repo stars](https://img.shields.io/github/stars/docling-project/docling?style=social&color=white)](https://github.com/docling-project/docling/stargazers)  
  State-of-the-art open-source document parsing library from IBM Research transforming complex enterprise PDFs, Word docs, presentations, and tables into clean Markdown/JSON for accurate RAG ingestion.

- **[Mem0 (`mem0ai/mem0`)](https://github.com/mem0ai/mem0)** [![GitHub Repo stars](https://img.shields.io/github/stars/mem0ai/mem0?style=social&color=white)](https://github.com/mem0ai/mem0/stargazers)  
  Universal memory layer for AI agents and enterprise assistants, enabling persistent user, session, and organizational context across multi-turn workflows.

- **[AnythingLLM (`Mintplex-Labs/anything-llm`)](https://github.com/Mintplex-Labs/anything-llm)** [![GitHub Repo stars](https://img.shields.io/github/stars/Mintplex-Labs/anything-llm?style=social&color=white)](https://github.com/Mintplex-Labs/anything-llm/stargazers)  
  All-in-one self-hosted open-source AI application turning documents, websites, and databases into isolated multi-user RAG workspaces with no-code AI agents and embeddable chat widgets.

- **[LiteLLM (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** [![GitHub Repo stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Flagship open-source AI gateway and proxy server exposing a unified OpenAI-compatible API across 100+ cloud and self-hosted LLMs with virtual keys, budget caps, rate limits, and automatic fallbacks.

- **[CrewAI (`crewAIInc/crewAI`)](https://github.com/crewAIInc/crewAI)** [![GitHub Repo stars](https://img.shields.io/github/stars/crewAIInc/crewAI?style=social&color=white)](https://github.com/crewAIInc/crewAI/stargazers)  
  Fast, flexible open-source framework for orchestrating role-playing autonomous AI agents that collaborate on complex enterprise research, analysis, and automation tasks.

- **[Flowise (`FlowiseAI/Flowise`)](https://github.com/FlowiseAI/Flowise)** [![GitHub Repo stars](https://img.shields.io/github/stars/FlowiseAI/Flowise?style=social&color=white)](https://github.com/FlowiseAI/Flowise/stargazers)  
  Drag-and-drop open-source visual builder for rapidly prototyping and deploying customized LLM orchestration flows, RAG chatbots, and API-connected agents.

- **[LlamaIndex (`run-llama/llama_index`)](https://github.com/run-llama/llama_index)** [![GitHub Repo stars](https://img.shields.io/github/stars/run-llama/llama_index?style=social&color=white)](https://github.com/run-llama/llama_index/stargazers)  
  Leading open-source data framework for connecting custom enterprise data sources to LLMs with advanced indexing, hybrid retrieval, and agentic RAG workflows.

- **[LibreChat (`danny-avila/LibreChat`)](https://github.com/danny-avila/LibreChat)** [![GitHub Repo stars](https://img.shields.io/github/stars/danny-avila/LibreChat?style=social&color=white)](https://github.com/danny-avila/LibreChat/stargazers)  
  Enterprise-ready open-source multi-provider AI chat portal supporting OAuth2/OIDC/LDAP SSO, custom presets, Code Interpreter, MCP servers, and unified access to OpenAI, Anthropic, Bedrock, and local models.

- **[LangGraph (`langchain-ai/langgraph`)](https://github.com/langchain-ai/langgraph)** [![GitHub Repo stars](https://img.shields.io/github/stars/langchain-ai/langgraph?style=social&color=white)](https://github.com/langchain-ai/langgraph/stargazers)  
  Open-source framework for building stateful, multi-actor AI agents and human-in-the-loop tool-calling workflows with persistent checkpointing and cycles.

- **[SGLang (`sgl-project/sglang`)](https://github.com/sgl-project/sglang)** [![GitHub Repo stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  High-performance open-source serving engine for LLMs and VLMs featuring RadixAttention prefix caching, structured outputs, and fast multi-turn agent execution.

- **[Langfuse (`langfuse/langfuse`)](https://github.com/langfuse/langfuse)** [![GitHub Repo stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Leading open-source LLM engineering and observability platform offering nested trace inspection, prompt version management, token/cost analytics, and automated evaluation pipelines.

- **[Perplexica (`ItzCrazyKns/Perplexica`)](https://github.com/ItzCrazyKns/Perplexica)** [![GitHub Repo stars](https://img.shields.io/github/stars/ItzCrazyKns/Perplexica?style=social&color=white)](https://github.com/ItzCrazyKns/Perplexica/stargazers)  
  Self-hosted open-source AI-powered search engine (Perplexity alternative) combining SearXNG private meta-search with local or cloud LLMs for cited research answers.

- **[Qdrant (`qdrant/qdrant`)](https://github.com/qdrant/qdrant)** [![GitHub Repo stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  High-performance open-source vector database written in Rust, powering hybrid semantic + keyword retrieval and metadata-filtered enterprise RAG knowledge bases.

- **[Onyx / Danswer (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** [![GitHub Repo stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Premier open-source enterprise AI assistant and Glean/Dust alternative connecting 40+ workplace tools (Slack, Google Drive, Confluence, Jira, GitHub) while strictly enforcing document-level user permissions.

- **[Promptfoo (`promptfoo/promptfoo`)](https://github.com/promptfoo/promptfoo)** [![GitHub Repo stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers)  
  Open-source LLM evaluation, red-teaming, and regression testing CLI/library for benchmarking prompts, RAG accuracy, and security vulnerabilities in CI/CD pipelines.

- **[pgvector (`pgvector/pgvector`)](https://github.com/pgvector/pgvector)** [![GitHub Repo stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white)](https://github.com/pgvector/pgvector/stargazers)  
  Open-source vector similarity search extension for PostgreSQL, enabling enterprises to store and query embeddings alongside existing relational data with ACID compliance.

- **[Portkey AI Gateway (`Portkey-AI/gateway`)](https://github.com/Portkey-AI/gateway)** [![GitHub Repo stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers)  
  Blazing-fast open-source AI gateway routing across 250+ LLMs with automatic retries, semantic caching, load balancing, and guardrails hooks.

- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com/Arize-ai/phoenix)** [![GitHub Repo stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Open-source AI observability and evaluation suite built on OpenTelemetry for troubleshooting RAG retrieval relevance, agent tool calls, and model drift.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com/microsoft/presidio)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Open-source context-aware PII detection and anonymization SDK used to scrub sensitive names, SSNs, credit cards, and medical identifiers before sending prompts to external LLM APIs.

- **[NVIDIA NeMo Guardrails (`NVIDIA/NeMo-Guardrails`)](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub Repo stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers)  
  Programmable open-source toolkit for adding topical, safety, jailbreak, and hallucination guardrails to LLM-based enterprise conversational systems.

- **[Guardrails AI (`guardrails-ai/guardrails`)](https://github.com/guardrails-ai/guardrails)** [![GitHub Repo stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework for adding structural, type, and quality guarantees to LLM outputs using composable validators and Pydantic schemas.

- **[LLM Guard (`protectai/llm-guard`)](https://github.com/protectai/llm-guard)** [![GitHub Repo stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Comprehensive open-source security toolkit scanning LLM prompts and outputs in real time for PII leakage, prompt injections, toxicity, and secrets.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Please keep descriptions factual, include official links, and follow the existing formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Generative-AI-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Generative-AI-Integration&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Generative AI Integration**! If you found this curated list helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team and network
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

This repository is a community-curated informational resource. Pricing, free tier limits, valuations, and GitHub Stars_Counts are subject to change over time. Always verify current terms and capabilities on each vendor's official website.
