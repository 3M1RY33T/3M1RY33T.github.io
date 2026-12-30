---
title: Delroy
tagline: An agent harness you can leave alone with real work
summary: >
  A local-first agent harness: the runtime, policy and workflow machinery that
  turns a model into an agent you can hand real work to. One runtime on a
  machine you own, driven from the desktop, the browser, the command line, an
  iPhone and a pair of smart glasses.
problem_title: Why it exists
problem: >
  Most agent tools are a chat box with a tool loop attached: one agent, one
  context window, one shot. Give that something large and it reads until it
  runs out of room, then hands back a confident summary of half the job. A
  better prompt does not fix it. What is missing is machinery: a loop that
  survives many steps, a tool executor that can refuse, budgets that hold at
  every level, and a way to measure whether a change helped.
accent: "#F0BE62"
accent_wash: "rgba(240,190,98,0.14)"
icon: "/assets/img/projects/delroy.png"
icon_rounded: true
order: 2
date: 2026-06-18
status: active
stack: [Python, TypeScript, React Native, FastAPI, SQLite]
platforms: [macOS, Linux, iOS]

links:
  document: /documents/delroy.pdf
  phone: "+12494985366"
  phone_label: "+1 (249) 498-5366"

metrics_verified: 2026-12-12
diagrams:
  - id: surfaces
    title: "Five clients, one runtime"
    nodes:
      - id: desktop
        label: "Desktop"
        meta: "native window"
        row: 0
        detail:
          - "The desktop app is a native window over the same local server every other client talks to. It is not a second implementation of the agent loop, which is why a run started here can be watched, answered or stopped from any other client while it is still going."
          - "What the native app adds is trust rather than a different interface. It is a signed process that can hold operating system permissions such as accessibility and screen recording, and desktop control is granted to that process alone, so a stray terminal cannot borrow it."
        facts:
          - "same interface as the web client"
          - "holds the macOS permissions"
      - id: web
        label: "Web"
        meta: "workspace"
        row: 0
        detail:
          - "The web workspace is the full interface: chats, agents, pipelines, model routing, tasks, knowledge and settings. It reads the same event stream as the other clients, and the server does not know which one is reading."
          - "Beside the conversation sits the side panel, for the things a message column cannot draw. Tables, PDF pages, charts, diagrams, 3D models, SQLite databases, captured requests and a running dev server each open as a tab, and the whole panel can be pulled out into a window of its own."
        facts:
          - "event stream over HTTP"
          - "side panel for what a turn made"
      - id: cli
        label: "CLI"
        meta: "delroy"
        row: 0
        detail:
          - "The delroy command is the way in for scripts, scheduled jobs and anyone who lives in a terminal. It uses the same request path as every other client: no separate loop and no separate provider code, only a plainer rendering of the same events."
          - "A headless run ends its process the moment the turn ends. That one constraint shaped the runtime, because delegated work that is still in flight has to be collected before the process is allowed to exit rather than being quietly lost with it."
        facts:
          - "headless entry point"
          - "same request path as every client"
      - id: iphone
        label: "iPhone"
        meta: "React Native"
        row: 0
        detail:
          - "The iPhone app pairs with a machine through a one-time code, then follows every chat of every project on it. It is written in strict TypeScript with Expo and React Native, and it is for supervising: reading a run as it streams, answering a question, approving a plan or an edit."
          - "An approval card on the phone shows the actual change, and the answer it sends back is tied to that exact card. The app is tested end to end against a mock host that pairs, streams, asks, loses its connection and comes back, with no simulator needed."
        facts:
          - "pairs by one-time code"
          - "Expo SDK 55, React Native 0.83"
          - "end to end tests against a mock host"
      - id: glasses
        label: "Even G2"
        meta: "smart glasses"
        row: 0
        detail:
          - "The glasses app puts chat, live runs, plan review, approvals and spoken answers on a monochrome heads-up display. Stopping a run from your face stops it on your desk, because every client is looking at one run and not at a copy of it."
          - "The display font draws only four characters outside plain ASCII, and the phone preview hides that by using its own fonts. Three features shipped invisible that way, so now one module owns every special character and a test fails the build if another one appears anywhere else."
        facts:
          - "61 modules, 16 screens"
          - "4 safe glyphs, checked at build time"
      - id: server
        label: "local server"
        meta: "FastAPI, event streaming"
        row: 1
        detail:
          - "Every client talks to one server that runs on your Mac or as a service on a Linux machine. It streams a run event by event instead of waiting for one long response, and a slow client misses events rather than holding up the others or damaging shared state."
          - "Approvals are answered over this same surface, which is what lets the desk, the phone, the terminal and the glasses all reply to one card. Chats, runs and settings live in SQLite beside it, so the history stays on the machine that did the work."
        facts:
          - "473 API routes"
          - "40 SQLite tables"
          - "Mac app or Linux service"
      - id: runtime
        label: "agent runtime"
        meta: "streaming tool loop"
        row: 2
        detail:
          - "The runtime is the loop for one agent's turn: stream from the model, run a tool, feed the result back, repeat, and stop for the right reason. It receives its model call and its tool dispatcher from the caller, so it can be tested without a server or a network."
          - "Delegation runs in sequence, side by side or in the background, and every sub-agent draws on one shared allowance rather than getting a fresh one. The cap on how many run at once is about what a person can follow, because a turn spends nearly all of its time waiting."
        facts:
          - "streaming tool loop"
          - "one shared allowance"
          - "agents can hand work to agents"
      - id: pipeline
        label: "workflow engine"
        meta: "stages, lanes, gates"
        row: 2
        detail:
          - "Large work becomes a workflow of two to eight stages. A model drafts what each stage is for, then two pure functions decide whether the draft is legal. They cannot be argued with, which is the point: the model supplies judgment and the code supplies the rules."
          - "A stage that has read the repository can set how wide the next stage runs, one lane for each piece of real work. The last stage is always a gate, and it is staffed by a reviewer rather than by whoever wrote the code. The Workflows tab walks through one run."
        facts:
          - "2 to 8 stages, last one a gate"
          - "width decided at runtime"
      - id: subsystems
        label: "around the loop"
        meta: "browser, voice, tasks, phone line"
        row: 2
        detail:
          - "Around the loop sit the parts that let it reach things. A Chrome extension works in the browser you already use, a phone line answers calls and books times, voice is recognized and spoken locally, and tasks and automations run work on a schedule."
          - "Each one keeps its rules in code instead of in a prompt. The phone line's voice model never works out a time by itself: it offers slots the booking module produced and can only book one that module accepts. Scheduled prompts reuse the workflow engine rather than adding a second way to run things."
        facts:
          - "Chrome extension, no page scripting tool"
          - "local speech in and out"
          - "tasks, automations, MCP registry"
      - id: policy
        label: "policy layer"
        meta: "decided before the tool runs"
        row: 3
        detail:
          - "Every tool call passes through a policy that was fixed before the turn began. There are five permission modes, from read-only to automatic, and asking first is the default. A mode restricts what the executor will do, so it holds whatever the model decides to try."
          - "One credential blocklist is shared by every tool that touches a file. Text from web pages and outside servers is fenced and labelled as data, and any forged fence marks inside it are stripped first. The Safety tab covers what each of these does and does not protect against."
        facts:
          - "5 modes, ask is the default"
          - "one shared credential blocklist"
          - "outside text is fenced"
      - id: providers
        label: "model providers"
        meta: "13, local and hosted"
        row: 4
        detail:
          - "Thirteen providers sit behind one request path: Anthropic, OpenAI, Google, OpenRouter, DeepSeek, Kimi, Z.ai, Abacus and Ollama Cloud on the hosted side, and Ollama, LM Studio, vLLM and llama.cpp on hardware you own. The model is the part you swap."
          - "Each job inside Delroy can use a different one, from the chat itself to the summarizer to the reviewer that judges a finished run. A model that no price is known for is reported as unpriced rather than given a made-up cost, because a wrong figure looks exactly like a right one."
        facts:
          - "9 hosted, 4 local"
          - "a model per job"
          - "unknown prices stay unknown"
    edges:
      - [desktop, server]
      - [web, server]
      - [cli, server]
      - [iphone, server]
      - [glasses, server]
      - [server, runtime]
      - [server, pipeline]
      - [server, subsystems]
      - [pipeline, runtime]
      - [runtime, policy]
      - [policy, providers]
    steps: [desktop, web, cli, iphone, glasses, server, runtime, pipeline, subsystems, policy, providers]
    ascii: |
      ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
      │ Desktop │ │   Web   │ │   CLI   │ │ iPhone  │ │ Even G2 │
      └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘
           └───────────┴───────────┼───────────┴───────────┘
                      ┌────────────▼────────────┐
                      │      local server       │
                      │  event streaming, auth  │
                      └────────────┬────────────┘
             ┌─────────────────────┼─────────────────────┐
      ┌──────▼──────┐     ┌────────▼────────┐    ┌───────▼───────┐
      │    agent    │     │    workflow     │    │  around the   │
      │   runtime   │◄────┤     engine      │    │     loop      │
      └──────┬──────┘     └─────────────────┘    └───────────────┘
      ┌──────▼──────────────────────────────────────────┐
      │  policy layer: decided before the tool runs     │
      └──────────────────────┬──────────────────────────┘
      ┌──────────────────────▼──────────────────────────┐
      │  13 model providers, local and hosted           │
      └─────────────────────────────────────────────────┘
  - id: workflow
    title: "One request becoming a workflow"
    query: "Add promo codes to checkout"
    query_label: "asked"
    nodes:
      - id: draft
        label: "draft"
        meta: "a model proposes stages"
        row: 0
        detail:
          - "A model reads the request and proposes the stages, what each one is for and which agent should do it. The kind of work decides the shape: a request that only looks at something gets no implementation stage and no test stage, because there is nothing to build and nothing to run."
          - "At this point nobody has opened the repository, so the draft is allowed to describe the work but not to split it up. Splitting blind only ever divides by category, and a category such as input handling is not a list of files that anyone can own."
        facts:
          - "shape follows the kind of work"
          - "no blind splitting"
      - id: lint
        label: "lint"
        meta: "pure functions, no model"
        row: 1
        detail:
          - "The draft goes through a materializer and a linter, both pure functions with no model call inside. Between two and eight stages, gates never run in parallel, the last stage is a gate, and that gate is staffed by a reviewer who did not do the work."
          - "A stage may only name an agent that is actually installed. Membership in the installed set is the whole check, so an invented agent name never gets as far as the registry, and there is no clever wording that gets an illegal workflow through."
        facts:
          - "2 to 8 stages"
          - "invented agent names refused"
      - id: investigate
        label: "investigate"
        meta: "reads, then lists the work"
        row: 2
        detail:
          - "The first stage reads the code and publishes a work-list: each piece, what it is about, the exact files it needs, and which agent suits it. This is the only participant that knows one slice is a rendering problem and another is a storage problem."
          - "If that list is missing or unusable, the next stage runs as a single agent and says why in the log. For three rounds it said nothing, and a workflow that had collapsed to one agent looked exactly like one that had never asked to be wide."
        facts:
          - "work-list names files, not topics"
          - "every refusal gives a reason"
      - id: lanes
        label: "implement"
        meta: "one lane per piece"
        row: 3
        detail:
          - "The lanes work at the same time in one shared folder. Each owns the paths it declared and the tool executor refuses a write anywhere else, so there are no branches and no merge step, and a lane that needs a neighbour's class simply opens the real file and reads it."
          - "A writing lane does not get a shell. A redirect or a code generator can reach any file in the tree, and there is no reliable way to read a command and know what it will write. It gets live diagnostics after each edit instead, and the build waits for the next stage."
        facts:
          - "one shared folder, owned paths"
          - "shell withheld, not policed"
      - id: verify
        label: "verify"
        meta: "build and tests"
        row: 4
        detail:
          - "One agent now builds the whole thing and runs the tests, with every lane's work already in place. Because the lanes shared a folder there is nothing to merge first, so a failure here is a real failure in the code and not something the merge invented."
          - "If it fails, the findings go back to the implementation stage and the loop runs again, inside a budget that covers the whole workflow. A run that would pass its ceiling stops and reports instead of spending more to arrive at the same place."
        facts:
          - "rework loop with a ceiling"
          - "one budget for the whole run"
      - id: gate
        label: "gate"
        meta: "an independent verdict"
        row: 5
        detail:
          - "The last stage judges the result against what was asked, and it belongs to a reviewer who wrote none of it. This is the one judgment the whole run exists to produce, so it always thinks at full effort even when the gathering stages before it have been turned down."
          - "While all this runs you are not locked out. You can send a correction part way through and it reaches the lane that is working, which matters most on exactly the long runs where the only other choice would be to stop and lose everything."
        facts:
          - "nobody marks their own homework"
          - "never runs at reduced effort"
    edges:
      - [draft, lint]
      - [lint, investigate]
      - [investigate, lanes]
      - [lanes, verify]
      - [verify, gate]
    steps: [draft, lint, investigate, lanes, verify, gate]
    ascii: |
      "Add promo codes to checkout"
                 │
      ┌──────────▼──────────┐
      │ draft               │  a model proposes stages
      ├─────────────────────┤
      │ lint                │  pure functions decide if it is legal
      ├─────────────────────┤
      │ investigate         │  reads the code, publishes a work-list
      ├──────┬──────┬───────┤
      │ lane │ lane │ lane  │  one per piece, each owns its files
      ├──────┴──────┴───────┤
      │ verify              │  build and tests, back to the lanes on failure
      ├─────────────────────┤
      │ gate                │  a reviewer who wrote none of it
      └─────────────────────┘
