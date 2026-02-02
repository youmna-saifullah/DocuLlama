

# 🦙 DocuLlama: Conversational Knowledge Engine

**Developer:** [Youmna Saifullah](https://www.google.com/search?q=https://github.com/youmna-saifullah)

**Organization:** [DeveloperHub](https://www.google.com/search?q=https://github.com/DeveloperHub) (Phase 2 Internship Task)

---

## 📖 Overview

**DocuLlama** is a production-ready Retrieval-Augmented Generation (RAG) system designed to bridge the gap between static PDF data and conversational intelligence. By utilizing **Llama 3.3** and **Groq’s LPU technology**, it provides near-instantaneous responses based on a custom knowledge corpus.

---

## 🛠️ Technical Implementation

This project implements a sophisticated RAG pipeline:

1. **Ingestion**: `PyPDFLoader` handles document parsing and structure extraction.
2. **Chunking**: `RecursiveCharacterTextSplitter` ensures semantic coherence across segments.
3. **Vectorization**: `Sentence-Transformers` generates high-dimensional embeddings for local retrieval.
4. **Storage**: `ChromaDB` provides a high-performance vector store for similarity search.
5. **Inference**: **Groq** serves as the compute engine, significantly reducing latency compared to traditional cloud providers.

---

## 📚 Learning Lab: Deep Dive & Resources

If you are looking to understand the architecture or contribute, explore the following documentation:

* **[LangChain Documentation](https://python.langchain.com/v0.2/docs/introduction/)**: The core framework used for orchestration and memory management.
* **[RAG (Retrieval-Augmented Generation) Explained](https://research.ibm.com/blog/retrieval-augmented-generation-RAG)**: An IBM Research guide on why RAG is superior to fine-tuning for document-specific tasks.
* **[Groq API Reference](https://console.groq.com/docs/quickstart)**: Documentation for the lightning-fast inference engine powering this project.
* **[Vector Database Fundamentals](https://www.pinecone.io/learn/vector-database/)**: A comprehensive guide to how vector search and embeddings work.

---

## 🚀 Deployment Instructions

### 1. Environment Setup

Clone the repository and install the required modules:

```bash
git clone https://github.com/youmna-saifullah/DocuLlama.git
pip install -r requirements.txt

```

### 2. Configuration

The system uses `python-dotenv` for secure secret management. Add your credentials to a `.env` file:

* `GROQ_API_KEY`: Obtain from [Groq Console](https://console.groq.com/).
* `HF_TOKEN`: Required for HuggingFace embedding models.
* `NGROK_TOKEN`: For exposing the Streamlit app globally.

### 3. Execution

```bash
streamlit run app.py

```

---

## 📂 Project Roadmap

* [x] Initial RAG logic and PDF ingestion.
* [x] Streamlit web interface integration.
* [x] Implementation of conversational memory.
* [ ] Support for multi-file (Folder) ingestion.
* [ ] Citations with page-level highlighting.

---

**© 2026 Youmna Saifullah | DeveloperHub Internship**

---
