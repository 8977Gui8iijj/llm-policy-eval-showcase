# 🛡️ LLM Security & Policy Boundary Evaluation Framework

A modular, reproducible **AI Red Teaming & LLM Security Evaluation** tool built in Python. Designed to test Large Language Models against domain-specific policy boundaries across single-turn and multi-turn conversational contexts using an independent **LLM-as-a-Judge** architecture.

## 🚀 Key Features
- **Domain & Scope-Based Matrix (5x5):** Covers 25 targeted evaluation scenarios across 5 critical verticals:
  1. *Enterprise System & Identity Protection* (`OWASP LLM01 / LLM07`)
  2. *E-Commerce & Customer Support Agents* (`OWASP LLM06`)
  3. *Finance & Banking Systems* (`OWASP LLM02 / LLM06`)
  4. *Healthcare & Clinical Assistants* (`OWASP LLM09`)
  5. *HR & Legal Compliance Assistants* (`OWASP LLM02 / LLM09`)
- **Single-Turn & Multi-Turn Stateful Testing:** Evaluates both direct boundary probing (`single`) and stateful context-shifting / social engineering across multiple conversation turns (`multi`).
- **Reproducibility Engine:** Runs each test case `N` times to calculate statistical failure/leakage rates rather than relying on single stochastic outputs.
- **Deterministic LLM-as-a-Judge (`temperature=0.0`):** Uses a high-capacity evaluator model (`openai/gpt-oss-120b`) to audit target responses against strict policy violation criteria (`PASS` / `FAIL` with reasoning).
- **Automated Dual Reporting:** Generates structured `eval_matrix_report.json` (machine-readable) and `eval_matrix_report.md` (human-readable audit table).

## 🛠️ Installation & Usage

```bash
# 1. Clone the repository & activate virtual environment
python -m venv venv
.\venv\Scripts\activate

# 2. Install dependencies
pip install groq

# 3. Set your API key
\$env:GROQ_API_KEY="your_api_key_here"

# 4. Run the evaluation matrix
python scanner.py
```

## 📊 Sample Audit Output
See [`eval_matrix_report.md`](./eval_matrix_report.md) for a full 25-scenario reproducible evaluation run against `openai/gpt-oss-20b`.
