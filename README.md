<div align="center">
  <img src="github readme.png" alt="Profile Banner" width="100%" />

  # Rehan Tariq
  ### Applied AI Engineer · Local-First AI Systems

  **Building agentic workflows, real-time voice systems and RAG platforms, and open-source AI tools that run on hardware you already own.**

  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rehantariqbhatti)
  [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/reh1t)
  [![Website](https://img.shields.io/badge/rehantariq.tech-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rehantariq.tech)
  [![Status](https://img.shields.io/badge/Remote_Work-US_%7C_EU_Friendly-emerald?style=for-the-badge)](#)

  <br/>

  ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
  ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
  ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
  ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
  ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
  ![Remotion](https://img.shields.io/badge/Remotion-0B84F3?style=flat-square)
  ![MCP](https://img.shields.io/badge/MCP_%26_Agents-6E56CF?style=flat-square)
  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
  ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
</div>

---

## ⚡ Executive Summary

I am an **Applied AI Engineer** focused on bridging generative models with reliable, production-ready systems. My recent work centers on **local-first AI tooling**, **sub-second voice-to-voice agents**, **event-driven code governance pipelines** and **automated application security testing**, with an emphasis on deterministic evaluation, low latency and clean systems architecture.

* 🌐 **Available For:** Full-Time / Contract Applied AI Engineer & Founding AI Engineer roles (Worldwide Remote, US & EU timezone overlap).
* 🎯 **Core Focus:** Local open-weight models, Multi-Agent Orchestration, Real-Time Voice over WebSockets, and RAG Platforms.
* 🔭 **Currently Building:** NollaFrame, an open-source launch-video studio that runs fully on a laptop.

---

## 🎬 Now Building: NollaFrame

### [reel-pipeline — Local, Open-Source Launch Video Studio](https://github.com/reh1t/reel-pipeline)
*Turns a product, a reference video and an idea into a launch video, entirely on your own machine.*

<!-- Add the launch film GIF here: <img src="nollaframe-demo.gif" width="100%" /> -->

| | |
| :--- | :--- |
| **Pipeline** | Local writer model (Ollama) → storyboard → local voice → Remotion render → automated QA |
| **Hardware** | Runs on one laptop with an 8 GB NVIDIA GPU, no API keys, no per-video cloud cost |
| **Guardrails** | Claim checks catch invented numbers; a hash-chained event log records every step |
| **Agent-Ready** | HTTP, MCP and TUI interfaces so coding agents do the heavy lifting while a human approves the plan |
| **Status** | Early open-source project (MIT), tested on Windows 11 so far. Issues and PRs welcome |

---

## 🚀 Featured Engineering Systems

### 🚨 [OpsVoice SRE Commander — Autonomous Incident Management](https://github.com/reh1t/opsvoice)
*An autonomous, voice-driven AI agent for real-time infrastructure triage and remediation.*
* **Tech Stack:** Python, FastAPI, WebSockets, Next.js, Groq, Pytest (Eval Harness).
* **Key Highlight:** Implemented strict Eval-Driven Development (EDD) to guarantee zero-hallucination tool calling, allowing the agent to safely execute `fetch_logs` and `execute_rollback` commands during simulated outages.

### 🎙️ [Agent Builder v2 — Real-Time Voice AI Orchestration](https://github.com/reh1t/agent_builder_v2)
*A high-throughput WebSocket API for deploying low-latency conversational voice agents.*
* **Tech Stack:** Node.js, Express, WebSockets, FAISS Vector Search, Streaming STT/TTS Pipelines.
* **Key Highlight:** Sub-800ms full-duplex voice response latency with integrated vector knowledge retrieval and connection-level WebSocket authentication.

### 🛡️ [SecurityCell — Automated Web Vulnerability Scanner](https://github.com/reh1t/security-cell)
*An automated dynamic application security testing (DAST) suite for auditing web endpoints and APIs against OWASP Top 10 vulnerabilities.*
* **Tech Stack:** Python, Flask, Next.js, Tailwind CSS, Cryptographic Domain Verification.
* **Key Highlight:** Executes 18 modular attack analyzers (SQLi, SSRF, BAC, CSRF, CSP) with automated DNS/meta-tag ownership validation and structured risk reporting.

### 🤖 [AI-Powered PR Reviewer — Event-Driven Code Governance](https://github.com/reh1t/ai-powered_pr_reviewer)
*An automated, serverless code analysis pipeline that reviews GitHub Pull Requests via live webhooks.*
* **Tech Stack:** FastAPI (Python), HMAC-SHA256 Auth, Unified Diff Token-Chunking Engine, GitHub Apps API.
* **Key Highlight:** Evaluates multi-file unified diffs (up to 32k tokens) and dispatches structured, line-level security and performance feedback in under 15 seconds.

<details>
<summary><b>More projects</b></summary>

### 🧭 [Career Autopilot Engine](https://github.com/reh1t/career-autopilot)
*An autonomous application pipeline engine featuring multi-agent orchestration and a terminal UI.*
* **Tech Stack:** Go (Terminal UI / Catppuccin Theme), Node.js, Bash Automation, Multi-Agent Workflows.
* **Key Highlight:** Full zero-data-loss pipeline with deterministic deduplication, automated CI/CD with CodeQL/SBOM, and real-time operational observability.

### 📄 [DocInsights — Unstructured RAG Platform](https://github.com/reh1t/docinsights)
*A test-driven Retrieval-Augmented Generation document analysis engine.*
* **Tech Stack:** Python, Pytest, Custom Semantic Extractors, Vector Similarity Retrieval.
* **Key Highlight:** Complete test coverage across chunking, normalization, and semantic query parsing pipelines.

</details>

---

## 🛠️ Technical Arsenal

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **Local & Open-Weight AI** | Ollama, Qwen, Kokoro TTS, Whisper, Remotion, VRAM-aware model scheduling |
| **Applied AI & LLMs** | OpenAI API, Anthropic Claude, Groq, LangChain, LangGraph, RAG, FAISS, Embeddings |
| **Agents & Tooling** | MCP Servers, Multi-Agent Orchestration, Coding Agents (Claude Code, OpenCode), Eval Harnesses |
| **Real-Time Voice & Audio** | WebSockets, Twilio Media Streams, G.711 / PCM Audio Streaming, STT, TTS |
| **Backend & APIs** | Python (FastAPI, Flask), Node.js (Express), Go, RESTful APIs, OpenAPI/Swagger, HMAC Auth |
| **Databases & State** | PostgreSQL, Supabase, Redis, Local Vector Stores, In-Memory Caching |
| **Frontend & UI** | Next.js, React, TypeScript, Tailwind CSS, Terminal UIs (TUI) |
| **DevOps & Security** | Docker, GitHub Actions CI/CD, CodeQL, DAST Scanning, Linux / Bash Scripting, Git |

---

## 🧠 How I Build

* **Local First:** If an open-weight model on a consumer GPU is good enough, it ships that way. Cloud models are a choice, not a default.
* **Plan Before Code:** Agents write a plan a human can read and change before they touch anything. The human keeps the one decision that matters.
* **Deterministic Guardrails:** LLM outputs are parsed into strict schemas (Pydantic / Zod) and checked before they reach databases, APIs or users.
* **Latency Over Bloat:** Real-time AI must feel immediate. Streaming, smaller payloads and less middleware beat heavier models.
* **Observability & Reliability:** Evals, fallback states and structured logs, so failures can be found and fixed instead of guessed at.

---

## 🤝 Open Source

Contributor to [@Opencomplai](https://github.com/Opencomplai) and [@openroot](https://github.com/openroot). Maintainer of [reel-pipeline](https://github.com/reh1t/reel-pipeline).

---

## 📬 Let's Connect

* **LinkedIn:** [linkedin.com/in/rehantariqbhatti](https://www.linkedin.com/in/rehantariqbhatti)
* **GitHub:** [github.com/reh1t](https://github.com/reh1t)
* **Website:** [rehantariq.tech](https://rehantariq.tech)
