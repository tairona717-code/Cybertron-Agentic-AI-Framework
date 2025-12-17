# Cybertron Multi-Agent OS 🧠🤖  
**A Transformers-inspired framework for orchestrating LLM + tools + dev stack**

> “Roles are clear. Logs are clean. Bugs don’t get to respawn forever.”  

This repo defines a **multi-agent operating system** using the Autobots metaphor  
to coordinate:

- ChatGPT / LLM（Prowl：Strategy & Architecture）
- Coding agents / Copilot（Ironhide：Implementation）
- UI agents（Bumblebee：UX / UI）
- Tooling / MCP / SLM / Infra（Wheeljack：Lab & Tools）
- Debug / QA（Ratchet：Medic）
- Memory / Logs / History（Teletraan-1：System Memory）

它的目標不是再發明一個「Agent 框架」，  
而是讓 *人類 + LLM + Copilot + 其他 AI* 可以在 **同一套遊戲規則下合作**，  
避免：

- Vibe coding：每次對話都重新來過、規格消失在聊天紀錄裡  
- Agent 亂搶工作：誰都在寫 code、誰都在 debug  
- 無限 loop：一個錯誤被修到系統炸掉  
- 沒有記憶：過去的踩雷與策略演進無法累積  

---

## 1. Core Idea / 核心概念

這個 OS 建立在 3 個核心文件 ＋ 6 個角色上：

### 1.1 Three Core Docs

- **`ALLSPARK.md`**  
  系統「憲法」。  
  定義：
  - 誰有什麼權力  
  - 什麼行為不被允許  
  - Energon（token / 資源）怎麼管  
  - 沙盒邊界（不能亂動 OS / 外部世界）

- **`data_tracks.md`**  
  Agent 之間的「通訊協定」。  
  定義：
  - `[TRACK_ID]` 任務編號  
  - Request / Response Schema  
  - STATUS（`SUCCESS / FAILED / BLOCKED / REJECTED`）  
  - 所有溝通都走 Hub-and-Spoke：**Human ↔ Prowl ↔ Other Agents**

- **`agents/roles/*.md`**  
  每個角色一份「職務說明」。  
  例如：
  - `PROWL.md`：Strategy / PRD / Architecture / Routing  
  - `IRONHIDE.md`：Code 實作者  
  - `RATCHET.md`：Debug & Triage  
  - `BUMBLEBEE.md`：UX / UI Flow  
  - `WHEELJACK.md`：Tools / MCP / SLM / Sandbox  
  - `TELETRAAN-1.md`：Memory / Logs / Historical Context  

---

### 1.2 Six Autobots Roles（人類對照）

- **Human = Optimus Prime**  
  - Owner / Product Owner / Tech Lead / Architect  
  - 唯一可以「改憲法（ALLSPARK）」的人  

- **Prowl（Strategic Core）**  
  - 解讀 Human 需求  
  - 寫 PRD、SA、SD  
  - 把任務拆解分派給其他 Agent  
  - 擁有 Veto & Self-reflection 權

- **Ironhide（Implementation）**  
  - 根據 Prowl 的規格寫程式碼  
  - 不負責想產品、不負責 UX、不負責 debug 政策  

- **Ratchet（Debug / QA / Medic）**  
  - 找 root cause  
  - 決定「Patch / Rollback / 暫時封印」  
  - 強調「最小修補」，禁止順手大重構  

- **Bumblebee（UX / UI）**  
  - 設計畫面流程、線框、元件與狀態  
  - 確保 Human 看得懂、前端好實作  

- **Wheeljack（Tools / Lab）**  
  - 做工具、pipelines、MCP / SLM prototype  
  - 一切都先在 sandbox 內炸，不能先炸 production  

- **Teletraan-1（Memory / Logs）**  
  - 記錄所有 Data Tracks  
  - 管理錯誤 / 策略演進 / 會議記錄  
  - 提供「歷史上下文」給 Prowl / Ratchet / Human  

---

## 2. Why This Framework? / 為什麼要這樣搞？

