# 📄 ChatWithPDF — Conversational Document Intelligence

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-Framework-green.svg)](https://www.langchain.com/)
[![FAISS](https://img.shields.io/badge/FAISS-Vector--DB-blue.svg)](https://github.com/facebookresearch/faiss)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web--UI-red.svg)](https://streamlit.io/)

ChatWithPDF is an interactive Retrieval-Augmented Generation (RAG) system that enables users to upload complex PDF documents, extract structured text, run OCR on scanned pages, and ask natural language questions with exact source citations.

---

## ✨ Features

- 📚 **Multi-PDF Upload & Processing**: Ingest multiple documents simultaneously.
- 🔍 **Hybrid Vector Search**: Fast chunk retrieval powered by **Sentence Transformers** and **FAISS**.
- 🤖 **LLM Integration**: Works seamlessly with OpenAI GPT, LLaMA-3, and local HuggingFace models.
- 🖼️ **OCR Fallback**: Automatically processes scanned PDFs and image layers using PaddleOCR/PyTesseract.
- 💬 **Conversational UI**: Clean, interactive Streamlit chat interface with message history tracking.

---

## 🛠️ Setup & Running

```bash
# Clone repository
git clone https://github.com/Manojkumarmk26/chatwithpdf.git
cd chatwithpdf

# Install requirements
pip install -r requirements.txt

# Run the Streamlit web application
streamlit run app.py
```
