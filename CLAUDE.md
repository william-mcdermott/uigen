# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # Install deps, generate Prisma client, run migrations
npm run dev            # Start dev server (Next.js + Turbopack) on :3000
npm run build          # Production build
npm run lint           # ESLint (next config)
npm test               # Run all tests (vitest)
npx vitest run src/lib/__tests__/file-system.test.ts  # Run a single test file
npm run db:reset       # Reset database (destructive)
```

The app runs without an `ANTHROPIC_API_KEY` — a `MockLanguageModel` returns static code instead.

## Architecture

**AI-powered React component generator** — users describe components in chat, Claude generates them via tool calls into a virtual filesystem, and they render live in an iframe preview.

### Core Data Flow

1. User sends prompt → `ChatContext` → `POST /api/chat` (streaming)
2. AI responds with `str_replace_editor` / `file_manager` tool calls → `FileSystemContext.handleToolCall()` updates the in-memory virtual filesystem
3. `PreviewFrame` detects changes → `jsx-transformer` converts JSX via Babel + builds ES module import maps (using `esm.sh` CDN) → renders in sandboxed iframe
4. On completion, `onFinish` serializes messages + filesystem → saves to Prisma/SQLite project

### Key Layers

- **`src/app/api/chat/route.ts`** — Streaming chat endpoint. Uses Vercel AI SDK's `streamText()` with Claude Haiku 4.5 (or mock). Tools are `str_replace_editor` and `file_manager`.
- **`src/lib/file-system.ts`** — In-memory virtual filesystem (Map-based tree). Serializable for persistence. No disk I/O.
- **`src/lib/transform/jsx-transformer.ts`** — Babel JSX→JS transform, import map generation, preview HTML assembly. Handles missing imports by creating placeholder modules.
- **`src/lib/provider.ts`** — `MockLanguageModel` that simulates a multi-step generation flow (creates component → enhances → creates App.jsx → summary).
- **`src/lib/contexts/`** — `FileSystemContext` (filesystem state + tool call handling) and `ChatContext` (AI chat via `useAIChat` hook).
- **`src/actions/`** — Server actions for project CRUD and auth (signUp/signIn/signOut). Projects store serialized messages + filesystem as JSON strings.
- **`src/components/preview/PreviewFrame.tsx`** — Iframe-based live preview. Looks for `/App.jsx` or `/App.tsx` as entry point.
- **`src/components/editor/`** — Monaco-based code editor + file tree.

### Auth

JWT in HttpOnly cookies (7-day expiry). Middleware protects `/api/projects` and `/api/filesystem`. Anonymous users' work is saved to sessionStorage and migrated to a real project on sign-up via `anon-work-tracker.ts`.

### Database

SQLite via Prisma. Two models: `User` (email/password) and `Project` (name, messages as JSON string, data as JSON string, optional userId). Prisma client generates to `src/generated/prisma/`.

## Path Aliases

`@/*` maps to `./src/*` (configured in tsconfig.json).

## UI

shadcn/ui (new-york style) with Radix primitives. Tailwind CSS v4. Components in `src/components/ui/`.
