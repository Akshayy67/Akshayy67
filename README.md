<p align="center">
  <img src="assets/banner.svg" alt="Akshay Juluri, voice AI engineer in Hyderabad. Phone agents in Telugu, Hindi, Tamil, Kannada and English." width="100%" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com/?font=JetBrains%20Mono&weight=600&size=22&duration=2800&pause=1400&color=2DD4BF&center=true&vCenter=true&width=720&height=48&lines=Voice%20agents%20that%20answer%20real%20phone%20calls%3B10%2C000%2B%20calls%20a%20month%20across%20multiple%20clients%3BTelugu%20%C2%B7%20Hindi%20%C2%B7%20Tamil%20%C2%B7%20Kannada%20%C2%B7%20English%3BEvals%20that%20check%20what%20the%20agent%20did" />
    <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com/?font=JetBrains%20Mono&weight=600&size=22&duration=2800&pause=1400&color=0F766E&center=true&vCenter=true&width=720&height=48&lines=Voice%20agents%20that%20answer%20real%20phone%20calls%3B10%2C000%2B%20calls%20a%20month%20across%20multiple%20clients%3BTelugu%20%C2%B7%20Hindi%20%C2%B7%20Tamil%20%C2%B7%20Kannada%20%C2%B7%20English%3BEvals%20that%20check%20what%20the%20agent%20did" />
    <img src="https://readme-typing-svg.demolab.com/?font=JetBrains%20Mono&weight=600&size=22&duration=2800&pause=1400&color=0F766E&center=true&vCenter=true&width=720&height=48&lines=Voice%20agents%20that%20answer%20real%20phone%20calls%3B10%2C000%2B%20calls%20a%20month%20across%20multiple%20clients%3BTelugu%20%C2%B7%20Hindi%20%C2%B7%20Tamil%20%C2%B7%20Kannada%20%C2%B7%20English%3BEvals%20that%20check%20what%20the%20agent%20did" alt="Voice agents that answer real phone calls. 10,000+ calls a month across multiple clients. Telugu, Hindi, Tamil, Kannada, English. Evals that check what the agent did." />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/akshayjuluri/"><img src="https://img.shields.io/badge/LinkedIn-akshayjuluri-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYTIuMDYyIDIuMDYyIDAgMSAxIDAtNC4xMjUgMi4wNjIgMi4wNjIgMCAwIDEgMCA0LjEyNXpNNy4xMTkgMjAuNDUySDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B" alt="LinkedIn: akshayjuluri" /></a>
  <img src="https://img.shields.io/badge/Hyderabad-India-0d9488?style=for-the-badge" alt="Hyderabad, India" />
  <img src="https://img.shields.io/badge/open%20to-Voice%20AI%20%C2%B7%20Agents%20%C2%B7%20Backend-7c3aed?style=for-the-badge" alt="Open to Voice AI, AI agent and backend roles" />
</p>

I build voice agents that pick up real phone calls, in the language the caller speaks, and do
the work: book the appointment, take the lead, transfer to a person, call back tomorrow. Most
of what I write lives behind the call: telephony, turn-taking, tools, and the tests that prove
an agent did what it said it did.

<p align="center">
  <img src="assets/metrics.svg" alt="In production: 10,000+ calls a month across multiple clients. 2,700+ calls in 24 days by one collections agent. 389 merged pull requests. 9,500+ automated tests. 340 simulated caller personas in the eval suite. 24 typed agent tools, plus tools customers define. Retrieval down from 208-288 ms to 51 ms." width="100%" />
</p>

### What I'm building now

I'm the sole engineer behind a multi-tenant voice AI platform at **Scandum**, Hyderabad (July
2026 to now). It handles **10,000+ calls a month across multiple clients**: inbound and
outbound agents over phone carriers, with barge-in and live language switching across Telugu,
Hindi, Tamil, Kannada and English.

```mermaid
flowchart LR
    C(["📞 Caller"]) --> P["Phone carrier<br/>Plivo · Twilio"] --> S["Speech to text<br/>VAD · barge-in"] --> L["LLM + tools<br/>Claude · Gemini"] --> V["Text to speech<br/>Telugu · Hindi · Tamil<br/>Kannada · English"]
    T[("Bookings · CRM<br/>knowledge base")] <--> L
```

- **Agent runtime:** 24 typed tools plus tools customers define over HTTP, with LLM failover
  that only switches before the first token, so a caller never hears two half-answers.
- **Evals:** simulated calls run against the real agent core: 340 caller personas, an LLM
  judge, and checks on what the agent actually did, not only on what it said. Every release
  goes through it before it reaches a customer.
- **Hybrid RAG:** pgvector + full-text search fused with RRF, with query-embedding caching.
  Retrieval went from 208-288 ms to 51 ms.
- **Cost:** about half the cost per call of the first working version, from tuning the
  speech-to-text, LLM and text-to-speech stages.
- **Tooling:** an 80+ tool assistant exposed as an MCP server.

The platform code is private. The numbers above come from it.

Before Scandum I was a software engineering intern at **Zenoti** (January to June 2026) on the
AI Receptionist voice agent. On my own, I built an automated testing framework for its voice
agents that simulates real caller conversations end to end. It replaced 70-80% of manual
testing.

### Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Akshayy67/lesson-forge"><img src="assets/cards/lesson-forge.svg" alt="lesson-forge: an agent that writes a lesson, grades it on 14 pass/fail checks, rewrites until it passes, and learns rules from its own failures. Python, LangGraph, Gemini or Claude, Streamlit." width="100%" /></a>
      <p align="center"><a href="https://github.com/Akshayy67/lesson-forge"><b>Code</b></a> · <a href="https://github.com/Akshayy67/lesson-forge/blob/main/docs/DESIGN.md">Design</a> · <a href="https://github.com/Akshayy67/lesson-forge/tree/main/runs/showcase">Real runs</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Akshayy67/money-tracker"><img src="assets/cards/money-tracker.svg" alt="money-tracker: an offline-first expense tracker for India that reads bank and UPI SMS, learns your categories and forecasts cash flow. Kotlin, Jetpack Compose, Room with SQLCipher, Claude API." width="100%" /></a>
      <p align="center"><a href="https://github.com/Akshayy67/money-tracker"><b>Code</b></a> · <a href="https://github.com/Akshayy67/money-tracker#key-engines-all-deterministic">How it works</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Akshayy67/LRU-Cache"><img src="assets/cards/LRU-Cache.svg" alt="LRU-Cache: watch the hash map and the doubly linked list move on every get and put, with O(1) for both. React, TypeScript, Vite, Tailwind CSS." width="100%" /></a>
      <p align="center"><a href="https://github.com/Akshayy67/LRU-Cache"><b>Code</b></a> · <a href="https://lru-cache-iota.vercel.app">Live demo</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Akshayy67/avl-tree-visualizer"><img src="assets/cards/avl-tree-visualizer.svg" alt="avl-tree-visualizer: every AVL rotation (LL, LR, RL, RR) animated step by step, with heights, balance factors and code tracing. React, TypeScript, D3, Zustand." width="100%" /></a>
      <p align="center"><a href="https://github.com/Akshayy67/avl-tree-visualizer"><b>Code</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Akshayy67/Contact-Manager-trie-"><img src="assets/cards/Contact-Manager-trie-.svg" alt="Contact-Manager-trie-: a contact book whose search walks a trie as you type, lighting up every node on the path. React, TypeScript, Zustand, IndexedDB with Dexie." width="100%" /></a>
      <p align="center"><a href="https://github.com/Akshayy67/Contact-Manager-trie-"><b>Code</b></a> · <a href="https://contact-manager-trie.vercel.app">Live demo</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Akshayy67/url-shortner"><img src="assets/cards/url-shortner.svg" alt="url-shortner: short links with custom aliases, QR codes, click analytics and expiry dates. Next.js 15, Supabase, TypeScript, Tailwind CSS." width="100%" /></a>
      <p align="center"><a href="https://github.com/Akshayy67/url-shortner"><b>Code</b></a> · <a href="https://url-shortner-five-sable.vercel.app">Live demo</a></p>
    </td>
  </tr>
</table>

### Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python%2Cfastapi%2Cpostgres%2Credis%2Caws%2Cdocker%2Cgithubactions%2Cts%2Cnodejs%2Creact%2Cnextjs%2Cflutter%2Ckotlin%2Cjava&perline=14&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=python%2Cfastapi%2Cpostgres%2Credis%2Caws%2Cdocker%2Cgithubactions%2Cts%2Cnodejs%2Creact%2Cnextjs%2Cflutter%2Ckotlin%2Cjava&perline=14&theme=light" />
    <img src="https://skillicons.dev/icons?i=python%2Cfastapi%2Cpostgres%2Credis%2Caws%2Cdocker%2Cgithubactions%2Cts%2Cnodejs%2Creact%2Cnextjs%2Cflutter%2Ckotlin%2Cjava&perline=14&theme=light" alt="Python, FastAPI, PostgreSQL, Redis, AWS, Docker, GitHub Actions, TypeScript, Node.js, React, Next.js, Flutter, Kotlin, Java" />
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pipecat-111827?style=flat-square" alt="Pipecat" />
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/Sarvam%20AI-1f2937?style=flat-square" alt="Sarvam AI" />
  <img src="https://img.shields.io/badge/Twilio-F22F46?style=flat-square" alt="Twilio" />
  <img src="https://img.shields.io/badge/Plivo-4CAF50?style=flat-square" alt="Plivo" />
  <img src="https://img.shields.io/badge/Deepgram-101010?style=flat-square" alt="Deepgram" />
  <img src="https://img.shields.io/badge/ElevenLabs-000000?style=flat-square&logo=elevenlabs&logoColor=white" alt="ElevenLabs" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/MCP-0f172a?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
</p>

### A year of commits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Akshayy67/Akshayy67/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Akshayy67/Akshayy67/output/snake.svg" />
  <img alt="The last year of contributions, eaten by a snake" src="https://raw.githubusercontent.com/Akshayy67/Akshayy67/output/snake.svg" />
</picture>

<h3 align="center">Open to Voice AI, AI agent, forward-deployed and backend roles</h3>

<p align="center">
  Remote, or relocation. If you are building voice agents, I'd like to hear about it.
  <br /><br />
  <a href="https://www.linkedin.com/in/akshayjuluri/"><img src="https://img.shields.io/badge/Message%20me%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYTIuMDYyIDIuMDYyIDAgMSAxIDAtNC4xMjUgMi4wNjIgMi4wNjIgMCAwIDEgMCA0LjEyNXpNNy4xMTkgMjAuNDUySDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B" alt="Message me on LinkedIn" /></a>
</p>

<p align="center"><sub>B.Tech CSE, SNIST (2022 to 2026, completed August 2026) · Winner, SNIST Summer Hackathon (100+ teams) · 600+ LeetCode problems, contest rating 1695</sub></p>
