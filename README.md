# Curated Repos

**An annotated reading list of open-source agent infrastructure — what each project does, what it does well, and what I have taken from it.**

🎯 **TL;DR** — Nineteen projects across four themes: browser agents, sandboxing and confinement, orchestration and frameworks, and memory and evaluation. This is a reading list with opinions, not a dependency list. The same collection is filed as Lists on my profile, so it can be browsed either way.

## Unified register

This index is the public mirror of a single scored curation register (306 unique entries: this collection, a 56-repo website-building canon, and a 233-repo agent-infrastructure landscape watch, deduplicated). Every entry carries a lane (Curate/Study), a North Star score, and a verdict — adopt, study, watch, or retire. The register is the system of record; this README and the profile Lists are views of it.

## 🧭 How to read this list

Each entry is one line: the project, then the specific design decision that earned its place. Inclusion means I have studied it in depth, not that I use it in production — several entries carry explicit cautions (licensing, telemetry, archived status) where those matter.

```text
curated-repos
├── 🌐 Browser agents              driving real browsers, honestly reported
├── 📦 Sandboxing and confinement  boundaries an agent cannot talk its way past
├── 🧩 Orchestration and frameworks  durable runs, interrupts, tool plumbing
└── 🧠 Memory and evaluation       what agents remember, and how quality is judged
```

## 🌐 Browser agents

- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** — Browser automation with disciplined profile lifecycle: ephemeral by default, real profiles copied and never launched, and a fail-closed action policy that refuses what it cannot enforce.
- **[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)** — Desktop agent whose actionability gate and delivered / not-delivered / delivered-unverified disposition model set the standard for honest task reporting.
- **[browser-use/browser-harness](https://github.com/browser-use/browser-harness)** — Drives the user's real, logged-in Chrome through a local daemon with per-owner tab guards. Powerful, and custody-sharp by design.
- **[Steel-dev/steel-browser](https://github.com/Steel-dev/steel-browser)** — A browser API built for agents. Takeable as a whole; held back for now by a beta pin and an auth-less session surface.
- **[microsoft/playwright](https://github.com/microsoft/playwright)** — The browser automation standard. Its capability-typed tools and ARIA-snapshot observation model are the reference design for letting an AI actually see a page.

## 📦 Sandboxing and confinement

- **[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)** — Sandboxing with credential sentinel masking: secrets are replaced in-process and substituted only toward allowlisted hosts. The cleanest confinement design I have found.
- **[e2b-dev/E2B](https://github.com/e2b-dev/E2B)** — Firecracker-based cloud sandboxes for AI code execution.
- **[daytonaio/daytona](https://github.com/daytonaio/daytona)** — Development environment manager. Noted with caution: AGPL-3.0 licensed, and its default sandboxes run privileged. The repo is archived (October 2026), so it cannot be starred; the Sandboxing & confinement list carries its successor, daytona/clients, in its place.
- **[openai/codex](https://github.com/openai/codex)** — OpenAI's coding agent. Its permission-profile projection onto OS sandboxes (Seatbelt, bubblewrap, seccomp) is the reference for argued deny-lists.
- **[microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit)** — Governance toolkit for agents: fail-closed policy verdicts, and an MCP tool scanner that detects rug-pulls.

## 🧩 Orchestration and frameworks

- **[google/adk-python](https://github.com/google/adk-python)** — Google's Agent Development Kit. Its evaluation harness design is the standout.
- **[langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)** — Durable agent orchestration: checkpointing plus human-in-the-loop interrupts designed as one system.
- **[openai/openai-agents-python](https://github.com/openai/openai-agents-python)** — OpenAI's Agents SDK, with a clean tracing-processor design.
- **[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)** — Gemini CLI. Its declared-subagent and fallback-routing declarations are worth studying.
- **[googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)** — MCP Toolbox for databases. Its authenticated-parameters pattern binds secrets outside the model's view.

## 🧠 Memory and evaluation

- **[letta-ai/letta](https://github.com/letta-ai/letta)** — Agents with self-edited memory; its git-backed memory mode treats Markdown blocks as the source of truth.
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** — A memory layer for agents with a disciplined write pipeline. Note: it ships telemetry on by default — read the code before adopting.
- **[langfuse/langfuse](https://github.com/langfuse/langfuse)** — LLM observability: typed scores and judge linkage done right.
- **[google-deepmind/amplio](https://github.com/google-deepmind/amplio)** — An evaluation design standout: mechanically aggregated facts, schema-bound judgment, and an idempotent finalizer.

## 🌍 Website Building

A second collection, added December 2026: the building blocks for making websites — frameworks, build tools, UI components, visual and motion libraries, typography and icons, backends, and the end-to-end tooling around them. The same 55 projects are filed as one starred list, [Website Building](https://github.com/stars/OpenSesh95/lists/website-building), so the collection can be browsed either way. One further pick, pocketbase/pocketbase, is named in the backend group below but is not in the starred list: the repository is archived, and GitHub does not allow starring archived repositories.

### 🏗️ Frameworks

- **[withastro/astro](https://github.com/withastro/astro)** — Content-first web framework shipping minimal JavaScript by default.
- **[vercel/next.js](https://github.com/vercel/next.js)** — React framework for full-stack web applications.
- **[nuxt/nuxt](https://github.com/nuxt/nuxt)** — Vue framework for full-stack web applications.
- **[sveltejs/kit](https://github.com/sveltejs/kit)** — Svelte framework for building web applications.
- **[11ty/eleventy](https://github.com/11ty/eleventy)** — Simple static site generator.
- **[gohugoio/hugo](https://github.com/gohugoio/hugo)** — Fast static site generator written in Go.
- **[remix-run/react-router](https://github.com/remix-run/react-router)** — Routing and data loading for React applications.
- **[solidjs/solid-start](https://github.com/solidjs/solid-start)** — SolidJS meta-framework for web applications.

### 🔧 Build tools

- **[vitejs/vite](https://github.com/vitejs/vite)** — Frontend build tool and dev server.
- **[evanw/esbuild](https://github.com/evanw/esbuild)** — Extremely fast JavaScript bundler and minifier.
- **[rollup/rollup](https://github.com/rollup/rollup)** — JavaScript module bundler.
- **[biomejs/biome](https://github.com/biomejs/biome)** — Formatter and linter for web projects.

### 🧱 UI libraries and components

- **[facebook/react](https://github.com/facebook/react)** — Library for building user interfaces from components.
- **[vuejs/core](https://github.com/vuejs/core)** — Progressive framework for building user interfaces.
- **[sveltejs/svelte](https://github.com/sveltejs/svelte)** — Component framework that compiles to efficient JavaScript.
- **[tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss)** — Utility-first CSS framework.
- **[shadcn-ui/ui](https://github.com/shadcn-ui/ui)** — Copy-in component collection built on Radix and Tailwind.
- **[radix-ui/primitives](https://github.com/radix-ui/primitives)** — Unstyled, accessible UI primitives.
- **[mui/material-ui](https://github.com/mui/material-ui)** — Material Design components for React.
- **[chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui)** — Accessible component library for React.
- **[ant-design/ant-design](https://github.com/ant-design/ant-design)** — Enterprise UI design system and React components.

### 📊 Visual and motion

- **[d3/d3](https://github.com/d3/d3)** — Data visualization library for the web.
- **[observablehq/plot](https://github.com/observablehq/plot)** — Concise grammar-of-graphics plotting library.
- **[apache/echarts](https://github.com/apache/echarts)** — Interactive charting and visualization library.
- **[recharts/recharts](https://github.com/recharts/recharts)** — Composable charting library for React.
- **[chartjs/Chart.js](https://github.com/chartjs/Chart.js)** — Canvas-based charts for common chart types.
- **[mrdoob/three.js](https://github.com/mrdoob/three.js)** — 3D graphics library for the browser.
- **[pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber)** — React renderer for three.js scenes.
- **[greensock/GSAP](https://github.com/greensock/GSAP)** — Animation library for web interfaces.
- **[motiondivision/motion](https://github.com/motiondivision/motion)** — Animation library for React and JavaScript.
- **[airbnb/lottie-web](https://github.com/airbnb/lottie-web)** — Renders After Effects animations as lightweight web animation.

### 🎨 Aesthetic: type, icons, CSS

- **[animate-css/animate.css](https://github.com/animate-css/animate.css)** — Ready-made CSS animations.
- **[postcss/postcss](https://github.com/postcss/postcss)** — Tool for transforming CSS with plugins.
- **[vercel/geist-font](https://github.com/vercel/geist-font)** — Geist typeface family.
- **[rsms/inter](https://github.com/rsms/inter)** — Inter typeface, designed for screens.
- **[lucide-icons/lucide](https://github.com/lucide-icons/lucide)** — Open-source icon library.
- **[tailwindlabs/heroicons](https://github.com/tailwindlabs/heroicons)** — Hand-crafted SVG icons.
- **[simple-icons/simple-icons](https://github.com/simple-icons/simple-icons)** — Brand icons as SVG.

### 🗄️ Backend and data

- **[honojs/hono](https://github.com/honojs/hono)** — Small, fast web framework for edge and server runtimes.
- **[fastify/fastify](https://github.com/fastify/fastify)** — Fast, low-overhead Node.js web framework.
- **[expressjs/express](https://github.com/expressjs/express)** — Minimal Node.js web framework.
- **[nestjs/nest](https://github.com/nestjs/nest)** — Structured Node.js framework for server applications.
- **[trpc/trpc](https://github.com/trpc/trpc)** — End-to-end typesafe APIs without schemas or code generation.
- **[prisma/prisma](https://github.com/prisma/prisma)** — Type-safe database ORM and migration tooling.
- **[drizzle-team/drizzle-orm](https://github.com/drizzle-team/drizzle-orm)** — TypeScript ORM with a SQL-like query builder.
- **[supabase/supabase](https://github.com/supabase/supabase)** — Open-source backend platform built on Postgres.
- **[pocketbase/pocketbase](https://github.com/pocketbase/pocketbase)** — Single-file backend with database, auth, and file storage. Archived, so it cannot be starred and is not in the Website Building list.
- **[strapi/strapi](https://github.com/strapi/strapi)** — Headless CMS for building content APIs.

### 🚀 End-to-end: test, docs, deploy, analytics

- **[microsoft/playwright](https://github.com/microsoft/playwright)** — Browser automation and end-to-end testing.
- **[cypress-io/cypress](https://github.com/cypress-io/cypress)** — End-to-end testing framework for web applications.
- **[storybookjs/storybook](https://github.com/storybookjs/storybook)** — Workshop for building and testing UI components in isolation.
- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** — Browser automation built for AI agents.
- **[cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk)** — Tooling for building and deploying Cloudflare Workers.
- **[withastro/starlight](https://github.com/withastro/starlight)** — Documentation site framework built on Astro.
- **[facebook/docusaurus](https://github.com/facebook/docusaurus)** — Documentation site generator.
- **[umami-software/umami](https://github.com/umami-software/umami)** — Privacy-focused web analytics.
## 🔨 What I built from these

Several of my own projects draw directly on this collection, and credit their sources in provenance notes in their repos. The public one:

- **[gated-dispatch](https://github.com/OpenSesh95/gated-dispatch)** — approval-gated model dispatch with verification and a cost ledger, drawing on the governance toolkit and MCP Toolbox entries above.
- **[gated-dispatch-langgraph](https://github.com/OpenSesh95/gated-dispatch-langgraph)** — the same control loop re-expressed as a LangGraph state machine.

Other derived projects (confinement, critique, memory, observation, and local IPC experiments) are private for now; they are named here so the lineage is on record, and will link when they publish.

## 🗂️ Folder map

```text
curated-repos/
├── README.md     this index — the whole repo
├── LICENSE       MIT
└── CODEOWNERS
```

There is no code to run. The repo is the document.

## 📜 Version history

- **2026-11-29** — index in its four-theme form.
- **2026-12-16** — README restructured; license and ownership files added. Entries unchanged in substance.
- **2026-12-17** — Website Building collection added: 55 projects in the starred list, grouped by layer, with pocketbase/pocketbase named as archived and unstarrable.

## 📄 License

MIT — see [LICENSE](LICENSE). The linked projects keep their own licenses; check each one before adopting, as the entries note where that bites.
