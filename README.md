<h1 align="center">OneNomad LLC</h1>

<p align="center">
  <strong>AI-native products, shipped globally.</strong><br>
  <em>Engram remembers. Persona speaks. Cortex knows. Pyre brings them to life.</em>
</p>

---

OneNomad is an independent software studio building an open-core AI platform. Four products, one architecture: a cognitive layer (memory, personality, knowledge) and a runtime that brings them to life. Each product stands alone. Together they form a complete platform for building agentic AI that runs on your hardware, your data, your terms.

## The platform

| Product | Role | License | Status |
|---------|------|---------|--------|
| **🔥 [Pyre](https://github.com/OneNomad-LLC/pyre)** | The control plane for local intelligence — multi-agent runtime that adapts to your hardware | BSL (pending) | Public Beta |
| **🧠 [Engram](https://github.com/OneNomad-LLC/engram)** | Long-term memory for AI agents — hybrid retrieval, knowledge graph, spreading activation | BSL | Live |
| **🎭 [Persona](https://github.com/OneNomad-LLC/persona)** | Evolving personality and style — Plutchik emotions, Big Five traits, soul files | BSL | Live |
| **📚 [Cortex](https://github.com/OneNomad-LLC/cortex)** | The on-prem knowledge engine for AI agents — ingest your docs, code, calendars, tickets | Private (commercial) | Internal Testing |

## Why these four

Most AI tools today are either chat wrappers around someone else's model or vertical apps that lock you into their stack. OneNomad's bet: the long-term value is in the **cognitive layer** — the memory, personality, knowledge, and runtime that turns a model into an actual partner. Each piece is independently useful and independently installable.

- **Pyre** runs on your machine and orchestrates models, agents, tools, and the cognitive layer below.
- **Engram** holds memory that survives context-window resets and follows you across machines.
- **Persona** holds a coherent voice and personality that doesn't reset every session.
- **Cortex** holds the company knowledge an AI needs to actually be useful inside a business.

Mix them. Use one without the others. Or combine all four through Pyre and get a Jarvis-grade local AI stack with no vendor lock-in.

## Open-core, BSL-licensed

The cognitive layer (Engram, Persona) and the Pyre runtime are source-available under the [Business Source License](https://mariadb.com/bsl11/) — free for personal and internal use, commercial fork-and-resell prohibited. Each product converts to Apache 2.0 four years after release.

Cortex is currently a private commercial product; an open-core split lands when it leaves internal testing.

## Open positions in the platform

If you ship in any of these spaces, you can build on top of OneNomad:

- **Plugin authors** — Pyre plugins use the OpenClaw `register(api)` pattern; Engram and Cortex expose MCP tools any client can call.
- **Skill authors** — SKILL.md files (Claude Skills format) work in Pyre out of the box.
- **Agent-tool builders** — Pyre's runtime supports both the `agent_spawn` primitive and arbitrary MCP-exposed tools.

## Get involved

- **Try Pyre:** [github.com/OneNomad-LLC/pyre](https://github.com/OneNomad-LLC/pyre)
- **Try Engram (npm):** `npx @onenomad/engram-memory`
- **Try Persona (npm):** `npx @onenomad/persona-mcp`
- **Enterprise / partnerships:** hello@onenomad.dev
- **Security:** security@onenomad.dev
- **Website:** [onenomad.dev](https://onenomad.dev)

## Contact

OneNomad LLC · founded 2026 · United States · [hello@onenomad.dev](mailto:hello@onenomad.dev)
