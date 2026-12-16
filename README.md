# ai.agent_rules

所有電腦共用的 **coding agent 規則**（目前用 Claude Code、Antigravity、Codex、OpenCode），放在 GitHub，方便每台電腦下載安裝。

> 第一次看：先讀「一、一張圖看懂」和「二、規則要寫在哪裡」就夠了，後面的章節需要時再查。

---

## 一、一張圖看懂

### 1. 規則從哪裡來、裝到哪裡

```mermaid
flowchart LR
  subgraph REPO["本倉庫 ai.agent_rules"]
    G["global_rules.md<br/>全域規則本體"]
    M["machine_rules/<br/>personal.md + &lt;電腦&gt;.md"]
    T["templates/<br/>新專案範本（SPEC / PROGRESS / AGENTS / deploy_nas）"]
    GL["guidelines/<br/>共用規範與備用指引"]
    D["docs/coding_agent_features_table.md<br/>各家工具功能對照（依據）"]
  end

  G --> I(["install.bat / install.sh<br/>+ 最後一行 THIS MACHINE"])
  M --> I
  I --> C["~/.claude/CLAUDE.md<br/>Claude Code 全域"]
  I --> A["~/.gemini/GEMINI.md<br/>Antigravity 全域"]
  I --> X["~/.codex/AGENTS.md<br/>Codex 全域"]
  I --> O["~/.config/opencode/AGENTS.md<br/>OpenCode 全域"]

  T -- 複製後填寫 --> P["各專案的 AGENTS.md<br/>（＋ PROGRESS.md、SPEC.md）"]
  GL -. 按需參考 .-> P
  D -. 設計規則時參考 .-> G
  D -. 設計規則時參考 .-> T
```

### 2. 一次對話，AI 會讀到哪些規則

```mermaid
flowchart TB
  S["你在某個專案開一個新對話"] --> L1
  L1["① 全域規則<br/>CLAUDE.md / GEMINI.md / AGENTS.md<br/>（global_rules.md + 這台電腦的 machine_rules）"]
  L1 --> L2["② 工作區 AGENTS.md<br/>例：D:\AI_Workspace\AGENTS.md<br/>⚠ Claude Code 讀得到；OpenCode 靠 opencode.jsonc 指定；Antigravity / Codex 讀不到"]
  L2 --> L3["③ 專案 AGENTS.md<br/>個人／公司／逆向 三種範本之一"]
  L3 --> L4["④ PROGRESS.md → SPEC.md（有的話）<br/>AGENTS.md 與全域規則叫 AI 先讀"]
  L4 --> W["開始工作"]
```

- 越下層越優先：專案 `AGENTS.md` > 工作區 `AGENTS.md` > 全域規則。
- 全部都是**自動載入**，你不用每次貼規則；④ 是 AI 照 ③ 的指示自己去讀。

### 3. 每台電腦裝了什麼

| 電腦／模式 | AI 工具 | ① 全域規則內容 | 專案同步 |
|---|---|---|---|
| 住家開發機（home） | Claude Code、Antigravity、Codex、OpenCode | `global_rules.md` + `machine_rules/personal.md` | 只用 GitHub |
| 公司開發機（dev） | Claude Code、Antigravity、Codex、OpenCode | `global_rules.md` + `machine_rules/personal.md` | GitHub、`.bundle`（兩邊的中繼） |
| 管制機（controlled） | Antigravity、OpenCode | `global_rules.md` + `machine_rules/personal.md` + `machine_rules/controlled.md` | GitHub（上班時間 `07:30~17:30` 開放直連；非此時段或備援用 `.bundle`） |
| 通用／同事電腦（general） | Claude Code、Antigravity、Codex、OpenCode | `global_rules.md`（純通用規則，不含個人跨機環境設定） | 依各自環境 |
| 雲端沙盒／遠端代理（sandbox） | Claude Code、Antigravity、Codex、OpenCode | `global_rules.md` + `machine_rules/sandbox.md`（非 root 權限邊界、Proxy 限制、無 Localhost 直連等） | 走沙盒 Git/GitHub 整合插件 |

---

## 二、規則要寫在哪裡

新增一條規則前，照這張表由上往下找第一個符合的：

| 這條規則… | 寫在 | 範例 |
|---|---|---|
| 含公司內部資訊（主機、內網路徑、專案名稱） | 工作區 `AGENTS.md`（不進本倉庫） | 內網磁碟對應 |
| 管的是別人的 fork（不能改它的 `AGENTS.md`） | 工作區 `AGENTS.md` | fork 只讀、同步上游的做法 |
| 只適用個人跨機流程（三機分工、GitSync、`.bundle`） | `machine_rules/personal.md` | 住家／公司／管制機同步流程 |
| 只適用某一台電腦 | `machine_rules/<電腦代號>.md` | 管制機的防毒限制、沙盒邊界 |
| 跨專案共用規範、編碼避坑或備用規則 | `guidelines/` | 腳本編碼規範、Claude Code 細節 |
| 只有公司專案用得到 | `templates/AGENTS_company.md`「公司專案規則」區塊 | 發布、成品防毒相容、NAS 容器 |
| 只有逆向分析專案用得到 | `templates/AGENTS_reverse.md`「逆向分析規則」區塊 | 原版備份、寫入長度檢查 |
| 只有一個專案用得到 | 該專案的 `AGENTS.md` | 某工具的業務規則 |
| 是查表、清單、操作步驟 | 本 README | 開發用 CLI 清單、AI 生圖規範 |
| **每次對話、每個專案與同事都通用** | `global_rules.md`（200 行內） | 用繁體中文、提問卡片、`.venv` |

