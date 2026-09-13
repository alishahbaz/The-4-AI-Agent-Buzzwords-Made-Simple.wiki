# Retrieval: RAG vs SQL

*Video timestamps: 8:27 – 9:53*

The memory system stores a lot of data. The agent must **retrieve only what is relevant** for the current question — not the entire database.

---

## Two Retrieval Strategies

| Strategy | Used for | Analogy |
|---|---|---|
| **Semantic Search / RAG** | *Meaning*-based match across text | "Find me the 20 complaints about **product quality**" |
| **SQL Query** | *Structured / time-based* filter | "Show me the **last 10 conversations** with customer #4821 from the US" |

> **RAG** = **R**etrieval **A**ugmented **G**eneration.
> The agent retrieves relevant text chunks, injects them into the context, and *then* generates a response.

---

## Side-by-Side Example (E-commerce Agent)

### Question A — "What were the previous 10 conversations we had with this specific US customer?"

```mermaid
flowchart LR
    Q["User question"] --> SQL["🔍 SQL Query<br/>WHERE customer_id = 4821<br/>AND region = 'US'<br/>ORDER BY ts DESC<br/>LIMIT 10"]
    SQL --> DB[(Episodic DB)]
    DB --> WM["🧠 Working Memory"]
    WM --> LLM["🐴 LLM"]
    LLM --> R["✅ Response"]

    style SQL fill:#e0e7ff,stroke:#4f46e5
```

> Only **SQL** needed. The question is about *which rows* (structured), not *what the text means*.

### Question B — "What were my previous 20 conversations that had **customer complaints about product quality** and were **not successfully resolved**?"

```mermaid
flowchart LR
    Q["User question"] --> SQL["🔍 SQL (coarse filter)<br/>WHERE resolved = FALSE<br/>LIMIT recent"]
    SQL --> RAG["🔎 RAG / Semantic Search<br/>Match 'product quality complaint'<br/>against the text of each row"]
    RAG --> TOP["Top 20 relevant rows"]
    TOP --> WM["🧠 Working Memory"]
    WM --> LLM["🐴 LLM"]
    LLM --> R["✅ Response"]

    style SQL fill:#e0e7ff,stroke:#4f46e5
    style RAG fill:#d1fae5,stroke:#059669
```

> **SQL narrows the candidate set. RAG finds the *meaning* match inside that set.** You do NOT want to shove 2 000 raw messages into the context window just to find 20 relevant ones.

---

## Why This Matters for the Harness

The harness decides **which retrieval path to take** for each incoming question:

```mermaid
flowchart TD
    IN["Incoming question"] --> CLS{"Is the question<br/>structured / time-bound?"}
    CLS -- Yes --> SQL["SQL query only"]
    CLS -- No --> RAG["Semantic / RAG search"]
    CLS -- "Both" --> BOTH["SQL pre-filter<br/>→ RAG re-rank"]

    SQL --> CTX["Assemble context"]
    RAG --> CTX
    BOTH --> CTX
    CTX --> LLM["🐴 LLM"]

    style CLS fill:#fef3c7,stroke:#d97706
```

> 💡 **Cost tip:** Not every question needs retrieval.
> *"What year was OpenAI founded?"* → the model already knows. Skip the DB call, save the latency and tokens.

---

**Next:** The agent doesn't just *read* memory — it *acts*. → [[Loop-Engineering]]
