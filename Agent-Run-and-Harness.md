# Agent Run & What a "Harness" Really Means

*Video timestamps: 0:41 – 5:06*

---

## 1. What Is an "Agent Run"?

An **agent run** is one complete cycle:

```
User Prompt  →  Working Memory  →  LLM  →  Response
```

**Example**

> You ask: *"Hey, when was Sam Altman fired from OpenAI?"*
> The model takes that question + the current chat history, feeds it into its **working memory** (also called **context RAM**), and produces a reply.

### Key property: it is **ephemeral**

- No long-term memory lives in a single run.
- Whatever chat history exists is *sent in fresh* every time.
- When the run ends, the "memory" is gone unless you persist it (see [[Memory-System]]).

### Diagram — a single agent run

```mermaid
flowchart LR
    U["👤 User Prompt<br/>('When was Sam Altman fired?')"] --> WM
    CH["💬 Current Chat History<br/>(e.g. 'Talk to me like Elon grilling Sam')"] --> WM
    SP["📋 System Prompt<br/>(role, rules, tone)"] --> WM

    WM["🧠 Working Memory<br/>(Context RAM)"] --> LLM["🐴 LLM<br/>(Q&A Agent)"]
    LLM --> R["✅ Response"]

    style WM fill:#fef3c7,stroke:#d97706
    style LLM fill:#dbeafe,stroke:#2563eb
```

> **One fact to remember:**
> A large language model is a *really powerful brain* that knows everything about humanity, science, and history — **but it does not know YOU, and it does not know how YOU want it to behave.** That gap is exactly what the harness fills.

---

## 2. The Horse Analogy — What "Harness" Means

> **Literal meaning of "harness":** the set of tools (saddle, bridle, reins) you put on a horse to control it while riding.

| Horse-world | AI-world |
|---|---|
| The horse is powerful, fast, and unpredictable | The LLM is powerful, fast, and probabilistic |
| Without a harness, the horse runs wherever it wants | Without a harness, the LLM samples randomly from a probability distribution |
| You need reins, a saddle, and a plan for the route | You need prompts, memory, tool schemas, and loop rules |
| In a war, an unharnessed horse is dangerous | In production, an unharnessed LLM is *expensive and unreliable* |

### Why do we need the harness?

The LLM is **predicting the next word** — every token is a probability draw. That means:

- There is **randomness** in every output.
- For a business task you do *not* want the agent to "freestyle."
- The harness is the **control layer** that channels that power into a specific, repeatable direction.

### What is *inside* the harness?

```mermaid
flowchart TD
    subgraph HARNESS["🪤 The Harness (control framework)"]
        direction TB
        PROMPT["System Prompt / Instructions"]
        MEM["Memory System<br/>(procedural, semantic, episodic)<br/>→ see [[Memory-System]]"]
        TOOLS["Tool Definitions<br/>(CRM, Stripe, Calendar, …)"]
        LOOP["Loop Rules & Guardrails<br/>→ see [[Loop-Engineering]]"]
        RET["Retrieval Logic<br/>→ see [[Retrieval]]"]
    end

    LLM["🐴 LLM (the horse)"]

    PROMPT --> LLM
    MEM --> LLM
    TOOLS --> LLM
    LOOP --> LLM
    RET --> LLM

    style HARNESS fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px
    style LLM fill:#dbeafe,stroke:#2563eb
```

> Popular harness / orchestration tools: **LangGraph, LangChain, Pydantic**, and many others.
> This wiki stays framework-agnostic — the *concepts* are the same regardless of which library you pick.

---

## 3. Quick Recap

1. An **agent run** = one input → working memory → LLM → output. Ephemeral by itself.
2. The **harness** is the framework of prompts, memories, tools, and rules that *controls* the LLM.
3. Think **horse + rider**: the LLM is the horse; the harness is everything the rider uses to direct it.

---

**Next:** How does the agent *remember* things between runs? → [[Memory-System]]