> 原則：全域規則每次對話都整份載入，佔額度又容易干擾，所以**能不放全域就不放**。

---

## 三、檔案總覽

| 檔案 | 給誰看 | 用途 |
|---|---|---|
| `global_rules.md` | AI | 全域通用規則本體（不含個人電腦與跨機設定，方便分享給同事參考） |
| `machine_rules/personal.md` | AI | 個人跨機環境與 GitSync 同步規則（`home`／`dev`／`controlled` 模式自動附加） |
| `machine_rules/controlled.md` | AI | 只裝到管制機的規則 |
| `machine_rules/sandbox.md` | AI | 只裝到雲端沙盒／遠端代理環境的規則（非 root 權限邊界、Proxy 限制、無 Localhost 直連等） |
| `templates/AGENTS.md` | AI | 個人專案範本 |
| `templates/AGENTS_company.md` | AI | 公司專案範本（含「公司專案規則」區塊與 NAS 部署指標） |
| `templates/AGENTS_reverse.md` | AI | 逆向分析專案範本（含「逆向分析規則」區塊） |
| `templates/PROGRESS.md`、`templates/.gitignore` | AI 與人 | 進度交接檔、Git 排除清單範本 |
| `templates/SPEC.md` | AI 與人 | 新專案規格範本（還沒寫程式時的規劃，附搬移對照表） |
| `templates/colab_notebook.md`、`templates/colab_notebook.ipynb` | AI | Colab 筆記本排版規範與骨架（專案要用 Colab 算力時才用） |
| `templates/deploy_nas/` | AI 與人 | NAS 容器部署與發布規範套件（含標準 Dockerfile [Python 3.13]、Compose、.dockerignore、GitSync 排除與保護、反向中繼快遞模式架構指南） |
| `templates/hooks/ag_stop_card_guard.py` | Antigravity | Antigravity `Stop` Hook 防漏圖卡檢查腳本（僅非管制機安裝，管制機因防毒不裝） |
| `guidelines/claude_code_rules.md` | AI 與人 | Claude Code 專屬進階規則、並存細節與防凍結設定備忘 |
| `guidelines/script_encoding.md` | AI 與人 | `.bat`／`.vbs`／`.ps1`／`.sh` 編碼避坑、CP950、PowerShell 5.1 限制與跨 Linux `sys.platform` 分流規範 |
| [`ai.agent_skills`](../ai.agent_skills/) | AI 與人 | 獨立對稱之技能母本庫（收錄全域與專案專屬 Skills：`opencode-runner`、`prompt-audit`、`threejs`、`frontend-suite`、`document-skills` 等，安裝腳本自動偵測連動） |
| `docs/ai_agent_engineering.md` | AI 與人 | LLM／agent 原理、七層演進、上下文管理、Harness 稽核 A～J｜什麼時候讀：想理解「為什麼要這樣設計規則」、要稽核或改善 agent 環境時 |
| `docs/subagent_guide.md` | AI 與人 | 多代理派工紅線、全工況最佳配置總表與黃金日常組合、四種子代理模式（`invoke_subagent` / `opencode-runner` / `EGM` / `/swarm` vs. `Orchestrator`）｜什麼時候讀：要決定開哪種代理、配什麼模型、如何平行開發或抓漏時 |
| `docs/coding_agent_features_table.md` | AI 與人 | 各家 coding agent 功能對照表（含四種子代理／EGM／`Orchestrator` 與雲端沙盒），附查證日期｜什麼時候讀：寫規則、改安裝腳本、懷疑工具讀不到規則時 |
| `docs/claude_code_permissions_deny.md` | AI 與人 | Claude Code 防凍結規則與 `permissions.deny` 設定說明｜什麼時候讀：新增敏感專案、Claude 被 safeguards 擋住時 |
| `docs/rule_maintenance_sop.md` | AI 與人 | 規則整理與 Harness 稽核 SOP（含 `/prompt-audit` 快篩）：盤點、提案、套用、驗證、停損｜什麼時候讀：規則超過 200 行、同一件事寫在很多檔案、每月整理時 |
| `docs/verification_sources.md` | AI 與人 | 查證狀態與來源總表，含「推測」「查不到」清單｜什麼時候讀：每月重新查證、要確認某句話有沒有官方依據時 |
| `install.bat`／`install.sh` | 人 | 安裝腳本（Windows／Linux、macOS） |
| `AGENTS.md` | AI | 維護**本倉庫**時的規則（含修改後的驗證方式） |
| `PROGRESS.md` | AI 與人 | 本倉庫的進度與待決定事項 |
| `README.md` | 人 | 本檔 |

