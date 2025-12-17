# Cybertron Multi-Agent OS 🧠🤖  
**A Transformers-inspired framework for orchestrating LLMs, tools, and your dev stack**

> “Roles are clear. Logs are clean. Bugs don’t get to respawn forever.”

This repo defines a **multi-agent operating system** using the Autobots metaphor  
to coordinate:

- ChatGPT / LLMs (Prowl: Strategy & Architecture)  
- Coding agents / Copilot (Ironhide: Implementation)  
- UI agents (Bumblebee: UX / UI)  
- Tooling / MCP / SLM / Infra (Wheeljack: Lab & Tools)  
- Debug / QA (Ratchet: Medic)  
- Memory / Logs / History (Teletraan-1: System Memory)

The goal is *not* to invent yet another “agent framework”.  
It’s to give **Humans + LLMs + Copilot + other AIs** a shared operating system so they can work together without chaos:

- No more vibe coding where specs evaporate in chat history  
- No more agents all trying to be PM + architect + dev + QA + designer at once  
- No more infinite loops of “fixes” that quietly break the system  
- No more amnesia where past bugs, decisions, and strategies vanish  

---

## 1. Core Idea

The OS is built on **three core documents** and **six roles**.

### 1.1 Three Core Docs

- **`ALLSPARK.md`**  
  The **Constitution** of the system.  
  It defines:
  - Who is allowed to do what  
  - Which behaviors are forbidden  
  - How Energon (tokens / resources) must be conserved  
  - Sandbox and safety boundaries (no touching the host OS, no random network side‑effects)

- **`data_tracks.md`**  
  The **communication protocol** between agents.  
  It defines:
  - `[TRACK_ID]` — unique task IDs  
  - Request / Response schema  
  - `STATUS` (`SUCCESS / FAILED / BLOCKED / REJECTED`)  
  - A strict Hub‑and‑Spoke model: **Human ↔ Prowl ↔ Other Agents**  

- **`agents/roles/*.md`**  
  One “job description” per role.  
  For example:
  - `PROWL.md`: Strategy / PRD / Architecture / Routing  
  - `IRONHIDE.md`: Code implementation  
  - `RATCHET.md`: Debug & Triage  
  - `BUMBLEBEE.md`: UX / UI Flow  
  - `WHEELJACK.md`: Tools / MCP / SLM / Sandbox  
  - `TELETRAAN-1.md`: Memory / Logs / Historical Context  

---

### 1.2 Six Autobots Roles (Human Mapping)

- **Human = Optimus Prime**  
  - Product Owner / Tech Lead / Architect  
  - The *only* one allowed to change the Constitution (ALLSPARK)

- **Prowl (Strategic Core)**  
  - Understands Human intent  
  - Writes PRD, SA, and SD  
  - Breaks work into tasks and routes them to other agents  
  - Holds veto power and self‑reflection duties

- **Ironhide (Implementation)**  
  - Writes code according to Prowl’s specs  
  - Does *not* invent product goals or UX  
  - Does *not* own debug policy  

- **Ratchet (Debug / QA / Medic)**  
  - Finds root causes  
  - Decides whether to patch, roll back, or temporarily disable  
  - Enforces “minimal fix” — no massive refactors disguised as small patches  

- **Bumblebee (UX / UI)**  
  - Designs flows, screens, components, and states  
  - Makes features understandable and implementable  

- **Wheeljack (Tools / Lab)**  
  - Builds tools, pipelines, MCP / SLM prototypes  
  - Experiments inside sandbox folders only  
  - Never ships prototypes directly to production  

- **Teletraan-1 (Memory / Logs)**  
  - Records all Data Tracks  
  - Manages errors, patterns, strategy evolution, and meetings  
  - Provides historical context for Prowl / Ratchet / Human  

---

## 2. Why This Framework?

### 2.1 The Real-World Problem

Today’s reality:

- Copilot / GPT / Gemini / Claude are all good at writing code, but  
- Specs are scattered across chats, brains, Notion, Google Drive…  
- Every AI agent tries to be PM + architect + dev + QA + designer  
- There are no clear boundaries, so:
  - Features drift away from the original goal  
  - Debugging one typo leads to full‑file rewrites  
  - No task IDs → no traceability  
  - New chat = new universe, old context is gone  

### 2.2 What Cybertron OS Solves

- **Clear responsibility boundaries**: who thinks, who codes, who debugs  
- **Every task has a TRACK_ID**: every mission is a Data Track  
- **Safety boundaries**: no random OS changes, no unauthorized network calls, no surprise refactors  
- **Works across a mixed ecosystem**:
  - ChatGPT Desktop / MCP  
  - VS Code + Copilot  
  - Gemini / Antigravity for UI / analysis  
  - Your own SLM / backend services  

---

## 3. Suggested Directory Layout

You don’t have to use this exact structure, but it’s a good starting point:

```text
project-root/
│
├─ agents/
│  ├─ ALLSPARK.md             # Constitution
│  ├─ data_tracks.md          # Communication protocol
│  ├─ MEETS_log.md            # Multi-agent / multi-model meetings
│  └─ roles/
│       ├─ PROWL.md
│       ├─ IRONHIDE.md
│       ├─ RATCHET.md
│       ├─ BUMBLEBEE.md
│       ├─ WHEELJACK.md
│       └─ TELETRAAN-1.md
│
├─ specs/                     # PRD / architecture / strategy / UI specs
│  ├─ intelligence/
│  ├─ architecture/
│  ├─ operator_model/
│  ├─ ui/
│  └─ experiments/
│
├─ code/                      # Actual code (Ironhide’s domain)
│  ├─ core/
│  ├─ api/
│  ├─ operator_model/
│  └─ backtest/
│
├─ design/                    # Bumblebee’s UI flows / mockups
│  ├─ mockups/
│  └─ components/
│
├─ sandbox/                   # Wheeljack’s lab
│  └─ wheeljack/
│       ├─ backtest_cli/
│       └─ mcp_fs_demo/
│
├─ tests/
│  ├─ unit/
│  ├─ integration/
│  └─ e2e/
│
├─ issues/
│  └─ BUG_YYYYMMDD_XX.md
│
└─ memory/                    # Teletraan-1’s territory
   ├─ tasks/
   ├─ mistakes/
   ├─ patterns/
   └─ sessions/
```

You can start from the **minimal version**  
(just `ALLSPARK.md`, `data_tracks.md`, `roles/`)  
and grow into `specs/`, `memory/`, and `sandbox/` as the system evolves.

---

## 4. How To Use It

> This OS is *model‑agnostic*.  
> You can feed it to ChatGPT, Copilot, Gemini, Claude, DeepSeek, etc.

### 4.1 Step 1 — Drop It Into Your Repo

1. Create an `agents/` directory in your project.  
2. Add:
   - `agents/ALLSPARK.md`  
   - `agents/data_tracks.md`  
   - `agents/roles/*.md`  

3. Pick a small but real feature as your first mission, e.g.:
   - A digital clock on your dashboard  
   - A backtest CLI tool  

---

### 4.2 Step 2 — Run Different Roles in Different Tools

Examples:

- In **ChatGPT Desktop / Browser**:  
  - Use `agents/roles/PROWL.md` as a system prompt (or paste it in).  
  - Feed your real user need and ask Prowl to output:
    - PRD  
    - Architecture  
    - Data Tracks task plan  

- In **VS Code + Copilot**:  
  - Open a tab with `IRONHIDE.md`.  
  - Tell Copilot explicitly:  
    > “From now on, you are IRONHIDE.  
    >  Only follow tasks that come from Prowl via Data Tracks.  
    >  Do not rewrite entire files unless explicitly stated.”

- In **Gemini / Antigravity** (or other UI‑capable models):  
  - Provide `BUMBLEBEE.md` + the PRD / flows from Prowl.  
  - Ask it to focus on UX / UI specs only, no backend behavior.  

