```markdown
# GovernAI

**Project Governance & Compliance Assessment System | Hybrid RAG & LangSmith**

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![LangChain](https://img.shields.io/badge/LangChain-Framework-1C3C3C.svg)
![LangSmith](https://img.shields.io/badge/LangSmith-Observability_%26_Eval-orange.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688.svg)
![Status](https://img.shields.io/badge/Status-Active_Development-yellow.svg)

GovernAI analyses software project documentation against regulatory frameworks to flag compliance gaps, identify missing architectural controls, and generate deployment safeguards with clause-level citations.

---

## System Pipeline

```text
Project Docs ──▶ Extraction & Gap Analysis ──▶ Contextual Clarification ──▶ Multi-Query Rewriting
                                                                                     │
Clause-Cited Risk Report ◀── Grounded Synthesis ◀── Context Compression ◀── Hybrid Search + Rerank

```

## Core Architecture & Trade-offs

* **Hybrid Retrieval (Dense + BM25):** Combines semantic similarity with exact statutory keyword matching (e.g., *DPDP Section 8(7)*, *EU AI Act Article 9*)—accepting higher indexing overhead to prevent missed legal clauses.
* **Structure-Aware Chunking & Metadata Filtering:** Preserves clause hierarchies and filters by jurisdiction/framework before scoring to eliminate cross-regulation noise.
* **Cross-Encoder Reranking:** Re-scores top-$k$ candidates jointly to maximize Precision@K at the cost of controlled retrieval latency.
* **Context Compression:** Deduplicates overlapping provisions prior to synthesis to cut LLM input tokens and prevent context dilution.
* **Deterministic Pipeline:** Uses a linear-with-clarification workflow rather than autonomous agent loops for predictable execution, auditability, and bounded token spend.

## Observability & Evaluation (LangSmith)

* **End-to-End Tracing:** Profiles latency and retrieval bottlenecks across query rewriting, reranking, and generation.
* **Token & Cost Telemetry:** Tracks input/output token efficiency across context compression iterations.
* **Ablation Benchmarking:** Evaluates retrieval configurations (`Dense` vs. `Hybrid` vs. `Hybrid + Rerank + Compression`) against curated project-to-regulation datasets for recall and citation faithfulness.

## Knowledge Base & Stack

* **Frameworks Covered:**
* [EU Artificial Intelligence Act (Regulation (EU) 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng)
* [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework)
* [India Digital Personal Data Protection (DPDP) Act, 2023](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf)


* **Tech Stack:** Python · LangChain · Hybrid Search (Dense + BM25) · Cross-Encoder Reranking · LangSmith · FastAPI · Streamlit

## Disclaimer

*Decision-support tool for engineering teams; outputs do not constitute legal advice.*

