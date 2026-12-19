<div align="center">

# 🔎 Enterprise-RAG-Advanced

### Notebook experiments in retrieval-augmented and multimodal retrieval

![RAG](https://img.shields.io/badge/RAG-7B2FF7?style=flat-square)
![Python](https://img.shields.io/badge/Python%20notebooks-00B8D9?style=flat-square)

</div>

## Overview

This repository contains Jupyter/Colab notebook experiments under `RAG_Model/`. The notebooks are separate explorations rather than a single integrated or production system.

## Implementations represented

| Notebook | What the notebook shows |
|---|---|
| `RAG using LLAMA3-70B, GROQ API, CHROMA DB & LANGCHAIN.ipynb` | Text loading, character-based splitting, Hugging Face embeddings, Chroma and a Groq chat model through LangChain's retrieval QA components. |
| `RAG,_CHROMA_DB,_LLAMA_3_70B,_GROQ_ipynb.ipynb` and class/explanation notebooks | Additional text-RAG notebook variants. Review each notebook's cells for its current setup and code path. |
| `Rag_with_Gemma_faiss.ipynb` | Text loading and character splitting, Hugging Face embeddings and a FAISS vector store; the notebook includes an install cell for `faiss-cpu`. |
| `multi rag/Multimodal_RAG.ipynb` | Wikipedia text and image collection, LlamaIndex multimodal indexing, Qdrant vector stores, text embeddings and a separate CLIP image embedding collection. |
| `multi rag/Multimodal_Rag_.ipynb` | Audio retrieval experiment. |

## Architecture sketches

The text RAG notebook describes this flow:

```mermaid
flowchart LR
  A[Source documents] --> B[Load and split text]
  B --> C[Hugging Face embeddings]
  C --> D[Chroma vector store]
  E[Question] --> F[Retriever and QA chain]
  D --> F
  G[Groq chat model] --> F
  F --> H[Generated response]
```

The multimodal notebook has a distinct flow: Wikipedia text and downloaded images are indexed using LlamaIndex, with Qdrant collections for text and CLIP image embeddings, then queried for retrieval results. These sketches summarize notebook approaches; they do not imply a shared deployed service.

## Setup and execution

There is no repository-level `requirements.txt` or application entry point. The notebooks include their own package installation cells and may use Colab-specific APIs, external model services, downloaded data and credentials.

1. Open the notebook of interest in Jupyter or Google Colab.
2. Read its setup and credential cells before execution.
3. Install that notebook's listed dependencies in an isolated environment (or run its install cells in Colab).
4. Provide required API credentials through the notebook platform's secret facility or environment variables. Never paste credentials into a committed notebook.
5. Execute cells in order and check current provider and model availability.

A notebook may require adaptation outside Colab. No unified setup, service command, evaluation suite or measured performance is present in the repository documentation.

## Security and reproducibility

- Do not commit API keys, private documents or personally identifying data.
- Review notebook outputs before publishing because outputs may contain data or credential traces.
- Pin and record dependencies separately when reproducing an experiment.
