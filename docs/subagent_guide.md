# 多代理與子代理派工指南

> 更新日期：2026-12-16（自 [`ai_agent_engineering.md`](./ai_agent_engineering.md) 原 7-1～7-3 節拆出；對齊最新 `Neon` 分級模型配置）
> 用途：日常派工決策、四種子代理模式、模型分級配置（`Orchestrator` / `invoke_subagent` / `opencode-runner` / `EGM` / `/swarm`）與 Native Swarm 協同原則。
> 關聯文件：底層原理與安全可靠性見 [`ai_agent_engineering.md`](./ai_agent_engineering.md)；六大元件與工具手腳分工見該檔 5-4 節；各家工具原生規格與實測限制見 [`coding_agent_features_table.md`](./coding_agent_features_table.md) 2-2-1 節。

---

## 一、什麼工作交給誰與派工紅線

| 方式 | 適合 | 代價 |
|---|---|---|
| 平行代理 | 多個獨立任務，各用一個 git worktree | 換時間，不換品質 |
| 子代理 | 冗長、可獨立、只需摘要的工作 | 多一層啟動成本 |
| 留在主對話 | 需要來回討論、共享上下文、小改動 | 上下文會變長 |
| 代理團隊 | 工作需要彼此討論 | 成本最高 |

**派子代理前的五問與安全限制**：

- **何時值得派（滿足其一）**：① 任務可拆成互不干擾的平行工作；② 會產生大量搜尋／讀取過程，主對話只需要最終摘要；③ 需要獨立的「挑錯／審查員」（自己寫的自己驗容易放水）。
- **三種不該派的情況**：① 幾步就能做完的小事（拿不準就不派）；② 前後高度依賴、每交接一次就會掉細節的工作；③ 上游規格還沒定案前的平行展開（上游一改、下游全白做）。
- **三條硬性限制**：
  1. **禁止同時改同檔**：多個子代理同時改同一份檔案會互相覆蓋。
  2. **權限不放大**：主代理不能做的事（如刪檔、碰敏感路徑），子代理也不能做。
  3. **先報備分工**：自動派發前先向使用者說明要派幾個、各自做什麼、誰只看不改。

---

## 二、異質多模型（Heterogeneous Multi-Agent）分工與門戶限制

- **「第二雙眼睛」效應（消除自評盲區）**：同一個模型（Generator）審查自己的程式碼容易放水或有思維盲區；改由不同架構的模型（例如 Gemini 主對話寫碼 ＋ Claude 或 DeepSeek 子代理挑錯）擔任 Verifier，能顯著提升邊界條件與邏輯漏洞的檢出率。
- **大廠封閉性 vs. Meta-Harness 破局**：
  - 各大廠官方 Agent（Claude Code、Codex、Antigravity）受限於商業生態，原生子代理（Custom Agents）通常只允許調用自家模型或抽象等級，無法跨廠混搭（各家規格詳見 `docs/coding_agent_features_table.md` 2-2-1 節）。
  - **原生 Custom Agents 的官方設計初衷**：
    1. **固定專職人設與防呆邊界**：預先封裝專業 Prompt（如資安審查、文件抽取）並鎖定工具白名單（如限制只能唯讀），免去每次開新對話都要重複輸入落落長的要求。
    2. **模型分級調度（Model Tiering 降成本）**：讓最聰明昂貴的主力旗艦（Pro）專注於架構設計，繁瑣例行雜事（如跑 lint、掃描廢棄函式、檢查註解與錯字）指派給便宜極速的 `flash_lite` 或 `flash` 在後台跑。
  - **為什麼原生 Custom Agents 無法取代外部異質子代理？**
    - **雙胞胎效應（思維同質化盲區）**：同廠牌模型訓練資料集與偏見高度重疊，哥哥寫完考卷叫弟弟改，深層邏輯缺陷往往一起略過。
    - **破局實踐（Meta-Harness 外部派工）**：主對話停留在體驗最佳的 IDE / 官方 Harness（如 Antigravity），需要跨模型獨立審查時，直接透過背景終端調用開放式工具（如 OpenCode CLI）執行特定外部模型（如 `opencode run --agent plan -m opencode/deepseek-v4.1-flash-free#high ...`），以完全不相干的思維視角進行嚴格挑錯，且零消耗主力模型 Token。
- **上下文隔離（Context Isolation）的雙重效益**：
  1. **防止主上下文膨脹**：子代理在獨立程序開 session 閱讀專案大量檔案，中途雜訊不進入主對話，只回傳最終審查精華。
  2. **職責分離**：主代理專注於使用者意圖與架構推進，子代理專注於單點挑錯或特定演算法諮詢。

---

## 三、四種子代理模式、全工況最佳配置與派工決策樹

實務上包含「留在主對話」共有五種執行路徑（細節與跨工具比較見 `docs/coding_agent_features_table.md` 2-2-1 節第 ④ 小節）：

### ① 全工況最佳配置總表與黃金日常組合

