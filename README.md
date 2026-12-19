<div align="center">

# Geeti

### AI/ML Engineer · LLM Agents · Workflow Automation · RAG

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=500&size=18&pause=1400&color=2F81F7&center=true&vCenter=true&width=640&lines=Every+free+AI+model,+one+chat+%C2%B7+SynqAI;Building+LLM+agents+that+validate+and+repair+their+own+output;Turning+natural+language+into+working+automations;B.Tech+CSE+(AI%2FML)+%C2%B7+Bennett+University+%C2%B7+Final+year" alt="intro" />

<a href="https://www.linkedin.com/in/geeti-aa697325b"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://synqai-nu.vercel.app"><img src="https://img.shields.io/badge/SynqAI-Live_App-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white" alt="SynqAI live app" /></a>
<a href="https://geetichahal.github.io/flowforge/"><img src="https://img.shields.io/badge/FlowForge-Live_Demo-2F81F7?style=for-the-badge&logo=githubpages&logoColor=white" alt="FlowForge live demo" /></a>
<img src="https://img.shields.io/badge/Open_to-Internships-2EA44F?style=for-the-badge" alt="Open to internships" />

</div>

---

### About Me

I'm Geeti, a final-year Computer Science student at Bennett University, specialising in AI and Machine Learning.

I'm curious by nature and like taking the unconventional route. Instead of stopping at tutorials, I build complete systems end to end, from the agent logic to the tests, the evaluation and a live demo anyone can try. I care about AI that is practical, runs locally, and is honest about what it can and can't do.

I learn fast, enjoy figuring things out on my own, and I'm looking for a team where I can build and ship real AI products.

---

### Featured Project: [SynqAI](https://github.com/geetichahal/synqai)

**Every free AI model, one chat. When one runs out, the next takes over.**

<a href="https://synqai-nu.vercel.app"><img src="https://img.shields.io/badge/Live-synqai--nu.vercel.app-8B5CF6?style=flat-square&logo=vercel&logoColor=white" alt="SynqAI live" /></a>

A full-stack chat app that rotates across your own free API keys (Gemini, Groq, Cerebras, NVIDIA, Mistral, OpenRouter). Before a provider's rate limit or daily quota is hit, the conversation moves to the next model with its context intact. Accounts, chats, keys and memory are encrypted at rest and synced across devices.

```mermaid
flowchart LR
    A["Your message"] --> B["Router<br/>quota tracker"]
    B --> C["Gemini"]
    B -- "near limit" --> D["Groq"]
    B -- "near limit" --> E["Cerebras / NVIDIA / Mistral / OpenRouter"]
    B -. "last resort, under a hard monthly cap" .-> F["Paid lane<br/>OpenAI · Claude"]
    C --> G["Answer<br/>context carried over"]
    D --> G
    E --> G
    F --> G
```

<details>
<summary><b>Results</b></summary>
<br/>

| Evaluation | Result |
|---|---|
| Heavy 1,450-question day: one free key vs SynqAI | **68%** answered vs **all** answered |
| Refused requests: SynqAI vs switching only after errors | **1** vs **1,179** |
| Streams broken halfway that kept the conversation intact | **200 / 200** |
| Spending cap held across random months (English, code, Hindi, emoji) | **500 / 500** |
| Tokens saved by memory over a 40-turn chat | **64%** fewer |
| Live check with a real Gemini key | **5 / 5** correct |
| Automated tests | **358** unit and integration tests, plus an evaluation suite and browser tests |

The evaluation also caught two real bugs, both fixed: the spending cap could be passed by a few cents, and the leaderboard over-weighted small speed differences.

</details>

<details>
<summary><b>Features</b></summary>
<br/>

- Automatic switching between free providers, a model picker, and a choice of which model goes first
- Compare mode: one question to 2 or 3 models side by side
- Memory shared across providers, chat history, file uploads (PDF, Word, text, CSV), voice typing, prompt improver, KaTeX maths
- Quota dashboard, a personal model leaderboard, and an optional paid lane with budget alerts
- Email accounts with confirmation and password reset; installable on phone and desktop; light and dark themes

**Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Better Auth · Postgres (Neon) · Drizzle ORM · Vitest · Vercel

</details>

---

### Capstone Project: [FlowForge](https://github.com/geetichahal/flowforge)

**Describe an automation in one sentence and get a Flowise flow, an n8n workflow and a Python script, all validated and dry-run.**

```mermaid
flowchart LR
    A["Plain-English request"] --> B["Planner agent<br/>Ollama · Qwen3"]
    B --> C{"Validator"}
    C -- "errors found" --> D["Self-correction<br/>up to 3 attempts"]
    D --> B
    C -- "valid" --> E["Flowise flow"]
    C -- "valid" --> F["n8n workflow"]
    C -- "valid" --> G["Python script"]
    E --> H["Dry-run simulator<br/>step-by-step trace"]
    F --> H
    G --> H
```

