---
title: Delroy
tagline: A local agent workspace that builds its own agents
summary: >
  A local-first agent workspace with four client surfaces, one local server,
  an agent marketplace and MCP registry, a pipeline engine, and a project
  memory that survives between sessions. Nothing leaves the machine but the
  model call.
problem: >
  Most agent tools ask you to pick a model, then hand you a single assistant
  that is supposed to do everything. Delroy inverts that: four clients drive
  one runtime over a local server, and when no installed agent fits a job,
  you can build a new one from the chat itself.
accent: "#60A5FA"
accent_wash: "rgba(96,165,250,0.14)"
icon: "/assets/img/projects/delroy.png"
icon_rounded: true
order: 2
date: 2026-06-18
status: active
stack: [Python, TypeScript, SQLite, FastAPI]
platforms: [macOS, Linux]

links:
  document: /assets/Delroy-Project-Document.pdf
  phone: "+12494985366"
  phone_label: "+1 (249) 498-5366"

metrics_verified: 2026-09-22
diagrams:
  - id: surfaces
    title: "Four clients, one runtime"
    nodes:
      - id: desktop
        label: "Desktop"
        meta: "native shell"
        row: 0
        detail:
          - "The desktop shell is a native window pointed at the same local HTTP server every other surface talks to. It is a client of the server's NDJSON event stream rather than a second implementation of the agent loop, which is what lets the same run be watched from any surface at once."
          - "The one manual gate in the release checklist lives here: whether the embedded browser engine honours the cookie handoff depends on a header the real engine emits, which cannot be unit-tested. Every failure mode is written to fail closed, so a spurious header produces a loud 403 rather than a silent bypass."
        facts:
          - "native window"
          - "cookie handoff, fail-closed"
      - id: web
        label: "Web"
        meta: "workspace"
        row: 0
        detail:
          - "The web workspace is the browser client, a consumer of the same NDJSON stream as the desktop shell, the CLI and the glasses app. The server does not know which client is reading, and a slow client simply misses events rather than corrupting shared state."
          - "It is also where browser mode runs: a standalone subsystem that drives a Delroy-owned Chrome over the DevTools Protocol, reading pages as structured text and acting on elements by reference. It needs none of desktop control's screen-recording or accessibility permissions, so it works here where the desktop operator cannot."
        facts:
          - "browser client"
          - "browser mode over DevTools Protocol"
      - id: cli
        label: "CLI"
        meta: "delroy"
        row: 0
        detail:
          - "delroy is the command-line entry point, the surface every headless invocation goes through. A run started with --print exits the process the moment the turn ends, which is the exact constraint that shaped how delegated sub-turns are kept alive elsewhere in the runtime."
          - "It speaks the same request path as every other surface: no separate agent loop, no separate provider integration, just a thinner rendering of the NDJSON stream the server already produces for everyone."
        facts:
          - "headless entry point"
          - "same request path as every surface"
      - id: glasses
        label: "Even G2"
        meta: "glasses companion"
        row: 0
        detail:
          - "The Even G2 companion renders chat, both effort axes, permission modes, task lists, live run mirroring, plan review and approval, and spoken answers onto a monochrome heads-up display. That display can draw exactly four non-ASCII glyphs, which is why one module is the only place permitted to contain a non-ASCII character."
          - "Every screen renders through one sanitizing boundary, and a test parses every other module and fails the build on a stray glyph. Cross-device mirroring is reference-counted, so stopping a run from your face stops it on your desk."
        facts:
          - "monochrome heads-up display"
          - "4 safe glyphs, one sanitizing boundary"
      - id: server
        label: "local HTTP server"
        meta: "NDJSON streaming, bearer + cookie auth"
        row: 1
        detail:
          - "The local server is what every surface talks to: around 200 routed endpoints, streaming NDJSON so a client renders a run event by event rather than waiting on one response. It authenticates two ways, a bearer token for programmatic clients and a cookie handoff for the native shell, with every cross-site failure mode written to fail closed."
          - "Approvals resolve over this same surface, which lets the desktop, a phone, the CLI and a pair of glasses all answer one card. Each card carries a digest over the tool, the preview and the suggested rule, so a surface that never rendered the card cannot reproduce it, and approving something unseen stops being possible."
        facts:
          - "~200 endpoints"
          - "NDJSON streaming"
          - "bearer + cookie auth"
      - id: runtime
        label: "agent runtime"
        meta: "streaming tool loop"
        row: 2
        detail:
          - "The runtime is the streaming, multi-step, tool-calling loop for one agent's turn. It runs on concurrency, not parallelism: a turn is almost entirely waiting, on a model reply then a shell command, so several sub-turns in flight are sockets held open, not cores doing arithmetic."
          - "Delegation runs three ways, sequential, concurrent and asynchronous, with depth capped and every branch drawing one shared allowance ledger rather than a fresh budget. Agents are first-class, portable artifacts: any agent can delegate to any other through one unified tool, and agents can create, revise and retool other agents."
        facts:
          - "streaming tool loop"
          - "sequential, concurrent, async delegation"
          - "one shared allowance ledger"
      - id: pipeline
        label: "pipeline engine"
        meta: "stages · lanes · gates · rework"
        row: 2
        detail:
          - "The pipeline engine builds multi-stage workflows: a routing prompt shapes the stages, and the draft passes through two pure functions, a materializer and a linter, so it cannot be talked into an illegal shape. Two to eight stages, the last always a gate, never staffed by whoever did the work."
          - "The top level lets a stage discover its own width at runtime: a stage that has read the repository publishes a work-list, and a later stage fans one lane per item, refusing rather than guessing where unusable. The model drafts the semantics; a pure function forces the legality."
        facts:
          - "2-8 stages, gate always last"
          - "width discovered at runtime"
          - "materializer + linter, pure functions"
      - id: subsystems
        label: "subsystems"
        meta: "backlog · automations · MCP · voice · browser"
        row: 2
        detail:
          - "The backlog is a cross-project to-do list with dependencies and a fail-closed judge. Automations are scheduled prompts modelled as a synthetic single-stage pipeline, one runtime rather than a second execution path. MCP keeps a local registry searchable in roughly twelve milliseconds."
          - "Voice runs locally, whisper.cpp for recognition and piper for speech, with spoken approvals and a silence gate. Browser mode drives a Delroy-owned Chrome over the DevTools Protocol, with element references issued once and never reused, so a stale reference reports an error instead of landing on whatever now occupies that position."
        facts:
          - "backlog with fail-closed judge"
          - "MCP registry search ~12ms"
          - "whisper.cpp + piper"
          - "browser over DevTools Protocol"
      - id: policy
        label: "policy layer"
        meta: "run_policy · permission_rules · sensitive_paths"
        row: 3
        detail:
          - "Five permission modes gate mutation: auto, ask (the default), accept-edits, read and plan. Plan mode is enforced, not suggested: an agent cannot submit a plan without having first asked the user a question or declared the decisions it made unilaterally, and the gate counts the cards actually drawn, not the intent."
          - "One credential blocklist is shared by every tool that touches a file, because the guard was originally built inside the wrong one of two coexisting file-tool implementations. Untrusted content is fenced with sentinel markers, forged markers stripped first, so an injection cannot spoof a source it did not come from."
        facts:
          - "5 modes, ask is default"
          - "one shared credential blocklist"
          - "untrusted content fenced"
      - id: providers
        label: "model providers"
        meta: "13 · local and hosted"
        row: 4
        detail:
          - "The provider registry lists thirteen providers: ollama, openrouter, openai, anthropic, google, deepseek, ollama_cloud, kimi, zai, abacus, lmstudio, vllm and llamacpp. The local three, lmstudio, vllm and llamacpp, differ in exactly two ways: the base URL is configuration rather than a constant, and a missing key is normal."
          - "Provider choice stays independent of where Delroy runs: the server binds locally and nothing leaves the machine except the model call itself, so local execution constrains the deployment, not which provider a run may call."
        facts:
          - "13 providers"
          - "local: lmstudio, vllm, llamacpp"
          - "nothing leaves but the model call"
    edges:
      - [desktop, server]
      - [web, server]
      - [cli, server]
      - [glasses, server]
      - [server, runtime]
      - [server, pipeline]
      - [server, subsystems]
      - [pipeline, runtime]
      - [runtime, policy]
      - [policy, providers]
    steps: [desktop, web, cli, glasses, server, runtime, pipeline, subsystems, policy, providers]
    ascii: |
      ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌────────────┐
      │  Desktop  │  │    Web    │  │    CLI    │  │  Even G2   │
      │  (native  │  │ workspace │  │  (delroy) │  │  glasses   │
      │   shell)  │  │           │  │           │  │  companion │
      └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────┬──────┘
            │              │              │              │
            └──────────────┴──────┬───────┴──────────────┘
                                  │
                     ┌────────────▼─────────────┐
                     │   Local HTTP server      │
                     │   NDJSON streaming,      │
                     │   bearer + cookie auth   │
                     └────────────┬─────────────┘
                                  │
            ┌─────────────────────┼─────────────────────┐
      ┌─────▼──────┐    ┌─────────▼────────┐   ┌────────▼────────┐
      │   Agent    │    │    Pipeline      │   │  Subsystems     │
      │  runtime   │◄───┤    engine        │   │  backlog,       │
      │ streaming  │    │  stages · lanes  │   │  automations,   │
      │ tool loop  │    │  gates · rework  │   │  MCP, voice,    │
      │            │    │                  │   │  browser        │
      └─────┬──────┘    └──────────────────┘   └─────────────────┘
            │
      ┌─────▼──────────────────────────────────────────┐
      │  Policy layer: run_policy, permission_rules,   │
      │  sensitive_paths, untrusted_content            │
      └──────────────────────┬─────────────────────────┘
                             │
      ┌──────────────────────▼─────────────────────────┐
      │  model providers, local and hosted             │
      └────────────────────────────────────────────────┘
