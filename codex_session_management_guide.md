# Codex Session、Context、Memory 管理與省用量新手指南

整理日期：2026-12-01 ｜ 依據：OpenAI Codex 官方文件、OpenAI Cookbook（見文末）  
適用對象：Codex CLI、VS Code Codex 擴充套件及 Codex 桌面介面使用者。

> **四句話原則**
>
> - 同一個任務尚未完成，使用 `/resume` 接續。
> - 完全不同的任務，使用 `/new` 或 `/clear`。
> - 同一個任務對話太長，使用 `/compact`；想嘗試另一條解決路線，使用 `/fork`。
> - 重要專案規則寫入 `AGENTS.md`，工作進度寫入 `handoff.md`，不要只依賴 AI 的對話記憶。

Codex 與 Claude Code 的管理概念相近，但不能直接套用 Claude Code 的快取保存期限、用量計算方式與所有指令。尤其需要區分「對話歷史」、「工作上下文」、「跨對話記憶」以及「Prompt Cache」。

---

## 1. 指令怎麼選：新手速查表

以下以 Codex CLI 為主；VS Code 與桌面介面的指令支援情形可能因版本而異。

| 你的狀況 | 使用指令或方法 | 重點 |
|---|---|---|
| 開始完全不相關的新任務 | `/new` 或 `/clear` | 建立新對話，避免舊任務干擾 |
| 回到之前的任務 | `/resume` | 選擇並接續既有對話 |
| 離開終端機後接續上次工作 | `codex resume --last` | 恢復目前目錄最近的對話 |
| 對話太長，但仍在做同一件事 | `/compact` | 壓縮上下文，保留重要資訊 |
| 想嘗試另一種解決方案 | `/fork` | 複製對話歷史，建立獨立對話 |
| 為對話命名，方便日後尋找 | `/rename 名稱` | 不改變原本對話內容 |
| 想知道剩餘上下文與用量 | `/status` | 查看 session、context、rate limits 等資訊 |
| 管理跨對話記憶 | `/memories` | 設定記憶使用及生成方式 |
| 複雜任務先規劃再動手 | `/plan` | 先釐清需求與實作計畫 |
| 檢查目前程式碼修改 | `/review` | 審查修改內容及潛在問題 |
| 初始化專案指引 | `/init` | 協助建立 `AGENTS.md` |
| 結束 Codex | `/exit` 或 `/quit` | 離開 CLI，日後可恢復已保存的 session |

官方文件：[Codex CLI commands][1]、[CLI reference][2]。

### 1.1 Claude Code 與 Codex 指令對照

| 功能 | Claude Code | Codex |
|---|---|---|
| 建立新對話 | `/clear` | `/new`、`/clear` |
| 繼續舊對話 | `/resume` | `/resume`、`codex resume` |
| 壓縮上下文 | `/compact` | `/compact` |
| 返回先前對話狀態 | `/rewind` | 不應直接視為有完全等價的指令 |
| 分支探索 | 依版本支援 | `/fork`、`codex fork` |
| 查看用量 | `/usage` | `/status`、帳戶用量介面 |
| 查看上下文 | `/context` | `/status` |
| 專案長期指引 | `CLAUDE.md` | `AGENTS.md` |
| 跨對話記憶 | Memory | Memories、`/memories` |
| 手動工作交接 | `handoff.md` | `handoff.md` |

**特別注意：** `/fork` 是複製對話，不等於復原程式碼。若需要隔離不同實作方案，應搭配 Git branch 或 Git worktree。

---

## 2. 先搞懂 Session、Context、Memory、Cache 的差異

這四個名詞是管理 Codex 最重要的基礎觀念。

```text
Session（對話歷史）
  │ /new、/resume、/fork、/rename
  ▼
Context（目前的工作上下文）◀── AGENTS.md、專案檔案、工具結果
  │ /compact、/status      ◀── 相關 Memory、先前工作的壓縮摘要
  ▼
Codex 模型：分析、推理、修改、測試
  ├── Memory：萃取有用經驗，供未來對話使用
  └── Prompt Cache：重用共同提示前綴，減少重複處理
```

| 名詞 | 白話比喻 | 開啟新 Session 後 |
|---|---|---|
| Session | 一本工作日誌 | 建立另一本日誌，舊日誌通常仍保留 |
| Context | 目前桌面上攤開的資料 | 重新建立工作上下文 |
| Memory | 過去累積的工作經驗 | 啟用時可能引用相關記憶 |
| Prompt Cache | 已經處理過資料的暫存 | 共同前綴仍可能命中快取 |
| `AGENTS.md` | 專案工作守則 | 依專案位置讀取 |
| `handoff.md` | 工作交接紀錄 | 需要指示 Codex 讀取 |
| Git | 正式的程式碼版本紀錄 | 不受對話切換影響 |

