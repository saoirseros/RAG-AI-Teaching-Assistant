RAG AI Teaching Assistant: Contextual Q&A from Educational Videos

This project implements a Retrieval-Augmented Generation (RAG) system using Large Language Models (LLMs) and Vector Databases to provide contextual answers from video content.

Key Features:

-Video-to-Text Pipeline: Converts lecture content into searchable transcripts.
-Vectorized Retrieval: Uses embeddings for efficient, semantic search across large datasets.
-Contextual Q&A: Generates highly accurate answers grounded in the video material.

Technology Stack:

Python, OpenAI API, Whisper, Pandas, NumPy, FAISS, LangChain, Joblib

How to Set Up and Use the Assistant:

Prerequisites

-Python 3.x installed
-A valid OpenAI API Key (set as an environment variable)

Step 1 - Environment Setup

git clone [YOUR_GITHUB_LINK]
pip install -r requirements.txt

Step 2 - Collect Your Videos
Move all your video files into the /videos directory.

Step 3 - Data Preprocessing Pipeline

python video_to_mp3.py	Extracts the audio track from all video files.
python mp3_to_json.py	Uses the Whisper API to transcribe audio files into structured JSON transcripts.
python preprocess_json.py	Generates embeddings for text chunks and indexes them using FAISS for fast retrieval. The data is saved as a Joblib pickle.

Step 4 - Prompt Generation and LLM Interaction

-The application loads the FAISS index and Joblib pickle into memory.
-The user’s query is processed, and LangChain retrieves the most relevant text chunks.
-A context-rich prompt is generated and sent to the LLM, which returns the final, grounded answer.