tabs:
  - id: overview
    label: Overview
    bands: [problem, capabilities]
  - id: architecture
    label: Architecture
    heading: Four clients, one runtime
    lede: >
      A desktop app, a browser workspace, a CLI and a pair of smart glasses
      are four clients of the same local server, not four implementations.
      The chart walks down the stack on its own; choose any layer to stay on
      it.
    diagram: surfaces
    notes:
      - title: The layering is enforced by the import graph
        body: >
          The policy layer may never import the runtime or the server. That
          rule is written into the modules themselves with its reason
          attached, and the import graph obeys it, which makes it a property
          of the build rather than a convention asking politely.
      - title: Concurrency, not parallelism
        body: >
          A turn is almost entirely waiting, on a model reply then a shell
          command, so several sub-turns in flight are sockets held open, not
          cores doing arithmetic. The fan-out limit is a legibility, not a
          hardware, ceiling.
      - title: Ownership is taken, not declared
        body: >
          A partitioner cannot know the split in advance for ad-hoc
          delegation, so a lane claims a file the first time it writes one.
          Exclusion alone leaves a lost-update window, so a staleness check
          guards it alongside.
  - id: agents
    label: Agents
    heading: Building agents from the chat
    lede: >
      When no installed agent fits a job, the chat researches the marketplace
      and the MCP registry and creates a new one, in the same turn.
    notes:
      - title: Reuse before you build
        body: >
          The tiebreaker is strict: reuse an installed agent whenever one
          genuinely fits, and plan a new one only when nothing suitable
          exists. Every created agent is roster the user must maintain.
      - title: Grounded in what is available now
        body: >
          An agent is built from real marketplace and registry results, never
          invented ones. A backend that needs no credentials works the moment
          the agent exists.
      - title: Improving an agent re-grounds it
        body: >
          An agent's framework and tooling go stale as the catalogs grow, so
          improving one means re-researching its domain rather than editing
          it by hand.
  - id: measured
    label: Measured
    heading: Numbers that came from commands
    lede: >
      Every figure below was produced by a command against the repository,
      and the appendix of the project document carries the raw output.
    bands: [metrics, terminal]
  - id: depth
    label: In depth
    bands: [writeup]

