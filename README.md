# AI Career and Interview Coach

CV-aware career guidance grounded in labour-market evidence, plus interview practice with scored feedback.

![Original showcase banner](screenshots/00-banner.png)

## What it is

The coach brings together two apps. The career app uses labour-market sources to compare roles and skills and can use a CV for context. The interview app uses role settings or a CV to prepare questions, run a mock interview or score an answer.

## The problem

Candidates need to decide what to learn and how to prepare for the interview. Source citations make career guidance easier to check, and turn-by-turn practice lets a candidate work on the parts of an answer that need more detail.

## Key features

| Feature | What it does |
| --- | --- |
| Career guidance | Uses evidence from World Economic Forum Future of Jobs reports and ESCO data. It flags weak evidence and labels general guidance. |
| Career tools | Analyses skill gaps, compares roles and builds a learning plan. |
| Mock interviews | Supports turn-by-turn clarification and follow-up. Substantive answers receive a score, strengths, gaps and an example answer. |
| Tailored question sets | Uses the target role, seniority, interview round, focus, job description, interviewer persona and difficulty. |
| CV preparation | Accepts a PDF or DOCX in the interview app and produces practice questions or a prep pack based on the CV. |
| Voice, streaming and saved sessions | Lets candidates record or upload audio and edit the transcript before sending. Selected mock-interview replies stream, and text sessions can be saved and reopened. |

## Results / highlights

- **4 interview modes** cover mock interviews, tailored questions, CV prep and feedback.
- **3 career tools** cover skill-gap analysis, role comparison and learning plans.
- **Editable voice transcripts** let candidates check and edit the transcription before sending it.
- **Cited career answers** draw on WEF Future of Jobs reports and ESCO evidence.

## How it works

### Explore a role

1. **Ask.** Describe a target role or attach a CV for context.
2. **Route.** The career app picks retrieval or a career tool.
3. **Check the evidence.** Review the skill gaps or plan alongside the available sources.

### Practise an interview

1. **Set the context.** Choose the role and round, add a job description or upload a CV.
2. **Practise.** Generate questions, start a mock interview or submit a standalone answer.
3. **Review feedback.** Read the score, strengths, gaps and example answer.

## Architecture

```mermaid
flowchart LR
  candidate["Candidate<br/>Chat, voice or CV"]
  career["Career app<br/>Streamlit, FastAPI"]
  interview["Interview app<br/>Streamlit"]
  router["Intent router<br/>Retrieval or career tools"]
  guards{"Interview guards<br/>Input checks, rate limits"}
  evidence[("Career evidence<br/>WEF and ESCO in Qdrant")]
  coaching["Coaching services<br/>Turns, questions, feedback"]
  model["OpenAI<br/>Language and speech"]
  sessions[("Saved sessions<br/>Local text records")]

  candidate --> career
  candidate --> interview
  career -->|"routes intent"| router
  router -->|"retrieves"| evidence
  router --> model
  interview -->|"checks input"| guards
  guards --> coaching
  coaching -->|"generates"| model
  coaching -->|"saves text"| sessions
```

- **Career app.** The Streamlit and FastAPI app routes by intent before retrieval or tool use. Domain queries are rewritten and results are reranked. Citations are checked against retrieved Qdrant passages. CV context is included when relevant.
- **Interview app.** Streamlit checks input before coaching services handle turns, question sets and feedback. Rules distinguish substantive answers from clarifications, off-topic messages and control turns. Structured feedback is assembled before display.
- **Models and storage.** OpenAI handles language and speech for the two apps. Saved mock interviews use local text records. Each app accepts its own CV and voice input.

## Security and human control

- The career app applies input guards, moderation, output redaction and scoped rate limits.
- The interview app checks for prompt injection and attempts to expose secrets or configuration. It validates outputs and applies rate limits and optional moderation.
- Candidates can review and edit voice transcripts before sending. Saved mock interviews contain text only, audio is processed in memory, and a personal OpenAI key is held in Streamlit session state.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Shared | Python, Streamlit, OpenAI, Pydantic |
| Career guidance | FastAPI, Server-sent events, LangChain, Qdrant, PostgreSQL, Redis |
| Interview practice | Whisper, pypdf, python-docx, Local JSON sessions |

## Status / honest scope

Career guidance and interview practice run in separate Streamlit apps. When career evidence is weak, the app flags it and labels any general fallback. The interview app supports a capped demo mode and a bring-your-own-OpenAI-key mode.

## About

A personal project designed and built by [Sofien Fejji](https://sofienfejji.com).

## Source code available on request

Contact Sofien Fejji to request access.