tabs:
  - id: overview
    label: Overview
    shots:
      - image: /assets/img/delroy/core-agents.webp
        caption: "My own agents in 3D: every point is a note about an agent, its rules or a skill, linked around the core. Pipelines orbit outside."
        alt: Delroy's Core Agents view, a dense golden sphere of connected points around a glowing core
    bands: [problem, showcase, capabilities]
  - id: surfaces
    label: Clients
    heading: Five ways in, one runtime
    lede: >
      The clients are thin on purpose. Each one draws the same event stream
      and adds only what its own hardware is good at. Choose any layer of the
      chart to stay on it.
    diagram: surfaces
    shots:
      - image: /assets/img/delroy/iphone.webp
        caption: "The iPhone app: approving an edit, answering a question, and reviewing a plan. Captured against the test host, with sample chats."
        alt: Three iPhone screens showing an approval card with a code change, a question with two answers, and a plan waiting for review
      - image: /assets/img/delroy/cli-approval.webp
        caption: "The terminal app, full screen. Delroy found the login bug and waits for a yes before it changes the file. These are real runs on a small sample shop."
        alt: The Delroy terminal app showing a one line code change and buttons to allow it once, always allow it, deny it, or deny it with a reason
      - image: /assets/img/delroy/cli-finished.webp
        caption: "A finished job: what it added, how it was tested, and what the reviewer found."
        alt: The Delroy terminal app showing a finished report with sections named What was added and Proof it works
      - image: /assets/img/delroy/cli-plan.webp
        caption: "Plan mode. Read the plan, then build it or send it back."
        alt: The Delroy terminal app showing a plan for a refund feature with two buttons to build it and one to send it back
      - image: /assets/img/delroy/cli-question.webp
        caption: "When a choice is yours, it asks. Pick an answer, or write your own."
        alt: The Delroy terminal app asking what a discount code should do, with three answers and the first one picked
    notes:
      - title: One run, seen from anywhere
        body: >
          Start a run at the desk, read it on the phone, approve an edit from
          the glasses. No client owns a feature alone, because a client only
          draws what the server already sends.
      - title: Your own browser
        body: >
          The first version drove a separate headless browser. It was deleted
          for an extension that works in the Chrome you already use, because
          that is where the sign-ins and the real work are.
      - title: A phone line
        body: >
          Delroy also answers the phone. The voice model does the talking,
          and code decides the rest: which times are open, how long a call
          may last, and what may be booked.
          The number is at the bottom of this page.
  - id: agents
    label: Agents
    heading: The right agent, on the right model
    lede: >
      Delroy ships six core agents and eighteen role agents. A project is not
      tied to any of them: the chat picks whichever suits the request, and
      that agent can hand parts of the work to others.
    shots:
      - image: /assets/img/delroy/model-routing.webp
        caption: "Model routing: drag from a model to a job to use it there."
        alt: Delroy's model routing board, with models on the left connected by lines to the jobs they do
    notes:
      - title: A model per job
        body: >
          The board lists every job a model does inside Delroy, thirty in this
          build, from the chat to the reviewer that judges a finished run.
          Cheap models can gather while an expensive one decides.
      - title: Effort is two choices
        body: >
          How hard the model thinks and how the work is arranged are set
          separately. Thinking uses the provider's own seven levels.
          Arrangement runs from one agent alone to a workflow that sizes
          itself.
      - title: Built from the chat
        body: >
          When no installed agent fits, the chat searches the marketplace and
          the MCP registry and creates one in the same turn. Reuse comes
          first, because every new agent is one more to look after.
      - title: Memory that knows its place
        body: >
          Project memory comes from <a href="/projects/loci/">loci</a>, a separate
          project of mine, over MCP. Delroy asks it before searching, and it
          would sooner say nothing than answer from the wrong project.
  - id: workflows
    label: Workflows
    heading: The run decides its own shape
    lede: >
      For work too big for one turn, a model drafts the stages, plain code
      decides whether the draft is legal, and a stage that has read the
      repository decides how wide the next one runs.
    diagram: workflow
    shots:
      - image: /assets/img/delroy/pipeline-flow.webp
        caption: "A shipped pipeline in the editor. It waits for approval of the plan before it implements anything, and failures loop through a debugger."
        alt: A pipeline drawn as connected steps from a manual trigger through plan, approval gate, implement, QA, write tests and run tests, with a debug step
    notes:
      - title: The version that was deleted
        body: >
          Giving each lane its own git worktree is the obvious design. It was
          built and shipped behind a flag. Lanes that could not see each
          other's work invented their own versions of it, and the inventions
          collided at the merge.
        evidence: "44% of one run's spend came after its first failed merge"
      - title: Ownership replaced isolation
        body: >
          Lanes now share one folder and own their files. Where the split
          cannot be known in advance, a file belongs to whoever writes it
          first, and a second check refuses a write based on an old read.
      - title: Refuse, never truncate
        body: >
          If the work-list is longer than the lane limit, the stage runs as
          one agent. Cutting the list would leave files that nobody writes in
          a stage that still reports success.
  - id: safety
    label: Safety
    heading: What a turn may do is settled before it starts
    lede: >
      A prompt can ask an agent to behave. Only the code that runs its tools
      can make sure of it, so that is where Delroy's rules live.
    notes:
      - title: Five modes, enforced
        body: >
          Read, plan, ask, accept edits and auto. Ask is the default. The mode
          limits the tool executor and not the model, so changing the model's
          mind changes nothing.
      - title: An approval belongs to its card
        body: >
          Each approval carries a digest of the tool, the preview and the rule
          it would save. A wrong digest is always refused, so an old tab or a
          stray spoken yes cannot approve something else.
      - title: What that does not do
        body: >
          It guards against mistakes, not attackers. Someone who already holds
          the access token could read the card and answer it. The design notes
          say so, because calling it more would be overstating it.
      - title: Outside text is data
        body: >
          Web pages and outside servers can carry instructions meant for the
          model. Their text is fenced and labelled, and forged fence marks are
          removed first. It lowers the risk and does not end it.
      - title: No script in your pages
        body: >
          The browser tools once included running JavaScript in a page. It was
          removed at the source, not hidden behind a setting, and a test fails
          if it ever comes back.
      - title: Cloned repositories get less trust
        body: >
          A project may carry its own Delroy settings. A file that can only
          take abilities away is read freely. One that can grant permission or
          run a command waits until you say you trust the project.
      - title: Undo for files
        body: >
          Every edit saves the file as it was. Rewinding a chat puts the files
          back, and refuses if you have changed one yourself since.
  - id: measured
    label: Measured
    heading: Numbers that came from commands
    lede: >
      These figures were counted from the repository. The project document
      covers an earlier version and prints the commands behind its own.
    bands: [metrics]
    notes:
      - title: Eight turns out of thirty-three
        body: >
          After four rounds of fixing merges, I measured 351 turns. In one
          typical run, only 8 of 33 turns had changed a file. The bugs were in
          the merge code, but that was not why runs produced so little.
        evidence: "82M of 131M characters went to turns that changed nothing"
      - title: The obvious fix was backwards
        body: >
          Context was being compacted on almost every step. Raising the
          conversation budget looked like the answer, and measuring showed it
          would have cost two and a half times more.
        evidence: "over 1,500 elisions across 200 steps"
      - title: Break the fix on purpose
        body: >
          A fix counts only if its test fails when the fix is taken out. Doing
          that by hand turned up five places where every test passed and
          nothing was being checked.
      - title: Graded, not admired
        body: >
          58 graded tasks run against the harness, so a change to a prompt or
          to routing arrives with a result and not an impression.
  - id: depth
    label: In depth
    bands: [writeup]