| 工況 | 首選機制 | 建議模型配置 | 為何選它（重點） | 何時改用替代方案 |
|---|---|---|---|---|
| **需求釐清與架構規劃**（中小～大型） | **主對話 `Orchestrator`** | 日常 **`Neon Medium`**；多步驟開 **`Orchestrator (Neon High+Low)`**；複雜卡關切 **`Neon Extra High`** | 規劃最吃推理能力與完整上下文，單線連貫討論不掉細節 | 全新大型專案或 `SPEC.md` 定案前想逼出設計盲區 → 改啟 **`EGM`**（`/egm-brainstorm`、`/egm-draft`） |
| **大範圍查檔／跨倉盤點** | **`invoke_subagent`（`research`）** | 主對話 **Neon** ＋ 子代理 **`Model: "flash"`** | 把大量讀檔雜訊隔在主對話外，`flash` 萃取清單省額度，最後由主對話 Neon 跨檔複核 | 僅查 1～3 個檔案 → **留主對話直接讀** |
| **撰寫／修改程式碼**（日常單線、前後相依） | **主對話 `Orchestrator`** | 多步驟 **`Orchestrator (Neon High+Low)`**（日常輕量 **`Neon Medium`**，複雜卡關切 **`Neon Extra High`**） | 改碼與除錯仰賴連貫記憶，由 `Neon High` 控管架構、`Neon Low` 承擔 80% 實作與除錯，卡關切 `Extra High` | 改文字或單一明確小修 → 直接單模型 **`Neon Medium`**（或 `Low`） |
| **撰寫／修改程式碼**（大型跨模組平行開發） | **`/swarm`** | Coordinator：**`Neon High`**<br>Workers：**`Neon Low`** | 唯一能**精準指名具體型號**且支援**獨立工作區隔離（`share`/`branch`）**的平行寫碼模式 | 少於 3 個獨立模組或前後相依 → **絕不用 Swarm**，改用 `Orchestrator` |
| **程式碼審查／高風險抓漏**（登入、權限、刪檔、金流、大改後） | **`opencode-runner`** | 預設 **`deepseek-v4.1-flash-free#high`**（`--agent plan` 鎖唯讀） | **消除同廠雙胞胎盲區**，走免費閘道**零消耗 Antigravity 旗艦額度**；最多可錯峰開 3 個並行 | 僅需 Antigravity 內對照規格或管制機無法連目標模型 → **`invoke_subagent`（`research`）** |
| **文件／設計規格審查、補 README、查文件脫節** | **`EGM`**（`/egm-review`、`/egm-bootstrap`、`/egm-drift-report`） | 標準（繼承主模型）或省額度（指定金魚用 `flash`） | 多隻**失憶金魚**從零上下文挑文件漏洞與術語盲區，由 `egm-synthesizer` 彙整去重 | 只改小 README 或內部小文件 → **略過 EGM**，主對話直接校對 |
| **檢驗／跑測試／自修迴圈** | **主對話 `Orchestrator`** | 執行端 **`Neon Low`**（`Orchestrator` 自動接力；兩次失敗停損） | 跑指令、看 traceback、修完重跑屬單線迴圈，不需開子代理 | Swarm 跨模組驗收 → 配 1 位專職 **`Verifier`**（只驗不改） |
| **網頁實測／UI 互動／截圖檢查** | **`invoke_subagent`（`browser`）** | 系統預設 **`Model: "flash"`** | 平台專為瀏覽器操作優化的內建子代理，預設已降階為 `flash` | 靜態抓字或測 API → 主對話終端／工具直接處理 |

> **黃金日常組合（4 原則）**：① **80% 日常（規劃＋寫碼＋跑測試）**用 **`Neon Medium`**，多步驟開 **`Orchestrator (Neon High+Low)`**，複雜卡關切 **`Neon Extra High`**，皆單對話不開子代理；② **大範圍查檔盤點**派 `invoke_subagent (research, flash)` 由 Neon 收網；③ **高風險或改後抓漏**派 `opencode-runner` 免費異質唯讀；④ **大場面重武器**僅於「寫碼前大規格／補文件」用 **`EGM`**、「寫碼時 ≥3 獨立模組」用 **`/swarm`**。

### ② 派工定位與決策樹（主對話 ＋ 四種子代理模式）

```
任務需求產生
  ├── 小改動、前後高度相依？（或想省費兼顧高階規劃但須維持單一連貫記憶？）
  │     └── 【留在主對話】單模型（如日常 `Neon Medium`／卡關 `Neon Extra High`），或選用 `Orchestrator`（`Neon High+Low` 雙檔位自動接力）
  ├── 大範圍查資料、瀏覽器實測、單點協助？
  │     └── 【原生單工子代理（invoke_subagent）】如 research／browser／self，一對一派完即收、摘要回傳
  ├── 高風險邏輯（登入／權限／金流／刪檔）想換不同大腦抓漏？
  │     └── 【外部異質子代理（opencode-runner）】鎖定 --agent plan 唯讀，換獨立開源模型消除雙胞胎盲區
  ├── SPEC.md 定案、準備設計／腦力激盪、金魚審查、補 README 或查文件脫節？
  │     └── 【EGM 外掛工作流（/egm-*）】Elephant 主對話 ＋ 多隻隔離失憶 Goldfish 子代理評審（提問卡片第 ④ 題）
  └── 大型功能拆成 3 個以上互不衝突的模組要平行開發並驗證？
        └── 【原生平行蜂群（/swarm）】由使用者主動召喚，共享看板＋工作區隔離＋專職 verifier 把關
```

