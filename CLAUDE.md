# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # First-time setup: install deps, generate Prisma client, run migrations
npm run dev            # Dev server with Turbopack at http://localhost:3000
npm run build          # Production build
npm run lint           # ESLint (Next.js config)
npm test               # Run all tests (Vitest)
npx vitest run src/components/chat/__tests__/MessageList.test.tsx  # Run a single test file
npm run db:reset       # Reset database and rerun migrations
npx prisma generate    # Regenerate Prisma client after schema changes
npx prisma migrate dev # Create/apply new migration
```

## Architecture

**UIGen** is an AI-powered React component generator. Users describe components in natural language via a chat interface; Claude generates the code in real-time with a live preview.

### Tech Stack
- **Frontend**: React 19, Next.js 15 (App Router), TypeScript, Tailwind CSS v4, shadcn/ui
- **AI**: Anthropic Claude (claude-haiku-4-5) via Vercel AI SDK with SSE streaming
- **Database**: SQLite via Prisma ORM
- **Auth**: JWT sessions (jose) with bcrypt, stored in HTTP-only cookies
- **Editor**: Monaco Editor for code display
- **Testing**: Vitest + Testing Library (jsdom environment)

### Key Architectural Patterns

**Streaming AI chat with tool use**: The chat API route (`src/app/api/chat/route.ts`) streams Claude responses using the Vercel AI SDK. Claude calls tools (`str_replace_editor`, `file_manager`) to create/edit files in a virtual file system. After streaming completes, the project is persisted to the database.

**Virtual File System**: `src/lib/file-system.ts` implements an in-memory VFS (no disk writes). It's serialized as JSON and stored in the Project model's `data` field. The `FileSystemContext` provides React state management around it.

**Mock Provider fallback**: When `ANTHROPIC_API_KEY` is not set, `src/lib/provider.ts` returns a mock language model that generates a static counter component instead of calling the API.

**Anonymous + authenticated usage**: Projects work without auth (anonymous). Authenticated users get project persistence and listing. Auth is JWT-based with middleware protection on select routes.

### Layout

| Path | Purpose |
|------|---------|
| `src/app/` | Next.js pages and API routes |
| `src/app/api/chat/route.ts` | Streaming chat endpoint (core AI integration) |
| `src/app/main-content.tsx` | Main split-panel UI (chat + preview/editor) |
| `src/components/chat/` | Chat interface components |
| `src/components/editor/` | Monaco code editor + file tree |
| `src/components/preview/` | Live component preview (Babel JSX transform) |
| `src/components/ui/` | shadcn/ui primitives |
| `src/lib/contexts/` | ChatContext, FileSystemContext |
| `src/lib/tools/` | AI tool definitions (str-replace, file-manager) |
| `src/lib/prompts/generation.tsx` | System prompt for component generation |
| `src/lib/transform/` | Babel-based JSX transformer for preview |
| `src/actions/` | Server actions (auth, project CRUD) |
| `prisma/schema.prisma` | Database schema (User, Project models) |

### Path Aliases
`@/*` maps to `./src/*` (configured in tsconfig.json).

### Database
SQLite with two models: `User` (email/password auth) and `Project` (stores serialized chat messages and virtual file system as JSON strings). Anonymous projects have `userId: null`.
