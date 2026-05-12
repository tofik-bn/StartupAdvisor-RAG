# 🚀 StartupAdvisor-RAG

An end‑to‑end Retrieval‑Augmented Generation (RAG) system that answers questions about building startups, grounded in Paul Graham’s iconic essays — built entirely with open‑source tools and a local LLM.

## 🔧 Tech Stack
- **Embeddings & Vector DB:** `sentence-transformers` + `ChromaDB`
- **LLM:** `Ollama` with `TinyLlama` (CPU, 8 GB RAM)
- **API & UI:** `FastAPI` + simple HTML/JS frontend
- **Public Access:** `ngrok` tunnel (optional)

## ✨ Features
- Semantic search over custom documents
- Grounded, source‑cited answers via RAG
- Clean, client‑friendly web interface
- Fully local LLM (no API keys, no quotas)

## 🧠 How It Works
1. Essays are loaded, chunked, and embedded.
2. A question is embedded and the most relevant chunk is retrieved.
3. The chunk + question are sent to the local LLM, which generates a concise answer.
4. Both answer and source chunk are returned via the UI/API.

## 🎥 Demo
(https://www.loom.com/share/1397054a0e7646a49351beabf068a8a8)
