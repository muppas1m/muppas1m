<h1 align="center">Hi 👋, I'm Mahesh Muppasani</h1>
<h3 align="center">Generative AI Engineer · LLM Agents, RAG & Multimodal AI</h3>

<p align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=F97316&center=true&vCenter=true&width=720&lines=Generative+AI+Engineer+%7C+6%2B+years+shipping+production+AI;LLM+Agents+%E2%80%A2+LangGraph+%E2%80%A2+MCP+%E2%80%A2+Hybrid+RAG;Voice+AI+%E2%80%A2+Multimodal+Extraction+%E2%80%A2+Evals;Open+to+Gen+AI+%2F+LLM+Agent+Engineer+roles" alt="Typing SVG" /></a>
</p>

<p align="center">
  <a href="https://muppas1m.vercel.app"><img src="https://img.shields.io/badge/Portfolio-muppas1m.vercel.app-F97316?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/muppasani-mahesh/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:muppas1m@gmail.com"><img src="https://img.shields.io/badge/Email-muppas1m%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## 🧠 About Me

I'm a **Generative AI Engineer** with 6+ years of experience building production **LLM agents, chatbots, RAG pipelines, and multimodal vision systems**. I work with Anthropic, OpenAI, Gemini, and open-source Llama and Mistral models, and my background in applied ML for forecasting, classification, and NLP grounds that work. I own the whole lifecycle: model selection, retrieval design, evals, inference cost control, and production reliability.

- 🔭 Currently building **agentic and multimodal AI** at GA Technical Services, Pompano Beach, FL
- 🤖 Side project: a **personal autonomous voice-and-text AI assistant** (details below)
- 🎓 M.S. Information Systems, Central Michigan University · B.S. Computer Science, KL University
- 💼 **Open to Generative AI / LLM Agent Engineer roles**
- 📍 Fort Lauderdale, FL

---

## 🚀 Featured Project: Personal Autonomous AI Assistant

> 🔒 *Private repo. A demo or walkthrough is available on request.*

A voice-and-text AI assistant that handles **email, calendar, files, and scheduled tasks** across web, Telegram, and Gmail.

| | |
|---|---|
| 🧩 **Agent** | A LangGraph agent with **30+ tools**, MCP app connectors, and model routing across Claude, Gemini, and Llama |
| 🛡️ **Safety** | Every tool call passes a **4-tier safety classifier** with exactly-once human approval. A provenance check rejects invented IDs, and code runs in a locked-down Docker sandbox |
| 🔎 **Hybrid RAG** | Contextual chunk summaries, pgvector + BM25 fused by reciprocal rank fusion, and bge-reranker cross-encoder reranking (**~25% higher retrieval precision**) |
| 🧠 **Memory** | Long-term memory saves a fact only when it quotes the user's own words, retires outdated values automatically, and compacts old turns with Claude Haiku in the background |
| 🎙️ **Voice** | A fully local pipeline: openWakeWord, Silero VAD, faster-whisper, Smart Turn end-of-speech detection, and streaming Kokoro TTS, with **spoken replies in under 2 seconds** |
| ✅ **Quality** | Golden-query evals gated on deterministic tool-call checks, **1,400+ tests**, Langfuse tracing, and daily cost caps across 11 Dockerized services |

`Python` `LangGraph` `FastAPI` `MCP` `PyTorch` `pgvector` `Redis` `Docker` `Langfuse`

---

## 🏗️ What I've Built in Production

- **Multimodal bid-takeoff agent.** A LangGraph agent reads construction drawings with vision tool calls and measures runs from vector geometry. It cut takeoffs from **2–3 days to under 15 minutes** per 100+ sheet drawing set.
- **Multi-tenant hybrid RAG chatbot.** Gives cited Q&A over 30–100 page bid packages for **16 client companies**, using vector + BM25 search, RRF, LLM reranking, and compression.
- **Inference cost governance.** Model routing (Claude Haiku and Groq-hosted Llama) cut per-bid cost **40%**. Per-run cost ceilings and a no-progress circuit breaker stopped runaway agent runs, and a per-client usage ledger drives credit limits and billing.
- **Guarded text-to-SQL assistant.** A SQL parser allows only read-only queries on role-permitted views, and a filter blocks schema leaks.
- **LLM evals in CI.** Deterministic scorers report recall, precision, F1, and quantity error against ground truth, so prompt and model changes can be regression-tested.
- **Appointment-booking LLM agent.** Built on Azure OpenAI with tool calling, RAG over Pinecone, and a LoRA-fine-tuned Llama 3 intent router. It cut manual scheduling **53%**, and semantic chunking plus cross-encoder reranking raised retrieval precision **from 0.61 to 0.84**.
- **Applied ML.** Clinical illness prediction (**F1 0.83**), demand forecasting that cut stockouts **63%**, and Kubernetes model serving at **99% uptime** for 1,500+ concurrent orders.

