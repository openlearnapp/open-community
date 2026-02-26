# Open Community — Architecture

## Overview

Open Community combines existing open-source systems with new integration and community layers into an interconnected ecosystem.

```
┌─────────────────────────────────────────────────────────────┐
│                      USER / BROWSER                          │
│                                                              │
│              Decentralized Identity (GunDB SEA)              │
│              Portable profile, values, progress              │
└──────┬────────────────┬───────────────────┬─────────────────┘
       │                │                   │
       ▼                ▼                   ▼
┌────────────┐  ┌──────────────┐  ┌──────────────────────────┐
│ OPEN LEARN │  │   SERVICE    │  │     COMMUNITY LAYER      │
│            │─▶│   AGENT      │  │                          │
│ - Workshops│  │              │  │  - Values profiles       │
│ - Modules  │◀─│ - Knowledge  │  │  - Local matching        │
│ - Assess-  │  │ - Dialogue   │  │  - Events & meetups      │
│   ments    │  │ - Adaptation │  │  - Governance & decisions │
│ - Progress │  │ - Gaps       │  │  - Resource sharing      │
└────────────┘  └──────────────┘  └──────────────────────────┘
       │                │                   │
       └────────────────┼───────────────────┘
                        │
                        ▼
          ┌──────────────────────────┐
          │   AGENT NAME SYSTEM      │
          │   (ANS)                  │
          │                          │
          │  - Project registry      │
          │  - Cross-project         │
          │    discovery             │
          │  - Agent-to-agent        │
          │    communication         │
          └──────────────────────────┘
```

## Building Blocks

### Open Learn

A static Vue 3 single-page application for structured learning. Full details in [open-learn.md](open-learn.md).

**Role in Open Community:**
- Hosts workshop content (YAML lessons, modules, assessments, audio)
- Tracks user progress locally (browser localStorage)
- Provides the UI where users interact with content and — via integration — with the Service Agent

**Key capability:** The workshop system (`#/add?source=<url>`) allows any community project to publish content independently and have users import it. No central server required.

### Service Agent

An AI conversational agent that serves a knowledge base through multiple channels. Full details in [service-agent.md](service-agent.md).

**Role in Open Community:**
- Knows the full knowledge base of a community project
- Receives assessment results from Open Learn and generates personalized guidance
- Answers follow-up questions in dialogue
- Detects knowledge gaps and feeds them back to curators
- Adapts its behavior based on interaction patterns

**Key capability:** Each community project configures its own agent with a knowledge base (Markdown) and system prompt. No new code needed per project.

### Agent Name System (ANS)

A DNS-like registry where Service Agents register and discover each other. ANS is the backbone of the ecosystem.

**Role in Open Community:**
- Projects register their agents with metadata (name, description, categories, capabilities, location)
- Users or their agents can discover projects: "community gardens in Berlin" or "parenting support near me"
- Agents can communicate across project boundaries (e.g., referrals, shared modules)
- Enables the interconnected ecosystem — without ANS, projects would be isolated islands

### Decentralized Identity

Users authenticate with cryptographic keys rather than central accounts. GunDB SEA is a candidate technology (subject to change).

**Role in Open Community:**
- Users own their identity — no central authority, no email/password
- Values profile, progress, and module choices are portable across projects
- Selective sharing — users decide what's visible to whom
- Works for both hosted and self-hosted instances

## Integration: Open Learn ↔ Service Agent

### Workshop → Agent Configuration

A workshop can reference its Service Agent:

```yaml
# index.yaml
title: "My Community Project"
description: "..."
service_agent:
  endpoint: "https://agent.example.com/api"
  name: "Project Guide"
```

Workshops without a `service_agent` field work exactly as before — the integration is opt-in.

### Assessment → Agent Flow

```
User completes assessment in Open Learn
            │
            ▼
Open Learn collects answers as JSON
            │
            ▼
POST /api/assessment ─────────────────▶  Service Agent
{                                              │
  workshop: "project-id",                      │
  lesson: "module-name",                       ▼
  answers: [ ... ],              Agent analyzes input,
  user_context: { ... }         loads module knowledge,
}                               generates personalized response
            │                                  │
            ▼                                  ▼
Open Learn renders agent response     User receives personal
directly in the lesson                adaptation + can continue
(Markdown → HTML)                     in dialogue
```

### Follow-Up Dialogue

After the initial agent response, a chat interface appears within the lesson. Users can ask follow-up questions without leaving the learning context. The agent maintains session context for the duration of the interaction.

## Hosting Model

The platform supports two equally valid modes:

### Hosted

A central Open Community instance where non-technical communities create projects through a web interface. Content, agents, and community features are hosted for them. Projects automatically register with ANS and are discoverable.

### Self-Hosted

Communities run their own Open Learn instance, Service Agent, and optionally their own community features. They register with ANS and participate in the same ecosystem. A self-hosted project is no less discoverable or interconnected than a hosted one.

Both modes share: ANS discovery, decentralized identity, cross-project module references, and portable user profiles.

## Creating a Community Project

### 1. Workshop Content

YAML files defining your lessons and modules:

```
my-project-workshop/
├── index.yaml              # Workshop metadata + agent reference
├── 01-topic/
│   ├── lessons.yaml        # Lesson list
│   ├── 01-lesson/
│   │   ├── content.yaml    # Lesson content with assessments
│   │   └── audio/          # Optional audio files
│   └── ...
└── ...
```

### 2. Agent Knowledge Base

Markdown files with YAML frontmatter, organized by your project's domain:

```
my-project-knowledge/
├── theory/
│   └── *.md
├── modules/
│   └── *.md
├── experiences/            # Curated community contributions
│   └── *.md
└── context/                # Contextual adaptation hints
    └── *.md
```

### 3. Agent Configuration

```yaml
name: "My Project Guide"
project: "my-project"
knowledge_base:
  - path: "./knowledge/"
system_prompt: |
  You are a guide for [project description].
  You help people adapt modules to their context.
tone: "warm, open, non-prescriptive"
languages: [en, de]
```

### 4. ANS Registration

Register your agent with the Agent Name System so it's discoverable:

```yaml
name: "My Project"
description: "..."
categories: [community, education, ...]
location: "Berlin, Germany"     # Optional
endpoint: "https://agent.example.com"
capabilities: [chat, assessment, voice]
```

### 5. Community Features (Optional)

Enable local matching, events, governance, or resource sharing for your project's community. These grow with your needs.

## Technology Stack

| Component | Technology | Status |
|-----------|-----------|--------|
| Learning platform | Open Learn (Vue 3, Vite, YAML) | Existing |
| AI agent | Service Agent (Node.js, Express, Claude) | Existing |
| Agent registry | ANS (Agent Name System) | In development |
| Identity | Decentralized (GunDB SEA candidate) | To build |
| Workshop content | YAML files, hosted anywhere | Per project |
| Agent knowledge base | Markdown with frontmatter | Per project |
| Assessment → Agent bridge | New API in Open Learn + Agent endpoint | To build |
| Agent response rendering | New UI in Open Learn (Markdown in lesson) | To build |
| Community layer | Local matching, events, governance | To build |

## Privacy and Security

- **Decentralized identity** — No central user database. Cryptographic auth means no passwords to leak.
- **User-controlled data** — Assessment results, values profiles, and progress are owned by the user. Nothing is stored server-side without explicit consent.
- **Selective visibility** — Users choose what's visible: anonymous, group-only, or public.
- **No tracking** — No analytics, no engagement metrics, no data sold.
- **GDPR compliance** — A baseline requirement, not an afterthought.
