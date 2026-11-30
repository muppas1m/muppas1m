<!-- ═══════════════════════════════  HEADER  ═══════════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0B1120,55:1E1B4B,100:F97316&text=Mahesh%20Muppasani&fontColor=FFFFFF&fontSize=58&fontAlignY=36&desc=Generative%20AI%20Engineer%20%C2%B7%20LLM%20Agents%20%C2%B7%20RAG%20%C2%B7%20Voice%20AI&descSize=20&descAlignY=58&animation=fadeIn" alt="Mahesh Muppasani, Generative AI Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=F97316&center=true&vCenter=true&width=720&lines=I+build+production+LLM+agents+that+are+safe%2C+measured+and+cost-aware;Agents+%E2%80%A2+Hybrid+RAG+%E2%80%A2+Multimodal+extraction+%E2%80%A2+Voice+AI;6%2B+years+shipping+AI+%E2%80%94+from+model+choice+to+production" alt="Typing intro" /></a>
</p>

<p align="center">
  <a href="https://muppas1m.vercel.app"><img src="https://img.shields.io/badge/Portfolio-muppas1m.vercel.app-F97316?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/muppasani-mahesh/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:muppas1m@gmail.com"><img src="https://img.shields.io/badge/Email-muppas1m%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <br/>
  <img src="https://img.shields.io/badge/Open%20to-Gen%20AI%20%2F%20LLM%20Agent%20Engineer%20roles-22C55E?style=for-the-badge" alt="Open to Gen AI / LLM Agent Engineer roles" />
  <img src="https://img.shields.io/badge/Based%20in-Fort%20Lauderdale%2C%20FL-334155?style=for-the-badge" alt="Based in Fort Lauderdale, FL" />
</p>

<br/>

### About

I'm a **Generative AI Engineer** who takes LLM systems from prototype to production: **agents, RAG pipelines, chatbots, and multimodal vision extraction** on Claude, GPT-4o, Gemini, Llama, and Mistral. I own the whole lifecycle: model selection, retrieval design, **evals, inference cost control, and reliability**. My background is 6+ years of applied ML in forecasting, classification, and NLP.

- **Now:** building agentic and multimodal AI at **GA Technical Services**. A vision-enabled LangGraph agent there cut bid takeoffs from 2–3 days to under 15 minutes.
- **Side project:** a voice-first autonomous AI assistant with 30+ tools, a human-approval safety layer, and replies in under 2 seconds (below).
- **Education:** M.S. Information Systems, Central Michigan University · B.S. Computer Science, KL University.

<br/>

<!-- ═══════════════════════════  FLAGSHIP PROJECT  ═══════════════════════════ -->
## Flagship Project: Personal Autonomous AI Assistant

<p>
  <img src="https://img.shields.io/badge/voice%20reply-under%202s-F97316?style=flat-square" alt="Voice reply under 2 seconds" />
  <img src="https://img.shields.io/badge/agent%20tools-30%2B%20via%20MCP-6366F1?style=flat-square" alt="30+ agent tools via MCP" />
  <img src="https://img.shields.io/badge/tests-1%2C400%2B-22C55E?style=flat-square" alt="1,400+ tests" />
  <img src="https://img.shields.io/badge/retrieval%20precision-~25%25%20higher-0EA5E9?style=flat-square" alt="Retrieval precision about 25% higher" />
  <img src="https://img.shields.io/badge/services-11%20Dockerized-334155?style=flat-square" alt="11 Dockerized services" />
  <img src="https://img.shields.io/badge/repo-private%20%C2%B7%20demo%20on%20request-64748B?style=flat-square" alt="Private repo, demo on request" />
</p>

A voice-and-text assistant that **runs email, calendar, files, and scheduled tasks** across web, Telegram, and Gmail. The hard problems it solves are **safety and trust**: it never takes an action you didn't approve, and it never "remembers" something you didn't say.

```mermaid
flowchart TD
    subgraph IN["① Input"]
        direction LR
        V["🎙️ Voice<br/>wake word · VAD · faster-whisper · Smart Turn"]
        T["💬 Web · Telegram · Gmail"]
    end

    A["🧠 LangGraph agent<br/>routes across Claude · Gemini · Llama"]

    subgraph KNOW["Memory and retrieval"]
        direction TB
        RAG["Hybrid RAG<br/>pgvector + BM25 → RRF → reranker"]
        MEM["Long-term memory<br/>quote-grounded facts"]
    end

    subgraph SAFE["② Safety gate: every tool call"]
        direction LR
        C["4-tier classifier"] --> H["Human approval<br/>exactly once"] --> P["Provenance check"]
    end

    subgraph TOOLS["③ 30+ tools via MCP"]
        direction LR
        E["Email · Calendar · Files · Scheduler"]
        D["Docker code sandbox"]
    end

    O["🔊 Reply: text or streaming Kokoro TTS, under 2 s"]

    IN --> A
    A <--> KNOW
    A --> SAFE
    SAFE --> TOOLS
    TOOLS --> O

    classDef core fill:#F97316,stroke:#C2410C,color:#ffffff
    classDef safe fill:#312E81,stroke:#818CF8,color:#ffffff
    classDef out fill:#14532D,stroke:#22C55E,color:#ffffff
    class A core
    class C,H,P safe
    class O out
```

