# RAG Project Guide

## Overview

This project demonstrates Retrieval-Augmented Generation (RAG) using LangChain, ChromaDB, and Sentence Transformers. It includes workflows for loading, chunking, embedding, and storing documents, with support for PDF and text files.

## Directory Structure

```
RAG/
├── data/              # Contains raw and processed data (ignored by git)
│   ├── pdf/           # PDF files
│   ├── text_files/    # Text files
│   └── vector_store/  # ChromaDB vector store
├── notebook/          # Jupyter notebooks for code and experiments
├── requirements.txt   # Python dependencies
├── README/            # Project documentation
│   └── README.md      # This guide
└── .gitignore         # Git ignore rules
```

## Setup Instructions

1. **Clone the repository**
   ```sh
   git clone <repo-url>
   cd RAG
   ```
2. **Create and activate a Python environment**
   ```sh
   python -m venv venv
   venv\Scripts\activate
   source venv/bin/activate
   ```
3. **Install dependencies**
   ```sh
   pip install -r requirements.txt
   # If using Jupyter notebooks:
   pip install notebook
   ```
4. **Install additional packages if needed**
   - For PDF support:
     ```sh
     pip install pymupdf
     ```
   - For embeddings:
     ```sh
     pip install sentence-transformers
     ```
   - For vector store:
     ```sh
     pip install chromadb
     ```

## Running the Project

- **Jupyter Notebooks**: Navigate to the `notebook/` folder and open notebooks in Jupyter Lab or VS Code.
- **Data Preparation**: Place your PDF and text files in the respective folders under `data/`.
- **Document Loading**: Use provided notebook cells to load and chunk documents.
- **Embedding & Vector Store**: Generate embeddings and store them in ChromaDB using the provided classes and functions.

## Tips

- The `data/` folder is ignored by git to avoid tracking large or sensitive files.
