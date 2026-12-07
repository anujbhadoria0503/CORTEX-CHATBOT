# CORTEX-CHATBOT

CORTEX-CHATBOT is a document question-answering application built around Retrieval-Augmented Generation (RAG). It accepts PDF and DOCX uploads, parses document text and tables, creates BGE embeddings, stores vectors in Qdrant, retrieves relevant chunks for a question, and uses a Groq-hosted language model to generate an answer grounded in the retrieved context.

The repository contains a FastAPI backend, a Streamlit frontend and a RAGAS evaluation script with a saved evaluation results CSV.

## Features

- PDF and DOCX document upload.
- PDF text and table extraction, with Tesseract OCR fallback for pages without native text.
- DOCX heading, paragraph and table extraction.
- Custom chunking that preserves paragraph/table type and available page/heading metadata.
- Normalized embeddings using `BAAI/bge-large-en-v1.5`.
- Local Qdrant vector storage using cosine similarity.
- Session-scoped retrieval and optional filename filtering.
- Exact identifier lookup before semantic retrieval when an identifier pattern is detected.
- Groq chat completion using retrieved document context.
- Chat history and previous-conversation interface.
- RAGAS evaluation for faithfulness, answer relevancy, context precision and context recall.

## Architecture

~~~mermaid
flowchart TD
    User[User] --> UI[Streamlit Frontend]
    UI -->|Upload PDF / DOCX| API[FastAPI Backend]
    UI -->|Ask question| API
    API --> Parser[Document Parser]
    Parser --> Chunk[Paragraph / Table Chunks]
    Chunk --> Embed[SentenceTransformer<br/>BGE Large]
    Embed --> Q[(Qdrant Vector Store)]
    API -->|Question embedding| Search[Exact ID / Semantic Search]
    Q --> Search
    Search --> Context[Top retrieved chunks]
    Context --> LLM[Groq Chat Completion]
    LLM --> Answer[Grounded answer]
    Answer --> UI
    API --> MySQL[(MySQL Conversations / Messages)]
~~~

See [Architecture](docs/architecture.md) and [Workflow](docs/workflow.md) for detailed diagrams and implementation flow.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Streamlit, Requests |
| Backend API | FastAPI, Uvicorn, Pydantic |
| Embeddings | Sentence Transformers, BGE Large |
| Vector database | Qdrant local client |
| LLM | Groq API |
| PDF processing | PyMuPDF, Tesseract OCR, Pillow |
| DOCX processing | Mammoth, BeautifulSoup |
| Chunking and formatting | Custom Python utilities |
| Conversation persistence | MySQL, SQLAlchemy |
| Evaluation | RAGAS, Hugging Face Datasets, Pandas |

## Repository structure

~~~text
CORTEX-CHATBOT/
├── backend/
│   ├── app/
│   │   ├── api/routes/
│   │   │   ├── uploads.py
│   │   │   └── ask_conversation.py
│   │   ├── core/config.py
│   │   ├── db/
│   │   ├── prompts/rag_prompt.py
│   │   └── services/
│   │       ├── document_parsers/
│   │       ├── embedding.py
│   │       ├── llm_service.py
│   │       └── qdrant_service.py
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── app.py
│   └── requirements.txt
├── ragas_evaluation/
│   ├── evaluation.py
│   └── ragas_results_bge_large.csv
└── docs/
    ├── architecture.md
    └── workflow.md
~~~

## Setup

### Prerequisites

- Python 3
- A Groq API key
- A MySQL database configured for conversation/message persistence
- Tesseract OCR installed if scanned/image-only PDF pages need OCR

### Backend environment

Create `backend/.env`:

~~~env
GROQ_API_KEY=your_groq_api_key
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=your_database_name
~~~

The backend configuration reads the DB_* values and uses the `ccplatform` configuration key. Keep credentials out of Git.

### Install backend dependencies

~~~bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install mysql-connector-python pymupdf pytesseract pillow mammoth beautifulsoup4
~~~

The extra packages above are imported by the checked-in backend modules but are not all listed in `backend/requirements.txt`.

### Install frontend dependencies

In a separate terminal:

~~~bash
cd frontend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
~~~

## Run the application

Start the backend from the `backend` directory:

~~~bash
cd backend
source .venv/bin/activate
uvicorn main:app --reload --host 127.0.0.1 --port 8001
~~~

Start the Streamlit frontend from the `frontend` directory in another terminal:

~~~bash
cd frontend
source .venv/bin/activate
streamlit run app.py
~~~

The frontend is configured to call the backend at `http://127.0.0.1:8001`.

FastAPI interactive docs: http://127.0.0.1:8001/docs

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Backend health message |
| POST | `/upload` | Upload and index a PDF/DOCX document |
| POST | `/ask-conversation` | Retrieve document context and generate an answer |
| GET | `/conversations` | List conversations, messages and indexed filenames |
| DELETE | `/conversations/{session_id}` | Delete a conversation and its messages |

### Upload request

The `POST /upload` endpoint accepts multipart form data:
- `file`: PDF or DOCX file
- `session_id`: session identifier as a form field

### Question request

~~~json
{
  "message": "What is the document about?",
  "session_id": "your-session-uuid",
  "filename": "optional-document.pdf"
}
~~~

The response contains the generated `response`, `session_id` and `retrieved_chunks` with retrieval scores and available document metadata.

## RAG pipeline

1. Parse PDF or DOCX into structured sections.
2. Convert sections into chunks while retaining paragraph/table type and available heading/page metadata.
3. Generate normalized BGE embeddings.
4. Store vectors and payload metadata in the Qdrant `documents` collection.
5. Embed the user's question.
6. If an identifier pattern is detected, attempt exact identifier search first; otherwise or when no exact match is found, use semantic Qdrant search.
7. Filter search by session ID and optional filename.
8. Use up to five retrieved chunks for the response; the current conversation route constructs its LLM context from the first two retrieved chunks.
9. Send the question and context to Groq. The prompt instructs the model to answer only from the supplied context and return a fixed fallback when the answer is absent.

## RAGAS evaluation

The repository includes `ragas_evaluation/evaluation.py` and the recorded output `ragas_results_bge_large.csv`.

Average scores calculated from the checked-in CSV:

| Metric | Average |
|---|---:|
| Faithfulness | 0.7917 |
| Answer relevancy | 0.9110 |
| Context precision | 0.7000 |
| Context recall | 0.9250 |

These values summarize the saved evaluation run in the repository; they are not a guarantee of performance on every document or question.

## Current implementation notes

- Qdrant uses a local persistent path `./qdrant_data`, relative to the backend process working directory.
- Conversation and message records use the configured MySQL connection.
- The Streamlit interface creates UUID-based chat sessions and restores previous conversations from the backend.
- The current DOCX parser preserves headings and table sections; page numbers are not available for DOCX sections in the parser output.
- The PDF parser skips the second PDF page in its current implementation.
- The current RAG deletion route deletes conversation/message records. It does not currently remove the related Qdrant vectors or uploaded file in the inspected implementation.
- The Qdrant payload includes session_id, while the current SQLAlchemy Document model stores id, filename and chunk.
- No agentic workflow is implemented in the current inspected source; this repository's implemented application is the RAG chatbot and evaluation pipeline.

## License

No license file was present in the repository tree when this documentation was prepared.