**最重要的觀念：對話保存不代表所有歷史內容都在目前的上下文中；快取過期也不代表對話或記憶消失。**

---

## 3. Session 管理：何時建立、接續、分支及結束對話

### 3.1 同一個專案，不代表只能使用一個 Session

OpenAI 官方最佳實踐建議，以具有一致目標的工作成果作為對話的劃分單位，而不是整個專案永遠使用同一個對話。參見[Codex Best Practices][3]。

假設正在開發一套訂單管理系統：

```text
訂單管理系統專案
（共用 AGENTS.md、專案文件及程式碼）
├── Session A：資料庫架構設計
├── Session B：訂單 API 開發
├── Session C：折扣計算錯誤修正
├── Session D：測試與驗收
└── Session E：部署與環境設定
```

每個 Session 專注於特定目標，但共用同一個專案的正式知識。這樣做可以減少不相關的歷史內容、降低上下文污染，也方便日後尋找與接續特定任務。

### 3.2 什麼時候該開新 Session？

| 狀況 | 建議 |
|---|---|
| 剛完成資料庫設計，接著要修改 UI | 建立新 Session |
| 正在修正 API 錯誤，需要繼續測試 | 保留原 Session |
| 已完成程式開發，接著進行獨立程式碼審查 | 建立新 Session，避免受原本實作思路影響 |
| 同一個錯誤需要嘗試不同技術方案 | `/fork`，必要時搭配 worktree |
| 前面經過大量錯誤嘗試，對話開始混亂 | 整理有效結論後建立新 Session |
| 只是臨時想詢問相關的小問題 | 支援時使用 `/side` |

建立新對話：

```text
/new
```

建立新對話並清除終端機畫面：

```text
/clear
```

兩者皆會開啟新的對話，主要差別在於是否先清除目前的終端機畫面。

### 3.3 如何命名與接續工作

在 Codex 對話內輸入：

```text
/rename order-api-discount-bug
```

日後可透過 `/resume` 選擇要恢復的 Session。

如果已經關閉 Codex，則在終端機執行：

```bash
# 選擇過去的 Session
codex resume

# 接續目前工作目錄最近一次對話
codex resume --last

# 搜尋其他工作目錄的對話
codex resume --all

# 接續指定名稱的 Session
codex resume "order-api-discount-bug"
```

建議命名方式：`專案-任務-目的`。例如：

```text
order-api-discount-fix
order-api-unit-test
order-api-security-review
order-api-deployment
```

不要所有 Session 都取名為「程式開發」或「修改程式」，否則日後難以辨識。

### 3.4 走錯路怎麼辦？

Codex 可使用 `/fork` 建立另一個探索方向，但它不是 Claude Code `/rewind` 的直接替代品。

```text
原始 Session：共同研究與分析
        │
        ├── 原始 Session：方案 A，修正既有架構
        │
        └── /fork → 新 Session：方案 B，重新設計架構
```

Fork 複製對話歷史；若要讓兩種程式碼實作互不影響，應另外隔離工作目錄。

如果已經修改了程式碼，建議先檢查：

```bash
git status
git diff
git log --oneline -5
```

確認哪些修改屬於 Codex、哪些是自己的修改，再決定如何復原。

| 想處理的問題 | 使用方法 |
|---|---|
| 保留原本的對話，另試新方法 | `/fork` |
| 不想讓錯誤分析繼續干擾 | `/new`，只帶入有效結論 |
| 想隔離不同實作方案 | Git branch、Git worktree |
| 想復原程式碼 | 檢查 Git diff 後，選擇適當的 Git 復原方式 |

不要為了清除 AI 的錯誤修改，就直接使用 `git reset --hard`，以免一併刪除自己尚未提交的工作成果。

### 3.5 對話完成後：封存還是刪除？

新版 CLI 若支援下列操作，可按需使用：

| 指令 | 用途 |
|---|---|
| `/exit` | 結束目前 CLI 操作 |
| `/archive` | 封存對話，保留歷史紀錄 |
| `/delete` | 永久刪除對話紀錄；注意相關衍生對話可能受到影響 |

支援時亦可在終端機操作：

```bash
codex archive "order-api-discount-bug"
codex unarchive "order-api-discount-bug"
```

**一般任務完成後建議封存，而不是刪除。** 刪除 Session 也不等於刪除已寫入專案的檔案或清除所有衍生記憶。執行刪除前應確認本機版本的實際行為。參見[CLI 指令][1]及[CLI reference][2]。

---

## 4. Context 管理：如何避免上下文越來越肥

### 4.1 Context 為什麼會一直增加？

Codex 執行程式開發時，除了你輸入的提示詞，也可能累積讀取的程式碼、測試結果、錯誤訊息、工具輸出、專案規則及歷次修改討論。

