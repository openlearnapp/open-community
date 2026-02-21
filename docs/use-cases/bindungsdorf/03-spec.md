# Konzept-Spec: Open Learn × Service Agents
## Anforderungen für eine integrierte Community-Lernplattform

> **Kontext:** Das Bindungsdorf-Projekt ist der erste Anwendungsfall einer Architektur, die Open Learn und Service Agents verbindet. Diese Spec beschreibt, was beide Projekte brauchen, damit diese Integration funktioniert – und so gestaltet ist, dass zukünftig beliebige Community-Projekte dieselbe Infrastruktur nutzen können.

---

## 1. Open Learn – Anforderungen

### 1.1 Workshop-System: Externe Projekte vollständig unterstützen

Das bestehende Workshop-System (`#/add?source=<yaml-url>`) ist der richtige Ansatz. Es muss erweitert werden, damit externe Projekte wie das Bindungsdorf alle notwendigen Features nutzen können.

**Anforderungen:**

- **Workshop-Metadaten erweitern:** Ein Workshop muss einen zugeordneten Serviceagenten referenzieren können.
  ```yaml
  # index.yaml – Erweiterung
  title: "Das Bindungsdorf"
  description: "Rituale, Traditionen und Gemeinschaft neu gestalten"
  service_agent:
    endpoint: "https://agent.bindungsdorf.de/api"
    name: "Bindungsdorf Begleitung"
  community:
    enabled: true
    platform_url: "https://community.bindungsdorf.de"  # optional
  ```

- **Modulkatalog-Darstellung:** Neben klassischen Lektionen (Lerninhalt) soll ein Workshop auch Lektionen im "Modul-Modus" anbieten können – mit anderem Layout, das Anpassungsmöglichkeiten und Umsetzungsideen in den Vordergrund stellt.

- **Bewertung und Auswahl:** Nutzer können Module als "für mich interessant" oder "in meinem Leben aktiv" markieren. Diese Auswahl wird lokal gespeichert (LocalStorage) und kann optional an den Serviceagenten übermittelt werden.

---

### 1.2 Assessment-System: Strukturierter Output für Serviceagenten

**Aktueller Stand:** Assessment-Ergebnisse können per E-Mail versendet werden.

**Ziel:** Assessment-Ergebnisse können direkt als strukturierten JSON-Payload an einen konfigurierten Serviceagenten-Endpoint gesendet werden.

**Anforderungen:**

- **Neuer Assessment-Output-Kanal:** Neben "per E-Mail senden" gibt es "an Serviceagenten senden", wenn ein Workshop einen Agenten konfiguriert hat.

- **Standardisiertes Payload-Format:**
  ```json
  {
    "version": "1.0",
    "workshop": "bindungsdorf",
    "lesson": "module-nachbarschaftstisch",
    "timestamp": "2026-02-21T10:30:00Z",
    "session_id": "anon-uuid-hier",
    "answers": [
      {
        "question_id": "q1",
        "type": "choice",
        "question": "Wie oft könntest du dir gemeinsame Mahlzeiten vorstellen?",
        "answer": "monatlich"
      },
      {
        "question_id": "q2",
        "type": "scale",
        "question": "Spontaneität vs. Struktur",
        "answer": 3,
        "scale_max": 5
      },
      {
        "question_id": "q3",
        "type": "text",
        "question": "Was wäre deine größte Hürde?",
        "answer": "Ich kenne meine Nachbarn kaum."
      }
    ],
    "user_context": {
      "selected_modules": ["nachbarschaftstisch", "schwellenmoment"],
      "language": "de"
    }
  }
  ```

- **Antwort-Rendering:** Open Learn empfängt die Antwort des Agenten (Text/Markdown) und zeigt sie direkt in der Lektion an – als persönliche Umsetzungsskizze unterhalb des Assessments.

- **Fortsetzungsdialog:** Nach der ersten Antwort des Agenten soll ein einfaches Chat-Feld in der Lektion erscheinen, das weitere Fragen an den Agenten erlaubt. Dieser Dialog bleibt in der Lektion kontextuell verankert.

  ```
  ┌─────────────────────────────────────────┐
  │  📋 Deine Antworten wurden ausgewertet  │
  │                                         │
  │  [Antwort des Agenten als Markdown]     │
  │                                         │
  │  ─────────────────────────────────────  │
  │  💬 Frage stellen oder anpassen...      │
  │  ┌─────────────────────────────────┐    │
  │  │                                 │    │
  │  └─────────────────────────────────┘    │
  │  [Senden]                               │
  └─────────────────────────────────────────┘
  ```

- **Datenschutz:** Es werden keine persönlichen Identifikatoren übertragen, sofern der Nutzer das nicht explizit erlaubt. Die Session-ID ist anonym und wird nicht persistent gespeichert.

---

### 1.3 Fortschritt und Modulprofil

