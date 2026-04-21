# Design Document: Unit Testing Suite

## Overview

This design covers a comprehensive unit testing suite for three projects in the workspace:

1. **Chatbot (Node.js/Express)** — tested with Jest
2. **Information Portal Backend (Python/Flask)** — tested with Pytest
3. **Information Portal Frontend (React/Vite)** — tested with Vitest + React Testing Library (RTL)

The suite enforces academic SQA standards: structured test case IDs (`TC-{PROJECT}-{MODULE}-{NNN}`), detailed comments, database verification (CheckDB), database rollback after mutation tests, full code coverage reporting, and mocking of all external dependencies (DB connections, external APIs).

No test infrastructure currently exists in any project. This design establishes the framework configuration, test organization, mocking strategies, and coverage tooling for each project from scratch.

## Architecture

```mermaid
graph TD
    subgraph "Chatbot Project (Jest)"
        CB_NLP["nlp/ tests"]
        CB_RAG["rag/ tests"]
        CB_LLM["llm/ tests"]
        CB_DB["db/ tests"]
        CB_WEB["web/ tests"]
        CB_ROUTES["routes/ tests"]
        CB_UTILS["utils tests"]
        CB_MOCK["__mocks__/ (pool, axios, embedder)"]
    end

    subgraph "Portal Backend (Pytest)"
        PB_SERVICES["services/ tests"]
        PB_ROUTES["routes/ tests"]
        PB_DB["db tests"]
        PB_FIXTURES["conftest.py (fixtures, mocks)"]
    end

    subgraph "Portal Frontend (Vitest + RTL)"
        PF_HOOKS["hooks/ tests"]
        PF_CONTEXT["context/ tests"]
        PF_COMPONENTS["components/ tests"]
        PF_ADMIN["admin/ tests"]
        PF_PAGES["pages/ tests"]
        PF_SETUP["test setup (jsdom, RTL)"]
    end

    CB_MOCK --> CB_NLP
    CB_MOCK --> CB_RAG
    CB_MOCK --> CB_LLM
    CB_MOCK --> CB_DB
    CB_MOCK --> CB_ROUTES
    PB_FIXTURES --> PB_SERVICES
    PB_FIXTURES --> PB_ROUTES
    PF_SETUP --> PF_HOOKS
    PF_SETUP --> PF_COMPONENTS
    PF_SETUP --> PF_ADMIN
```

### Test ID Convention

All test cases follow the format `TC-{PROJECT}-{MODULE}-{NNN}`:

| Project | Prefix | Example |
|---------|--------|---------|
| Chatbot | `TC-CB` | `TC-CB-NLP-001` |
| Portal Backend | `TC-PB` | `TC-PB-AUTH-001` |
| Portal Frontend | `TC-PF` | `TC-PF-HOOK-001` |

Module abbreviations:
- Chatbot: `NLP`, `RAG`, `LLM`, `DB`, `WEB`, `ROUTE`, `UTIL`
- Backend: `AUTH`, `CHAT`, `GEMINI`, `KW`, `SCHEMA`, `ROUTE`, `DB`
- Frontend: `HOOK`, `CTX`, `COMP`, `ADMIN`, `PAGE`

### Mocking Strategy

All three projects mock external dependencies to ensure tests are isolated, fast, and deterministic:

- **Database connections**: Mocked at the pool/connector level. No real DB calls during tests.
- **External APIs**: Axios calls (Gemini API, embedding service) are mocked via Jest/Pytest mocks.
- **Browser APIs**: `localStorage`, `window.addEventListener` mocked via jsdom (Vitest).
- **React Router**: `useNavigate`, `useParams` mocked for component tests.

## Components and Interfaces

### 1. Chatbot Test Suite (Jest)

**Configuration**: `chatbot/jest.config.js`
- Transform ESM modules (the project uses `"type": "module"`)
- Coverage provider: v8
- Coverage thresholds configured
- Module name mapper for mocks

