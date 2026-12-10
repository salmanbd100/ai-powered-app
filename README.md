# Ask Salman — AI Portfolio Chatbot

An AI "digital twin" of me, built so recruiters and hiring managers can ask about my experience, skills and availability in plain language and get an answer in seconds — instead of scanning a CV.

**Live demo:** [ai-powered-app-client.vercel.app](https://ai-powered-app-client.vercel.app/)

> Try: _"How do you use AI agents day to day?"_ or _"Why Forward Deployed Engineering?"_

---

## Why I built it

I wanted a project that shows how I work end to end, not just a UI: a typed React frontend, a validated API, LLM integration with prompt design and guard rails, and a production deployment on Vercel. It is also genuinely useful — it is the chat linked from my portfolio.

## Features

- **Answers in first person as me**, grounded in a curated persona prompt (roles, dates, metrics, contact links)
- **Guard rails against hallucination** — the prompt forbids inventing employers, dates or achievements and steers off-topic questions back to work
- **Multi-turn memory** — follow-up questions keep context within a conversation
- **Markdown replies** (lists, bold, links) rendered with GitHub-flavoured Markdown
- **Polished chat UX** — suggested starter questions, typing indicator, auto-growing input, character limit, copy-to-clipboard, "new chat" reset, dismissible errors, subtle sound cues
- **Input validation on both sides** — `react-hook-form` on the client, `zod` on the server (1–1000 chars, UUID conversation ID)

## Tech stack

| Layer      | Technology                                                              |
| ---------- | ----------------------------------------------------------------------- |
| Frontend   | React 19, TypeScript, Vite, Tailwind CSS v4, shadcn/ui, react-hook-form |
| Backend    | Express 5 on Bun, TypeScript, Zod                                       |
| AI         | OpenAI Responses API (`gpt-4.1-mini`, configurable via `OPENAI_MODEL`)  |
| Tooling    | Bun workspaces (monorepo), Prettier, Husky + lint-staged, ESLint        |
| Deployment | Vercel — static CDN for the client, serverless function for the API     |

## How it works

```
Browser (React)
   │  POST /api/chat { prompt, conversationId }
   ▼
Express controller ── zod validation
   ▼
Chat service ── OpenAI Responses API
   │   instructions: persona prompt
   │   previous_response_id: last reply in this conversation
   ▼
Conversation repository ── maps conversationId → last response ID
```

- The client generates a `conversationId` (UUID) per chat session.
- Instead of resending the whole history on every turn, the server passes OpenAI's `previous_response_id`, so the model threads the conversation server-side — smaller request payloads.
- The server follows a **controller → service → repository** layering, so the in-memory store can be swapped for a database without touching the API or AI code.

### Deployment

The Express app lives in its own workspace package, which Vercel cannot resolve at runtime. The build step pre-bundles the whole server into a single file (`bun build --target node` → `api/lib/server.js`), and a thin, git-tracked `api/index.ts` re-exports it so Vercel detects the function. `/api/*` is rewritten to that function; everything else is served from the static client build. Full write-up in [`documents/deployment.md`](documents/deployment.md).

## Project structure

```
ai-powered-app/
├── packages/
│   ├── client/                 # React frontend
│   │   └── src/
│   │       ├── components/chat # ChatBot, ChatMessages, ChatInput, TypingIndicator
│   │       ├── hooks/useChat.ts
│   │       └── api/chat.api.ts
│   └── server/                 # Express API
│       ├── controllers/        # Request validation and HTTP responses
│       ├── services/           # OpenAI integration
│       ├── repositories/       # Conversation state
│       └── prompts/persona.ts  # System prompt
├── api/index.ts                # Vercel serverless entry point
├── documents/deployment.md
└── vercel.json
```

## Running locally

**Prerequisites:** [Bun](https://bun.sh) and an OpenAI API key.

```bash
bun install
cp packages/server/.env.example packages/server/.env   # then set OPENAI_API_KEY
bun run dev
```

This starts both apps: the client on `http://localhost:5173` and the API on `http://localhost:3000`.

| Variable         | Required | Description                  |
| ---------------- | -------- | ---------------------------- |
| `OPENAI_API_KEY` | Yes      | OpenAI API key               |
| `OPENAI_MODEL`   | No       | Defaults to `gpt-4.1-mini`   |
| `PORT`           | No       | API port, defaults to `3000` |

## Roadmap

- Persist conversations in MySQL via Prisma (schema scaffolded) — the current store is in memory, so context resets when a serverless instance is recycled
- Stream responses token by token
- Rate limiting on `/api/chat`
- Tests for the controller and service layers

## About me

I'm **Salman Rahman**, a Senior Software Engineer focused on agentic AI development and Forward Deployed Engineering, with 9+ years of experience. I'm currently at Cefalo working with Norwegian clients.

[Website](https://www.salmanrahman.com) · [LinkedIn](https://www.linkedin.com/in/salmanbd/) · [GitHub](https://github.com/salmanbd100) · [Email](mailto:salman.bd100@gmail.com)
