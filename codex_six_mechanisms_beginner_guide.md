# Codex 新手教學：Session、Subagent、Fork、Worktree、Memory、Handoff

> 整理日期：2026-12-02  
> 適用對象：初次使用 Codex 開發專案的使用者。  
> 本文以 Codex CLI 為主要操作範例，亦說明桌面版的相關功能。實際指令及功能依版本與工作空間設定而異。

對於剛開始使用 Codex 的人，最容易遇到的問題不是不知道怎麼請 AI 寫程式，而是不知道如何安排 AI 的工作。

這六個機制分別解決六種不同的問題：

| 機制 | 白話比喻 | 解決的問題 |
|---|---|---|
| Session | 一間獨立辦公室 | 如何區分不同工作任務？ |
| Subagent | 主管分派工作給其他員工 | 如何讓多個 AI 分工？ |
| Fork | 複製一份會議紀錄，另開會議 | 如何探索不同解決方案？ |
| Worktree | 獨立的施工場地 | 如何避免不同 AI 修改程式時發生衝突？ |
| Memory | 員工累積的工作經驗 | 如何重用過去學到的知識？ |
| Handoff | 工作交接簿 | 如何讓下一位員工知道工作做到哪裡？ |

**這六種機制不是互相取代的功能，而是可以互相搭配的工具。**

## 目錄