**Test Files**:
| File | Tests |
|------|-------|
| `chatbot/__tests__/nlp/detectIntent.test.js` | `detectIntent()` — keyword matching, normalization, UNKNOWN fallback |
| `chatbot/__tests__/nlp/extractEntities.test.js` | `extractSubject()`, `extractLecturer()` — regex extraction, null returns |
| `chatbot/__tests__/nlp/intentKeyword.test.js` | `INTENTS` config — structure validation, required fields |
| `chatbot/__tests__/rag/promptBuilder.test.js` | `buildPrompt()` — template interpolation |
| `chatbot/__tests__/rag/embedder.test.js` | `embedText()` — axios mock, error handling |
| `chatbot/__tests__/rag/vectorSearch.test.js` | `searchSimilar()` — cosine similarity, top-K, DB mock |
| `chatbot/__tests__/llm/gemini.test.js` | `callGemini()` — retry logic, rate limit, error paths |
| `chatbot/__tests__/db/queryGuard.test.js` | `validateQuery()`, `validateInternalQuery()` — whitelist enforcement |
| `chatbot/__tests__/web/controlledSearch.test.js` | `isAllowed()` — domain whitelist |
| `chatbot/__tests__/utils.test.js` | `splitTextIntoChunks()` — chunking logic |
| `chatbot/__tests__/routes/chat.test.js` | POST `/chat` — intent routing, structured/RAG paths, error handling |

**Mocks**:
- `chatbot/__mocks__/db/pool.js` — mock MySQL pool with `query()` stub
- Axios mocked via `jest.mock('axios')`
- Embedder mocked for RAG tests

### 2. Portal Backend Test Suite (Pytest)

**Configuration**: `information_portal/backend/pytest.ini` or `pyproject.toml`
- Test discovery in `tests/` directory
- Fixtures in `conftest.py` for DB mocking and Flask test client

**Test Files**:
| File | Tests |
|------|-------|
| `information_portal/backend/tests/test_auth_service.py` | `verify_token()` — valid/invalid/expired JWT |
| `information_portal/backend/tests/test_chat_service.py` | `process_chat()`, `query_table()`, `query_students()` — role access, DB mock |
| `information_portal/backend/tests/test_gemini_service.py` | `ask_gemini()` — prompt construction, API mock |
| `information_portal/backend/tests/test_keyword_analyzer.py` | `detect_tables()` — keyword-to-table mapping |
| `information_portal/backend/tests/test_schema_whitelist.py` | `TABLE_WHITELIST` — structure validation |
| `information_portal/backend/tests/test_chat_route.py` | `/chat` endpoint — GET/POST, auth header, error responses |
| `information_portal/backend/tests/test_db.py` | `get_db()` — connection mock |

**Fixtures** (`conftest.py`):
- `app` — Flask test app
- `client` — Flask test client
- `mock_db` — patched `db.get_db` returning mock connection/cursor
- `mock_gemini` — patched `gemini_service.ask_gemini`

### 3. Portal Frontend Test Suite (Vitest + RTL)

**Configuration**: `information_portal/client/vitest.config.js`
- Environment: jsdom
- Setup file for RTL cleanup and global mocks
- Coverage via `@vitest/coverage-v8`

**Test Files**:
| File | Tests |
|------|-------|
| `information_portal/client/src/__tests__/hooks/useFetch.test.jsx` | `useFetch()` — loading/data/error states, refetch |
| `information_portal/client/src/__tests__/hooks/usePagination.test.jsx` | `usePagination()` — page calculation, navigation, edge cases |
| `information_portal/client/src/__tests__/hooks/useAuth.test.jsx` | `useAuth()` — context consumption |
| `information_portal/client/src/__tests__/context/AuthContext.test.jsx` | `AuthProvider` — login/logout, localStorage, role priority |
| `information_portal/client/src/__tests__/components/SearchBar.test.jsx` | `SearchBar` — render, input change |
| `information_portal/client/src/__tests__/components/Pagination.test.jsx` | `Pagination` — page buttons, navigation, edge cases |
| `information_portal/client/src/__tests__/components/LoadingSpinner.test.jsx` | `LoadingSpinner` — render |
| `information_portal/client/src/__tests__/components/ErrorState.test.jsx` | `ErrorState` — render with message |
| `information_portal/client/src/__tests__/components/ConfirmDialog.test.jsx` | `ConfirmDialog` — confirm/cancel callbacks |
| `information_portal/client/src/__tests__/admin/ProtectedRoute.test.jsx` | `ProtectedRoute` — redirect logic based on auth state |
| `information_portal/client/src/__tests__/admin/AdminLogin.test.jsx` | `AdminLogin` — form submission, error display |