metrics:
  - { label: Clients, value: "5", detail: "desktop, web, CLI, iPhone and glasses over one server" }
  - { label: Providers, value: "13", detail: "local and hosted, one request path" }
  - { label: Tests, value: "26,140", detail: "automated, across eleven tiers" }
  - { label: API routes, value: "473", detail: "on the one server every client uses" }
  - { label: Graded tasks, value: "58", detail: "for prompt and routing changes" }

capabilities:
  - title: Work from any screen
    body: >
      Desktop, browser, terminal, iPhone and smart glasses all follow the same
      run. Approve an edit from wherever you happen to be.
  - title: See what it made
    body: >
      Diagrams, databases, charts, PDFs, 3D models and running apps open
      beside the chat, so a result is something you look at and not a file
      path in a message.
  - title: Hand over something large
    body: >
      Big requests become workflows with several agents writing side by side,
      each owning its files, and an independent reviewer at the end.
  - title: Use the models you want
    body: >
      Thirteen providers, from hosted frontier models to one running on your
      own hardware, with a different model for each job if you like.
  - title: Reach outside the editor
    body: >
      It works in your own Chrome, runs on a schedule, listens and speaks, and
      answers a phone line.
  - title: Stay in charge
    body: >
      Asking first is the default. Approvals show the real change, edits can be
      rewound, and a long run can be corrected without stopping it.