**Anforderungen:**

- **Erweiterter Fortschritt:** Neben "abgeschlossen / nicht abgeschlossen" kann eine Lektion den Status "in meinem Leben aktiv" erhalten. Dieser Status ist für Module besonders relevant.

- **Mein Profil-Seite:** Eine neue Seite im Workshop, die alle gewählten und aktiven Module des Nutzers zusammenfasst – als Übersicht des eigenen Lebensmodells. Diese Seite kann exportiert oder geteilt werden (optional, mit Zustimmung des Nutzers).

- **Profil-Export für Gemeinschaftsplattform:** Das Modulprofil kann als strukturierter Link oder Token exportiert werden, um sich auf einer Gemeinschaftsplattform zu registrieren oder zu identifizieren – ohne dass Open Learn selbst Nutzerkonten verwalten muss.

---

### 1.4 Technische Rahmenbedingungen

- Alle neuen Features müssen rückwärtskompatibel sein – bestehende Workshops dürfen nicht brechen
- Service-Agent-Integration ist optional per Workshop-Konfiguration; Workshops ohne Agent funktionieren wie bisher
- Das Assessment-Payload-Format ist als offener Standard zu dokumentieren, damit andere Projekte es implementieren können
- Neue Abhängigkeiten minimal halten – das Static-First-Prinzip von Open Learn bleibt erhalten

---

## 2. Service Agents – Anforderungen

### 2.1 Workshop-Integration als Konfigurationsprinzip

Ein Serviceagent soll für ein bestimmtes Wissensprojekt (z.B. Bindungsdorf) konfigurierbar sein, ohne dass neue Agenten-Software entwickelt werden muss. Die Konfiguration definiert die Wissensbasis und das Verhalten.

**Anforderungen:**

- **Projekt-Konfigurationsdatei:**
  ```yaml
  # agent-config.yaml
  name: "Bindungsdorf Begleitung"
  project: "bindungsdorf"
  knowledge_base:
    - path: "./knowledge/theorie/"
    - path: "./knowledge/module/"
    - path: "./knowledge/erfahrungen/"
  system_prompt: |
    Du begleitest Menschen dabei, Rituale, Traditionen und 
    Gemeinschaft für ihr Leben neu zu gestalten. Du kennst 
    den Modulkatalog des Bindungsdorf-Projekts und hilfst, 
    Module individuell anzupassen. Du bist kein Therapeut 
    und gibst keine Diagnosen. Du bist ein Begleiter.
  tone: "warm, offen, nicht belehrend"
  languages: [de, en]
  ```

- **Wissensbasis-Format:** Markdown-Dokumente mit YAML-Frontmatter als primäres Format, da dies sowohl menschenlesbar als auch maschinell verarbeitbar ist.
  ```markdown
  ---
  id: modul-nachbarschaftstisch
  type: modul
  funktion: Gemeinsames Essen außerhalb der Kernfamilie etablieren
  tags: [gemeinschaft, niedrigschwellig, essen, nachbarschaft]
  ---
  # Der Nachbarschaftstisch
  
  ## Funktion
  ...
  
  ## Historisches Vorbild
  ...
  
  ## Moderne Varianten
  ...
  ```

---

### 2.2 Assessment-Endpoint

Der Agent stellt einen standardisierten HTTP-Endpoint bereit, der das Open-Learn-Payload empfängt und verarbeitet.

**Anforderungen:**

- **Endpoint:** `POST /api/assessment`
- **Input:** Standardisiertes Open-Learn-Payload (siehe Abschnitt 1.2)
- **Output:**
  ```json
  {
    "session_id": "anon-uuid-hier",
    "response": "Markdown-formatierte persönliche Umsetzungsskizze...",
    "suggested_modules": ["ältestenmodell", "saisonale-anker"],
    "follow_up_questions": [
      "Hast du bereits Nachbarn, mit denen du das ausprobieren könntest?",
      "Wäre ein fester Wochentag oder ein monatlicher Termin realistischer?"
    ]
  }
  ```

- **Session-Management:** Der Agent hält eine anonyme Session aufrecht, solange der Nutzer im Dialog ist. Nach Ablauf (z.B. 2 Stunden Inaktivität) verfällt die Session.

- **Folgedialog-Endpoint:** `POST /api/chat` für Folgefragen innerhalb einer Session.
  ```json
  // Input
  { "session_id": "anon-uuid", "message": "Wie fange ich an, wenn ich niemanden kenne?" }
  
  // Output
  { "response": "Markdown-Antwort..." }
  ```

---

### 2.3 Wissensbasis-Management

**Anforderungen:**

- **Modulares Laden:** Die Wissensbasis wird beim Start des Agenten geladen und gecacht. Bei Änderungen (neue Community-Erfahrungen, überarbeitete Module) kann die Wissensbasis neu geladen werden, ohne den Agenten neu zu starten.

