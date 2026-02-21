# Bindungsdorf – Technische Architektur

## Überblick

Das Bindungsdorf-Projekt baut auf zwei bestehenden Open-Source-Projekten auf:

- **Open Learn** (`github.com/felixboehm/open-learn`) – Statische Lernplattform für Kurse, Lektionen und Assessments
- **Service Agents** (`github.com/service-agents`) – KI-gestützte Serviceagenten als intelligentes Backend

Beide Projekte werden für das Bindungsdorf-Projekt erweitert und miteinander verbunden. Das Bindungsdorf ist dabei der erste Anwendungsfall einer Architektur, die zukünftig für beliebige Community-Projekte genutzt werden kann.

---

## Systemübersicht

```
┌─────────────────────────────────────────────────────────────┐
│                     NUTZER / BROWSER                        │
└──────────────┬────────────────────────┬─────────────────────┘
               │                        │
               ▼                        ▼
┌──────────────────────┐    ┌───────────────────────────────┐
│     OPEN LEARN       │    │        SERVICE AGENT          │
│  (Lern- & Content-   │───▶│   (KI-Coach & Backend)        │
│   Plattform)         │    │                               │
│                      │◀───│                               │
│  - Workshop/Kurse    │    │  - Wissensbasis Bindungsdorf  │
│  - Modulkatalog      │    │  - Individuelle Beratung      │
│  - Assessments       │    │  - Modulanpassung             │
│  - Fortschritt       │    │  - Community-Moderation       │
└──────────────────────┘    └───────────────────────────────┘
               │                        │
               └────────────┬───────────┘
                            │
                            ▼
               ┌────────────────────────┐
               │   GEMEINSCHAFTS-       │
               │   PLATTFORM            │
               │   (noch zu definieren) │
               │                        │
               │  - Gruppen             │
               │  - Lokale Kreise       │
               │  - Werteausdruck       │
               │  - Einladungen         │
               └────────────────────────┘
```

---

## Säule 1 & 2: Open Learn + Service Agent

### Open Learn – Rolle und Funktion

Open Learn stellt die Inhalte des Bindungsdorf-Projekts als **externen Workshop** bereit. Das bestehende Workshop-System (`#/add?source=<yaml-url>`) erlaubt es, den gesamten Bindungsdorf-Inhalt als eigenständigen Workshop einzubinden, ohne Open Learn selbst zu verändern.

**Inhaltsstruktur im Bindungsdorf-Workshop:**

```
bindungsdorf-workshop/
├── index.yaml              # Workshop-Metadaten und Einstieg
├── 01-verstehen/           # Säule 1: Wissensbasis
│   ├── lessons.yaml
│   ├── 01-was-ist-bindung/
│   │   └── content.yaml
│   ├── 02-das-dorf/
│   │   └── content.yaml
│   └── 03-warum-traditionen/
│       └── content.yaml
├── 02-module/              # Säule 2: Modulkatalog
│   ├── lessons.yaml
│   ├── 01-schwellenmoment/
│   │   └── content.yaml   # Modul als Lektion
│   ├── 02-nachbarschaftstisch/
│   │   └── content.yaml
│   └── ...
└── 03-mein-profil/         # Persönliche Modulauswahl
    └── content.yaml
```

**Assessments pro Modul:**

Jede Modul-Lektion enthält gezielte Fragen, die zwei Zwecke erfüllen:

1. Den Nutzer zur Reflexion bringen: *Passt dieses Modul zu mir? Wie würde ich es anpassen?*
2. Strukturierten Input für den Serviceagenten erzeugen

Beispiel-Assessmentfragen für Modul "Der Nachbarschaftstisch":
```yaml
assessment:
  - type: choice
    question: "Wie oft könntest du dir gemeinsame Mahlzeiten mit Nachbarn vorstellen?"
    options: [wöchentlich, monatlich, saisonal, unregelmäßig]
  - type: scale
    question: "Wie wichtig ist dir Spontaneität vs. feste Struktur bei diesem Modul?"
    min: "Sehr spontan"
    max: "Klare Regelmäßigkeit"
  - type: text
    question: "Was wäre deine größte Hürde bei der Umsetzung?"
  - type: multiselect
    question: "Welche Aspekte möchtest du anpassen?"
    options: [Häufigkeit, Personenkreis, Ort, Rituale, Anlass]
```

### Datenfluss: Open Learn → Service Agent

**Heute:** Assessment-Ergebnisse können nur per E-Mail an einen Menschen gesendet werden.

**Ziel:** Assessment-Ergebnisse werden direkt als strukturierter Input an den Serviceagenten übertragen.

```
Nutzer schließt Assessment ab
           │
           ▼
Open Learn sammelt Antworten als JSON
           │
           ▼
POST /agent/session  ──────────────────▶  Service Agent API
{                                                │
  workshop: "bindungsdorf",                      │
  module: "nachbarschaftstisch",                 ▼
  answers: { ... },              Serviceagent analysiert Input,
  user_context: { ... }         lädt Modul-Wissensbasis,
}                               generiert individuelle Anpassung
           │                                     │
           ▼                                     ▼
Open Learn zeigt Antwort des          Nutzer erhält persönliche
Serviceagenten direkt in der          Umsetzungsskizze + kann
Lektion an (Chat-Interface)           weiter im Dialog bleiben
```

### Service Agent – Rolle und Funktion

Der Serviceagent ist das **intelligente Backend** des Projekts. Er kennt den gesamten Modulkatalog, die theoretischen Grundlagen und alle Community-Erfahrungen – und kann damit im Dialog mit dem Nutzer arbeiten.

**Wissensstruktur des Agenten:**

