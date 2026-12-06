# IKS-Connect — Indian Heritage Knowledge Graph

An experimental knowledge-retrieval project exploring how Indian Knowledge Systems (IKS) material can be transformed from source documents into searchable text, vector representations, and a knowledge graph.

## Motivation

Indian heritage and traditional-knowledge resources are often distributed across long-form documents. This project explores a pipeline for extracting information from PDFs, organizing entities and relationships, and retrieving relevant context for question answering.

## Current pipeline

1. **Document extraction** — extract text from PDF sources.
2. **Cleaning and chunking** — normalize extracted text and split it into manageable chunks.
3. **Embedding generation** — encode chunks for semantic retrieval.
4. **Vector indexing** — build FAISS indexes for similarity search.
5. **Knowledge graph experiments** — store and query structured entities and relationships using Neo4j.
6. **Question answering** — retrieve supporting context and pass it to a local language model.

## Technology

- Python
- PDF text extraction utilities
- Sentence Transformers
- FAISS
- Neo4j
- Ollama-compatible local LLM endpoint
- HTML, CSS, and JavaScript for the prototype interface

## Repository layout

- `extract_pdf.py`, `extract_all_pdfs.py` — PDF extraction scripts
- `clean_text.py`, `clean_all_text.py` — text cleaning
- `chunk_text.py`, `chunk_all_text.py` — text chunking
- `build_embeddings.py`, `build_all_embeddings.py` — embedding generation
- `build_faiss.py`, `build_all_faiss.py` — vector-index creation
- `rag.py` — retrieval and question-answering experiment
- `knowledge_graph/` — graph-related assets
- `index.html`, `script.js`, `style.css` — prototype interface

## Setup notes

This repository is currently an experimental codebase and does not yet provide a complete, reproducible one-command setup. Before running it:

1. Install Python and the Python packages required by the scripts.
2. Install and configure Neo4j if you want to run the graph experiments.
3. Install a local model runtime and pull a model compatible with your configuration.
4. Prepare your own permitted source PDFs and place them in the expected input directory.
5. Configure service endpoints and credentials locally; never commit passwords, API keys, source documents, or generated private data.

The current scripts contain environment-specific configuration that must be reviewed before execution. Use a local `.env` or another secrets manager for credentials, and update the scripts to read those values before using this project beyond a local experiment.

## Important current limitations

- The browser interface currently contains a placeholder answer path; it is not yet connected to the Python retrieval pipeline.
- The RAG script is a command-line experiment, not a deployed API service.
- Graph retrieval is limited and should not be described as general graph-aware reasoning.
- Validate extracted entities, relationships, and generated answers against the original source material.
- Do not upload copyrighted or confidential documents without permission.

## Roadmap

- Connect the frontend to a documented backend API.
- Replace hardcoded configuration with environment-based settings.
- Add dependency and setup files for reproducible installation.
- Expand graph schemas and graph-aware retrieval.
- Add tests for extraction, chunking, indexing, and answer grounding.
- Include source attribution for retrieved evidence.

## Author

**Manu Shankar** — [GitHub](https://github.com/manushankar008) · [LinkedIn](https://www.linkedin.com/in/manu-shankar-1607ma2005)
