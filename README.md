# Cybertron Agentic AI Framework 🧠🤖  
*A small, opinionated OS for LLMs, SLMs and humans — in the spirit of "Attention Is All You Need".*

> Transformers (the paper) gave us the architecture.  
> Transformers (the robots) give us the metaphor.  
> Cybertron ties them together into a way of working.

---

## 1. Why Cybertron? A tribute to the Transformer origin

This framework is a deliberate tribute to the original **Transformer** architecture —  
the "Attention Is All You Need" paper that kicked off the modern LLM era.

In the paper:

- A model is built from **multiple heads** and **specialized sub-layers**  
- Each head attends to different aspects of the same input  
- The power comes from **parallel, specialized processing** plus clear wiring

In this repo, we reinterpret that idea at the **workflow** level:

- Instead of one giant "do-everything" assistant,  
  we use multiple **Autobots** (agents) with **narrow, well-defined roles**  
- Each agent is like a "head" in multi-head attention:  
  it focuses on a specific part of the task (strategy, code, debug, UI, tools, memory)  
- The wiring between them is made explicit via:
  - A **Constitution**: `agents/ALLSPARK.md`
  - A **Protocol**: `agents/data_tracks.md`
  - A set of **Role Guides**: `agents/roles/*.md`

Cybertron is not a metaphor slapped on top of random prompts.  
It is a **structured way** to turn the Transformer idea —  
"many focused components, clearly wired" —  
into a **human + multi-agent collaboration pattern** for real projects.

---

## 2. What this repo is (and is not)

**This repo IS:**

- A **lightweight "Agentic OS"** made of Markdown files  
- A way to keep:
  - strategy  
  - specs  
  - tasks  
  - code responsibilities  
  - debug policy  
  - memory  
  from collapsing into one big chat history
- A pattern that works across:
  - ChatGPT Desktop / MCP
  - VS Code + Copilot
  - Gemini / Antigravity for UI
  - Your own backends / SLM / tools

**This repo is NOT:**

- A giant Python framework  
- A replacement for LangChain / AutoGen / LangGraph  
- A "one model to rule them all" prompt

Think of it as a **Constitution + Protocol + Role Cards**  
you drop into any serious repo to stop your AI stack from becoming Chaos-as-a-Service.

---

## 3. Core idea: from multi-head attention to multi-agent Autobots

Instead of "one giant agent that does everything", Cybertron OS splits work into clear roles:

- **Human (Optimus Prime)** – owner, final decision maker.  
- **Prowl** – Strategy Core: PRD, system design, task routing.  
- **Ironhide** – code implementation (no product decisions).  
- **Ratchet** – debug & QA, minimal fixes only.  
- **Bumblebee** – UX / UI flows and screens.  
- **Wheeljack** – tools, scripts, MCP / SLM prototypes (in sandbox).  
- **Teletraan-1** – memory, logs, history.

If you squint a little:

- Prowl = a "planning head"  
- Ironhide = a "code-generation head"  
- Ratchet = an "error-detection head"  
- Bumblebee = a "presentation / interface head"  
- Wheeljack = a "tool-calling / experimentation head"  
- Teletraan-1 = a "long-term context / retrieval head"

We don't hard-code this into a single monolithic model. Instead we:

1. Keep models modular — ChatGPT, Copilot, Gemini, Claude, your own SLM…  
2. Give each of them a **role spec** (a Markdown "head definition")  
3. Wire them together via **Data Tracks**:

   - `TRACK_ID`
   - `FROM`, `TO`
   - `DIRECTIVE` (what to do, in imperative verbs: `GENERATE_CODE`, `DIAGNOSE_ERROR`, …)  
   - `STATUS` (`SUCCESS / FAILED / BLOCKED / REJECTED`, etc.)

Every task is a **Data Track** with a unique `TRACK_ID` and a clear contract.  
All communication goes through **Prowl** (hub-and-spoke),  
so agents don't randomly talk to each other and drift.

---

## 4. Building blocks

The OS is built around three types of documents:

1. **Constitution – `agents/ALLSPARK.md`**  
   - Global rules: safety, sandbox boundaries, Energon (resource) discipline  
   - Who is allowed to change architecture and when  
   - What is explicitly forbidden (destructive ops, wild refactors, etc.)

2. **Protocol – `agents/data_tracks.md`**  
   - Text-based schema for requests and responses  
   - Defines:
     - `[TRACK_ID]`, `[FROM]`, `[TO]`, `[DIRECTIVE]`, `[PRIORITY]`, …  
     - Response fields: `[STATUS]`, `[ERROR_CODE]`, `[OUTPUT]`, `[NOTES]`

