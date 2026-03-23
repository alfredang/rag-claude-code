# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A full-stack RAG (Retrieval-Augmented Generation) chatbot for querying course materials. Python/FastAPI backend with ChromaDB vector storage, Claude Agent SDK for AI generation, and a vanilla JS frontend.

## Commands

```bash
# Install dependencies (requires uv package manager)
uv sync

# Run the application (starts backend on port 8000)
./run.sh
# Or manually:
cd backend && uv run uvicorn app:app --reload --port 8000

# Access points:
# Web UI: http://localhost:8000
# API docs: http://localhost:8000/docs
```

## Environment Setup

Requires Python 3.13+, `uv` package manager, and Claude Code CLI authenticated (for the Agent SDK). No Anthropic API key needed — the Agent SDK uses Claude Code's built-in OAuth token.

**Always use `uv` for package management** — never use `pip` directly. Use `uv sync` to install, `uv add` to add packages, `uv run` to execute.

## Architecture

**Backend** (`backend/`): FastAPI application with a modular RAG pipeline.

- `app.py` — FastAPI app with endpoints: `POST /api/query` (RAG query), `GET /api/courses` (stats). Loads documents from `../docs/` on startup. Serves frontend static files. The query endpoint runs RAG in a thread via `anyio.to_thread.run_sync` since the Agent SDK is async.
- `rag_system.py` — Orchestrator composing all components: document processing, vector search, AI generation, session management, and tool execution.
- `ai_generator.py` — Uses the **Claude Agent SDK** (`claude-agent-sdk`), not the Anthropic API directly. Each query spawns a Claude Code CLI session with a custom MCP server exposing the course search tool. Key settings: `permission_mode="bypassPermissions"`, `max_turns=20`, `allowed_tools=["mcp__courses__search_course_content"]`. Uses `anyio.from_thread.run` to bridge sync→async.
- `vector_store.py` — ChromaDB with two collections: `course_catalog` (metadata) and `course_content` (text chunks). Includes fuzzy course name resolution via vector search on the catalog collection.
- `document_processor.py` — Parses course transcript files with a specific format (Course Title/Link/Instructor headers, `Lesson N: Title` markers). Chunks text by sentences with configurable size (800 chars) and overlap (100 chars).
- `search_tools.py` — Abstract `Tool` interface + `CourseSearchTool` implementation. `ToolManager` registers tools and tracks sources for the UI. The MCP tool in `ai_generator.py` delegates to `ToolManager.execute_tool()`.
- `session_manager.py` — In-memory conversation history per session_id. Keeps last 2 exchanges (configurable via `MAX_HISTORY`).
- `config.py` — Central config dataclass. Key settings: embedding model (`all-MiniLM-L6-v2`), chunk size, max results (5).
- `models.py` — Pydantic models: `Course`, `Lesson`, `CourseChunk`.

**Frontend** (`frontend/`): Vanilla HTML/CSS/JS chat interface. Dark theme, responsive layout with sidebar (course list + suggested questions) and chat area. Uses `marked.js` for Markdown rendering. No build step.

**Docs** (`docs/`): Course transcript `.txt` files loaded into ChromaDB on startup.

## Data Flow

User query → `POST /api/query` → `RAGSystem.query()` → Agent SDK spawns Claude Code session → Claude decides whether to call MCP search tool → `CourseSearchTool` queries ChromaDB → results returned to Claude → Claude generates response → `ResultMessage.result` captured → session history updated → response with sources sent to frontend.

## Key Details

- **Auth**: The Agent SDK spawns a Claude Code CLI subprocess that uses your logged-in OAuth token. No `ANTHROPIC_API_KEY` needed.
- **MCP bridge**: `ai_generator.py` creates a custom MCP server via `create_sdk_mcp_server()` that wraps `CourseSearchTool`. Claude sees this as `mcp__courses__search_course_content`.
- ChromaDB data persists to `backend/chroma_db/` (gitignored). Deleting it forces re-indexing on next startup.
- Course documents use a specific text format with regex-parsed headers — see `document_processor.py` patterns.
- Frontend is served as static files by FastAPI from `../frontend` relative to the backend directory.