metrics:
  - { label: Clients, value: "4", detail: "desktop, web, CLI and glasses over one server" }
  - { label: Providers, value: "13", detail: "local and hosted, one request path" }
  - { label: Endpoints, value: "~200", detail: "on the local HTTP server" }
  - { label: Local, value: "first", detail: "nothing leaves the machine but the model call" }

capabilities:
  - title: Four clients, one runtime
    body: >
      A native desktop shell, a web workspace, a CLI and a smart-glasses
      companion all drive the same agent loop over a local HTTP server. The
      harness runs where the code does, and nothing leaves the machine but
      the model call.
  - title: Build your own agents from the chat
    body: >
      When no installed agent fits a job, the chat researches the agent
      marketplace and the MCP registry and creates a new one, persona, rules,
      skills and tool backends, in the same turn. A project is never tied to
      one agent.
  - title: Pipelines with a verification contract first
    body: >
      Multi-stage workflows are designed around a contract written before any
      stage: a deterministic fixture, mocked responses, and assertions that
      prove observable behaviour. A plan is validated before it is shown, and
      a failing contract fails loudly rather than quietly.
  - title: Safety as a layer, not a vibe
    body: >
      Five permission modes gate mutation, with ask as the default. One
      credential blocklist is shared by every tool that touches a file, and
      untrusted content is fenced so an injection cannot spoof a source it
      did not come from.

