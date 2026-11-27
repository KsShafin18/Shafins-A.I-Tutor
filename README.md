# Shafin's A.I Tutor - Project Overview

**Shafin's A.I Tutor** is a single-user, full-stack AI learning application built with Django. It helps students create a personal knowledge base, chat with AI about saved study material, generate quizzes and flashcards, and review learning progress. The project is developed in Bangla and English, with natural Bangla Unicode support.

Password: char chokka hoi hoi choy char choy 

## Developer and Brand

- **Project name:** Shafin's A.I Tutor
- **Displayed brand/developer:** Ks Shafin
- **Application type:** Local personal learning assistant
- **User model:** Single-user; no login or multi-user account system is included

## What the Project Does

The application can:

- Answer student questions in Bangla or English.
- Search uploaded study materials before answering.
- Add relevant source citations to answers.
- Retrieve useful context from earlier conversations.
- Remember facts explicitly supplied through `/remember` or the Study page.
- Generate quizzes, flashcards and document summaries from saved material.
- Keep conversation, subject, flashcard and quiz history in a local SQLite database.
- Export and import learning data between devices.
- Switch between multiple AI providers without changing the saved knowledge base.

The project does **not** train or fine-tune an AI model. It uses retrieval-augmented generation (RAG): saved text is split into chunks, converted into embeddings, searched for relevance, and sent as context to an AI provider.

## Main Features

### AI Tutor Chat

- Real-time streaming responses.
- Optional subject-specific chat context.
- Conversation history and conversation switching.
- Markdown rendering for headings, lists, tables, blockquotes and code.
- Syntax highlighting and copy controls for code blocks.
- KaTeX support for mathematical expressions.
- Numbered citations from retrieved knowledge-base sources.
- Clear fallback labeling when no relevant saved material is found.
- Suggested follow-up questions only when they would help understanding.
- Support for saved PNG, JPEG and WebP images with vision-capable models.
- Automatic retry using up to three alternate models when the selected model fails.

### Knowledge Base

- Add manual text notes.
- Upload PDF, DOCX, TXT and Markdown documents.
- Upload PNG, JPEG and WebP study images up to 5 MB.
- Group materials under subjects and topics.
- Paragraph-aware text chunking for better retrieval.
- Local lexical embeddings or provider-based embeddings.
- Cosine similarity search with relevant-source thresholds.
- Automatic stale-chunk detection when an embedding provider or model changes.
- Re-indexing without deleting existing document records.
- Scanned PDFs are supported only when extractable text is available; OCR is not included.

### Subjects and Study Tools

- Create, rename, recolor and delete subjects.
- Generate multiple-choice quizzes from saved material.
- Generate AI-created flashcards.
- Increase or reset flashcard review boxes based on correct or incorrect answers.
- Summarize a selected document.
- Record quiz scores and review recent results.
- Store explicit memories for future tutor prompts.

### Dashboard

- View subject, document, chunk and conversation totals.
- Review recent conversations and documents.
- View recent quiz results and average score.
- View flashcard totals and mastered-card counts.
- Access provider/model controls and dashboard quick actions.

### Provider and Model Management

The app supports:

- Groq
- DeepSeek
- Anthropic Claude
- OpenAI
- Google Gemini
- Custom OpenAI-compatible endpoints

Provider features include:

- API-key connection testing.
- Automatic model discovery.
- Free-tier-friendly preferred model ranking.
- Optional manual model selection.
- Automatic activation of the first successfully connected provider.
- Instant provider switching without restarting the application.
- Model fallback after retired-model, not-found, rate-limit or access failures.
- Bad authentication-key errors reported directly instead of model hopping.

### Workspace Backup

- Download a JSON backup of subjects, documents, chunks, conversations, memories, flashcards and quiz results.
- Import backups into another device.
- Merge imported records without replacing existing items.
- Re-index study text locally during import.
- Provider API keys and credentials are never included in workspace backups.

### PDF Chat Download

- Select a conversation and message range.
- Download/print the selected chat through the browser's save-as-PDF dialog.

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Python, Django 5 |
| Database | SQLite; prepared for migration toward PostgreSQL |
| Frontend | Django templates, vanilla JavaScript, CSS |
| AI SDKs | Official Groq, Anthropic, OpenAI and Google Gen AI integrations |
| Custom providers | OpenAI-compatible HTTP API |
| Text extraction | pypdf, python-docx |
| Retrieval | NumPy cosine similarity |
| Embeddings | Offline hashed lexical vectors or OpenAI/Gemini/custom provider embeddings |
| Key security | AES-256-GCM |
| Frontend rendering | Markdown-it, DOMPurify, highlight.js and KaTeX via pinned public CDN assets |

