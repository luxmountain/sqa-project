# Implementation Plan: Unit Testing Suite

## Overview

Set up comprehensive unit testing infrastructure and write tests for three projects: Chatbot (Jest + fast-check), Information Portal Backend (Pytest + hypothesis), and Information Portal Frontend (Vitest + RTL + fast-check). Each project gets its own framework configuration, mocks, unit tests, and property-based tests with structured Test Case IDs and CheckDB/Rollback documentation.

## Tasks

- [x] 1. Chatbot project — install dependencies and configure Jest
  - [x] 1.1 Install test dependencies and configure Jest for ESM
    - Run `npm install --save-dev jest @jest/globals fast-check babel-jest @babel/preset-env` in `chatbot/`
    - Create `chatbot/babel.config.cjs` with `@babel/preset-env` targeting current Node
    - Create `chatbot/jest.config.js` with: transform for babel-jest, coverage provider v8, coverage thresholds (lines: 80%, branches: 70%, functions: 80%), coverage reporters (lcov, text), testMatch for `__tests__/**/*.test.js`
    - Update `chatbot/package.json` `"test"` script to `"jest --coverage"`
    - _Requirements: 1.1, 2.1, 2.3_

  - [x] 1.2 Create shared mock files for Chatbot
    - Create `chatbot/__mocks__/db/pool.js` — mock MySQL pool with `query`, `execute`, `getConnection` stubs
    - Ensure mocks reset in `afterEach` for Rollback compliance
    - _Requirements: 2.2, 3.5, 3.9_

- [x] 2. Chatbot NLP module tests
  - [x] 2.1 Write unit tests for `detectIntent` and `intentKeyword`
    - Create `chatbot/__tests__/nlp/detectIntent.test.js` — test keyword matching, normalization, UNKNOWN fallback
    - Create `chatbot/__tests__/nlp/intentKeyword.test.js` — validate INTENTS structure, required fields
    - Each test case must have TC-CB-NLP-NNN comment block with CheckDB/Rollback fields
    - _Requirements: 1.1, 3.1, 3.2_

  - [x] 2.2 Write property test for intent detection (Property 3)
    - **Property 3: Intent detection matches keywords**
    - **Validates: Requirements 3.1**
    - Use fast-check to generate question strings containing known intent keywords and assert `detectIntent` returns a valid intent name

  - [x] 2.3 Write unit tests for `extractEntities`
    - Create `chatbot/__tests__/nlp/extractEntities.test.js` — test `extractSubject()` and `extractLecturer()` regex extraction, null returns for non-matching input
    - Each test case must have TC-CB-NLP-NNN comment block
    - _Requirements: 1.1, 3.3, 3.4_

  - [x] 2.4 Write property test for entity extraction (Property 4)
    - **Property 4: Entity extraction returns substrings of input**
    - **Validates: Requirements 3.3, 3.4**
    - Use fast-check to generate strings matching extraction patterns and assert non-null trimmed results

- [x] 3. Chatbot RAG, LLM, and utility module tests
  - [x] 3.1 Write unit tests for `promptBuilder` and `utils`
    - Create `chatbot/__tests__/rag/promptBuilder.test.js` — test `buildPrompt()` template interpolation
    - Create `chatbot/__tests__/utils.test.js` — test `splitTextIntoChunks()` chunking logic, edge cases
    - _Requirements: 1.1, 3.7, 3.8_

  - [x] 3.2 Write property test for prompt builder interpolation (Property 6)
    - **Property 6: Prompt builder interpolation invariant**
    - **Validates: Requirements 3.7**
    - Use fast-check to generate non-empty context/question strings and assert both appear as substrings in output

  - [x] 3.3 Write property test for text chunking (Property 7)
    - **Property 7: Text chunking preserves content and respects size**
    - **Validates: Requirements 3.8**
    - Use fast-check to generate text and positive chunk sizes, assert chunk size limit and content preservation

  - [x] 3.4 Write unit tests for `embedder` and `vectorSearch`
    - Create `chatbot/__tests__/rag/embedder.test.js` — test `embedText()` with axios mock, error handling
    - Create `chatbot/__tests__/rag/vectorSearch.test.js` — test `searchSimilar()` cosine similarity, top-K, DB mock with CheckDB/Rollback
    - _Requirements: 1.1, 2.2, 3.9_

  - [x] 3.5 Write property test for cosine similarity identity (Property 8)
    - **Property 8: Cosine similarity identity**
    - **Validates: Requirements 3.9**
    - Use fast-check to generate non-zero numeric vectors and assert `cosine(v, v)` ≈ 1.0

  - [x] 3.6 Write unit tests for `gemini` LLM module
    - Create `chatbot/__tests__/llm/gemini.test.js` — test `callGemini()` retry logic (429/503), immediate throw on other errors, missing API key, empty response fallback
    - Mock axios for API calls
    - _Requirements: 1.1, 3.10_

