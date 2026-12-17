<p align="center">
  <img src="assets/banner.svg" alt="Akshay Juluri, voice AI engineer in Hyderabad. Phone agents in Telugu, Hindi and English." width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/akshayjuluri/"><img src="https://img.shields.io/badge/LinkedIn-akshayjuluri-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Hyderabad-India-0d9488?style=flat-square" alt="Hyderabad, India" />
  <img src="https://img.shields.io/badge/open%20to-Voice%20AI%20%C2%B7%20AI%20%C2%B7%20Backend%20roles-7c3aed?style=flat-square" alt="Open to Voice AI, AI engineer and backend roles" />
</p>

### Hi, I'm Akshay

I build voice agents that pick up real phone calls, in the language the caller speaks, and
do the work: book the appointment, take the lead, transfer to a person, call back
tomorrow. Most of what I write lives behind the call: telephony, turn-taking, tools, and
the tests that prove an agent did what it said it did.

### What I'm building now

I'm the engineer on a multi-tenant voice AI platform at **Scandum**, Hyderabad (July 2026
to now). Inbound and outbound agents run over phone carriers, with barge-in and live
language switching across Telugu, Hindi, Tamil, Kannada and English.

| | |
|---|---|
| **389** merged pull requests | **9,500+** automated tests |
| **340** simulated caller personas for evals | **2,700+** calls by one collections agent in 24 days |
| **24** typed agent tools, plus tools customers define | Retrieval cut from **208-288 ms to 51 ms** |

```mermaid
flowchart LR
    C(["📞 Caller"]) --> P["Phone carrier<br/>Plivo · Twilio"]
    P --> S["Speech to text<br/>VAD · barge-in"]
    S --> L["LLM + tools<br/>Claude · Gemini"]
    L <--> T[("Bookings · CRM<br/>knowledge base")]
    L --> V["Text to speech<br/>Telugu · Hindi · English"]
    V --> P
    E["340 simulated callers<br/>+ outcome checks"] -. tests .-> L
```

- **Agent runtime:** typed tools and customer-defined HTTP tools, with LLM failover that
  only switches before the first token, so a caller never hears two half-answers.
- **Hybrid RAG:** pgvector + full-text search fused with RRF, and query-embedding caching.
- **Evals:** simulated calls run against the real agent core: 340 caller personas, an LLM
  judge, and checks on what the agent actually did, not only on what it said.
- **Tooling:** an 80+ tool assistant exposed as an MCP server.

The platform code is private. The numbers above come from it.

Before Scandum I was a software engineering intern at **Zenoti**, working on the AI
Receptionist voice agent.

### Things you can open

| Project | What it is | Stack |
|---|---|---|
| [**lesson-forge**](https://github.com/Akshayy67/lesson-forge) | An agent that writes a lesson, grades it against 14 pass/fail checks, rewrites until it passes, and learns rules from its own failures | Python · LangGraph · LLM judges |
| [**money-tracker**](https://github.com/Akshayy67/money-tracker) | Offline-first AI expense tracker for India: reads bank and UPI SMS, learns your categories, forecasts cash flow | Kotlin · Android |
| [**LRU-Cache**](https://github.com/Akshayy67/LRU-Cache) · [live](https://lru-cache-iota.vercel.app) | Watch the hash map and the linked list move on every `get` and `put` | React · TypeScript |
| [**avl-tree-visualizer**](https://github.com/Akshayy67/avl-tree-visualizer) | Every AVL rotation (LL, LR, RL, RR) animated, with heights, balance factors and code tracing | TypeScript |
| [**Contact-Manager-trie-**](https://github.com/Akshayy67/Contact-Manager-trie-) · [live](https://contact-manager-trie.vercel.app) | A contact book whose search shows the trie being walked as you type | TypeScript |
| [**LeetCode**](https://github.com/Akshayy67/LeetCode) | 450+ solutions in Java, by topic | Java |

### Tools I use every day

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Pipecat-111827?style=flat-square" alt="Pipecat" />
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Sarvam%20AI-1f2937?style=flat-square" alt="Sarvam AI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square" alt="pgvector" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" alt="AWS" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
</p>

### A year of commits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Akshayy67/Akshayy67/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Akshayy67/Akshayy67/output/snake.svg" />
  <img alt="The last year of contributions, eaten by a snake" src="https://raw.githubusercontent.com/Akshayy67/Akshayy67/output/snake.svg" />
</picture>

<sub>B.Tech CSE, SNIST (2026). 600+ LeetCode problems. If you are building voice agents,
I'd like to hear about it: <a href="https://www.linkedin.com/in/akshayjuluri/">LinkedIn</a>.</sub>
