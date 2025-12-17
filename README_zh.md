# Cybertron 智能代理 AI 框架 🧠🤖  
*一個輕量、有主見的 LLM/SLM 與人類協作作業系統 — 致敬 "Attention Is All You Need"。*

> Transformer（論文）賦予我們架構。  
> Transformers（機器人）賦予我們隱喻。  
> Cybertron 將兩者串聯成一種工作方式。

---

## 1. 為什麼叫 Cybertron？向 Transformer 起源致敬

本框架是對原始 **Transformer** 架構的致敬 —  
也就是開啟現代 LLM 時代的 "Attention Is All You Need" 論文。

在論文中：

- 模型由**多個注意力頭**和**專門的子層**組成  
- 每個頭關注輸入的不同面向  
- 其力量來自於**平行、專業化處理**加上清晰的連線

在本專案中，我們將這個概念重新詮釋到**工作流程**層面：

- 不使用一個「什麼都做」的巨型助手，  
  而是使用多個**狹義且明確定義角色**的 **Autobots**（代理）  
- 每個代理就像多頭注意力中的一個「頭」：  
  它專注於任務的特定部分（策略、程式碼、除錯、UI、工具、記憶）  
- 它們之間的連線透過以下方式明確定義：
  - **憲法（Constitution）**：`agents/ALLSPARK.md`
  - **協定（Protocol）**：`agents/data_tracks.md`
  - **角色指南（Role Guides）**：`agents/roles/*.md`

Cybertron 不是隨便貼在 prompt 上的比喻。  
它是一種**結構化方法**，將 Transformer 的理念 —  
「多個專注的組件，清晰的連線」—  
轉化為實際專案中的**人類 + 多代理協作模式**。

---

## 2. 本專案是什麼（以及不是什麼）

**本專案是：**

- 由 Markdown 檔案組成的**輕量「智能代理作業系統」**  
- 一種方式，讓以下內容不會混成一團聊天記錄：
  - 策略  
  - 規格  
  - 任務  
  - 程式碼職責  
  - 除錯政策  
  - 記憶  
- 一種可跨平台使用的模式：
  - ChatGPT Desktop / MCP
  - VS Code + Copilot
  - Gemini / Antigravity（UI）
  - 你自己的後端 / SLM / 工具

**本專案不是：**

- 巨型 Python 框架  
- LangChain / AutoGen / LangGraph 的替代品  
- 「一個模型統治一切」的 prompt

把它想成**憲法 + 協定 + 角色卡**，  
你可以放進任何正式專案，防止你的 AI 堆疊變成「混亂即服務」。

---

## 3. 核心理念：從多頭注意力到多代理 Autobots

與其用「一個什麼都做的巨型代理」，Cybertron OS 將工作分成明確的角色：

- **Human（Optimus Prime）** – 擁有者，最終決策者。  
- **Prowl** – 策略核心：PRD、系統設計、任務路由。  
- **Ironhide** – 程式碼實作（不做產品決策）。  
- **Ratchet** – 除錯與 QA，只做最小修補。  
- **Bumblebee** – UX / UI 流程與畫面。  
- **Wheeljack** – 工具、腳本、MCP / SLM 原型（在 sandbox 中）。  
- **Teletraan-1** – 記憶、日誌、歷史。

如果仔細看：

- Prowl ≈ 「規劃頭」  
- Ironhide ≈ 「程式碼生成頭」  
- Ratchet ≈ 「錯誤檢測頭」  
- Bumblebee ≈ 「呈現 / 介面頭」  
- Wheeljack ≈ 「工具呼叫 / 實驗頭」  
- Teletraan-1 ≈ 「長期上下文 / 檢索頭」

我們不把這些硬編碼進單一的龐大模型。相反地：

1. 保持模型模組化 — ChatGPT、Copilot、Gemini、Claude、你自己的 SLM…  
2. 給每個模型一個**角色規格**（Markdown「頭定義」）  
3. 透過 **Data Tracks** 將它們串聯起來：

   - `TRACK_ID`
   - `FROM`、`TO`
   - `DIRECTIVE`（要做什麼，用祈使動詞：`GENERATE_CODE`、`DIAGNOSE_ERROR`、…）  
   - `STATUS`（`SUCCESS / FAILED / BLOCKED / REJECTED` 等）

每個任務都是一個 **Data Track**，有唯一的 `TRACK_ID` 和明確的契約。  
所有通訊都經過 **Prowl**（輻射式架構），  
這樣代理就不會隨機互相交談而偏離軌道。

---

## 4. 組成元件

本作業系統由三類文件構成：

1. **憲法 – `agents/ALLSPARK.md`**  
   - 全域規則：安全、sandbox 邊界、Energon（資源）紀律  
   - 誰可以改變架構、何時可以  
   - 明確禁止的事項（破壞性操作、隨意重構等）

