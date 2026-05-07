# LangGraph Based Resume Screener

An AI-powered resume screening system built using LangGraph and LangChain that performs semantic candidate matching using Retrieval-Augmented Generation (RAG).

---

# Project Overview

Developed a Proof of Concept (POC) chatbot to automate resume screening and candidate evaluation using Large Language Models (LLMs). The system processes unstructured resumes and job descriptions, enabling intelligent candidate retrieval and contextual matching beyond traditional keyword-based filtering.

---

# Features

- Semantic resume and job description matching using RAG
- Resume preprocessing, chunking, and embedding generation
- Context-aware candidate retrieval using vector similarity search
- Conversational chatbot interface for recruiter queries
- Top-K relevant resume retrieval for improved candidate ranking
- Optimized prompt engineering to reduce hallucinations and improve response quality

---

# Tech Stack

- Python
- Streamlit
- LangChain
- LangGraph
- FAISS
- Hugging Face Embeddings
- Gemini API

---

# How to Run

## Create Conda Environment

```bash
conda env create -f environment.yml
conda activate <env_name>