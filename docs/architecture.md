# Open Community — Architecture

## Overview

Open Community combines two existing open-source systems and defines the integration layer between them.

```
┌─────────────────────────────────────────────────────────┐
│                    USER / BROWSER                        │
└──────────────┬────────────────────────┬─────────────────┘
               │                        │
               ▼                        ▼
┌──────────────────────┐    ┌───────────────────────────┐
│     OPEN LEARN       │    │     SERVICE AGENT         │
│  (Content & Learning │───▶│  (AI Coach & Backend)     │
│   Platform)          │    │                           │
│                      │◀───│                           │
│  - Workshops/Lessons │    │  - Knowledge base         │
│  - Module catalog    │    │  - Personalized guidance  │
│  - Assessments       │    │  - Module adaptation      │
│  - Progress tracking │    │  - Gap detection          │
└──────────────────────┘    └───────────────────────────┘
               │                        │
               └────────────┬───────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │   COMMUNITY LAYER      │
               │   (to be defined)      │
               │                        │
               │  - Groups              │
               │  - Local circles       │
               │  - Values profiles     │
               └────────────────────────┘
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

## Integration: Open Learn ↔ Service Agent

The core of Open Community is the bridge between structured learning and AI dialogue.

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

## Creating a Community Project

To build a project on Open Community, you need:

### 1. Workshop Content

YAML files defining your lessons and modules, hosted anywhere (GitHub Pages, IPFS, custom server):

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

### 4. Community Layer (Optional)

The community/connection layer is still evolving. Current options under consideration:
- Integration with existing platforms (Discourse, Matrix, Mobilizon)
- Lightweight custom solution for values-based matching
- Phased approach starting with simple group communication

## Technology Stack

| Component | Technology | Status |
|-----------|-----------|--------|
| Learning platform | Open Learn (Vue 3, Vite, YAML) | Existing |
| AI agent | Service Agent (Node.js, Express, Claude) | Existing |
| Workshop content | YAML files, hosted anywhere | Per project |
| Agent knowledge base | Markdown with frontmatter | Per project |
| Assessment → Agent bridge | New API in Open Learn + Agent endpoint | To build |
| Agent response rendering | New UI in Open Learn (Markdown in lesson) | To build |
| Community layer | TBD | Concept phase |

## Privacy and Security

- Assessment results are not stored beyond the active session unless the user explicitly opts in
- The agent processes no identifying data unless provided by the user
- The community layer must support multiple levels of visibility (anonymous / group-only / public)
- GDPR compliance is a baseline requirement
