# Open Community

An open platform for building **community-driven knowledge projects** — where structured learning, AI-powered conversation, and human connection work together.

## The Idea

Many communities share a common challenge: they hold valuable knowledge — about practices, traditions, skills, or ways of living — but struggle to make it accessible, personalizable, and alive. Static websites and documents don't adapt. Social media fragments. Neither helps people find others who share their values.

Open Community provides the infrastructure to solve this. Any community project can:

1. **Curate knowledge** as structured, modular content — lessons, guides, or building blocks that people can explore at their own pace
2. **Personalize through AI dialogue** — a Service Agent that knows the full knowledge base and helps individuals adapt it to their own context, values, and circumstances
3. **Connect people** around shared choices — not through social media profiles, but through the values and practices they've chosen to explore

The platform is generic. The content is yours.

## How It Works

Open Community combines two open-source systems:

- **[Open Learn](docs/open-learn.md)** — A static learning platform with workshops, assessments, audio, and progress tracking. Content is defined in YAML and hosted anywhere (GitHub Pages, IPFS, custom servers). ([source](https://github.com/felixboehm/open-learn))
- **[Service Agent (SA)](docs/service-agent.md)** — AI conversational agents that serve a knowledge base through chat, voice, and API. They answer only from their configured knowledge, learn from gaps, and adapt over time. ([source](https://github.com/felixboehm/intelligent-web))

To create a community project on Open Community, you need:

1. **A workshop** — YAML content hosted on Open Learn (lessons, modules, assessments)
2. **An agent configuration** — A knowledge base (Markdown) and system prompt for the Service Agent
3. **Optionally, a community layer** — For connecting people (approach still evolving)

The integration between Open Learn and Service Agents — assessment data flowing to the agent, agent responses rendered in lessons, follow-up dialogue within the learning context — is built once and available to all projects.

## Bindungsdorf: The First Use Case

The [Bindungsdorf project](docs/use-cases/bindungsdorf/) is the first concrete realization of Open Community. It addresses the question: *How can we consciously rebuild the social functions of the village — binding, rituals, transitions, shared meaning — for modern life?*

Bindungsdorf uses all three layers of the platform:
- **Learning** — Knowledge about attachment theory, anthropology, and the functions traditions once served
- **Modules** — A catalog of adaptable building blocks (e.g., "The Neighborhood Table", "The New Godparenthood", "Threshold Moments") that users personalize through AI-guided reflection
- **Connection** — Helping people with similar values and module choices find each other

Open Community is not specific to Bindungsdorf — but Bindungsdorf is where the platform takes shape and where its design decisions are tested. Future community projects will benefit from the same infrastructure.

## Documentation

### Platform
- [Service Agent](docs/service-agent.md) — Architecture, API, and concepts of the SA system
- [Open Learn](docs/open-learn.md) — Content model, composables, and features of the learning platform

### Use Cases
- [Bindungsdorf](docs/use-cases/bindungsdorf/) — Community project for rediscovering binding, rituals, and village functions
  - [Concept & Vision](docs/use-cases/bindungsdorf/01-konzept.md)
  - [Technical Architecture](docs/use-cases/bindungsdorf/02-architektur.md)
  - [Integration Spec](docs/use-cases/bindungsdorf/03-spec.md)
