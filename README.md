# Symposia

**A multi-agent deliberation platform that makes AI coding agents debate, peer-review each other, and converge on an answer, all in a real-time web UI.**

Ask one question. Several AI agents, each with its own persona (Skeptic, Visionary, Pragmatist...), answer it independently. They then rank each other's answers *without knowing who wrote what*, and a chairman agent synthesizes the final verdict. You watch it stream in live.

![Symposia council view: member perspectives, peer evaluations, synthesis](docs/screenshot.png)

> **Built with AI, openly.** This project was **vibe coded**: I steered AI coding agents with product intent, constraints and review, rather than hand-writing every line. I treated it as an experiment in how far disciplined agent-driven development can go. See [How it was built](#how-it-was-built) for what that looked like and what I did to keep it honest.

---

## Why this exists

Single-model answers are confident but unchecked. Research on LLM ensembles (and Andrej Karpathy's [llm-council](https://github.com/karpathy/llm-council) experiment) shows that having models critique one another produces better, more balanced answers.

Symposia reimplements that idea with one twist: **it needs no API keys.** Instead of calling model APIs, it drives the AI CLIs you already have installed (Claude, Gemini, Qwen, Codex, OpenCode) as subprocesses. Different vendors' models end up in the same room, using your existing logins.

## What it does

| | |
|---|---|
| **Councils (N agents)** | A 3-stage pipeline: *independent responses → anonymous peer ranking → chairman synthesis* |
| **Debates (2 agents)** | Turn-based debates with early-consensus detection, plus pause/lock controls |
| **Personas** | 6 built-in (Optimist, Skeptic, Pragmatist, Visionary, Analyst, Devil's Advocate) and custom ones you define |
| **Debate styles** | Adversarial, Collaborative, Analytical, Socratic, plus user-defined styles with their own prompt templates |
| **Live streaming** | React 19 UI over Server-Sent Events; output renders as the agents produce it |
| **Follow-ups** | Reopen a finished session and continue the deliberation with a new question |
| **Projects & workspaces** | Group sessions under a project with shared instructions and a working directory |
| **Provider health dashboard** | Probes each installed CLI and reports availability and latency |
| **History & export** | Everything persists in SQLite; export any session to Markdown, PDF or JSON |
| **CLI + Web** | A full Cobra CLI (`new`, `list`, `show`, `export`, `persona`, `style`, `config`, `serve`) and a web app, from one binary |

## How a council works

```
            ┌──────────────────────────────────────────────┐
  Question ─►  Stage 1: each member answers independently    │  (parallel, persona-conditioned)
            └───────────────────────┬──────────────────────┘
                                    ▼
            ┌──────────────────────────────────────────────┐
            │  Stage 2: members rank the answers            │  names masked, so no vendor bias
            │           → aggregate ranking computed        │
            └───────────────────────┬──────────────────────┘
                                    ▼
            ┌──────────────────────────────────────────────┐
            │  Stage 3: chairman synthesizes the final      │  sees answers + aggregate ranks
            │           answer; real names restored in UI   │
            └──────────────────────────────────────────────┘
```

## Engineering highlights

- **Bias-resistant peer review.** Agents are assigned masked names during ranking and the real names are swapped back only for display. This stops a model from favoring its own vendor or a famous name.
- **Provider abstraction over CLIs.** Each CLI has its own output format, so every provider (`claude`, `gemini`, `qwen`, `openai`, `opencode`, plus a `generic` fallback) has a dedicated JSON **parser with unit tests**, behind one `Provider` interface and a registry. Adding a new agent is a small, isolated change.
- **Robust ranking parser.** LLMs don't always follow output formats. The ranking parser tolerates messy text and falls back gracefully before computing aggregate ranks.
- **Single deployable binary.** The React app is built by Vite and embedded into the Go server with `go:embed`, so there's one artifact and no separate frontend host.
- **Streaming end to end.** Go callbacks per stage feed an SSE endpoint, consumed by a custom `useDebateStream` React hook.
- **Resilience.** Per-provider timeouts, structured error types, cached health checks, and automatic generation of short session titles.
- **Clean layering.** `core` (types) → `storage` (SQLite behind an interface) → `engine` / `council` (orchestration) → `web/handlers` (HTTP + SSE). Engines depend on the storage and provider *interfaces*, so they can be tested with mocks (`internal/provider/mock.go`).

## Tech stack

**Backend:** Go 1.24, `net/http` (Go 1.22+ method routing), SQLite (`go-sqlite3`), Cobra, gofpdf, YAML config
**Frontend:** React 19, TypeScript, Vite 7, Tailwind CSS, TanStack Query, React Router 7, `react-markdown`, Vitest + Testing Library
**Tooling:** Makefile workflow, ESLint, Playwright-driven UI verification

**Size:** about 11k lines of Go, 4k lines of TypeScript/TSX, and 2.5k lines of Go tests (37 test functions across parsers, engines, storage, config, personas, styles, workspace and HTTP handlers).

## Quick start

**Prerequisites:** Go 1.24+, Node.js + npm, and at least one supported AI CLI installed and logged in (Claude, Gemini, Qwen, Codex or OpenCode).

```bash
git clone https://github.com/vansh-09/symposia.git
cd symposia
make build && make install      # builds the React app, then the Go binaries
symposia serve                  # → http://localhost:8182
```

Try it: open the UI, create a council, and ask *"Should I use microservices? 3 engineers total."*

Useful commands:

```bash
make help            # list all targets
make test            # go test ./...
make dev-frontend    # Vite dev server with hot reload
symposia providers   # see which AI CLIs were detected
symposia config init # write ~/.symposia/config.yaml
```

Configuration lives in `.env` / `~/.symposia/config.yaml`. See [`.env.example`](.env.example) for the provider toggles, default style, DB path and timeouts.

## Project layout

```
cmd/            CLI (symposia) and server (symposia-server) entry points
internal/
  council/      N-agent, 3-stage deliberation, masking, aggregate ranking
  engine/       2-agent debates, early-consensus detection
  persona/ style/   built-in + user-defined personas and debate styles
  storage/      SQLite persistence behind an interface
  export/       Markdown, PDF, JSON exporters
  workspace/    project/workspace management
provider/       reusable CLI wrappers: claude, gemini, qwen, openai, opencode, generic
web/handlers/   REST API + SSE streaming
web/app/        React 19 + TypeScript SPA (embedded into the binary)
docs/           design notes and a comparison with llm-council
```

## How it was built

This is a vibe-coded project, and I want to be upfront and specific about that:

- **What I did:** defined the product and architecture, wrote the specs in [`docs/`](docs) (CLI design, multi-agent architecture decisions, comparison with llm-council), chose the stack, set the rules for the agents in [`AGENTS.md`](AGENTS.md), then reviewed, ran and redirected the results.
- **What the AI did:** most of the implementation: handlers, parsers, React components, tests.
- **How I kept quality up:** the agent rules require **tests for every new feature**, and UI changes are verified by running the real app with Playwright **only after** the Go tests pass. The provider parsers and orchestration logic are covered by unit tests rather than trusted on sight.
- **What I learned:** speed comes from clear specs and tight feedback loops. The hard part was never typing code. It was deciding what to build, spotting where the agent's output was subtly wrong (output parsing and streaming edge cases especially), and making the system testable enough to catch it.

## Known limitations and roadmap

- Quality depends on the underlying CLIs. Output formats change, and the parsers will need maintenance.
- Every stage makes real model calls, so councils are slower and use more quota than a single query.
- Local, single-user design: no authentication or multi-tenant support yet.
- Ideas: cost and token tracking per session, a configurable number of ranking rounds, and CI that runs the test suite on every push.

## Credits and license

Inspired by [karpathy/llm-council](https://github.com/karpathy/llm-council). This is an independent reimplementation built around CLI agents instead of API calls.

MIT licensed.

---

**Built by [Vansh Jain](https://vanss.netlify.app)** · [GitHub](https://github.com/vansh-09) · [LinkedIn](https://linkedin.com/in/vanshjainx)