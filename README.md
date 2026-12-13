# AskMyPDF — Hybrid RAG PDF Assistant

A Streamlit application that answers questions about text-based PDF documents using Retrieval-Augmented Generation (RAG). It combines semantic vector retrieval with BM25 keyword search and Reciprocal Rank Fusion (RRF), and displays retrieved evidence alongside generated answers.

Based on the Codegnan Open Saturday Episode 06 project.

## Features

- Upload and index multiple text-based PDFs.
- Extract and clean page text with source and page metadata.
- Split text into 800-character chunks with 120-character overlap.
- Generate normalized embeddings with `all-MiniLM-L6-v2`.
- Combine ChromaDB cosine similarity search and BM25 keyword search using RRF.
- Use full document context for small knowledge bases (up to 16,000 chunk characters); retrieve configurable Top-K passages for larger ones.
- Generate evidence-based answers using Groq or Google Gemini.
- Inspect retrieved passages and page references in a Streamlit chat interface.
- Explore nine command-line demonstrations of RAG concepts.

## Architecture

```mermaid
flowchart TD
    A[PDF documents] --> B[PyPDF extraction and cleaning]
    B --> C[Text chunking]
    C --> D[Sentence Transformer embeddings]
    D --> E[ChromaDB vector index]
    C --> F[BM25 keyword index]
    Q[User question] --> G{Small knowledge base?}
    G -->|Yes| H[Full document context]
    G -->|No| I[Hybrid retrieval]
    E --> I
    F --> I
    I --> J[RRF and Top-K passages]
    H --> K[Groq or Gemini]
    J --> K
    K --> L[Answer and evidence]
```

## Technology stack

Python 3.11, Streamlit, PyPDF, LangChain text splitters, Sentence Transformers, ChromaDB, NumPy, Groq SDK, Google Gen AI SDK, python-dotenv.

## Project structure

```text
AskMyPDF/
├── app.py            # Streamlit interface
├── rag.py            # Extraction, indexing, retrieval and generation
├── demo.py           # Nine CLI demonstrations
├── requirements.txt  # Python dependencies
├── .env.example      # Environment variable template
├── .gitignore        # Excludes secrets and local files
└── README.md         # Documentation
```

## Installation (Windows PowerShell)

Open the project folder in a terminal. Install Python 3.11, then run:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Open `.env` and set either `GROQ_API_KEY` or `GEMINI_API_KEY`. Groq takes priority when both are configured. Model names can be overridden with `GROQ_MODEL` or `GEMINI_MODEL`. Obtain keys from [Groq Console](https://console.groq.com/) or [Google AI Studio](https://aistudio.google.com/). Never commit real keys. The first embedding run downloads model weights.

## Run the application

```powershell
.\.venv\Scripts\python -m streamlit run app.py
```

Upload one or more text-based PDFs, click **Build knowledge base**, and ask a standalone question. Expand **Retrieved evidence** to verify the passages. For longer documents, adjust Top-K (1–10, default 5).

## CLI demonstrations

| Step | Concept |
| --- | --- |
| 1 | LLM generation |
| 2 | PDF extraction |
| 3 | Text chunking |
| 4 | Embeddings |
| 5 | Similarity scores |
| 6 | Ranked similarity |
| 7 | Vector indexing |
| 8 | Hybrid retrieval |
| 9 | RAG answer generation |

```powershell
.\.venv\Scripts\python demo.py 4
.\.venv\Scripts\python demo.py 8 --pdf path/to/document.pdf --question "What is the main topic?"
.\.venv\Scripts\python demo.py 9 --pdf path/to/document.pdf --question "What is the main topic?"
```

Steps 1 and 9 require an LLM API key. Steps 2, 3 and 7–9 require a PDF. The default `sample.pdf` is not included in this repository; provide your own public or synthetic PDF.

## Limitations and privacy

- Retrieved passages and questions are sent to the configured external LLM provider. Use public or synthetic documents only.
- Scanned PDFs require OCR, which is not implemented.
- Vector storage is temporary; rebuild the knowledge base when needed.
- Chat history is displayed but not passed to the LLM as conversational memory.
- Long-document summaries are not supported reliably by Top-K retrieval.
- Citations are model-generated; verify them against the displayed evidence.
- API quotas and model availability depend on the provider.
- This educational demo does not provide authentication or production security guarantees.

## Future improvements

OCR support, persistent indexing, conversational retrieval, automated RAG evaluation, and deployment with authentication.

#SCREEN-SHOTS
# RAG INDEXED PAGES
# RAG QUESTION ANSWERING
# RAG QUESTION AND ANSWERS

## Acknowledgments

Codegnan Open Saturday — Episode 06.
