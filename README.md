# 🏥 Pharmacy Intelligence POC
### Multi-Agent RAG System built with LangGraph · LangChain · FAISS · OpenAI

A working proof-of-concept for AI-powered pharmacy Q&A at CVS Health scale.  
Built to demonstrate how LangGraph agent orchestration can power clinical decision support — with guardrails designed for a regulated healthcare environment.

---

## Why This Matters in Healthcare

Pharmacists and care teams spend significant time looking up drug information, checking recalls, and validating prior authorization requirements across disconnected systems. This POC demonstrates how a multi-agent RAG architecture can consolidate that into a single, auditable, confidence-checked interface — reducing lookup time and eliminating the risk of silently hallucinated clinical answers.

---

## Architecture

```
 User Question
      │
      ▼
 ┌─────────────┐
 │  AGENT 1    │  Router — classifies the question
 │  Router     │  (needs RAG retrieval? or trivial?)
 └──────┬──────┘
        │
   needs_rag = True
        │
        ▼
 ┌─────────────┐
 │  AGENT 2    │  Retriever — FAISS vector search
 │  Retriever  │  over pharmacy knowledge base
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │  AGENT 3    │  Synthesizer — generates answer
 │  Synthesizer│  using retrieved context + LLM
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │  AGENT 4    │  Confidence Check — validates answer
 │  Confidence │  is grounded in retrieved context.
 │  Check      │  LOW confidence → safe fallback response.
 └──────┬──────┘
        │
        ▼
   Final Answer (or Safe Fallback)
```

**The confidence check node is the key healthcare-specific addition.** In a regulated environment, a low-confidence clinical answer that silently reaches a pharmacist is worse than no answer at all. Agent 4 evaluates grounding before every response and overrides with a safe fallback when confidence is LOW.

---

## What the POC Covers

- Drug information Q&A (side effects, contraindications, dosing)
- FDA recall lookups and pharmacist action guidance
- Prior authorization policy retrieval (GLP-1s, opioids)
- Drug interaction alerts
- Large document summarization via Map-Reduce pattern
- Full LangSmith observability — every agent step is traced

---

## How to Run

1. Open the notebook in Google Colab
2. Add your API keys to Colab Secrets (🔑 icon in left sidebar):
   - `OPENAI_API_KEY`
   - `LANGCHAIN_API_KEY`
3. Run cells top to bottom (skip the standalone `workflow.compile()` recompile cell)
4. Try your own pharmacy questions in the `ask()` function

---

## Sample Questions to Try

```python
ask("What are the side effects of Metformin and when should it be avoided?")
ask("Is there an active recall on Atorvastatin? What should pharmacists do?")
ask("What are the prior authorization requirements for semaglutide?")
ask("What is the drug interaction risk between Warfarin and Amoxicillin?")
```

---

## 🔍 Live Agent Trace

View a full LangSmith trace of the 4-agent pipeline in action:  
👉 [View Trace on LangSmith]([your-trace-url-here](https://smith.langchain.com/public/7ac69157-d33c-4d1c-898c-96c3e9d9c2a5/r))

Trace shows: Router classification → FAISS retrieval → answer synthesis → confidence check, with token counts and latency at each step.

---

## What This Scales To in Production

| Current POC | Production at CVS Health |
|---|---|
| In-memory FAISS | Pinecone / Weaviate on formulary + EHR data |
| 6 sample documents | Millions of drug records, PA policies, FDA feeds |
| GPT-4o-mini | Fine-tuned clinical model or Claude |
| 4 agents | Specialized agents: PA · Recall · Interaction · Compliance |
| Synchronous | Async parallel retrieval across multiple sources |
| No auth | HIPAA-compliant, PHI-safe, audit-logged |

**The LangGraph orchestration pattern is the same — just more nodes, richer state, and production data stores.**

---

## Tech Stack

- [LangGraph](https://github.com/langchain-ai/langgraph) — agent orchestration and state management
- [LangChain](https://github.com/langchain-ai/langchain) — LLM abstraction and tooling
- [FAISS](https://github.com/facebookresearch/faiss) — vector similarity search
- [OpenAI GPT-4o-mini](https://platform.openai.com/docs/models) — language model
- [LangSmith](https://smith.langchain.com) — tracing and observability
