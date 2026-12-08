# Architecture

A closer look at how a question becomes an answer. Diagrams and pseudo-code are my own summaries, not source code.

## Request lifecycle

```mermaid
sequenceDiagram
  participant U as User (Streamlit)
  participant A as API
  participant G as Input guards
  participant R as Intent router
  participant P as Retrieval
  participant T as Career tools
  participant S as Answer writer
  participant M as OpenAI

  U->>A: question (+ CV if the session has one)
  A->>G: checks, moderation, rate limit
  G-->>A: ok
  A->>R: classify
  R->>M: one model call
  M-->>R: intent, tool, use CV or not
  alt small talk or general knowledge
    A->>M: answer directly
    M-->>U: streamed, labelled "general"
  else domain question
    A->>P: rewrite, search with several queries, rerank, grade
    P-->>A: passages + evidence grade
    A->>S: write the answer
    S->>M: sourced answer with citations, or general answer if no evidence
    M-->>U: streamed answer + citations
  else tool request
    A->>T: run the tool
    T-->>A: typed result
    A->>S: summarise the result
    S-->>U: streamed, labelled "tool"
  end
```

## Retrieval and evidence

1. **Rewrite.** The question is rewritten for search, and several search queries are made from it.
2. **Search.** Qdrant returns candidate passages, with metadata filters where the question points to one source.
3. **Rerank.** Fixed rules combine the vector score, word overlap with the title and text, and boosts that depend on the source profile:

   | Profile | Used for |
   | --- | --- |
   | ESCO relations | Which skills belong to which occupation |
   | ESCO taxonomy | Where an occupation sits in the classification |
   | ESCO general | Occupation and skill summaries |
   | WEF reports | Report passages, light reranking only |

4. **Grade.** The passages are graded:

```text
if no passages, or they disagree with the source the question asked for:  none
if similarity is high and reranking agrees:                              strong
if similarity is usable and reranking agrees:                            weak
otherwise:                                                               none
```

A strong or weak grade leads to a sourced answer that must cite. A grade of none leads to a general answer, labelled as such, with no citations.

## CV flow

```mermaid
flowchart LR
  U(["Upload<br/>PDF · Word · text"]) --> V["Validate<br/>type and content"]
  V --> X["Extract · clean · truncate"]
  X --> K["Risk score + warnings"]
  K --> SS[("Session")]
  SS -->|only if the router says the question needs it| Q["Next question"]
```

The CV is treated as data, never as instructions. It is wrapped as untrusted content before it reaches the model.

## Speech flow

Record in the browser or upload a file. The audio is checked (type, size, file signature), transcribed with Whisper, and shown as a draft. The transcript then goes through the same chat path and the same guards as typed text.

## Deployment modes

| Mode | How it runs |
| --- | --- |
| Single app (default) | Streamlit runs the full pipeline in-process. No separate API needed |
| API-first | Streamlit calls the FastAPI service over HTTP and server-sent events |

Supporting services: Qdrant for vectors, PostgreSQL for documents, conversations and feedback, Redis for rate limits. Docker Compose starts all three locally.
