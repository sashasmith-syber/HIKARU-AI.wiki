# HIKARU AI v3.6.0

> **Release baseline:** `v3.6.0`  
> **Repository:** [sashasmith-syber/HIKARU-AI](https://github.com/sashasmith-syber/HIKARU-AI)  
> **Status:** Initial public release baseline  
> **Scope:** Client-side AI assistant interface and interaction prototype

## Overview

HIKARU AI v3.6.0 is the first public release baseline of the HIKARU-AI repository.

It is a web-based AI assistant interface built with React, TypeScript, and Vite. The version provides a structured chat experience around the HIKARU AI persona, prompt-oriented interaction, generated artifact display, interface-level analysis/thinking controls, and system-oriented UI elements.

This version should be understood as a **product and interaction foundation**, not a complete autonomous agent platform, enterprise operations suite, or verified production SaaS service.

## What v3.6.0 includes

The codebase contains the following visible product modules:

| Area | Included capability |
|---|---|
| Assistant interface | Chat window, input bar, message bubbles, and status presentation |
| Prompt workflow | A prompt-library component for reusable prompt-oriented interaction |
| Artifact review | An artifact viewer component for displaying generated outputs |
| Reasoning UI | A thinking/analysis-mode interaction path in the user interface |
| Message actions | UI support for feedback, explanations, and scenario-simulation presentation |
| System UX | A system-optimization modal and status-oriented interface elements |
| Visual system | Particle background and custom interface styling |
| Model integration | A Gemini service module is present in the source tree |

## Product purpose

HIKARU AI is intended to provide a focused workspace for:

- Designing and iterating prompts
- Conducting structured AI-assisted conversations
- Reviewing AI-generated artifacts in the interface
- Experimenting with interaction patterns and assistant behavior
- Establishing an extensible user-experience foundation for future HIKARU capabilities

For a business context, the practical value at this stage is faster concept validation: turning an AI workflow idea into a reviewable interface and improving it through direct use.

## Architecture at a glance

```text
Browser
  │
  ▼
React + TypeScript application
  │
  ├── App-level composition
  ├── UI components
  │     ├── ChatWindow
  │     ├── InputBar
  │     ├── MessageBubble
  │     ├── ArtifactViewer
  │     ├── PromptLibrary
  │     ├── StatusBar
  │     └── SystemOptimizationModal
  │
  ├── Context and type layers
  │
  └── Service layer
        └── Gemini integration module
```

## Technology baseline

| Layer | Technology / evidence |
|---|---|
| Application framework | React |
| Language | TypeScript |
| Development and build tooling | Vite |
| Primary delivery model | Browser-based web application |
| Styling | CSS |
| AI service integration | Gemini service module in `src/services` |

## Repository structure

```text
HIKARU-AI/
├── src/
│   ├── App.tsx
│   ├── components/
│   │   ├── ArtifactViewer.tsx
│   │   ├── ChatWindow.tsx
│   │   ├── InputBar.tsx
│   │   ├── MessageBubble.tsx
│   │   ├── ParticleBackground.tsx
│   │   ├── PromptLibrary.tsx
│   │   ├── StatusBar.tsx
│   │   └── SystemOptimizationModal.tsx
│   ├── constants/
│   ├── context/
│   ├── services/
│   │   └── geminiService.ts
│   └── types/
├── index.html
├── index.tsx
├── index.css
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Local development

### Prerequisites

- Node.js and npm
- A valid configuration for any model-provider credentials required by the service layer

### Start the application

```bash
git clone [https://github.com/sashasmith-syber/HIKARU-AI.git](https://github.com/sashasmith-syber/HIKARU-AI.git)
cd HIKARU-AI
git checkout v3.6.0
npm install
npm run dev
```

Use the repository's `package.json` as the authoritative source for commands, dependency versions, and runtime expectations.

## Security and deployment notes

This release should be evaluated as a client-side application baseline.

Before a public production deployment:

- Keep model-provider API keys outside the browser bundle and source repository.
- Use server-side API routes or a backend proxy for model-provider requests when credentials must remain private.
- Add authentication and authorization before handling user accounts, private documents, or sensitive workflows.
- Add rate limiting, request logging, error monitoring, and budget controls before exposing model calls publicly.
- Define privacy, retention, and data-processing rules before accepting customer or organizational data.
- Review every branch before merging; feature branches are not automatically part of the release baseline.

## Release scope and boundaries

### Confirmed by the repository

- A React/TypeScript/Vite application structure exists.
- Chat, prompt-library, artifact-viewer, status, and system-modal components exist.
- A Gemini integration service module exists.
- The project has a public `main` branch that serves as the v3.6.0 source baseline.

### Not claimed for v3.6.0

The following are **not asserted as implemented or production-ready** solely on the basis of this release:

- Autonomous multi-agent orchestration
- Persistent user accounts or role-based access control
- Verified backend API, database, or audit trail
- Production-grade security controls
- Guaranteed privacy, compliance, uptime, or support commitments
- Multi-model routing, evaluation, or observability infrastructure
- Local-system administration or security-officer automation

These may be valid future directions for HIKARU, but they require separate implementation, documentation, and verification.

## Business relevance

v3.6.0 creates a usable foundation for early-stage AI product work:

| Business question | What this version enables |
|---|---|
| Can users interact with the HIKARU concept? | A concrete browser interface rather than a static idea |
| Can prompt workflows be reviewed? | Prompt-oriented UI and assistant conversations |
| Can generated output be inspected? | Artifact-viewing capability in the interface |
| Can the product identity be demonstrated? | A consistent HIKARU AI v3.6 interaction and visual layer |
| Is it ready for enterprise operations? | Not yet; production controls need explicit implementation and validation |

## Recommended next documentation

1. **Installation and Configuration** — exact environment variables, commands, supported Node versions, and provider setup.
2. **Architecture** — data flow, model request flow, client/server boundary, and component responsibilities.
3. **Security Model** — credential handling, threat model, data boundaries, and planned authorization model.
4. **Roadmap** — planned features marked clearly as planned, proposed, in progress, or released.
5. **Contributing** — branch strategy, pull-request rules, testing requirements, and release process.

---

*HIKARU AI v3.6.0 is the public baseline: a real interface foundation, documented honestly, ready to be strengthened through measured iteration.*

**光即知識 · 知識即力**  
*Knowledge is light. Light is power.*
