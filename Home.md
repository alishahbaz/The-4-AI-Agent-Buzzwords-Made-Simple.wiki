# 🤖 The 4 AI Agent Buzzwords — Made Simple

> **Agent Harness · Loop Engineering · LLM Ops · Eval**
>
> These words went viral *not* because they are complicated — they are simple building blocks that, stacked together, turn a raw LLM into a reliable intelligent system.

---

## The One-Sentence Version

| Buzzword | Plain-English Meaning |
|---|---|
| **Agent Harness** | The "saddle & reins" that stop the LLM (a powerful horse) from running wild. |
| **Loop Engineering** | The design of *when the agent should stop* after calling tools repeatedly. |
| **LLM Ops** | The operations loop: trace → evaluate → diagnose → fix → re-deploy. |
| **Eval** | The scoring system (often "LLM-as-a-judge") that tells you *did this run actually work?* |

---

## How to Read This Wiki

Follow the pages in order, or jump to the section you need.

```
[[Agent-Run-and-Harness]]   →  What is an agent run?  What is a harness?
        ↓
[[Memory-System]]           →  Procedural · Semantic · Episodic  +  storage
        ↓
[[Retrieval]]               →  RAG vs SQL  —  how the agent *finds* the right memory
        ↓
[[Loop-Engineering]]        →  Tool calling, the agentic loop, end-loop guardrails
        ↓
[[LLM-Ops-and-Eval]]        →  Tracing · LLM-as-judge · diagnosis · ship-or-fix gate
        ↓
[[Full-System]]             →  The zoomed-out picture  (everything on one page)
```

> 💡 **No technical background needed.** Every concept is explained with a real-world analogy first, then a diagram.

---

## Who This Is For

- **Non-technical founders** who need to prompt their way through building an agent system.
- **Engineers** who want a mental model before diving into LangGraph / LangChain / Pydantic.
- **Anyone** who has seen the buzzwords and thought *"okay but what does that actually mean?"*

---

*Content adapted from a video walkthrough by Sean. Timestamps in the original are preserved in section headers for reference.*