showcase_title: The side panel
showcase:
  - image: /assets/img/delroy/side-panel-database.webp
    caption: "A database the agent built, drawn from the file itself. Click a table to see its rows."
    alt: A Delroy chat on the left and a diagram of six connected database tables on the right
  - image: /assets/img/delroy/side-panel-app.webp
    caption: "An app from an MCP server, live beside the chat that opened it. All sample data."
    alt: A release board with build health and a list of blockers, open beside a Delroy chat
  - image: /assets/img/delroy/side-panel-diagram.webp
    caption: "A diagram the agent drew, still editable."
    alt: An architecture diagram with an app, an API gateway, a cart service, payments, promotions and an orders database

post_match: [delroy]
---

## The idea

**The model is the interchangeable part. The harness is the product.** A model
that can call tools is not yet an agent you would leave alone with a
repository. What stands between the two is a loop that can run many steps
without losing the thread, a tool executor that can refuse, a policy that
decides what a turn may do before it does it, and budgets that hold from a
single turn up to a whole run.

Delroy makes two bets on top of that. The first is that **the run should decide
its own shape**, neither a fixed pipeline nor one agent with a bigger context
window. The second is that **method is the product**: fixes are checked by
breaking them, architectures are retired by measurement, and when a fix turns
out to have caused the next failure, that gets written down too.

