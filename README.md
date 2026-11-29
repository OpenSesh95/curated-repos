# Curated Repos

A curated index of open-source projects I have studied in depth — what each one does, what it does well, and what I have taken from it. Organized by theme.

This is a reading list with opinions, not a dependency list. The same collection is filed as Lists on my profile, so it can be browsed either way.

## Browser agents

- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** — Browser automation with disciplined profile lifecycle: ephemeral by default, real profiles copied and never launched, and a fail-closed action policy that refuses what it cannot enforce.
- **[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)** — Desktop agent whose actionability gate and delivered / not-delivered / delivered-unverified disposition model set the standard for honest task reporting.
- **[browser-use/browser-harness](https://github.com/browser-use/browser-harness)** — Drives the user's real, logged-in Chrome through a local daemon with per-owner tab guards. Powerful, and custody-sharp by design.
- **[Steel-dev/steel-browser](https://github.com/Steel-dev/steel-browser)** — A browser API built for agents. Takeable as a whole; held back for now by a beta pin and an auth-less session surface.
- **[microsoft/playwright](https://github.com/microsoft/playwright)** — The browser automation standard. Its capability-typed tools and ARIA-snapshot observation model are the reference design for letting an AI actually see a page.

## Sandboxing and confinement

- **[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)** — Sandboxing with credential sentinel masking: secrets are replaced in-process and substituted only toward allowlisted hosts. The cleanest confinement design I have found.
- **[e2b-dev/E2B](https://github.com/e2b-dev/E2B)** — Firecracker-based cloud sandboxes for AI code execution.
- **[daytonaio/daytona](https://github.com/daytonaio/daytona)** — Development environment manager. Noted with caution: AGPL-3.0 licensed, and its default sandboxes run privileged. The repo is archived (October 2026), so it cannot be starred; the Sandboxing & confinement list carries its successor, daytona/clients, in its place.
- **[openai/codex](https://github.com/openai/codex)** — OpenAI's coding agent. Its permission-profile projection onto OS sandboxes (Seatbelt, bubblewrap, seccomp) is the reference for argued deny-lists.
- **[microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit)** — Governance toolkit for agents: fail-closed policy verdicts, and an MCP tool scanner that detects rug-pulls.

## Orchestration and frameworks

- **[google/adk-python](https://github.com/google/adk-python)** — Google's Agent Development Kit. Its evaluation harness design is the standout.
- **[langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)** — Durable agent orchestration: checkpointing plus human-in-the-loop interrupts designed as one system.
- **[openai/openai-agents-python](https://github.com/openai/openai-agents-python)** — OpenAI's Agents SDK, with a clean tracing-processor design.
- **[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** — Gemini CLI. Its declared-subagent and fallback-routing declarations are worth studying.
- **[googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)** — MCP Toolbox for databases. Its authenticated-parameters pattern binds secrets outside the model's view.

## Memory and evaluation

- **[letta-ai/letta](https://github.com/letta-ai/letta)** — Agents with self-edited memory; its git-backed memory mode treats Markdown blocks as the source of truth.
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** — A memory layer for agents with a disciplined write pipeline. Note: it ships telemetry on by default — read the code before adopting.
- **[langfuse/langfuse](https://github.com/langfuse/langfuse)** — LLM observability: typed scores and judge linkage done right.
- **[google-deepmind/amplio](https://github.com/google-deepmind/amplio)** — An evaluation design standout: mechanically aggregated facts, schema-bound judgment, and an idempotent finalizer.

## What I built from these

Several of my own projects draw directly on this collection. Each one credits its sources in a `PROVENANCE` file in its repo:

- **[sentinel-confinement](https://github.com/OpenSesh95/sentinel-confinement)** — from sandbox-runtime and codex
- **[critic-harness](https://github.com/OpenSesh95/critic-harness)** — from amplio, langfuse, and adk-python
- **[memory-discipline](https://github.com/OpenSesh95/memory-discipline)** — from mem0 and letta
- **[aria-observation](https://github.com/OpenSesh95/aria-observation)** — from playwright
- **[local-ipc](https://github.com/OpenSesh95/local-ipc)** — from browser-harness
- **[gated-dispatch](https://github.com/OpenSesh95/gated-dispatch)** — from the governance toolkit and mcp-toolbox
- **[coordination-bus](https://github.com/OpenSesh95/coordination-bus)** — from agent-desktop, langgraph, openai-agents-python, and gemini-cli