| 工作階段 | 上下文使用量（示意） |
|---|---:|
| 剛開始任務 | 15% |
| 讀取相關程式碼 | 35% |
| 實作與測試 | 60% |
| 反覆除錯與修正 | 88% |
| 執行 `/compact` 後 | 29% |

> 以上百分比僅為概念示意，並非 Codex 實測數據或固定壓縮比例。

Context 越長，不一定代表 AI 越了解任務。若其中包含大量已過時的資訊或失敗嘗試，反而可能影響判斷品質。

### 4.2 使用 `/status` 查看狀態

```text
/status
```

可檢查目前模型、Session、工作目錄、權限、token 使用情形及可取得的額度資訊。

新版 CLI 若支援，還可以使用 `/statusline` 自訂終端機底部狀態列。

| 項目 | 用途 |
|---|---|
| Model + Reasoning | 確認目前模型及推理強度 |
| Context stats | 監控上下文使用量 |
| Rate limits | 確認剩餘使用額度 |
| Git branch | 避免在錯誤分支修改程式 |
| Token counters | 觀察 token 使用情形 |
| Session ID | 方便接續及追蹤 |
| Current directory | 確認目前專案位置 |

狀態列排版示意：

```text
Codex | Reasoning: Medium
feature/order-api | Context 68% left
Session ID: example-session | Rate limits: 75% left
```

實際顯示項目依版本、登入方式與模型而異。參見[CLI 指令][1]。

### 4.3 什麼時候使用 `/compact`？

```text
/compact
```

Codex 會將先前工作內容整理成較精簡的上下文，降低後續對話的 context 負擔。Codex 本身也具備自動壓縮機制。

| 狀況 | 是否適合壓縮 |
|---|---|
| 任務相同，但已進行大量討論 | 適合 |
| 已完成一個階段，準備進入下一階段 | 適合 |
| 累積大量測試紀錄及工具輸出 | 適合 |
| 即將開始完全不相關的新任務 | 不適合，直接 `/new` |
| 重要結論還沒有保存 | 先保存，再壓縮 |
| 對話很短且運作正常 | 不需要 |

### 4.4 壓縮前建議使用的提示詞

```text
接下來準備壓縮目前的上下文。

請先整理並保存以下內容至 handoff.md：

1. 目前任務目標與驗收標準。
2. 已確認的重要事實。
3. 已完成的程式修改。
4. 重要技術決策及原因。
5. 已執行的測試與實際結果。
6. 已排除的錯誤原因及失敗方法。
7. 尚未完成的事項。
8. 下一步應執行的工作。

不要保存重複討論、完整工具輸出及無關資訊。
請區分已驗證事實、尚未驗證事項與推測。
```

確認檔案內容後，再執行 `/compact`。這比完全依賴自動摘要更容易保留重要技術決策。

### 4.5 Context 使用量管理建議

以下是建議性的操作門檻，並非 OpenAI 官方規定。

| Context 已使用比例 | 建議做法 |
|---|---|
| 0%～50% | 正常使用 |
| 50%～75% | 注意是否累積過多無關內容 |
| 75%～90% | 視任務進度考慮保存成果及壓縮 |
| 90% 以上 | 優先保存重要狀態，評估壓縮或開啟新 Session |

不必每次達到某個百分比就強制壓縮。真正應該關注的是任務是否仍然聚焦，以及 Codex 是否開始忽略先前要求、反覆詢問或重複執行已完成的工作。

---

## 5. Memory 管理：如何讓 Codex 跨 Session 記得重要資訊

Codex 的長期知識管理，建議採用三個層次。

| 層次 | 文件或功能 | 管理方式 |
|---|---|---|
| 第一層：長期工作規則 | `AGENTS.md` | 人工管理、可納入 Git 版控 |
| 第二層：任務最新狀態 | `handoff.md` | 由 AI 整理、人員確認 |
| 第三層：累積工作經驗 | Codex Memories | 系統自動生成，不保證完整或即時 |

### 5.1 `AGENTS.md`：專案的長期工作守則

`AGENTS.md` 是 Codex 用來取得持久性專案指引的重要文件，角色類似 Claude Code 的 `CLAUDE.md`。

可先執行 `/init` 產生初始文件，再依實際需求調整。

Codex 支援全域及專案層級的指引，例如：

```text
~/.codex/
└── AGENTS.md           # 全域工作規則

my-project/
├── AGENTS.md           # 專案工作規則
├── README.md
├── backend/
│   ├── AGENTS.md       # 後端專屬規則
│   └── src/
└── frontend/
    ├── AGENTS.md       # 前端專屬規則
    └── src/
```

Codex 依工作位置建立適用的指引鏈，較深入目錄的指引會後載入。修改指引後，建議重新啟動對話或明確要求重新讀取，避免繼續使用舊規則。

