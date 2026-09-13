# Loop Engineering & End-Loop Guardrails

*Video timestamps: 10:00 – 14:01*

> *"A loop is part of the harness because it helps us control the technology to make sure it runs the way we want it to run."*

---

## 1. Why Loops Exist

A single LLM call is just Q → A. Real tasks need **multiple tool calls**:

> *"Find customers complaining about our product. Who hasn't been reimbursed yet? Schedule meetings with them."*

That is **not one question** — it is a **sequence of actions** the agent must figure out on its own.

---

## 2. The Agentic Loop

```mermaid
flowchart TD
    PROMPT["👤 User prompt<br/>(the big ask)"] --> THINK["🧠 LLM thinks:<br/>'What tools do I need?']
    THINK --> CALL1["🔧 Tool Call 1<br/>Read CRM (Salesforce / HubSpot)"]
    CALL1 --> OBS1["📋 Observe result:<br/>'30 complaints, 12 refunded, 8 not yet'"]
    OBS1 --> THINK2["🧠 LLM thinks again:<br/>'I need to follow up on the 8'"]
    THINK2 --> CALL2["🔧 Tool Call 2<br/>Schedule meetings (Calendar API)"]
    CALL2 --> OBS2["📋 Observe:<br/>'8 meetings booked'"]
    OBS2 --> GATE{"🛑 End-Loop Guardrail:<br/>Task complete?"}

    GATE -- "No — more to do" --> THINK2
    GATE -- "Yes" --> REPLY["✅ Final response to user"]

    style GATE fill:#fee2e2,stroke:#dc2626,stroke-width:2px
    style REPLY fill:#d1fae5,stroke:#059669
```

### The loop, in one sentence

> **Think → Call Tool → Observe → Think → Call Tool → … → Stop → Reply**

The loop keeps going until a **stop condition** is met.

---

## 3. End-Loop Guardrails (The Most Important Part)

If you give the LLM "full power" with no stop condition, it **can loop forever** or pick the wrong tools. The guardrail is the **architectural answer to "when is good enough?"**

### Types of guardrails

| Guardrail | Example |
|---|---|
| **Task-complete signal** | "All 8 meetings are booked → stop." |
| **User confirmation** | During planning, the agent asks: *"Should I refund the 8 people directly, or just list them for you to follow up?"* You pick one; that defines the end state. |
| **Max iteration cap** | "After 10 tool calls, stop and report what you've done so far." |
| **Permission / approval gate** | "Before calling the Stripe refund API, ask the human for approval." |
| **Timeout** | "If a single tool call takes > 30 s, abort that branch." |

---

## 4. Real-World Example: Claude Code Hooks

When you use **Claude Code** (or similar coding agents) it sometimes pops up asking for file-write permission. If you walk away for 30 min you lose 25 min to a stuck agent.

**Loop-engineering fix:**

```mermaid
flowchart LR
    CC["🤖 Claude Code<br/>(coding agent)"] --> WAIT["⏳ Agent stuck<br/>waiting for permission"]
    WAIT --> HOOK["🪝 Hook / Guardrail<br/>'If pending > 5 s,<br/>send laptop notification'"]
    HOOK --> NOTIF["🔔 Notification on laptop"]
    NOTIF --> DEV["👨‍💻 Developer returns<br/>approves in 10 s"]
    DEV --> CC

    style HOOK fill:#fef3c7,stroke:#d97706
    style NOTIF fill:#d1fae5,stroke:#059669
```

> The "hook" is a **loop guardrail**: it detects that the loop is *paused waiting on a human* and triggers an external signal so the loop doesn't silently waste time.

---

## 5. Key Takeaways

1. A loop = **iterative tool calling** with an observation step between calls.
2. The **most critical design question** is not *"which tools to call"* but *"when to stop."*
3. **Guardrails** are the answer: task-complete signals, human confirmations, caps, timeouts, permission gates.
4. Loops are a core part of the **harness**, not an afterthought.

---

**Next:** The harness is built. Now how do you know it's *working well*? → [[LLM-Ops-and-Eval]]
