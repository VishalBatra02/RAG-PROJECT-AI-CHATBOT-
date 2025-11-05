# 🤖 RAG ChatBot using LangChain, HuggingFace & FAISS

A conversational **Retrieval-Augmented Generation (RAG)** chatbot that answers questions based on custom documents.  
This implementation demonstrates intelligent Q&A over a sample **horoscope text file**, but can easily be adapted to any data source (PDF, text, docs, web pages, etc.)

---

## 🚀 Tech Stack

| Technology | Role |
|-----------|------|
| **LangChain** | Build the retrieval + LLM workflow |
| **HuggingFace Embeddings** | Convert text chunks into semantic vectors |
| **FAISS** | Vector database for fast similarity search |
| **Mixtral-8x7B-Instruct (HuggingFace Hub)** | LLM that generates context-aware answers |
| **Python** | Backend logic & pipeline |

---

## 🧠 How It Works

1. 📂 Load source text (horoscope file)
2. ✂️ Split into meaningful chunks
3. 🧮 Convert chunks into embeddings (vector representation)
4. 📦 Store vectors in **FAISS**
5. 💬 User asks a question
6. 🔍 Retrieve most relevant chunks
7. 🧠 Provide context to LLM
8. ✨ LLM generates grounded response

✔️ Provides accurate, document-based answers  
❌ Reduces hallucination seen in standalone LLMs

---

## 💡 Why RAG?

Traditional LLMs guess answers.  
**RAG brings facts + reasoning together.**

| Without RAG | With RAG |
|------------|---------|
| May hallucinate answers | Gives evidence-based answers |
| Limited to model training data | Uses your documents as knowledge |
| Not updateable | Easily update by re-indexing files |

---

## 🛠️ Features

- ✅ Custom data loading & embedding
- ✅ Local semantic search using FAISS
- ✅ HuggingFace model-powered generation
- ✅ Modular RAG pipeline (easy to expand)
- ✅ Works with any text/PDF/doc knowledge source

---

## 📁 Folder Structure


