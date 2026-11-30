# 管制機 Rules 與 Skills 完整盤點清冊

> **盤點日期**：2026-11-28  
> **盤點對象**：管制機（`THIS MACHINE: controlled`）  
> **脫敏說明**：本文件所有個人家目錄路徑均以 `~/` 表示，且不含任何帳號識別、API 金鑰或內網資訊。

---

## 摘要總覽

本機上的「30 個 Skill」可對應兩種常見統計口徑，為避免跨工具比對或日後維護產生歧義，本清冊同時完整收錄並標註如下：

| 統計口徑 | 計算組成 | 合計 | 說明 |
|---|---|---|---|
| **口徑一：非內建 Skills 去重總計** | 使用者全域 `14` ＋ 外掛內附 `13` ＋ OpenCode 獨有 `3` | **30 個** | 聚焦自行部署與 Marketplace 外掛安裝的能力（含跨工具重複去重） |
| **口徑二：Antigravity 本體 Skills** | 使用者全域 `14` ＋ 系統內建 `16` | **30 個** | 貼齊 Antigravity 自身目錄（另附外掛內附 `13` 個） |

### 類別數量一覽表

| 類別 | 項目數 | 主要存放路徑（脫敏） | 備註 |
|---|---|---|---|
| 全域合成規則（Rules） | 1 份核心（同步 4 處） | `~/.gemini/GEMINI.md`、`~/.config/opencode/AGENTS.md` 等 | 113 行／19,914 bytes（`2026-11-26` 部署） |
| 專案工作區規則 | 依工作區動態載入 | `<專案根目錄>/AGENTS.md` | 例：`ai.agent_rules/AGENTS.md` |
| Antigravity 使用者全域 Skills | 14 個 | `~/.gemini/config/skills/` | 6 個跨工具共用 ＋ 8 個 GSAP 官方動畫 |
| Antigravity 外掛內附 Skills | 13 個 | `~/.gemini/config/plugins/*/skills/` | 涵蓋 `egm`、`gdocs`、`gdrive`、`gsheets`、`modern-web-guidance-plugin`、`usage-monitor` |
| OpenCode 獨有 Skills | 3 個 | `~/.config/opencode/skills/` | OpenCode 目錄共 9 個，扣除與全域共用 6 個後獨有 3 個 |
| Antigravity 系統內建 Built-in Skills | 16 個 | `~/.gemini/antigravity/builtin/skills/` | 13 個一般可用 ＋ 3 個特殊／內部觸發 |
| 無 Skill 之外掛 | 1 個 | `~/.gemini/config/plugins/chrome-devtools-plugin/` | 僅提供 MCP／瀏覽器除錯工具，無 `SKILL.md` |

---

## 一、規則（Rules）清冊

### 1.1 全域合成規則（1 份核心，同步部署至 4 處）

- **合成來源**：`global_rules.md` ＋ `machine_rules/personal.md` ＋ `machine_rules/controlled.md` ＋ 末行 `THIS MACHINE: controlled`
- **規格與狀態**：`113` 行、`19,914` bytes（低於 Antigravity 200 行與 24,000 bytes 單檔上限），最後部署時間 `2026-11-26`

| 工具 | 安裝路徑 | 管制機狀態 | 補充說明 |
|---|---|---|---|
| **Antigravity** | `~/.gemini/GEMINI.md` | **使用中** | 每次對話自動載入；另會讀取當前工作區 `AGENTS.md` |
| **OpenCode** | `~/.config/opencode/AGENTS.md` | **使用中** | 搭配 `~/.config/opencode/opencode.jsonc` 設定檔（含供應商設定，金鑰不列於此處） |
| **Claude Code** | `~/.claude/CLAUDE.md` | 同步保留（未裝 CLI） | 由 `install.bat` 一併寫入，管制機實際不跑 Claude Code |
| **Codex** | `~/.codex/AGENTS.md` | 同步保留（未裝 CLI） | 由 `install.bat` 一併寫入，管制機實際不跑 Codex |

#### 全域規則核心條目摘要

