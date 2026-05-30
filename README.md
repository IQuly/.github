# IQuly

**Build and publish agent packages on IQuly.**

Package authors define behavior in versioned blueprints—manifest, instructions, tools, and files. IQuly hosts execution, workspaces, and integrations so you can ship agents without operating runtime infrastructure.

## Public repositories

Author-facing tools and docs. First releases are in preparation.

| Repository | Purpose | Status |
|------------|---------|--------|
| [iquly-agent-blueprint](https://github.com/IQuly/iquly-agent-blueprint) | Official package template (`manifest.json`, `AGENT.md`, tools, files) | Coming soon |
| [iquly-cli](https://github.com/IQuly/iquly-cli) | Login, init, deploy, and chat from the terminal | Coming soon |
| [iquly-docs](https://github.com/IQuly/iquly-docs) | Guides and reference for package authors | Coming soon |
| [iquly-agent-examples](https://github.com/IQuly/iquly-agent-examples) | Curated example packages | Coming soon |

## Blueprint vs runtime

| | Blueprint (public) | Runtime (IQuly platform) |
|---|-------------------|-------------------------|
| **Who edits it** | Package authors | IQuly team |
| **What it is** | What you ship: manifest, `AGENT.md`, optional tools, files, schedules | How packages connect to workspaces, scheduling, models, and the control plane |
| **What you need** | Blueprint, CLI, and docs when they ship | Nothing—authors do not clone or fork platform code |

Authors work in blueprint-shaped repos. IQuly runs packages on managed infrastructure; implementation detail for the connector and control plane stays internal.

## For the IQuly team

Private **`iquly-platform`** holds the frontend, control plane, agent runtime, and shared domain packages. Members with org access can open it from the organization's private repositories— it is not part of the public author surface.
