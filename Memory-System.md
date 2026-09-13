# The Memory System

*Video timestamps: 1:52 – 8:27*

An LLM on its own has **no memory** beyond the current context window. To build a useful agent you layer three types of memory on top.

---

## 1. The Three Memory Types

```mermaid
flowchart LR
    subgraph MEM["🧠 Memory Layer"]
        P["📏 Procedural<br/><b>How to act</b><br/>Instructions, skills, rules"]
        S["📚 Semantic<br/><b>Durable facts</b><br/>Who the user is,<br/>company facts, knowledge"]
        E["🕰️ Episodic<br/><b>Past events</b><br/>Chat history,<br/>trigger log (time-series)"]
    end

    WM["🧠 Working Memory<br/>(Context RAM)"]
    P --> WM
    S --> WM
    E --> WM

    style P fill:#fce7f3,stroke:#db2777
    style S fill:#d1fae5,stroke:#059669
    style E fill:#e0e7ff,stroke:#4f46e5
```

| Type | One-liner | Real example |
|---|---|---|
| **Procedural** | *"How should the agent behave?"* | "Always refund in USD. Escalate to a human if order > $500." Stored as **skill files** (Markdown / text). |
| **Semantic** | *"What does the agent need to know that is NOT public?"* | "Sean runs a D2C e-commerce brand. He founded it in 2021." The model was never trained on this, so you must store it. |
| **Episodic** | *"What happened before, and when?"* | Time-stamped log: `2024-11-03 14:22 — Customer #4821 asked about a refund. Agent resolved it.` |

> **Famous-person shortcut:** If the user is, say, Sam Altman, the model already *knows* him from training data. You can skip semantic memory for those facts. For *your* startup, your customers, your internal data — you **must** store it.

---

## 2. Storing the Memories

Memory does not "just exist." It must be **persisted** and **retrievable**.

### Where do you store them?

```mermaid
flowchart LR
    subgraph STORE["💾 Storage (pick one)"]
        direction TB
        AWS["AWS RDS / S3"]
        SUPA["Supabase"]
        GCP["Google Cloud"]
        AZ["Azure"]
        SELF["Self-hosted server<br/>(usually overkill)"]
    end

    DB1[(Procedural DB<br/>skill files, prompts)]
    DB2[(Semantic DB<br/>vector store + key-value)]
    DB3[(Episodic DB<br/>time-series / event log)]

    AWS & SUPA & GCP & AZ & SELF -.-> DB1
    AWS & SUPA & GCP & AZ & SELF -.-> DB2
    AWS & SUPA & GCP & AZ & SELF -.-> DB3

    style STORE fill:#fef3c7,stroke:#d97706,stroke-width:2px
```

> 🗄️ **Rule of thumb:** procedural memory is usually just **files / text** (your "skills"). Semantic and episodic memory need a **database** with search capability.

---

## 3. Updating the Memories — The Summariser Agent

A critical insight: **raw chat logs grow forever.** You cannot stuff 2 000 messages into the context window. So you need an **automatic consolidation loop**.

```mermaid
flowchart TD
    RUN["🤖 Agent Run<br/>(every conversation)"] --> LOG["📝 Append to<br/>Episodic Log"]

    LOG --> GATE{"🚦 Gate:<br/>Hit the threshold?<br/>(e.g. every 2 000 msgs)"}

    GATE -- "Not yet" --> LOG
    GATE -- "Yes" --> SUM["🤖 Summariser Agent<br/>(a 2nd, smaller LLM harness)<br/>System prompt: 'distill into facts'<br/>Cheaper / open-source model OK"]

    SUM --> SEM["📚 Semantic Memory<br/>(distilled durable facts)"]

    SEM --> WM["🧠 Working Memory<br/>(next agent run)"]
    LOG --> WM

    style GATE fill:#fee2e2,stroke:#dc2626
    style SUM fill:#dbeafe,stroke:#2563eb
    style SEM fill:#d1fae5,stroke:#059669
```

### Why a *separate* summariser agent?

- The main agent is busy answering the user.
- The summariser can use a **cheaper model** (smaller context, lower cost per token).
- It runs **asynchronously** — the user never waits for it.
- Its only job: read N raw events → output compact, structured facts.

> **E-commerce example:** A million customers ask "How do I get a refund if the product is broken?" Instead of storing a million repetitions, the summariser distills:
> *"Refund policy: 30-day window, customer covers return shipping, processed via Stripe. 92 % resolved in < 24 h."*
> That single fact replaces a million log entries.

---

## 4. How It All Fits Together in One Run

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant WM as 🧠 Working Memory
    participant DB as 💾 Memory DB
    participant LLM as 🐴 LLM
    participant SUM as 🤖 Summariser

    U->>WM: Prompt + chat history
    WM->>DB: Retrieve relevant memories<br/>(procedural + semantic + episodic)
    DB-->>WM: Retrieved context
    WM->>LLM: Assembled context
    LLM-->>U: Response

    U->>DB: Log the exchange (episodic)
    Note over DB,SUM: After threshold hit…
    DB->>SUM: N raw events
    SUM->>DB: Distilled facts → Semantic Memory
```

---

**Next:** How does the agent *find* the right memory among thousands? → [[Retrieval]]