官方設定 `project_doc_max_bytes` 預設限制為 32 KiB，因此不宜將所有專案知識都塞進 `AGENTS.md`。參見[AGENTS.md 官方指南][4]。

### 5.2 `AGENTS.md` 範本

以下可直接複製使用。

```markdown
# AGENTS.md

## 1. 專案目標

本專案的用途、服務對象與主要功能。

## 2. 技術環境

- Python 3.12
- pytest
- Git
- Docker（如適用）

## 3. 開發原則

- 修改前先閱讀相關程式碼與文件。
- 優先採用最小必要修改。
- 不修改與本次任務無關的功能。
- 不覆蓋使用者尚未提交的修改。
- 不任意新增第三方套件。

## 4. 驗證要求

- 先確認需求與預期行為。
- 修正錯誤時應建立可重現的測試。
- 修改後執行相關測試。
- 不得將未執行的測試宣稱為通過。
- 區分已驗證結果、推測及未驗證事項。

## 5. 文件管理

- README.md：專案使用與環境說明。
- docs/：正式需求及技術文件。
- handoff.md：目前任務的工作交接。
- 重要架構決策應寫入正式文件。

## 6. 任務完成條件

- 已完成指定需求。
- 已檢查程式碼差異。
- 已完成必要測試。
- 已說明未解決問題與風險。

## 7. 工作交接

長時間工作或階段性任務結束前，
如仍有未完成事項，依使用者指示更新 handoff.md。
```

這份文件的目的，是讓 Codex 即使進入新的 Session，也能依循相同的開發及驗證標準。

### 5.3 啟用 Codex 原生 Memories

原指南所述的 Codex 本機記憶功能預設為關閉，且可能受企業工作空間管理設定限制。啟用前請確認版本與工作空間政策。

CLI 使用者可編輯：

```text
~/.codex/config.toml
```

Windows 通常位於：

```text
%USERPROFILE%\.codex\config.toml
```

設定範例（適用於支援這些設定鍵的版本）：

```toml
[features]
memories = true

[memories]
generate_memories = true
use_memories = true
```

若原本已有相同的 TOML 區段，應合併設定，不要重複建立區段。

| 設定 | 用途 |
|---|---|
| `features.memories` | 啟用原生記憶功能 |
| `generate_memories` | 允許新對話成為記憶生成來源 |
| `use_memories` | 允許未來對話使用既有記憶 |

啟用後可以在支援的 CLI 對話中執行：

```text
/memories
```

管理目前對話是否使用既有記憶，以及是否允許這次對話成為未來記憶的來源。

本機記憶資料可能位於 `~/.codex/memories/`，或新版記憶儲存目錄 `~/.codex/memories_v2/`。實際位置依版本及 `CODEX_HOME` 設定而異，不應將內部儲存路徑視為固定介面。

### 5.4 原生 Memory 有哪些限制？

| 項目 | 說明 |
|---|---|
| 即時性 | 結束對話後不一定立即生成記憶 |
| 完整性 | 並非每個對話及所有細節都會保存 |
| 正確性 | 過往經驗可能已不符合目前程式碼 |
| 可攜性 | 本機記憶不應假設會自動跨電腦、帳號或工作環境同步 |
| 用量 | 背景記憶生成可能使用額度，接近限制時可能略過 |
| 安全性 | 不應保存密碼、API key、機敏資料及其他不必要的秘密 |

Codex 本機 Memories 與一般 ChatGPT 網頁版的 Memory 是不同的儲存與管理機制。IDE 擴充套件則使用所連接 Codex 主機的本機記憶。參見[Codex Memories][5]及[Configuration Reference][6]。

**原生 Memory 是輔助工具，不應取代正式專案文件。**

### 5.5 哪些資訊應該放在哪裡？

| 資訊 | 建議存放位置 |
|---|---|
| 程式碼撰寫規範 | `AGENTS.md` |
| 測試及驗收標準 | `AGENTS.md`、正式驗證文件 |
| 專案安裝與操作方法 | `README.md` |
| 正式需求 | `docs/specification.md` |
| 架構決策與原因 | `docs/decisions/` |
| 本次任務做到哪裡 | `handoff.md` |
| 接下來要完成的工作 | `handoff.md`、Issue |
| 曾經嘗試失敗的方法 | `handoff.md` 或除錯紀錄 |
| 長期使用偏好及過往經驗 | Codex Memories |
| API key、密碼 | 核准的秘密管理機制 |
| 程式碼修改歷程 | Git |

---

## 6. Prompt Cache 與省用量管理

### 6.1 什麼是 Prompt Cache？

假設第一輪 Codex 需要處理大量專案資訊，第二輪又使用了相同的提示前綴，OpenAI 的快取機制可以重用部分已處理的內容。

```text
第一輪：初次處理
[系統規則] [專案資料] [任務 A]

第二輪：共同前綴可能命中快取
[系統規則] [專案資料] [任務 A] [新問題]
 └────────── 可能重用快取 ──────────┘  新處理
```