> **建議閱讀順序**：
> - 第一次接觸：`ai_agent_engineering.md` 第一～五節 → `coding_agent_features_table.md` 第一～三、五節。
> - 日常派工與子代理選型：`subagent_guide.md` → `coding_agent_features_table.md` 2-2-1 節。
> - 要動手改規則：`rule_maintenance_sop.md` → `ai_agent_engineering.md` 第六節 → `verification_sources.md`。
> - Claude 被擋：`claude_code_permissions_deny.md` 第一～六節。

---

## 四、安裝

三台實體機要安裝，另有通用與雲端沙盒模式。

1. 取得這個倉庫，放在 `D:\AI_Workspace\ai.agent_rules`（Ubuntu 放在 `~/AI_Workspace/ai.agent_rules`）：
   - 住家開發機、公司開發機、管制機（上班時間 `07:30~17:30`）：從 GitHub `git clone`／拉取。
   - 管制機非上班時段或備援：在公司開發機用 GitSync「管理專案 / .venv」→「可加入的資料夾」把本倉庫加進清單並推送到 `.bundle`；再到管制機下載 `.bundle`，用「從 .bundle 建立」取得。
2. Windows：雙擊 `install.bat`，按 `1`（住家開發機）、`2`（公司開發機）、`3`（管制機）、`4`（通用／同事電腦，只裝通用規則）或 `5`（雲端沙盒／遠端代理）。
   Linux／macOS：執行 `sh install.sh`。
3. 重新啟動 Claude Code／Antigravity／Codex／OpenCode。

- 安裝內容：
  - `general`（通用／同事模式）= `global_rules.md` + 最後一行 `THIS MACHINE: general`
  - `sandbox`（雲端沙盒模式）= `global_rules.md` + `machine_rules/sandbox.md` + 最後一行 `THIS MACHINE: sandbox`
  - `home`／`dev`／`controlled`（個人模式）= `global_rules.md` + `machine_rules/personal.md` +（有的話）`machine_rules/<電腦代號>.md` + 最後一行 `THIS MACHINE: <電腦代號>`
- 安裝目的地：`~/.claude/CLAUDE.md`（Claude Code）、`~/.gemini/GEMINI.md`（Antigravity）、`~/.codex/AGENTS.md`（Codex）、`~/.config/opencode/AGENTS.md`（OpenCode）。註：`guidelines/` 與 `templates/` 留存於本倉庫供按需查閱，不隨安裝腳本複製到全域設定目錄。
- 全域技能派發：技能母本庫集中於對稱倉庫 [`ai.agent_skills`](../ai.agent_skills/) 管理；當工作區上層存在該倉庫時，`install.bat`／`install.sh` 末段會自動偵測並觸發 `deploy_global_skills` 派發至四大 Agent 全域技能目錄。
- 原本已有的檔案會先備份成 `CLAUDE.md.日期_時間.bak`（其他目的地同理）；內容相同就略過。
- 開發機、通用機與沙盒（home、dev、general、sandbox）另外設定 Claude Code **同時讀 `CLAUDE.md` 與 `AGENTS.md`**（個人模式另含 **資安防凍結阻擋清單 `permissions.deny`**）：`~/.claude/settings.json` 不存在就建立；已存在只檢查，缺少設定時顯示 `[WARN]`，請手動在檔案裡加入下面這段（和原有內容合併，注意逗號；細節見 `guidelines/claude_code_rules.md` 與 `docs/claude_code_permissions_deny.md`）：
  ```json
  "permissions": {
    "deny": [
      "Read(./**/google.cloud_oauth.relay/**)"
    ]
  },
  "pluginConfigs": {
    "agents-md@builtin": {
      "options": { "instructionFiles": "claude-md-and-agents-md" }
    },
    "cc-plugin-agents-md@builtin": {
      "options": { "instructionFiles": "claude-md-and-agents-md" }
    }
  }
  ```
  - **外掛 ID 設定**：上方範本同時寫入新舊兩種外掛 ID 以相容各版本（版本分界與查證依據見對照表第二節）；亦可直接在 Claude Code 執行 `/config`（把「Project instructions」改成 `claude-md-and-agents-md`）設定。
  - **阻擋路徑注意**：`permissions.deny` 的 `./` 相對路徑是以「啟動 Claude Code 時所在的資料夾」為起點（非倉庫根目錄），跨資料夾啟動時的保護效果尚待實測；請勿在含敏感專案的上層目錄啟動 Claude Code；設定後可執行 `/permissions` 確認。管制機沒有 Claude Code，不設定。
- 非管制機（home、dev、general、sandbox）另外設定 Codex **一般模式啟用互動提問卡片**：`~/.codex/config.toml` 不存在時建立；已存在但未啟用 `default_mode_request_user_input = true` 時，若偵測到 `codex` CLI 則先備份再執行 `codex features enable default_mode_request_user_input` 安全補上（無 CLI 時顯示 `[WARN]` 請手動補入 `[features]`）。管制機沒有 Codex，不設定。
- 非管制機（home、dev、general、sandbox）另外設定 Antigravity **防漏圖卡 `Stop` Hook**：將 `templates/hooks/ag_stop_card_guard.py` 安裝至 `~/.gemini/config/hooks/ag_stop_card_guard.py`，並在 `~/.gemini/config/hooks.json` 不存在時建立；若 `hooks.json` 已存在但缺少 `stop-card-guard`，會顯示 `[WARN]`，請手動將下方區塊合併進既有 JSON 物件（管制機因端點防毒行為監控，不安裝此 Hook）：
  ```json
  "stop-card-guard": {
    "enabled": true,
    "Stop": [
      {
        "type": "command",
        "command": "python hooks/ag_stop_card_guard.py",
        "timeout": 10
      }
    ]
  }
  ```
  （Linux／macOS／sandbox 請將 `"command"` 改為 `"python3 hooks/ag_stop_card_guard.py"`）
