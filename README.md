# rag_llm_task2

# RAG System Project

## What is this?
This project is a basic demo of a Retrieval-Augmented Generation (RAG) system. It lets you ask questions in simple language about documents like manuals or guides. The system breaks documents into pieces, finds the relevant parts, and uses an open-source model to give answers with sources.

## How it works
- Splits documents into chunks with some overlap.
- Creates embeddings to understand the text.
- Uses FAISS to search for similar chunks.
- Generates answers with Hugging Face’s Flan-T5 small.
- Shows the source text used for answers.

## What you need
- Python 3.8+
- Install required packages:
pip install sentence-transformers faiss-cpu transformers torch

## How to use
1. Put your docs in the `docs/` folder.
2. Open `task2.ipynb` in Jupyter.
3. Run the notebook to load, index, and query.
4. See answers with source chunks.




