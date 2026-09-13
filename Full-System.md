# Zoom Out: The Full System

*Video timestamps: 18:59 – 19:59*

Everything from the previous pages, on **one diagram**.

---

## The Complete AI Agent Architecture

```mermaid
flowchart TB
    %% ── User ──
    USER["👤 User Prompt"]

    %% ── Harness ──
    subgraph HARNESS["🪤 Agent Harness (the rider's control layer)"]
        direction TB

        subgraph MEM["🧠 Memory System"]
            direction LR
            PROC["📏 Procedural<br/>(skills, instructions)"]
            SEM["📚 Semantic<br/>(durable facts)"]
            EPI["🕰️ Episodic<br/>(event log)"]
        end

        SUM["🤖 Summariser Agent<br/>(cheaper LLM, async)"]
        RET["🔎 Retrieval<br/>RAG + SQL"]
        TOOLS["🔧 Tools<br/>(CRM, Stripe, Calendar, …)"]
        LOOP["🔄 Loop Engine<br/>Think → Act → Observe"]
        GUARD["🛑 End-Loop Guardrails"]

        WM["🧠 Working Memory / Context RAM"]
    end

    %% ── LLM ──
    LLM["🐴 LLM<br/>(the horse)"]

    %% ── LLM Ops ──
    subgraph OPS["⚙️ LLM Ops (the health-check loop)"]
        direction TB
        TRACE["🕵️ Tracing<br/>(Langfuse / LangSmith)"]
        EVAL["⚖️ Eval<br/>(LLM-as-judge + metrics)"]
        DIAG["🔍 Diagnosis"]
        GATE2{"🚦 Ship or Fix?"}
        SHIP["🚀 Ship new prompt / config"]
        FIX["🔧 Fix bug → re-run"]
    end

    %% ── Edges: User → Harness ──
    USER --> WM

    %% ── Memory feeds working memory ──
    PROC --> WM
    SEM --> WM
    EPI --> RET
    RET --> WM

    %% ── Summariser loop ──
    EPI -->|"every N events"| SUM
    SUM -->|"distilled facts"| SEM

    %% ── Working memory → LLM ──
    WM --> LLM

    %% ── LLM ↔ Tools / Loop ──
    LLM <--> LOOP
    LOOP <--> TOOLS
    LOOP --> GUARD
    GUARD -->|"stop signal"| LLM

    %% ── LLM → User ──
    LLM --> USER_REPLY["✅ Response to User"]

    %% ── Everything feeds LLM Ops ──
    WM --> TRACE
    TOOLS --> TRACE
    LLM --> TRACE
    TRACE --> EVAL --> DIAG --> GATE2
    GATE2 -->|"simple"| SHIP
    GATE2 -->|"deep bug"| FIX
    SHIP -->|"updated prompt / config"| HARNESS
    FIX -->|"patched code"| HARNESS

    %% ── Styling ──
    style HARNESS fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px
    style OPS fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style LLM fill:#dbeafe,stroke:#2563eb,stroke-width:2px
    style GUARD fill:#fee2e2,stroke:#dc2626
    style GATE2 fill:#fee2e2,stroke:#dc2626
    style USER fill:#e5e7eb,stroke:#374151
    style USER_REPLY fill:#d1fae5,stroke:#059669
```

---

## The Four Buzzwords, Mapped

```mermaid
flowchart LR
    subgraph B1["1 · Agent Harness"]
        direction TB
        b1a["Memory (3 types)"]
        b1b["Retrieval (RAG + SQL)"]
        b1c["Tools + Skills"]
        b1d["Working Memory"]
    end

    subgraph B2["2 · Loop Engineering"]
        direction TB
        b2a["Think → Act → Observe"]
        b2b["End-Loop Guardrails"]
        b2c["Permission / Approval Gates"]
    end

    subgraph B3["3 · LLM Ops"]
        direction TB
        b3a["Tracing (tree of events)"]
        b3b["Dashboards & Alerts"]
        b3c["Ship-or-Fix Gate"]
    end

    subgraph B4["4 · Eval"]
        direction TB
        b4a["LLM-as-a-Judge"]
        b4b["Deterministic Metrics<br/>(latency, tokens, success rate)"]
        b4c["Diagnosis Pipeline"]
    end

    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 -.->|"feedback loop"| B1

    style B1 fill:#f3e8ff,stroke:#7c3aed
    style B2 fill:#dbeafe,stroke:#2563eb
    style B3 fill:#fef3c7,stroke:#d97706
    style B4 fill:#d1fae5,stroke:#059669
```

> **Read the arrows left → right as a build order.**
> **Read the dashed arrow right → left as the feedback order** (eval findings flow back into the harness).

---

## The "Horse" Mental Model (Recap)

| Piece | Horse world | AI world |
|---|---|---|
| **The horse** | Powerful, fast, unpredictable | The LLM |
| **The saddle & bridle** | Physical harness | Prompts, memory, tool schemas |
| **The reins** | Control direction | Loop rules, guardrails |
| **The stable** | Where the horse rests, is fed, remembered | Databases, summariser agent |
| **The track / course** | The planned route for the race | The task / goal |
| **The jockey's strategy** | When to push, when to ease off | Loop engineering, stop conditions |
| **The vet + coach** | Health checks, training adjustments | LLM Ops, Eval, diagnosis |
| **The race result** | Did the horse finish? | Did the agent complete the task correctly? |

---

## One-Paragraph Summary

> An **agent run** takes a user prompt, assembles **working memory** from three persistent memory stores (**procedural, semantic, episodic**), and feeds it to an **LLM** wrapped in a **harness**. The harness gives the LLM **tools** it can call in a **loop** (think → act → observe), with **guardrails** that define when the loop ends. Every run is **traced** as a tree of events, **evaluated** by a judge (LLM or deterministic code), **diagnosed** if something breaks, and the fix is **shipped** back into the harness — or the bug is fixed and the cycle repeats. That feedback loop is **LLM Ops**, and the scoring layer inside it is **Eval**. Together, the four buzzwords describe a system that **self-evolves** over time.

---

## Suggested Next Steps

1. **Pick one small task** (e.g., "summarise my last 10 customer emails").
2. **Build the harness** around a single LLM call + one tool.
3. **Add one memory type** (start with procedural — a system prompt / skill file).
4. **Add a loop** with a hard stop after 3 tool calls.
5. **Add tracing** (Langfuse free tier is enough to start).
6. **Add one eval rule**: "Did the summary mention at least 3 of the 10 emails?"
7. **Iterate.** That is the whole LLM Ops cycle.

> You don't need all four buzzwords on day one. You need **one loop, one memory, one guardrail, one metric.** Then grow from there.

---

**Back to the start:** [[Home]]