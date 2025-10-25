# RAG AI Teaching Assistant

This project implements a **Retrieval-Augmented Generation (RAG)** system using **Large Language Models (LLMs)** and **Vector Databases** to provide **contextual, accurate answers** from educational video content.


# Key Features

- **Video-to-Text Pipeline:** Converts lecture videos into searchable text transcripts.  
- **Vectorized Retrieval:** Uses embeddings and FAISS for efficient, semantic search across large datasets.  
- **Contextual Q&A:** Generates precise, grounded answers directly from the educational video material.


# Technology Stack

| Layer | Technologies Used |
|-------|--------------------|
| **Programming Language** | Python |
| **AI/LLM API** | OpenAI API |
| **Speech-to-Text** | Whisper |
| **Data Handling** | Pandas, NumPy |
| **Vector Database** | FAISS |
| **Orchestration & Retrieval** | LangChain |
| **Serialization** | Joblib |


# Getting Started

### Prerequisites
- **Python 3.x** installed  
- **OpenAI API Key** (set as an environment variable)


### Step 1 — Environment Setup


git clone https://github.com/saoirseros/RAG-AI-Teaching-Assistant

cd RAG-AI-Teaching-Assistant

### Install dependencies
pip install -r requirements.txt
trieves the most relevant text chunks.

-A context-rich prompt is generated and sent to the LLM, which returns the final, grounded answer.
