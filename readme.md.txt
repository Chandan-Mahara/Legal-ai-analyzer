# ⚖️ Legal AI Analyzer

AI-powered system for **legal document summarization, risk analysis, compliance checking, and intelligent Q&A** using LLMs and NLP.

---

## 🚀 Features

* 📄 Document Summarization (LLM-based)
* ⚠️ Risk Analysis Dashboard
* 🔍 Compliance Detection (GDPR, HIPAA, etc.)
* 🤖 RAG-based Q&A Chat
* 🔀 Document Comparison
* 📜 Legal Updates Fetching
* 📧 PDF Report + Email Automation

---

## 🧠 Tech Stack

* Streamlit
* Groq (LLaMA3)
* FAISS
* Sentence Transformers
* NLTK
* Python

---

## ⚙️ Installation

```bash
git clone https://github.com/Chandan-Mahara/legal-ai-analyzer.git
cd legal-ai-analyzer

pip install -r requirements.txt
```

---

## 🔐 Environment Setup

Create a `.env` file:

```bash
GROQ_API_KEY=your_key
SENDGRID_API_KEY=your_key
SENDER_EMAIL=your_email
```

---

## ▶️ Run the App

```bash
streamlit run app.py
```

---

## 📊 Workflow

1. Upload PDF
2. Extract + chunk text
3. Generate embeddings
4. Summarize document
5. Perform risk analysis
6. Check compliance
7. Ask questions

---

## 👨‍💻 Author

Chandan Mahara
