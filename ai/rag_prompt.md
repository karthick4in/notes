# Project: Local AI RAG Document Intelligence System

## Objective
Build a production-ready RAG (Retrieval-Augmented Generation) application that allows users to upload multiple documents, automatically extract and index their content, and search across all uploaded files using natural language.

Use Ollama with the Qwen 3.5 4B model for local LLM inference.

The application must work locally without requiring paid external AI APIs.

## 1. Technology Stack

### Frontend
- React 18+
- TypeScript
- Material UI (MUI)
- React Query
- Axios
- Responsive dashboard UI

### Backend
- Python 3.12+
- FastAPI
- LangChain
- LangGraph (optional for advanced workflows)
- Pydantic
- SQLAlchemy

### AI / LLM
- Ollama
- Chat model: qwen3.5:4b
- Embedding model: nomic-embed-text
- Vector database: PostgreSQL + pgvector
- Document processing: LangChain document loaders

### Infrastructure
- Docker / Docker Compose
- PostgreSQL
- Ollama
- Redis (optional for background processing)

## 2. Document Upload Module

Create a document upload interface supporting multiple file uploads.

Supported file types:
- PDF
- DOCX
- DOC
- TXT
- Markdown (MD)
- CSV
- XLSX
- XLS
- JSON
- XML
- HTML
- PPTX
- PPT
- RTF
- Images (PNG, JPG, JPEG) using OCR
- ZIP (extract and process supported documents inside)

Requirements:
- Drag-and-drop file upload.
- Multiple file selection.
- Upload progress indicator.
- File size validation.
- File type validation.
- Duplicate file detection using SHA-256.
- Display upload status.
- Display document processing status.
- Retry failed document processing.
- Delete uploaded documents.
- Re-index documents.
- Display extracted text preview.
- Track document metadata.

## 3. Document Processing Pipeline

Implement the following pipeline:

1. Receive uploaded files.
2. Validate file extensions and MIME types.
3. Calculate SHA-256 checksum.
4. Store original files.
5. Extract text based on file type.
6. Perform OCR for scanned PDFs and images.
7. Clean extracted text.
8. Preserve page numbers, headings, tables and source metadata where possible.
9. Split documents into meaningful chunks.
10. Generate embeddings using nomic-embed-text through Ollama.
11. Store embeddings in PostgreSQL pgvector.
12. Store document metadata and processing status.
13. Mark the document as indexed.

Chunking configuration:
- Chunk size: 800 tokens.
- Chunk overlap: 150 tokens.
- Support configurable chunk size and overlap.
- Prefer semantic or structure-aware chunking.

Each chunk must maintain:
- Document ID
- Original filename
- Page number
- Section or heading
- Chunk index
- Source file type
- Upload timestamp
- Extracted text
- Embedding vector

## 4. Intelligent Search Module

Build a powerful search interface.

Users should be able to ask questions in natural language.

Example queries:
- What is the total revenue mentioned in the uploaded files?
- Find all documents related to employee salary.
- What is the database configuration mentioned in the PDF?
- Show all invoices uploaded during December 2026.
- Find documents containing customer ID 10245.
- Compare the project cost between two uploaded reports.
- Which document mentions Apache Kafka?
- Summarize all uploaded documents.
- Find the latest uploaded contract.
- What are the important points in the uploaded files?

Search capabilities:

### A. Semantic Search
Use vector similarity to find conceptually relevant document chunks.

### B. Keyword Search
Use PostgreSQL full-text search for exact keywords, names, IDs and technical terms.

### C. Hybrid Search
Combine semantic search and keyword search using a configurable ranking algorithm.

### D. Metadata Filtering
Allow filtering by:
- Filename
- File type
- Upload date
- Document date
- Document category
- Page number
- Tags

### E. Date-aware Search
Understand queries such as:
- Documents uploaded yesterday.
- Files uploaded last month.
- Documents created between January and March 2026.
- Latest invoice.
- Oldest contract.
- Reports from 2025.

IMPORTANT:
Distinguish between:
1. Upload date: When the user uploaded the file.
2. Document date: Date extracted from the actual document.
3. Mentioned dates: Dates appearing within the document content.

Never confuse these dates.

Extract dates using document metadata and content analysis. Store normalized dates in ISO 8601 format.

