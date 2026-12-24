# Awesome-Enterprise-Generative-AI-Integration

## Top Enterprise Generative AI Integration Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Enterprise AI Gateways & Model Routing, Permission-Aware Enterprise Search & RAG, Agentic Workflow Orchestration, High-Throughput LLM Serving, Guardrails & LLMOps Observability*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Generative AI Integration**. These platforms, AI gateways, and orchestration frameworks embed foundation models securely into existing corporate workflows—providing unified OpenAI-compatible model routing, RBAC-enforced Retrieval-Augmented Generation (RAG) across internal knowledge silos, Model Context Protocol (MCP) tool integrations, PII/prompt-injection guardrails, and token-level cost and latency observability.



**Examples** include Palantir AIP Generative AI Integrations, OpenAI Enterprise, Anthropic Claude for Enterprise, Google Gemini Enterprise & Vertex AI, Amazon Bedrock, Cohere, Writer, Glean, Dust.tt, and Perplexity Enterprise (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, unified LLM gateways & proxies (LiteLLM, Portkey AI Gateway, Bifrost), permission-aware enterprise AI assistants & RAG suites (Onyx/Danswer, Open WebUI, AnythingLLM, LibreChat, Dify), high-throughput inference engines (vLLM, SGLang, Ollama), and AI guardrails/observability stacks (NeMo Guardrails, Guardrails AI, Langfuse, Arize Phoenix) — ideal for AI platform engineers, enterprise architects, CDOs, and full-stack AI developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[LiteLLM (`BerriAI/litellm`)](https://github.com)**  

  Flagship open-source AI gateway and proxy server exposing a unified OpenAI-compatible API across 100+ cloud and self-hosted LLMs with virtual keys, budget caps, rate limits, and automatic fallbacks.



- **[Onyx / Danswer (`onyx-dot-app/onyx`)](https://github.com)**  

  Premier open-source enterprise AI assistant and Glean/Dust alternative connecting 40+ workplace tools (Slack, Google Drive, Confluence, Jira, GitHub) while strictly enforcing document-level user permissions.



- **[Dify (`langgenius/dify`)](https://github.com)**  

  Comprehensive open-source LLM application development and agentic workflow platform featuring a visual orchestration canvas, RAG knowledge pipelines, custom API tools, and LLMOps monitoring.



- **[Open WebUI (`open-webui/open-webui`)](https://github.com)**  

  Feature-rich, self-hosted open-source AI workspace providing a ChatGPT-Enterprise-style UI with RBAC permissions, RAG document collections, web search, Pipelines plugins, and Ollama/OpenAI routing.



- **[LibreChat (`danny-avila/LibreChat`)](https://github.com)**  

  Enterprise-ready open-source multi-provider AI chat portal supporting OAuth2/OIDC/LDAP SSO, custom presets, Code Interpreter, MCP servers, and unified access to OpenAI, Anthropic, Bedrock, and local models.



- **[AnythingLLM (`Mintplex-Labs/anything-llm`)](https://github.com)**  

  All-in-one self-hosted open-source AI application turning documents, websites, and databases into isolated multi-user RAG workspaces with no-code AI agents and embeddable chat widgets.



- **[vLLM (`vllm-project/vllm`) & SGLang (`sgl-project/sglang`)](https://github.com)**  

  Industry-standard high-throughput open-source LLM and VLM inference serving engines delivering PagedAttention, RadixAttention, continuous batching, and OpenAI-compatible endpoints inside private VPCs.



- **[Ollama (`ollama/ollama`)](https://github.com)**  

  Developer-favorite open-source runtime for running, packaging, and serving open-weight LLMs and embedding models locally or on private servers with a clean OpenAI-compatible REST API.



- **[LangGraph (`langchain-ai/langgraph`) & LlamaIndex (`run-llama/llama_index`)](https://github.com)**  

  Leading open-source frameworks for building stateful, multi-step AI agents, enterprise RAG pipelines, and human-in-the-loop tool-calling workflows with persistent checkpointing.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation platform uniting 400+ enterprise SaaS/database integrations with LangChain AI agents, vector stores, and human-in-the-loop Slack/Teams approval gates.



- **[Model Context Protocol Servers (`modelcontextprotocol/servers`)](https://github.com)**  

  Open-source standard and reference connector ecosystem enabling enterprise AI assistants to securely query PostgreSQL, GitHub, Slack, Google Drive, and internal REST APIs.



- **[NVIDIA NeMo Guardrails (`NVIDIA/NeMo-Guardrails`)](https://github.com)**  

  Programmable open-source toolkit for adding topical, safety, jailbreak, and hallucination guardrails to LLM-based enterprise conversational systems.



- **[Guardrails AI (`guardrails-ai/guardrails`) & LLM Guard (`protectai/llm-guard`)](https://github.com)**  

  Open-source security and validation frameworks scanning LLM prompts and outputs in real time for PII leakage, prompt injections, toxicity, and JSON schema conformance.



- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com)**  

  Open-source context-aware PII detection and anonymization SDK used to scrub sensitive names, SSNs, credit cards, and medical identifiers before sending prompts to external LLM APIs.



- **[Langfuse (`langfuse/langfuse`)](https://github.com)**  

  Leading open-source LLM engineering and observability platform offering nested trace inspection, prompt version management, token/cost analytics, and automated evaluation pipelines.



- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com)**  

  Open-source AI observability and evaluation suite built on OpenTelemetry for troubleshooting RAG retrieval relevance, agent tool calls, and model drift.



- **[Qdrant (`qdrant/qdrant`) & pgvector (`pgvector/pgvector`)](https://github.com)**  

  High-performance open-source vector search engines powering hybrid semantic + keyword retrieval and metadata-filtered enterprise RAG knowledge bases.



- **[Docling (IBM Research `docling-project/docling`)](https://github.com)**  

  State-of-the-art open-source document parsing library transforming complex enterprise PDFs, Word docs, presentations, and tables into clean Markdown/JSON for accurate RAG ingestion.



- **[Perplexica (`ItzCrazyKns/Perplexica`)](https://github.com)**  

  Self-hosted open-source AI-powered search engine (Perplexity alternative) combining SearXNG private meta-search with local or cloud LLMs for cited research answers.



- **[Promptfoo (`promptfoo/promptfoo`)](https://github.com)**