2. **協定 – `agents/data_tracks.md`**  
   - 文字型的請求與回應 schema  
   - 定義：
     - `[TRACK_ID]`、`[FROM]`、`[TO]`、`[DIRECTIVE]`、`[PRIORITY]`、…  
     - 回應欄位：`[STATUS]`、`[ERROR_CODE]`、`[OUTPUT]`、`[NOTES]`

3. **角色指南 – `agents/roles/*.md`**  
   - 每個 Autobot 一個檔案：
     - `PROWL.md`、`IRONHIDE.md`、`RATCHET.md`、`BUMBLEBEE.md`、`WHEELJACK.md`、`TELETRAAN-1.md`
   - 每個檔案說明：
     - 這個代理**應該**做什麼  
     - 它**絕對不能**做什麼  
     - 如何解讀 Data Tracks

---

## 5. 目錄結構與最小設置

完整設置可能像這樣：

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

  specs/          # PRD / 架構 / 操作員模型 / UI / 實驗
  code/           # 實際程式碼（Ironhide 的領域）
  design/         # Bumblebee 的流程 / 原型
  sandbox/        # Wheeljack 的實驗室（原型、MCP/SLM 展示）
  tests/          # 單元測試 / 整合測試 / e2e
  issues/         # BUG_YYYYMMDD_XX.md
  memory/         # Teletraan-1（任務、錯誤、模式、會話）
```

**最小設置** — 要開始使用 Cybertron OS，你只需要：

- `agents/ALLSPARK.md`
- `agents/data_tracks.md`
- `agents/roles/*.md`

其他一切（`specs/`、`memory/`、`sandbox/`、…）可以隨著專案成熟而增長。

**快速開始：**

1. 將 `agents/` 資料夾複製到你的專案中。
2. 將每個代理指派給不同的工具（ChatGPT、Copilot、Gemini 等）。
3. 透過建立一個具有唯一 `TRACK_ID` 的 Data Track 來開始新任務  
   （例如在 `data_tracks/` 或 `orders/` 資料夾中，依你的設置而定）。
4. 遵循 `ALLSPARK.md` 中的規則和 `data_tracks.md` 中的 schema。

---

## 6. 範例工作流程（數位時鐘功能）

一個簡單、具體的流程：

1. **Human（Optimus Prime）**  
   「我想在主交易儀表板上加一個數位時鐘。」

2. **Prowl（策略核心）**  
   - 閱讀 `ALLSPARK.md` 和 `data_tracks.md`
   - 在 `specs/` 中寫一個小型 PRD / 架構筆記
   - 發出 Data Tracks：
     - `DESIGN_SCREEN_FLOW` → Bumblebee
     - `GENERATE_CODE` → Ironhide
     - （可選）`ADD_E2E_TEST` → Ratchet 或測試代理

3. **Bumblebee（UX / UI）**  
   - 設計時鐘的位置、行為方式（時區、格式、主題）
   - 將產出儲存在 `design/` 或 `specs/ui/` 下
   - 透過 Data Track 回覆 `[STATUS]` 和檔案路徑

4. **Ironhide（實作）**  
   - 根據 Prowl 的規格和 Bumblebee 的 UX 在 `code/` 中實作時鐘
   - 回報變更的檔案和 `STATUS`

5. **Ratchet（除錯 / QA）**  
   - 執行診斷 / 測試
   - 只做最小修補（不重寫架構）
   - 回傳 Data Track，包含 `SUCCESS / FAILED / BLOCKED` 和詳情

6. **Teletraan-1（記憶）**  
   - 將 `TRACK_ID`、決策、回歸和修復記錄到 `memory/`
   - 可選擇更新 `MEETS_log.md` 加上簡短摘要

之後，功能及其決策軌跡都在 Git 中 — 不會遺失在聊天記錄裡。

---

## 7. 兩種皮膚，同一個作業系統（Cybertron 與蜀漢）

核心理念 — 憲法 + 協定 + 角色 — 是**主題無關的**。

你可以用不同的「皮膚」運行同一個作業系統：

- **Cybertron 版**（本檔案）  
  - Autobots、ALLSPARK、Teletraan-1  
  - 直接向 Transformer 架構和 Transformers 宇宙致敬  

- **蜀漢版**（三國）  
  - 劉備（人類）、諸葛亮（核心 LLM）、五虎將作為專業代理  
  - 華語原生的敘事層，對應到相同的結構

兩者共享相同的骨幹：

1. `ALLSPARK*.md` – 憲法  
2. `data_tracks*.md` – 通訊協定  
3. `agents/roles/*.md` – 角色規格

你可以切換皮膚（或發明自己的）  
而不需要改變框架的底層邏輯。

---

將此專案作為起點，建立你自己的多代理工作流程，  
或 fork 它並將其打造成「智慧交易大腦版」。