- [x] 4. Chatbot DB, web, and route tests
  - [x] 4.1 Write unit tests for `queryGuard`
    - Create `chatbot/__tests__/db/queryGuard.test.js` — test `validateQuery()` and `validateInternalQuery()` whitelist enforcement, disallowed table/column errors
    - _Requirements: 1.1, 3.5, 3.6_

  - [x] 4.2 Write property test for query guard rejection (Property 5)
    - **Property 5: Query guard rejects disallowed table/column pairs**
    - **Validates: Requirements 3.5, 3.6**
    - Use fast-check to generate arbitrary table/column names not in whitelist and assert errors are thrown

  - [x] 4.3 Write unit tests for `controlledSearch`
    - Create `chatbot/__tests__/web/controlledSearch.test.js` — test `isAllowed()` domain whitelist logic
    - _Requirements: 1.1, 6.3_

  - [x] 4.4 Write property test for URL domain whitelist (Property 18)
    - **Property 18: URL domain whitelist**
    - **Validates: Requirements 6.3**
    - Use fast-check to generate URL strings and assert `isAllowed` returns true iff URL starts with an allowed domain

  - [x] 4.5 Write unit tests for chat route
    - Create `chatbot/__tests__/routes/chat.test.js` — test POST `/chat` intent routing, structured/RAG paths, missing question, no matching intent, RAG failure, unhandled exception (500)
    - Mock all dependencies (NLP, RAG, LLM, DB)
    - CheckDB: Yes, Rollback: Yes for DB-touching paths
    - _Requirements: 1.1, 2.2, 3.11, 3.12_

- [x] 5. Checkpoint — Chatbot tests
  - Ensure all Chatbot tests pass by running `npx jest --coverage` from `chatbot/`. Ask the user if questions arise.

- [x] 6. Portal Backend — install dependencies and configure Pytest
  - [x] 6.1 Install test dependencies and configure Pytest
    - Run `pip install pytest pytest-cov hypothesis` in `information_portal/backend/`
    - Create `information_portal/backend/pytest.ini` with testpaths, test file pattern, and coverage options
    - _Requirements: 1.1, 2.1, 2.3_

  - [x] 6.2 Create conftest.py with shared fixtures
    - Create `information_portal/backend/tests/__init__.py`
    - Create `information_portal/backend/tests/conftest.py` with fixtures: `app` (Flask test app), `client` (Flask test client), `mock_db` (patched `db.get_db`), `mock_gemini` (patched `gemini_service.ask_gemini`)
    - Ensure mock reset in fixture teardown for Rollback compliance
    - _Requirements: 2.2, 4.1_

