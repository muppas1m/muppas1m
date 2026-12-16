<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-night.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-parchment.svg">
  <img alt="Mahesh Muppasani, Generative AI Engineer. Building Matali: an autonomous, voice-first AI assistant that does real work." src="assets/header-parchment.svg" width="100%">
</picture>
</p>

Hi, I'm Mahesh. I build AI agents and generative AI applications that hold up in production and that people can trust. I've spent 7+ years in applied ML and LLM engineering, and most of my work today is LangGraph agents, hybrid RAG and multimodal document extraction.

[maheshlabs.com](https://maheshlabs.com) · [LinkedIn](https://www.linkedin.com/in/mahesh-muppasani/) · [Explore Matali](https://maheshlabs.com/matali/)

## Matali

Matali is an autonomous, voice-first AI assistant that does real work. I'm designing and building it on my own, because I wanted an assistant I could hand real tasks to and still know what it would do before it acted.

It works in the apps I connect through MCP, writes and runs code in its own sandboxed computer, remembers what matters, and keeps working through schedules and automations while I'm away. Anything I haven't allowed waits for my approval, and that check is enforced in code.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-night.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-parchment.svg">
  <img alt="How a request moves through Matali. Voice, chat and automations reach a LangGraph agent, which gathers context, takes a model step and sends every tool call through the consent gate. Always-allowed calls run, calls that need approval wait on a card and run at most once, and blocked tools, private addresses and instructions found inside content are refused. Allowed calls reach MCP apps, a sandboxed computer, the live web, files with hybrid search and long-term memory." src="assets/architecture-parchment.svg" width="100%">
</picture>
</p>

### How it's built

- **Agent:** LangGraph, with state checkpointed to Postgres after every step. A message I send mid-reply joins at the next pause. Approvals don't block the run: a tool that needs one queues a card, the reply finishes, and the action runs later once it's approved.
- **Consent gate:** every tool call goes through it, and each tool is set to always allow, needs approval or blocked. Approving a card is a conditional database update, so an approved action runs at most once. Words can only approve a card that was already on screen, which is checked with timestamps rather than a judge model, and "ok" or "yep" don't count.
- **Tools:** a small core is always loaded and everything else is found on demand through my own BM25F tool search. Results are size-budgeted, archived in full and wrapped as untrusted content, so text inside them can't act as an instruction.
- **MCP client:** built on the official SDK over Streamable HTTP and stdio. Auth is discovered per server (none, API key, or OAuth 2.1 with PKCE). Tokens are stored with AES-256-GCM envelope encryption and refreshed under a lock, tool definitions are SHA-256 fingerprinted, and a circuit breaker backs off from apps that keep failing.
- **Voice:** a custom wake-word model, Silero VAD, Smart Turn and faster-whisper, all running locally around the text agent. Replies are spoken clause by clause from a separate worker, and your voice never leaves the machine.
- **Memory:** facts are extracted while a conversation is idle and kept only if they quote the user's exact words. Near-duplicates are merged using cosine similarity and a small judge, nothing is hard-deleted, and long conversations are compacted into a structured summary between turns.
- **Retrieval:** contextual chunks with bge-m3 embeddings in pgvector plus BM25, fused with reciprocal rank fusion (k = 60) and reranked by a cross-encoder. Every passage comes back with its file, page and section.
- **Models:** Claude or Gemini, with a backup the user picks and a retry → stand-in → backup fallback. Prompts are cached in a stable part and a per-turn part, and every model call is logged to a cost ledger.
- **Isolation:** multi-tenant from the start. Data is keyed by tenant and user, each tenant's commands run as their own Linux user, and the sandbox holds no secrets and reaches the internet only through an allow-listing proxy.
- **Testing:** pytest against real Postgres, Redis and the agent graph with a scripted model, tenant-isolation tests, a regression suite built from past incidents, a fake OAuth server that misbehaves on purpose, and behaviour evals graded by models from a different family.

The source is private. I've written up the architecture and the problems I ran into at [maheshlabs.com/matali](https://maheshlabs.com/matali/), and [matali-ai/matali](https://github.com/matali-ai/matali) shows what it can do.

<details>
<summary><b>Screenshot of the HUD</b></summary>
<br>
<img alt="The Matali HUD: the ring in the centre reads Standing by, with live tiles for the brain and its backup, system load, model spend and health around it, and the chat panel on the right. The weather location and the activity list are blurred." src="assets/hud.jpg" width="100%">
</details>

## Selected work

| Result | What I built |
|:--|:--|
| **2–3 days → under 15 min** | A multimodal LangGraph agent that reads 100+ page drawing sets (20–30 MB) with vision tool calls and measures runs from vector geometry |
| **16 client companies** | A multi-tenant hybrid RAG assistant (vector + BM25, reciprocal rank fusion, LLM rerank) that answers questions over 30–100 page document packages with citations |
| **Precision 0.61 → 0.84** | Retrieval for an appointment-booking agent on Azure OpenAI, rebuilt with semantic chunking, metadata filters and cross-encoder reranking over Pinecone. It cut manual scheduling by 53% |
| **25–40% lower inference cost** | Model routing and serverless inference on AWS Lambda, across two roles |
| **No more runaway agent runs** | Guardrails for long-running agents: a per-run cost ceiling, a no-progress circuit breaker, and a wrap-up at 80% of budget that keeps partial results |
| **Read-only by design** | A text-to-SQL assistant whose SQL parser only allows read-only queries on role-permitted views, plus a filter that blocks schema leaks |
| **34% fewer ungrounded answers** | An LLM eval harness that scores relevance, faithfulness and citation coverage, with releases gated on A/B significance tests |
| **F1 0.83 · 63% fewer stockouts** | Applied ML: illness prediction with GPT-4 features and XGBoost, SKU-level demand forecasting, and Kubernetes model serving at 99% uptime for 1,500+ concurrent requests |

## How I work

- I test prompt and model changes like code, with golden query sets, deterministic scorers and graded faithfulness and citation checks. Releases are gated on the results.
- Guardrails such as consent checks, read-only SQL and sandboxing live in code, where a model can't talk its way around them. Structured outputs are validated with Pydantic.
- Cost is part of the design from day one: model routing, prompt caching, per-run cost ceilings and a ledger of every model call.
- Every model and tool call is traced in Langfuse, so when something fails I can see where and why.

## Tech I use

- **Agents and LLMs:** LangGraph, Model Context Protocol (MCP), LangChain, Claude, OpenAI, Gemini, Azure OpenAI, Pydantic
- **Retrieval:** pgvector, Pinecone, hybrid search (vector + BM25), reciprocal rank fusion, cross-encoder reranking, contextual retrieval
- **Voice AI:** faster-whisper, Silero VAD, Smart Turn, wake-word models, streaming text-to-speech
- **Evals and observability:** golden sets, LLM-as-judge, behaviour evals, Langfuse
- **ML:** PyTorch, Hugging Face, LoRA / QLoRA, XGBoost
- **Platform:** Python, FastAPI, Celery, PostgreSQL, Redis, Docker, Kubernetes, TypeScript, Next.js
- **Cloud:** AWS (SageMaker, Lambda, S3, Redshift), Google Vertex AI

## Experience

| Role | Company | Period |
|:--|:--|:--|
| **Creator and Sole Developer** | [Matali](https://github.com/matali-ai/matali) | May&nbsp;2026&nbsp;–&#8288;&nbsp;Present |
| **Generative AI Engineer** · agentic AI, RAG, multimodal extraction | GA Technical Services | Nov&nbsp;2025&nbsp;–&#8288;&nbsp;Present |
| **AI Engineer** · LLM agents, RAG, intelligent automation | SG Softech | Mar&nbsp;2025&nbsp;–&#8288;&nbsp;Nov&nbsp;2025 |
| **AI/ML Research Assistant** · predictive modeling, LLM apps, on-device ML | Central Michigan University | Mar&nbsp;2023&nbsp;–&#8288;&nbsp;Dec&nbsp;2024 |
| **Software Engineer (AI/ML)** · predictive modeling, NLP, model serving | Innova Solutions, Hyderabad, India (client: MedQuest, Salt Lake City, UT) | May&nbsp;2019&nbsp;–&#8288;&nbsp;Dec&nbsp;2022 |

<sub><b>Education:</b> M.S. Information Systems, Central Michigan University · B.S. Computer Science, KL University &nbsp;|&nbsp; <b>Certifications:</b> AWS Certified Cloud Practitioner · Prompt Design in Vertex AI (Google Cloud) &nbsp;|&nbsp; <b>Awards:</b> 1st Place, KL Hack League · 3rd Place, KSHITIJ Hackathon (IIT Kharagpur) · ACM ICPC Regional Award (2017)</sub>

---

<p align="center">
  I'm open to Senior Generative AI Engineer, LLM Engineer, AI Agent Engineer, Applied AI Engineer and ML Engineer roles. If you're building agentic systems, production RAG or voice AI, I'd be glad to hear from you.<br><br>
  <a href="mailto:muppas1m@gmail.com">muppas1m@gmail.com</a> · <a href="https://www.linkedin.com/in/mahesh-muppasani/">LinkedIn</a> · <a href="https://maheshlabs.com">maheshlabs.com</a>
</p>
