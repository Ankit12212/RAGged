# RAG Project Guide

## Overview

This project demonstrates Retrieval-Augmented Generation (RAG) using LangChain, ChromaDB, and Sentence Transformers. It includes workflows for loading, chunking, embedding, and storing documents, with support for PDF and text files.

## PDF Ingestion and RAG Pipeline Overview

This repository contains a notebook `notebook/pdf_load.ipynb` that demonstrates a full pipeline for ingesting PDF documents and enabling Retrieval-Augmented Generation (RAG) using vector search and LLMs. Below is an overview of the main steps:

## 1. Document Loading

- Uses `PyMuPDFLoader` from LangChain to load all PDF files from the `data/pdf/` directory.
- Each document is tagged with metadata (source file, file type).

## 2. Document Splitting

- Documents are split into manageable chunks using `RecursiveCharacterTextSplitter`.
- Chunk size and overlap are configurable for optimal retrieval.

## 3. Embedding Generation

- Text chunks are converted to vector embeddings using `SentenceTransformer` (`all-MiniLM-L6-v2`).
- Embeddings are generated for each chunk for semantic search.

## 4. Vector Store

- Embeddings and metadata are stored in a persistent ChromaDB vector store (`data/vector_store/`).
- Each chunk is indexed with a unique ID and metadata for efficient retrieval.

## 5. Retrieval

- The `RAGRetriever` class enables semantic search over the vector store.
- Queries are embedded and matched against stored chunks using cosine similarity.
- Top-5 relevant chunks are returned with metadata and similarity scores.

## 6. LLM Integration

- The pipeline integrates with Groq LLM `gemma2-9b-it` via `langchain_groq` for answer generation.
- Retrieved context is passed to the LLM to answer user queries using a prompt template.

## Tips

- The `data/` folder is ignored by git to avoid tracking large or sensitive files.
