# Service Agent (SA) — Intelligent Web

> **Source:** [github.com/felixboehm/intelligent-web](https://github.com/felixboehm/intelligent-web)

## Overview

The Service Agent (SA) is the core component of the **Intelligent Web** protocol — an open standard where AI-powered conversational agents replace traditional websites. Instead of navigating menus and pages, users talk to an AI that serves knowledge through multiple channels: browser chat, voice, and agent-to-agent API.

## Core Concepts

- **Service Agent (SA)** — A publicly accessible AI that replaces a website. Serves the same knowledge through browser chat, voice, and structured API.
- **User Agent (UA)** — A user's personal AI that remembers preferences and can interact with multiple SAs on their behalf.
- **Agent Name System (ANS)** — A DNS-like registry where SAs discover and register themselves.

## Key Principles

1. **Public by default** — Anyone can access an SA, just like a website
2. **Talk, don't navigate** — Text, speech, or structured requests
3. **Knowledge-bounded** — Answers only from configured knowledge base (no hallucinations)
4. **Self-learning** — Unanswered questions are tracked and escalated
5. **Multi-channel, one brain** — Browser, voice, and agent API share the same knowledge base
6. **Actionable** — SAs can take orders, book appointments, run transactions
7. **Discoverable** — Register in ANS for easy lookup
8. **Secure by default** — Ed25519 signed requests, verifiable identity

## Architecture

### Backend (`packages/sa/src/`)

| Component | Purpose |
|-----------|---------|
| `cli.ts` | Entry point — start server, keygen, manage gaps, adapt, identity |
| `server.ts` | Express app assembly |
| **Services** | |
| `knowledge.ts` | Markdown knowledge base loader with hot-reload and frontmatter |
| `llm.ts` | Claude CLI wrapper with streaming output |
| `conversation.ts` | Chat history management and token budgeting |
| `cache.ts` | LRU response caching with knowledge base invalidation |
| `gaps.ts` | Knowledge gap detection and notifications |
| `adaptation.ts` | Self-adaptation system (behavioral evolution) |
| `patterns.ts` | Interaction pattern analysis |
| `identity.ts` | Multimodal identity analysis from media files |
| `actions.ts` | Transaction/action handling |
| `security.ts` | Ed25519 request signing and verification |

### API Routes

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/chat` | POST | SSE streaming for browser chat |
| `/api/query` | POST | Text-in/text-out agent API |
| `/api/action` | POST | Structured action requests with payment |
| `/api/knowledge` | GET | Knowledge base retrieval |
| `/.well-known/sa.json` | GET | SA discovery metadata |
| `/api/config` | GET | Site configuration |
| `/health` | GET | Health check |

### Frontend (`packages/sa/public/`)

Vanilla HTML/CSS/JS (no framework). Features:
- Markdown-to-HTML renderer (`marked.js`)
- SSE client for real-time streaming
- Web Speech API for browser-based STT/TTS
- Dynamic surface UI that transforms based on response content

### Knowledge Base

Markdown files with YAML frontmatter, organized into **showcases** (concrete SA instances):

```
showcases/
├── intelligent-web/         # The Intelligent Web project as an SA
│   ├── _config.yml          # Site metadata, channels, security, actions
│   ├── CLAUDE.md            # LLM system instructions and personality
│   ├── *.md                 # Knowledge articles
│   ├── _sa/                 # Self-adaptation files (personality, behavior, patterns)
│   ├── _identity/           # Media files for identity analysis
│   ├── pages/               # Static pages with media
│   ├── gaps/                # Detected knowledge gaps
│   └── keys/                # Ed25519 keypair
└── coworking-nuernberg/     # German coworking space example
```

## Main Flows

### Browser Chat (Human → SA)

1. User types/speaks message in browser
2. Browser SSE client → `POST /api/chat`
3. LLM service loads Claude CLI with system instructions + knowledge base + conversation history
4. Claude streams response via stdout
5. SSE events streamed back: `token` (incremental chunks), `done` (metadata, suggestions, actions)
6. Frontend renders Markdown as dynamic HTML

### Agent API (AI → SA)

1. Another AI sends `POST /api/query` with plain text + optional `X-SA-Signature`
2. Server verifies signature, checks cache
3. If cache miss: LLM invocation
4. Plain text response returned with SA protocol headers (`X-SA-Signature`, `X-SA-Scope`, `X-SA-Confidence`, etc.)

### Knowledge Gap Detection

1. LLM response parser scans for gap markers
2. If gap detected: creates JSON entry in `gaps/`, notifies via configured channels (log, webhook, email)
3. CLI commands: `sa gaps` (list), `sa answer "Q" "A"` (resolve and generate article)

### Self-Adaptation

1. Tracks user interactions: messages, suggestion clicks, peak hours, CTR
2. Periodically regenerates `_sa/` files: `personality.md`, `behavior.md`, `learned-patterns.md`, `suggestions.md`
3. Three levels: **off**, **supervised** (requires CLI approval), **autonomous** (auto-apply within limits)

### Identity Ingest

1. Place media (logo, photos, brand docs) in `_identity/`
2. `sa identity analyze` sends media to Claude
3. Derives personality (tone, style, values) and theme (colors)
4. Written to `_sa/personality.md` and `_sa/theme.json`, applied to frontend and system prompt

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js 22+, TypeScript (strict, ES2022, NodeNext) |
| Server | Express 4.21+ with CORS, Helmet, rate-limiting |
| LLM | Claude CLI via `child_process.spawn()` |
| Knowledge | Markdown with YAML frontmatter (`js-yaml`) |
| Caching | LRU cache with configurable TTL |
| Frontend | Vanilla HTML/CSS/JS, `marked.js` |
| Voice | Web Speech API (browser STT/TTS) |
| Security | Ed25519 signing (`crypto` module) |
| Testing | Vitest + Supertest |
| CLI | Commander.js |

## Project Structure

```
intelligent-web/sa/
├── packages/sa/
│   ├── src/
│   │   ├── cli.ts
│   │   ├── server.ts
│   │   ├── config.ts
│   │   ├── routes/
│   │   ├── services/
│   │   ├── prompts/
│   │   ├── types/index.ts
│   │   └── middleware/
│   ├── public/
│   ├── content/
│   └── tests/
├── packages/ans/               # Agent Name System (separate service)
├── showcases/
├── docs/
├── development-plan.md
├── README.md
└── CLAUDE.md
```

## Implementation Status

**Completed (PRs 1–12):**
- SA Core: scaffolding, knowledge base, LLM integration, chat API, frontend UI
- Multi-channel: voice (Web Speech API), agent API (text in/out)
- Production: response caching, Ed25519 security, knowledge gaps
- Intelligence: self-adaptation (behavioral evolution), identity ingest (media → personality)

**In Progress / Planned (PRs 13–15):**
- Actions API (transactions, payments)
- Auto-ingest (URL/PDF crawling and ingestion)
- Marketing autonomy (social media, content generation)
- ANS service and SA↔ANS integration