- In **MCP / GitHub / Google Drive scenarios**:  
  - Let agents communicate *through files* (md, json, logs).  
  - Let Teletraan-1 be the one who organizes and records history.

---

### 4.3 Step 3 — Use Data Tracks To Orchestrate Work

Here’s a typical micro‑flow using a *Digital Clock* feature as an example:

1. **Human**:  
   > “I want a digital clock on the main trading dashboard.”

2. **Prowl**:  
   - Writes PRD / SA / SD.  
   - Emits two Data Tracks:
     - `DESIGN_SCREEN_FLOW` → Bumblebee  
     - `GENERATE_CODE` → Ironhide  

3. **Bumblebee**:  
   - Returns a UI Flow, wireframe, and components list.  

4. **Ironhide**:  
   - Returns API implementation, frontend code patches, and file paths.  

5. **Ratchet** (if needed):  
   - Receives `DIAGNOSE_ERROR`.  
   - Produces a minimal fix proposal: what to change, where, and why.  

6. **Teletraan-1**:  
   - Records all TRACK_IDs, decisions, and outcomes.  
   - Makes it possible to later ask:
     > “What went wrong the first time we implemented the dashboard clock?”  

Everything can be versioned in Git.  
LLMs just become actors that read these docs and follow the rules.

---

## 5. Design Principles

This OS is built on a few simple principles:

1. **Roles over “one super agent”**  
   - Teach AIs “what I should do” and “what I must *not* do”,  
     instead of “just do everything”.

2. **Hub-and-Spoke over mesh chaos**  
   - All agent communication goes through Prowl.  
   - No random Ironhide ↔ Bumblebee side‑conversations.

3. **Constitution over prompt soup**  
   - Clear, file‑based rules in the repo.  
   - You can track how the OS evolves via Git history.

4. **Energon discipline (resource efficiency)**  
   - Don’t rewrite entire files unless necessary.  
   - Don’t loop on the same task forever.  
   - Don’t spend hours on something nobody uses.

5. **Memory with accountability**  
   - Teletraan-1 records *what actually happened*.  
   - Mistakes and decisions are durable and traceable.  
   - The system can genuinely improve over time instead of forgetting.

---

## 6. Roadmap (Optional)

Cybertron OS is designed to support bigger ambitions, such as:

- A “Smart Trading Brain” / operator‑aware financial system  
- LLM + SLM + Backtest + SQL + MCP orchestration  
- Multi‑model stacks (OpenAI, Gemini, Claude, DeepSeek, Qwen, etc.)

Future additions could include:

- Async task handling (v1.1 is intentionally synchronous)  
- Default E2E testing templates for Prowl + Ratchet + Ironhide  
- A graph‑based task planner *under* ALLSPARK, not above it  
- Additional roles (Report Agent, Risk Agent, Data Quality Agent…)  

---

## 7. Adapting It To Your Own World

You can completely swap the theme if you want:

- Transformers → company org chart, RPG party, Three Kingdoms, etc.  

What matters is you keep the **three layers**:

1. **Constitution** (`ALLSPARK.md`)  
2. **Protocol** (`data_tracks.md`)  
3. **Roles** (`agents/roles/*.md`)  

You can rename roles to:

- Product Owner / Architect / Backend / Frontend / QA / DevOps / Knowledge Base  

But preserve:

- Hub‑and‑Spoke structure  
- TRACK_IDs for tasks  
- STATUS semantics  
- Role integrity and clear boundaries  

---

## 8. Status

- Version: **v1.1** (Autobots Edition)  
- Stability: **Experimental but opinionated**  
- Tested with:
  - ChatGPT Desktop + MCP  
  - VS Code + Copilot (with role prompts)  
  - Gemini 3 feedback rounds on architecture  

---

## 9. License

(Insert your preferred license here, e.g. MIT, Apache‑2.0.)

---

> **Autobots, roll out.**  
> If this framework helps you tame LLM chaos,  
> fork it, bend it to your world, or build a specialized “Trading Brain Edition” on top of it.