- [x] 7. Portal Backend service tests
  - [x] 7.1 Write unit tests for `auth_service`
    - Create `information_portal/backend/tests/test_auth_service.py` — test `verify_token()` with valid JWT, invalid token, expired token
    - TC-PB-AUTH-NNN comment blocks
    - _Requirements: 1.1, 4.2, 4.3_

  - [x] 7.2 Write property test for JWT verify round trip (Property 10)
    - **Property 10: JWT verify round trip**
    - **Validates: Requirements 4.2**
    - Use hypothesis to generate valid payload dicts, encode with jwt.encode, and assert verify_token returns equal payload

  - [x] 7.3 Write property test for JWT verify rejects invalid tokens (Property 11)
    - **Property 11: JWT verify rejects invalid tokens**
    - **Validates: Requirements 4.3**
    - Use hypothesis to generate arbitrary strings and assert verify_token raises an exception

  - [x] 7.4 Write unit tests for `keyword_analyzer` and `schema_whitelist`
    - Create `information_portal/backend/tests/test_keyword_analyzer.py` — test `detect_tables()` keyword-to-table mapping
    - Create `information_portal/backend/tests/test_schema_whitelist.py` — validate `TABLE_WHITELIST` structure
    - _Requirements: 1.1, 4.1, 4.4_

  - [x] 7.5 Write property test for keyword-to-table detection (Property 9)
    - **Property 9: Backend keyword-to-table detection**
    - **Validates: Requirements 4.1**
    - Use hypothesis to generate messages containing known keywords and assert corresponding table is in result

  - [x] 7.6 Write property test for whitelist table rejection (Property 12)
    - **Property 12: Whitelist table rejection**
    - **Validates: Requirements 4.4**
    - Use hypothesis to generate table names not in TABLE_WHITELIST and assert query_table returns None

  - [x] 7.7 Write unit tests for `chat_service` and `gemini_service`
    - Create `information_portal/backend/tests/test_chat_service.py` — test `process_chat()`, `query_table()`, `query_students()` with role access, DB mock, CheckDB/Rollback
    - Create `information_portal/backend/tests/test_gemini_service.py` — test `ask_gemini()` prompt construction, API mock
    - _Requirements: 1.1, 2.2, 4.5, 4.6_

- [x] 8. Portal Backend route and DB tests
  - [x] 8.1 Write unit tests for chat route and db module
    - Create `information_portal/backend/tests/test_chat_route.py` — test `/chat` endpoint GET/POST, auth header parsing, missing message (400), guest role, error responses (500)
    - Create `information_portal/backend/tests/test_db.py` — test `get_db()` connection mock
    - CheckDB: Yes, Rollback: Yes for DB-touching paths
    - _Requirements: 1.1, 2.2, 4.7, 4.8_

- [x] 9. Checkpoint — Portal Backend tests
  - Ensure all Backend tests pass by running `pytest --cov=. --cov-report=term-missing` from `information_portal/backend/`. Ask the user if questions arise.

- [x] 10. Portal Frontend — install dependencies and configure Vitest
  - [x] 10.1 Install test dependencies and configure Vitest
    - Run `npm install --save-dev vitest @vitest/coverage-v8 @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom fast-check` in `information_portal/client/`
    - Create `information_portal/client/vitest.config.js` with: jsdom environment, setup file path, coverage provider v8, coverage thresholds (lines: 80%, branches: 70%, functions: 80%), coverage reporters (lcov, text)
    - Update `information_portal/client/package.json` `"test"` script to `"vitest --run --coverage"`
    - _Requirements: 1.1, 2.1, 2.3_

  - [x] 10.2 Create test setup file
    - Create `information_portal/client/src/__tests__/setup.js` with `@testing-library/jest-dom` matchers, `localStorage` mock, `afterEach` cleanup
    - _Requirements: 5.1_