3. **Role Guides – `agents/roles/*.md`**  
   - One file per Autobot:
     - `PROWL.md`, `IRONHIDE.md`, `RATCHET.md`, `BUMBLEBEE.md`, `WHEELJACK.md`, `TELETRAAN-1.md`
   - Each file explains:
     - What this agent **should** do  
     - What it **must not** do  
     - How it should interpret Data Tracks

---

## 5. Directory layout & minimal setup

A full setup might look like this:

```text
project-root/
  agents/
    ALLSPARK.md
    data_tracks.md
    MEETS_log.md
    roles/
      PROWL.md
      IRONHIDE.md
      RATCHET.md
      BUMBLEBEE.md
      WHEELJACK.md
      TELETRAAN-1.md

  specs/          # PRD / architecture / operator model / UI / experiments
  code/           # Actual code (Ironhide's territory)
  design/         # Bumblebee's flows / mockups
  sandbox/        # Wheeljack's lab (prototypes, MCP/SLM demos)
  tests/          # unit / integration / e2e
  issues/         # BUG_YYYYMMDD_XX.md
  memory/         # Teletraan-1 (tasks, mistakes, patterns, sessions)
```

**Minimal setup** — to start using Cybertron OS you only need:

- `agents/ALLSPARK.md`
- `agents/data_tracks.md`
- `agents/roles/*.md`

Everything else (`specs/`, `memory/`, `sandbox/`, …) can grow as the project matures.

**Quick start:**

1. Copy the `agents/` folder into your repo.
2. Assign each agent to different tools (ChatGPT, Copilot, Gemini, etc.).
3. Start a new task by creating a Data Track with a unique `TRACK_ID`  
   (e.g. in a `data_tracks/` or `orders/` folder, depending on your setup).
4. Follow the rules in `ALLSPARK.md` and the schema in `data_tracks.md`.

---

## 6. Example workflow (digital clock feature)

A simple, concrete flow:

1. **Human (Optimus Prime)**  
   "I want a digital clock on the main trading dashboard."

2. **Prowl (Strategy Core)**  
   - Reads `ALLSPARK.md` and `data_tracks.md`
   - Writes a small PRD / architecture note into `specs/`
   - Emits Data Tracks:
     - `DESIGN_SCREEN_FLOW` → Bumblebee
     - `GENERATE_CODE` → Ironhide
     - (Optional) `ADD_E2E_TEST` → Ratchet or a test agent

3. **Bumblebee (UX / UI)**  
   - Designs where the clock lives, how it behaves (time zones, format, theme)
   - Saves artifacts under `design/` or `specs/ui/`
   - Replies via Data Track with `[STATUS]` and file paths

4. **Ironhide (Implementation)**  
   - Implements the clock in `code/` according to Prowl's spec and Bumblebee's UX
   - Reports back with changed files and `STATUS`

5. **Ratchet (Debug / QA)**  
   - Runs diagnostics / tests
   - Only applies minimal patches (no architecture rewrites)
   - Returns a Data Track with `SUCCESS / FAILED / BLOCKED` and details

6. **Teletraan-1 (Memory)**  
   - Logs the `TRACK_ID`s, decisions, regressions and fixes into `memory/`
   - Optionally updates `MEETS_log.md` with a short summary

After that, the feature and its decision trail are both in Git — not lost in chat history.

---

## 7. Two skins, one OS (Cybertron & Shu-Han)

The underlying idea — Constitution + Protocol + Roles — is **theme-agnostic**.

You can run the same OS with different "skins":

- **Cybertron Edition** (this file)  
  - Autobots, ALLSPARK, Teletraan-1  
  - A direct homage to the Transformer architecture and the Transformers universe  

- **Shu-Han Edition** (Three Kingdoms)  
  - Liu Bei (human), Zhuge Liang (core LLM), Five Tiger Generals as specialized agents  
  - A Chinese-native storytelling layer that maps onto the same structure

Both share the same backbone:

1. `ALLSPARK*.md` – the Constitution  
2. `data_tracks*.md` – the communication protocol  
3. `agents/roles/*.md` – the role specifications

You can switch skins (or invent your own)  
without changing the underlying logic of the framework.

---

Use this repo as a starting point to build your own multi-agent workflow,  
or fork it and turn it into a "Smart Trading Brain Edition".
