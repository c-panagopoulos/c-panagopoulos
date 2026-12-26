<p align="center">
  <img src="assets/banner.png" alt="Charalampos Panagopoulos: Full-Stack Development, AI Integration, Homelab" width="100%" />
</p>

<p align="center">
  <a href="https://cpanagopoulos.dev"><img src="https://img.shields.io/badge/Portfolio-cpanagopoulos.dev-0F172A?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/c-panagopoulos"><img src="https://img.shields.io/badge/LinkedIn-c--panagopoulos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:contact@cpanagopoulos.dev"><img src="https://img.shields.io/badge/Email-contact%40cpanagopoulos.dev-334155?style=for-the-badge" alt="Email" /></a>
</p>

## Hi, I'm Charalampos (Haris) 👋

I'm a junior full-stack developer in Athens, Greece. I build **AI agents and full-stack apps that keep working in production**, with React, Node.js and PostgreSQL, and I run them on servers I manage myself.

I came to software from customer and technical support, where four years taught me to find the real cause behind a vague problem and to follow every case until it is closed. I bring the same habit to code: **the model proposes, the code decides, and I measure before I change anything.**

<table>
  <tr>
    <td align="center" width="33%">🥉<br/><b>Bronze medal</b><br/>HackerRank Orchestrate, Dec 2026<br/><sub>#534 of 4,459 · top 13%</sub></td>
    <td align="center" width="33%">🚀<br/><b>3 live demos</b><br/>Hermes · TapStudy · Portfolio<br/><sub>each one built and deployed end to end</sub></td>
    <td align="center" width="33%">🖥️<br/><b>Self-hosted homelab</b><br/>Debian · Docker · monitoring<br/><sub>where my tools and automations run</sub></td>
  </tr>
</table>

---

## ✨ Featured projects

### 🥉 [Campaign Budget Agent](https://github.com/c-panagopoulos/campaign-budget-agent) &nbsp;·&nbsp; [Decision records](https://github.com/c-panagopoulos/campaign-budget-agent/blob/main/docs/decisions.md)

**Bronze medal at HackerRank Orchestrate (December 2026), ranked #534 of 4,459.** Built with Claude Code in under 7 hours of the 24-hour hackathon: an AI agent that decides which ads a marketing agency should fund, where, and how much, for 500 client requests, using only the evidence available on each decision date.

- **Code calculates, the LLM judges, the verifier enforces.** Every metric comes from deterministic code; Claude Haiku only judges, through 13 read-only tools on a hand-built Messages API loop; a verifier blocks any invalid plan and, when in doubt, spends nothing
- **Scored by HackerRank:** code 27/30, output 24.3/30
- **My own evaluation:** exact allocations on 36 of 37 labelled samples, 0 hard-rule failures across the 500 requests, and the attacker's target funded in 0 of 42 prompt-injection runs
- **About half a US cent per request**, because Haiku matched Sonnet on my dev set at a fraction of the cost (measured, recorded in an ADR)

`Node.js 24` · `Claude API (Haiku, Sonnet vision)` · `Zod` · `node:sqlite` · `32 unit tests` · `20 ADRs`

### 💬 [Hermes: AI Customer-Service Chatbot](https://github.com/c-panagopoulos/hermes-ai) &nbsp;·&nbsp; [Live demo](https://hermes.cpanagopoulos.dev)

A full-stack RAG chatbot built from scratch: answers are grounded in your own documents and cite their sources.

- **Custom RAG pipeline:** PDF ingestion, chunking, local multilingual embeddings (`multilingual-e5-small`) in PostgreSQL + `pgvector`, so Greek and English questions find documents in either language
- **Survived a production incident:** when a paid embedding API ran out of credits and every chat returned HTTP 500, I added a PostgreSQL full-text-search fallback first, then replaced the paid API with a local model
- **Real-time token streaming** over Server-Sent Events, and a JWT-protected admin dashboard with live analytics
- **Human handoff** through an n8n webhook that opens an escalation case (paused on the live demo during a server move)

`React 19` · `Express` · `PostgreSQL + pgvector` · `Transformers.js` · `Groq` · `SSE` · `n8n` · `Cloudflare Tunnel`

### ⏱️ [TapStudy: NFC Study Tracker with a Local LLM](https://github.com/c-panagopoulos/tapstudy) &nbsp;·&nbsp; [Live demo](https://tapstudy.cpanagopoulos.dev)

Tap an NFC tag on the desk to start or stop a study session. No app to open, no timer to remember.

- **Fact-first AI insights:** a 1.5B local model (Ollama) never computes a number; every statistic is calculated in JavaScript and its output is checked against prompt injection before it reaches the page
- **One Docker image** with React, Express, PostgreSQL and nginx, deployed as a public read-only demo behind a Cloudflare Tunnel and as a private copy on my homelab
- **Hardened for the public internet:** per-IP rate limiting and a read-only mode enforced on the backend, not just hidden in the UI

`React 19` · `Recharts` · `Express 5` · `PostgreSQL` · `Ollama` · `Docker` · `nginx` · `Cloudflare Tunnel`

### More projects

| Project | What it is |
|---|---|
| 🔎 [Ghost Data: Deletion-Audit Agent](https://github.com/c-panagopoulos/deletion-audit-agent) | My first Orchestrate (Oct 2026, top 37%): an agent that checks whether personal data is really deleted across databases, logs, PDFs and screenshots. Raised the share of 32 labelled samples reaching the correct deletion status from 75% to 96.9%. Two months later: top 13% and a bronze medal. |
| 🌐 [Portfolio with a RAG assistant](https://github.com/c-panagopoulos/Personal-Website) | [cpanagopoulos.dev](https://cpanagopoulos.dev): the "about me" is a chat assistant that answers only from my notes, shows the sources it used, and stops the stream if its system prompt starts to leak. |
| ⚙️ [n8n automations](https://github.com/c-panagopoulos/n8n-automations) | Two self-hosted workflows in daily use: handwritten notes become task cards through OpenAI Vision, and an AI scheduler writes my day to the calendar. |

---

## 🧰 Tech stack

<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API" />
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</p>

**AI:** RAG · local embeddings · tool-using agents · output validation · prompt-injection defense · evaluation-driven development<br/>
**Tools:** Claude Code (daily) · Git & GitHub · Postman · Cloudflare Tunnel · Tailscale · Vercel

## 🖥️ Homelab

A Debian server at home (Dell OptiPlex) where my services and automations run in Docker, with monitoring, Tailscale for remote access, self-hosted n8n, and a local LLM for homelab tasks. It is where I learn the operations side, and I would like to grow toward platform engineering.

## 📚 Currently learning

- **TypeScript**, starting with React and Express
- **Full Stack Open** (University of Helsinki)

---

<p align="center"><sub>Thanks for stopping by. Open to junior developer roles: on-site or hybrid in Athens, remote, or relocation within the EU.</sub></p>