- OpenCode 另外建立 `~/.config/opencode/opencode.jsonc`（不存在才建立；已存在只檢查，缺少設定時顯示 `[WARN]`）。Windows 寫入的路徑是 `D:/AI_Workspace/AGENTS.md`，Linux／macOS 是 `~/AI_Workspace/AGENTS.md`（`general` 與 `sandbox` 僅建 `git push` 權限詢問，不綁個人路徑）：
  ```jsonc
  {
    "$schema": "https://opencode.ai/config.json",
    "instructions": ["D:/AI_Workspace/AGENTS.md"],
    "permissions": [
      { "action": "read", "resource": "*google.cloud_oauth.relay*", "effect": "deny" },
      { "action": "shell", "resource": "git push *", "effect": "ask" }
    ]
  }
  ```
  - **為什麼要 `instructions`**：OpenCode 從工作區往上只找到家目錄；`D:\AI_Workspace` 在家目錄以外，上層的 `AGENTS.md` 不會自動載入，要靠這一行指定。
  - **權限規則**：`permissions` 的 `*` 會跨 `/` 比對，所以 `*google.cloud_oauth.relay*` 擋掉整個資料夾的讀取；`git push` 改成每次詢問（對應全域規則第 8 節「未經同意不得 push」）。要再加規則就照 `docs/coding_agent_features_table.md` 的「拒絕讀取特定路徑」列。

## 五、修改規則

```mermaid
flowchart LR
  E["① 改倉庫裡的檔案<br/>（不要改安裝後的 CLAUDE.md / GEMINI.md / AGENTS.md）"] --> V["② 照 AGENTS.md<br/>跑驗證"] --> R["③ 重新執行<br/>install.bat"] --> P["④ commit、推送 GitHub"] --> B["⑤ 管制機拉取後再安裝<br/>（日間直連 GitHub，或經 .bundle 備援）"]
```

- 改的是範本（`templates/`）時，還要到各專案把標記之間的區塊**整段替換**（見第六節）。

---

## 六、各層規則細節

### 工作區規則（`D:\AI_Workspace\AGENTS.md`）

- **不是必要的**。僅兩種情況建立：不能進倉庫的公司內部資訊，或底下是別人的 fork 不能改其 `AGENTS.md`。判定條件見全域規則第 5 節。
- ⚠ **只有 Claude Code 預設讀得到**：Antigravity 往上找規則只到工作區根目錄；Codex 只到 Git／專案根目錄；OpenCode 從工作區往上只找到家目錄，`D:\AI_Workspace` 在家目錄以外，要靠 `~/.config/opencode/opencode.jsonc` 的 `instructions` 指定（安裝腳本已寫好）。四個工具都要遵守的規則放全域或專案。
- 公司工作區 = 公司專案的上一層資料夾，不進 Git、不跨電腦同步；跨專案共用文件改放各參與專案的 `docs/`。

### 公司專案規則（`templates/AGENTS_company.md`）

- 內網、NAS Docker 容器、發布、防毒相容（含禁止 VBS 呼叫 `Shell.Application`）與除錯回報寫在各公司專案 `AGENTS.md` 的「公司專案規則」標記區塊內（版本提醒機制見全域規則第 2 節）。
- **修改時**：改範本標記之間的內容並更新版本日期，再到每個公司專案整段替換；專案特有內容寫在標記外面。

### 逆向分析規則（`templates/AGENTS_reverse.md`）

- 新逆向專案直接複製這個範本當成 `AGENTS.md`，再填上半部的專案類型、軟體名稱、來源、目的與安裝路徑。
- 專案類型分兩種：「修改用」（改自己的軟體，例如中文化）、「研究用」（了解功能做法後自己重寫）。規則區塊分「共通」「修改檔案時」「研究用」三段，兩種專案都貼整段，AI 依專案類型套用（2026-10-21 起；研究用專案經使用者決定，也可以照「修改檔案時」改少數 byte）。
- 每個逆向專案是獨立的 Git 倉庫（Antigravity 開啟該倉庫時只讀到倉庫根目錄，讀不到倉庫以上），所以每個專案各貼一份；修改時更新「逆向規則版本」日期，再到各專案整段替換。

### 各台電腦與個人跨機規則（`machine_rules/`）

