# Open Learn

> **Source:** [github.com/felixboehm/open-learn](https://github.com/felixboehm/open-learn)

## Overview

Open Learn is a modern, static single-page web application built with Vue 3 that enables flexible, topic-based learning through practical example-driven lessons. It's a general-purpose educational platform supporting any learning subject — from languages to mathematics, theory content, and professional certifications.

The app is fully static (deploys to GitHub Pages), stores all user data in the browser, and supports importing external workshop content from any URL or IPFS source.

## Core Features

- **Multi-language interface** — Lessons taught in any interface language
- **Audio pronunciation** — Pre-recorded MP3 playback with variable speed
- **Progress tracking** — Mark vocabulary items as learned, stored in localStorage
- **Assessment system** — QA, text input, multiple-choice, and single-select quiz types
- **Workshop system** — Import external content packs via URL
- **Coach/teacher integration** — Forward assessment answers to coaching APIs
- **Dark mode** — Toggle with Tailwind CSS dark classes
- **Shareable URLs** — Share workshops with `#/add?source=` links
- **Export/import** — Per-topic progress data as JSON

## Architecture

### Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | Vue 3.4+ (Composition API, `<script setup>`) |
| Routing | Vue Router 4.6+ (hash-based for GitHub Pages) |
| Build | Vite 5.0 |
| Styling | Tailwind CSS 3.4 with dark mode |
| Data Format | YAML (parsed at runtime with `js-yaml`) |
| Markdown | `marked` 17.0 for section explanations |
| Package Manager | pnpm 10.10.0 |
| Testing | Vitest (unit), Playwright (E2E) |
| Deployment | GitHub Actions → GitHub Pages |

### Project Structure

```
open-learn/
├── src/
│   ├── main.js                    # Entry point, initializes settings/progress/assessments
│   ├── App.vue                    # Root component with navigation header
│   ├── router/index.js            # Vue Router (6 routes, hash-based)
│   ├── views/
│   │   ├── Home.vue               # Language & topic selection
│   │   ├── LessonsOverview.vue    # Lessons grid with progress indicators
│   │   ├── LessonDetail.vue       # Lesson viewer with audio & assessments
│   │   ├── LearningItems.vue      # Progress browser for vocabulary items
│   │   ├── Settings.vue           # Settings panel
│   │   └── AddSource.vue          # Workshop import UI
│   ├── composables/
│   │   ├── useLessons.js          # YAML loading, remote source management
│   │   ├── useSettings.js         # Settings persistence (singleton)
│   │   ├── useProgress.js         # Progress tracking (singleton)
│   │   ├── useAudio.js            # Audio playback (Web Audio API)
│   │   └── useAssessments.js      # Quiz answer storage & coach forwarding
│   └── utils/formatters.js        # Display name formatting
├── public/lessons/                # YAML content (deployed as-is)
│   ├── index.yaml                 # Available interface languages
│   ├── deutsch/                   # German interface
│   │   ├── topics.yaml            # Available topics
│   │   └── portugiesisch/         # Portuguese lessons
│   │       ├── lessons.yaml       # Lesson folder names
│   │       └── 01-essential-verbs/
│   │           ├── content.yaml   # Lesson content
│   │           └── audio/         # MP3 files
│   └── english/                   # English interface
├── tests/
├── docs/
├── .github/workflows/
│   ├── static.yml                 # Deploy to GitHub Pages on push to main
│   └── pr-checks.yml              # PR validation
└── package.json
```

### Routing

| Route | View | Purpose |
|-------|------|---------|
| `#/` | Home | Language & topic selection |
| `#/:learning/:teaching/lessons` | LessonsOverview | Lessons grid |
| `#/:learning/:teaching/lesson/:number` | LessonDetail | Single lesson with audio/assessments |
| `#/:learning/:teaching/items/:number?` | LearningItems | Vocabulary progress browser |
| `#/settings` | Settings | Settings & data export/import |
| `#/add` | AddSource | Workshop import via URL |

## Content Model

### Three-Level Hierarchy

```
lessons/<interface-language>/<topic>/<lesson-folder>/content.yaml
```

Example: `lessons/deutsch/portugiesisch/01-essential-verbs/content.yaml`

### Lesson YAML Schema

```yaml
number: 1
title: "Basic Verbs"
description: "Essential verbs for conversation"
sections:
  - title: "Ser (To Be)"
    explanation: |
      **Markdown-formatted** explanation text
    video: "https://youtube.com/embed/..."     # Optional
    examples:
      - q: "Eu sou professor"
        a: "I am a teacher"
        type: "qa"                              # Default: show answer
        labels: ["Present", "1st Person"]       # Optional grammar labels
        rel:                                    # Related vocabulary items
          - ["sou", "am", "ser - to be"]
          - ["professor", "teacher", "noun"]

      - q: "What is 2+2?"
        a: "4"
        type: "input"                           # Text input assessment

      - q: "Choose the correct form"
        type: "multiple-choice"
        options:
          - ["sou", "correct"]
          - ["são", "incorrect"]
```

## Key Composables

### `useLessons.js` — Content Management
- Loads YAML dynamically at runtime (no build-time processing)
- Supports local files and remote HTTP/IPFS sources
- External workshop sources stored in localStorage
- Functions: `loadAvailableContent()`, `loadTopicsForLanguage()`, `loadLessonsForTopic()`, `loadLesson()`, `addContentSource()`, `removeContentSource()`, `getShareUrl()`

### `useSettings.js` — Settings (Singleton)
Persisted to localStorage:
- `showAnswers` — toggle Q&A translations
- `darkMode` — dark/light theme
- `audioSpeed` — 0.6x / 0.8x / 1.0x
- `readAnswers` — include translations in audio
- `hideLearnedExamples` — filter learned items
- `coachConsent` — allow sending answers to coach
- `coachIdentifier` — optional user email/name

### `useProgress.js` — Progress Tracking (Singleton)
- Tracks learned items per topic: `{ "learning:teaching": { "itemId": true } }`
- Functions: `toggleItemLearned()`, `isItemLearned()`, `areAllItemsLearned()`, `getProgress()`, `mergeProgress()`

### `useAudio.js` — Audio Playback
- Builds reading queue from lesson content
- Pre-loads MP3 files
- Variable speed, Media Session API for lock screen controls
- Supports local and remote audio sources

### `useAssessments.js` — Quiz Management
- Stores answers per lesson & example in localStorage
- Assessment types: QA, input, multiple-choice, single-select
- Coach API forwarding with batch queue and `sendBeacon` fallback
- Auto-submit on interaction

## Design Patterns

- **Singleton composables** — `useSettings`, `useProgress`, `useAssessments` use module-level reactive state shared across components
- **Composition API** — All components use `<script setup>` with composables
- **Hash-based routing** — Enables GitHub Pages deployment without server rewrites
- **Dynamic content loading** — YAML parsed at runtime, no build step for content
- **Progressive enhancement** — Works with or without audio, assessments, etc.

## Workshop System

External workshops can be hosted anywhere (GitHub Pages, IPFS, custom servers) and imported by users via URL. Each workshop provides its own content, audio, and assessments. Shareable via `#/add?source=<encoded-url>` links.