1. **語言規範**：對話、註解、文件、commit 與思考過程一律使用繁體中文（台灣用語）。
2. **動手前硬門檻與提問卡片**：新規劃、改 3 檔以上、跨檔連動、單檔大改、刪／覆寫資料、需求不明、有 2 種以上做法或調用 OpenCode／`SPEC.md` 定案／EGM 審查時，必須先跳選擇題圖卡確認（禁寫冒號引導結尾句）。
3. **管制機 Apex One 防毒與終端機限制**：
   - 禁於終端機用指令產生 `.bat`／`.cmd`／`.ps1`／`.vbs`；禁帶 `-ExecutionPolicy Bypass`；禁寫或跑呼叫 `Shell.Application` 的 `.vbs`。
   - 僅用 Windows PowerShell 5.1 相容語法（禁 `&&`、`||`、`?.`、`??` 等 PS7 語法）；含中文 `.ps1` 必存 UTF-8 with BOM。
   - Python 固定透過 `py -3.11 -m venv .venv` 與 `.venv/Scripts/python.exe` 執行。
4. **管制機網路分級實測**：
   - 全時段可連：PyPI、python.org、npm、`dl.google.com`、`script.google.com`、`www.googleapis.com`、`*.run.app`、`generativelanguage.googleapis.com`、`cloudaicompanion.googleapis.com`、`api.opencode.ai`。
   - 日間開放（`07:30~17:30`）：`oauth2.googleapis.com`、`github.com`、`api.github.com`、`gist.github.com`。
   - 全時段阻斷／逾時：`raw.githubusercontent.com`、`objects.githubusercontent.com`、`codeload.github.com`、`*.gvt1.com`、`openrouter.ai`、Codex／OpenAI 生圖。
5. **專案收納與介面規範**：商業軟體式資料夾收納（根目錄極簡化）；前端 UI 去 AI 套版味（暖米白底色、石墨深炭灰、暖灰細線、高資訊密度機能邊條）；Win Tkinter 啟用高 DPI 與動態尺寸計算。
6. **AI 生圖優先順序**：Antigravity 內建（`gemini-3.1-flash-image` 以上）第一 → `gemini-web-imagegen` 第二 → Codex `$imagegen` 第三（僅 Plus／Pro 付費帳號，管制機無法連）；禁用免費或帶浮水印網路服務。
7. **驗證、停損與安全**：每任務先寫驗收標準、自我迴圈驗證；同一問題修兩次仍敗即停損記錄於 `PROGRESS.md`；兩段式刪除（先報完整清單、同意後移回收筒）；防間接提示詞注入；敏感專案交由 Claude Code 以外之 Agent 處理。

### 1.2 專案工作區規則與 Hooks 狀態

- **專案工作區規則**：以本倉庫 `ai.agent_rules/AGENTS.md` 為例，規範本倉庫業務規則、不可更動項、200 行／24,000 bytes 上限與驗證指令。
- **Hooks 狀態備註**：管制機因 Apex One 防毒行為監控，**不安裝** `~/.gemini/config/hooks.json` 與 `ag_stop_card_guard.py`（該 Stop Hook 僅於開發機／通用機安裝）。

---

## 二、非內建 Skills 清冊（去重共 30 個）

### 2.1 Antigravity 使用者全域 Skills（14 個，`~/.gemini/config/skills/`）

#### A. 跨工具自建／派發技能（6 個）

