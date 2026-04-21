# Requirements Document

## Introduction

This document defines the requirements for a comprehensive unit testing suite covering three projects in the workspace: a Node.js/Express Chatbot, a Python/Flask Information Portal Backend, and a React/Vite Information Portal Frontend. The suite must satisfy academic SQA standards including structured test case IDs, detailed comments, database verification (CheckDB), database rollback after tests, and full code coverage reporting. No test infrastructure currently exists in any project.

## Glossary

- **Test_Suite**: The complete collection of unit test scripts, configurations, and reports across all three projects
- **Chatbot_Project**: The Node.js/Express chatbot application located in `chatbot/`
- **Portal_Backend**: The Python/Flask information portal backend located in `information_portal/backend/`
- **Portal_Frontend**: The React/Vite information portal frontend located in `information_portal/client/`
- **Test_Case_ID**: A unique identifier assigned to each test case following the format `TC-{PROJECT}-{MODULE}-{NNN}` (e.g., TC-CB-NLP-001)
- **Jest**: The JavaScript testing framework used for the Chatbot_Project
- **Pytest**: The Python testing framework used for the Portal_Backend
- **Vitest**: The JavaScript testing framework used for the Portal_Frontend (compatible with Vite)
- **RTL**: React Testing Library, used alongside Vitest for rendering and testing React components
- **CheckDB**: A verification step that asserts the database state has been correctly changed or accessed after a database operation under test
- **Rollback**: A cleanup step that restores the database to its pre-test state after any test that modifies database records
- **Mock**: A simulated object or function that replaces a real dependency (e.g., database pool, external API) during testing
- **Code_Coverage**: A metric measuring the percentage of source code lines, branches, and functions exercised by the Test_Suite
- **EARS**: Easy Approach to Requirements Syntax, a pattern-based method for writing unambiguous requirements
- **NLP_Module**: The natural language processing module in the Chatbot_Project containing intent detection, entity extraction, and intent keyword configuration
- **RAG_Module**: 