There is no Node.js build process or frontend framework dependency.

## Architecture

### Django Applications

- `config/` - Django project configuration and root URLs.
- `tutor/models.py` - subjects, documents, chunks, conversations, messages, memories, flashcards and quiz results.
- `tutor/views.py` - HTML pages and JSON/API endpoints.
- `tutor/urls.py` - application routes.
- `tutor/tutor_logic.py` - chat prompts, RAG grounding, memory, model fallback and study-generation workflows.
- `tutor/rag/` - text extraction, chunking, embeddings and retrieval.
- `tutor/ai/` - provider interface, provider manager and provider adapters.
- `tutor/templates/tutor/` - server-rendered pages.
- `tutor/static/tutor/` - JavaScript, CSS and project favicon.

### Provider Interface

The provider-neutral interface exposes chat generation, streaming, connection testing, model listing and embeddings. Each provider adapter handles its own API format:

- Anthropic: top-level system prompt and alternating conversation turns.
- Gemini: Gemini roles and `system_instruction`.
- OpenAI/Groq/DeepSeek/Custom: OpenAI-compatible chat formats.

The active provider is resolved from the database for each request, so provider switching takes effect immediately.

### Retrieval Flow

1. Study material is uploaded or entered as a note.
2. Text is normalized and split into paragraph-aware chunks.
3. Each chunk is embedded with the configured embedding method.
4. A chat question is embedded and compared against saved chunks using cosine similarity.
5. Relevant excerpts, conversation context and explicit memories are added to the prompt.
6. The selected AI provider produces a streaming response.
7. The conversation and assistant sources are stored in SQLite.

## Data Storage

The default database is `db.sqlite3`.

Stored application data includes:

- Subjects and topics.
- Document metadata and extracted text chunks.
- Stored PNG/JPEG/WebP image data.
- Embedding vectors and embedding model tags.
- Chat conversations and messages.
- Source metadata for assistant answers.
- Explicit memories.
- Flashcards and quiz history.
- Provider configuration and encrypted API credentials.

Deleting a document deletes it and its indexed chunks. Linked flashcards remain in the database but lose their document link. Deleting a conversation permanently deletes that conversation and its messages.

## Security and Privacy

- API keys are encrypted with AES-256-GCM using `APP_ENCRYPTION_KEY`.
- API responses expose key presence (`hasKey`) rather than key values.
- Key-shaped values are scrubbed from error messages.
- CSRF protection remains enabled.
- Tutor Markdown disables raw HTML and sanitizes rendered HTML with DOMPurify.
- Custom providers must use HTTPS.
- Private, loopback, link-local and metadata endpoints are rejected unless explicitly allowed for self-hosted services.
- Custom endpoint redirects and unexpected request headers are restricted.
- Provider requests send the question, relevant study excerpts, conversation context and memories to the selected external AI service.
- The default local embedding mode works offline.

The application has no authentication and should not be exposed directly to the public internet. Add authentication and data isolation before multi-user or public deployment.

## Setup Overview

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
python -c "import os,base64;print(base64.b64encode(os.urandom(32)).decode())"
python manage.py migrate
python manage.py runserver
```

Put the generated `APP_ENCRYPTION_KEY` value in `.env`. API keys are entered through **Settings -> API settings**, not through `.env`.

Open `http://127.0.0.1:8000`, configure a provider and save/activate it.

## Testing

Run the Django test suite with:

```powershell
python manage.py test
```

Tests use real application code with mock Groq, Anthropic and DeepSeek-compatible servers. They validate provider request formats, key security, fallback behavior, knowledge ingestion, retrieval, chat history, images, quizzes and backup imports. Live provider behavior should still be checked with real API keys.

## Current Limitations

- Single-user application with no login or per-user isolation.
- SQLite is the default database; large-scale production deployments require a stronger database and search strategy.
- Local embeddings are lexical/hash-based rather than semantic vector embeddings.
- Scanned PDFs without extractable text require OCR, which is not included.
- The original uploaded PDF/DOCX/TXT file is not retained; extracted text and chunks are stored.
- Workspace backup size is limited to 20 MB.
- No automatic scheduled backup or restore UI for the full SQLite database.
- Internet access is required for external AI providers and enhanced CDN-hosted rendering assets.

## Documentation

- [README.md](README.md) - setup, configuration and operational guide.
- [research.md](research.md) - storage, privacy, backup and future project considerations.

