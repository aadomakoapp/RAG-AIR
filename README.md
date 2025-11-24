Here’s a **clean, concise, GitHub-ready README** for your mini RAG project — precise, minimal, and professional.

---

# Mini RAG System (Retrieval + QA on Custom Corpus)

A lightweight **Retrieval-Augmented Generation (RAG)** pipeline built for learning the fundamentals.
This project ingests documents, chunks them, embeds them using SentenceTransformers, stores them in a FAISS index, and retrieves the most relevant chunks for any query.

Designed to run **fully on CPU** and be easy to extend.

---

## Features

* Load local documents (`.txt`, `.md`, etc.)
* Smart overlapping chunking
* Embedding generation with **SentenceTransformers**
* Vector search using **FAISS** (Inner Product / Cosine)
* Top-K retrieval with similarity scores
* Simple end-to-end pipeline (`query → embedding → FAISS → results`)

---

## Project Structure

```
rag-mini/
  ├─ data/docs/           # your text files
  ├─ src/
  │   ├─ chunker.py
  │   ├─ embedder.py
  │   ├─ indexer.py
  │   ├─ pipeline.py
  │   └─ config.py
  ├─ run_retrieval.py
  ├─ requirements.txt
  └─ README.md
```

---

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

##  Build Index

Add documents to `data/docs/`, then run:

```bash
python run_retrieval.py --build
```

This performs:

* document loading
* chunking
* embedding
* FAISS index creation

---

## Query the System

```bash
python run_retrieval.py --query "your question here"
```

Example output:

```
Score: 0.87 | "Transformers use self-attention to..."
```

---

## Configuration

Edit `config.py`:

```python
EMB_MODEL_NAME = "sentence-transformers/all-MiniLM-L6-v2"
CHUNK_SIZE = 300
CHUNK_OVERLAP = 50
TOP_K = 5
```