| Area | What I engineered |
|---|---|
| **Agent** | A LangGraph agent with 30+ tools, MCP app connectors, and routing across Claude, Gemini, and Llama |
| **Safety** | Every tool call passes a 4-tier classifier. Risky actions need **exactly-once human approval**, a provenance check rejects invented IDs, and code runs in a locked-down Docker sandbox |
| **Retrieval** | Contextual chunk summaries, pgvector + BM25 fused with reciprocal rank fusion, and bge-reranker cross-encoder reranking in PyTorch, for **~25% higher precision** |
| **Memory** | A fact is saved only when it quotes the user's own words. Outdated values retire automatically, and old turns are compacted in the background by Claude Haiku |
| **Voice** | A fully local, open-source pipeline (wake word, VAD, faster-whisper STT, Smart Turn end-of-speech, streaming Kokoro TTS) that speaks replies in **under 2 seconds** |
| **Quality** | Golden-query evals gated on deterministic tool-call checks against a baseline, 1,400+ tests, Langfuse tracing, and daily cost caps across 11 services |

<sub><b>Stack:</b> Python · LangGraph · FastAPI · MCP · PyTorch · pgvector · Redis · Docker · Langfuse</sub>

<br/>

<!-- ═══════════════════════════  PRODUCTION IMPACT  ═══════════════════════════ -->
## Production Impact

| Result | What I built |
|:--|:--|
| **2–3 days → under 15 min** | A **multimodal LangGraph agent** that reads construction drawings with vision tool calls and measures runs from vector geometry. That's the time per 100+ sheet drawing set |
| **16 client companies** | A **multi-tenant hybrid RAG chatbot** that gives cited answers over 30–100 page bid packages (vector + BM25, RRF, LLM rerank, compression) |
| **−40% cost per bid** | **Model routing** that sends parsing to Claude Haiku and Groq-hosted Llama and saves vision models for drawings |
| **Runaway agent runs ended** | **Agent guardrails**: a per-run cost ceiling, a no-progress circuit breaker, and an 80%-budget wrap-up that salvages partial results (runaway runs had burned 130+ model calls) |
| **Read-only by design** | A **text-to-SQL assistant** with a SQL parser that allows only read-only queries on role-permitted views, plus a filter that blocks schema leaks |
| **Precision 0.61 → 0.84** | An **appointment-booking agent** on Azure OpenAI with semantic chunking, metadata filters, and cross-encoder reranking over Pinecone. It cut manual scheduling 53% |
| **−34% ungrounded answers** | An **LLM eval harness** that scores relevance, faithfulness, and citation coverage, with releases gated on A/B significance tests |
| **F1 0.83 · −63% stockouts** | **Applied ML**: clinical illness prediction (GPT-4 features + XGBoost), SKU-level demand forecasting, and Kubernetes model serving at 99% uptime for 1,500+ concurrent orders |

<br/>

<!-- ═══════════════════════════  ENGINEERING PRINCIPLES  ═══════════════════════════ -->
## How I Build AI Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Evals before vibes</h4>
      Prompt and model changes are tested in CI like code. I use deterministic scorers (recall, precision, F1), golden-query sets, and LLM-as-judge for faithfulness and citation coverage.
    </td>
    <td width="50%" valign="top">
      <h4>Cost is a feature</h4>
      Model routing, prompt caching, per-run cost ceilings, and a per-client usage ledger behind credit limits, 80%/100% alerts, and billing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Safe by construction</h4>
      Human-in-the-loop approval, provenance checks, read-only SQL guards, sandboxed code execution, and structured outputs enforced with Pydantic.
    </td>
    <td width="50%" valign="top">
      <h4>Observable in production</h4>
      Every LLM call is traced and logged with Langfuse and LangChain callbacks, so failures, latency, and spend are visible per run and per client.
    </td>
  </tr>
</table>

<br/>

<!-- ═══════════════════════════════  TECH STACK  ═══════════════════════════════ -->
## Tech Stack