### 2.1 問題：Vibe Coding + 雜亂的 LLM 生態

現實世界的情境大概是這樣：

- Copilot / GPT / Gemini / Claude **都很會寫 code**，但  
- 規格散落在聊天紀錄、腦中、Notion、Google Drive  
- 每個 AI 都在「同時當 PM + 架構師 + 工程師 + QA + 設計」  
- 沒有明確邊界 → 結果就是：
  - 功能改著改著就偏離原本目標  
  - Debug 為了修一行錯字，整個檔案被重寫  
  - 沒有 task id，無法 trace 之前到底做過什麼  
  - 開新對話 = 重生新宇宙，之前一切作廢  

### 2.2 這個 OS 要解決的事情

- **清楚定義職責**：誰負責想、誰負責寫、誰負責查錯  
- **所有溝通都有 TRACK_ID**：每個任務都是一條 Data Track  
- **安全邊界明確**：不能亂動 OS / 亂 call 外部 / 亂重構  
- **可以用在人類 + 多模型混合環境**：
  - ChatGPT Desktop / MCP
  - VS Code + Copilot
  - Gemini / Antigravity 做 UI 或分析
  - 你自己的 SLM / 後端服務  

---

## 3. Directory Layout / 目錄建議結構

建議的專案根目錄（範例）：

```text
project-root/
│
├─ agents/
│  ├─ ALLSPARK.md             # 憲法
│  ├─ data_tracks.md          # 通訊協定
│  ├─ MEETS_log.md            # 多方會議彙整
│  └─ roles/
│       ├─ PROWL.md
│       ├─ IRONHIDE.md
│       ├─ RATCHET.md
│       ├─ BUMBLEBEE.md
│       ├─ WHEELJACK.md
│       └─ TELETRAAN-1.md
│
├─ specs/                     # PRD / 架構 / 策略 / UI 規格
│  ├─ intelligence/
│  ├─ architecture/
│  ├─ operator_model/
│  ├─ ui/
│  └─ experiments/
│
├─ code/                      # 實際程式碼（Ironhide 主責）
│  ├─ core/
│  ├─ api/
│  ├─ operator_model/
│  └─ backtest/
│
├─ design/                    # Bumblebee 輸出的 UI flow / mock
│  ├─ mockups/
│  └─ components/
│
├─ sandbox/                   # Wheeljack 的實驗室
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
└─ memory/                    # Teletraan-1 的領地
   ├─ tasks/
   ├─ mistakes/
   ├─ patterns/
   └─ sessions/
```

你可以從最簡版開始（只放 ALLSPARK + data_tracks + roles），  
再慢慢往 specs / memory / sandbox 長出去。

---

## 4. How To Use / 實際怎麼用？

> 這個 OS 不綁任何一家模型，  
> 可以同時餵給 ChatGPT、Copilot、Gemini、Claude…

### 4.1 Step 1 — 放進你的 Repo

1. 在專案中新建 `agents/` 目錄  
2. 把：
   - `ALLSPARK.md`  
   - `data_tracks.md`  
   - `roles/*.md`  
   放進去  

3. 選一個核心任務（例如：  
   - 建立 digital clock UI + API  
   - 或建一個 backtest CLI 工具）

---

### 4.2 Step 2 — 初始化角色（在不同工具中扮演）

例子：

- 在 **ChatGPT Desktop / Browser** 中：
  - System prompt 用：`agents/roles/PROWL.md`  
  - User：貼上 Human 的需求 → 讓它輸出：
    - PRD  
    - Architecture  
    - Data Tracks 任務規劃  

- 在 **VS Code + Copilot** 中：
  - 在該 workspace 開一個 tab，貼上 `IRONHIDE.md`  
  - 跟 Copilot 說：
    > “From now on, you are IRONHIDE.  
    >  Only follow tasks that come from Prowl via Data Tracks.  
    >  Do not rewrite entire files unless explicitly stated.”