## 5. AI Answer Generation

Use Qwen 3.5 4B through Ollama.

Ollama configuration:
- Model: qwen3.5:4b
- Base URL: http://localhost:11434
- Temperature: 0.1
- Configurable context window.
- Streaming responses enabled.

Answer generation rules:

1. Retrieve relevant chunks before generating an answer.
2. Use only retrieved document information.
3. Never invent missing information.
4. If information is unavailable, clearly state that.
5. Provide source citations for every important factual claim.
6. Include filename, page number and relevant section.
7. Support comparisons across multiple documents.
8. Provide concise or detailed answers depending on user requests.
9. Support follow-up questions using conversation context.
10. Clearly distinguish facts from assumptions.

Example response:

Question:
"What is the total project cost?"

Answer:
"The project cost mentioned in the documents is ₹15,50,000."

Sources:
- Project_Report.pdf - Page 12
- Budget_2026.xlsx - Sheet: Project Budget

## 6. Search Results UI

Design a modern AI search experience.

The UI should contain:

- Search bar with natural language support.
- Search suggestions.
- Recent searches.
- AI-generated answer.
- Relevant document results.
- Source citations.
- Document preview.
- Page navigation.
- Relevance score.
- Highlighted matching text.
- Filter by date and file type.
- Copy answer button.
- Export answer to PDF.
- Follow-up question input.

Display results in this order:
1. AI-generated answer.
2. Key findings.
3. Relevant source documents.
4. Matching text snippets.
5. Source references.

## 7. Document Management Dashboard

Create a dashboard with:

- Total uploaded files.
- Successfully indexed files.
- Processing files.
- Failed files.
- Total indexed chunks.
- Storage usage.
- Recent uploads.
- Recent searches.

Provide document management actions:
- View
- Preview
- Download
- Re-index
- Delete
- View extracted text

## 8. Database Design

Create normalized PostgreSQL tables:

- documents
- document_chunks
- document_metadata
- document_tags
- search_history
- conversations
- conversation_messages

Use pgvector for embedding storage.

Add indexes for:
- Vector similarity
- Full-text search
- SHA-256 checksum
- Upload timestamp
- Document date
- Document ID

## 9. Backend API

Implement REST APIs:

POST /api/documents/upload
POST /api/documents/bulk-upload
GET /api/documents
GET /api/documents/{id}
GET /api/documents/{id}/preview
DELETE /api/documents/{id}
POST /api/documents/{id}/reindex

POST /api/search
POST /api/chat
GET /api/search/history

GET /api/dashboard/statistics
GET /api/health

Use Pydantic request/response schemas and proper error handling.

## 10. Performance and Reliability

- Process large files asynchronously.
- Use background workers.
- Support upload progress.
- Avoid duplicate embedding generation.
- Implement retry mechanisms.
- Support incremental indexing.
- Implement pagination.
- Use database transactions.
- Handle malformed files safely.
- Implement structured logging.
- Add configurable retrieval top-k.
- Avoid loading entire documents into LLM context.

## 11. Security

- Validate file content and MIME types.
- Protect against malicious uploads.
- Restrict file sizes.
- Prevent path traversal.
- Sanitize filenames.
- Do not execute uploaded files.
- Isolate ZIP extraction.
- Implement API authentication.
- Never expose local file paths unnecessarily.

## 12. Deliverables

Generate a complete working project with:

1. React frontend.
2. FastAPI backend.
3. Ollama integration.
4. Qwen 3.5 4B chat integration.
5. Embedding integration.
6. PostgreSQL pgvector schema.
7. Document extraction pipeline.
8. Hybrid search engine.
9. RAG answer generation.
10. Docker Compose configuration.
11. Environment configuration.
12. Database migrations.
13. API documentation.
14. Unit and integration tests.
15. README with complete installation instructions.

## Final Requirements

- Do not create mock or hardcoded search results.
- Implement actual document extraction, embeddings, retrieval and LLM generation.
- All uploaded documents must be searchable.
- Every answer must include verifiable document references.
- Build a clean, modern, responsive UI.
- Ensure the application runs entirely locally using Ollama.
- Generate the implementation module by module.
- Test each module before moving to the next.
- Do not leave placeholder implementations or TODO comments for core functionality.