- [x] 11. Portal Frontend hooks and context tests
  - [x] 11.1 Write unit tests for `useFetch` and `usePagination` hooks
    - Create `information_portal/client/src/__tests__/hooks/useFetch.test.jsx` — test loading/data/error states, refetch
    - Create `information_portal/client/src/__tests__/hooks/usePagination.test.jsx` — test page calculation, navigation, edge cases
    - Create `information_portal/client/src/__tests__/hooks/useAuth.test.jsx` — test context consumption
    - TC-PF-HOOK-NNN comment blocks
    - _Requirements: 1.1, 5.1, 5.2, 5.6_

  - [x] 11.2 Write property test for pagination totalPages (Property 13)
    - **Property 13: Pagination totalPages computation**
    - **Validates: Requirements 5.1**
    - Use fast-check to generate arrays and positive itemsPerPage, assert totalPages equals Math.ceil(n / itemsPerPage)

  - [x] 11.3 Write property test for pagination page clamping (Property 14)
    - **Property 14: Pagination page clamping**
    - **Validates: Requirements 5.2**
    - Use fast-check to generate arbitrary page numbers and assert currentPage is clamped to [1, totalPages]

  - [x] 11.4 Write property test for useFetch state transitions (Property 17)
    - **Property 17: useFetch state transitions**
    - **Validates: Requirements 5.6**
    - Use fast-check to generate data values, assert correct state transitions for resolve and reject paths

  - [x] 11.5 Write unit tests for `AuthContext`
    - Create `information_portal/client/src/__tests__/context/AuthContext.test.jsx` — test `AuthProvider` login/logout, localStorage persistence, role priority
    - TC-PF-CTX-NNN comment blocks
    - _Requirements: 1.1, 5.3, 5.4_

  - [x] 11.6 Write property test for auth login role tokens (Property 15)
    - **Property 15: Auth login stores correct role tokens**
    - **Validates: Requirements 5.3**
    - Use fast-check to generate token strings and role profiles, assert correct localStorage keys are set per role

  - [x] 11.7 Write property test for auth logout clears tokens (Property 16)
    - **Property 16: Auth logout clears all tokens**
    - **Validates: Requirements 5.4**
    - Use fast-check to generate initial auth states, assert logout removes all token keys from localStorage

- [x] 12. Portal Frontend component and admin tests
  - [x] 12.1 Write unit tests for UI components
    - Create `information_portal/client/src/__tests__/components/SearchBar.test.jsx` — render, input change
    - Create `information_portal/client/src/__tests__/components/Pagination.test.jsx` — page buttons, navigation, edge cases
    - Create `information_portal/client/src/__tests__/components/LoadingSpinner.test.jsx` — render
    - Create `information_portal/client/src/__tests__/components/ErrorState.test.jsx` — render with message
    - Create `information_portal/client/src/__tests__/components/ConfirmDialog.test.jsx` — confirm/cancel callbacks
    - TC-PF-COMP-NNN comment blocks
    - _Requirements: 1.1, 5.5_

  - [x] 12.2 Write unit tests for admin components
    - Create `information_portal/client/src/__tests__/admin/ProtectedRoute.test.jsx` — redirect logic based on auth state
    - Create `information_portal/client/src/__tests__/admin/AdminLogin.test.jsx` — form submission, error display
    - Mock `useNavigate` and `AuthContext` for routing tests
    - TC-PF-ADMIN-NNN comment blocks
    - _Requirements: 1.1, 5.7, 5.8_

- [x] 13. Checkpoint — Portal Frontend tests
  - Ensure all Frontend tests pass by running `npx vitest --run --coverage` from `information_portal/client/`. Ask the user if questions arise.

- [x] 14. Test Case ID validation and final wiring
  - [x] 14.1 Add Test Case ID format validation utility
    - Create a shared helper (or inline in each project's test setup) that validates all test case IDs match `TC-(CB|PB|PF)-[A-Z]+-\d{3}` pattern
    - _Requirements: 1.1_

  - [x] 14.2 Write property test for Test Case ID format (Property 1)
    - **Property 1: Test Case ID format validation**
    - **Validates: Requirements 1.1**
    - Use fast-check/hypothesis to generate ID strings and validate regex conformance

  - [x] 14.3 Write property test for database rollback (Property 2)
    - **Property 2: Database rollback restores state**
    - **Validates: Requirements 2.2**
    - Verify mock state before/after test teardown is identical across generated test sequences

- [x] 15. Final checkpoint — Ensure all tests pass
  - Run all three test suites and verify coverage thresholds are met. Ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation per project
- Property tests validate universal correctness properties from the design document (Properties 1–18)
- Unit tests validate specific examples, edge cases, and error conditions
- All test cases use structured TC-{PROJECT}-{MODULE}-{NNN} IDs with CheckDB/Rollback documentation