- `personal.md`：個人三機分工、GitSync 與 `.bundle` 跨機同步、Python 3.11 補充與 `google.cloud_oauth.relay` 阻擋（在 `home`／`dev`／`controlled` 模式自動附加；`general` 與 `sandbox` 不載入）。
- `controlled.md`：管制機專屬限制（防毒行為監控、禁止 VBS 呼叫 `Shell.Application`、無管理員權限安裝、PowerShell 5.1 語法、外網連線限制速覽與 Codex 生圖限制）。開發機不受此限。
- `sandbox.md`：雲端 Linux 沙盒非 root 權限、Proxy 代理、無 Localhost 直連與 UI Artifact 預覽、即時落盤與子代理限制。
- 要給某台加專屬規則，新增 `machine_rules/<電腦代號>.md` 即可，安裝腳本會自動附加。

### 專案的檔案

開新專案從 `templates/` 複製對應範本（公司專案用 `AGENTS_company.md`、逆向分析用 `AGENTS_reverse.md`），舊專案缺少時補上；各檔案用途見全域規則第 5 節。

新專案的流程：

```mermaid
flowchart LR
  A["① 規劃<br/>寫 SPEC.md<br/>（網頁或任何 coding agent）"] --> B["② 你確認後<br/>交給 coding agent 寫程式"]
  B --> C["③ 建立 AGENTS / README / PROGRESS<br/>搬走 SPEC.md 標「開始寫程式時」的內容"]
  C --> D["④ 開發中<br/>SPEC.md = 要做什麼<br/>PROGRESS.md = 做到哪"]
  D --> E["⑤ 第一版你實測確認<br/>搬完其餘內容，經你同意刪除 SPEC.md"]
```

### 日常開發體驗（免記指令，全靠互動式提問卡片）

- **不需背 `/plan`、`/grill-me` 等指令**：直接用白話輸入需求（維持 Vibe Coding）。當任務屬於新規劃、有 2 種以上做法，或會修改 3 個以上檔案／跨檔案連動／單檔大改／觸及設計定案或 EGM 關鍵字時，全域規則會強制 AI 先跳出選擇題卡片（`ask_question`／`AskUserQuestion`／`question`／`request_user_input`）。僅於「開新專案／需求尚模糊」或「超大型跨檔改動怕改亂」時，卡片 ① 會主動提醒可改手動輸入 Antigravity `/grill-me` 或 `/plan`。
- **一張卡片對齊決策**：卡片會一次問齊 **① 規劃方案與預計影響檔案**（首項標推薦並附白話優缺點）、**② 自我迴圈驗證方式**（改完自動跑測試修到過為止），並依情境動態加問 **③ 是否派子代理**（留主對話參考 `Neon Medium`／`Orchestrator Neon High+Low`／`Neon Extra High`；依工況推薦 `invoke_subagent` `research`/`flash`、`opencode-runner` 唯讀抓漏或大模組提示 `/swarm` `Neon High`＋`Neon Low`）、**④ 是否啟動 EGM 技能**（首項略過省額度，其餘區分標準繼承主模型與省額度 `flash`）。
- **已明確指定改法的小修改**（例如改一句文字、調按鈕位置）：直接輸入需求即可，AI 不會跳卡片打擾。

---

## 七、各工具自動讀取的規則檔

> 各工具規則檔載入機制、對照表與查證依據詳見 `docs/coding_agent_features_table.md`。

**四個要記住的坑**

1. **自己的專案不要建立 `CLAUDE.md`**：Antigravity、Codex 與 OpenCode V2 都不讀它；fork 專案保留原檔不動，自己的規則寫在 `AGENTS.md`（詳見全域規則第 5 節）。
2. **模組化資料夾四家不通用**：預設只用單一 `AGENTS.md`，不另建 `.agents/rules/` 或 `.claude/rules/`（詳見全域規則第 5 節）。
3. **工作區 `AGENTS.md` 不是每家都自動讀**：OpenCode 需要 `opencode.jsonc` 的 `instructions` 指定（安裝腳本已寫好），Antigravity 與 Codex 讀不到（詳見上一節）。
4. **網頁版聊天介面（claude.ai、ChatGPT、Gemini）的 Instructions 是另外設定的**，不會自動讀取本機規則檔。

---

## 八、coding agent 功能查證

各家 coding agent 的規則檔、Skill、Hook 載入方式常常改版，改了會直接影響 AI 讀不讀得到規則。所以把功能整理在 `docs/coding_agent_features_table.md`，每列附查證日期，**每個月重新查一次**：

1. 請 AI：「重新查證 `docs/coding_agent_features_table.md`」。AI 照第六節的官方網址逐頁對照，只改有變動的列，並更新該列與開頭的查證日期。
2. 有變動的列，對照第三節「依賴本表的規則」，修改對應的規則檔。
3. 在 Claude Code 執行 `/doctor prompt-audit`（需 v2.1.283 以上），或在任一工具執行全域技能 `/prompt-audit`（搭配 `audit_scanner.py` 靜態快篩），自動檢查規則檔與技能檔有無過時高壓寫法、矛盾、失效路徑或超過單檔 24KB／200 行上限。
4. 照第五節「修改規則」重新安裝、提交。

- AI 處理規則檔、Skill、Hook 設定時，發現上次全面查證已超過 1 個月，會提醒你（或由本機每月定期巡檢 Automation 協助）。
- 要加入新的 coding agent 時，照該檔第四節的步驟做。

