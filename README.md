# 🤖 RAG-Chat: Enterprise-Grade Document Intelligence
> **Transforming Static Documents into Actionable Knowledge using Retrieval-Augmented Generation.**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![LangChain](https://img.shields.io/badge/Framework-LangChain-white)](https://github.com/langchain-ai/langchain)
[![Groq](https://img.shields.io/badge/Inference-Groq-orange)](https://groq.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

RAG-Chat is a sophisticated AI assistant designed to solve the "LLM Knowledge Cutoff" problem. By implementing a **Retrieval-Augmented Generation (RAG)** pipeline, this system retrieves relevant context from your private PDF/Text library before generating an answer, ensuring high factual accuracy and verifiable citations.

---

## 🏗️ System Architecture

The project implements a modular RAG workflow:

1.  **Data Ingestion:** Loaders parse documents and split them into optimized chunks using `RecursiveCharacterTextSplitter`.
2.  **Vectorization:** Text chunks are converted into high-dimensional embeddings.
3.  **Vector Storage:** Embeddings are indexed in a local [ChromaDB/FAISS] instance for sub-second similarity search.
4.  **Retrieval:** The system performs a semantic search to find the top-$k$ most relevant context windows for any user query.
5.  **Generation:** A context-enriched prompt is sent to the **Groq Llama-3** (or OpenAI) model for final response synthesis.

---

## ✨ Features

* **⚡ Ultra-Low Latency:** Inference powered by Groq's LPU technology.
* **🔗 Source Attribution:** Transparently shows which document and page provided the information.
* **🧠 Contextual Memory:** Maintains a conversation buffer for complex, multi-turn follow-up questions.
* **🛡️ Hallucination Guard:** Restricts the model to answer only based on the provided documents.
* **📊 Hybrid Retrieval:** Optimized to handle both specific keyword queries and broad semantic concepts.

---

## 🛠️ Project Structure

```text
├── data/               # Local repository for source documents (PDFs, TXT)
├── vectorstore/        # Persistent local vector database files
├── src/
│   ├── app.py          # Main Streamlit UI and Chat Logic
│   ├── ingest.py       # Document processing and embedding script
│   └── utils.py        # Helper functions for RAG pipeline
├── .env.example        # Template for API keys
├── .gitignore          # Prevents leaking secrets and large data
└── requirements.txt    # Production dependencies
