<div align="center">

# 🔗 LangChain Prompt Engine

**A hands-on playground of LangChain fundamentals — from reusable prompt templates to chains, memory, tool-calling agents, and retrieval-augmented generation.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/🦜🔗-LangChain-1C3C3C?style=for-the-badge)
![Groq](https://img.shields.io/badge/LLM-Groq%20Llama%203.1-F55036?style=for-the-badge)

</div>

---

## 📖 Overview

This repository is a two-part exploration of the LangChain framework, built as Jupyter notebooks:

1. **`prompt_engine.ipynb`** — a "mini prompt engine" that builds a reusable, dynamic prompt-generation pipeline (`User Input → Validation → Prompt Template → Output`) using LangChain's `PromptTemplate` and `ChatPromptTemplate`.
2. **`langchain_blog.ipynb`** — a broader tour of core LangChain concepts: LLM invocation, prompt chaining with the pipe (`|`) operator, conversational memory, tool-calling, document loading, and vector-store-backed retrieval.

## ✨ What's Covered

| Notebook | Concepts |
|---|---|
| `prompt_engine.ipynb` | `PromptTemplate` basics · multi-input prompts · prompt variations for different audiences/tones · `ChatPromptTemplate` with system/user roles · input validation · a full "Prompt Generator App" pipeline |
| `langchain_blog.ipynb` | `ChatGroq` LLM (`llama-3.1-8b-instant`) · `StrOutputParser` · LCEL chains (`prompt \| llm \| parser`) · conversational memory via `RunnableWithMessageHistory` · custom `@tool` functions + a simple tool-calling agent loop · `TextLoader` for documents · `FAISS` vector store with `HuggingFaceEmbeddings` (RAG groundwork) |

## 🛠️ Tech Stack

- **LangChain** (`langchain-core`, `langchain-community`, `langchain-groq`)
- **Groq API** — fast LLM inference (`llama-3.1-8b-instant`)
- **FAISS** — local vector similarity search
- **Sentence Transformers / HuggingFace Embeddings**
- **python-dotenv** — environment variable management

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- A [Groq API key](https://console.groq.com/) (free tier available)

### Installation

```bash
git clone https://github.com/WebStokes/langchain-prompt-engine.git
cd langchain-prompt-engine

pip install langchain langchain-core langchain-community langchain-groq \
            python-dotenv sentence-transformers faiss-cpu jupyter
```

Create a `.env` file in the project root with your Groq key:

```
GROQ_API_KEY=your_key_here
```

### Run

```bash
jupyter notebook
```

Open either `prompt_engine.ipynb` or `langchain_blog.ipynb` and run the cells in order.

## 🗺️ Roadmap

- [ ] Add a `requirements.txt`
- [ ] Turn the prompt generator into a small CLI or Streamlit app
- [ ] Extend the RAG section into a full question-answering demo over `sample.txt`
- [ ] Wrap the tool-calling agent example in LangChain's native `AgentExecutor`

## 📄 License

No license file is currently present. Add one (e.g. MIT) if you'd like others to freely use this project.

## 👤 Author

**WebStokes** — [GitHub Profile](https://github.com/WebStokes)