---

## 九、查表區

### 開發用 CLI 清單

全域規則第 1 節指向這張表。你要求檢查時，AI 用 `Get-Command`（Ubuntu 用 `command -v`）逐一確認，經你同意再安裝。新裝了其他開發用 CLI 時補進來。

| 用途 | 指令 | 開發機（Windows／Ubuntu） | 管制機 |
|---|---|---|---|
| AI 寫程式 | `claude`（Claude Code）、`agy`（Antigravity）、`codex`（Codex）、`opencode`（OpenCode，支援 `opencode run` 背景子代理；未在 PATH 時用桌面 App） | 都要（`npm i -g @opencode/cli`） | Antigravity、`opencode`（免安裝獨立版，限用免費模型；無法使用 Claude Code、Codex） |
| 版控 | `git`、`git-lfs`、`gh` | 都要 | GitSync 內附 PortableGit 與免安裝版 `gh`；防火牆於上班時間 `07:30~17:30` 開放 `github.com`／`api.github.com`，但依賴 `objects.githubusercontent.com` 的 `git-lfs`／`gh release download` 仍受限 |
| Python | `python`（3.11）、`pip`、`uv`、`ruff`、`ty` | 都要；Ubuntu 用 `uv` 取得 3.11；`ruff` 與 `ty` 用 `uv tool install` 安裝（**僅裝開發機，不寫進公司專案 `requirements.txt`**；前端巡檢用 `playwright` 僅裝該專案 `.venv`） | 已安裝 `python`（3.11）、`pip`、`uv`、`ruff`、`ty`（2026-11-30 實測；`py` 另有 3.12，尚無 3.13；`ruff`／`ty` 以 `uv tool install` 裝於使用者目錄，不入公司專案 `requirements.txt`） |
| PowerShell | `pwsh`（PowerShell 7）、`powershell.exe`（Windows 5.1） | 開發機執行複雜命令／驗證優先用 `pwsh`；交付用 `.ps1` 與成品驗收一律以 `powershell.exe`（5.1）搭 `Language.Parser` 通過為準 | 僅內建 `powershell.exe`（5.1，無 `pwsh`） |
| Node.js | `node`、`npm`、`npx` | 都要 | 已安裝（2026-11-30 實測免管理員裝於 `%LOCALAPPDATA%\Programs\nodejs`，按需使用） |
| 雲端部署 | `wrangler`（Cloudflare，`npm i -g`）、`gcloud`／`gsutil`／`bq`（Google Cloud SDK） | 需要時安裝 | 不安裝（連線未確認） |
| 雲端運算 | `colab`（Google Colab，`uv tool install google-colab-cli --python 3.12`） | Ubuntu 需要時安裝／Windows 不支援 | 已安裝（2026-11-30 實測透過 `uv tool install` 搭配 Python 3.12 安裝 `google-colab-cli`） |
| 知識庫／筆記本 | `notebooklm`（NotebookLM，`uv tool install "notebooklm-py[browser]"`） | 需要時安裝 | 已安裝（2026-12-14 實測透過 `uv tool install "notebooklm-py[browser]"` 安裝 v0.8.7，可正常認證與存取） |

### 專案內資料夾（商業軟體式收納）

全域規則第 5 節指向這張表。比照一般商業軟體「檯面上只留開關與說明書，零件全部收進後台資料夾」的做法：

- **專案根目錄只放**：
  - 啟動器：`.bat`、`.cmd`、`.vbs`、`.exe`、`.sh`（使用者雙擊或執行的唯一入口）
  - 說明書：`README.md`、`使用說明.txt`
  - AI 規則與交接檔：`AGENTS.md`、`PROGRESS.md`、`SPEC.md`
  - 必要的頂層設定：`.gitignore`、`.gitattributes`、`.env`、`.env.example`、`requirements.txt`、`.venv/`
- **禁止散落在根目錄**：`.py`／`.js`／`.gd` 等程式碼、圖片／音效素材、設定檔、測試腳本、log 紀錄與暫存檔，一律分類收進以下子資料夾（有需要才建立，不預先建立空資料夾）：

| 資料夾 | 用途 |
|---|---|
| `src/` | 程式碼（Python `.py`、腳本模組等；桌面工具完工收納時含啟動腳本、圖示） |
| `assets/` | 圖片、圖示、音效、字型等靜態素材（AI 生成圖片可放 `assets/generated/`） |
| `config/` | 設定檔（`.json`、`.ini`、`.yaml` 等；程式優先讀 `config/.env` 再退回 `.env`） |
| `web/` | 要發布到網站的靜態檔案；整個資料夾就是發布白名單，不放開發用的檔案 |
| `static/` | Python 程式（例如 FastAPI）的前端 |
| `scripts/` | 輔助腳本、資料轉換程式 |
| `data/` | 資料；要不要進 Git 依專案在 `.gitignore` 決定 |
| `sample_data/` | 範例資料（一律用虛構值），讓開發機連不到內網時也能測試 |
| `logs/` | 記錄檔，列入 `.gitignore` |
| `tests/` | 測試 |
| `docs/` | 技術文件、規範、API 文件、筆記等參考檔案；一律用 `docs/`，不用 `doc/`（2026-10-22 起所有專案統一；桌面工具完工收納時 `README.md` 與 `PROGRESS.md` 收進 `docs/`）；大檔要不要進 Git 依專案在 `.gitignore` 決定 |
| `deploy/<部署方式>/` | 只放部署設定（例如 `nas/`、`portable/`）；沒有部署設定檔時不建立 |
| `scratch/` | 開發暫存，列入 `.gitignore`，不部署 |
| `colab/` | Google Colab 筆記本（`.ipynb`），照 `templates/colab_notebook.md` 排版（支援 L4／A100／G4 GPU 選擇指引）；提交前清除輸出 |

> **桌面工具完工收納與操作手冊補充**：
> 交付他人操作或定時執行的桌面工具完工時，根目錄僅保留啟動捷徑／入口、圖文操作手冊 PDF（`<工具名稱>_操作手冊.pdf`，以無頭瀏覽器將 HTML 介面圖步驟匯出成向量 PDF）與各分類資料夾；`AGENTS.md` 留在根目錄（內文指向 `docs/PROGRESS.md`）並以 `attrib +h AGENTS.md` 設為隱藏，確保各家 AI 自動讀取且檔案總管預設不干擾操作。

### AI 生圖規範（Antigravity 優先，Gemini Web 次之，Codex 付費備援）

全域規則第 9 節指向這裡。專案需要生成點陣圖素材（插畫、背景、圖示、概念圖等）時，**嚴格依照以下優先順序**：

> **Codex 免費方案限制（2026-11-24 實測）**：免費版 ChatGPT 帳號在 Codex 工作階段不會掛載內建 `image_gen` 工具，僅 Plus／Pro 付費方案可用。
> **管制機連線限制（2026-10-27 實測）**：管制機外網無法連線至 OpenAI / Codex 生圖服務；在管制機上請一律走第一優先的 Antigravity `image-generator` 子代理，或在住家／公司開發機產圖後經 GitSync `.bundle` 帶過來。

