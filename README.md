# 📚 SmartReader Chat – Scientific Paper Summarizer

**SmartReader** is a Streamlit web application that lets you **ask questions to a scientific PDF** and **get a summary of its key points** using AI.

---

## 🎯 Project Goal

> Automatically extract and summarize scientific papers, highlighting their key points.

---

## ⚙️ Features

- Upload a scientific PDF file
- Smart text splitting into chunks (LangChain)
- Fast embeddings with `MiniLM`
- Retrieval of relevant passages with **FAISS** (RAG)
- Answers and summaries generated with Ollama (`mistral`, `phi`, `tinyllama`, etc.)
- Conversation history exportable as `.txt`
- Optimized for speed (streaming, short chunks)

---

## 🧪 Tech Stack

```bash
- Streamlit
- LangChain (TextSplitter)
- FAISS
- ChromaDB
- sentence-transformers (MiniLM)
- Ollama (mistral, phi, tinyllama...)
- Python 3.9+
```

---

## 🚀 Installation & Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Liily77/smartreader-chat.git
cd smartreader-chat
```

### 2. Create an environment

```bash
conda create -n smartreader python=3.9
conda activate smartreader
```

### 3. Install the dependencies

```bash
pip install -r requirements.txt
```

### 4. Install one or more Ollama models

```bash
ollama pull tinyllama
ollama pull mistral
ollama pull phi
```

### 5. Start the Ollama server in a terminal

```bash
ollama serve
```

### 6. Run the application

```bash
streamlit run app.py
```

---

## 🖥️ Usage

1. Upload your PDF file
2. Ask a question (e.g. *What is the main conclusion?*)
3. Get a summarized, context-aware answer
4. Export the chat if needed 📥

---

## 🗺️ Roadmap

- [ ] Support multiple PDFs in the same session
- [ ] Cite sources (page and passage) in every answer
- [ ] Unit tests (pytest) and a CI pipeline with GitHub Actions
- [ ] Containerize the app with Docker for easier deployment
- [ ] Evaluate RAG answer quality (accuracy, relevance)