| Domain | Tools |
|:--|:--|
| **LLM & Agents** | <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" /> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" /> <img src="https://img.shields.io/badge/LlamaIndex-6E40C9?style=flat-square" alt="LlamaIndex" /> <img src="https://img.shields.io/badge/MCP-475569?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" /> <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic" /> <img src="https://img.shields.io/badge/LoRA%20%2F%20QLoRA-6366F1?style=flat-square" alt="LoRA / QLoRA" /> <img src="https://img.shields.io/badge/Langfuse-475569?style=flat-square" alt="Langfuse" /> |
| **Models** | <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude" /> <img src="https://img.shields.io/badge/GPT--4o-412991?style=flat-square&logo=openai&logoColor=white" alt="GPT-4o" /> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" /> <img src="https://img.shields.io/badge/Llama%203-0467DF?style=flat-square&logo=meta&logoColor=white" alt="Llama 3" /> <img src="https://img.shields.io/badge/Mistral-FA520F?style=flat-square" alt="Mistral" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /> <img src="https://img.shields.io/badge/Ollama-475569?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" /> <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" /> |
| **Retrieval** | <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" /> <img src="https://img.shields.io/badge/Pinecone-475569?style=flat-square" alt="Pinecone" /> <img src="https://img.shields.io/badge/Astra%20DB-6A4FE0?style=flat-square" alt="Astra DB" /> <img src="https://img.shields.io/badge/BM25%20%2B%20RRF-F97316?style=flat-square" alt="BM25 + RRF" /> <img src="https://img.shields.io/badge/Cross--encoder%20rerank-F97316?style=flat-square" alt="Cross-encoder rerank" /> |
| **ML & Speech** | <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" /> <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square" alt="XGBoost" /> <img src="https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white" alt="spaCy" /> <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white" alt="Whisper" /> <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" /> |
| **Backend & Data** | <img src="https://skillicons.dev/icons?i=python,ts,fastapi,flask,postgres,redis,kafka,mongodb,react,nextjs" height="34" alt="Python, TypeScript, FastAPI, Flask, PostgreSQL, Redis, Kafka, MongoDB, React, Next.js" /> |
| **Cloud & MLOps** | <img src="https://skillicons.dev/icons?i=aws,azure,gcp,docker,kubernetes,githubactions" height="34" alt="AWS, Azure, GCP, Docker, Kubernetes, GitHub Actions" /> <img src="https://img.shields.io/badge/SageMaker-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="SageMaker" /> <img src="https://img.shields.io/badge/Vertex%20AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Vertex AI" /> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow" /> <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow" /> |

<br/>

<!-- ═══════════════════════════════  EXPERIENCE  ═══════════════════════════════ -->
## Experience

| | Role | Company | Period |
|:-:|:--|:--|:--|
| ● | **Generative AI Engineer**: Agentic AI, RAG, Multimodal Extraction | GA Technical Services Inc | Nov 2025 – Present |
| ○ | **AI Engineer**: LLM Agents, RAG, Intelligent Automation | SG Softech LLC | Mar 2025 – Oct 2025 |
| ○ | **AI/ML Research Assistant**: Predictive Modeling, LLM Apps, On-Device ML | Central Michigan University | Mar 2023 – Dec 2024 |
| ○ | **Software Engineer (AI/ML)**: Predictive Modeling, NLP, Model Serving | Innova Solutions (Client: MedQuest) | May 2019 – Dec 2022 |

<sub><b>Certifications:</b> AWS Certified Cloud Practitioner · Prompt Design in Vertex AI (Google Cloud) &nbsp;|&nbsp; <b>Awards:</b> 1st Place, KL Hack League · 3rd Place, KSHITIJ Hackathon (IIT Kharagpur) · ACM ICPC Regional Award (2017)</sub>

<br/>

<!-- ═══════════════════  ACTIVITY (hidden until public activity grows)  ═══════════════════
     To enable: run .github/workflows/profile-cards.yml once, then delete this comment's
     opening and closing lines so the block below renders.

## GitHub Activity

<p align="center">
  <img src="./profile/stats.svg" height="165" alt="GitHub stats" />
  <img src="https://streak-stats.demolab.com/?user=muppas1m&hide_border=true&background=FFFFFF00&ring=F97316&fire=F97316&currStreakLabel=F97316&stroke=8B949E&currStreakNum=8B949E&sideNums=8B949E&sideLabels=8B949E&dates=8B949E" height="165" alt="GitHub streak" />
</p>

════════════════════════════════════════════════════════════════════════════════════════ -->

<!-- ═══════════════════════════════  FOOTER  ═══════════════════════════════ -->
<p align="center">
  <sub>Hiring for agents, RAG, or voice AI? Let's talk: <a href="mailto:muppas1m@gmail.com">muppas1m@gmail.com</a></sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:0B1120,55:1E1B4B,100:F97316" width="100%" alt="" />