是否實際命中快取，取決於模型、請求內容及服務端機制。OpenAI 官方工程文章說明，Codex 在設計上會盡可能維持系統指引及工具定義等提示前綴的穩定性，以提高快取重用效率。參見 [Prompt Caching 201][8]。

### 6.2 哪些動作可能影響快取？

| 操作 | 可能影響 |
|---|---|
| 同一 Session 持續討論相關任務 | 有利於重用共同前綴 |
| 中途切換模型 | 可能降低快取重用 |
| 改變大量系統指引 | 可能改變提示前綴 |
| `/compact` | 可能因歷史摘要化而改變前綴 |
| `/new`、`/clear` | 捨棄舊任務上下文，但共同的穩定前綴仍可能重用 |
| 修改工具配置 | 可能影響快取 |
| 長時間沒有使用 | 快取可能過期 |
| 調整 reasoning effort | 依模型及實際請求方式而異 |

不是所有 Context 變動都會導致快取完全失效，也不能假設相同 Session 就必定命中快取。

### 6.3 Codex 快取可以保存多久？

這是與 Claude Code 指南不同的地方。

OpenAI API 官方文件的快取保存方式會隨模型世代與設定而異，例如舊版記憶體快取、延長保留快取，以及新版模型的 TTL 設定。

但是，**不能將 API 文件中的快取保存時間直接視為 ChatGPT 訂閱版 Codex CLI 的固定快取期限。**

原指南查閱的官方資料並未提供一個適用所有 Codex 使用方式的統一保存期限，也不能直接套用 Claude Code 的「訂閱一小時、API 五分鐘」規則。參見 [Prompt Caching][7]。

因此，不建議單純為了維持快取而定時發送無意義訊息。

### 6.4 Context 額度與方案用量是不同的

| 項目 | 意義 |
|---|---|
| Context Window | 模型目前可處理的上下文容量 |
| Rate Limit | 特定期間內可使用的額度 |
| Usage Credits | 依方案規則額外使用的點數 |
| Cached Input | 命中快取的輸入 token |
| Uncached Input | 需要重新處理的輸入 token |
| Output Tokens | 模型生成內容所使用的 token |

例如，執行 `/compact` 可以釋放 Context 空間，但不會把已經消耗的方案額度歸還給你。

### 6.5 訂閱方案與 API key 的差異

| 項目 | ChatGPT 帳號登入 | API key 登入 |
|---|---|---|
| 用量管理 | 依方案及工作空間規則 | 依 API 模型費率及帳戶限制 |
| 查詢方式 | `/status`、帳戶 Usage 頁面 | API Usage Dashboard 等 |
| 快取計費 | 依方案適用規則 | 依模型 cached-input 費率 |
| 重要考量 | 是否接近方案額度 | 實際 token 成本及帳戶預算 |

原指南提及 2026 年 12 月起部分方案的 ChatGPT 與 Codex 共用用量機制調整；實際適用時間及額度仍應以官方公告及帳戶顯示為準。

官方查詢入口：