1. **第一優先：Antigravity 內建 `gemini-3.1-flash-image`（或更高版本，免 API Key，走 Antigravity 登入額度）**
   - 在 **Antigravity** 內：直接呼叫內建 `invoke_subagent(TypeName="image-generator", ...)` 子代理，再將產出的圖片複製或轉存至 `assets/generated/`。
   - 在 **Claude Code、Codex、OpenCode** 內：透過 `agy-imagegen-bridge` 技能，由 PowerShell 呼叫本機 `agy -p`（2026-10-25 實測確認：讓 `agy -p` 單純呼叫 `image-generator` 子代理，圖片會自動存入 `%USERPROFILE%\.gemini\antigravity-cli\brain\<對話ID>\`，再由外層 PowerShell 取最新圖檔轉存至專案，完全不會卡在 `agy` 內部的終端機權限確認）：
     ```powershell
     $agyExe = if (Get-Command agy -ErrorAction SilentlyContinue) { "agy" } else { "$env:LOCALAPPDATA\agy\bin\agy.exe" }
     $project = (Get-Location).Path
     $target = Join-Path $project 'assets\generated\image-name.png'
     New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target) | Out-Null
     $startTime = Get-Date
     $prompt = 'Invoke the built-in image-generator subagent to generate: [描述畫面、風格、構圖與限制]. Do not run any shell commands; just wait for the subagent to finish and reply with the saved file path.'
     & $agyExe -p $prompt
     $genFile = Get-ChildItem "$env:USERPROFILE\.gemini\antigravity-cli\brain" -Recurse -File -Include *.jpg,*.jpeg,*.png |
         Where-Object { $_.LastWriteTime -ge $startTime } |
         Sort-Object LastWriteTime -Descending |
         Select-Object -First 1
     if (-not $genFile) { throw "Antigravity image-generator did not produce an image file." }
     if ($target.EndsWith('.png') -and $genFile.Extension -match '^\.jpe?g$') {
         Add-Type -AssemblyName System.Drawing
         $img = [System.Drawing.Image]::FromFile($genFile.FullName)
         $img.Save($target, [System.Drawing.Imaging.ImageFormat]::Png)
         $img.Dispose()
     } else {
         Copy-Item -LiteralPath $genFile.FullName -Destination $target -Force
     }
     ```
2. **第二優先（備援或指名）：Gemini 網頁版免費額度 `gemini-web-imagegen`（免 API Key，走 `gemini.google.com` 網頁端 Cookie 額度）**
   - 當第一優先（Antigravity 內建生圖）因密集生成約 12～20 張觸發 `429 RESOURCE_EXHAUSTED`（約 4～5 小時冷卻）時，或使用者指定「用 Gemini 網頁版生圖」時採用。
   - 透過全域技能 `gemini-web-imagegen` 內附之 `scripts/gemini_web_gen.py`（基於 `gemini-webapi >= 2.1.1`），自動從本機已登入之 Chromium/Edge 設定檔以 CDP 無頭提取 `__Secure-1PSID` 與 `__Secure-1PSIDTS`（免手動按 F12），直接向 `gemini.google.com` 發送生圖或參考圖改圖請求並自動補償至 2K（2560×1440 / 2048px）畫質。
3. **第三優先（僅限 ChatGPT Plus／Pro 付費帳號）：Codex 內建 `$imagegen`（免 API Key，走付費 ChatGPT 登入額度）**
   - 免費版 ChatGPT 帳號與管制機皆不可用；僅限已訂閱 ChatGPT Plus／Pro 的開發機作為備援或指名使用。
   - 在 **Codex** 內：直接呼叫內建 `image_gen`（`$imagegen`）工具。
   - 在 **Antigravity、Claude Code、OpenCode** 內：透過 `codex-imagegen-bridge` 技能，由 PowerShell 呼叫本機 `codex exec` 執行 `$imagegen`（以 `-` 透過 stdin 管線傳入避免卡死與引號切分）：
     1. 先確認 `Get-Command codex` 存在，且 `codex login status` 為 ChatGPT 登入（不可讀取或印出 `%USERPROFILE%\.codex\auth.json`）。
     2. 建立輸出目錄（預設 `assets/generated/`，不覆寫既有檔案），執行：
        ```powershell
        $OutputEncoding = [System.Text.UTF8Encoding]::new($false)
        $project = (Get-Location).Path
        $target = Join-Path $project 'assets\generated\image-name.png'
        New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target) | Out-Null
        $prompt = '$imagegen Generate: [描述畫面、風格、構圖與限制]. Save or copy the final PNG to ' + $target + '. Do not use an API key or API fallback.'
        $prompt | codex exec --skip-git-repo-check --sandbox workspace-write --cd $project -
        ```
     3. 確認目標路徑的圖檔已產生且可讀取。
4. **禁止事項**：
   - 嚴禁使用 Pollinations 等第三方免費生圖網站、帶浮水印或降畫質的替代服務。
   - 未經使用者明確要求，不得切換至需要 `OPENAI_API_KEY` 的付費 CLI／API 模式。
5. **Gemini 頻率限制與防鎖自保機制（重要避坑）**：
   - **原因**：Google 生圖模型（Imagen 3 系列）對短時間內的高頻請求有嚴格的 RPM（Requests Per Minute）限制與防濫用風控，連續快速請求極易觸發 HTTP 429（`RESOURCE_EXHAUSTED`）並導致帳號被暫時凍結 5～15 分鐘。
   - **批次產圖控流與備援分流**：透過腳本使用 Gemini 連續產圖時，務必在每張圖片之間加入強制冷卻暫停（建議 `time.sleep(18)`，至少 15～20 秒）；若捕獲限流或 429 錯誤，必須指數退避休眠至少 60 秒再重試，或改切第二優先 `gemini-web-imagegen`（具 Plus／Pro 帳號時可改用第三優先 Codex），嚴禁使用 `for` 迴圈無間隔狂刷。

### Antigravity 模型分工與思考等級（Thinking Level）建議

> 以下分工與思考等級為個人實務建議（官方文件僅說明可選 Low／Medium／High，且 Gemini 4 Argon 需 Google AI Pro 以上方案才可使用）。

| 任務性質 | 建議模型 | 建議思考等級 | 理由 |
|---|---|---|---|
| 新專案規劃、跨檔案架構設計、程式審查 | `Gemini 4 Argon`（`gemini-4-argon`）或 Claude Code | `Medium`／`High` | 邏輯嚴密，適合把關規格與抓深層問題 |
| 日常功能開發、除錯、有 2 種以上做法的修改 | `Gemini 3.8 Flash`（`gemini-3.8-flash`） | `Medium`／`High` | 省 token 主力；開 Medium 以上較能穩定遵守提問卡片與驗證規則 |
| 已明確指定改法的小修改（改文字、調按鈕位置） | `Gemini 3.8 Flash`（`gemini-3.8-flash`） | `Low` | 回應最快、最省額度 |

### 管制機上的 Antigravity 設定建議

| 設定 | 建議值 | 原因 |
|---|---|---|
| Terminal Command Auto Execution | Always Proceed | 防毒限制已寫進管制機專屬規則，AI 從源頭就不會產生會被攔截的指令 |
| Non-Workspace File Access（工作區外的檔案存取） | Always Ask 或 OFF | 避免 AI 讀寫工作區以外的資料夾 |

### Python 升級評估

Python 3.11 的安全更新到 2027-10 結束（已查證：官方 PEP 664 `https://peps.python.org/pep-0664/`）；NAS Docker 容器鏡像採用 `Python 3.13`（PEP 719 安全更新至 2029-10），管制機本機實測目前有 3.11 與 3.12（尚無 3.13）。2027 上半年要評估將管制機與公司專案統一升級到 3.12／3.13 時：

1. 在開發機用測試用的 `.venv` 跑過主要專案（公司專案優先）。
2. 確認管制機能以「僅限目前使用者」安裝新版本（不需要管理員權限）。
3. 兩項都通過後，再改全域規則第 6 節的 Python 版本規定與公司專案規則。

---

> 本倉庫目前是 GitHub 私人倉庫，但仍不要寫入公司內部主機名稱、內網路徑、員工編號等資訊：全域規則會安裝到每台電腦，倉庫日後也可能公開。
