# PeerForge

PeerForge is a production-grade BitTorrent client designed for both **local** (desktop) and
**cloud** deployment modes. It is built with a Rust backend for performance and safety, a
React/TypeScript frontend for a modern user experience, and a Tauri desktop shell that ties the
two together into a native cross-platform application.

This repository is a **mono-repo**: all core components—backend engine and service API,
frontend SPA, desktop shell, and project documentation—share a single Git history. Keeping
everything in one place makes it straightforward for both humans and AI copilots to navigate
related parts of the system, trace cross-cutting changes, and maintain a consistent development
workflow.

---

## Repository Layout

```
PeerForge/
├── backend/    # Rust backend – engine and service API
├── frontend/   # React/TypeScript SPA – browser & Tauri UI
├── desktop/    # Tauri desktop shell – native wrapper
└── docs/       # Project documentation
```

### `backend/`

Contains the **Rust workspace** that implements PeerForge's core logic and service layer.
Internally it follows Clean Architecture layering:

| Layer | Description |
|---|---|
| `engine/domain` | Pure domain types and business rules (no I/O, no framework). |
| `engine/app` | Application use-cases and orchestration (depends only on `domain`). |
| `engine/infra` | Infrastructure adapters: disk I/O, network, DB drivers, etc. |
| `api` | HTTP/WebSocket service API crate exposing the application layer to clients. |

Dependencies point **inward only**: `api` → `app` → `domain`. The `infra` crate implements
interfaces (traits) defined in `app` and is wired up at the composition root.

> **TODO (Step 2):** Bootstrap the Rust workspace, define crate structure, and add
> `Cargo.toml` workspace manifest.

### `frontend/`

Contains the **React/TypeScript single-page application** that serves as the UI for both the
browser (cloud mode) and the embedded Tauri webview (desktop mode). It consumes the service
API exposed by `backend/api`.

> **TODO (frontend scaffold step):** Initialize with Vite + React + TypeScript, configure
> path aliases, and establish folder conventions (`src/components`, `src/hooks`, `src/pages`,
> etc.).

### `desktop/`

Contains the **Tauri project** that packages the frontend webview and links against the local
Rust backend engine, enabling the fully self-contained desktop application. In local mode,
the backend runs as a sidecar or is embedded via Tauri's Rust integration.

> **TODO (Tauri init step):** Run `cargo tauri init`, configure `tauri.conf.json`, and wire
> the frontend build output.

### `docs/`

Contains project-level documentation used throughout the development roadmap:
architecture decisions, development guides, Clean Architecture diagrams, and AI-context
files that help copilots understand the system.

> **TODO (future steps):** Add `architecture.md`, `development.md`, `adr/` (Architecture
> Decision Records), and AI-context documentation.

---

## Technology Stack

| Concern | Technology |
|---|---|
| Backend engine & API | Rust (Cargo workspace, Tokio async runtime) |
| Frontend UI | React 18+, TypeScript, Vite |
| Desktop shell | Tauri 2 |
| Serialization | Serde / JSON |
| Logging | `tracing` (structured, async-aware) |
| Metrics | To be determined in a future roadmap step |
| Testing | Rust: `cargo test` + `mockall`; Frontend: Vitest + React Testing Library |

---

## Deployment Modes

| Mode | Description |
|---|---|
| **Local (desktop)** | Tauri app bundles the frontend and runs the Rust engine in-process or as a sidecar. No external server required. |
| **Cloud** | The React SPA is served from a static host; the Rust service API runs on a cloud server. Users access it via a browser. |

---

## Getting Started

> **Prerequisites:** Git, Rust (via `rustup`), Node.js 20+, and the Tauri prerequisites for
> your OS.  
> Detailed setup instructions will be added to [`docs/development.md`](docs/development.md)
> in a future roadmap step.

This repository is in its **initial layout phase** (Step 1 of the roadmap). Each subdirectory
is currently empty and will be populated by subsequent roadmap steps. This README will remain
the canonical reference for the top-level mono-repo layout.

---

## Roadmap (high-level)

- [x] **Step 1** – Initialize mono-repo and version control *(this step)*
- [ ] **Step 2** – Bootstrap Rust workspace and crate structure
- [ ] **Step 3** – Scaffold React/TypeScript frontend
- [ ] **Step 4** – Initialize Tauri desktop shell
- [ ] **Step 5** – CI/CD pipeline and quality gates
- [ ] *…and more; see `docs/` as the roadmap evolves.*

---

## Directory Naming Conventions

The following names are **canonical** throughout all roadmap steps and documentation:

| Directory | Purpose |
|---|---|
| `backend/` | All Rust source, `Cargo.toml` workspace manifest, and backend crates |
| `frontend/` | React/TypeScript source, `package.json`, and frontend tooling config |
| `desktop/` | Tauri source, `tauri.conf.json`, and desktop-specific assets |
| `docs/` | All project and architecture documentation |

Do **not** rename these directories; future roadmap steps, CI configuration, and tooling
scripts will assume this layout.

---

## License

*To be determined.* License file will be added in a future roadmap step.
