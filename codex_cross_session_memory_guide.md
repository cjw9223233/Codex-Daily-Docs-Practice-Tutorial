# Codex 對話歷史、工作上下文、跨對話記憶與 Prompt Cache 管理指南

> 整理日期：2026-12-02  
> 適用對象：Codex CLI、VS Code Codex 擴充套件及 Codex 桌面介面使用者。  
> 本文件整理前次教學內容，著重跨對話記憶的管理方法與使用時機。

在 Codex 中，「對話歷史」、「工作上下文」、「跨對話記憶」以及「Prompt Cache」是四種不同的資訊管理機制。

其中最值得深入了解的是 **跨對話記憶（Cross-session Memory）**，因為它讓 Codex 有機會在開啟全新的 Session 後，仍然利用過去累積的工作經驗，而不必每次從零開始。

## 目錄

1. [四種資訊管理機制的差異](#一四種資訊管理機制的差異)
2. [以實際開發情境理解四種機制](#二以實際開發情境理解四種機制)
3. [深入了解跨對話記憶](#三深入了解跨對話記憶cross-session-memory)
4. [如何啟用與管理跨對話記憶](#四如何啟用與管理跨對話記憶)
5. [什麼時候應該使用跨對話記憶](#五什麼時候應該使用跨對話記憶)
6. [Memory、AGENTS.md、handoff.md 應該如何搭配](#六memoryagentsmdhandoffmd-應該如何搭配)
7. [如何讓 Memory 發揮最大的價值](#七如何讓-memory-發揮最大的價值)
8. [跨對話記憶使用時機決策表](#八跨對話記憶使用時機決策表)
9. [總結：從對話管理提升到知識管理](#九總結從對話管理提升到知識管理)
10. [官方參考資料](#官方參考資料)

---

## 一、四種資訊管理機制的差異

| 比較項目 | 對話歷史 Session | 工作上下文 Context | 跨對話記憶 Memory | Prompt Cache |
|---|---|---|---|---|
| 白話比喻 | 工作日誌 | 桌面上的工作資料 | 長期累積的工作經驗 | 已處理資料的暫存 |
| 主要目的 | 保存工作歷程 | 提供當下的分析依據 | 跨任務重用有用知識 | 降低重複處理成本 |
| 保存內容 | 問答、操作及工具紀錄 | 目前相關的指令、資料、程式碼 | 從過往工作萃取的有用資訊 | 已處理的提示前綴對應的運算狀態 |
| 開啟新 Session | 不直接延續舊對話 | 重新建立 | 啟用時可能引用 | 共同前綴可能重用 |
| 管理方式 | `/new`、`/resume`、`/fork` | `/compact`、`/status` | Memories、`/memories` | 系統自動管理 |
| 使用者可控程度 | 高 | 中高 | 部分可控 | 較低 |

### 四種機制的關係

```text
Session：過去做過什麼          Memory：過去學到了什麼
          │                              │
          └──────────┬───────────────────┘
                     ▼
             Context：目前工作上下文
     相關對話、記憶、AGENTS.md、程式碼、
             工具結果、本次需求
                     │
                     ▼
             Prompt Cache：提示快取
       共同提示前綴可能重用先前的計算結果
                     │
                     ▼
                 Codex 模型
            分析、推理、開發、測試及回答
```

> 概念示意：Memory 與 Session 是不同的資訊來源；Prompt Cache 則是運算效率機制，並非知識儲存層。

---

## 二、以實際開發情境理解四種機制

假設你正在使用 Codex 開發一個 Python 系統，星期一處理資料庫連線問題，星期二處理 API 功能，星期三進行程式驗收。

| 機制 | 實際保存或使用的資訊 |
|---|---|
| Session | 星期一排查資料庫問題的完整對話及操作歷程 |
| Context | 星期二正在開發 API 時，Codex 當下取得的程式碼、需求及測試結果 |
| Memory | Codex 從先前工作中記得：此專案使用 Python 3.12、pytest，以及曾經發生的特定問題 |
| Prompt Cache | 同一段指令或程式資料作為共同提示前綴被重複提供時，可能直接重用部分運算結果 |

### 2.1 對話歷史（Session）

Session 的主要用途是保存及接續特定任務。

例如昨天完成程式修改，但尚未測試，今天可以執行：

```bash
codex resume --last
```

接續昨天的工作。

| 指令 | 使用時機 |
|---|---|
| `/new` | 開始新的任務 |
| `/clear` | 清除畫面並建立新對話 |
| `/resume` | 找回以前的對話 |
| `/rename` | 為目前對話命名 |
| `/fork` | 複製對話，探索不同方案 |
| `/archive` | 封存已完成的對話 |

Session 保存的是歷史紀錄，但不代表所有歷史內容永遠都會完整載入模型。

### 2.2 工作上下文（Context）

Context 是 Codex 目前用來思考與執行工作的資訊集合。

例如：

```text
Context
├── 系統指令
├── AGENTS.md
├── 本次任務需求
├── 目前相關對話
├── 已讀取的程式碼
├── 工具執行結果
├── 相關 Memory
└── 先前工作的壓縮資訊
```

使用 `/status` 查看狀態；當上下文太長而任務仍相同時，可以使用 `/compact`。

要注意的是，**壓縮 Context 並不等於建立跨對話 Memory**。前者主要是讓目前任務能繼續進行，後者則是為了未來的其他對話。

### 2.3 跨對話記憶（Memory）

Memory 是 Codex 從過往對話整理出可能在未來有用的經驗。

例如：

- 使用者習慣先建立測試，再修改程式。
- 某專案應使用特定版本的 Python。
- 某種資料庫錯誤曾經嘗試三種方法，其中第二種方法有效。
- 使用者要求區分已驗證結果、推測及未驗證事項。

未來即使開啟新的 Session，Codex 仍有機會利用這些資訊。

### 2.4 Prompt Cache（提示快取）

Prompt Cache 並不是 AI 的記憶，而是減少重複運算的技術。

```text
第一次處理請求：
[系統指令] [既有對話與資料] [問題 A]
└─────────── 需要處理 ─────────────┘

下一次處理請求：
[系統指令] [既有對話與資料] [問題 A] [新內容／問題 B]
└──────── 共同前綴可能重用 ────────┘ └─ 新處理 ─┘
```

此圖僅為簡化示意。實際共同前綴可能包含前一輪的回答及工具結果；只有符合快取條件的前綴才能重用。

OpenAI 的 Prompt Cache 保存的是模型運算過程中的 KV 狀態，而不是供未來查詢的知識摘要。快取可以降低延遲及輸入成本，但不會增加模型的長期記憶能力，也不保證相同 Session 一定命中快取。

參考：[OpenAI — Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching)。

---

## 三、深入了解跨對話記憶（Cross-session Memory）

### 3.1 Memory 是如何產生的？

```text
Session A           Session B           Session C
資料庫除錯          功能開發            程式驗收
    │                   │                   │
    └───────────────────┼───────────────────┘
                        ▼
               Memory Extraction
           從符合條件的歷史對話萃取有用資訊
                        │
                        ▼
              Memory Consolidation
                 整理及整合過往經驗
                        │
                        ▼
               Local Memory Store
                 Codex 本機記憶儲存區
                        │
                        ▼
                 全新的 Session D
              本次需求＋專案文件＋既有記憶
```

根據官方文件，啟用後 Codex 會在背景處理符合條件的過往對話，建立本機記憶。仍在進行或時間太短的對話可能被略過，因此記憶不一定在 Session 結束後立即產生。

這並不是重新訓練 AI 模型，而是將過去有用的資訊保存下來，提供給未來的工作使用。

### 3.2 跨對話記憶儲存在哪裡？

Codex 預設的本機工作目錄為：

```text
~/.codex/
```

Windows 環境通常位於：

```text
C:\Users\使用者名稱\.codex\
```

概念上可分為以下幾種資料：

```text
.codex/
├── config.toml       # Codex 設定檔
├── AGENTS.md         # 全域工作規則
├── sessions/         # 歷史對話紀錄
├── memories/         # 既有版本記憶儲存區
└── memories_v2/      # 新版記憶儲存區
```

實際記憶目錄取決於 Codex 版本、遷移狀態及 `CODEX_HOME` 設定。這些是系統產生的資料，不建議以手動編輯作為主要管理方法。

在 VS Code 使用 Codex 時，則是使用所連接 Codex 主機的本機記憶，而不是獨立建立 VS Code 專屬記憶。

參考：[OpenAI — Memories](https://learn.chatgpt.com/docs/customization/memories)。

---

## 四、如何啟用與管理跨對話記憶

### 4.1 啟用 Memory

依前次查核的官方文件，Codex 本機記憶預設為關閉。實際支援狀況仍依版本及工作空間政策而異。

首先，開啟 Codex 設定檔：

```text
~/.codex/config.toml
```

Windows PowerShell 可以使用：

```powershell
notepad "$env:USERPROFILE\.codex\config.toml"
```

Git Bash 可以使用：

```bash
code ~/.codex/config.toml
```

加入以下設定：

```toml
[features]
memories = true

[memories]
generate_memories = true
use_memories = true
```

| 設定項目 | 功能 |
|---|---|
| `memories = true`（`[features]` 下） | 啟用本機記憶功能 |
| `generate_memories = true` | 允許從新對話產生記憶 |
| `use_memories = true` | 允許未來對話使用既有記憶 |

若設定檔已存在 `[features]` 或 `[memories]` 區段，請合併設定，不要重複建立相同區段。

桌面版則可透過 Settings → Personalization → Enable Codex memories 啟用（以實際版本介面為準）。

### 4.2 使用 `/memories` 管理個別 Session

啟用功能後，在支援的 Codex CLI 中輸入：

```text
/memories
```

Memory 管理最重要的是區分兩種權限：

| 功能 | 說明 |
|---|---|
| **Use Memories** | 讀取既有記憶，允許使用以前學到的經驗。 |
| **Generate Memories** | 產生未來記憶，允許本次工作成為後續記憶的來源。 |

兩者可以獨立控制，個別對話的設定不會改變全域記憶設定。

### 4.3 四種記憶管理模式

前次教學的互動式 Memory 模式模擬器在此轉換為靜態表格及可複製的 TOML 設定。

| 模式 | Use Memories | Generate Memories | 用途 | 適合情境 |
|---|:---:|:---:|---|---|
| 持續學習模式 | 開 | 開 | 利用既有經驗工作，並允許從本次工作萃取新的經驗 | 日常專案開發 |
| 唯讀記憶模式 | 開 | 關 | 利用過往經驗，但不將本次對話作為新記憶的來源 | 希望保留工作習慣，但本次任務不值得長期保存 |
| 獨立學習模式 | 關 | 開 | 不使用過去的記憶，較獨立地工作，但允許本次工作成為未來記憶的來源 | 獨立研究新的技術方案 |
| 不使用記憶模式 | 關 | 關 | 不使用既有記憶，也不允許本次對話成為新記憶的來源 | 獨立審查、排除記憶干擾、涉及敏感資料的任務 |

上述四種模式是依兩項設定組合而成的實務分類，並非官方定義的模式名稱。

#### 模式 A：持續學習模式

```toml
[features]
memories = true

[memories]
use_memories = true
generate_memories = true
```

#### 模式 B：唯讀記憶模式

```toml
[features]
memories = true

[memories]
use_memories = true
generate_memories = false
```

#### 模式 C：獨立學習模式

```toml
[features]
memories = true

[memories]
use_memories = false
generate_memories = true
```

#### 模式 D：不使用記憶模式

```toml
[features]
memories = true

[memories]
use_memories = false
generate_memories = false
```

> 以上為四組各自獨立的全域設定範例，選用其中一組即可，不要將四組同時貼入同一個 `config.toml`。若只是單次任務需要調整，優先使用支援的 `/memories` 對話層級控制。關閉兩項記憶選項不代表刪除原有記憶或 Session 歷史。

---

## 五、什麼時候應該使用跨對話記憶？

| 工作情境 | 使用既有記憶 | 產生新記憶 |
|---|:---:|:---:|
| 日常專案開發 | 開 | 開 |
| 同一專案切換不同功能開發 | 開 | 開 |
| 反覆處理相似技術問題 | 開 | 開 |
| 一次性的簡單任務 | 視需要 | 關 |
| 嘗試全新的技術方案 | 視需要 | 開 |
| 獨立程式碼審查 | 關 | 視需要 |
| 驗證其他 AI 的工作成果 | 關 | 視需要 |
| 排查 Memory 是否導致錯誤 | 關 | 關 |
| 涉及機敏資料的工作 | 關 | 關 |

### 5.1 適合使用 Memory：長期專案開發

例如持續維護一套系統，每天開啟不同 Session。

| 時間 | 工作 | 可累積或重用的記憶 |
|---|---|---|
| 星期一 | 建立資料庫連線 | 累積資料庫環境及連線問題的經驗 |
| 星期二 | 開發 API | 累積 API 開發及測試經驗 |
| 星期三 | 排查程式錯誤 | 累積有效的除錯方法 |
| 星期四 | 開啟新 Session | 可利用先前累積的相關經驗 |

這是 Memory 最能發揮價值的情境：減少重複說明、重複研究及重複踩到相同錯誤。

### 5.2 不適合使用 Memory：獨立驗證與審查

假設 Session A 已完成程式開發，並宣稱所有功能均符合需求。

接著希望 Session B 擔任獨立驗證者，檢查 Session A 的工作成果。

| Session A：開發者 | Session B：驗證者 |
|---|---|
| 實作程式功能 | 閱讀原始需求 |
| 執行測試 | 獨立推導預期結果 |
| 提出開發結論 | 重新檢查與測試 |
| 允許使用 Memory | 建議關閉 Memory 使用 |

驗證者應以原始需求、實際程式碼及測試結果為依據，而不是直接沿用開發者過去的判斷。

這樣可以降低先入為主的影響及錯誤結論被延續的風險，符合驗證導向的 AI 開發模式。不過關閉 Memory 本身並不保證驗證完全獨立，仍需要控制提供給驗證者的資料及驗收方法。

### 5.3 涉及公司內部資料時

若 Codex 用於公司內部專案，可以考慮以下較保守的設定：

```toml
[features]
memories = true

[memories]
generate_memories = true
use_memories = true
disable_on_external_context = true
```

其中 `disable_on_external_context` 可以避免使用 MCP、網路搜尋或工具搜尋等外部上下文的對話成為記憶生成來源（須以所用版本的設定文件為準）。

但這項設定不是完整的資訊安全防護。若任務涉及帳號密碼、內部系統機敏資訊、個人資料等，仍應依公司核准的資訊安全規範操作，必要時直接關閉 Memory。

關閉 Memory 也不代表不保存 Session 歷史、不傳送模型請求或符合零資料保留要求，這些是不同的機制。

---

## 六、Memory、AGENTS.md、handoff.md 應該如何搭配？

這是整個知識管理架構中最重要的部分。

| 比較項目 | Memory | AGENTS.md | handoff.md |
|---|---|---|---|
| 性質 | 自動萃取的經驗 | 明確的工作規則 | 任務交接紀錄 |
| 管理者 | Codex 系統為主 | 使用者或團隊 | 使用者及 AI |
| 更新時機 | 符合條件時在背景更新 | 規範變更時 | 階段結束或暫停時 |
| 適用範圍 | 未來相關對話 | 全域或特定專案 | 特定工作任務 |
| 是否適合 Git 版控 | 通常不適合 | 適合 | 視需求 |
| 內容可預測性 | 較低 | 高 | 高 |
| 主要用途 | 重用過往經驗 | 約束工作方式 | 精確接續工作 |

### 6.1 三個層次的知識管理架構

```text
第一層｜規則層：AGENTS.md
必須遵守的事項
開發規則、驗證標準、限制條件、工作流程
                     │
第二層｜工作狀態層：handoff.md
目前必須知道的事項
工作進度、下一步、已修改檔案、測試結果
                     │
第三層｜經驗層：Memory
可能有幫助的過往經驗
使用偏好、有效的除錯方法、過去遇到的問題
                     │
                     ▼
            新的 Codex Session
              重新建立工作上下文
```

OpenAI 官方也建議，必要的團隊指引應保存在 `AGENTS.md` 或納入版控的正式文件，而非僅依賴 Memory。

參考：[Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)。

### 6.2 實際案例：哪些內容應該保存到哪裡？

| 想讓 Codex 知道的事情 | 建議保存位置 |
|---|---|
| 所有專案都使用繁體中文說明 | 全域 `AGENTS.md` |
| Python 程式必須使用 pytest 驗證 | `AGENTS.md` |
| 不得宣稱未執行的測試已通過 | `AGENTS.md` |
| 本次除錯已完成 70% | `handoff.md` |
| 明天應該從第 3 項測試開始 | `handoff.md` |
| 本次修改了哪五個檔案 | `handoff.md`、Git |
| 曾經發現某種競態條件的解決方法 | Memory、正式技術文件 |
| 曾經使用哪些指令排查問題 | Memory |
| 系統正式需求及驗收條件 | `docs/specification.md` |
| 已確認的重要架構決策 | `docs/decisions/` |

**不要把 Memory 當作資料庫，也不要把 AGENTS.md 當作工作日誌。**

---

## 七、如何讓 Memory 發揮最大的價值？

### 7.1 任務結束時，整理可重複利用的經驗

當完成一項複雜任務後，可以要求 Codex：

```text
請回顧本次任務，整理未來其他 Session
可能重複利用的技術經驗。

請包含：

1. 問題的根本原因。
2. 已驗證有效的解決方式。
3. 曾經失敗的方法及原因。
4. 特殊環境限制。
5. 可重複使用的驗證方法。
6. 容易再次發生的錯誤。

區分已確認事實與推測。

不要保存密碼、API key 或其他機敏資訊。

重要且必須長期保留的結論，
請寫入專案正式技術文件。
```

這樣可以讓對話留下較容易被後續整理的結論，也能建立明確的專案知識。

但這段提示詞不是強制寫入原生 Memory 的指令，系統是否萃取及何時萃取仍由 Codex 決定。

### 7.2 開啟新 Session 時，檢查既有知識

可使用以下提示詞：

```text
請先檢查本次任務可取得的專案指引及既有經驗。

依序說明：

1. 適用的 AGENTS.md 規則。
2. 與本次任務相關的過往經驗。
3. 需要重新驗證的過往結論。
4. 目前實際程式碼與過往資訊是否一致。
5. 本次任務的執行計畫。

不得直接將過往記憶視為目前已驗證的事實。
```

### 7.3 如何驗證 Memory 是否真的運作？

可以進行一個簡單的對照實驗。

| 步驟 | 操作 |
|---|---|
| 1 | 啟用 `generate_memories` 與 `use_memories` |
| 2 | 使用 Session A 完成一項有明確技術經驗的任務 |
| 3 | 結束該 Session，確認系統後續是否產生本機記憶 |
| 4 | 開啟 Session B，詢問相關的過往技術經驗 |
| 5 | 開啟 Session C，透過 `/memories` 關閉既有記憶使用 |
| 6 | 提出相同問題，比較兩次回答 |
| 7 | 檢查記憶內容是否正確，以及是否存在過時資訊 |

實驗過程不要把測試用資訊同時寫入 `AGENTS.md`，否則將難以判斷資訊究竟來自專案指引還是 Memory。

即使兩次回答存在差異，也只能作為輔助證據，不能單憑回答內容判定 Memory 的實際命中情形。

### 7.4 定期檢查與清理

建議在下列時機檢查記憶：

- [ ] 專案架構或技術版本發生重大變更。
- [ ] Codex 一直引用過時的專案資訊。
- [ ] Codex 反覆執行已經不適用的方法。
- [ ] 專案結束或工作環境轉移。
- [ ] 準備分享 `.codex` 目錄之前。

支援的桌面版本可透過 Settings → Personalization → Delete Codex memories 重設所選機器的記憶儲存區。CLI 則應優先使用受支援的設定與 `/memories` 管理功能，而不是直接修改系統生成的記憶檔案。

---

## 八、跨對話記憶使用時機決策表

前次教學的互動式情境選擇工具在此轉換為靜態速查表。可依工作情境選擇適當的設定。

| 工作情境 | Use Memories | Generate Memories | 建議做法 |
|---|:---:|:---:|---|
| 長期專案開發 | 開 | 開 | 利用先前工作經驗，並累積新的經驗。 |
| 接續尚未完成的任務 | 開 | 開 | 優先使用 `/resume` 或讀取 `handoff.md`；Memory 作為補充。 |
| 獨立程式驗證 | 關 | 關 | 根據原始需求及實際程式碼獨立驗證。 |
| 研究全新技術方案 | 關 | 開 | 減少舊經驗的干擾，允許未來重用新的研究成果。 |
| 處理公司機敏資料 | 關 | 關 | 降低記憶跨對話重用風險，並遵循公司資安規範。 |
| 排查 Memory 是否干擾工作 | 關 | 關 | 關閉記憶後重新測試，與使用記憶的結果比較。 |

### 決策流程

```text
開始新任務
    │
    ├─ 是否涉及機敏資料或資訊安全限制？
    │      是 → 遵守公司政策；建議關閉 Use 與 Generate
    │
    ├─ 是否為獨立審查、驗證或記憶干擾排查？
    │      是 → 建議關閉 Use；Generate 視目的而定
    │
    ├─ 是否希望探索新方法，避免既有經驗干擾？
    │      是 → 關閉 Use；如成果有重用價值，可開啟 Generate
    │
    ├─ 是否為長期、反覆進行的相關工作？
    │      是 → 開啟 Use 與 Generate
    │
    └─ 是否為一次性任務？
           是 → Use 視需要；通常不必 Generate
```

對應的四種全域 TOML 設定可直接參考第 4.3 節。若只需調整單一 Session，應優先使用 `/memories`。

---

## 九、總結：從對話管理提升到知識管理

| 你想達成的目的 | 優先使用的機制 |
|---|---|
| 找回昨天的工作 | Session |
| 減少目前對話的資訊負擔 | Context、`/compact` |
| 減少重複運算及輸入成本 | Prompt Cache |
| 讓未來對話利用過往經驗 | Memory |
| 確保 AI 遵守固定工作規則 | `AGENTS.md` |
| 讓新的 AI 精確接續任務 | `handoff.md` |
| 確保專案知識可長期保存 | 正式文件、Git |
| 確保 AI 的產出正確 | 獨立測試及驗證機制 |

建議將以下五句話作為日常操作原則：

> **Session：** 保存工作歷史。  
> **Context：** 提供當下工作資訊。  
> **Memory：** 累積及重用過往經驗。  
> **Prompt Cache：** 提高運算效率。  
> **AGENTS.md、handoff.md、Git：** 建立可控、可交接、可驗證的專案知識。

跨對話 Memory 並非使用 Codex 的必要條件。即使完全關閉 Memory，只要建立完善的 `AGENTS.md`、交接文件、正式需求及驗證機制，仍然可以實現可靠的跨 Session 工作。

---

## 官方參考資料

- [OpenAI — Memories](https://learn.chatgpt.com/docs/customization/memories)
- [Codex CLI Slash Commands](https://developers.openai.com/codex/cli/slash-commands)
- [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)
- [OpenAI — Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching)

### 文件適用性與限制

- 本文件依據上一則教學內容轉換，保留原有官方參考資料；此次輸出未重新查核所有官方連結及版本更新。
- 四種記憶模式、使用時機、知識分層及驗證實驗屬於實務管理建議，並非官方強制標準。
- 設定範例尚未在使用者本機 Codex 版本實測。實際功能、預設設定、指令與記憶目錄仍應以安裝版本、官方文件及工作空間管理政策為準。
- 原回覆中的互動式圖表及設定模擬器已轉換為純文字流程圖、Markdown 表格及四組可複製的 TOML 範例，以便離線閱讀、編輯及納入 Git 版控。