**Setup** (`information_portal/client/src/__tests__/setup.js`):
- `@testing-library/jest-dom` matchers
- `localStorage` mock
- `afterEach` cleanup

## Data Models

### Test Case Structure

Each test case across all three projects follows a consistent documentation pattern:

```
/**
 * Test Case ID: TC-{PROJECT}-{MODULE}-{NNN}
 * Description: [What is being tested]
 * Preconditions: [Setup state required]
 * Input: [Test input data]
 * Expected Output: [Expected result]
 * CheckDB: [Yes/No — if DB state is verified]
 * Rollback: [Yes/No — if DB state is restored after test]
 */
```

### Mock Data Shapes

**Chatbot DB Mock** (MySQL pool):
```javascript
{
  query: jest.fn().mockResolvedValue([[/* rows */], /* fields */]),
  execute: jest.fn(),
  getConnection: jest.fn()
}
```

**Portal Backend DB Mock** (mysql.connector):
```python
mock_cursor = MagicMock()
mock_cursor.fetchone.return_value = {"student_code": "B21...", "name": "..."}
mock_cursor.fetchall.return_value = [{"title": "...", "summary": "..."}]
mock_conn = MagicMock()
mock_conn.cursor.return_value = mock_cursor
```

**Portal Frontend Auth State**:
```javascript
{
  token: "mock-jwt-token",
  profile: { role: "admin", name: "Test User" },
  isAuthenticated: true,
  login: vi.fn(),
  logout: vi.fn()
}
```

### Coverage Configuration

| Project | Tool | Format | Threshold |
|---------|------|--------|-----------|
| Chatbot | Jest + v8 | lcov, text | lines: 80%, branches: 70%, functions: 80% |
| Backend | pytest-cov | term-missing, html | line: 80% |
| Frontend | @vitest/coverage-v8 | lcov, text | lines: 80%, branches: 70%, functions: 80% |


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Test Case ID format validation

*For any* generated test case ID string, it should match the regex pattern `^TC-(CB|PB|PF)-[A-Z]+-\d{3}$`, ensuring the project prefix, module abbreviation, and numeric suffix are all present and correctly formatted.

**Validates: Requirements 1.1**

### Property 2: Database rollback restores state

*For any* test that modifies mock database state (insert/update/delete), the database mock state after test teardown should be identical to the state before the test setup, ensuring no side effects leak between tests.

**Validates: Requirements 2.2**

### Property 3: Intent detection matches keywords

*For any* question string that contains at least one keyword from a known intent definition in `INTENTS`, `detectIntent(question)` should return a valid intent name (not `UNKNOWN`).

**Validates: Requirements 3.1**

### Property 4: Entity extraction returns substrings of input

*For any* question string matching the subject extraction patterns, `extractSubject(question)` should return a non-null, trimmed string. Similarly, *for any* question matching lecturer patterns, `extractLecturer(question)` should return a non-null, trimmed string.

**Validates: Requirements 3.3, 3.4**

### Property 5: Query guard rejects disallowed table/column pairs

*For any* table name not present in `ALLOWED_TABLES`, `validateQuery(table, columns)` should throw an error. *For any* valid table but with a column not in its allowed list, `validateQuery(table, [column])` should also throw an error.

**Validates: Requirements 3.5, 3.6**

### Property 6: Prompt builder interpolation invariant

*For any* non-empty context string and non-empty question string, `buildPrompt(context, question)` should return a string that contains both the context and the question as substrings.

**Validates: Requirements 3.7**

### Property 7: Text chunking preserves content and respects size

*For any* text string and positive chunk size, `splitTextIntoChunks(text, chunkSize)` should produce chunks where (a) each chunk has at most `chunkSize` words, and (b) joining all chunks with spaces reconstructs the original text (modulo whitespace normalization).

**Validates: Requirements 3.8**

### Property 8: Cosine similarity identity

*For any* non-zero numeric vector `v`, `cosine(v, v)` should return a value within floating-point tolerance of `1.0`.

**Validates: Requirements 3.9**

### Property 9: Backend keyword-to-table detection

*For any* message string containing a keyword from `TABLE_KEYWORDS`, `detect_tables(message)` should return a list that includes the corresponding table name.

**Validates: Requirements 4.1**

### Property 10: JWT verify round trip

*For any* valid payload dictionary, encoding it with `jwt.encode(payload, SECRET_KEY, algorithm="HS256")` and then calling `verify_token(token)` should return a dictionary equal to the original payload.

**Validates: Requirements 4.2**

### Property 11: JWT verify rejects invalid tokens

*For any* arbitrary string that is not a valid JWT signed with the correct secret key, `verify_token(string)` should raise an exception.

**Validates: Requirements 4.3**

### Property 12: Whitelist table rejection

*For any* table name not present in `TABLE_WHITELIST`, `query_table(table)` should return `None`.

**Validates: Requirements 4.4**

### Property 13: Pagination totalPages computation

*For any* array of items with length `n` and any positive integer `itemsPerPage`, `usePagination(items, itemsPerPage)` should produce `totalPages` equal to `Math.ceil(n / itemsPerPage)`.

**Validates: Requirements 5.1**

### Property 14: Pagination page clamping

*For any* requested page number `p` (including negative, zero, and values exceeding totalPages), `goToPage(p)` should set `currentPage` to a value clamped within `[1, totalPages]`.

**Validates: Requirements 5.2**

### Property 15: Auth login stores correct role tokens

*For any* token string and profile with `role` equal to `"admin"` or `"super-admin"`, calling `login(token, profile)` should result in `localStorage` containing `admin_token` and `admin_profile`, and not containing `student_token` or `student_profile`. The symmetric property holds for `role === "student"`.

**Validates: Requirements 5.3**

### Property 16: Auth logout clears all tokens

*For any* initial auth state (admin or student tokens in localStorage), calling `logout()` should result in `localStorage` not containing any of `admin_token`, `admin_profile`, `student_token`, `student_profile`.

**Validates: Requirements 5.4**

### Property 17: useFetch state transitions

*For any* async fetcher function that resolves with data, `useFetch(fetcher)` should transition from `{loading: true, data: null, error: null}` to `{loading: false, data: <result>, error: null}`. *For any* fetcher that rejects, it should transition to `{loading: false, data: null, error: <err>}`.

**Validates: Requirements 5.6**

### Property 18: URL domain whitelist

*For any* URL string, `isAllowed(url)` should return `true` if and only if the URL starts with one of the entries in `ALLOWED_DOMAINS`.

**Validates: Requirements 6.3**

## Error Handling

### Chatbot Project

| Module | Error Scenario | Expected Behavior |
|--------|---------------|-------------------|
| `llm/gemini.js` | Missing `GEMINI_API_KEY` | Throws `Error('GEMINI_API_KEY is missing')` |
| `llm/gemini.js` | Rate limit (429) or server busy (503) | Retries up to 3 times with incremental backoff |
| `llm/gemini.js` | Other HTTP errors | Throws immediately without retry |
| `llm/gemini.js` | Empty AI response | Returns fallback string `'AI không trả về nội dung.'` |
| `rag/embedder.js` | Embedding service unreachable | Throws with error message |
| `rag/vectorSearch.js` | Invalid internal table/column | Throws via `validateInternalQuery` |
| `db/queryGuard.js` | Disallowed table or column | Throws `Error('Table not allowed')` or `Error('Column X not allowed')` |
| `routes/chat.js` | Missing question in body | Returns `{ answer: 'Vui lòng nhập câu hỏi.' }` |
| `routes/chat.js` | No matching intent | Returns `{ answer: 'Tôi không hiểu câu hỏi.' }` |
| `routes/chat.js` | RAG pipeline failure | Returns `{ answer: 'Không thể truy xuất thông tin lúc này.' }` |
| `routes/chat.js` | Unhandled exception | Returns 500 with generic error message |