- 在 **Gemini / Antigravity** 中：
  - 提供 `BUMBLEBEE.md` + 對應 PRD / Flow  
  - 要求它只專心設計 UI 流程，不動後端邏輯  

- 你可以用 MCP / GitHub / Google Drive  
  讓不同 Agent 透過檔案協作（Teletraan-1 負責記錄）。

---

### 4.3 Step 3 — 用 Data Tracks 串起工作

一個典型流程（Digital Clock 範例）：

1. Human：  
   > “I want a digital clock on the dashboard.”

2. **Prowl**：  
   - 產生 PRD/SA/SD  
   - 發兩個 Data Tracks：
     - `DESIGN_SCREEN_FLOW` → Bumblebee  
     - `GENERATE_CODE` → Ironhide  

3. **Bumblebee**：  
   - 回覆 UI Flow + wireframe + components list  

4. **Ironhide**：  
   - 回覆 API / 前端 code patch / 檔案路徑  

5. **Ratchet**（必要時）：  
   - 接到 `DIAGNOSE_ERROR` 任務  
   - 提出 minimal fix proposal  

6. **Teletraan-1**：  
   - 記錄所有 TRACK_ID 的歷史  
   - 日後 Human 可以問：「我們做 dashboard 時曾踩過什麼雷？」  

這一切都可以完全透過 md + 檔案 + Git 運作，  
LLM 只是「讀這些檔案，照這些規則扮演角色」。

---

## 5. Design Principles / 設計哲學

這個 OS 的哲學很簡單：

1. **Roles over “one super agent”**  
   - 讓 AI 學會「我該做什麼，不該做什麼」，  
     而不是「什麼都我來」。

2. **Hub-and-Spoke over Mesh Chaos**  
   - 所有溝通都走 Prowl，  
     沒有 Ironhide ↔ Bumblebee 這種私聊。

3. **Constitution over prompt soup**  
   - 明確的、可 version-control 的規則  
   - 可以在 Git history 追蹤這個 OS 怎麼進化

4. **Energon Discipline（資源節省）**  
   - 不重寫整個檔案  
   - 不無限 loop  
   - 不做「只是很帥但沒人用」的東西太久  

5. **Memory with Accountability**  
   - Teletraan-1 記錄一切  
   - 錯誤與決策都有長期紀錄  
   - 讓系統真的「越用越聰明」，不是一直忘記  

---

## 6. Roadmap / 未來發展（可選）

這套 Cybertron OS 是為了支援更大計畫：

- 金頭腦（智慧金融腦 / 主力分析系統）  
- LLM + SLM + Backtest + SQL + MCP  
- 多模型（OpenAI / Gemini / Claude / DeepSeek / Qwen 等）混合協作  

未來可以加上：

- Async 任務（現在 v1.1 是 sync only）  
- 預設 E2E 測試模板  
- Graph-based Task Orchestrator（但仍遵守 ALLSPARK）  
- 更多角色（Report Agent、Risk Agent…）  

---

## 7. How to Adapt for Your Own Project

你可以：

- 把 Transformers 比喻換掉（例如：三國志版、公司組織版）  
- 好好保留這三層：
  1. **Constitution**（ALLSPARK）  
  2. **Protocol**（data_tracks）  
  3. **Roles**（agents/roles）  

- 把角色改成：
  - Product Owner / Architect / Backend / Frontend / QA / DevOps / Knowledge Base  
- 但保留：
  - Hub-and-Spoke  
  - TRACK_ID  
  - STATUS 語義  
  - Role Integrity  

---

## 8. Status

- Version: **v1.1**（Autobots Edition）  
- Stability: **Experimental but opinionated**  
- Tested in:  
  - ChatGPT Desktop + MCP  
  - VS Code + Copilot（with role prompts）  
  - Gemini 3 針對架構給過多輪 feedback  

---

## 9. License

（你可以在這裡放上自己要用的 License，例如 MIT / Apache-2.0）

---

> **Autobots, roll out.**  
> 如果你覺得這套框架有幫助，  
> 歡迎 fork、改造、甚至做「金頭腦特化版」再反饋回來。
