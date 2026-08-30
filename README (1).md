# Agentic RAG: Router–Retriever System

A two-agent orchestration built with **CrewAI** that answers questions by first
deciding *where* the answer should come from, then retrieving it from the right
source.

## Architecture

```
                 ┌──────────────┐
   User Question │ Router Agent │  →  decides: "PDF" | "WEB" | "DIRECT"
                 └──────┬───────┘
                        │
        ┌───────────────┼────────────────┐
        ▼                ▼                ▼
  PDFSearchTool   TavilySearchResults   (no tool)
        │                │                │
        └───────► Retriever Agent ◄───────┘
                        │
                        ▼
               Grounded final answer
```

## Agent roles

| Agent | Role | Tools | Output |
|---|---|---|---|
| **Router Agent** | Classifies the incoming question into one of three routes | None (reasoning only) | One word: `PDF`, `WEB`, or `DIRECT` |
| **Retriever Agent** | Retrieves evidence (if needed) and writes the grounded final answer | `PDFSearchTool` **or** `TavilySearchResults`, chosen dynamically based on the route | Final natural-language answer |

- **PDF route** — used for questions about the static domain document (a sample
  fictional company, "NimbusCloud Inc.", is bundled as `sample_domain.pdf`; swap
  in your own domain PDF for a real deployment).
- **WEB route** — used for questions needing fresh, real-world, or time-sensitive
  information, retrieved live via the Tavily search API.
- **DIRECT route** — used for general-knowledge questions that don't need
  retrieval at all, so the Retriever Agent answers straight from the LLM.

## Coordination flow

1. The user's question is passed to the **Router Agent** inside its own CrewAI
   `Crew` (Crew #1). It returns a single classification label.
2. Python code reads that label and dynamically constructs a **Retriever Agent**
   with the matching tool attached (or no tool, for `DIRECT`).
3. The Retriever Agent runs inside a second `Crew` (Crew #2), using its tool (if
   any) to gather evidence, then produces the final answer.
4. Every decision — the question, the router's output, the tool selected, and the
   final answer — is written to `trace_log.txt` (line-by-line) and
   `trace_log_summary.json` (structured), giving full reasoning traceability.

## Why two separate Crew runs instead of one?

CrewAI's standard `Agent` / `Task` / `Crew` classes execute tasks **sequentially
with fixed, pre-assigned tools** — there is no built-in conditional branching
inside a single Crew (that capability exists in newer CrewAI `Flow` objects with
an `@router` decorator, but is a separate, heavier API). To keep the system
simple, dependency-light, and easy to reason about, this project implements the
conditional branching in plain Python: run the Router Crew, inspect its output,
then build and run the Retriever Crew with the appropriate tool. This is a common
and well-understood workaround for conditional multi-agent behaviour in CrewAI.

## Challenges faced and trade-offs made

- **Latency/cost vs. clarity.** Two sequential LLM calls (router, then retriever)
  cost more and are slower than a single agent with native tool-choice/function
  calling. We accepted this because the two-agent design is far easier to debug,
  log, and explain — a worthwhile trade for a project focused on demonstrating
  orchestration, not minimizing latency.
- **Router reliability.** LLMs occasionally answer routing questions with extra
  text instead of a bare label. We handle this defensively: any output that
  isn't exactly `PDF`, `WEB`, or `DIRECT` falls back to `DIRECT` rather than
  crashing the pipeline.
- **No native conditional branching in CrewAI's base Crew API**, addressed as
  described above by orchestrating two Crews from plain Python instead of one
  Crew with built-in routing.
- **PDF retrieval quality depends on chunking/embedding defaults** inside
  `PDFSearchTool`. For a larger real-world PDF, tuning chunk size and retrieval
  `top_k` would likely be necessary; this wasn't required for the sample
  document included here.

## Files in this submission

| File | Purpose |
|---|---|
| `Agentic_RAG_Router_Retriever.ipynb` | Full working notebook: setup, agents, orchestration, demo, and trace inspection |
| `sample_domain.pdf` | Sample static domain document ("NimbusCloud Inc.") used to test the PDF retrieval route |
| `README.md` | This file |
| `trace_log.txt` / `trace_log_summary.json` | Generated automatically when the notebook is run — reasoning traces for grading |

## How to run

1. Open `Agentic_RAG_Router_Retriever.ipynb` in Jupyter or Google Colab.
2. Run the install cell.
3. When prompted, paste your **OpenAI API key** and **Tavily API key**
   (free tier available at tavily.com).
4. Run the remaining cells top to bottom. The demo section asks three
   questions designed to trigger all three routes, so you can see the router
   making different decisions in real time.
5. To test with your own domain document, replace `sample_domain.pdf` and
   update `PDF_PATH` in Step 4.
