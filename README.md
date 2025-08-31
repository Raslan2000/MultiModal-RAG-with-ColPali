# MultiModal RAG with ColPali

This repository contains a Jupyter Notebook demonstrating **MultiModal Retrieval-Augmented Generation (RAG)** using **ColPali** and supporting tools. The workflow integrates text and image processing to enable advanced retrieval and generation across modalities.

## Features

* Retrieval-Augmented Generation with multimodal data (text + PDFs/images).
* Integration with **ColPali** for retrieval.
* Support for **arXiv PDF downloads** and parsing.
* Embedding and storage of documents using **ChromaDB**.
* Utilities for working with research papers and multimodal datasets.

## Installation

The notebook installs dependencies automatically. Key libraries include:

* `transformers`, `qwen-vl-utils`, `bitsandbytes`, `accelerate`
* `byaldi` (multimodal RAG support)
* `chromadb` (vector database for embeddings)
* `pdf2image`, `poppler-utils` (for PDF handling)
* `arxiv` (for research paper retrieval)

## Usage

1. Open the notebook:

   ```bash
   jupyter notebook MultiModal_RAG_with_ColPali.ipynb
   ```
2. Run the setup cells to install dependencies.
3. Use the provided functions to:

   * Download and process PDFs from arXiv.
   * Build a multimodal database.
   * Run retrieval and generation with ColPali.

## Requirements

* Python 3.9+
* Jupyter Notebook
* GPU recommended (for ColPali + Transformers models)

## Notes

* The notebook uses **`uv`** for faster Python package management.
* Make sure `poppler-utils` is installed on your system (Linux: via `apt-get`).

---
