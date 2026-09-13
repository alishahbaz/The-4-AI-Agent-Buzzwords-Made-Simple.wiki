# LLM Ops & Eval: The Feedback Loop

*Video timestamps: 14:18 – 19:59*

> *"The biggest problem with a harnessed system is that we don't know how well it's performing."*

**LLM Ops** (Large Language Model Operations) is the continuous loop that **traces, evaluates, diagnoses, and fixes** every agent run.

---

## 1. The LLM Ops Cycle at a Glance

```mermaid
flowchart LR
    RUN["🤖 Agent Run<br/>(harness in action)"] --> TRACE["🕵️ Trace<br/>(log every event)"]
    TRACE --> EVAL["⚖️ Evaluate<br/>(LLM-as-judge + metrics)"]
    EVAL --> DIAG["🔍 Diagnose<br/>(what broke & why)"]
    DIAG --> GATE{"🚦 Gate:<br/>Simple fix<br/>or deep bug?"}
    GATE -- "Simple" --> SHIP["🚀 Ship<br/>new prompt / config"]
    GATE -- "Deep bug" --> FIX["🔧 Fix code / infra<br/>→ re-run"]
    SHIP --> RUN
    FIX --> RUN

    style GATE fill:#fee2e2,stroke:#dc2626,stroke-width:2px
    style RUN fill:#dbeafe,stroke:#2563eb
```

---

## 2. Step 1 — Tracing Every Run 🕵️

> *"Every agent run we should trace like a **tree of events** that happened."*

### What to trace

| Event | Why it matters |
|---|---|
| User's exact prompt | Reproduce the input |
| Memories retrieved (which rows, which vectors) | Did RAG pull the right context? |
| Tool calls (name, args, return, duration) | Which tool is slow / broken? |
| Token counts (input, output, per call) | Cost tracking |
| Latency (total, per step) | SLA / UX monitoring |
| Final response | Compare against expected output |

### Popular tracing tools

- **Langfuse**
- **LangSmith**
- OpenTelemetry-based custom pipelines

```mermaid
flowchart TD
    subgraph "One Agent Run (trace tree)"
        direction TB
        R0["🌳 Root: Agent Run"]
        R1["👤 Prompt received"]
        R2["🔎 Retrieval: 3 semantic chunks + 10 SQL rows"]
        R3["🔧 Tool Call 1: CRM.read()  →  200 ms"]
        R4["🔧 Tool Call 2: Calendar.book()  →  1 200 ms ⚠️"]
        R5["📝 Response generated (1 400 tokens)"]
        R0 --> R1 --> R2 --> R3 --> R4 --> R5
    end
```

> **Tracing is data collection.** It feeds the two questions below.

---

## 3. Step 2 — Evaluation (Eval) ⚖️

> *"Was it a **good** system run? Was it **healthy**?"*

### Two dimensions

| Dimension | Question | How to measure |
|---|---|---|
| **Goodness** (quality) | Did the agent *do the right thing*? | **LLM-as-a-judge**: a second LLM scores the response. *"The task was scheduling a meeting — was the meeting actually created in the calendar?"* |
| **Health** (operational) | Did the system *run correctly*? | Deterministic code: latency < 2 s? Token count within budget? Tool returned 200? No exceptions? |

### LLM-as-a-Judge in practice

```mermaid
flowchart LR
    RUN["Agent Run Output<br/>(prompt, context, tool calls, response)"] --> JUDGE["🤖 Judge LLM<br/>System prompt:<br/>'Score 1-5 on task completion,<br/>accuracy, tone. Be strict.'"]
    JUDGE --> SCORE["Score + Explanation<br/>(JSON)"]

    METRICS["Deterministic Checks<br/>• Latency<br/>• Token count<br/>• Tool success rate"] --> DASH["📊 Dashboard"]
    SCORE --> DASH

    style JUDGE fill:#fef3c7,stroke:#d97706
    style DASH fill:#d1fae5,stroke:#059669
```

> You can write the checks in **plain code** (if/else thresholds) **or** delegate to an **AI judge** (for nuance like "was the tone appropriate?"). Both are part of the same eval pipeline.

---

## 4. Step 3 — Diagnosis 🔍

> *"Where and **why** was something broken?"*

| Symptom | Possible cause | Action |
|---|---|---|
| Meeting was never created | Tool call to Calendar API failed / wrong API key | Fix infra or tool schema |
| Latency = 20 s (SLA = 2 s) | Working memory too large → retrieval over-fetching | Tighten RAG filters; add a "skip retrieval for simple questions" rule |
| Hallucinated refund amount | Semantic memory stale / missing | Trigger summariser; update semantic DB |
| Agent looped 15× on the same tool | Missing end-loop guardrail | Add max-iteration cap |

```mermaid
flowchart TD
    ALARM["🚨 Eval flagged an issue"] --> INVEST["🔍 Investigate trace<br/>(Langfuse / LangSmith)"]
    INVEST --> CODE_AGENT["🤖 Feed trace into a coding agent<br/>(e.g. Claude Code) for deep-dive"]
    CODE_AGENT --> ROOT["📌 Root cause identified"]

    style CODE_AGENT fill:#dbeafe,stroke:#2563eb
```

> You can literally **paste the trace into a coding agent** and say *"here is the run log, figure out why the meeting wasn't scheduled."*

---

## 5. Step 4 — The Gate: Ship or Fix 🚦

```mermaid
flowchart TD
    EVAL["⚖️ Eval result"] --> DEC{"Passed<br/>thresholds?"}

    DEC -- "Yes — minor tweak" --> SHIP["🚀 Ship new version<br/>• Updated system prompt<br/>• New model config<br/>• Adjusted RAG params"]
    SHIP --> PRODUCE["Agent Run System"]

    DEC -- "No — deep break" --> FIX["🔧 Fix the bug<br/>• Patch code / infra<br/>• Re-run the agent<br/>• Re-trace events<br/>• Re-evaluate"]
    FIX --> PRODUCE

    PRODUCE --> EVAL

    style SHIP fill:#d1fae5,stroke:#059669
    style FIX fill:#fee2e2,stroke:#dc2626
    style PRODUCE fill:#dbeafe,stroke:#2563eb
```

> **"Simple fix"** = new prompt, model param, retrieval threshold.
> **"Deep bug"** = broken tool, infra failure, logic error → fix code → **re-run → re-trace → re-evaluate** (full loop).

---

## 6. What LLM Ops Feeds Back Into the Harness

| Harness component | LLM Ops updates it with |
|---|---|
| System prompt | Revised instructions after eval feedback |
| Model selection / config | Cheaper / faster model for summariser; stronger model for main agent |
| Retrieval parameters | RAG top-k, SQL filters, embedding model |
| Loop guardrails | New stop conditions discovered from failed runs |
| Memory schema | New fields the summariser should extract |

> The result: a system that **self-evolves** over time.

---

**Next:** See all four buzzwords on one page → [[Full-System]]
