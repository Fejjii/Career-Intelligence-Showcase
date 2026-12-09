<p align="center"><img src="screenshots/00-banner.png" alt="AI Career Intelligence Assistant: Career advice you can check." width="100%"></p>

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
<img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white">
<img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white">
<img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-chat%20%7C%20embeddings%20%7C%20moderation%20%7C%20Whisper-412991">
<img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-vector%20search-DC244C">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

<p align="center"><b>A career assistant that reads your CV and answers from labour-market data, with sources.</b></p>

> [!NOTE]
> This is the **showcase** of the AI Career Intelligence Assistant: what it does and how it is built. For a code walkthrough in an interview or technical review, reach out on LinkedIn.

---

## What it is

Career advice from a general chatbot sounds confident and is hard to check. I built an assistant that looks for evidence first. It answers from the European ESCO skills and occupations data and four World Economic Forum Future of Jobs reports, cites what it used, and brings in your CV only when the question needs it.

When it has no evidence, it still answers, but the answer is labelled as a general answer and carries no citations. I built it in April 2026. This page is about how it is engineered.

| | What to look at |
| --- | --- |
| 🧭 **Intent first** | A classifier decides what a question needs before anything is searched. Five intents, three career tools |
| 📚 **Grounded answers** | Query rewriting, multi-query search, rule-based reranking and an evidence grade. An answer only counts as sourced when the evidence passes both a similarity and a reranking threshold |
| 🛡️ **Security** | Input guards, encoded-attack detection, moderation, untrusted-data wrapping for retrieved text and CVs, output redaction and rate limits |
| 🧪 **Tests and evals** | 308 test functions in 48 files, a golden question set and offline RAGAS scripts |

## Architecture

```mermaid
flowchart LR
  U(["User<br/>chat · voice · CV"]) --> UI["Chat app<br/>Streamlit"]
  UI --> API["API<br/>FastAPI · streaming"]
  API --> G["Input guards<br/>checks · moderation · rate limits"]
  G --> R{"Intent router<br/>model call"}
  R -->|small talk · general| S["Answer writer"]
  R -->|domain question| RAG["Retrieval<br/>rewrite · multi-query · rerank"]
  R -->|tool request| T["Career tools<br/>skill gap · role compare · learning plan"]
  R -->|date and time| D["Plain code"]
  RAG --> V[("Qdrant<br/>ESCO + WEF reports")]
  RAG --> E{"Evidence grade<br/>strong · weak · none"}
  E --> S
  T --> S
  S --> O["Output checks<br/>redaction"]
  O -->|streams| UI
  S -.-> LLM["OpenAI"]
  R -.-> LLM
```

- **Intent first.** One model call classifies the question as small talk, general knowledge, a domain question, a tool request or a date and time question. Conversational intents skip retrieval and answer fast. The date and time intent is handled by plain code.
- **Evidence is graded, not assumed.** Retrieved passages are graded strong, weak or none. An answer is only shown as sourced when the evidence clears both a similarity and a reranking threshold. Otherwise it becomes a labelled general answer with no citations.
- **Reranking knows the source.** Reranking uses fixed rules, not a model, with a profile per source type: ESCO relations, ESCO taxonomy, general ESCO records and WEF report passages.
- **The CV is opt-in per question.** A CV is validated, cleaned and risk-scored on upload, then kept in the session. The router decides, question by question, whether it is sent.
- **One deployment.** By default the Streamlit app runs the whole pipeline in-process, so it can be deployed as a single app. The FastAPI service is there for an API-first setup.

More detail: [docs/architecture.md](docs/architecture.md)

## Tech stack

| Layer | Technology |
| --- | --- |
| App | Streamlit (chat, microphone, CV upload, sources panel), FastAPI, server-sent events |
| AI | LangChain, OpenAI chat and embeddings, OpenAI moderation, Whisper for speech-to-text |
| Data | Qdrant (vectors), PostgreSQL (documents, conversations, feedback), Redis (rate limits) |
| Tooling | Python 3.11 and 3.12, uv, Pydantic, Ruff, pytest, RAGAS, Docker Compose |

## AI layer

**Three answer modes, always labelled.** Each reply is one of: a sourced answer, a tool answer or a general fallback. The app shows which one in a status label next to the answer, and a sources panel lists the cited ESCO records or report passages.

- **Sourced answers** must cite. If the model returns missing or invalid citations, the answer is generated again.
- **Tool answers** summarise the tool output and do not invent citations.
- **General answers** carry a note that they are not grounded in the sources.

**Career tools.** Three typed tools the router can pick: skill-gap analysis between your skills and a target role, a side-by-side role comparison, and a time-boxed learning plan.

**Streaming.** Retrieval and tool calls finish first. Only the final answer is streamed, with status events while the search runs.

**Voice.** You can record a question in the browser or upload an audio file. The transcript appears as an editable draft and then goes through the normal chat path, with the same guards.

**Bring your own key.** A visitor can use their own OpenAI key. It is checked first, used only for that request and never stored on the server.

**Retries.** Model and embedding calls go through one client factory with retry and backoff on rate limits and server errors.

The idea in pseudo-code:

```text
intent = classify(question)
if intent is small_talk or general:   answer directly, label "general"
if intent is date_time:                answer from code
if intent is tool_request:             run tool, answer from its output, label "tool"
if intent is domain_question:
    passages = rerank(search(rewrite(question)))
    if grade(passages) is none:        answer generally, no citations, label "general"
    else:                              answer with citations, label "sourced"
```

## Security

| Stage | What runs |
| --- | --- |
| Input | Pattern checks for prompt override and prompt probing, encoded-attack checks (base64, hidden and direction-control characters), OpenAI moderation |
| Context | Retrieved text and CV content are wrapped as untrusted data with randomised boundaries and cleaned before the model sees them |
| Uploads | CVs: PDF, Word or text only, validated before parsing. Audio: type, size and file signature checks |
| Output | Boundary markers stripped, secret-like values redacted, citations limited to public web links, never local file paths |
| Abuse | Redis rate limits per IP and per session, with separate scopes for chat, speech, key checks, feedback and ingestion. Outside development, a Redis outage fails closed |
| Models | Model overrides are accepted only from an allowlist |

## Tests and evaluation

- **308 test functions in 48 files**, covering routing, retrieval and citations, security and injection cases, the API, the Streamlit client and the tools. This is a static count of the test functions in the repository, not a pass rate.
- A CI workflow is defined (Ruff and pytest on Python 3.11 and 3.12), but it has no recorded runs, so I do not claim a CI result here.
- **Golden question set** for regressions in routing and grounding: each case states the expected behaviour, such as citing a source or calling a specific tool.
- **RAGAS scripts** score grounding and answer quality offline (faithfulness, relevancy, context precision and recall).

## Data sources

- **ESCO**, the European Commission's classification of skills, competences and occupations: occupations, skills, their relations and ISCO groups, turned into structured documents for retrieval.
- **World Economic Forum, Future of Jobs reports** from 2018, 2020, 2023 and 2025, for labour-market trends.

This showcase contains none of that data. All rights stay with their owners.

## Product tour

## Limits and what's next

- There is no public demo right now.
- The router relies on a single model call, so an ambiguous question can still be misclassified.
- There is no user login. Sessions live in the browser.
- Scanned, image-only PDFs cannot be read as CVs.
- ESCO coverage is still partial for some occupation and skill relations, and sparse topics can leave retrieval short of evidence.
- Next: routing beyond a single classification pass, a stricter evidence check before an answer is written, and more trusted sources.

---

<sub>© 2026 Sofien Fejji. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