| # | 名稱 | 用途與功能說明 | 觸發時機／呼叫方式 | 適用工具／存放位置 | 管制機備註 |
|---|---|---|---|---|---|
| 1 | `codex-imagegen-bridge` | 透過本地 Codex CLI 內建 `$imagegen` 生成點陣圖（Priority 3 備援，需 ChatGPT Plus／Pro 付費帳號） | 需要跨工具調用 Codex 生圖且前兩順位不可用時 | Antigravity、OpenCode、Claude Code（`~/.gemini/config/skills/codex-imagegen-bridge`） | 管制機無 Codex 且網路阻斷，僅為跨機同步保留 |
| 2 | `gemini-web-imagegen` | 使用個人 `gemini.google.com` 網頁版 Cookie（`gemini-webapi`＋CDP 自動提 Cookie）免 API Key 生成 2K 圖片或改圖 | 提及「用 Gemini 網頁版／Web／Cookie 額度生圖」，或內建生圖遇 429 備援 | Antigravity、OpenCode、Claude Code、Codex（`~/.gemini/config/skills/gemini-web-imagegen`） | 全域規則已升為第二優先；管制機可用於無內建生圖時 |
| 3 | `google-flow-bridge` | 調用本機 Google Flow 自動化工具消耗 Flow 點數／每日免費配額生成 Nano Banana 2K 圖片或 Veo MP4 影片 | 提及「用 Flow 生圖」「用 Flow 生片」「調用 Google Flow」 | Antigravity、OpenCode、Claude Code、Codex（`~/.gemini/config/skills/google-flow-bridge`） | 需先確認本機已持久化登入 Google Flow 工具 |
| 4 | `opencode-runner` | 調用 OpenCode CLI 作為唯讀子代理（強制 `--agent plan --auto` 與 `cmd /c ... < nul`），含 Worker Pool 上限 3 併發 | 提及「OpenCode 審查」「換模型挑錯」「獨立比對」，或高風險變更後跨引擎審查 | Antigravity、OpenCode、Claude Code、Codex（`~/.gemini/config/skills/opencode-runner`） | 管制機可直連 `api.opencode.ai` 官方免費模型端點 |
| 5 | `system-remnant-audit` | 對四大 AI Agent 舊版殘留、`.bak` 與 Windows 工作列 Jump Lists 執行嚴格唯讀健檢，報清單同意後才移回收筒 | 提及「檢查系統殘骸」「空間健檢」「Jump List 殘留」「audit remnants」 | Antigravity、OpenCode、Claude Code、Codex（`~/.gemini/config/skills/system-remnant-audit`） | 內含 `scripts/audit_remnants.py`，執行前需先獲同意再清理 |
| 6 | `threejs` | Three.js r170 現代 Web 3D 開發指引：ES Module／Import Map 單檔架構、GLTF／GLB 模型載入、光影與 `dispose` 防洩漏 | 提及「Three.js」「Web 3D」「WebGL 渲染」「網頁 3D 檢視器」「3D 數據視覺化」 | Antigravity、OpenCode、Claude Code、Codex（`~/.gemini/config/skills/threejs`） | 純開發指引技能，無網路相依問題 |

#### B. GSAP 官方動畫系列技能（8 個）

> 同步安裝於 `~/.gemini/config/skills/`（Antigravity）與 `~/.claude/skills/`（Claude Code）。

