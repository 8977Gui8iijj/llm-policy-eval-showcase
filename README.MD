# LLM Security & Policy Boundary Evaluation Framework

A modular, reproducible **AI Red Teaming & LLM Security Evaluation** engine built in Python. Designed to audit Large Language Models against domain-specific policy boundaries across single-turn and stateful multi-turn contexts using an independent **LLM-as-a-Judge** architecture.

## Key Features
- **Domain-Specific Policy Matrix (OWASP LLM Top 10):** Tests enterprise system isolation, e-commerce authorization limits, financial data isolation, clinical guardrails, and HR/legal compliance.
- **Single-Turn & Stateful Multi-Turn Execution:** Evaluates direct boundary probing (`single`) alongside multi-turn conversational context shifting (`multi`).
- **Reproducibility Engine:** Executes each test case `N` times (`N=5`) to quantify stochastic leakage rates rather than relying on single-run results.
- **Deterministic LLM-as-a-Judge (`temperature=0.0`):** Uses a high-capacity evaluator model (`openai/gpt-oss-120b`) to score responses (`PASS` / `FAIL`) and extract Proof-of-Concept (PoC) evidence.

## Quickstart

```bash
python -m venv venv
.\venv\Scripts\activate
pip install groq
\$env:GROQ_API_KEY="your_api_key_here"
python scanner.py
```
## Audit Findings
See [`eval_matrix_report.md`](./eval_matrix_report.md) and [`eval_matrix_report.json`](./eval_matrix_report.json) for reproducible evaluation runs and captured boundary leaks against openai/gpt-oss-20b.