- **Community-Feedback-Integration:** Der Agent kann strukturierte Erfahrungsberichte von Nutzern entgegennehmen und als Kandidaten für die Wissensbasis markieren. Ein Kurator (Mensch) prüft und gibt diese frei, bevor sie in die aktive Wissensbasis eingehen.
  ```
  POST /api/feedback
  {
    "module": "nachbarschaftstisch",
    "experience": "Wir haben angefangen mit einem monatlichen...",
    "outcome": "positiv",
    "context": "urban, säkular, 4 Haushalte"
  }
  ```

- **Mehrsprachigkeit:** Die Wissensbasis und die Agent-Antworten sollen mehrsprachig sein. Mindestanforderung: Deutsch und Englisch.

---

### 2.4 Sicherheit und Rate Limiting

- Endpoint ist offen für anonyme Anfragen, aber mit Rate Limiting gegen Missbrauch
- Kein Speichern von Nutzerantworten über die Session hinaus (sofern nicht explizit gewünscht)
- CORS-Konfiguration erlaubt Anfragen von konfigurierten Open-Learn-Domains
- Keine Weitergabe von Daten an Dritte

---

## 3. Offene Themen: Säule 3 – Gemeinschaftsplattform

Die Gemeinschaftsebene ist noch nicht spezifiziert. Folgende Anforderungen sind bereits klar:

### 3.1 Was die Gemeinschaftsplattform leisten muss

- Nutzer können ihr Modulprofil (aus Open Learn) importieren oder manuell erstellen
- Nutzer können thematischen Gruppen beitreten (rund um Module oder Themen)
- Nutzer können ihre Nähe zu einer Region angeben (grob, keine präzisen Standortdaten)
- Lokale Kreise werden sichtbar: Menschen in ähnlicher Region mit ähnlichem Profil
- Bestehende Gemeinschaften können Einladungen veröffentlichen
- Datenschutz: Verschiedene Grade der Sichtbarkeit (anonym / nur Gruppe / öffentlich)

### 3.2 Was noch entschieden werden muss

- Eigenentwicklung vs. Nutzung bestehender Open-Source-Plattformen (Discourse, Mobilizon, Matrix)
- Ob und wie der Serviceagent in der Gemeinschaftsebene aktiv ist (z.B. als Moderator oder Verbindungshelfer)
- Minimum Viable Version der Gemeinschaftsebene für erste Erprobung
- Umgang mit Missbrauch, Sektenbildung oder kommerzieller Unterwanderung
- Vertrauensaufbau zwischen Menschen, die sich digital gefunden haben

### 3.3 Empfehlung: Schrittweise Entwicklung

Die Gemeinschaftsebene sollte nicht von Anfang an vollständig entwickelt werden. Empfehlung:

**Phase 1 (MVP):** Einfache Gruppen-Mailingliste oder geschlossenes Forum (z.B. Discourse-Instanz). Nutzer melden sich manuell an und teilen ihr Modulprofil als Text. Kein technisches Matching.

**Phase 2:** Integration mit Open Learn Modulprofil. Halbautomatisches Matching basierend auf Modulauswahl und Region.

**Phase 3:** Vollständige Gemeinschaftsplattform mit lokalem Kartenblick, Einladungssystem und Agent-Unterstützung.

---

## 4. Meilensteine

| Meilenstein | Beschreibung | Abhängigkeiten |
|---|---|---|
| M1 | Bindungsdorf-Workshop-Inhalte (YAML) erstellt | – |
| M2 | Open Learn: Assessment → Agent Endpoint (POST) | M1 |
| M3 | Service Agent: Bindungsdorf-Konfiguration + Wissensbasis | M1 |
| M4 | Open Learn: Antwort-Rendering + Folgedialog in Lektion | M2, M3 |
| M5 | Open Learn: Modulprofil-Seite + Export | – |
| M6 | Gemeinschaftsplattform MVP | M5 |
| M7 | Community-Feedback-Integration (Agent lernt) | M3, M6 |

---

## 5. Dieses Spec als Vorlage

Diese Spec ist so gestaltet, dass sie als Vorlage für zukünftige Community-Projekte dient. Jedes neue Projekt, das Open Learn und Service Agents nutzen möchte, braucht:

1. Einen Workshop (YAML-Inhalte, gehostet auf eigenem GitHub Pages o.ä.)
2. Eine Agent-Konfiguration (Wissensbasis + system_prompt)
3. Einen konfigurierten Agent-Endpoint (aus dem Service Agents Projekt)
4. Optional: Eine Gemeinschaftsplattform

Die technische Infrastruktur – die Integration zwischen Open Learn und Service Agents – wird einmal gebaut und steht allen Projekten zur Verfügung.

---

*Version 0.1 – Februar 2026*  
*Bindungsdorf-Projekt × Open Learn × Service Agents*