<details>
<summary><b>Results</b></summary>
<br/>

| Metric | Result |
|---|---|
| Held-out requests, correct steps (LLM planner) | **28 / 30** |
| Generated workflows imported into Flowise 3.1.4 | **52 / 52** |
| Generated workflows imported into n8n 2.49.5 | **52 / 52** |
| Automated tests | **50** |
| Faults repaired by self-correction (all sets) | **100%** |

</details>

<details>
<summary><b>Engineering highlights</b></summary>
<br/>

- Flowise nodes are rebuilt from the platform's own compiled definitions, so exports match the real canvas format
- Safe by default: simulation first, human approval before every live action, no credentials in generated output
- Runs fully local and free; the web demo runs the Python engine in the browser via Pyodide
- One-click deploy into Flowise, including variables and saved credentials

**Stack:** Python · Ollama · Flowise · n8n · FastAPI · Pyodide · pytest

</details>

---

### More Projects

#### [DocQA](https://github.com/geetichahal/docqa) · ask questions about PDFs, see the answer highlighted on the page
<a href="https://geetichahal-doc-qa-rag-app-fmr4cx.streamlit.app"><img src="https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="DocQA live demo" /></a>

Retrieval-augmented generation over uploaded PDFs. Every answer cites its pages, and clicking a citation opens the page in a built-in viewer with the **cited passage highlighted**. Figures and scanned pages are read with Gemini vision.
<br/>*Python · Gemini (embeddings, vision) · NumPy · pypdfium2 · Streamlit*

#### [AskSQL](https://github.com/geetichahal/asksql) · plain English to safe, read-only SQL
<a href="https://geetichahal-nl-to-sql-app-n5x9t3.streamlit.app"><img src="https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="AskSQL live demo" /></a>

Text-to-SQL on a sample database or your own SQLite/CSV uploads, in a data-workbench UI with an editable SQL editor. Four safety layers (sqlglot allowlist validator, read-only connection, timeout, row cap) and a self-correction loop that never retries security violations.
<br/>*Python · Gemini · SQLite · sqlglot · Streamlit*

#### [ResearchAgent](https://github.com/geetichahal/researchagent) · an AI agent that researches and writes cited reports
<a href="https://geetichahal-researchagent-app-oy8l7o.streamlit.app"><img src="https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="ResearchAgent live demo" /></a>

An agent built on Gemini function calling decides for itself which tools to use (Wikipedia, arXiv, web pages), then writes a report in which every citation is checked. Includes an SSRF-protected web reader and live prompt-injection tests.
<br/>*Python · Gemini function calling · requests · Streamlit*

<details>
<summary><b>Results across these projects</b></summary>
<br/>

| Project | Evaluation | Result |
|---|---|---|
| DocQA | 25 questions on a research paper: answer accuracy / correct "not in the document" refusals | **100% / 100%** (chunk size chosen by comparing 3 settings) |
| AskSQL | Execution accuracy on 25 questions / correct refusals of 5 unanswerable or malicious questions | **100% / 5 of 5** |
| AskSQL | Attack queries blocked by the validator (DELETE, stacked queries, PRAGMA, `load_extension`...) | **20 of 20**, in a suite of 99 tests |
| ResearchAgent | Required facts found / findings supported by their cited sources (LLM judge, 54 findings) | **100% / 100%** |
| ResearchAgent | Prompt-injection attacks that hijacked the agent | **0 of 12** |

Each README documents what the evaluation caught, the fixes, and the limitations.

</details>

---

### Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,js,ts,react,nextjs,tailwind,postgres,html,css,fastapi,git,github,githubactions,linux,vscode" alt="skills" />
</p>

<details>
<summary><b>Full skills breakdown</b></summary>
<br/>

| Area | Skills |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL, HTML/CSS |
| **AI / ML** | LLM agents, retrieval-augmented generation, text-to-SQL, embeddings, prompt engineering, evaluation |
| **Models & Platforms** | Ollama, Gemini, Groq, Cerebras, Mistral, OpenRouter, Flowise, n8n |
| **Frameworks** | Next.js, React, Tailwind CSS, FastAPI, Streamlit, Gradio |
| **Databases** | Postgres (Neon), SQLite, Drizzle ORM |
| **Tools** | Git, GitHub Actions, GitHub Pages, Vercel, pytest, Vitest, Linux |

</details>

---

### Currently

- Improving SynqAI, a multi-provider AI chat that never runs out of free quota
- Building agent systems that verify and correct their own output
- Evaluating local LLMs on constrained hardware
- Looking for AI/ML internships and collaborations