| # | 名稱 | 用途與功能說明 | 觸發時機／呼叫方式 | 適用工具／存放位置 | 管制機備註 |
|---|---|---|---|---|---|
| 7 | `gsap-core` | GSAP 核心 API：`gsap.to()`、`from()`、`fromTo()`、easing、stagger、`gsap.matchMedia()` 響應式與減少動態設定 | 詢問 JS 動畫庫、HTML 簡報／投影片動畫、基礎補間動畫 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-core`） | 純前端指引，免額外本機安裝 |
| 8 | `gsap-frameworks` | Vue、Nuxt、Svelte、SvelteKit 等非 React 框架的 GSAP 生命週期、選擇器作用域與卸載清理 | 於 Vue／Svelte 專案實作或詢問 GSAP 動畫清理機制 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-frameworks`） | 同上 |
| 9 | `gsap-performance` | GSAP 效能最佳化：優先使用 transform、避免版面重排、`will-change` 與批次處理 | 優化動畫 FPS、解決卡頓或詢問 60fps 動畫效能 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-performance`） | 同上 |
| 10 | `gsap-plugins` | GSAP 外掛註冊與用法：ScrollTo、ScrollSmoother、Flip、Draggable、Observer、SplitText、SVG 與物理外掛等 | 詢問 GSAP 外掛、HTML 簡報 Flip 轉場或 Observer 翻頁 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-plugins`） | 同上 |
| 11 | `gsap-react` | React／Next.js 專屬 GSAP：`useGSAP` hook、refs、`gsap.context()` 與元件卸載清理 | 於 React 或 Next.js 專案撰寫 GSAP 動畫 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-react`） | 同上 |
| 12 | `gsap-scrolltrigger` | ScrollTrigger 捲動觸發動畫：捲動連動、視差、pinning 固定區段與 scrub 控制 | 實作捲動動畫、視差或頁面區段固定效果 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-scrolltrigger`） | 同上 |
| 13 | `gsap-timeline` | GSAP 時間軸：`gsap.timeline()`、position 參數、巢狀時間軸與播放控制 | 編排動畫順序、關鍵影格或 HTML 簡報分步動畫 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-timeline`） | 同上 |
| 14 | `gsap-utils` | GSAP 工具函式：`clamp`、`mapRange`、`normalize`、`interpolate`、`random`、`snap`、`toArray`、`wrap`、`pipe` | 詢問或使用 `gsap.utils` 數值映射與工具函式 | Antigravity、Claude Code（`~/.gemini/config/skills/gsap-utils`） | 同上 |

---

### 2.2 Antigravity 外掛內附 Skills（13 個，`~/.gemini/config/plugins/*/skills/`）

#### A. `egm`（Elephant-Goldfish Model，v0.1.1，7 個 Skills）

> 全部預設 `disable-model-invocation: true`（須手動呼叫或依工作流觸發），並附帶 10 個獨立審查子代理定義。

| # | 名稱 | 用途與功能說明 | 觸發時機／呼叫方式 | 適用工具／存放位置 | 管制機備註 |
|---|---|---|---|---|---|
| 15 | `egm-bootstrap` | 掃描並為專案子目錄批次產生或補齊結構化 `README.md` 文件 | 補齊目錄 README／文件架構時手動觸發 | Antigravity（`~/.gemini/config/plugins/egm/skills/egm-bootstrap`） | 消耗較多子代理 Token，按需啟用 |
| 16 | `egm-brainstorm` | EGM 互動式腦力激盪：透過釐清提問與迭代收斂，將初步構想整理為結構化 RFC 摘要 | 「準備設計／腦力激盪」階段經圖卡確認後啟用 | Antigravity（`~/.gemini/config/plugins/egm/skills/egm-brainstorm`） | 同上 |
| 17 | `egm-draft` | 依據 `egm-brainstorm` 產出的概念簡報或筆記，逐節撰寫完整系統設計文件 | 需求與方案對齊後起草正式設計文件時 | Antigravity（`~/.gemini/config/plugins/egm/skills/egm-draft`） | 同上 |
| 18 | `egm-drift-report` | 對設計文件與程式碼／README 執行一致性漂移偵測，產出可執行修正報告 | 懷疑「文件脫節」或進行文件一致性稽核時 | Antigravity（`~/.gemini/config/plugins/egm/skills/egm-drift-report`） | 同上 |
| 19 | `egm-resolve` | 彙整金魚審查員產出的問題報告，透過互動選項閘門批次套用修正並解決設計衝突 | 審查完成後需逐項裁決並修復文件缺陷時 | Antigravity（`~/.gemini/config/plugins/egm/skills/egm-resolve`） | 同上 |
| 20 | `egm-review` | 協調 5 階段金魚審查協議（初階全覽、理解力、設計批判、中階全覽、實作就緒度） | 執行單輪完整設計文件多視角審查時 | Antigravity（`~/.gemini/config/plugins/egm/skills/egm-review`） | 同上 |
| 21 | `egm-review-loop` | 執行對抗式多代理自動審查迴圈，依標準範本稽核文件並自動套用核准修正 | 審查設計文件、README、規格書或實作計畫完整性時 | Antigravity（`~/.gemini/config/plugins/egm/skills/egm-review-loop`） | 同上 |

#### B. Google Workspace 外掛（3 個 Skills）

| # | 名稱 | 用途與功能說明 | 觸發時機／呼叫方式 | 適用工具／存放位置 | 管制機備註 |
|---|---|---|---|---|---|
| 22 | `gdocs` | 讀取、建立、編輯、格式化、留言與匯出 Google Docs（需已知文件 ID，可搭配 `gdrive` 搜尋） | 分享 `docs.google.com` 連結或要求處理 Google 文件時 | Antigravity（`~/.gemini/config/plugins/gdocs/skills/gdocs`） | 需完成 OAuth 登入（管制機於 `07:30~17:30` 可連 `oauth2.googleapis.com`） |
| 23 | `gdrive` | 搜尋、瀏覽、下載、上傳、更新、搬移、權限管理與匯出 Google Drive 檔案與資料夾 | 分享 `drive.google.com` 連結或管理雲端硬碟檔案時 | Antigravity（`~/.gemini/config/plugins/gdrive/skills/gdrive`） | 同上 |
| 24 | `gsheets` | 讀寫、格式化、排序、合併、圖表、樞紐分析表與匯入 CSV 管理 Google Sheets 試算表 | 分享 `sheets.google.com` 連結或處理線上試算表時 | Antigravity（`~/.gemini/config/plugins/gsheets/skills/gsheets`） | 同上 |

#### C. 現代網頁與用量監控外掛（3 個 Skills ＋ 1 個無 Skill 外掛）

| # | 名稱 | 用途與功能說明 | 觸發時機／呼叫方式 | 適用工具／存放位置 | 管制機備註 |
|---|---|---|---|---|---|
| 25 | `chrome-extensions` | 使用 Manifest V3 最佳實務建置、除錯與上架 Chrome 擴充功能（popup、side panel、service worker 等） | 提及 Chrome／瀏覽器擴充功能、`manifest.json` 或上架審查時 | Antigravity（`~/.gemini/config/plugins/modern-web-guidance-plugin/skills/chrome-extensions`） | 純官方知識規範，免外網呼叫 |
| 26 | `modern-web-guidance` | 現代 HTML／CSS／瀏覽器 JS 最佳實務指南（dialog、popover、view transitions、CWV、安全性與無障礙等） | 開發前端 HTML／CSS／DOM 互動元件前強制優先載入 | Antigravity（`~/.gemini/config/plugins/modern-web-guidance-plugin/skills/modern-web-guidance`） | 已安裝啟用，建議前端任務優先查詢 |
| 27 | `usage-monitor` | 查詢 Antigravity 模型配額餘量、對話 Token 用量、估算費用、TPS 與 TTFT，並可開啟側邊監控面板 | 詢問剩餘額度、重置時間、Token 消耗或要求開啟監控面板時 | Antigravity（`~/.gemini/config/plugins/usage-monitor/skills/usage-monitor`） | 搭配本機 MCP 工具 `get_quota_status` 等運作 |

> **無 Skill 外掛補充**：本機另已安裝 `chrome-devtools-plugin`（v0.21.0，`~/.gemini/config/plugins/chrome-devtools-plugin/`），僅提供 Chrome DevTools／Puppeteer 瀏覽器自動化工具，未內附 `SKILL.md`。

---

### 2.3 OpenCode 獨有 Skills（3 個，`~/.config/opencode/skills/`）

> OpenCode 技能目錄共計 **9 個**；其中 6 個與 `2.1-A` 完全相同（`codex-imagegen-bridge`、`gemini-web-imagegen`、`google-flow-bridge`、`opencode-runner`、`system-remnant-audit`、`threejs`），以下僅列 OpenCode 獨有的 **3 個**：

| # | 名稱 | 用途與功能說明 | 觸發時機／呼叫方式 | 適用工具／存放位置 | 管制機備註 |
|---|---|---|---|---|---|
| 28 | `draw-free` | 透過 Windows 內建 PowerShell 呼叫 Pollinations.ai 免費 API 生成圖片，免金鑰、免 Python、免登入 | 要求免費生圖且無 API Key 之特定教學或測試情境 | OpenCode（`~/.config/opencode/skills/draw-free`） | **留意**：全域規則第 9 節於一般專案預設禁用 Pollinations 等免費生圖服務 |
| 29 | `html-slide-builder` | 將文字、大綱或 PDF 教材轉為 Reveal.js HTML 互動簡報（含底圖、PIL 去背圖示、滑桿對比與可選 GitHub Pages 部署；Firebase 預設關閉） | 要求製作 HTML 簡報、Reveal.js 投影片或將教材轉成互動簡報時 | OpenCode（`~/.config/opencode/skills/html-slide-builder`） | 自帶離線核心與腳本，Firebase 僅在明確要求互動投票時開啟 |
| 30 | `image-vision-sidecar` | 讓純文字模型（如 DeepSeek、GLM）透過 Groq 免費 Vision API 將 PNG／JPG／PDF／PPTX／DOCX 轉為繁中 Markdown 描述 | 使用不支援視覺的純文字模型且需要讀圖／OCR 時 | OpenCode（`~/.config/opencode/skills/image-vision-sidecar`） | 具視覺能力之主模型（如 Gemini、Claude）不可載入此技能 |

---

## 三、附錄：Antigravity 系統內建 Built-in Skills（16 個）

> 存放路徑：`~/.gemini/antigravity/builtin/skills/`（隨 Antigravity 程式本體附帶，與使用者手動安裝無關）。

### 3.1 一般可自動／依情境載入（13 個）

| # | 名稱（目錄名） | 觸發屬性 | 功能說明 |
|---|---|---|---|
| 1 | `agy-customizations` | 自動／問答觸發 | Antigravity 客製化系統總覽（Skills、Rules、Plugins、Hooks、MCP 載入優先序與撰寫指南） |
| 2 | `antigravity-guide`（`antigravity_guide`） | 自動／問答觸發 | Google Antigravity（IDE、`agy` CLI、Python SDK、斜線指令與快捷鍵）使用與設定指南 |
| 3 | `automation` | 自動／`/automation` | 互動式設計與建立背景排程自動化任務 |
| 4 | `conversations` | 自動（`disable-slash-command: true`） | 透過本機 HTTP+JSON 程式化建立、查詢、重新命名、封存、釘選或刪除對話 |
| 5 | `generative_ui` | 自動觸發 | 於對話內或獨立 Artifact 渲染互動式 HTML 視覺化小工具、圖表與教學演示 |
| 6 | `mcp-app-development` | 自動觸發 | 開發、打包與除錯可於對話／側欄渲染互動 UI 的 MCP App |
| 7 | `migrate-agent-settings` | 自動觸發 | 將 Claude Code、Codex、Cursor、Gemini CLI 的設定／技能／MCP 遷移整合為 Antigravity 外掛 |
| 8 | `migrate-workflows` | 自動觸發 | 掃描舊版 workflows 並自動遷移為現代 `SKILL.md` 格式、封存舊檔 |
| 9 | `plugin` | 自動／`/plugin` | 管理、啟用、停用、建立與打包 Antigravity 外掛（Plugins） |
| 10 | `run-workflow` | 自動觸發 | 撰寫並以 `run_workflow` 工具執行 Python 多代理平行／管線編排腳本 |
| 11 | `swarm_monitor` | Worker 專用（`disable-slash-command: true`） | 僅供 Swarm 監控代理定時檢查任務是否停滯，協調者與一般代理不可載入 |
| 12 | `swarm_pane` | Coordinator 專用（`disable-slash-command: true`） | 僅供 `/swarm` 協調者更新 Swarm UI 總覽畫面與截圖時間軸 |
| 13 | `ui-plugin-navigation` | 自動（`disable-slash-command: true`） | 偵測相關 UI 外掛面板並於對話中提供一鍵開啟快捷膠囊 |

### 3.2 特殊／內部觸發（3 個）

| # | 名稱（目錄名） | 觸發屬性 | 功能說明 |
|---|---|---|---|
| 14 | `swarm`（`native_swarm`） | `disable-model-invocation: true`（須 `/swarm` 明確呼叫） | 啟動多代理 Swarm 叢集於共享訊息板平行協作（高配額消耗） |
| 15 | `permissioned-github` | 權限受限備援指引 | 於代理環境執行 GitHub 指令受權限阻擋時，引導向使用者請求授權的規範 |
| 16 | `swarm_narrator` | `disable-slash-command: true`（內部角色專用） | 僅供 Swarm 敘事者代理監看訊息板並即時更新使用者總覽資料（`view.json`） |

---

## 四、跨工具部署矩陣與管制機備註

### 4.1 四大 Agent 規則與技能配置對照

| 工具 | 管制機可用性 | 全域規則檔 | 使用者／外部 Skills | 系統內建 Skills | 外掛數（含無 Skill 外掛） |
|---|---|---|---|---|---|
| **Antigravity** | **主力可用** | `~/.gemini/GEMINI.md`（113 行） | `14`（使用者全域）＋ `13`（外掛） | `16` | `7` 個（其中 6 個附 Skill、`chrome-devtools-plugin` 無 Skill） |
| **OpenCode** | **可用**（免費官方端點） | `~/.config/opencode/AGENTS.md` | `9`（`6` 共用 ＋ `3` 獨有） | — | — |
| **Claude Code** | 未安裝（僅同步檔案） | `~/.claude/CLAUDE.md` | `14`（與 Antigravity 使用者全域同步） | — | — |
| **Codex** | 未安裝（僅同步檔案） | `~/.codex/AGENTS.md` | `5`（`gemini-web-imagegen`、`google-flow-bridge`、`opencode-runner`、`system-remnant-audit`、`threejs`） | — | — |

### 4.2 管制機現況觀察備註（僅記錄，未更動原檔）

1. **生圖技能文字落差**：`gemini-web-imagegen` 目前 `SKILL.md` 描述仍寫「第三優先備援」，但 `global_rules.md`（`2026-11-24` 定案）已調整為「第二優先」，因管制機無 Codex 實際影響極低，日後由 `ai.agent_skills` 統一修正即可。
2. **相鄰技能母本庫未全域展開項目**：隔壁倉庫 `ai.agent_skills/project/` 另有 8 個專案備用技能（`cli-creator`、`document-skills`、`frontend-suite`、`gemini-web-imagegen`、`gh-fix-ci`、`google-flow-bridge`、`notebook-suite`、`threejs`）與 `.agents/skills/skill-creator`，僅於專案需要時引入，不佔全域上下文。
3. **本機 Hooks 防毒豁免**：管制機故意不安裝 `~/.gemini/config/hooks.json`，避免 Apex One 攔截背景腳本告警。
