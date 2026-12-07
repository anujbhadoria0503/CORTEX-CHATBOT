# CORTEX-CHATBOT Architecture

This document describes the implementation present in the repository.

## 1. High-level system

~~~mermaid
flowchart TB
    User[User] --> UI[Streamlit Frontend]
    UI -->|HTTP :8001| API[FastAPI Backend]
    UI -->|PDF / DOCX upload| Upload[POST /upload]
    UI -->|Question JSON| Ask[POST /ask-conversation]
    Upload --> Parser[Document Parser]
    Parser --> Sections[Paragraph / Table Sections]
    Sections --> Chunk[Custom Chunking]
    Chunk --> Embed[SentenceTransformer<br/>BAAI/bge-large-en-v1.5]
    Embed --> Q[(Local Qdrant<br/>documents collection)]
    Embed --> SQL[(MySQL Document Records)]
    Ask --> Q
    Q --> Retrieve[Exact Identifier / Semantic Retrieval]
    Retrieve --> Context[Retrieved Context]
    Context --> Prompt[RAG Prompt Builder]
    Prompt --> Groq[Groq Chat Completion]
    Groq --> Response[ChatResponse]
    Response --> UI
    API --> MySQL[(MySQL Conversations / Messages)]
~~~

## 2. Frontend

**Source:** frontend/app.py

The Streamlit application:
- Creates UUID-based chat sessions.
- Uploads PDF/DOCX files to the backend.
- Sends a session ID with the upload.
- Sends questions with message, session ID and optional filename.
- Loads previous conversations from GET /conversations.
- Restores previous messages and document filenames.
- Displays the generated answer.

The backend URL is configured as http://127.0.0.1:8001.

## 3. FastAPI backend

**Source:** backend/main.py

The API registers two routers:
- uploads.py for document ingestion.
- ask_conversation.py for question answering, conversation listing and deletion.

The root endpoint returns a backend health message.

## 4. Document ingestion components

### PDF

The PDF parser uses PyMuPDF and table extraction utilities to extract page text and tables, group text blocks, remove duplicate lines and identify headings/footers/page numbers. It contains a Tesseract OCR helper for pages where native text is unavailable. The current parser skips page index 1 (the second page) in its main extraction loop.

### DOCX

The DOCX parser converts the document to HTML using Mammoth, then uses BeautifulSoup to identify:
- h1-h6 heading elements,
- paragraph elements,
- table elements.

Paragraphs inside tables are not separately emitted as paragraph sections. DOCX section page metadata is None.

### Chunking

The parser currently has CUSTOM_CHUNKING enabled. In this mode each extracted section is converted to one chunk and retains:
- text,
- type (paragraph/table),
- page and last_page where available,
- heading.

The alternative normal chunking helper uses a configured chunk size of 1000 characters and overlap of 200 characters.

## 5. Embeddings and vector retrieval

The embedding service loads SentenceTransformer model BAAI/bge-large-en-v1.5 and encodes text with normalized embeddings.

The Qdrant service:
- Uses a local persistent QdrantClient at ./qdrant_data.
- Uses collection name documents and cosine distance.
- Stores text, filename, session_id, chunk type, page metadata and heading in each vector payload.
- Attempts exact identifier matching when a question contains an identifier matching the configured pattern.
- Falls back to semantic vector search when exact matching does not return results.
- Applies session_id and optional filename filters to retrieval.

## 6. Answer generation

The conversation route embeds the question and requests up to five matching chunks from Qdrant. It currently builds the LLM context using the first two retrieved chunks, including available chunk type, page and heading metadata. Context is truncated at 12,000 characters.

The prompt in backend/app/prompts/rag_prompt.py instructs the model to answer using only the supplied document context. If the answer is not present, it specifies the fallback: "I could not find the answer in the uploaded document."

The Groq client is configured in backend/app/services/llm_service.py. The current model name is qwen/qwen3.8-27b, with temperature 0.7 and max_tokens 512.

## 7. Persistence and data boundaries

| Store | Current purpose | Implementation |
|---|---|---|
| Qdrant | Vector embeddings and document payload | Local persistent collection documents |
| MySQL conversations | Conversation metadata | SQLAlchemy Conversation model |
| MySQL messages | User and assistant chat messages | SQLAlchemy Message model |
| MySQL documents | Document chunk records | SQLAlchemy Document model |
| Filesystem | Uploaded files and Qdrant local data | Relative to backend working directory |

The Qdrant payload contains session_id and filename to scope vector retrieval. The current Document SQLAlchemy model includes id, filename and chunk fields; it does not define a session_id column.

## 8. RAGAS evaluation

The evaluation script sends a fixed set of questions to the backend, collects answers and retrieved chunk text, builds a RAGAS dataset and evaluates:
- faithfulness,
- answer relevancy,
- context precision,
- context recall.

The script uses a Groq evaluator model and BGE embeddings. Its environment path and output CSV path are currently hard-coded to a developer-machine location.

The checked-in result CSV averages are approximately:
- Faithfulness: 0.7917
- Answer relevancy: 0.9110
- Context precision: 0.7000
- Context recall: 0.9250

## 9. Runtime configuration notes

- Backend API binds to 127.0.0.1:8001 when run directly.
- Frontend calls 127.0.0.1:8001.
- Backend .env provides Groq and MySQL configuration.
- Qdrant's local path is relative to the backend process working directory.
- The backend requirements file does not list every imported parser/MySQL dependency; see root README setup notes.
- Current conversation deletion removes conversation and message records. The inspected deletion handler does not delete Qdrant vectors, document rows or uploaded files.
