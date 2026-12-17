<div align="center">

![Ayush Singh Tomar — AI Engineer](doc/banner.svg)

### AI engineer building RAG systems, LLM agents, and evaluation tooling

Final-year B.Tech IT student at MITS Gwalior · Graduating 2027 · Open to full-time AI Engineer roles

[Portfolio](https://ayush-s-tomar.vercel.app) · [LinkedIn](https://linkedin.com/in/ayushsinghtomar) · [Dev.to](https://dev.to/ayushsinghtomar)

</div>

---

I build AI applications end to end: retrieval pipelines, tool-using workflows, evaluation, APIs, user interfaces, and deployment. I focus on making system behavior inspectable and stating what an evaluation does—and does not—show.

## Selected projects

### [AskMyDocs](https://github.com/ayush-s-tomar/intellect-docs-ai) — document Q&A with citations

A Next.js RAG app that answers questions over uploaded documents and shows the retrieved source chunks. The repository includes a live demo, evaluation dashboard, unit tests, and CI checks for tests, lint, types, dependency audit, and production build.

[Live demo](https://intellect-docs-ai.vercel.app/) · [Evaluation dashboard](https://intellect-docs-ai.vercel.app/eval) · [Case study](case-studies/askmydocs.md) · [Source](https://github.com/ayush-s-tomar/intellect-docs-ai)

### [Resume Screener](https://github.com/ayush-s-tomar/resume-screener-lora) — LoRA research artifact

A Qwen2.5-0.5B adapter trained to produce structured resume-fit verdicts; LoRA updates 0.44% of the model's parameters. It reports 88.5% verdict accuracy on 96 held-out synthetic examples, compared with 17.7% for the zero-shot baseline. On 36 hand-written resumes, accuracy falls to 44.4%. This is a research artifact, not a hiring tool; the project reports no real-world hiring validation or bias audit. The hosted demo uses a separate, larger Groq model rather than this adapter.

[Repository and evaluation details](https://github.com/ayush-s-tomar/resume-screener-lora) · [Case study](case-studies/resume-screener.md) · [Adapter](https://huggingface.co/Kus-hal/resume-screener-lora) · [Live demo](https://resume-screener-finetune.onrender.com/)

### [SalesAgent](https://github.com/ayush-s-tomar/salesagent) — researched B2B outreach drafts

A LangGraph workflow researches a lead and company, applies a Random Forest score trained on synthetic data, then drafts an email grounded in the collected evidence. The repository documents its evaluation limits and the public demo’s prototype constraints.

[Live demo](https://salesagent-theta.vercel.app/) · [Build notes](https://dev.to/ayushsinghtomar/i-got-tired-of-writing-cold-emails-so-i-built-an-ai-agent-to-do-it-for-me-2m4h) · [Source](https://github.com/ayush-s-tomar/salesagent)

### [AgentLoop](https://github.com/ayush-s-tomar/agentloop) — multi-step web research

A FastAPI and LangGraph research agent that decomposes a question, searches the web, revisits gaps, and returns a cited report. The repository includes evaluation artifacts and documents the small sample sizes and public-demo limitations.

[Live demo](https://agentloop.onrender.com/) · [Source](https://github.com/ayush-s-tomar/agentloop)

### [Self-Healing RAG](https://github.com/ayush-s-tomar/self-healing-rag) — grounded recovery loop

A LangGraph RAG system that critiques answers against retrieved evidence, reformulates weak queries, and falls back honestly when the evidence remains insufficient. It is designed as a small product with visible traces, citations, and explicit limitations.

[Live demo](https://rag-critic-loop.streamlit.app/) · [Source](https://github.com/ayush-s-tomar/self-healing-rag)

### [Portfolio MCP Server](https://github.com/ayush-s-tomar/portfolio-mcp-server) — queryable portfolio data

A Python package that exposes project and profile information to local MCP clients over stdio. It includes tool tests, a protocol smoke test, CI, and a browser-based matcher demo. Job-description matching is keyword-based, not a measure of candidate fit.

[PyPI package](https://pypi.org/project/portfolio-mcp-server/) · [Browser demo](https://ayush-s-tomar.github.io/portfolio-mcp-server/) · [Case study](case-studies/portfolio-mcp.md) · [Source](https://github.com/ayush-s-tomar/portfolio-mcp-server)

## How I work

- **Ship end to end:** public demos, APIs, interfaces, deployment, tests, and CI—not notebooks alone.
- **Measure the failure modes:** evaluation sets, baselines, robustness checks, and visible limitations accompany the interesting claims.
- **Prefer inspectable systems:** citations, traces, guardrails, and honest fallbacks make behavior easier to review.

## More work

- [LLM Cost Router](https://github.com/ayush-s-tomar/llm-cost-router) — routes requests by estimated complexity and compares spend against a baseline.
- [AI Data Analyst](https://github.com/ayush-s-tomar/ai-data-analyst) · [JobHunt](https://github.com/ayush-s-tomar/jobhunt) · [Agentic RAG Assistant](https://github.com/ayush-s-tomar/agentic-rag-research-assistant)
- [AI Interview Coach](https://github.com/ayush-s-tomar/ai-interview-coach) · [ARIA voice assistant](https://github.com/ayush-s-tomar/aria-voice-assistant)
- [All public repositories](https://github.com/ayush-s-tomar?tab=repositories)

## Experience and learning

- Freelance AI Developer on [Upwork](https://www.upwork.com/freelancers/ayushtomar).
- NPTEL Cloud Computing and Distributed Systems, IIT Kanpur: Elite certificate, Top 5%, 90% (Jan–Mar 2026).

## Tools I use

**AI and evaluation:** Python, LangGraph, LangChain, MCP, PyTorch, PEFT/LoRA, Hugging Face, scikit-learn  
**Application stack:** FastAPI, TypeScript, React, Next.js, Streamlit, PostgreSQL, Supabase/pgvector, Chroma  
**Delivery:** GitHub Actions, Docker, Vercel, Render

## Writing

- [I built a multi-agent AI system that researches any startup in under 90 seconds](https://dev.to/ayushsinghtomar/i-built-a-multi-agent-ai-system-that-researches-any-startup-in-under-90-seconds-iai)
- [I Built an AI Agent That Thinks Before It Answers—and Loops Back When It Doesn't Know Enough](https://dev.to/ayushsinghtomar/i-built-an-ai-agent-that-thinks-before-it-answers-and-loops-back-when-it-doesnt-know-enough-39o)
- [Two Bugs That Almost Shipped in My Agentic RAG Assistant](https://dev.to/ayushsinghtomar/two-bugs-that-almost-shipped-in-my-agentic-rag-assistant-2fm0)

---

For AI engineering roles or project work, contact me on [LinkedIn](https://linkedin.com/in/ayushsinghtomar).