showcase:
  - image: /assets/img/delroy-graph.png
    caption: The project knowledge graph, built once and reused across sessions.
    alt: A node and edge graph of a codebase
  - image: /assets/img/delroy-pipeline-showcase-1.png
    caption: "A pipeline run: stages, fan-out lanes, gates, and where the run actually is."
    alt: Delroy's pipeline interface showing workflow stages in progress

post_match: [delroy]
---

## How it works

The organizing idea is that **four clients drive one runtime over a local
server.** A native desktop shell, a web workspace, a CLI and a smart-glasses
companion are four consumers of the same NDJSON event stream, not four
implementations of the agent loop. The server does not know which client is
reading, and a slow client simply misses events rather than corrupting shared
state.

Behind the server sits one runtime: a streaming, multi-step, tool-calling
agent loop that can fan itself out into a multi-stage, multi-agent workflow
when the work warrants it. The distinctive property is that **agents are
built, not requested.** When no installed agent fits a job, the chat
researches the agent marketplace and the MCP registry and creates a new one,
persona, rules, skills and tool backends, in the same turn. A project is not
tied to one agent: Delroy picks whichever suits each request, and that agent
can delegate parts of the work to others.

**The layering rules are written into the modules themselves.** The policy
layer may never import the runtime or the server, so policies stay trivially
unit-testable. The agent runtime receives its completion callable and its
tool dispatcher from the caller, so it imports nothing from the server at
all. Each rule is stated in the module that carries it, with the reason
attached, and the import graph obeys them.

**Pipelines are designed around a verification contract written first.** A
multi-stage workflow mixes deterministic stages, fetching, branching and
running commands, with agent stages for judgment and generation. Before any
stage is written, the contract is decided: a deterministic fixture, mocked
responses for every network stage, and assertions that prove observable
behaviour. A plan is validated before it is shown, and a failing contract
fails loudly rather than quietly.

## Trade-offs

**One server means a surface can never own a capability alone.** The
trade-off is that a client is deliberately thin: it renders the NDJSON stream
the server already produces and adds only its own affordances. That is what
keeps the four surfaces one assistant rather than four.

**Building agents from the chat is powerful and easy to overuse.** Every
created agent is roster the user must maintain, so the tiebreaker is strict:
reuse an installed agent whenever one genuinely fits, and plan a new one only
when nothing suitable exists.

**A shared working tree means a lane can never write outside its claim.** The
obvious answer, a git worktree per lane, was built, shipped behind a flag and
then deleted, because the isolation caused the failure: agents that cannot
see each other's work invent it, and the inventions collide at merge.
Ownership on first write replaced it, and a staleness check guards the
lost-update window it leaves.

## What I would do next

**The model does not yet reliably publish file-level work-lists.** A planning
stage is asked to emit, per workstream, an identifier, a focus and a complete
list of files. When it emits nothing, the widener finds no work-list and the
implementation stage falls back to a single agent: the machinery is correct
and completely inert. Four required fields in one artifact may simply be too
much to ask.

**A live fan-out canary is owed, and its pass criterion is one number.** The
share of lane turns that change at least one file. Offline tests can prove
the partitioning, the enforcement and the failure semantics; they cannot
prove a model will cooperate.

**The marketplace and registry evolve faster than any installed agent.** An
agent's framework and tooling go stale as the catalog grows, so improving an
agent means re-grounding it in what is available now rather than editing it
by hand.

**The verification contract is the part that most rewards care.** A weak plan
does not fail quietly; it fails expensively, triggering bounded repair and a
revised proposal. Designing the contract first is what keeps that from
happening.
