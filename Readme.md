# EduRAG — AI-Powered Teaching Assistant

An end-to-end **Retrieval-Augmented Generation (RAG)** system that transforms educational videos into an intelligent, searchable knowledge base. EduRAG combines automatic transcription, semantic retrieval, and Large Language Models to deliver context-aware answers grounded entirely in course content.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [System Workflow](#system-workflow)
4. [Technology Stack](#technology-stack)
5. [Quick Start](#quick-start)
6. [Project Walkthrough](#project-walkthrough)
7. [Architecture](#architecture)
8. [Engineering Decisions](#engineering-decisions)
9. [Project Structure](#project-structure)
10. [Future Improvements](#future-improvements)

---

## Project Overview

Large Language Models often generate responses using general knowledge, making them unreliable for answering questions about specific educational material.

EduRAG addresses this problem by converting lecture videos into searchable knowledge bases. Videos are automatically transcribed, segmented into semantic chunks, converted into vector embeddings, and indexed using FAISS. When a user asks a question, the system retrieves the most relevant lecture content before generating a grounded response using an LLM.

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **Automatic Transcription** | Converts lecture videos into searchable text using Whisper |
| **Semantic Chunking** | Splits transcripts into meaningful overlapping sections |
| **Vector Embeddings** | Generates semantic embeddings for every transcript chunk |
| **FAISS Vector Database** | Performs efficient semantic similarity search |
| **Retrieval-Augmented Generation** | Retrieves relevant lecture content before LLM inference |
| **Context-Aware Question Answering** | Produces grounded responses based solely on retrieved material |

---

## System Workflow

```text
Educational Video
        │
        ▼
Audio Extraction
        │
        ▼
Whisper Transcription
        │
        ▼
Text Cleaning & Chunking
        │
        ▼
Embedding Generation
        │
        ▼
FAISS Vector Index
        │
        ▼
User Question
        │
        ▼
Semantic Retrieval
        │
        ▼
Relevant Context
        │
        ▼
OpenAI LLM
        │
        ▼
Grounded Answer
```

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Programming Language | Python |
| Speech Recognition | Whisper |
| LLM | OpenAI API |
| Vector Database | FAISS |
| Retrieval Framework | LangChain |
| Data Processing | Pandas, NumPy |
| Serialization | Joblib |

---

## Quick Start

### Prerequisites

- Python 3.10+
- OpenAI API Key

### Installation

```bash
git clone https://github.com/saoirseros/EduRAG.git

cd EduRAG

pip install -r requirements.txt
```

Configure your OpenAI API key before launching the application.

---

## Project Walkthrough

### Video Processing

Educational videos are automatically converted into text using Whisper, creating accurate transcripts that serve as the foundation of the knowledge base.

---

### Knowledge Base Construction

The transcript is cleaned, divided into overlapping semantic chunks, and converted into dense vector embeddings before being indexed inside a FAISS vector database.

---

### Semantic Retrieval

When a user submits a question, the system generates an embedding for the query and retrieves the most semantically similar transcript segments.

---

### Context-Aware Answer Generation

The retrieved transcript sections are supplied to the language model as context, enabling responses grounded in the lecture material instead of relying solely on the model's pretrained knowledge.

---

## Architecture

```text
Lecture Video
      │
      ▼
Whisper
      │
      ▼
Transcript
      │
      ▼
Chunking
      │
      ▼
Embeddings
      │
      ▼
FAISS
      │
      ▼
Retriever
      │
      ▼
OpenAI
      │
      ▼
Answer
```

---

## Engineering Decisions

### Why Whisper?

Whisper provides robust automatic speech recognition across diverse accents and lecture environments, producing high-quality transcripts suitable for downstream semantic retrieval.

---

### Why FAISS?

FAISS enables efficient nearest-neighbor search over high-dimensional embeddings, making semantic retrieval significantly faster than keyword-based search.

---

### Why Retrieval-Augmented Generation?

Rather than relying solely on an LLM's internal knowledge, the system retrieves relevant lecture content first, reducing hallucinations and ensuring responses remain grounded in the source material.

---

### Why LangChain?

LangChain orchestrates the retrieval pipeline, simplifying the integration between vector search, prompt construction, and language model inference.

---

## Project Structure

```text
EduRAG/
├── data/
│   ├── videos/
│   ├── transcripts/
│   └── embeddings/
├── app.py
├── retriever.py
├── vector_store.py
├── utils.py
├── requirements.txt
└── README.md
```

---

## Future Improvements

- Multi-document knowledge bases
- PDF and presentation support
- Hybrid keyword + semantic search
- Conversation memory
- Local LLM support through Ollama
- Web-based user interface
- Multi-language transcription
- Lecture summarization
- Quiz generation
- Learning analytics
