# CORTEX-CHATBOT Workflows

## 1. Start the application

Install backend dependencies, configure backend/.env, then start the backend from its directory:

~~~bash
cd backend
source .venv/bin/activate
uvicorn main:app --reload --host 127.0.0.1 --port 8001
~~~

In another terminal, start Streamlit:

~~~bash
cd frontend
source .venv/bin/activate
streamlit run app.py
~~~

## 2. Document upload and indexing

~~~mermaid
flowchart TD
    User[Select PDF or DOCX] --> UI[Streamlit frontend]
    UI --> Request[POST /upload multipart form]
    Request --> Validate[Check session ID and extension]
    Validate --> Save[Save uploaded document]
    Save --> Parse{File type}
    Parse -->|PDF| PDF[PyMuPDF text and table extraction]
    PDF --> OCR[Tesseract fallback for scanned pages]
    Parse -->|DOCX| DOCX[Mammoth to HTML, BeautifulSoup parsing]
    OCR --> Sections[Paragraph and table sections]
    PDF --> Sections
    DOCX --> Sections
    Sections --> Chunk[Custom chunking]
    Chunk --> Embed[BGE Large normalized embeddings]
    Embed --> Qdrant[Upsert vectors and payload in Qdrant]
    Embed --> MySQL[Insert document chunk metadata]
    Qdrant --> Done[Return upload summary]
    MySQL --> Done
    Done --> UI
~~~

The upload endpoint accepts PDF and DOCX and requires session_id as a multipart form field. It returns the filename, extension, session ID and paragraph/table chunk counts.

## 3. PDF parsing

1. Open the PDF with PyMuPDF.
2. Extract table regions using the table utilities.
3. Extract and group non-table text blocks.
4. Remove duplicate lines, page numbers and detected footers.
5. Track headings and assemble paragraph sections.
6. Merge table fragments and attach page/heading metadata.
7. Use the OCR helper when native page text is unavailable.

The current extraction loop skips the second page (page index 1).

## 4. DOCX parsing

1. Convert DOCX to HTML using Mammoth.
2. Parse the generated HTML with BeautifulSoup.
3. Track h1-h6 headings.
4. Convert paragraphs into paragraph sections.
5. Convert tables to Markdown-style table content.
6. Skip paragraph nodes that are inside tables.

The parser does not assign page numbers to DOCX sections.

## 5. Question answering

~~~mermaid
sequenceDiagram
    participant User
    participant UI as Streamlit
    participant API as FastAPI
    participant Embed as BGE Embedding
    participant Q as Qdrant
    participant LLM as Groq
    User->>UI: Ask question about uploaded document
    UI->>API: POST /ask-conversation
    API->>API: Ensure conversation exists
    API->>API: Save user message in MySQL
    API->>Embed: Embed question
    Embed-->>API: Normalized question vector
    API->>Q: Exact ID search if identifier pattern found
    alt No exact match or no identifier
        API->>Q: Semantic vector search
    end
    Q-->>API: Up to five retrieved chunks
    API->>API: Build context from first two chunks
    API->>LLM: System prompt + context + question
    LLM-->>API: Generated answer
    API->>API: Save assistant message in MySQL
    API-->>UI: Answer, session ID and retrieved chunks
    UI-->>User: Display answer
~~~

Retrieval is filtered by session ID and optional filename. The conversation route requests up to five chunks, but only the first two are used to build the LLM context. The response includes the retrieved chunk objects.

## 6. Exact identifier and semantic search

~~~mermaid
flowchart TD
    Q[User question] --> Detect{Identifier pattern found?}
    Detect -->|Yes| Exact[Scan Qdrant payload text for exact identifier]
    Detect -->|No| Semantic[Semantic vector search]
    Exact --> Found{Exact match found?}
    Found -->|Yes| Results[Return matching chunks]
    Found -->|No| Semantic
    Semantic --> Results
    Results --> Filter[Session ID and optional filename filters]
    Filter --> Top[Return limited matching chunks]
~~~

The identifier expression supports alphanumeric identifiers with a hyphen and numeric suffix. If exact matching finds no results, the service falls back to semantic search.

## 7. Conversation history

- The frontend requests GET /conversations when rendering the sidebar.
- The backend returns conversation IDs, titles, messages and filenames discovered from Qdrant payloads.
- Selecting a conversation restores its session ID, messages and first listed filename in Streamlit.
- The backend stores conversation and message rows through SQLAlchemy.

## 8. Deletion behavior in the current implementation

The DELETE /conversations/{session_id} route checks whether the conversation exists, deletes its Message rows and then deletes the Conversation row. The inspected route does not call Qdrant deletion, delete Document rows or remove the uploaded file from disk. Therefore, this endpoint should be understood as conversation/message deletion, not full removal of all session artifacts.

## 9. RAGAS evaluation workflow

~~~mermaid
flowchart TD
    A[Fixed evaluation questions and references] --> B[POST questions to /ask-conversation]
    B --> C[Collect generated answers]
    B --> D[Collect retrieved chunk text]
    C --> E[RAGAS Dataset]
    D --> E
    A --> E
    E --> F[Evaluate faithfulness]
    E --> G[Evaluate answer relevancy]
    E --> H[Evaluate context precision]
    E --> I[Evaluate context recall]
    F --> J[Merge metric results]
    G --> J
    H --> J
    I --> J
    J --> K[Save CSV results]
~~~

The checked-in evaluation script uses a Groq evaluator model and BGE embeddings. The committed CSV records ten question rows. Its average metrics are approximately 0.7917 faithfulness, 0.9110 answer relevancy, 0.7000 context precision and 0.9250 context recall.

The evaluation script currently contains absolute local paths for its environment file and CSV output destination.
