<div align="center">

![Ayush Singh Tomar — AI Engineer](doc/banner.svg)

### AI Agent & RAG Developer — LangGraph · FastAPI · Live Deployed

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=650&lines=Shipping+deployed+AI+systems%2C+end+to+end.;RAG+with+citations+%7C+Multi-agent+orchestration;LangGraph+%7C+FastAPI+%7C+Groq+%7C+MCP;Open+to+full-time+AI+Engineer+roles+%C2%B7+2027+grad." alt="Typing SVG" />

<br/>

**RAG with CI-gated evals · LoRA fine-tune: 17.7% → 88.5% verdict accuracy · 10+ live demos**

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Site-6366F1?style=for-the-badge&logo=vercel&logoColor=white)](https://ayush-s-tomar.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ayushsinghtomar)
[![Dev.to](https://img.shields.io/badge/Dev.to-Blog-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white)](https://dev.to/ayushsinghtomar)
[![Upwork](https://img.shields.io/badge/Upwork-Hire_Me-6FDA44?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/ayushtomar)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ayushsinghtomar22@gmail.com)

<br/>

<table>
<tr>
<td align="center"><b>5.0★</b><br/><sub><a href="https://www.upwork.com/freelancers/ayushtomar">Freelance client rating (Upwork)</a></sub></td>
<td align="center"><b>Live</b><br/><sub><a href="https://intellect-docs-ai.vercel.app/eval">AskMyDocs eval dashboard</a>, CI-gated</sub></td>
<!-- TODO: add a 4th cell with one real AskMyDocs eval number, e.g. "<b>0.9x</b> faithfulness on N questions (as of date)" -->
<td align="center"><b>1</b><br/><sub><a href="https://huggingface.co/Kus-hal/resume-screener-lora">Model published on Hugging Face</a></sub></td>
</tr>
</table>

</div>

---

## About Me

Final-year B.Tech IT student (MITS Gwalior, 2023–2027) building AI systems that ship: architecture, backend, frontend, CI, and deployment. My flagship work is **AskMyDocs**, a RAG tool that cites its exact source and refuses to guess, and **SalesAgent**, which turns a LinkedIn URL into a researched cold email in under a minute.

- 💼 Freelance AI Developer on Upwork (5.0/5.0 client rating)
- 🔭 Specializing in RAG pipelines, multi-agent systems, LLM fine-tuning (LoRA/PEFT), and MCP tool serving
- 🏆 NPTEL (IIT Kanpur): Elite, Top 5%, Cloud Computing & Distributed Systems (90%)

<!-- TODO: add a line like: 🌱 Currently building: ___ · Learning: ___ -->

---

## Top Projects

<table>
<tr>
<td width="70%">

### 1. [AskMyDocs](https://github.com/ayush-s-tomar/intellect-docs-ai) — RAG Document Q&A
[Live Demo](https://intellect-docs-ai.vercel.app/) · <sub>repo name: `intellect-docs-ai`</sub>

Answers questions over 50-page PDFs in under 3 seconds, returning the exact source chunk and cosine similarity score behind every answer — and withholds an answer instead of hallucinating when the document doesn't cover it. Ships with an LLM-as-judge + keyword-validation eval pipeline wired into CI to catch retrieval regressions before deploy. Current eval numbers are always on the [live dashboard](https://intellect-docs-ai.vercel.app/eval), not hardcoded here.

<img src="doc/gifs/askmydocs-demo.gif" width="500" alt="AskMyDocs demo: asking a question over a PDF and getting a cited answer" />

`Next.js` `Supabase (pgvector)` `Cohere` `Groq`

</td>
<td width="30%"><sub>CI-gated retrieval eval, not just a demo.</sub></td>
</tr>
<tr>
<td>

### 2. [SalesAgent](https://github.com/ayush-s-tomar/salesagent) — Autonomous B2B Sales Agent
[Live Demo](https://salesagent-ai.streamlit.app/) · [Writeup](https://dev.to/ayushsinghtomar/i-got-tired-of-writing-cold-emails-so-i-built-an-ai-agent-to-do-it-for-me-2m4h)

Paste a LinkedIn URL — a LangGraph research node pulls real signal, a Random Forest model scores the lead, and Groq drafts a hyper-personalized cold email referencing actual company events (94/100 on the Satya Nadella demo run, referencing a real, live job posting). End to end in under 45 seconds. A self-built eval harness caught two production bugs before they shipped — uniform lead scores and a missing sender identity in generated emails.

<img src="doc/gifs/salesagent-demo.gif" width="500" alt="SalesAgent demo: LinkedIn URL in, researched cold email out" />

`LangGraph` `FastAPI` `React` `scikit-learn` `Groq` `Tavily`

</td>
<td><sub>Full agentic loop + ML scoring + eval harness.</sub></td>
</tr>
<tr>
<td>

### 3. [LoRA Fine-Tuned Resume Screener](https://github.com/ayush-s-tomar/resume-screener-lora) — Published on Hugging Face
[Try it](https://resume-screener-lora.streamlit.app/) · [Hugging Face](https://huggingface.co/Kus-hal/resume-screener-lora)

Fine-tuned a LoRA adapter (r=16, just 0.44% of parameters trained) on Qwen2.5-0.5B so structured JSON resume-fit verdicts are the model's default output — not something coaxed out with prompting. Benchmarked against zero-shot on the same 96-example eval set: verdict accuracy went from 17.7% to 88.5%, and mean score error dropped from 32.03 to 5.39 points — fine-tuning fixed judgment, not just output format. Validation loss tracked training loss across 3 epochs with no divergence, confirming no overfitting. The hosted demo serves scoring through a Groq-hosted backend for free-tier hosting reasons; the trained adapter itself runs locally with no API key (details in the repo's Deployment Note).

`Qwen2.5-0.5B` `LoRA (PEFT)` `PyTorch` `Hugging Face Transformers`

</td>
<td><sub>Training work, not just inference — and published.</sub></td>
</tr>
<tr>
<td>

### 4. [AgentLoop](https://github.com/ayush-s-tomar/agentloop) — Multi-Step Research Agent
[Live Demo](https://agentloop.onrender.com/)

Not a chatbot — a research agent that decomposes a question into sub-questions, searches the live web, reflects on gaps in its own notes, loops back, and delivers a fully cited report. Two-tier memory (short-term run state + long-term SQLite recall) streams live trace events to the UI as it reasons.

`FastAPI` `LangGraph` `Groq` `SQLite` `Tavily`

</td>
<td><sub>Plan → act → reflect → loop, with visible reasoning traces.</sub></td>
</tr>
<tr>
<td>

### 5. [Portfolio MCP Server](https://github.com/ayush-s-tomar/portfolio-mcp-server) — Published on PyPI & the MCP registry

A working MCP server exposing 5 tools — project search, stack filtering, resume summary — so any MCP client (Claude, Cursor) can query this portfolio as live, structured data instead of a static page. `pip install portfolio-mcp-server` and it's live in under a minute. Open to contributors: see the [good first issue](https://github.com/ayush-s-tomar/portfolio-mcp-server/issues).

`Python` `MCP (FastMCP SDK)` `stdio transport` `Claude Desktop`

</td>
<td><sub>Shipped as a package, with outside contributions welcome.</sub></td>
</tr>
</table>

---

<details>
<summary><b>▶ More projects</b> (voice AI, automation agents, RAG variants & more)</summary>
<br>

**[Self-Healing RAG](https://github.com/ayush-s-tomar/self-healing-rag)** — [Live Demo](https://rag-critic-loop.streamlit.app/)
RAG pipeline that grades its own answers against the retrieved context — if a response isn't grounded, it reformulates the query and retries instead of returning an ungrounded answer.
`LangGraph` `Chroma` `Groq` `Streamlit`

**[LLM Cost Router](https://github.com/ayush-s-tomar/llm-cost-router)** — [Live Demo](https://llm-cost-router.streamlit.app/)
Heuristic query-complexity classifier that routes requests between a cheap and a far more expensive Groq model, cutting cost significantly on simple queries with no quality loss on complex ones. Live dashboard tracks real spend vs. a same-model baseline.
`FastAPI` `Groq (Llama 3.1 8B / 3.3 70B)` `Streamlit`

**[AI Interview Coach](https://github.com/ayush-s-tomar/ai-interview-coach)** — [Live Demo](https://mockinterview-ai.streamlit.app/)
Real-time voice interview simulator — answers scored on relevance, clarity, technical accuracy, and confidence via Groq LLaMA 3.3, with a downloadable PDF report.
`Streamlit` `Faster-Whisper` `Groq` `PDF Generation`

**[Agentic RAG Research Assistant](https://github.com/ayush-s-tomar/agentic-rag-research-assistant)** — [Live Demo](https://agentic-rag-groq.streamlit.app/) | [API Docs](https://agentic-rag-research-assistant-jjch.onrender.com/docs)
LangGraph tool-routing RAG system — retrieves grounded answers from uploaded PDFs via Chroma, declines out-of-scope questions, and routes queries between a cheap and large model based on complexity.
`LangGraph` `FastAPI` `Streamlit` `Chroma` `Groq`

**[AI Data Analyst Agent](https://github.com/ayush-s-tomar/ai-data-analyst)** — [Live Demo](https://askthedata-ai.streamlit.app/)
Upload CSV, Excel, PDF, Parquet, XML, SQLite, ODS, or Feather files — ask questions in plain English, get instant charts and insights.
`Streamlit` `Groq` `pandas`

**[Email Agent](https://github.com/ayush-s-tomar/Email-agent)** — [Live Demo](https://ai-inbox-agent.streamlit.app/)
AI Gmail agent that classifies emails and drafts context-aware replies you can approve or edit before sending.
`IMAP` `SMTP` `Groq` `LLaMA 3.3` `Streamlit`

**[ARIA – Voice AI Assistant](https://github.com/ayush-s-tomar/aria-voice-assistant)** — [Live Demo](https://aria-bot.streamlit.app/)
Speech-to-speech AI assistant with 99-language support and conversation memory. Speak in any language — ARIA transcribes, thinks, and talks back.
`FastAPI` `Faster-Whisper` `Groq` `LLaMA` `gTTS`

**[ResumeIQ](https://github.com/ayush-s-tomar/ResumeIQ)** — [Live Demo](https://resume-iq-screener.streamlit.app/)
AI resume screener that scores ATS compatibility, identifies gaps, and exports detailed PDF reports.
`Python` `Flask` `Groq`

**[StartupScope](https://github.com/ayush-s-tomar/startupscope)** — [Live Demo](https://startupscope-ai.streamlit.app/)
Multi-agent CrewAI crew — Researcher, Analyst, and Writer agents collaborate to search the web and generate structured startup intelligence reports.
`CrewAI` `Groq` `Streamlit`

**[JobHunt](https://github.com/ayush-s-tomar/jobhunt)** — [Live Demo](https://jobhunt-ai.streamlit.app/)
AI-powered Telegram job aggregator — scores every post and auto-applies via email or form-fill. Watches job channels 24/7 so you don't have to.
`FastAPI` `PostgreSQL` `Groq`

**[North Star Support Chatbot](https://github.com/ayush-s-tomar/northstar-chatbot)** — Local only
AI-powered customer support chatbot for a North Star outdoor gear store, with full conversation handling and escalation logic.
`React` `FastAPI` `Groq` `LLaMA`

</details>

<details>
<summary><b>▶ Archived</b></summary>
<br>

**[n8n Email → Slack](https://github.com/ayush-s-tomar/n8n-email-slack)** — *Archived, hosting suspended*
No-code AI automation pipeline: fetches unread Gmail → summarizes with Groq LLaMA → detects priority → pushes digest to Slack.
`n8n` `Groq` `Gmail` `Slack`

</details>

---

## Experience & Achievements

**Freelance AI Developer** — Self-Employed, Remote · *May 2026 – Present*
Design and ship deployed AI systems end-to-end for clients — agentic workflows, RAG pipelines, LLM tooling. Delivered a chatbot contract via Upwork Talent Accelerator end-to-end in 3 days (5.0/5.0 client rating).

**Cloud Computing and Distributed Systems** — NPTEL (IIT Kanpur)
Elite + Top 5% Topper, 90% (Jan–Mar 2026).

---

## Stack

**Core — used across most projects**
`Python` `LangGraph` `FastAPI` `Groq` `LLaMA 3.3` `Streamlit` `Git`

**AI / LLM**
`LangChain` `CrewAI` `MCP` `LoRA/PEFT` `PyTorch` `Hugging Face Transformers` `Whisper` `Prompt Engineering` `scikit-learn`

**Frontend & Data**
`React` `Next.js` `JavaScript/TypeScript` `SQL` `Supabase (pgvector)` `PostgreSQL` `Chroma` `pandas`

**Infra & Deployment**
`Docker` `Vercel` `Render` `Flask`

---

## GitHub Stats

<div align="center">

![Ayush's GitHub Stats](https://github-readme-stats.vercel.app/api?username=ayush-s-tomar&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=6366f1&icon_color=6366f1&text_color=ffffff&count_private=true)

![GitHub Streak](profile/streak.svg)

</div>

<div align="center">

![Snake animation](https://raw.githubusercontent.com/ayush-s-tomar/ayush-s-tomar/output/github-snake-dark.svg)

</div>

---

## Latest Blog Posts

<!-- BLOG-POST-LIST:START -->
- [I built a multi-agent AI system that researches any startup in under 90 seconds](https://dev.to/ayushsinghtomar/i-built-a-multi-agent-ai-system-that-researches-any-startup-in-under-90-seconds-iai)
- [I Built an AI Agent That Thinks Before It Answers — And Loops Back When It Doesn&#39;t Know Enough](https://dev.to/ayushsinghtomar/i-built-an-ai-agent-that-thinks-before-it-answers-and-loops-back-when-it-doesnt-know-enough-39o)
- [My LLM App Was Charging Rent-Controlled Tenants Penthouse Prices — So I Built a Router to Fix It](https://dev.to/ayushsinghtomar/my-llm-app-was-charging-rent-controlled-tenants-penthouse-prices-so-i-built-a-router-to-fix-it-38cl)
- [Two Bugs That Almost Shipped in My Agentic RAG Assistant](https://dev.to/ayushsinghtomar/two-bugs-that-almost-shipped-in-my-agentic-rag-assistant-2fm0)
- [I Got Tired of My Portfolio Looking Like a List of Links. So I Built an MCP Server for It.](https://dev.to/ayushsinghtomar/i-got-tired-of-my-portfolio-looking-like-a-list-of-links-so-i-built-an-mcp-server-for-it-440o)
<!-- BLOG-POST-LIST:END -->

---

<div align="center">

### Let's Build Something

Have a problem worth an agent, a RAG pipeline, or an LLM integration? Reach out on [LinkedIn](https://linkedin.com/in/ayushsinghtomar), read the build logs on [Dev.to](https://dev.to/ayushsinghtomar), or [start a contract on Upwork](https://www.upwork.com/freelancers/ayushtomar).

</div>