### Portal Backend

| Module | Error Scenario | Expected Behavior |
|--------|---------------|-------------------|
| `auth_service.py` | Invalid/expired JWT | Raises `jwt.DecodeError` or `jwt.ExpiredSignatureError` |
| `chat_service.py` | Exception in `process_chat` | Returns error string with exception message |
| `routes/chat.py` | Missing `message` in POST body | Returns 400 with error message |
| `routes/chat.py` | No auth token (guest) | Proceeds with `role: "guest"` |
| `routes/chat.py` | Unhandled exception | Returns 500 with error message |

### Portal Frontend

| Module | Error Scenario | Expected Behavior |
|--------|---------------|-------------------|
| `useFetch` | Fetcher throws | Sets `error` state, `loading` becomes false |
| `useFetch` | Component unmounts during fetch | Ignores result (isMounted guard) |
| `AuthContext` | No token in localStorage | Returns `{ token: null, profile: null }` |
| `ProtectedRoute` | Unauthenticated user | Redirects to `/admin/login` |
| `ProtectedRoute` | Non-admin role | Redirects to `/admin/login` |

## Testing Strategy

### Dual Testing Approach

The suite uses both unit tests and property-based tests:

- **Unit tests**: Verify specific examples, edge cases, error conditions, and integration points. Each unit test has a structured Test Case ID comment block.
- **Property-based tests**: Verify universal properties across randomly generated inputs. Each property test references its design document property number.

### Property-Based Testing Libraries

| Project | Library | Min Iterations |
|---------|---------|---------------|
| Chatbot (Jest) | `fast-check` | 100 |
| Portal Backend (Pytest) | `hypothesis` | 100 (via `@settings(max_examples=100)`) |
| Portal Frontend (Vitest) | `fast-check` | 100 |

### Property Test Tagging

Each property-based test must include a comment referencing the design property:

```javascript
// Feature: unit-testing-suite, Property 7: Text chunking preserves content and respects size
```

```python
# Feature: unit-testing-suite, Property 10: JWT verify round trip
```

### Test Execution

Each project runs tests independently:

- **Chatbot**: `npx jest --coverage` (from `chatbot/`)
- **Backend**: `pytest --cov=. --cov-report=term-missing --cov-report=html` (from `information_portal/backend/`)
- **Frontend**: `npx vitest --run --coverage` (from `information_portal/client/`)

### CheckDB and Rollback Pattern

For tests involving database operations (mocked):

1. **Setup**: Record mock DB state before test
2. **Execute**: Run the function under test
3. **CheckDB**: Assert mock was called with expected SQL/params and returned expected data
4. **Rollback**: Reset all mocks in `afterEach` to ensure clean state for next test

Since all DB interactions are mocked, "rollback" means resetting mock call history and return values. The pattern is documented in each test's comment block via `CheckDB: Yes/No` and `Rollback: Yes/No` fields.

### Coverage Requirements

All three projects target:
- **Lines**: ≥ 80%
- **Functions**: ≥ 80%
- **Branches**: ≥ 70%

Coverage reports are generated in both human-readable (text/terminal) and machine-readable (lcov/html) formats.

### Dependencies to Install

**Chatbot**:
```
npm install --save-dev jest @jest/globals fast-check
```
Note: Requires `babel-jest` and `@babel/preset-env` for ESM transform, or use `--experimental-vm-modules`.

**Portal Backend**:
```
pip install pytest pytest-cov hypothesis
```

**Portal Frontend**:
```
npm install --save-dev vitest @vitest/coverage-v8 @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom fast-check
```