---

## 🛠️ Tech Stack

**Generative AI & LLMs**

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LlamaIndex-000000?style=flat-square" alt="LlamaIndex" />
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/Anthropic_Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic Claude" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Llama_3-0467DF?style=flat-square&logo=meta&logoColor=white" alt="Llama 3" />
  <img src="https://img.shields.io/badge/Mistral-FA520F?style=flat-square" alt="Mistral" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" />
  <img src="https://img.shields.io/badge/LiteLLM-2B2B2B?style=flat-square" alt="LiteLLM" />
  <img src="https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square" alt="Langfuse" />
</p>

**Retrieval & Vector Stores**

<p>
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square" alt="Pinecone" />
  <img src="https://img.shields.io/badge/Astra_DB-6A4FE0?style=flat-square" alt="Astra DB" />
  <img src="https://img.shields.io/badge/Hybrid_RAG_(Vector_%2B_BM25)-F97316?style=flat-square" alt="Hybrid RAG" />
  <img src="https://img.shields.io/badge/Cross--Encoder_Reranking-F97316?style=flat-square" alt="Cross-Encoder Reranking" />
</p>

**ML, NLP & Speech**

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square" alt="XGBoost" />
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square" alt="LightGBM" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white" alt="spaCy" />
  <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white" alt="Whisper" />
  <img src="https://img.shields.io/badge/LoRA_%2F_QLoRA-6E40C9?style=flat-square" alt="LoRA / QLoRA" />
</p>

**Languages, APIs & Data**

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,js,fastapi,flask,postgres,redis,mongodb,mysql,kafka,react,nextjs&perline=12" alt="Languages and APIs" />
</p>

**Cloud & MLOps**

<p>
  <img src="https://skillicons.dev/icons?i=aws,azure,gcp,docker,kubernetes,githubactions,linux&perline=12" alt="Cloud and MLOps" />
  <br/>
  <img src="https://img.shields.io/badge/SageMaker-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="SageMaker" />
  <img src="https://img.shields.io/badge/Vertex_AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Vertex AI" />
  <img src="https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square" alt="Azure OpenAI" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow" />
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Apache Airflow" />
</p>

---

## 💼 Experience

| Role | Company | When |
|---|---|---|
| **Generative AI Engineer**: Agentic AI, RAG, Multimodal Extraction | GA Technical Services Inc | Nov 2025 – Present |
| **AI Engineer**: LLM Agents, RAG, Intelligent Automation | SG Softech LLC | Mar 2025 – Oct 2025 |
| **AI/ML Research Assistant**: Predictive Modeling, LLM Apps, On-Device ML | Central Michigan University | Mar 2023 – Dec 2024 |
| **Software Engineer (AI/ML)**: Predictive Modeling, NLP, Model Serving | Innova Solutions (Client: MedQuest) | May 2019 – Dec 2022 |

---

## 🏆 Certifications & Awards

- ☁️ **AWS Certified Cloud Practitioner**
- 🧪 **Prompt Design in Vertex AI** (Google Cloud)
- 🥇 1st Place, KL Hack League
- 🥉 3rd Place, KSHITIJ Hackathon, IIT Kharagpur
- 🏅 ACM ICPC Regional Award (2017)

---

## 📊 GitHub Stats

<div align="center">

<a href="https://github.com/muppas1m"><img src="https://github-readme-stats.vercel.app/api?username=muppas1m&show_icons=true&count_private=true&title_color=f97316&text_color=ffffff&icon_color=f97316&bg_color=000000&hide_border=true" alt="Mahesh's GitHub stats" /></a>
<a href="https://github.com/muppas1m"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=muppas1m&layout=compact&langs_count=8&title_color=f97316&text_color=ffffff&icon_color=f97316&bg_color=000000&hide_border=true" alt="Top Languages" /></a>

<a href="https://github.com/muppas1m"><img src="https://streak-stats.demolab.com/?user=muppas1m&stroke=ffffff&background=000000&ring=f97316&fire=f97316&currStreakNum=ffffff&currStreakLabel=f97316&sideNums=ffffff&sideLabels=ffffff&dates=ffffff&hide_border=true" alt="GitHub Streak" /></a>

<img src="https://komarev.com/ghpvc/?username=muppas1m&label=Profile%20Views&color=f97316&style=flat" alt="Profile views" />

</div>
