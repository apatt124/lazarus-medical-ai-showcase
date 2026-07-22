# Architecture Deep Dive

## System Overview

Project Lazarus is a serverless, single-user medical records management system. The entire backend runs on AWS Lambda — there are no long-running servers or containers to manage.

## Component Breakdown

### Frontend (Vite + React 18)

The frontend is a single-page application deployed to AWS Amplify. Key components:

- **`Chat.tsx`** — Main conversational interface. Sends queries to the API, renders streaming responses, displays source citations with similarity scores
- **`Upload.tsx`** — Drag-and-drop document upload with file type detection, progress tracking, and AI metadata pre-fill
- **`Sidebar.tsx`** — Conversation history list with pin, rename, archive, and delete operations
- **`graph/`** — D3.js knowledge graph. Force-directed layout, collision detection, node type filtering, and PNG export

### API Layer (API Gateway + Lambda)

All API calls go through an AWS HTTP API (API Gateway v2) which routes to individual Lambda functions:

| Endpoint | Function | Purpose |
|---|---|---|
| `POST /chat` | `api-chat` | Core query processing |
| `GET/POST /conversations` | `api-conversations` | Conversation CRUD |
| `POST /upload` | `api-upload` | Document ingestion |
| `POST /analyze` | `api-analyze` | Document metadata extraction |
| `POST /fact-extraction` | `api-fact-extraction` | Async message save + fact extraction |
| `GET /relationships` | `api-relationships` | Knowledge graph data |
| `POST /memory` | `api-memory` | Memory management |
| `POST /vector-search` | `vector-search` | Similarity search |

### Database Schema

All tables live in a `medical` PostgreSQL schema:

```sql
medical.conversations        -- Chat session metadata
medical.messages             -- Individual chat turns (user + assistant)
medical.user_facts           -- Structured clinical facts with types and confidence
medical.memory_embeddings    -- Vector-indexed cross-conversation memories
medical.documents            -- Uploaded document metadata
medical.document_chunks      -- Text chunks with embeddings for vector search
medical.relationships        -- Knowledge graph edges
```

### The Two Memory Systems

**Structured Facts (`user_facts`)**

Typed, queryable records extracted from documents and conversations:
- `fact_type`: `medical_condition`, `medication`, `allergy`, `procedure`, `lab_result`, `vital_sign`, `symptom`, `family_history`
- `confidence`: 0.0–1.0 float
- `valid_from` / `valid_until`: temporal validity window
- `source_type`: `medical_record` | `conversation`

These are retrieved on every request and injected at the top of the context prompt as "known facts" — the AI is instructed to always consider them, regardless of document search results.

**Semantic Memories (`memory_embeddings`)**

Unstructured memories stored as 1024-dimensional vectors (Titan Embed V2). Retrieved via cosine similarity search using a custom PostgreSQL function:

```sql
CREATE FUNCTION medical.search_memories(
  query_embedding vector(1024),
  memory_types text[],
  match_threshold float,
  match_count int,
  only_active boolean
) RETURNS TABLE (...)
```

Types: `instruction`, `preference`, `learning`, `correction`

### The Chat Pipeline

```
api-chat Lambda (main handler)
│
├─ Parse request body
├─ Classify intent (medical vs. general)
│
├─ [PARALLEL] ─────────────────────────────────────
│   ├─ searchMedicalDocuments()    → vector-search λ
│   ├─ getUserFacts()              → RDS query
│   ├─ searchMemories()            → RDS + Bedrock embed
│   ├─ getConversationHistory()    → RDS query
│   └─ processAttachment()         → Textract or Bedrock vision
│
├─ buildUserMessage()              → structured prompt assembly
├─ buildSystemPrompt()             → dynamic system instructions
│
├─ InvokeModelWithResponseStream() → Bedrock (Claude Sonnet 4)
│   └─ collect full response text
│
├─ Return response to user
│
└─ [ASYNC, fire-and-forget] ────────────────────────
    └─ lazarus-fact-extraction λ
        ├─ Save user message to DB
        ├─ Save assistant message to DB
        └─ Extract new facts from conversation turn
```

### Attachment Processing

The file attachment pipeline in `api-chat` handles 5 cases:

```
attachment received
│
├─ JPEG/PNG/GIF/WEBP?
│   └─ → { kind: 'vision' } → included as image in Bedrock message
│
├─ PDF or TIFF?
│   └─ → Textract.DetectDocumentText → { kind: 'text', source: 'pdf' }
│
├─ Other image type?
│   └─ → Textract (OCR attempt) → { kind: 'text' } or fallback to vision
│
├─ DOCX / Word?
│   └─ → Textract → { kind: 'text', source: 'docx' }
│
├─ Plain text / CSV / JSON / Markdown?
│   └─ → base64 decode → { kind: 'text', source: 'plaintext' }
│
└─ Anything else?
    └─ → { kind: 'unsupported' } → note appended to prompt
```

## Security Architecture

- **No public DB endpoint**: RDS lives in a private VPC subnet, accessible only from Lambda
- **Credential retrieval**: Lambda fetches DB credentials from Secrets Manager at cold start, caches in memory for the Lambda container lifetime
- **Encrypted storage**: S3 uses SSE-KMS, RDS uses AES-256 encryption at rest
- **IAM roles**: Each Lambda has a minimal role granting only the AWS actions it actually uses
- **No secrets in code**: The security steering rule enforces this at the AI agent level

## Cost Architecture

The system is deliberately optimized for a single user's usage pattern:
- Lambda cold starts are acceptable (not a high-traffic app)
- A single `db.t3.micro` RDS instance handles all workloads
- pgvector on RDS eliminates the need for a separate vector store
- S3 intelligent tiering would be added if document volume grew significantly
