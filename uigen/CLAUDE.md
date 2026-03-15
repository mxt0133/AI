#![alt text](image.png)# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Run all tests
npm test

# Run a single test file
npx vitest run src/lib/__tests__/file-system.test.ts

# Reset database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Run a new migration
npx prisma migrate dev
```

Set `ANTHROPIC_API_KEY` in `.env` to use real AI generation. Without it, the app falls back to `MockLanguageModel` in `src/lib/provider.ts`, which returns static hardcoded components.

## Architecture

UIGen is a virtual IDE for AI-powered React component generation. There are no files written to disk — everything lives in an in-memory `VirtualFileSystem` that gets serialized to SQLite for authenticated users.

### Request Flow

1. User sends a chat message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. The current virtual file system is serialized and sent along with the messages
3. Claude responds with text + tool calls (`str_replace_editor`, `file_manager`)
4. The client-side `FileSystemContext` handles tool results and updates the virtual FS
5. `PreviewFrame` detects changes, runs Babel to transpile JSX, builds an ES module import map, and reloads an iframe
6. If authenticated, the project (messages + FS snapshot) is auto-saved to SQLite on stream completion

### Key Layers

**Virtual File System** (`src/lib/file-system.ts`)
`VirtualFileSystem` class — the single source of truth for generated files. Supports `createFile`, `readFile`, `updateFile`, `deleteFile`, `rename`, `replaceInFile`, `insertInFile`, and `serialize`/`deserialize`. Stored in `FileSystemContext`.

**AI Tool Implementations** (`src/lib/tools/`)
- `str-replace.ts` — handles `str_replace_editor` tool (create, view, str_replace, insert, undo_edit commands)
- `file-manager.ts` — handles `file_manager` tool (rename, delete commands)
These are called inside `FileSystemContext` when the AI stream emits tool calls.

**Preview Pipeline** (`src/lib/transform/jsx-transformer.ts`)
Transpiles all virtual JS/JSX/TS/TSX files with Babel standalone, creates blob URLs, builds an ES module import map (React/ReactDOM from esm.sh, local files as blob URLs, `@/` alias supported), then injects it into a full HTML document rendered in a sandboxed iframe. CSS files are collected and injected as a `<style>` tag.

**Contexts** (`src/lib/contexts/`)
- `FileSystemContext` — owns the `VirtualFileSystem` instance, handles tool call results, exposes file CRUD to components
- `ChatContext` — wraps Vercel AI SDK's `useChat`, sends the serialized FS with every message, tracks anonymous work

**AI Provider** (`src/lib/provider.ts`)
`getLanguageModel()` returns `anthropic("claude-haiku-4-5")` when `ANTHROPIC_API_KEY` is set, otherwise `MockLanguageModel`. The mock simulates a 4-step tool-calling sequence and is keyed off counting `tool` messages to determine which step it's on.

**System Prompt** (`src/lib/prompts/generation.tsx`)
Instructs the AI to: use React + Tailwind CSS only, start every new project with `/App.jsx`, use `@/` for local imports, avoid hardcoded CSS, keep responses brief.

**Auth** (`src/lib/auth.ts`, `src/actions/index.ts`)
JWT sessions via `jose`, stored in httpOnly cookies (7-day expiry). Passwords hashed with bcrypt. `getSession()` / `createSession()` / `deleteSession()` are the primitives. Middleware at `src/middleware.ts` protects `/api/projects` and `/api/filesystem`.

**Database** (`prisma/schema.prisma`)
SQLite. Two models: `User` (email + hashed password) and `Project` (stores `messages` and `data` as serialized JSON strings, optional `userId` FK). Anonymous users have no `userId`.
