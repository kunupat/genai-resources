# GenAI Resources

A collection of GenAI resources, primarily open source or free.

## Contents

- [Agent development](#agent-development)
  - [Frameworks and orchestration](#frameworks-and-orchestration)
  - [Coding agents and IDEs](#coding-agents-and-ides)
  - [Spec driven development](#spec-driven-development)
  - [Skills and project instructions](#skills-and-project-instructions)
  - [Low code and no code](#low-code-and-no-code)
  - [Execution environments](#execution-environments)
  - [Deployment](#deployment)
  - [Agent discovery](#agent-discovery)
- [Protocols and integration](#protocols-and-integration)
  - [Agent and commerce protocols](#agent-and-commerce-protocols)
  - [Development protocols](#development-protocols)
  - [Model Context Protocol (MCP)](#model-context-protocol-mcp)
- [Knowledge and retrieval](#knowledge-and-retrieval)
  - [Vector stores](#vector-stores)
  - [Graph and tree retrieval](#graph-and-tree-retrieval)
  - [Knowledge graphs and ontologies](#knowledge-graphs-and-ontologies)
  - [Knowledge formats and semantic layers](#knowledge-formats-and-semantic-layers)
  - [Retrieval techniques](#retrieval-techniques)
  - [RAG topics to research](#rag-topics-to-research)
- [Models and platforms](#models-and-platforms)
  - [Local models](#local-models)
  - [Model gateways and data generation](#model-gateways-and-data-generation)
  - [Enterprise AI platforms](#enterprise-ai-platforms)
  - [Vision and 3D](#vision-and-3d)
  - [Domain applications](#domain-applications)
  - [Software architecture tools](#software-architecture-tools)
- [Interfaces](#interfaces)
  - [Computer use](#computer-use)
  - [Agent and generative UI](#agent-and-generative-ui)
- [Evaluation and operations](#evaluation-and-operations)
  - [Observability](#observability)
  - [Evaluation tools and benchmarks](#evaluation-tools-and-benchmarks)
  - [Evaluation and improvement](#evaluation-and-improvement)
  - [Guardrails](#guardrails)
  - [Governance and metrics](#governance-and-metrics)
- [Guides and learning](#guides-and-learning)
  - [Agent design](#agent-design)
  - [Prompt engineering](#prompt-engineering)
  - [Context engineering](#context-engineering)
  - [Harness engineering](#harness-engineering)
  - [Coding agent references](#coding-agent-references)
  - [Courses and collections](#courses-and-collections)

## Agent development

### Frameworks and orchestration

- [LangGraph / Deep Agents / LangChain](https://docs.langchain.com/oss/python/deepagents/overview)
- [CrewAI](https://crewai.com/open-source)
- [Microsoft AutoGen](https://github.com/microsoft/autogen)
- [Pydantic AI](https://github.com/pydantic/pydantic-ai)
- AWS AgentCore
- [Vercel Eve](https://github.com/vercel/eve) — Framework for building agents.
- [Swarms.ai](https://github.com/kyegomez/swarms)

### Coding agents and IDEs

- [Goose](https://github.com/block/goose) — Local, extensible AI agent for engineering tasks.
- GitHub Copilot
- Claude Code
- Amazon Kiro
- Google Antigravity
- [OpenCode](https://opencode.ai/docs/)
- [Everything Claude Code](https://github.com/WorldFlowAI/everything-claude-code) — Claude Code agents, commands, skills, rules and hooks.
- [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) — Local code intelligence for developers and agents.

### Spec driven development

- [Spec Kit](https://github.com/github/spec-kit)
- [BMAD](https://github.com/bmad-code-org/BMAD-METHOD)
- [BoundaryML (BAML): The First Language for Building Agents](https://boundaryml.com)

### Skills and project instructions

- [Agents.md](https://agents.md)
- [Agent Skills (SKILL.md)](https://github.com/agentskills/agentskills)
- [Tessl: The package manager for agent skills and context](https://tessl.io)
- [Design.md: A design system document that AI agents read to generate consistent UI across your project](https://stitch.withgoogle.com/docs/design-md/overview)
- [AWS agent toolkit](https://github.com/aws/agent-toolkit-for-aws) — AWS skills, including workload cost estimation.

### Low code and no code

- [Langflow](https://github.com/langflow-ai/langflow)

### Execution environments

- [Daytona (archived repository)](https://github.com/daytonaio/daytona)

### Deployment

- [Langgraph](https://www.langchain.com/blog/deep-agents-deploy-an-open-alternative-to-claude-managed-agents)

### Agent discovery

- [AWS Agent Registry](https://aws.amazon.com/about-aws/whats-new/2026/08/aws-agent-registry-generally-available/) — Catalog for discovering agents, tools and skills.
- [AgentRegistry](https://aregistry.ai) — Agent registry resource.

## Protocols and integration

### Agent and commerce protocols

- [Agent Protocol](https://github.com/langchain-ai/agent-protocol)

- **Agent-to-Agent Protocol (A2A)**
  - https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
  - https://github.com/a2aproject/A2A
- **Agent Payments Protocol (AP2)**
  - https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol
  - https://github.com/google-agentic-commerce/AP2
- **Agentic Commerce Protocol (ACP)**
  - https://www.agenticcommerce.dev/docs
  - https://developers.openai.com/commerce
- **Universal Commerce Protocol (UCP)**
  - https://ucp.dev

### Development protocols

- LSP
- [LSAP](https://github.com/lsp-client/LSAP)

### Model Context Protocol (MCP)

- [FastMCP](https://github.com/PrefectHQ/fastmcp)
- [OpenAI MCP](https://github.com/modelcontextprotocol)
- [WebMCP](https://developer.chrome.com/blog/webmcp-epp)
- [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)
- [SEP-2640: Skills Extension](https://modelcontextprotocol.org/seps/2640-skills-extension) — Proposal for exposing skills through MCP.
- [SEP-2640 pull request](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2640) — Discussion and specification changes.

#### MCP server directories

- [Awesome mcp servers](https://github.com/PipedreamHQ/awesome-mcp-servers?tab=readme-ov-file)
- [Examples](https://modelcontextprotocol.io/examples)
- [Official MCP integrations](https://github.com/modelcontextprotocol/servers?tab=readme-ov-file#%EF%B8%8F-official-integrations)
- [Community MCP servers](https://github.com/modelcontextprotocol/servers?tab=readme-ov-file#-community-servers)
- [Mcpmarket.com](https://mcpmarket.com)

#### MCP topics to research

- MCP 2.0: ?

## Knowledge and retrieval

### Vector stores

- [PGVector](https://github.com/pgvector/pgvector)
- [ChromaDB](https://github.com/chroma-core/chroma)
- [Qdrant](https://github.com/qdrant/qdrant)

### Graph and tree retrieval

- [Microsoft Graph RAG](https://github.com/microsoft/graphrag)
- [Vectorless Tree RAG](https://github.com/VectifyAI/PageIndex)
- [FalkorDB](https://www.falkordb.com)
- [Graphrag manifesto](https://neo4j.com/blog/genai/graphrag-manifesto/)

### Knowledge graphs and ontologies

- [TrustGraph](https://trustgraph.ai) — Context graphs and ontologies for enterprise AI.
- [NVIDIA Auto Ontology](https://github.com/NVIDIA/auto-ontology) — Builds semantic graph reasoning layers over data.
- [mnem](https://github.com/Uranid/mnem) — Versioned agent knowledge with hybrid GraphRAG retrieval.
- [Knowledge Compiler](https://googlecloudplatform.github.io/knowledge-compiler/#live-demo) — Persistent memory and a 3D knowledge graph for coding agents.
- [AWS Context](https://www.aboutamazon.com/news/aws/aws-context-launches-free-context-graph-creation) — Context graphs for agents working with business data.
- [FIBO](https://github.com/edmcouncil/fibo) — Financial Industry Business Ontology.
- [GoodRelations](https://www.w3.org/wiki/GoodRelations) — Vocabulary for describing commerce relationships.
- [The Year of the Graph](https://yearofthegraph.xyz) — Newsletter on graph systems, including the agentic AI graph stack.
- [Open Ontologies](https://github.com/fabio-rovai/open-ontologies) - Turns your documents into a knowledge graph your AI agent can trust.

### Knowledge formats and semantic layers

- [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) — Format for portable knowledge.
- [OKF Studio workflows](https://saschb2b.github.io/okf-studio/workflows/) — Reading workflows for OKF content.
- [Knowledge Catalog](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
- [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/)
- [Introducing Google Cloud Knowledge Catalog](https://cloud.google.com/blog/products/data-analytics/introducing-the-google-cloud-knowledge-catalog)
- [Data Management Comprehensive Guide](https://www.ibm.com/think/topics/ai-data-integration#763338462)
- [Knowledge layers webinar](https://events.langchain.com/on-demand/adb87df5-1bc4-4894-a213-d7025b73efe5) — LangChain session on giving agents domain expertise.

### Retrieval techniques

- [How to handle small context window limits in rag systems](https://www.freecodecamp.org/news/how-to-handle-small-context-window-limits-in-rag-systems/)
- [LLM-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

### RAG topics to research

- Corrective RAG: ?
- Self RAG: ?
- Adaptive RAG: ?
- Lean RAG: ?
- ComoRAG: ?
- REX RAG: ?
- RAG-Agency: ?
- RAG 3.0 : ?

## Models and platforms

### Local models

- [Ollama](https://ollama.com)
- [LMStudio](https://lmstudio.ai)

### Model gateways and data generation

- [DATAGEN](https://github.com/starpig1129/DATAGEN)
- [LiteLLM: AI Gateway to provide model access, fallbacks and spend tracking across 100+ LLMs. All in the OpenAI format.](https://www.litellm.ai)

### Enterprise AI platforms

- [NVIDIA Agentic AI](https://www.nvidia.com/en-us/solutions/ai/agentic-ai/) — NVIDIA overview of agentic AI solutions.
- [OpenAI Frontier](https://openai.com/business/frontier/)
- [Anthropic Claude Cowork](https://claude.com/product/cowork)

### Vision and 3D

- [NVIDIA AI Blueprints](https://github.com/NVIDIA-AI-Blueprints) — Reference implementations for AI workflows.
- [NVIDIA NIM object detection models](https://build.nvidia.com/models?filters=nimType%3Anim_type_preview&q=object+detection) — Model catalog filtered to object detection.
- [MMDetection](https://github.com/open-mmlab/mmdetection) — Object detection toolbox and benchmark.
- [World Labs](https://worldlabs.ai) — Spatial AI and world models.
- [Sculta 3D](https://sculta3d.com) — 3D modeling for agents and developers.
- [Blender Anything](https://github.com/TiElixir/blender-anything) — Agent skill for recreating a filmed space in Blender.

### Domain applications

- [LangAlpha: Financial market analysis and supporting investment decisions](https://github.com/ginlix-ai/LangAlpha)

- [Insurance claims with Amazon Bedrock agents and knowledge bases](https://aws.amazon.com/blogs/machine-learning/automate-the-insurance-claim-lifecycle-using-amazon-bedrock-agents-and-knowledge-bases/)

### Software architecture tools

- [LikeC4](https://github.com/likec4/likec4) — Collaborative software architecture diagrams.
- [ProLeap COBOL parser](https://github.com/uwol/proleap-cobol-parser) — ANTLR4 based COBOL parser for syntax and semantic graphs.

## Interfaces

### Computer use

- [Anthropic Computer Use](https://www.anthropic.com/news/developing-computer-use)
- [OpenAI Operator](https://openai.com/index/introducing-operator/)
- [Amazon Nova](https://aws.amazon.com/blogs/aws/build-reliable-ai-agents-for-ui-workflow-automation-with-amazon-nova-act-now-generally-available/)

### Agent and generative UI

- [AG-UI](https://github.com/ag-ui-protocol/ag-ui)
- [Agent Chat UI for Langgraph Agents](https://github.com/langchain-ai/agent-chat-ui)
- [Deep Agent Chat UI for Langchain Deep Agents](https://github.com/langchain-ai/deep-agents-ui)
- [Gradio: Web Interface for ML models](https://www.gradio.app)
- [A2UI](https://github.com/a2ui-project/a2ui) — Framework for agents to stream layouts rendered by native UI components.
- [TypeSafe generative UI demo](https://docs.typesafe.ai/demos/generative-ui) — Example using Jev.
- [Open Design System Format](https://saschb2b.github.io/Open-Design-System-Format/#what) — Design system format for AI workflows.

## Evaluation and operations

### Observability

- [Langfuse](https://github.com/langfuse/langfuse)
- [LangSmith Engine](https://www.langchain.com/blog/introducing-langsmith-engine) — Uses agent traces to identify issues and propose improvements.

### Evaluation tools and benchmarks

- [DeepEvals](https://github.com/confident-ai/deepeval)
- [Pydantic Evals](https://ai.pydantic.dev/evals/)
- [Terminal Bench (Agent benchmarking)](https://github.com/harbor-framework/terminal-bench-2)
- [Harbor Framework (Agent & LLM Evals)](https://github.com/harbor-framework/harbor?tab=readme-ov-file)
- [OpenEvals](https://github.com/langchain-ai/openevals)

### Evaluation and improvement

- [Evaluating deep agents our learnings](https://blog.langchain.com/evaluating-deep-agents-our-learnings/)
- [Human judgment in the agent improvement loop](https://www.langchain.com/blog/human-judgment-in-the-agent-improvement-loop)
- [Fine-tuning an open model on our docs agent's traces](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces) — Training and evaluation using production traces.

### Guardrails

- [Nvidia NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)
- [Langchain Guardrails](https://docs.langchain.com/oss/python/langchain/guardrails)
- [Guardrails AI](https://github.com/guardrails-ai/guardrails)

### Governance and metrics

- [SOX compliance for GenAI- Standard Guidelines](https://ab5bd07f-8066-4a33-869e-6f82d80ee59a.filesusr.com/ugd/719ba0_08f358f2c8f946fa9d26bd51d37b7117.pdf)
- [Gen AI KPIs: measuring AI success](https://cloud.google.com/transform/gen-ai-kpis-measuring-ai-success-deep-dive)
- [KPIs for Gen AI](https://cloud.google.com/transform/kpis-for-gen-ai-why-measuring-your-new-ai-is-essential-to-its-success)
- [KPIs for production AI agents](https://cloud.google.com/transform/the-kpis-that-actually-matter-for-production-ai-agents)

## Guides and learning

### Agent design

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [A practical guide to building ai agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)
- [12 factor agents](https://github.com/humanlayer/12-factor-agents)
- [IBM AI agents](https://www.ibm.com/think/ai-agents#605511093)
- [The art of loop engineering](https://www.langchain.com/blog/the-art-of-loop-engineering)
- [Designing Agentic AI Systems, Part-1: Agent Architectures](https://vectorize.io/blog/designing-agentic-ai-systems-part-1-agent-architectures)

### Prompt engineering

- [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Prompt Engineering Guide](https://www.promptingguide.ai)
- [What is prompt engineering](https://cloud.google.com/discover/what-is-prompt-engineering#prompt-engineering-overview-and-guide)
- [Codex prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide?ref=blog.langchain.com)
- [Prompt engineering guidelines.html](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html)
- [ChatGPT Prompt Pack](https://brightpool.notion.site/ChatGPT-Prompt-Pack-ddaaee466a434527a58a4d6fc3027fb5)
- [Notion prompt collection](https://brightpool.notion.site/fe947b16fe894c3e8a8a19a6b81aec2c?v=9b1d189283d54b6bba80882239ecbb1a)

### Context engineering

- [Context engineering guide](https://www.promptingguide.ai/guides/context-engineering-guide)
- [Context engineering for agents](https://blog.langchain.com/context-engineering-for-agents/)
- [Effective context engineering for ai agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Context engineering for ai agents lessons from building manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Dont build multi agents](https://cognition.ai/blog/dont-build-multi-agents)

### Harness engineering

- [Improving deep agents with harness engineering](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/)
- [Effective harnesses for long running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Harness engineering](https://openai.com/index/harness-engineering/)

### Coding agent references

- [Anthropic reference PDF](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
- [How anthropic teams use claude code](https://claude.com/blog/how-anthropic-teams-use-claude-code)
- [Jev Engineering for Coding Agents](https://jevforagents.com/media/Jev-Engineering-for-Coding-Agents.pdf) — Engineering reference for coding agents.

### Courses and collections

- [Generative ai](https://github.com/genieincodebottle/generative-ai)
- [Google AI Labs](https://labs.google)
- [Anthropic Learn](https://www.anthropic.com/learn)
- [Patterns for Building Generative AI Applications on Amazon Bedrock](https://builder.aws.com/content/2dhKdwyY1kzhFTg9CTLbaJ9MmTN/patterns-for-building-generative-ai-applications-on-amazon-bedrock)
- [AI Agent Engineering articles](https://www.sarthakrastogi.com/articles) — Articles on building and evaluating agents.
- [Owning the story and outsourcing visuals to AI](https://martinfowler.com/articles/never-send-slides/owning-the-story.html) — Using AI for presentation visuals.
