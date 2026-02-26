# Open Community — Vision

## The Problem

Many communities hold valuable knowledge — about practices, traditions, skills, or ways of living — but struggle to make it accessible, personalizable, and alive.

Static websites and documents don't adapt to individual circumstances. Social media fragments knowledge and optimizes for engagement, not depth. Neither helps people find others who share their values and want to put knowledge into practice together.

What's missing is infrastructure that treats community knowledge as something living: explorable, personally adaptable, and a basis for real human connection.

## The Idea

Open Community is an open platform — an operating system for communities. Any community project can:

1. **Curate knowledge** as structured, modular content — lessons, guides, or building blocks that people can explore at their own pace
2. **Personalize through AI dialogue** — a Service Agent that knows the full knowledge base and helps individuals adapt it to their own context, values, and circumstances
3. **Connect people** around shared choices — finding others nearby with similar values, forming local circles, organizing events
4. **Coordinate** — governance, resource sharing, and collective decision-making within and across communities

The platform is generic. The content is yours.

## Five Layers

### Learn

Structured content — lessons, modules, assessments — that people work through at their own pace. Content is defined in simple formats (YAML, Markdown) and can be hosted anywhere. No vendor lock-in, no app store, no login required.

A module might explain a concept, present historical context, show practical variations, and ask reflective questions. Progress is tracked locally in the browser.

### Personalize

An AI agent that knows the entire knowledge base and engages in dialogue. Rather than searching or browsing, users talk to the agent about their situation, values, and constraints. The agent suggests relevant modules, adapts them to the user's context, and helps create a personal implementation plan.

The agent doesn't invent — it draws only from the curated knowledge base. It learns from gaps (questions it can't answer) and from interaction patterns, feeding insights back to the community's content curators.

### Connect

People who explore similar modules and make similar choices develop a **values profile** — not a social media profile, but an expression of what matters to them. Combined with a regional indication, this enables **local matching**: finding people nearby who share similar intentions.

The minimum viable version is simple: see your own values profile, indicate your region, discover others nearby with overlapping module choices. No algorithmic feed, no engagement metrics — just resonance.

### Coordinate

Communities need more than knowledge and connection. Once people find each other, they need tools to act together:

- **Events & meetups** — organizing local gatherings, workshops, and practice sessions around modules
- **Governance & decisions** — collective decision-making tools (polls, proposals, consent processes) for communities
- **Resource sharing** — sharing physical or digital resources within local circles (tools, spaces, skills)

These capabilities grow with the community's needs and are not required from day one.

### Discover

Community projects don't exist in isolation. The **Agent Name System (ANS)** — a DNS-like registry for Service Agents — serves as the backbone for discovery and interconnection. Projects register their agents, and users (or their own agents) can discover projects, cross-reference modules, and navigate the ecosystem.

This means a user exploring one community project can discover related projects, and modules or experiences can be referenced across project boundaries.

## Principles

- **Open and non-commercial** — The platform is open source. Community projects built on it own their content.
- **No ideology, only tools** — The platform provides structure and infrastructure, not answers. Every person remains the author of their own choices.
- **Modular and low-barrier** — A single module can already be useful. No one needs to adopt a whole program.
- **Living knowledge** — Content grows through community experience, curation, and AI-assisted synthesis. It's an organism, not a publication.
- **Privacy by design** — Personal reflections and values deserve care. No tracking, no profiles without consent, no data sold.
- **Decentralized identity** — Users own their identity and data. No central accounts — cryptographic, user-controlled authentication (e.g., GunDB SEA) allows portable profiles across the ecosystem without depending on a central authority.
- **Accessible to everyone** — Non-technical communities can create and run projects. The platform offers both a hosted option and a self-hostable toolkit, both participating in the same interconnected ecosystem.

## The Ecosystem

Open Community is not a single application but an interconnected ecosystem of community projects. Each project has its own content, its own agent, and its own community — but they share infrastructure, discovery (via ANS), and identity.

A user's values profile, progress, and connections are portable. Someone active in one community can carry their identity into another without starting over. Projects can reference each other's modules, and agents can communicate across project boundaries.

This is enabled by two design choices:
1. **ANS as the registry** — every project's agent is discoverable, creating a navigable network of community knowledge
2. **Decentralized identity** — users authenticate cryptographically rather than through a central service, making their profile portable by design

## Hosting and Accessibility

The platform supports two modes:

- **Hosted** — Communities create projects through a web interface. Content, agents, and community features are hosted for them. Ideal for non-technical organizers.
- **Self-hosted** — Communities run their own infrastructure. They register with ANS and participate in the same ecosystem. Ideal for technical teams or organizations with specific hosting requirements.

Both modes are first-class citizens. A self-hosted project is no less discoverable or interconnected than a hosted one.

## Bindungsdorf: The First Use Case

The [Bindungsdorf project](use-cases/bindungsdorf/) is the first concrete realization of Open Community. It addresses: *How can we consciously rebuild the social functions of the village — binding, rituals, transitions, shared meaning — for modern life?*

Bindungsdorf uses the full platform:
- **Learn** — Attachment theory, anthropology, the functions traditions once served
- **Personalize** — A module catalog (e.g., "The Neighborhood Table", "Threshold Moments") adapted through AI-guided reflection
- **Connect** — Local matching to find people nearby with similar values
- **Coordinate** — Events, shared practices, governance for emerging local circles

Open Community is not specific to Bindungsdorf — but Bindungsdorf is where the platform takes shape and where its design decisions are tested. Future community projects will reuse the same infrastructure.
