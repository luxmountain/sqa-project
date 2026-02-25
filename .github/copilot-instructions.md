# FIT Portal & Chatbot Development Guide

## Architecture Overview

This workspace contains two interconnected systems sharing a MySQL database (`fit_portal`):

1. **`chatbot/`** - Node.js (ES modules) chatbot with RAG-based Q&A
   - Intent detection + structured SQL queries for precise answers
   - Vector search via embeddings for semantic matches
   - FastAPI embedding service (Sentence Transformers)
   - Gemini 2.5-flash LLM for natural language generation

2. **`information_portal/`** - Full-stack university information portal
   - **`server/`** - Node.js/Express (CommonJS) REST API with JWT auth
   - **`backend/`** - Python/Flask chatbot API
   - **`client/`** - React 19 + Vite + Tailwind admin and public portal

## Critical Workflow Commands

```bash
# Information Portal
cd information_portal/server && npm run dev    # API server (port 4000)
cd information_portal/client && npm run dev    # React frontend (port 5173)
cd information_portal/backend && python app.py # Python chatbot (port 5000)

# Chatbot
cd chatbot && npm start                        # Chatbot API (port 3000)
cd chatbot/embedding-service && uvicorn main:app --port 8000  # Embedding service
node chatbot/seed.js                           # Index database content for RAG
```

## Database Integration

**Shared MySQL database** with timezone `+07:00` (Vietnam):

- **Portal server** uses connection pooling via `server/src/config/db.js` (CommonJS)
- **Chatbot** connects through `chatbot/db/pool.js` (ES modules)
- Use `DATE_FORMAT(column, "%Y-%m-%d")` in SELECT queries to avoid timezone conversion issues
- Set `dateStrings: true` in pool config to receive dates as strings

**Security whitelist pattern** in `chatbot/db/queryGuard.js`:

```javascript
// ALLOWED_TABLES defines schema access for RAG system
export const ALLOWED_TABLES = {
  lecturers: ['name', 'email', 'academic_degree', ...],
  // Add new tables here for chatbot discoverability
};
```

## Module System & Import Patterns

**Chatbot** (ES modules - `"type": "module"`):

```javascript
import pool from "./db/pool.js"; // Always use .js extension
export async function myFunc() {}
```

**Portal Server** (CommonJS - no `"type": "module"`):

```javascript
const pool = require("./config/db");
module.exports = authMiddleware;
```

## CRUD Factory Pattern (Portal Server)

Use `buildCrudRouter()` in `server/src/utils/crudFactory.js` for standardized CRUD APIs:

```javascript
const resources = [
  {
    path: "/api/lecturers",
    tableName: "lecturers",
    searchableFields: ["name", "email", "specialization"], // Enable text search
    dateFields: ["hired_date"], // Auto-format with DATE_FORMAT
    nullableFields: ["academic_rank"], // Allow NULL in updates
    uniqueFields: ["phone"], // Validate uniqueness
    authGuard, // Require JWT for POST/PUT/DELETE
  },
];
resources.forEach((cfg) => app.use(cfg.path, buildCrudRouter(cfg)));
```

**Frontend resource config** lives in `client/src/admin/resourceConfig.js` - keep column names and field types in sync.

## Authentication Patterns

**JWT-based auth** with role-based access (admin, super-admin, student, guest):

**Node.js** (`server/src/middleware/auth.js`):

```javascript
// Expects: Authorization: Bearer <token>
const payload = jwt.verify(token, process.env.JWT_SECRET);
req.user = payload; // { id, username, role }
```

**Python** (`backend/services/auth_service.py`):

```python
user = verify_token(token) if token else {"role": "guest"}
# SECRET_KEY = "secret2611" (hardcoded)
```

**Frontend** uses dual localStorage pattern:

- `admin_token` + `admin_profile` for admins
- `student_token` + `student_profile` for students
- Priority: admin > student (see `client/src/context/AuthContext.jsx`)

## Chatbot RAG Architecture

**Intent-first hybrid approach** (`chatbot/routes/chat.js`):

1. **Intent Detection** - Pattern matching in `nlp/detectIntent.js` against `nlp/intentKeyword.js`
2. **Structured Query Path** - Direct SQL for precise questions (e.g., "Who teaches Database?")
   - Entity extraction: `extractSubject()`, `extractLecturer()`
   - Normalized search: `.toLowerCase().trim().replace(/\s+/g, ' ')`
3. **RAG Path** - Vector search fallback for ambiguous questions
   - Embed query → cosine similarity → retrieve top-K chunks
   - Build prompt with context → Gemini LLM generates answer

**Embedding pipeline**:

```javascript
// 1. Seed database content into vector store
node chatbot/seed.js  // Generates document_chunks with embeddings

// 2. Query-time flow
const embedding = await embedText(question);  // HTTP call to FastAPI
const chunks = await searchSimilar(embedding, 5);  // Cosine similarity
const prompt = buildPrompt(question, chunks);
const answer = await callGemini(prompt);
```

## Environment Variables

**Portal Server** (`.env` based on `env.example`):

```env
DB_HOST=localhost
DB_NAME=fit_portal
JWT_SECRET=your-secret-key
PORT=4000
```

**Chatbot** (`.env`):

```env
GEMINI_API_KEY=AIza...
PORT=3000
```

**Backend Chatbot** (`.env`):

```env
GEMINI_API_KEY=AIza...
```

⚠️ **Never commit `.env` files** - API keys are in `.gitignore`

## Common Patterns

**Date handling**: Always use `DATE_FORMAT()` in queries or `dateFields` in CRUD factory
**Search queries**: Use `COLLATE utf8mb4_general_ci` for case-insensitive Vietnamese text
**Error handling**: Gemini calls have retry logic with exponential backoff (429/503 errors)
**File uploads**: Stored in `server/uploads/`, accessible via `/api/upload/:filename`

## Frontend Resource Management

Config-driven approach - see `client/src/admin/resourceConfig.js`:

```javascript
export const resourceConfigs = {
  news: {
    resource: "news", // Maps to /api/news
    formFields: [
      { name: "title", type: "text", required: true },
      { name: "published_at", type: "date", dateFields: ["published_at"] },
      // type: 'text' | 'textarea' | 'url' | 'email' | 'date' | 'time' | 'select'
    ],
  },
};
```

`ResourceManager.jsx` handles CRUD UI automatically based on config.

## Testing & Debugging

- **No linters configured** - `npm run lint` echoes placeholder message
- **No test framework** - Manual testing only
- **Morgan logging** enabled on portal server in dev mode
- **Python traceback** printed to console in backend chatbot