### ③ 機制定位快速區分（為何不混用？）

- **Orchestrator 雙模型接力 vs. 隔離子代理**：**Orchestrator 是「單一對話裡的大腦＋手腳自動交接」**（例如 `Neon High` 訂計畫／卡住時接手修正、`Neon Low` 負責改碼／建置／跑測試），對話記憶完全共用、**不開平行分身也不隔離記憶**，目的在於「用較少花費與時間拿到高階規劃品質」。因此它歸屬於「留在主對話」路線，無法取代需要隔離上下文防污染（`invoke_subagent`）、失憶評審（EGM）、異質抓漏（OpenCode）或平行寫碼（Swarm）的子代理模式。
- **原生單工子代理 vs. Swarm 蜂群**：兩者雖都是平台原生機制，但 `invoke_subagent` 是一對一主從、完成即止；Swarm 則是多成員長效共享看板團隊（主對話退居 `Coordinator` 不親自寫碼），且系統規範禁止 AI 擅自啟動 Swarm，須由使用者主動輸入 `/swarm` 召喚（提問卡片第 ③ 題僅於大型平行任務主動提示）。
- **EGM 外掛團隊 vs. OpenCode CLI**：EGM（7 個 `/egm-*` 技能＋10 個評審子代理）底層仍是透過 `invoke_subagent` 啟動「不帶歷史對話的隔離金魚」審查文件與架構；OpenCode CLI 則不受限於主對話的模型家族，改派他廠獨立模型（如 DeepSeek）對程式碼做唯讀抓漏，且不消耗主力額度。
- **EGM vs. Swarm 模型指定差異**：若主對話使用 `Neon`，**Swarm 可透過 `model` 參數明確指定 Coordinator 與 Worker 檔位**（例如 `Neon High` 協調＋`Neon Low` 工兵）；但 **EGM 底層走 `invoke_subagent`，僅支援 `inherit`（同主代理）／`flash_lite`／`flash`／`pro` 四個抽象檔位**（選項區分標準「繼承主模型」與省額度「指定金魚用 `flash`」），**無法直接指名特定細部檔位**。若不需多開隔離分身、只希望單一對話維持記憶並由 `Neon High+Low` 接力，則直接使用內建 `Orchestrator` 模式。

### ④ Native Swarm 團隊協同核心架構原則

1. **協調者不親自動手（Do not do the work）**：
   - Coordinator（主 Agent）是使用者唯一的對話窗口。若 Coordinator 親自寫碼或做耗時任務，將失去對團隊的監控，整個 Swarm 會陷入停滯。Coordinator 的任務僅限於：拆解任務、向 Worker 下達清晰 Brief、判定成果、並在看板上推進下一步。
2. **程式碼修改實體隔離（Workspace Isolation）**：
   - 兩個 Worker 編輯同一個檔案是架構設計上的致命失敗。
   - 凡有程式碼編寫與構建任務的 Worker，必須指派獨立工作區（`workspace: "share"` 或 `"branch"`），各自在其複本中 git commit；驗證員（Verifier）與閱讀員則維持 `inherit` 共享模式。
   - 驗證員只回報問題，絕不親自修復，修復工作一律交回原作者。
3. **門鈴喚醒機制（Doorbell Wakeup）防範 Token 爆炸**：
   - 看板上的 `@name` 是喚醒門鈴（Wakeup doorbell），每一次標記都會喚醒該代理人並消耗一次模型 Token。
   - 嚴禁用 `@all` 廣播非全體必須知曉的狀態；跨代理人引用先前紀錄時一律標記序號（如 `#seq`），嚴禁複製貼上長文。
4. **模型分級調度（Model Tiering：旗艦大腦 ＋ 輕快工兵）**：
   - Swarm 預設繼承主對話模型，但使用者指示具備最高優先權。
   - **最佳架構配置**：由具備深層推理能力的高階檔位（**`Neon High`**）擔任 Coordinator 負責高階決策與架構拆分；底下的多個 Workers 則指派高速度、低延遲且配額充裕的 **`Neon Low`**。既能確保架構品質，又大幅降低團隊高頻看板對話帶來的額度消耗。
5. **為何由全域 Rules（提問卡片）提示守門？**
   - Skill 是被動載入的手冊，而系統規範又禁止 AI 擅自啟動 Swarm，模型無法自行決定啟用平行團隊。
   - 由全域規則的「提問先行（`ask_question`）」第 ③ 題作為前置判斷與提醒（小改動／高度相依不問；符合條件時於卡片選項主動提示「3 個以上獨立模組平行開發可由使用者指定啟用 `/swarm`」），才能確保使用者對派工規模與額度消耗擁有完全控制權。
