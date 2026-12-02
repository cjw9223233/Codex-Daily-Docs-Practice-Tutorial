# Codex 專案 Session 生命週期與多 Session 協作管理指南

> 適用：Codex CLI、IDE 擴充套件及桌面版使用者  
> 整理日期：2026-12-02  
> 本文件為原教學的 Markdown 版本。圖表與互動判斷器改以文字流程、表格呈現。

在使用 Codex 開發專案時，Session 管理的核心原則是：

> **一個專案可以有多個 Session，但每個 Session 應有一個明確的工作目標與完成條件。**

不要將 Session 當成專案本身，而應將它視為一個具有獨立工作上下文的「任務工作室」。

是否繼續、關閉、封存或建立新的 Session，應根據**任務關聯性、上下文品質、工作完成度及任務之間的相依性**來判斷，而不是單純根據對話長度或經過時間。

## 目錄

1. [Session 的生命週期](#一session-的生命週期)
2. [如何決定 Session 的存廢或繼續](#二如何決定-session-的存廢或繼續)
3. [開啟與關閉 Session 的時機](#三開啟與關閉-session-的時機)
4. [什麼時機應同時開啟多個 Session](#四什麼時機應同時開啟多個-session)
5. [多 Session 最大的風險：工作目錄衝突](#五多-session-最大的風險工作目錄衝突)
6. [Session、Subagent、Fork、Worktree 如何選擇](#六sessionsubagentforkworktree-如何選擇)
7. [實務案例：以軟體開發與驗證專案為例](#七實務案例以軟體開發與驗證專案為例)
8. [建立 Session 管理契約](#八建立-session-管理契約)
9. [多 Session 的交接文件管理](#九多-session-的交接文件管理)
10. [Session 管理決策輔助工具](#十session-管理決策輔助工具)
11. [Session 管理與軟體工程的關係](#十一session-管理與軟體工程的關係)
12. [總結：Session 管理的成熟度](#十二總結session-管理的成熟度)
13. [官方參考資料](#官方參考資料)

---

## 一、Session 的生命週期

| 階段 | 工作內容 | 指令或工具 |
|---|---|---|
| 01 建立 Session | 設定任務目標、工作範圍及驗收標準 | `/new` |
| 02 執行任務 | 分析、實作、測試及修正 | `/status` 查看狀態 |
| 03 維護上下文 | 任務尚未完成，但上下文過長時進行壓縮 | `/compact` |
| 04 暫停與恢復 | 保存工作進度，日後接續原任務 | `handoff.md` ＋ `/resume` |
| 05 完成與結案 | 確認驗收結果，保存正式成果及經驗 | Git ＋ 專案文件 |
| 06 封存 Session | 不再繼續工作，但保留歷史供日後查閱 | Archive |

```text
建立 Session → 執行任務 → 維護上下文
                  ↑            │
                  └─ 恢復 ← 暫停
                  │
                  ↓
             完成與驗收 → 保存成果 → 封存
```

Session 並不一定需要經歷全部階段。簡單任務可能在一次對話內完成；大型任務則可能經歷多次暫停、恢復及上下文壓縮。

---

## 二、如何決定 Session 的存廢或繼續

### 2.1 七種 Session 管理方式

| 管理方式 | 使用時機 | 操作方法 |
|---|---|---|
| Continue 繼續 | 目標不變，前面的分析仍有價值 | 直接繼續對話 |
| Compact 壓縮 | 任務未完成，但上下文累積過多 | `/compact` |
| Resume 恢復 | 先前暫停的任務需要繼續 | `/resume` |
| New 新建 | 目標改變，或希望重新建立乾淨的上下文 | `/new` |
| Fork 分支 | 同一問題需要探索不同解決方案 | `/fork` |
| Archive 封存 | 任務已結束，但歷史具有參考價值 | `/archive` |
| Delete 刪除 | 確定不再需要該對話紀錄 | `/delete` |

OpenAI 官方最佳實踐也建議，每個對話應對應一個具有一致性的工作目標。如果仍在處理同一問題，保留原對話通常更有利；真正出現不同工作方向時，再建立分支。（參考 [Codex Best Practices](https://learn.chatgpt.com/guides/best-practices)。）

### 2.2 Session 存廢決策流程圖

```text
準備進行下一步工作
│
├─ 原任務已完成？
│  └─ 是 → 驗收及保存成果 → Archive → 如有新任務則 New
│
└─ 否：下一步是否為相同目標？
   │
   ├─ 否 → 保存原工作狀態 → 保留原 Session → New
   │
   └─ 是：需要探索不同方案？
      │
      ├─ 是 → Fork（必要時搭配 Worktree）
      │
      └─ 否：上下文是否仍然有效？
         │
         ├─ 有效，但內容過長 → 保存重要資訊 → Compact
         ├─ 已混亂或過時 → Handoff ＋ New
         └─ 清楚且有效 → Continue（若已退出則 Resume）
```

### 2.3 哪些跡象表示原 Session 不宜繼續？

| 觀察到的現象 | 可能原因 | 建議處理 |
|---|---|---|
| AI 開始忘記重要需求 | 上下文過長 | 保存需求及進度後壓縮 |
| 反覆詢問已回答的問題 | 重要資訊未保留 | 補充正式文件 |
| 重複嘗試已失敗的方法 | 無效歷史干擾 | 保存已排除方法，建立新 Session |
| 一直堅持已證明錯誤的假設 | 先前分析造成偏誤 | 建立獨立 Session 重新分析 |
| 專案架構已大幅改變 | 舊上下文過時 | 根據現況建立新 Session |
| 正在處理多個不相關的需求 | 任務範圍混亂 | 拆分成多個 Session |
| 已經達成所有驗收條件 | 原任務已完成 | 結案、封存 |

**內容過多適合 Compact；內容錯亂或過時適合 New。** 兩者不應混為一談。

---

## 三、開啟與關閉 Session 的時機

### 3.1 以任務為單位，而不是以日期為單位

假設一個專案需要五天完成：

**不建議：每天固定開一個 Session**

| 週一 | 週二 | 週三 | 週四 | 週五 |
|---|---|---|---|---|
| Session 1 | Session 2 | Session 3 | Session 4 | Session 5 |

可能將同一任務的分析、修改及測試任意切斷。

**建議：按照工作目標建立 Session**

| Session | 週一 | 週二 | 週三 | 週四 | 週五 |
|---|:---:|:---:|:---:|:---:|:---:|
| A：需求分析 | ● | ● | | | |
| B：功能開發 | | | ● | ● | |
| C：驗收 | | | | | ● |

同一個任務可以跨越數天，沒有必要每天重新建立對話。

### 3.2 日常工作情境速查

| 情境 | 是否建立新 Session | 原 Session 如何處理 |
|---|---|---|
| 上午開發，午休後繼續 | 否 | 保留 |
| 今天未做完，明天繼續 | 否 | 保存進度後退出 |
| 同一個 Bug 已經排查三天 | 不一定 | 保留有效分析，必要時壓縮 |
| Bug 已修正，開始其他功能 | 是 | 驗收後封存 |
| 開發途中收到緊急修正需求 | 是 | 原任務暫停並保存進度 |
| 想比較兩種架構方案 | Fork 或新建 | 保留原對話 |
| 完成功能後進行獨立驗證 | 是 | 原開發成果保留 |
| 專案改版後重新處理相似問題 | 通常是 | 舊 Session 作為歷史參考 |
| 隔了數週才恢復專案 | 視現況 | 先確認程式碼與需求是否已變更 |

### 3.3 關閉 Session 不等於刪除 Session

這三種操作要明確區分：

| 操作 | 使用時機 | 結果 |
|---|---|---|
| Exit 退出 | 暫時離開工作 | 保留已保存的對話，日後可以恢復 |
| Archive 封存 | 任務結案 | 移出一般對話清單，保留歷史紀錄 |
| Delete 刪除 | 不再需要紀錄 | 永久刪除相關對話紀錄，不宜作為日常操作 |

CLI 支援情形以本機版本為準（參考 [CLI Reference](https://learn.chatgpt.com/docs/cli/reference) 及 [Developer Commands](https://learn.chatgpt.com/docs/developer-commands)）：

```bash
# 接續目前目錄最近一次工作
codex resume --last

# 接續指定任務
codex resume "order-api-development"

# 封存指定任務
codex archive "order-api-development"

# 恢復封存的任務
codex unarchive "order-api-development"
```

建議採取「**未完成就保留，已完成就封存，確定無價值才刪除**」的原則。

特別注意：如果使用 Codex 管理的 Git worktree，封存對話可能觸發工作樹清理。因此，封存前應先確認修改已提交、合併或妥善保存，不要將對話封存當作程式碼備份。

---

## 四、什麼時機應同時開啟多個 Session

同時開啟多個 Session，相當於安排多位 AI 工程師共同參與專案。

但不是所有工作都適合平行處理。首先要判斷任務間的相依性，以及是否會修改相同的檔案。

### 4.1 四種工作關係

#### 情境 A：循序作業（Sequential）

```text
需求分析 → 功能實作 → 測試驗收
```

後一項依賴前一項成果，應依順序執行；可以使用同一或不同 Session。

#### 情境 B：平行作業（Parallel）

```text
             共同需求與介面契約
                       │
         ┌─────────────┼─────────────┐
         ↓             ↓             ↓
   A：前端開發    B：後端開發    C：測試設計
         │             │             │
         └─────────────┼─────────────┘
                       ↓
                  整合與驗證
```

任務邊界清楚、相依契約已確立，可以同時執行。

#### 情境 C：競爭方案（Alternative）

```text
                同一個技術問題
                       │
              ┌────────┴────────┐
              ↓                 ↓
       Session A：方案一   Session B：方案二
         修正現有架構         重新設計架構
              │                 │
              └────────┬────────┘
                       ↓
              比較結果，選擇最佳方案
```

使用 Fork 搭配獨立工作樹，避免兩種實作互相覆蓋。

#### 情境 D：獨立審查（Independent Review）

```text
Session A：實作程式及測試    Session B：獨立推導驗收標準
                │                         │
                └───────────┬─────────────┘
                            ↓
                   根據實際成果獨立驗收
```

實作與測試設計可以平行；最終驗收須等待可供驗證的版本完成。

### 4.2 多 Session 使用時機

| 工作情境 | 建議 Session 數量 | 是否適合平行 |
|---|---:|---|
| 單一簡單 Bug 修正 | 1 | 否 |
| 複雜 Bug，根因尚不清楚 | 1～3 | 可平行調查 |
| 前後端同時開發 | 2～3 | 是，須先確立介面 |
| 功能開發與測試案例設計 | 2 | 是 |
| 功能開發與最終驗收 | 2 | 部分平行 |
| 比較不同技術架構 | 2～3 | 是 |
| 文件撰寫與程式開發 | 2 | 視文件是否依賴實作結果 |
| 多位 AI 同時修改同一支程式 | 1，或使用獨立工作樹 | 不宜共用工作目錄 |
| 多個不相關的緊急修正 | 每項任務各自建立 | 是 |

以上數量是管理建議，不是 Codex 官方的並行上限。對於初學者，建議先從兩至三個 Session 開始，避免管理成本超過平行作業帶來的效益。

---

## 五、多 Session 最大的風險：工作目錄衝突

許多人容易誤以為，建立新的 Session 就代表建立了獨立的程式開發環境。

事實上，**Session 隔離的是對話上下文，Git worktree 隔離的是實際工作目錄。**

### 5.1 錯誤做法：共用相同工作目錄

```text
Session A：修改折扣邏輯    Session B：修改快取邏輯
             │                     │
             └──────────┬──────────┘
                        ↓
                    my-project/
                 src/order_service.py
                        ↓
       修改覆蓋、測試結果不一致、工作衝突
```

兩個 Session 並不一定知道另一個 Session 正在做什麼，也不會自動協調修改順序。

### 5.2 正確做法：使用 Git Worktree

```text
               共用 Git Repository
                 基礎版本 main
                        │
           ┌────────────┴────────────┐
           ↓                         ↓
       Session A                 Session B
     project-discount/           project-cache/
     feature/discount            feature/cache
     獨立修改及測試              獨立修改及測試
           │                         │
           └────────────┬────────────┘
                        ↓
                    整合 Session
          檢查差異、解決衝突、整合測試
```

Codex 官方支援 Git worktree，目的之一就是讓多個工作能夠平行執行，而不互相干擾目前的本機工作目錄。參考 [Codex Git Worktrees](https://learn.chatgpt.com/zh-Hant/docs/environments/git-worktrees)。

### 5.3 在 Git Bash 實際操作

假設目前位於已使用 Git 管理的專案根目錄，且 `main` 是已確認的基礎版本。

先確認專案狀態：

```bash
git status
git branch
git worktree list
```

建立兩個獨立工作目錄：

```bash
git worktree add -b feature/discount ../project-discount main

git worktree add -b feature/cache ../project-cache main
```

終端機 A（從原專案根目錄開始）：

```bash
cd ../project-discount
codex
```

終端機 B（從原專案根目錄開始）：

```bash
cd ../project-cache
codex
```

檢查目前工作樹：

```bash
git worktree list
```

新版 Codex CLI 也支援從指定 Session 建立 worktree 分支對話（以本機版本為準）：

```bash
codex fork SESSION_ID --worktree
```

該指令需要明確的 Session ID，且須在本機執行。桌面版則可以在建立新對話時選擇 Worktree 環境。

### 5.4 隔離工作目錄還不夠

即使使用不同 worktree，仍可能共用其他外部資源。

| 共用資源 | 可能發生的問題 |
|---|---|
| 資料庫 | 同時修改或刪除測試資料 |
| API 服務 | 相互干擾測試結果 |
| Docker Container | 容器名稱或網路衝突 |
| TCP Port | 同時啟動服務失敗 |
| Redis Cache | 測試資料互相污染 |
| 外部測試環境 | 測試操作相互影響 |

因此，大型專案除了隔離工作目錄，也應視需要隔離測試資料庫、容器、連接埠及其他資源。

---

## 六、Session、Subagent、Fork、Worktree 如何選擇

| 機制 | 主要用途 | 特性 |
|---|---|---|
| Session | 管理獨立工作任務 | 獨立對話上下文 |
| Subagent | 將子任務交給其他 AI 執行 | 主 Agent 協調工作及結果 |
| Fork | 探索不同解決方向 | 繼承原對話歷史 |
| Worktree | 隔離程式碼修改 | 獨立工作目錄 |
| Memory | 跨 Session 重用經驗 | 可能影響不同對話 |
| Handoff | 明確傳遞工作成果及狀態 | 可人工管理及驗證 |

### 選擇原則

| 我想做什麼？ | 優先使用 |
|---|---|
| 請 AI 幫忙搜尋相關程式碼 | Subagent |
| 同時調查三個可能的錯誤原因 | Subagent 或多 Session |
| 同一問題嘗試兩種解法 | Fork |
| 同時開發不同功能 | Session ＋ Worktree |
| 由另一位 AI 獨立驗證成果 | 新 Session |
| 把今天的工作交給明天 | Handoff ＋ Resume |
| 讓另一個 AI 接手未完成工作 | Handoff ＋ New Session |

如果是同一項任務，只是需要將部分分析工作分出去，通常可以優先使用 Subagent，由主要 Agent 負責整合結果，減少人工管理多個 Session 的負擔。

---

## 七、實務案例：以軟體開發與驗證專案為例

假設現在要開發一套訂單管理系統，並確保 AI 所產出的程式碼可以被獨立驗證。

### 7.1 建議的 Session 分工架構

```text
Session 00｜專案管理
  需求、任務拆分、介面契約、完成條件
                    │
                    ↓
Session 01｜需求與規格設計
  specification.md、驗收標準
                    │
     ┌──────────────┼──────────────┐
     ↓              ↓              ↓
Session 02     Session 03     Session 04
後端開發        前端開發        測試設計
Worktree A     Worktree B     Worktree C
     │              │              │
     └──────────────┼──────────────┘
                    ↓
Session 05｜整合測試
  合併成果、解決衝突、Integration Test
                    │
                    ↓
Session 06｜獨立驗證
  依原始需求重新推導預期結果、執行驗收
                    │
                    ↓
專案結案
  正式交付、Git Commit、驗證報告、Session 封存
```

### 7.2 專案進度與 Session 生命週期

五天專案工作排程示意：

| Session | Day 1 | Day 2 | Day 3 | Day 4 | Day 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| S00 專案管理 | ● | ● | ● | ● | ● |
| S01 需求規格 | ● | | | | |
| S02 後端開發 | | ● | ● | | |
| S03 前端開發 | | ● | ● | | |
| S04 測試設計 | | ● | ● | | |
| S05 整合測試 | | | | ● | |
| S06 獨立驗證 | | | | | ● |

在此架構中，總共建立七個 Session，但不代表七個 Session 必須同時運作。

只有具備平行條件的任務才同時執行。完成的 Session 可以封存，等待前置成果的 Session 可以暫停。

### 7.3 不同 Session 的 Memory 設定

延續前面介紹的跨對話記憶管理，建議依角色調整。

| Session 角色 | Use Memories | Generate Memories |
|---|:---:|:---:|
| 專案管理 | 開啟 | 開啟 |
| 需求分析 | 視需要 | 開啟 |
| 功能開發 | 開啟 | 開啟 |
| 除錯與技術研究 | 開啟 | 開啟 |
| 整合測試 | 視需要 | 開啟 |
| 獨立驗證 | 關閉 | 建議關閉 |
| 公司機敏資料處理 | 關閉 | 關閉 |

獨立驗證 Session 應從原始需求推導預期結果，而非直接相信開發 Session 宣稱的測試結果。

關閉 Memory 有助於降低舊經驗及錯誤結論的干擾，但仍必須控制驗證者可取得的資料，才能提高驗證的獨立性。

---

## 八、建立 Session 管理契約

如果希望 Codex 以較有紀律的方式工作，可以在專案根目錄的 `AGENTS.md` 加入以下規則。

```markdown
## Session Management

### 1. 任務開始

每個 Session 必須具備：

- 明確的任務目標。
- 工作範圍。
- 預期交付成果。
- 驗收標準。
- 允許修改的檔案。
- 不可修改的檔案。
- 前置任務及相依條件。

### 2. 任務執行

- 不自行擴大任務範圍。
- 不處理與目前目標無關的問題。
- 重要技術決策應保存至正式文件。
- 發現其他問題時，列入待辦事項。
- 不覆蓋其他 Session 或使用者的修改。

### 3. Session 切換

遇到下列情形時，提出切換建議：

- 目前任務已完成。
- 新需求與原目標無關。
- 上下文已累積大量無效資訊。
- 需要探索另一個技術方案。
- 需要進行獨立驗證。

切換前應保存必要的工作狀態。

### 4. 平行作業

- 不同 Session 應具有明確的任務邊界。
- 平行修改程式時使用獨立 Git worktree。
- 任務相依條件尚未滿足時，不得假設已完成。
- 不得擅自修改其他 Session 負責的檔案。
- 交付前應檢查 Git 差異及整合風險。

### 5. 暫停工作

尚未完成的任務應保存：

- 目前工作狀態。
- 已完成及未完成事項。
- Git branch 與 HEAD commit。
- 已修改檔案。
- 測試結果。
- 失敗過的方法。
- 下一步工作。

必要時更新專屬的 handoff 文件。

### 6. 任務結案

結案前必須確認：

- 任務目標已達成。
- 必要測試已執行。
- 驗收條件已確認。
- 未解問題及風險已記錄。
- 程式碼及正式文件已保存。
- 可重複使用的經驗已整理。

不得將未驗證的事項宣稱為已完成。
```

這是專案管理規則，而不是 Codex 原生的強制執行機制。如果需要真正強制限制檔案修改範圍，仍應搭配權限、隔離工作目錄及自動化檢查。

---

## 九、多 Session 的交接文件管理

當專案只有一個進行中的任務，可以使用單一 `handoff.md`。

但當多個 Session 同時工作時，就不建議所有 Session 更新同一份交接檔案，否則可能發生文件覆蓋。

建議改用以下架構：

```text
my-project/
├── AGENTS.md
├── README.md
├── docs/
│   ├── specification.md
│   ├── architecture.md
│   ├── decisions/
│   └── sessions/
│       ├── SESSION_INDEX.md
│       ├── S001-requirements.md
│       ├── S002-backend.md
│       ├── S003-frontend.md
│       ├── S004-test-design.md
│       ├── S005-integration.md
│       └── S006-verification.md
├── src/
└── tests/
```

其中 `SESSION_INDEX.md` 相當於專案的 Session 管理總表，由專案管理者或指定的管理 Session 統一維護。

### 9.1 Session 管理總表示意

**Session Management Dashboard**（可直接作為 `SESSION_INDEX.md` 的初始內容）

| 任務總數 | 已完成 | 進行中 | 待執行 |
|---:|---:|---:|---:|
| 6 | 1 | 3 | 2 |

| Session | 任務 | 狀態 | 相依 |
|---|---|---|---|
| S001 | 需求規格 | 已完成 | 無 |
| S002 | 後端開發 | 進行中 | S001 |
| S003 | 前端開發 | 進行中 | S001 |
| S004 | 測試設計 | 進行中 | S001 |
| S005 | 整合測試 | 待執行 | S002–04 |
| S006 | 獨立驗證 | 待執行 | S005 |

以上為示意資料，是自行設計的專案管理方式，並非 Codex 原生 Dashboard。總表列出六個執行任務，未將 S00 專案管理角色計入任務總數。

### 9.2 單一 Session 的工作紀錄範本

```markdown
# S002：後端 API 開發

## 基本資料

- Session Name：order-backend-development
- Session ID：
- Status：In Progress
- Git Branch：feature/backend
- Working Directory：../project-backend
- Base Commit：
- Last Updated：YYYY-MM-DD HH:MM

## 任務目標

完成訂單 API 開發及相關單元測試。

## 前置相依任務

- S001：需求規格設計（已完成）

## 允許修改範圍

- backend/
- tests/backend/

## 驗收條件

- API 行為符合 specification.md。
- 單元測試通過。
- 錯誤處理符合規格。

## 已完成

- [x] API 路由設計
- [x] 訂單資料結構

## 尚未完成

- [ ] 折扣計算
- [ ] 例外處理測試

## 下一步

實作折扣計算，並建立重現測試。

## 驗證紀錄

- 已執行指令：
- 預期結果：
- 實際結果：
- 未驗證事項：

## 交付及整合方式

- Commit：
- 合併目標：
- 需要通知的 Session：S005

## 技術決策及注意事項

- 已確認的事實：
- 尚未確認的假設：
- 已排除的方法：
- 潛在風險：
```

---

## 十、Session 管理決策輔助工具

可以根據目前的工作狀態，判斷應該繼續、恢復、建立新對話或進行平行作業。

### 10.1 Session 管理判斷器（Markdown 版）

依序回答下列五個問題：

| 問題 | 選項 |
|---|---|
| 1. 原任務是否已經完成？ | 尚未完成／已完成 |
| 2. 下一步是否仍為原任務的目標？ | 相同目標／不同目標 |
| 3. 目前上下文品質如何？ | 清楚且有效／仍有效但內容過長／混亂、錯誤或過時 |
| 4. 是否有平行工作的需求？ | 不需要／有可獨立執行的任務／想嘗試不同解決方案 |
| 5. 原 Session 是否已暫停或退出？ | 仍在使用／已暫停 |

### 10.2 判斷結果

由上而下比對，選擇第一個符合的條件。

| 優先順序 | 判斷條件 | 建議操作 | 說明 |
|---:|---|---|---|
| 1 | 原任務已完成 | Archive ＋ New | 確認驗收及保存工作成果，再封存；如有新任務則另建對話 |
| 2 | 下一步為不同目標 | Handoff ＋ New | 保存原任務狀態，另建 Session；原任務可日後恢復 |
| 3 | 需要探索另一種解法 | Fork ＋ Worktree | 保留原分析；兩個方案都要修改程式時，使用獨立工作目錄 |
| 4 | 有可獨立執行的任務 | New ＋ Worktree | 另建 Session 平行執行；若兩邊都修改程式，隔離工作目錄 |
| 5 | 上下文混亂或過時 | Handoff ＋ New | 僅保存已驗證的結論，重新建立乾淨上下文 |
| 6 | 上下文仍有效但過長 | Compact；若已退出則 Resume ＋ Compact | 保存重要資訊，再壓縮過長的上下文 |
| 7 | 原 Session 已暫停或退出 | Resume | 恢復原工作，確認專案狀態與交接資訊相符 |
| 8 | 任務未完成，目標不變，上下文仍有效 | Continue | 直接繼續原 Session |

若要探索其他方案但原上下文已混亂，宜優先保存可靠結論後建立乾淨的新 Session，而不是複製錯誤歷史。

---

## 十一、Session 管理與軟體工程的關係

這些 Session 管理方式，其實可以與既有的軟體工程管理方法結合。

| 軟體工程概念 | Codex Session 管理應用 |
|---|---|
| WBS 工作分解結構 | 將專案拆分成具有明確成果的 Session |
| Separation of Concerns 關注點分離 | 不同 Session 負責不同工作 |
| Task Dependency 任務相依性 | 決定工作能否平行執行 |
| SDD 規格驅動開發 | 所有 Session 共用正式需求及規格 |
| TDD 測試驅動開發 | 先建立預期行為與測試，再進行實作 |
| Git 版本控制 | 保存各 Session 的程式修改 |
| CI/CD | 自動整合及驗證各 Session 成果 |
| Independent Verification 獨立驗證 | 由新的 Session 獨立檢查產出 |
| Context Engineering 上下文工程 | 管理每個 Session 所需的工作資訊 |
| Knowledge Management 知識管理 | 使用 AGENTS.md、Memory、Handoff 及正式文件 |

因此，管理 Session 的本質不只是 AI 操作技巧，而是將專案管理、軟體工程及知識管理的觀念，應用到 AI Agent 開發流程中。

---

## 十二、總結：Session 管理的成熟度

| 成熟度 | 管理模式 | 說明 |
|---|---|---|
| Level 1 | 單一對話 | 整個專案都使用同一個 Session |
| Level 2 | 任務導向 | 不同工作目標使用不同 Session |
| Level 3 | 可交接 | 使用 AGENTS.md、Handoff、Git 保存工作知識 |
| Level 4 | 平行協作 | 使用多 Session、Subagent、Worktree，隔離工作 |
| Level 5 | 可驗證的 AI 工程流程 | 具備需求契約、工作分解、平行實作、獨立驗證及自動化測試 |

### 最終操作速查表

| 判斷條件 | 操作 |
|---|---|
| 同一任務，前文仍有用 | Continue |
| 同一任務，對話過長 | Compact |
| 同一任務，先前暫停 | Resume |
| 同一任務，上下文已混亂 | Handoff ＋ New |
| 同一問題，不同解決方向 | Fork |
| 不同工作目標 | New |
| 多個任務可以獨立進行 | Multi-session |
| 多個 Session 同時修改程式 | Worktree |
| 需要獨立驗證成果 | New ＋ 關閉 Memory 使用 |
| 任務已完成 | Archive |
| 確定不需要歷史紀錄 | Delete |

**建議最終採用「一個專案、多個任務、每個任務有明確 Session、正式文件共享知識、工作樹隔離修改、獨立 Session 驗證成果」的管理架構。**

如此一來，Session 不再是必須永久保存的知識容器，而是可以建立、暫停、恢復、替換及結案的工作單元。

---

## 官方參考資料

- [Codex Best Practices](https://learn.chatgpt.com/guides/best-practices)
- [Codex CLI Reference](https://learn.chatgpt.com/docs/cli/reference)
- [Codex Developer Commands](https://learn.chatgpt.com/docs/developer-commands)
- [Codex Git Worktrees（繁體中文）](https://learn.chatgpt.com/zh-Hant/docs/environments/git-worktrees)
- [Codex Environments](https://learn.chatgpt.com/docs/environments/modes)

### 適用性及限制

本文中的 Session 分工架構、管理契約、命名規則、Dashboard 及成熟度模型，為建議性的專案管理方法，並非 Codex 官方強制標準。CLI 指令已於原教學參考官方文件，但未在您的本機版本逐項實測。本次為 Markdown 文件轉換，未重新查核官方文件的版本更新。

可在本機確認版本及支援的功能：

```bash
codex --version
codex --help
codex resume --help
codex fork --help
```

互動指令請在 Codex 中輸入 `/` 確認。本文件不會實際操作 Session、Git 工作樹或 Memory 設定。