1. [先建立一個教學用專案](#一先建立一個教學用專案)
2. [Session：管理獨立的工作任務](#二session管理獨立的工作任務)
3. [Subagent：讓 AI 自己分派工作](#三subagent讓-ai-自己分派工作)
4. [Fork：探索不同解決方案](#四fork探索不同解決方案)
5. [Worktree：讓多個 AI 同時修改程式而不互相干擾](#五worktree讓多個-ai-同時修改程式而不互相干擾)
6. [Memory：讓 AI 利用過去累積的經驗](#六memory讓-ai-利用過去累積的經驗)
7. [Handoff：讓新的 AI 知道工作做到哪裡](#七handoff讓新的-ai-知道工作做到哪裡)
8. [六種機制的完整搭配：一次實際專案流程](#八六種機制的完整搭配一次實際專案流程)
9. [新手常見的錯誤觀念](#九新手常見的錯誤觀念)
10. [功能選擇練習：測試自己是否了解](#十功能選擇練習測試自己是否了解)
11. [最終決策輔助工具](#十一最終決策輔助工具)
12. [給新手的學習順序](#十二給新手的學習順序)
13. [官方參考資料](#官方參考資料)

---

## 一、先建立一個教學用專案

假設你是一位沒有程式開發經驗的新手，正在請 Codex 協助開發一套「訂單管理系統」。

專案結構如下：

```text
order-system/
├── AGENTS.md
├── README.md
├── docs/
│   └── specification.md
├── frontend/
│   └── index.html
├── backend/
│   ├── order.py
│   ├── discount.py
│   └── database.py
└── tests/
    └── test_order.py
```

系統需要具備訂單新增、折扣計算、資料庫儲存、訂單查詢及報表輸出等功能。

接下來，我們以這個專案說明六種機制的實際操作方式。

---

## 二、Session：管理獨立的工作任務

### 2.1 什麼是 Session？

Session 就是你與 Codex 針對某項工作所建立的對話。

你可以想像自己是一位專案經理，每開啟一個 Session，就是安排一個 AI 工程師負責某項工作。

```text
訂單管理系統（一個專案）
├── Session A：前端畫面
├── Session B：後端程式
└── Session C：測試驗證
```

同一個專案可以有多個 Session，每個 Session 保有自己的對話歷史。

### 2.2 實際操作

首先，在專案中啟動 Codex。

```bash
cd order-system
codex
```

在第一個 Session 中輸入：

```text
請閱讀 docs/specification.md。

本次任務只負責訂單新增功能，
包含資料驗證、訂單儲存及單元測試。

不要開發折扣計算及報表功能。
```

將 Session 命名：

```text
/rename order-create
```

完成訂單新增功能後，如果接下來要開發完全不同的報表功能，就建立新的 Session：

```text
/new
```

再輸入：

```text
請閱讀 docs/specification.md。

本次任務只負責訂單報表輸出功能，
包含 Excel 匯出及統計資料計算。
```

### 2.3 什麼時機使用？

| 情境 | 操作 |
|---|---|
| 訂單功能尚未完成 | 繼續原 Session |
| 昨天的工作今天繼續 | `/resume` |
| 同一任務累積太多上下文 | `/compact` |
| 開始不同功能 | `/new` |
| 原任務已完成 | 封存 Session |
| 希望另一個 AI 獨立審查 | 建立新 Session |

**Session 解決的是「工作任務及對話上下文的管理問題」。**

---

## 三、Subagent：讓 AI 自己分派工作

### 3.1 什麼是 Subagent？

假設訂單系統出現一個錯誤：

> 同一位使用者幾乎同時送出兩筆訂單，預期兩筆都可以使用折扣，但第二筆訂單偶爾沒有套用折扣。

你不知道問題出在折扣程式、快取機制，還是資料庫。

#### 使用單一 Agent 的方式

```text
Main Agent
    ↓
檢查折扣計算程式
    ↓
檢查快取機制
    ↓
檢查資料庫交易
    ↓
整理原因與修正方法
```

同一個 AI 依序執行各項工作。

#### 使用 Subagent 的方式

```text
Main Agent：拆解問題、分派工作
    ├── Agent A：折扣計算（discount.py）
    ├── Agent B：快取機制（Cache）
    └── Agent C：資料庫交易（database.py）
                 ↓
Main Agent：統整結果
    └── 交叉比對證據、確認根因、提出修正方案
```

這就像一位工程主管請三位工程師分別調查問題，最後由主管統整結果。

你不需要親自開啟三個 Session，也不必自己整理每位 AI 的分析結果。

### 3.2 實際操作：可直接複製的 Prompt

```text
目前訂單系統發生以下問題：

同一使用者幾乎同時送出兩筆訂單，
第二筆訂單偶爾沒有套用折扣。

請使用三個 Subagents 平行調查：

Agent A：
檢查折扣計算程式是否存在邏輯錯誤。

Agent B：
檢查快取機制是否存在競態條件。

Agent C：
檢查資料庫交易及併發控制是否存在問題。

限制：
1. 所有 Subagents 僅進行唯讀分析。
2. 不得修改程式碼。
3. 每個 Agent 必須提出具體證據。
4. 區分已驗證事實與推測。

等待所有 Subagents 完成後，
由 Main Agent 統整：

- 可能根因
- 程式碼位置
- 支持證據
- 排除其他原因的方法
- 建議修正方式
- 驗證計畫
```

在支援的 Codex CLI 中，可以輸入：

```text
/subagents
```

查看子代理及其工作狀態。

官方文件指出，Subagent 特別適合程式碼探索、測試分析、日誌調查等可獨立進行的工作。每個子代理需要獨立的模型及工具操作，因此總 token 用量可能增加。參考 [Subagents 官方文件](https://learn.chatgpt.com/docs/agent-configuration/subagents)。

### 3.3 Subagent 與多 Session 有什麼不同？

| 比較 | Subagent | 多 Session |
|---|---|---|
| 誰負責分派工作？ | Main Agent | 使用者 |
| 誰負責統整結果？ | Main Agent | 使用者或指定管理 Session |
| 是否需要手動建立多個對話？ | 不需要 | 通常需要 |
| 適合工作規模 | 同一任務的子工作 | 不同的獨立任務 |
| 是否適合長期獨立開發？ | 視任務而定 | 較適合 |
| 是否自動隔離程式碼？ | 否 | 否 |

簡單搜尋一個檔案，通常不值得啟動 Subagent；但如果需要在大型專案中同時追蹤多條程式呼叫路徑，就很適合。

**Subagent 解決的是「同一任務內部的工作分派問題」。**

---

## 四、Fork：探索不同解決方案

### 4.1 什麼是 Fork？

Fork 是將目前 Session 的對話歷史複製到一個新的 Session，讓兩個對話可以朝不同方向發展。

假設你與 Codex 已經完成折扣問題的初步分析，接下來想比較兩種可能的修正方式：

```text
原始 Session：已完成問題分析及初步研究
    ↓ /fork（複製既有對話歷史）
    ├── 原 Session A：方案一
    │   └── 使用鎖定機制，保留目前快取架構
    └── 新 Session B：方案二
        └── 調整資料庫交易，重新評估資料一致性
                    ↓
        比較兩種方案的可行性及測試結果
```

兩個 Session 都知道分支之前討論過的內容，但分支之後，各自進行不同研究。

### 4.2 實際操作

在目前 Session 輸入：

```text
/fork
```

在原 Session A 輸入：

```text
請保留現有系統架構，
評估使用鎖定機制解決折扣競態條件。

先提出設計及驗證方法，不修改程式。
```

在 Fork 出來的 Session B 輸入：

```text
請不要沿用鎖定機制作為唯一方案。

重新評估資料庫交易及快取架構，
提出另一種解決方法。

先提出設計及驗證方法，不修改程式。
```

Codex 官方 CLI 支援 `/fork`，也可以從終端機使用 `codex fork` 選擇已保存的 Session。參考 [Developer Commands](https://learn.chatgpt.com/docs/developer-commands)。

### 4.3 Fork 與 New Session 的差異

```text
New Session：重新開始
原始對話（A、B、C、D） → 新對話（新的任務上下文）

Fork：繼承歷史，另行發展
原始對話（A、B、C、D） → 分支對話（A、B、C、D + E）
```

New Session 仍可能使用專案指引及 Memory，但不直接複製原 Session 歷史。

| 需求 | 建議 |
|---|---|
| 想保留先前分析，換一種解法 | Fork |
| 想完全重新分析問題 | New Session |
| 想避免先前錯誤假設干擾 | New Session |
| 想請另一個 AI 獨立驗證 | New Session，視需要關閉 Memory |
| 想保留原方案，同時研究替代方案 | Fork |

**Fork 解決的是「既有對話的分支探索問題」。**

注意：Fork 並不等於復原程式碼，也不一定會建立獨立工作目錄。

---

## 五、Worktree：讓多個 AI 同時修改程式而不互相干擾

### 5.1 為什麼需要 Worktree？

假設你開啟兩個 Session，讓兩個 AI 同時工作。

Session A 負責折扣功能，Session B 負責報表功能。

如果兩個 Session 都使用同一個專案目錄，就有可能發生衝突。

```text
Session A：修改折扣計算 ──┐
                         ├── order-system/（共用同一份程式檔案）
Session B：修改報表功能 ──┘
                         ↓
                 可能覆蓋修改、發生衝突
```

即使主要任務不同，也可能同時修改共用程式、設定檔或測試資料。

這時候就需要 Git Worktree。

### 5.2 什麼是 Worktree？

Git Worktree 可以讓同一個 Git Repository 擁有多個獨立的工作目錄，並共用 Git 版本歷史。

```text
Git Repository（共同的版本歷史）
├── 原始專案：order-system/
│   └── main（穩定版本）
├── Session A：order-discount/
│   └── feature/discount（折扣開發）
└── Session B：order-report/
    └── feature/report（報表開發）
                   ↓
          完成後審查、合併及整合測試
```

每個 AI 都可以修改自己的程式副本，而不會直接覆蓋其他 AI 的工作檔案。

### 5.3 新手實作：使用 Git Bash

前提：你的專案已使用 Git 管理，具有至少一筆 commit，且 `main` 分支是本次開發的基礎版本。

#### 第一步：檢查目前狀態

```bash
git status
git branch
git worktree list
```

確認有沒有尚未提交的修改。

#### 第二步：建立兩個 Worktree

```bash
git worktree add -b feature/discount ../order-discount main
```

```bash
git worktree add -b feature/report ../order-report main
```

執行完成後，目錄結構如下：

```text
projects/
├── order-system/
├── order-discount/
└── order-report/
```

#### 第三步：開啟兩個 Codex

終端機 A（從原專案目錄開始）：

```bash
cd ../order-discount
codex
```

輸入：

```text
本次任務只負責折扣計算功能。
完成後執行相關測試，並提供修改清單。
```

終端機 B（假設也從原專案目錄開始）：

```bash
cd ../order-report
codex
```

輸入：

```text
本次任務只負責訂單報表輸出功能。
完成後執行相關測試，並提供修改清單。
```

#### 第四步：檢查工作成果

在各自的 Worktree 中執行：

```bash
git status
git diff
```

確認結果後，再進行 commit、合併及整合測試。

在 Codex 桌面版中，也可以建立新對話時直接選擇 Worktree，讓 Codex 管理工作樹建立流程。參考 [Git Worktrees（繁體中文）](https://learn.chatgpt.com/zh-Hant/docs/environments/git-worktrees)。

### 5.4 Session、Fork、Worktree 的關鍵差異

| 機制 | 隔離對話歷史 | 隔離工作目錄 |
|---|:---:|:---:|
| New Session | 是 | 不一定 |
| Fork | 後續對話獨立 | 不一定 |
| Subagent | 有個別工作上下文 | 不一定 |
| Worktree | 不負責對話管理 | 是 |

**Worktree 解決的是「程式碼工作目錄的隔離問題」。**

但仍需留意資料庫、Docker Container、連接埠、快取伺服器等資源可能是共用的。另外，即使不同 Worktree 不會直接覆蓋檔案，合併時仍可能發生 Git 衝突。

---

## 六、Memory：讓 AI 利用過去累積的經驗

### 6.1 什麼是 Memory？

假設你每天都使用 Codex 開發同一套訂單系統。

| 時間 | Session | 累積經驗 |
|---|---|---|
| 星期一 | Session A | 發現某種快取操作會導致競態條件。 |
| 星期二 | Session B | 找出有效的併發測試方法。 |
| 星期三 | Session C | 確認特定資料庫操作的限制。 |
| 星期四 | 新 Session D | 可能取得過往有用的工作經驗。 |

```text
Session A ─┐
Session B ─┼── Memory：從符合條件的歷史工作萃取經驗
Session C ─┘                  ↓
                    新的 Session D（可能重用經驗）
```

Memory 不需要完整恢復原本的 Session，而是讓新的 Session 有機會使用過去整理出的有用資訊。

### 6.2 實際操作

在支援且啟用 Codex Memories 的環境中，輸入：

```text
/memories
```

管理目前 Session 是否可以使用記憶，以及是否可以成為未來記憶的來源。

| 情境 | Use Memories | Generate Memories |
|---|---|---|
| 日常開發 | 開啟 | 開啟 |
| 技術問題研究 | 開啟 | 開啟 |
| 一次性簡單任務 | 視需要 | 關閉 |
| 希望從零開始分析 | 關閉 | 視需要 |
| 獨立驗收 | 關閉 | 建議關閉 |
| 機敏資料處理 | 關閉 | 關閉 |

官方建議將必須遵守的團隊規則保存在 `AGENTS.md` 或正式文件中，而不是只依賴 Memory。參考 [Memories](https://learn.chatgpt.com/docs/customization/memories)。

### 6.3 Memory 與 AGENTS.md 有什麼不同？

| 內容 | 保存位置 |
|---|---|
| 過去發現有效的除錯技巧 | Memory、技術文件 |
| Python 必須使用 pytest 測試 | AGENTS.md |
| 不得宣稱未執行的測試已通過 | AGENTS.md |
| 曾經遇到的資料庫錯誤 | Memory、除錯紀錄 |
| 正式需求及驗收標準 | specification.md |
| 明天要繼續做什麼 | handoff.md |

**Memory 解決的是「跨 Session 重用經驗的問題」，不是正式規格或工作進度的保存機制。**

---

## 七、Handoff：讓新的 AI 知道工作做到哪裡

### 7.1 什麼是 Handoff？

假設今天工作結束前，訂單系統已經完成下列事項：

| 工作項目 | 狀態 |
|---|---|
| 訂單新增功能 | 已完成 |
| 折扣計算功能 | 已完成 |
| 單元測試 | 已完成 |
| 併發測試 | 尚未完成 |
| 報表輸出 | 尚未開始 |

如果明天需要使用另一個 Session 接手，你不應期待 Memory 自動記住所有進度，而應建立一份交接文件。

```text
今天的 Session A：已完成分析、部分開發及測試
    ↓
handoff.md：目標、進度、修改內容、驗證結果、下一步
    ├── Resume：明天恢復原 Session
    └── New Session：由新的 AI 接手任務
```

### 7.2 實際操作：請 Codex 建立交接文件

```text
我要暫停目前工作。

請將本次工作整理成 handoff.md，包含：

1. 本次任務目標。
2. 已完成事項。
3. 未完成事項。
4. 已修改的程式檔案。
5. 目前 Git branch 及 commit。
6. 已執行的測試及實際結果。
7. 曾經失敗的方法。
8. 下一步具體工作。
9. 未驗證事項及風險。

請讓一個完全不知道本次對話內容的 AI，
也能閱讀此文件後正確接續。

不得將尚未執行的測試宣稱為通過。
```

假設產生以下文件：

```markdown
# Handoff：訂單管理系統

## 任務目標

完成訂單折扣功能及併發驗證。

## 已完成

- [x] 訂單新增功能
- [x] 折扣計算功能
- [x] 一般單元測試

## 未完成

- [ ] 併發測試
- [ ] 整合測試

## 修改檔案

- backend/discount.py
- tests/test_order.py

## Git 狀態

- Branch：feature/discount
- HEAD：請填入實際 commit ID
- 未提交修改：請填入實際狀態

## 驗證結果

- 一般單元測試：通過
- 併發測試：尚未執行

## 下一步

1. 建立兩筆同時送出的訂單測試。
2. 確認兩筆訂單均正確套用折扣。
3. 執行完整回歸測試。

## 注意事項

不得任意修改資料庫結構。
```

以上為教學示意，實際交接文件中的測試結果必須來自真正執行的驗證。

### 7.3 隔天如何接續？

若使用原 Session：

```bash
codex resume --last
```

若原 Session 已經太長或內容混亂，可以開啟新 Session，再輸入：

```text
請先閱讀：

- AGENTS.md
- docs/specification.md
- handoff.md

接著檢查 git status 及 git diff，
確認交接文件與實際程式碼一致。

請說明目前工作狀態、未完成事項及下一步。

等待我確認後，再繼續執行。
```

這裡所說的 `handoff.md` 是自行建立的工作交接文件；它與 Codex 桌面版內建的 Hand off 功能不同。內建功能主要用於將對話及工作在 Local 與 Worktree 環境之間移交。

**Handoff 解決的是「明確保存及傳遞工作狀態的問題」。**

---

## 八、六種機制的完整搭配：一次實際專案流程

現在將上述六種機制放入同一個開發流程。

```text
STEP 01｜Session：建立開發任務
  開啟 Session A，定義訂單折扣功能及驗收標準。
    ↓
STEP 02｜Subagent：平行調查錯誤原因
  ├── 折扣邏輯
  ├── 快取機制
  └── 資料庫交易
  Main Agent 統整各項證據。
    ↓
STEP 03｜Fork：探索兩種修正方案
  ├── 方案 A：快取鎖定
  └── 方案 B：交易控制
    ↓
STEP 04｜Worktree：隔離兩種方案的程式實作
  ├── Worktree A
  └── Worktree B
  比較測試結果後選擇適合的方案。
    ↓
STEP 05｜New Session：獨立驗證
  依正式需求重新推導預期結果，檢查程式碼並執行測試。
    ↓
STEP 06｜Memory：累積未來可重用的除錯經驗
STEP 07｜Handoff：保存剩餘工作及測試結果
    ↓
Git + 正式文件 + 驗證報告：保存經過確認的成果
```

| 步驟 | 機制 | 工作內容 | 預期成果 |
|---|---|---|---|
| 01 | Session | 建立折扣開發任務 | 目標及驗收標準 |
| 02 | Subagent | 平行調查三個可能原因 | 證據與根因分析 |
| 03 | Fork | 比較兩種修正方向 | 候選方案 |
| 04 | Worktree | 隔離兩種實作 | 可比較的測試結果 |
| 05 | New Session | 獨立驗收 | 驗證報告 |
| 06 | Memory | 累積技術經驗 | 未來可能重用的經驗 |
| 07 | Handoff | 保存工作狀態 | 可接續的交接文件 |

這是為了教學而設計的完整流程，並不代表每次開發都需要使用所有機制。例如簡單修改一行程式，只需要一個 Session 就足夠。

---

## 九、新手常見的錯誤觀念

| 錯誤觀念 | 正確觀念 |
|---|---|
| 開啟多個 Session 就不會發生檔案衝突 | Session 與工作目錄是不同的概念 |
| Fork 可以復原之前的程式碼 | Fork 複製的是對話歷史 |
| Subagent 就是另一個獨立開發環境 | Subagent 是工作委派機制 |
| Memory 會記住所有歷史對話 | Memory 只保存可能有用的部分資訊 |
| 有 Memory 就不需要 handoff.md | Memory 不保證精確保存工作進度 |
| 有 handoff.md 就不需要 Git | Handoff 記錄工作狀態，Git 保存版本 |
| 使用越多 Subagents 越省 token | 平行工作可能節省時間，但增加總用量 |
| 使用 Worktree 就不會有任何衝突 | 仍可能有合併衝突及外部資源衝突 |
| 開新 Session 就是獨立驗證 | 還需要控制記憶、驗證資料及驗收方法 |

---

## 十、功能選擇練習：測試自己是否了解

請先作答，再對照下方答案與解析。

### 10.1 題目

**第 1 題**：Codex 正在開發訂單功能，我只是看不懂一個技術名詞。

- A. Fork
- B. Side Chat
- C. Worktree

**第 2 題**：我想同時調查折扣邏輯、快取及資料庫三個可能的錯誤原因，並由 AI 自動統整。

- A. Subagent
- B. Memory
- C. Handoff

**第 3 題**：目前已完成問題分析，我想保留這些分析，另外嘗試一種解法。

- A. New Session
- B. Compact
- C. Fork

**第 4 題**：兩個 AI 都要修改同一個 Git 專案的程式碼。

- A. 只開兩個 Session
- B. Worktree
- C. Memory

**第 5 題**：明天更換另一個 AI 工具，仍希望精確接續今天的工作。

- A. Prompt Cache
- B. Handoff
- C. Subagent

**第 6 題**：希望未來的新對話利用以前累積的除錯經驗。

- A. Memory
- B. Fork
- C. Worktree

**第 7 題**：希望另一個 AI 不受開發者先前結論影響，獨立驗收。

- A. Fork
- B. 恢復原 Session
- C. New Session 並視需要關閉 Memory

### 10.2 正確答案與解析

| 題號 | 正確答案 | 解析 |
|---|---|---|
| 1 | B. Side Chat | 這只是臨時提問，使用 Side Chat 可以避免干擾主工作。 |
| 2 | A. Subagent | 這是同一任務下可分派的三項獨立調查工作。 |
| 3 | C. Fork | Fork 可以繼承既有對話歷史，並另行探索新方案。 |
| 4 | B. Worktree | Worktree 可以隔離實際工作目錄，而不只是隔離對話。 |
| 5 | B. Handoff | 交接文件可跨 Session 及 AI 工具使用，不必依賴原本的記憶。 |
| 6 | A. Memory | Memory 的用途是跨對話重用有用經驗。 |
| 7 | C. New Session 並視需要關閉 Memory | 建立乾淨的驗證上下文，依正式需求及實際成果重新驗證。 |

---

## 十一、最終決策輔助工具

原本的互動式功能選擇器，轉為以下可攜式決策表。依目前想做的事，查找對應功能及操作方式。

| 我現在想做什麼？ | 建議使用 | 指令或提示詞 | 理由及注意事項 |
|---|---|---|---|
| 我要開始另一個工作任務 | New Session | `/new` | 建立獨立的任務上下文。先指定工作範圍及完成條件。 |
| 我要繼續之前尚未完成的工作 | Resume | `/resume` | 恢復既有對話，確認目前程式碼狀態。 |
| 我要讓 AI 自動分工及統整 | Subagent | 請使用 Subagents 平行調查問題。 | 將可獨立執行的子工作交給主要 Agent 分派。 |
| 我要保留既有分析，嘗試其他方案 | Fork | `/fork` | 複製對話歷史，另行探索不同解決方向。 |
| 我要同時執行多項程式開發 | Session ＋ Worktree | `git worktree add` | 為各項工作建立獨立工作目錄及分支。 |
| 我要讓 AI 重用以往的技術經驗 | Memory | `/memories` | 管理跨對話記憶使用及生成設定。 |
| 我要暫停工作，日後交給其他 AI | Handoff | 請更新 `handoff.md`。 | 保存工作進度、Git 狀態、驗證結果及下一步。 |
| 我要另一個 AI 獨立驗證開發成果 | New Session ＋ 獨立驗證 | `/new` | 重新閱讀正式需求，必要時關閉 Memory 使用，不直接採信開發者的結論。 |
| 我只是想了解目前工作的某個觀念 | Side Chat | `/side` | 在側邊對話中詢問，不干擾主要工作。 |

---

## 十二、給新手的學習順序

不需要一開始就學會全部功能，建議依下列順序逐步使用。

| 順序 | 學習內容 | 學習目標 |
|---|---|---|
| 01 | Session | 先學會建立、命名、接續及結束對話。 |
| 02 | Handoff ＋ AGENTS.md | 學會保存專案規則、工作進度及驗證結果。 |
| 03 | Subagent | 學會將複雜問題分拆，交給 AI 自動分工。 |
| 04 | Fork | 學會比較不同技術方案。 |
| 05 | Git Worktree | 學會隔離多個開發任務及整合成果。 |
| 06 | Memory | 學會管理跨對話經驗，避免過時資訊干擾。 |

### 核心觀念速查表

| 機制 | 管理的對象 | 一句話記憶 |
|---|---|---|
| Session | 任務 | 不同任務，分開對話 |
| Subagent | 人力分工 | 同一任務，分派工作 |
| Fork | 解決方案 | 相同歷史，不同方向 |
| Worktree | 程式檔案 | 平行開發，隔離目錄 |
| Memory | 工作經驗 | 過去經驗，未來重用 |
| Handoff | 工作進度 | 保存狀態，精確交接 |
| AGENTS.md | 工作規則 | 明確規範，長期遵守 |
| Git | 程式版本 | 保存成果，追蹤變更 |
| Side Chat | 臨時問題 | 側邊提問，不打斷主工作 |

**成熟的 AI 輔助開發，不是同時開啟越多 AI 越好，而是在正確的時機選擇正確的機制。**

尤其是驗證導向的開發流程，可以讓 Subagent 負責研究、Session 負責任務、Worktree 負責實作隔離、Handoff 負責交接，再由獨立 Session 負責驗收，形成一個可管理、可追蹤且可驗證的 AI 工程體系。

---

## 官方參考資料

| 文件 | 主要內容 |
|---|---|
| [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) | 子代理、工作分派及平行執行 |
| [Developer Commands](https://learn.chatgpt.com/docs/developer-commands) | CLI 操作指令 |
| [Git Worktrees（繁體中文）](https://learn.chatgpt.com/zh-Hant/docs/environments/git-worktrees) | 工作樹與程式碼隔離 |
| [Memories](https://learn.chatgpt.com/docs/customization/memories) | 跨對話記憶管理 |
| [Codex Environments](https://learn.chatgpt.com/docs/environments/modes) | Local、Worktree、Cloud 環境 |

### 文件適用性及限制

本文的訂單系統、提示詞、交接範本及學習順序均為教學設計；並未實際執行範例專案或驗證其程式碼。CLI 指令及參考連結沿用原教學，本次僅轉換文件格式，未重新查核官方版本更新或在本機實測。實際支援功能仍以本機 Codex 版本及工作空間設定為準。

原教學中的互動式圖表、功能選擇器及測驗已改為純文字流程圖、決策表、題目及答案解析，便於離線閱讀及納入 Git 版控。