```
bindungsdorf-knowledge/
├── theorie/
│   ├── bindungstheorie.md
│   ├── rituale-und-funktionen.md
│   └── historische-beispiele.md
├── module/
│   ├── nachbarschaftstisch.md     # Vollständige Modul-Beschreibung
│   ├── schwellenmoment.md
│   └── ...
├── erfahrungen/                   # Community-Beiträge (kuratiert)
│   ├── nachbarschaftstisch-varianten.md
│   └── ...
└── anpassungslogik/
    ├── glaube-christlich.md       # Kontextuelle Hinweise
    ├── glaube-saekular.md
    ├── urban.md
    └── laendlich.md
```

**Kernfähigkeiten des Agenten:**

- Assessment-Ergebnisse empfangen und interpretieren
- Individuelle Modulanpassung auf Basis des Nutzerkontexts formulieren
- Offene Fragen im Dialog beantworten
- Kombinationen von Modulen vorschlagen
- Feedback und neue Erfahrungen strukturiert aufnehmen und (mit Freigabe) in die Wissensbasis zurückspielen

---

## Säule 3: Gemeinschaftsplattform

Die dritte Säule ist technisch noch nicht vollständig gelöst. Es gibt verschiedene Ansätze, die gegeneinander abgewogen werden müssen.

### Was die Gemeinschaftsplattform leisten muss

**Werteausdruck-Profil** – Nutzer können sichtbar machen, welche Module sie gewählt haben und wie sie diese gestalten. Kein Social-Media-Profil, sondern ein Ausdruck von Werten und Vorstellungen.

**Thematische Gruppen** – Diskussionsräume rund um einzelne Module oder Themen. Erfahrungen teilen, Fragen stellen, Varianten diskutieren.

**Lokale Kreise** – Menschen in ähnlicher Region mit ähnlichem Werteausdruck finden sich. Mindestens grobe Regionsangabe (Stadt/Land/Bundesland), kein präzises Standort-Tracking.

**Offene Einladungen** – Bestehende Gemeinschaften können sich beschreiben und Menschen einladen, die das kennenlernen möchten.

### Mögliche Umsetzungsansätze

#### Option A: Erweiterung von Open Learn um Community-Features
Open Learn bekommt ein Backend (z.B. einfacher Node.js-Server + Datenbank), das Nutzerprofile, Gruppen und Beiträge speichert. Der Serviceagent übernimmt Moderations- und Verbindungsfunktionen.

**Vorteile:** Alles in einem Ökosystem, nahtlose Integration mit Kursen und Modulen.  
**Nachteile:** Erheblicher Entwicklungsaufwand, Open Learn ist bisher bewusst statisch und ohne Backend.

#### Option B: Integration bestehender Community-Werkzeuge
Nutzung von Plattformen wie Discourse (Forum), Matrix/Element (Chat) oder Mobilizon (lokale Gruppen und Veranstaltungen) als Community-Layer, verbunden mit Open Learn und dem Serviceagenten über APIs.

**Vorteile:** Ausgereifte, datenschutzfreundliche Open-Source-Lösungen; schneller einsatzbereit.  
**Nachteile:** Fragmentierte Nutzererfahrung; Nutzer müssen zwischen Plattformen wechseln.

#### Option C: Leichtgewichtiger Community-Layer als eigenes Projekt
Ein schlankes neues Modul/Projekt speziell für die Verbindungsebene, das sich eng an Open Learn und den Serviceagenten anlehnt. Nur das Notwendigste: Profil, Gruppen, lokale Sichtbarkeit.

**Vorteile:** Maßgeschneidert, datenschutzfreundlich, kein Overhead.  
**Nachteile:** Entwicklungsaufwand, kein fertiges Ökosystem.

### Empfehlung für den nächsten Schritt

Bevor die Gemeinschaftsplattform technisch entworfen wird, sollten folgende Fragen mit der Kerngruppe des Projekts beantwortet werden:

- Welchen Grad an Anonymität sollen Nutzer auf der Plattform haben?
- Soll die Plattform selbst gehostet werden oder darf sie auf externe Dienste aufbauen?
- Was ist die minimale Version der Gemeinschaftsebene, die schnell erprobt werden kann? (MVP)
- Welche Rolle soll der Serviceagent in der Gemeinschaft spielen?

---

## Technologie-Stack (Gesamtübersicht)

| Komponente | Technologie | Status |
|---|---|---|
| Lernplattform | Open Learn (Vue 3, Vite, YAML) | ✅ Vorhanden |
| Inhalte / Modulkatalog | YAML-Dateien im Workshop-Format | 🔨 Zu erstellen |
| Assessment → Agent Bridge | Neue API in Open Learn + Agent Endpoint | 🔨 Zu entwickeln |
| Serviceagent | Service Agents Projekt | 🔨 Zu konfigurieren |
| Wissensbasis Agent | Markdown/strukturierte Dokumente | 🔨 Zu erstellen |
| Gemeinschaftsplattform | Noch offen | ❓ Konzept ausstehend |
| Hosting | GitHub Pages (Open Learn) + Server (Agent) | 🔨 Zu klären |

---

## Datenschutz und Sicherheit

Das Projekt verarbeitet persönliche Reflexionen und Werte. Das erfordert besondere Sorgfalt:

- Assessment-Ergebnisse werden nicht dauerhaft gespeichert, solange der Nutzer das nicht explizit wünscht
- Der Serviceagent verarbeitet keine identifizierenden Daten, sofern nicht vom Nutzer bereitgestellt
- Die Gemeinschaftsebene muss so gestaltet sein, dass Teilnahme in verschiedenen Graden der Sichtbarkeit möglich ist
- DSGVO-Konformität ist Grundvoraussetzung, kein Nachgedanke

---

*Version 0.1 – Februar 2026*