- [ChatGPT 與 Codex 用量限制說明](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)
- [OpenAI API Usage Dashboard](https://platform.openai.com/usage)
- [OpenAI API Pricing](https://openai.com/api/pricing/)

---

## 7. 離開很久、隔天接續：handoff.md

### 7.1 離開多久，應該怎麼做？

Codex 不需要因為離開一段時間，就強制清除原 Session。應優先考慮任務完成程度、對話長度，以及重要資料是否已經保存。

| 狀況 | 建議做法 |
|---|---|
| 暫時離開幾分鐘 | 直接保留 Session |
| 午休後回來 | 視原對話長度直接接續 |
| 隔天繼續尚未完成的任務 | 離開前保存交接，回來使用 `/resume` |
| 隔天繼續，但原對話已經非常長 | 建立新 Session，讀取 `handoff.md` |
| 離開數天，期間其他人可能修改程式碼 | 先讀取交接文件並檢查 Git 狀態 |
| 換電腦、帳號或 AI 工具 | 使用正式專案文件及 `handoff.md` 接續 |
| 任務已全部完成 | 保存正式成果，封存或結束 Session |

### 7.2 離開前：工作交接提示詞

```text
我要暫停目前的工作，之後再接續。

請將目前工作狀態整理至專案根目錄的 handoff.md，
讓一個完全沒有看過本次對話的新 AI Session，
也能正確接續工作。

請包含：

1. 任務目標及完成標準。
2. 目前工作狀態。
3. 已完成事項。
4. 尚未完成事項。
5. 下一步具體工作。
6. 已修改的檔案及用途。
7. 重要技術決策與原因。
8. 失敗過的方法及失敗原因。
9. 已執行的測試及實際結果。
10. 未驗證事項及假設。
11. Git branch、HEAD commit、未提交修改。
12. 注意事項及不可修改的範圍。

要求：

- 只記錄與後續工作有關的資訊。
- 區分已驗證事實、推測及尚未驗證事項。
- 不保存完整日誌或重複的對話內容。
- 不記錄 API key、密碼及機敏資料。
- 內容盡量控制在一至兩頁。
- 下一步必須具體到可立即執行。

除 handoff.md 外，不要修改其他專案檔案。
完成後提供交接摘要供我確認。
```

### 7.3 `handoff.md` 通用範本

```markdown
# Handoff：專案或任務名稱

> 更新日期：YYYY-MM-DD HH:MM
> Session 名稱：
> 工作狀態：進行中／待驗證／待確認／已完成

## 1. 任務目標

說明本次任務及完成標準。

## 2. 目前狀態

用一至三句話說明工作做到哪裡。

## 3. Git 狀態

- Branch：
- HEAD commit：
- 未提交修改：
- 工作目錄：

## 4. 已完成事項

- [x] 已完成事項 A
- [x] 已完成事項 B

## 5. 下一步

1. 第一個可立即執行的工作。
2. 完成後應執行的工作。

## 6. 待辦事項

- [ ] 待辦事項 A
- [ ] 待辦事項 B

## 7. 已修改檔案

| 檔案路徑 | 修改內容 | 狀態 |
|---|---|---|
| src/example.py | 修正邏輯 | 待測試 |

## 8. 技術決策

- 決策：
- 原因：
- 影響範圍：

## 9. 已排除的方法

| 嘗試方法 | 失敗原因 |
|---|---|
| 方法 A | 實際錯誤或驗證結果 |

## 10. 驗證結果

| 驗證指令 | 預期結果 | 實際結果 |
|---|---|---|
| pytest -q | 全部通過 | 尚未執行 |

## 11. 未驗證事項與假設

- 尚未驗證：
- 假設：
- 潛在風險：

## 12. 注意事項

- 不可修改的檔案：
- 特殊環境設定：
- 需要使用者決策的事項：
```

### 7.4 回來後：接續原 Session

如果原對話仍然清楚，可直接接續。

```bash
codex resume --last
```

接著輸入：

```text
請先閱讀 handoff.md，並檢查目前 Git 狀態。

確認原本的工作進度是否與實際程式碼相符，
列出任何不一致之處，並告訴我下一步應做什麼。

暫時不要修改檔案，等待我確認。
```

### 7.5 回來後：使用全新 Session 接續

如果原對話已經很長，或包含大量無效的嘗試，建議開啟新 Session：`/new`。

接著使用下列提示詞：

```text
你正在接手一個尚未完成的專案任務。

請先完成以下接手程序：

1. 閱讀適用的 AGENTS.md。
2. 閱讀 README.md 及 handoff.md。
3. 執行 git status、git diff。
4. 確認目前 branch 與 HEAD commit。
5. 檢查交接文件所述的工作狀態，
   是否與實際檔案內容一致。
6. 摘要說明任務目標、已完成事項及下一步。
7. 列出不一致、未驗證事項及潛在風險。

如果交接文件與實際程式碼不一致，
以可驗證的現況為準，並說明差異。

本階段僅進行唯讀檢查，不修改程式碼。
等待我確認後，再從下一步開始執行。
```

這個方法不只適用於 Codex，也適用於 Claude Code 等其他能讀取及操作專案的 AI Agent。

---

## 8. 建議的專案知識管理架構

若希望 AI 不依賴特定 Session 就能接手專案，可以建立以下文件架構。

```text
my-project/
│
├── AGENTS.md
├── README.md
├── handoff.md
├── .gitignore
│
├── docs/
│   ├── specification.md
│   ├── architecture.md
│   ├── decisions/
│   └── verification/
│       ├── verification_guide.md
│       └── test_plan.md
│
├── src/
├── tests/
└── scripts/
```

| 文件 | 功能 | 更新時機 |
|---|---|---|
| `AGENTS.md` | AI 長期工作規範 | 規則變更時 |
| `README.md` | 專案使用說明 | 功能及環境變更時 |
| `handoff.md` | 目前任務交接 | 暫停、切換或階段結束時 |
| `specification.md` | 正式需求與驗收標準 | 需求變更時 |
| `architecture.md` | 系統架構 | 架構變更時 |
| `decisions/` | 重要決策與原因 | 技術決策確立時 |
| `verification_guide.md` | 驗證方法與規則 | 驗證流程變更時 |
| `test_plan.md` | 測試項目及預期結果 | 測試需求變更時 |

這種架構可以將 AI 的 Session 從「唯一的知識保存場所」，轉變為「可以替換的工作環境」。即使原 Session 遺失、更換帳號，或改用其他 AI 工具，只要專案文件與程式碼仍然完整，就能重建必要的工作上下文。

---

## 9. 七個省用量的好習慣

| 習慣 | 適合時機 | 不建議的做法 |
|---|---|---|
| 1. 一個 Session 專注一個目標 | 開始新任務時 | 整個專案永遠使用同一對話 |
| 2. 善用 `/compact` | 同一任務的上下文過長 | 每次對話都壓縮 |
| 3. 善用 `/resume` | 尚未完成的工作 | 盲目接續混亂的舊對話 |
| 4. 善用 `/fork` | 嘗試替代方案 | 誤以為會自動復原程式碼 |
| 5. 精簡 `AGENTS.md` | 建立及維護專案規則 | 將所有技術文件塞進指引 |
| 6. 選擇適當推理強度 | 依任務複雜度調整 | 所有任務都使用最高強度 |
| 7. 保存工作交接 | 長時間工作及重要階段結束 | 依賴 AI 自己記住全部內容 |

### 9.1 提示詞只提供必要的上下文

不佳的提示詞：

```text
請讀取整個專案所有檔案，
找出程式的所有問題並予以修正。
```

較佳的提示詞：

```text
請檢查 src/order_service.py 的折扣計算問題。

重現條件：
同一使用者同時送出兩筆訂單，
第二筆偶爾沒有套用折扣。

優先檢查折扣計算、快取及相關測試程式。
如有必要，再擴大檢查範圍。

完成條件：
建立可重現測試、找出根因、修正問題，
並提供測試結果。
```

明確指定目標、範圍、限制及驗收條件，可以減少無效搜尋、反覆確認與不必要的修改。

### 9.2 依任務選擇 Reasoning Effort

| 任務 | 建議推理強度 |
|---|---|
| 簡單文字修改 | Low |
| README 文件調整 | Low |
| 一般功能開發 | Medium |
| SQL、API 邏輯除錯 | Medium～High |
| 跨模組問題分析 | High |
| 競態條件、複雜架構設計 | High 或 Extra High |

上述為實務建議，實際選項依模型支援情形而異。更高的推理強度不一定適合所有任務。

### 9.3 避免大量工具輸出占用 Context

例如，請 Codex 分析日誌時：

```text
請不要將完整日誌載入對話。

先搜尋 ERROR、Exception、Traceback 等相關紀錄，
再讀取必要的前後文。

如需保留完整分析結果，請寫入檔案，
對話中僅呈現重要結論及相關行號。
```

這對大型日誌、資料庫輸出、測試報告及大型原始碼專案特別有幫助。

---

## 10. Session 管理決策流程圖

```text
準備進行下一步工作
  │
  ├─ 是否與原任務有關？
  │   ├─ 否 → 保存必要結論 → /new
  │   └─ 是 ↓
  │
  ├─ 想嘗試其他解決方案？
  │   ├─ 是 → /fork（必要時使用 Git worktree）
  │   └─ 否 ↓
  │
  ├─ Context 是否過長？
  │   ├─ 是 → 保存重要資訊 → /compact
  │   └─ 否 ↓
  │
  └─ 是否要暫停工作？
      ├─ 是 → 更新 handoff.md → /exit → 回來 /resume
      └─ 否 → 保留 Session，繼續工作
```

---

## 11. 每日及每週檢查清單

### 11.1 每天開始工作前

- [ ] 確認目前專案目錄及 Git branch。
- [ ] 判斷應建立新 Session 或恢復舊 Session。
- [ ] 必要時閱讀 AGENTS.md、handoff.md。
- [ ] 確認任務目標、限制及驗收條件。

### 11.2 每天結束工作前

- [ ] 完成目前可獨立驗證的工作階段。
- [ ] 檢查 Git diff 及測試結果。
- [ ] 保存重要技術決策與未完成事項。
- [ ] 必要時更新 handoff.md。
- [ ] 命名、封存或結束 Session。

### 11.3 每週檢查

- [ ] 使用 /status 及帳戶 Usage 頁面查看用量。
- [ ] 檢查 AGENTS.md 是否有過時或重複規則。
- [ ] 檢查不必要的 MCP、Plugin 或 Skills。
- [ ] 整理已完成的 Session 及過期交接文件。
- [ ] 檢查 Memories 設定及資訊安全。

---

## 12. 名詞白話對照

| 名詞 | 白話說明 |
|---|---|
| Token | AI 處理及生成資訊的計量單位 |
| Session | 一項工作的對話歷程 |
| Context | AI 目前可取得的工作資訊 |
| Context Window | 一次可處理的上下文容量 |
| Compaction | 將過去工作內容壓縮為較精簡的資訊 |
| Memory | 跨對話保存與重用的有用經驗 |
| Prompt Cache | 重用已處理的提示前綴 |
| TTL | 快取保存期限 |
| Reasoning Effort | 模型投入的推理強度 |
| Rate Limit | 特定期間可使用的額度限制 |
| Resume | 恢復原本的對話 |
| Fork | 從原本的對話複製出新對話 |
| Handoff | 工作交接紀錄 |
| AGENTS.md | 提供 AI Agent 的專案工作規則 |
| MCP | AI 連接外部工具及資料的標準協定 |
| Skill | 可重複使用的專業任務流程 |
| Git Worktree | 讓不同工作分支使用獨立工作目錄 |

---

## 13. 最終速查表

| 使用情境 | 建議操作 |
|---|---|
| 我要開始新任務 | `/new` |
| 我要接續昨天的工作 | `codex resume --last` |
| 我要尋找之前的任務 | `/resume` |
| 我要讓對話變短 | `/compact` |
| 我要嘗試另一種做法 | `/fork` |
| 我要問臨時的小問題 | `/side`（支援時） |
| 我要知道剩餘上下文及額度 | `/status` |
| 我要持續顯示上下文資訊 | `/statusline`（支援時） |
| 我要設定專案長期規則 | `AGENTS.md` |
| 我要使用跨 Session 記憶 | `/memories`（支援且啟用時） |
| 我要暫停並交接工作 | 更新 `handoff.md` |
| 我要整理已完成的對話 | `/archive`（支援時） |
| 我要換電腦、帳號或 AI 工具 | 攜帶專案文件、Git 及 `handoff.md` |

---

## 14. 核心觀念總結

### 從管理 AI 對話，進階到管理專案知識

| 階段 | 核心做法 | 效益 |
|---|---|---|
| Level 1｜初階使用 | 所有資訊都放在同一個對話 | 高度依賴歷史對話，切換工作與接手較困難 |
| Level 2｜Session 管理 | 善用 New、Resume、Compact、Fork | 依任務管理對話，降低無關上下文 |
| Level 3｜Context Engineering | AGENTS.md ＋ Memory ＋ Handoff | 讓不同 Session 可以共享規則及接續工作 |
| Level 4｜可持續的 AI 輔助開發 | 正式需求 ＋ 專案知識 ＋ Git ＋ 自動化驗證 | 不依賴單一 AI 工具、帳號或 Session，且工作成果可以獨立驗證 |

真正成熟的 Codex 使用方式，不是想辦法讓一個 Session 永遠不結束，而是建立一套機制，讓任何新的 Session 都能快速、正確、安全地接續工作。

**Session 可以替換、Context 可以重建、Cache 可以過期、Memory 可以遺漏，但正式的專案知識與經過驗證的工作成果必須保存下來。**

---

## 15. 官方參考來源

| 官方文件 | 主要內容 |
|---|---|
| [Codex CLI Slash Commands][1] | Session 管理及互動指令 |
| [Codex CLI Reference][2] | 終端機指令、resume、fork |
| [Codex Best Practices][3] | 工作流程及上下文管理 |
| [Custom instructions with AGENTS.md][4] | 專案持久性指引 |
| [Codex Memories][5] | 跨對話記憶管理 |
| [Configuration Reference][6] | 設定檔及進階選項 |
| [Prompt Caching][7] | API 提示快取機制 |
| [Prompt Caching 201][8] | Codex 快取設計觀念 |
| [Codex Usage Limits][9] | 訂閱方案及用量管理 |
| [Iterating Development Workflows with Codex][10] | 階段性工作與知識保存 |

### 文件適用性及限制

本指南以 Codex CLI 作為主要操作環境，並納入桌面介面及 IDE 的相關觀念。內容沿用前一版指南及其官方參考來源，本次為 Markdown 與 HTML 格式轉換，未重新逐項查核官方連結，也未在您的本機 Codex 版本逐項實測。版本限定的指令、記憶設定與用量政策須以實際支援情形為準。

其中 `handoff.md` 範本、Context 百分比管理門檻、專案文件架構及工作檢查清單，屬於本文提出的實務管理建議，並非 Codex 強制規範。

Codex 指令與功能持續更新，建議使用以下指令確認本機版本：

```bash
codex --version
codex --help
codex resume --help
codex fork --help
```

進入 Codex 後，輸入 `/` 查看實際支援的互動指令，並以 `/status` 及帳戶用量頁面顯示的資訊為準。

[1]: https://developers.openai.com/codex/cli/slash-commands
[2]: https://developers.openai.com/codex/cli/reference
[3]: https://developers.openai.com/codex/learn/best-practices
[4]: https://developers.openai.com/codex/guides/agents-md
[5]: https://developers.openai.com/codex/memories
[6]: https://learn.chatgpt.com/docs/config-file/config-reference
[7]: https://developers.openai.com/api/docs/guides/prompt-caching
[8]: https://developers.openai.com/cookbook/examples/prompt_caching_201
[9]: https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan
[10]: https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex
