<div align="center">

# Mathana Guru Sabareesan

<a href="https://mathan-dev.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=900&color=7C9CFF&center=true&vCenter=true&width=620&lines=AI+%2F+ML+Engineer;Agents+%E2%80%A2+MCP+%E2%80%A2+RAG+%E2%80%A2+GraphRAG;Teaching+machines+to+see%2C+read+and+reason" alt="AI / ML Engineer" />
</a>

**Intern @ Infineon Technologies** · B.Tech CSE (AI) @ Amrita School of AI · Coimbatore, India

[![Portfolio](https://img.shields.io/badge/Portfolio-mathan--dev.vercel.app-111?style=flat-square&logo=vercel&logoColor=white)](https://mathan-dev.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mathana-guru-sabareesan)
[![Email](https://img.shields.io/badge/Email-mathanaguru18%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:mathanaguru18@gmail.com)

</div>

---

### `> whoami`

I build AI systems that have to work outside the notebook. That means multi-agent pipelines that reason over knowledge graphs, MCP servers that give LLMs safe, read-only access to real data, and models small enough to run at the edge.

| | |
|---|---|
| **Now** | 11-month internship at **Infineon Technologies, Bengaluru** (Jul 2026 – Jun 2027) |
| **Signal** | **7th of 10,000** at the IIT Kharagpur Data Science Hackathon 2024 (GenAI + zero-shot classification, top 0.1%) |
| **Shipped** | 30+ projects across energy, healthcare, agriculture, education, finance and developer tooling |

---

### Agentic AI & MCP

Most of my recent work is agentic: LLMs that plan, call tools, check their own work and hand off to humans or deterministic code when the stakes are high.

<table>
<tr>
<td width="50%" valign="top">

**MCP servers I've built and integrated**

- **Qdrant knowledge MCP** (FastMCP): semantic search over indexed research PDFs, with page-level context and source listing. It's read-only by design.
- **Neo4j Cypher MCP**: lets agents query a live grid-topology knowledge graph. The agent generates Cypher from the graph schema and repairs failed queries.
- **Documentation-retrieval MCP** in Bug Hunter, which grounds LLM bug explanations in official API docs.
- **Read-only trading MCP** in TradeBot, which exposes market state to agents but has no order-placement tools.

</td>
<td width="50%" valign="top">

**Patterns I work with**

- **LangGraph multi-agent pipelines**: context gathering, then hypothesis, investigation and synthesis
- **Route → plan → tool-call → self-repair** loops with capped tool budgets
- **Multi-engine LLM backends**: Gemini, Claude or local Ollama, with a deterministic fallback
- **Human-in-the-loop**: operator review and feedback flow back into the graph
- **Guardrails over trust**: agents propose, deterministic code enforces limits and executes
- **GraphRAG + vector RAG** combined for grounded answers

</td>
</tr>
</table>

---

### Featured work

<table>
<tr>
<td colspan="2" valign="top">

#### ⚡ AgenticGrid · 🔒 private (final-year thesis)
`LangGraph` `MCP` `Neo4j` `Qdrant` `VAE-GAN` `Kafka` `FastAPI` `React` `GCP Cloud Run`

**Autonomous power-grid monitoring with agentic root-cause analysis.** It implements the open-set event detection approach from Hu & Cheng (*IEEE Transactions on Industrial Informatics*, 2026) and adds an agent layer that explains what went wrong and what operators should do.

- **Open-set detection:** A PyTorch VAE-GAN is trained only on healthy synchrophasor (PMU) data, and a 2D convex-hull boundary sits over its error space. Known faults get classified, and faults the model has never seen are flagged as *unknown* instead of being forced into a wrong label.
- **Agentic RCA:** A 4-stage LangGraph pipeline (gather context → lead diagnostic → investigator → synthesis) pulls topology from **Neo4j via MCP**, weather from Open-Meteo and research context from **Qdrant via MCP**, then writes an operator briefing with the affected equipment and recommended dispatch action.
- **Amply knowledge chat:** An MCP-backed LangGraph agent that routes questions, plans tool calls, auto-generates Cypher from the live graph schema and self-repairs failed lookups.
- **Runs offline:** Switch between Gemini, Claude or a local Llama 3.2 3B on Ollama. Full RCA takes about 1.5 s on a 4 GB RTX 3050, so it can run on-premise and air-gapped.
- **Full stack:** pandapower IEEE 14/39-bus simulator → Kafka streaming → FastAPI + WebSockets → React/TypeScript control-room UI and a React Native mobile app, deployable to GCP Cloud Run.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 🧴 [DermaQ](https://github.com/mathan0946/DermaQ-App-APK) · [download APK](https://github.com/mathan0946/DermaQ-App-APK/releases/latest) · 🔒 source private
`React Native` `Expo` `TypeScript` `FastAPI` `GPT-4o-mini` `Google Cloud Vision` `Sarvam AI` `Firebase` `Cloud Run`

**AI skincare app, shipped end to end.** It reads the ingredient label on any product, explains what's in it and builds routines that adapt to your skin and the weather. It's available as an installable Android app.

- **Ingredient intelligence:** Google Cloud Vision OCR with image preprocessing and a fallback OCR engine extracts the ingredients. An LLM then analyses each one for safety, irritation risk and compatibility with the user's skin profile.
- **Product comparison:** Scan two products and get a side-by-side breakdown with a compatibility score.
- **Multilingual voice assistant:** A GPT-4o-mini skincare assistant you can talk to. Sarvam AI provides translation and Bulbul text-to-speech across 10 Indian languages.
- **Context-aware routines:** Morning and night routines adapt to live weather (UV, humidity, temperature) and to the skin profile captured during onboarding.
- **Production plumbing:** Firebase Auth (email and Google OAuth) and Firestore, Razorpay subscriptions, and a Dockerised FastAPI backend on Cloud Run with Secret Manager. CI/CD runs on Cloud Build and GitHub Actions, and Android builds ship through Expo EAS.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Bug Hunter](https://github.com/mathan0946/Bug_Hunter)
`Agents` `MCP` `LLM reasoning` `Static analysis`

Agentic system that localizes bugs in C++ code and explains them. Combines AST parsing and deterministic checks with documentation retrieval over an MCP server, then has an LLM write an evidence-backed explanation.

</td>
<td width="50%" valign="top">

#### [The Paper Critic](https://github.com/mathan0946/AI-Powered-Research-Paper-Evaluation-and-Conference-Matching-System)
`RAG` `Pathway Vector DB` `LLMs`

Upload a research paper and get a venue recommendation in minutes. One-shot classification over a Pathway vector store, plus a chat agent that justifies every accept or reject with evidence from the paper.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [BioRED NER + Relation Extraction](https://github.com/mathan0946/BioRED-NER-and-Relation-Extraction-Pipeline)
`BioBERT` `LoRA / QLoRA` `Focal loss`

Two-stage biomedical information extraction for genes, diseases, chemicals and variants, and the relations between them. Fine-tuned on a 4 GB RTX 3050 with LoRA/QLoRA adapters.

</td>
<td width="50%" valign="top">

#### [Greenhouse Intelligence (TomatoCare)](https://github.com/mathan0946/TomatoCare-AI-Smart-Disease-Detection-and-Treatment-Recommendation-System)
`MobileNetV2` `Edge AI` `Raspberry Pi` `MQTT`

**94.7% accuracy** across 10 tomato disease classes, quantized for the edge. Sensor data streams over MQTT, and a companion app gives weather-aware treatment advice.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Voice of Every Learner](https://github.com/mathan0946/AI-Powered-Multilingual-Learning-Assistant-With-Sign-Language)
`Speech` `Computer Vision` `NLP`

Inclusive learning assistant that works in **7+ Indian languages**, with speech in, speech out and live sign-language recognition, so deaf and hard-of-hearing learners are fully supported.

</td>
<td width="50%" valign="top">

#### [Flango](https://github.com/mathan0946/Flango) · [live](https://flango.vercel.app)
`Gemini` `Sarvam AI` `Voice` `TypeScript`

Theory-of-computation tutor you build automata with by voice. It analyses them in real time and has a multilingual chatbot tutor. Users bring their own API key, which stays in local storage.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Bayesian LSTM Forecaster](https://github.com/mathan0946/Bayesian_LSTM_Stock_Market_Predictor)
`LSTM` `Bayesian optimization` `Uncertainty`

Time-series forecasting that reports its own confidence: **1.78% test MAPE**, multi-step forecasts and calibrated uncertainty bands instead of a single point estimate.

</td>
<td width="50%" valign="top">

#### [Comparative NER for Materials Science](https://github.com/mathan0946/Comparative-Analysis-of-NLP-Architectures-for-Materials-Science-Named-Entity-Recognition)
`Transformers` `NER` `Benchmarking`

Benchmarks NLP architectures for named-entity recognition on materials-mechanics and fatigue literature, a low-resource scientific domain.

</td>
</tr>
</table>

<details>
<summary><b>More public projects</b></summary>
<br>

| Project | What it is |
|---|---|
| [Fairness Audit of NYC Taxi Pricing](https://github.com/mathan0946/Fairness-Audit-of-NYC-Taxi-Pricing) | Tests whether ML pricing models are biased against low-income neighbourhoods |
| [Plagiarism Detector (BERT)](https://github.com/mathan0946/Plagiarism-Detector-Using-BERT) | Semantic similarity using transformer embeddings and cosine scoring, served with Flask |
| [EV Charging Session Prediction](https://github.com/mathan0946/EV-Charging-Session-Duration-Prediction) | EDA, clustering and regression for predicting charging-session duration |
| [Smart Tic-Tac-Toe](https://github.com/mathan0946/Java-Based-Smart-Tic-Tac-Toe-With-Minimax-AI-and-Multiplayer) | Unbeatable Minimax opponent written in Java |
| [Image Filter in C](https://github.com/mathan0946/Image-Filter-Application-using-C-language) | From-scratch mean and median filtering on raw BMP pixel data |

</details>

---

### Private work

Some of my strongest work isn't public: internship code, thesis work under review, or projects that handle credentials. I'm happy to walk through any of these in a conversation.

<details open>
<summary><b>🔒 TradeBot: agentic swing-trading system</b></summary>
<br>

`Claude agents` `MCP` `Redis Streams` `Postgres` `Upstox API` `pytest`

Agentic trading system for NSE cash equities, built with safety as the first requirement: **LLM agents plan, deterministic code enforces risk and executes.**

- **Pure-function risk gate** with versioned hard limits. Every order passes risk gate → approval → re-check → broker-side stop.
- Event-driven services (market feed, execution, watchdog, reconciliation) communicate over a durable, replayable **Redis Streams** bus.
- Append-only **Postgres audit log** and decision journal. The broker is treated as the source of truth for positions and cash.
- **Read-only MCP server** gives agents market and portfolio context without any order-placement tools.
- Upstox REST and WebSocket (protobuf) integration, with a paper broker and replay data for testing.

</details>

<details>
<summary><b>🔒 More private projects</b></summary>
<br>

| Project | Summary |
|---|---|
| **Infineon Technologies** | Internship work (internal, can't be shared) |
| **AgriGuru** | Agricultural assistant for data-driven farming decisions |
| **Biomedical NER** | Entity extraction pipeline for clinical and biomedical text |
| **Finovate** | Fintech platform with a React/TypeScript front end and a Python service layer |
| **SkillSurge** | Skill-development and learning platform |

</details>

---

### Toolkit

**Languages & frameworks**

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,js,cpp,c,java,react,nextjs,flask,fastapi,nodejs&theme=dark" alt="languages and frameworks" />
</p>

**ML & deep learning**

<p>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&theme=dark" alt="ml" />
  &nbsp;
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" height="40" alt="Hugging Face" />
</p>

**LLMs, agents & retrieval**

<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP-111111?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" alt="Qdrant" />
</p>

**Data, cloud & infra**

<p>
  <img src="https://skillicons.dev/icons?i=kafka,redis,postgres,mysql,mongodb,firebase,docker,gcp,azure,raspberrypi,git,linux,vercel&theme=dark" alt="infra" />
</p>

---

<div align="center">

**Open to research collaborations, AI engineering roles and interesting problems.**
<br>
<sub>Built for the messy real world, one commit at a time.</sub>

</div>