## How it is put together

Five clients draw one event stream from one local server. Behind the server is
a single runtime, which a workflow engine can fan out into several stages and
several agents when the work calls for it.

**The layering rules are written into the modules.** The policy layer may never
import the runtime or the server, so a policy can be tested on its own. The
runtime is handed its model call and its tool dispatcher, so it imports nothing
from the server at all. Each rule sits in the module that carries it, with the
reason attached.

**It is concurrent, not parallel.** An agent's turn is almost entirely waiting,
first on a model and then on a command. Four agents at once are four open
sockets, not four busy cores. That sounds like a detail, and getting it
backwards is what cost the project a whole subsystem: isolating each agent in
its own checkout solved a hardware problem nobody had, and created the merge
failures that came with it.

## Trade-offs

**Sharing one folder means a writing lane cannot build or test itself.** It
gets live diagnostics after each edit, and the build belongs to the stage that
follows. The alternative was reading shell commands to guess what they would
write, which has no end.

**One process sets the limit.** Threads in a shared tree are right for the
number of agents a person can follow. Two hundred at once would need a
different design.

**Thin clients cannot have private features.** Everything a client shows has to
exist on the server first. It is slower to build that way, and it is what keeps
five clients from turning into five assistants.

**Building agents from the chat is easy to overdo.** Every new agent is one more
to maintain, so an installed one that genuinely fits always wins.

## What it got wrong

The most useful audit so far found that **much of Delroy's own verification was
not reaching real turns.** The checks existed and their tests passed, but a turn
could still edit code after its last passing test and call the job done. The
project document gives that a full section, including a measurement the repair
had not yet passed when it was written.

## What comes next

**Proof before "done".** A turn should end by showing what it changed, what it
checked and what is still unproven, on every path and not only the common one.

**Better work-lists.** A stage has to name each piece of work with its complete
list of files, and models do not do that reliably. When they fail the workflow
falls back to one agent, which is correct and slow.

**Agents that stay current.** The marketplace and the MCP registry move faster
than any installed agent, so improving one has to mean researching its field
again rather than editing it by hand.
