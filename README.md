<div align="center">

# 🎯 OKR Sanity

### Anti-Pattern Detector for OKRs

**Paste your team's OKRs and get flagged for the five most common failures.**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.31+-red.svg)](https://streamlit.io)
[![LLM](https://img.shields.io/badge/LLM-Powered-purple.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🧠 Why I Built This

> **Paste your team's OKRs and get flagged for the five most common failures.**

Every quarter, teams write OKRs that sound ambitious but mean nothing. "Improve customer experience" with a key result of "Launch 3 features" — that's an output, not an outcome.

OKR Sanity catches the five most common failures:
- **Vanity metrics** disguised as key results
- **Outputs** masquerading as outcomes
- **Unmeasurable** key results with no baseline
- **O-KR misalignment** where key results don't ladder to the objective
- **Aspirational vagueness** that sounds inspiring but means nothing

Opinionated by design. It will not validate a bad OKR just because you asked nicely.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎯 **5 Anti-Pattern Detectors** | Vanity metrics, output-as-outcome, unmeasurable, misalignment, vagueness |
| 📊 **Severity Scoring** | Each OKR gets a health score with specific failure annotations |
| ✏️ **Rewrite Suggestions** | Not just criticism — actionable rewrites for each flagged item |
| 📋 **Batch Analysis** | Paste an entire team's OKR set and get a holistic assessment |
| 🎮 **Demo Mode** | Works without API keys — realistic analysis responses |
| 🔌 **Multi-LLM Backend** | OpenAI, Gemini, Ollama support |

---

## 🚀 Quick Start

```bash
git clone https://github.com/tekigowtham2204/okr-sanity.git
cd okr-sanity
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## 🎮 How It Works

1. **Paste your OKRs (objectives + key results)**
2. **The analyzer scans each O-KR pair against 5 anti-pattern rules**
3. **Get a severity-scored report with specific failures highlighted**
4. **Review suggested rewrites for each flagged item**
5. **Export your cleaned OKRs**

---

## 📁 Project Structure

```
okr-sanity/
├── app.py                          # Streamlit entry point
├── src/
│   ├── core/
│   │   ├── analyzer.py            # OKR anti-pattern detection engine
│   │   └── patterns.py            # 5 failure pattern definitions with examples
│   └── llm/
│       └── base.py                 # LLM abstraction layer
├── requirements.txt
├── .env.example
├── .gitignore
└── LICENSE
```

---

## 🛠️ Stack

LLM Classification · Prompt Engineering · Python · Streamlit

---

## 👤 Author

**Gowtham Bhaskar Teki**
- GitHub: [@tekigowtham2204](https://github.com/tekigowtham2204)
- LinkedIn: [gowthambhaskar](https://linkedin.com/in/gowthambhaskar)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
