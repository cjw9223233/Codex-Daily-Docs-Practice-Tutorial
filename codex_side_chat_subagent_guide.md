# Codex Side Chat、Subagent、Fork 與 New Session 使用指南

> 適用對象：Codex 桌面版、CLI、IDE 使用者  
> 文件用途：辨識側邊提問、子代理及多 Session 的功能差異與使用時機。

**核心觀念：「在側邊欄中提問」（Ask in side chat）是 Side Chat 功能，而不是 Subagent（子代理）功能。**

兩者都可以減少主 Session 的上下文干擾，但設計目的、工作分工及結果回傳方式不同。

Side Chat 是與目前對話相關聯的獨立對話，讓使用者在不中斷主要工作的情況下，另外提出問題。Subagent 則是由主要 Agent 派生的子代理，負責執行特定子任務，再將結果交回主要 Agent。

## 目錄

1. Side Chat 與 Subagent 的差異
2. 什麼時機使用「在側邊欄中提問」？
3. 什麼時機使用 Subagent？
4. Side Chat、Subagent、Fork、New Session 完整比較
5. 功能選擇判斷表
6. 對 Context 與用量的影響
7. 建議的日常使用原則
8. 官方參考資料與限制

---

## 一、Side Chat 與 Subagent 的差異

### 1.1 功能架構

**Side Chat：由使用者直接提問。**

```text
                     使用者
                   /        \
                  v          v
            主 Session     Side Chat
            繼續開發        解答疑問
```

由使用者直接提問，另外保留對話內容；不應假設側邊對話的結論會自動回到主對話。

**Subagent：由主要 Agent 分派工作。**

```text
                     Main Agent
                    /          \
                   v            v
              Subagent A     Subagent B
                安全檢查       測試分析
                   \            /
                    v          v
                 Main Agent 統整結果
```

由主要 Agent 分派工作、接收結果及統整結論。

### 1.2 功能比較

| 比較項目 | Side Chat | Subagent |
|---|---|---|
| 中文名稱 | 側邊對話 | 子代理 |
| 啟動者 | 使用者 | 主要 Agent |
| 主要目的 | 臨時提問、理解工作 | 分工執行子任務 |
| 對話上下文 | 與主對話相關聯的獨立對話 | 子代理自己的工作上下文 |
| 是否干擾主對話 | 較少 | 由主要 Agent 協調 |
| 是否自動回傳結論至主對話 | 不應假設會自動回傳 | 由主要 Agent 收集 |
| 是否能平行工作 | 可以，依介面與版本支援情形 | 可以 |
| 是否適合執行複雜任務 | 通常不優先採用 | 適合 |
| CLI 指令 | `/side` | `/subagents`（查看及切換子代理，依版本支援） |

---

## 二、什麼時機使用「在側邊欄中提問」？

假設 Codex 正在開發一套 Python 系統，過程中提出以下技術方案：

> 建議使用 Redis distributed lock 解決 race condition，並以 pytest 建立併發測試。

但你不理解其中的技術名詞。

這時候就很適合使用 Side Chat，而不是在主要 Session 中打斷開發流程。

```text
主 Session：修正訂單折扣競態問題
  1. 分析問題根因
  2. 設計 Redis Lock 機制
  3. 修改程式碼
  4. 執行 pytest 測試
          |
          | 選取不理解的文字，在側邊欄提問
          v
Side Chat：技術觀念教學
  - 什麼是 Race Condition？
  - 為什麼需要 Redis Lock？
  - pytest 如何模擬併發問題？
  - 請以初學者能理解的方式說明。
          |
          v
主 Session 維持原本的工作目標
```

### 2.1 適合 Side Chat 的情境

| 情境 | 提問範例 |
|---|---|
| 學習技術名詞 | 什麼是 Dependency Injection？ |
| 理解程式碼 | 請逐行解釋這段程式。 |
| 理解技術決策 | 為什麼選擇這個架構？ |
| 理解錯誤訊息 | 這個 Exception 代表什麼？ |
| 確認指令風險 | 執行這個 Git 指令有什麼風險？ |
| 初步評估替代方案 | 有沒有更簡單的解決方法？ |
| 補充背景知識 | SDD 與 TDD 有什麼不同？ |

### 2.2 CLI 使用方式

在支援此指令的 Codex CLI 中：

```text
/side 請以初學者能理解的方式說明 Redis Lock。
```

Side Chat 預設可能是暫時性的對話；新版 CLI 在符合設定及歷史保存條件時，也支援重新開啟已保存的側邊對話。實際保存方式應以使用的版本及設定為準。

---

## 三、什麼時機使用 Subagent？

如果目的不是學習或詢問，而是希望 Codex **分派多項工作、平行執行並整合結果**，就應使用 Subagent。

### 3.1 實務提示詞：平行程式碼審查

例如，要求 Codex 審查整套系統：

```text
請使用三個 Subagents 平行執行以下工作：

Agent A：檢查程式碼的資訊安全風險。
Agent B：檢查商業邏輯及潛在 Bug。
Agent C：檢查測試覆蓋率及驗收條件。

所有 Agent 僅進行唯讀分析，不修改程式碼。

等待三個 Agent 完成後，由主要 Agent 統整：
1. 發現的問題。
2. 問題所在的檔案及行號。
3. 風險程度。
4. 建議修正方式。
5. 如何驗證修正結果。
```

### 3.2 工作分派流程

```text
                   Main Agent
           接收需求、拆解任務、分派工作
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Agent A     Agent B     Agent C
          資訊安全     商業邏輯     測試驗證
          獨立分析     獨立分析     獨立分析
             |           |           |
             +-----------+-----------+
                         v
                  Main Agent 統整結果
          去除重複問題、交叉比對、產出審查報告
```

Subagent 可以降低大量中間分析結果對主上下文的干擾，但因為每個子代理都需要使用模型及工具，整體 token 消耗可能高於單一 Agent。

---

## 四、Side Chat、Subagent、Fork、New Session 完整比較

這四個對話及協作功能應與 Worktree 一起理解，才能正確管理專案中的不同工作。

| 功能 | 定位 | 使用時機 |
|---|---|---|
| Side Chat | 臨時諮詢室 | 想了解目前工作中的某個問題 |
| Subagent | 專業工作小組 | 希望分工執行並統整結果 |
| Fork | 平行研究室 | 想保留原對話，探索另一種解法 |
| New Session | 獨立工作室 | 開始另一個工作目標 |
| Worktree | 獨立實作環境 | 避免多個工作同時修改程式而衝突 |

---

## 五、功能選擇判斷表

以下將原本的互動式功能選擇判斷器轉換成 Markdown 靜態決策表，方便離線查閱。

| 你目前想做什麼？ | 建議功能 | 操作方法 | 主要效益 |
|---|---|---|---|
| 我不理解目前 Codex 所說的內容 | Side Chat | 在側邊欄中提問，或使用 `/side` | 不必打斷原本的工作流程 |
| 我希望 AI 同時進行多項分析 | Subagent | 要求主要 Agent 派出多個子代理 | 由主要 Agent 負責分工與統整結果 |
| 我想嘗試另一種技術方案 | Fork | 使用 `/fork` | 保留原始對話，另行探索替代方案 |
| 我要開始另一個開發任務 | New Session | 使用 `/new` | 建立獨立的工作上下文 |
| 我要同時實作兩種不同方案 | Session / Fork + Worktree | 建立不同 Git worktree | 隔離程式碼修改及工作目錄 |
| 我要獨立驗證 AI 的開發成果 | New Session | 另建驗證 Session，視需要關閉 Memory 使用 | 根據原始需求獨立推導預期結果及驗收標準 |

---

## 六、對 Context 與用量的影響

| 功能 | Context 管理效益 | 用量影響 |
|---|---|---|
| Side Chat | 避免臨時問題占用主對話 | 額外提問仍消耗用量 |
| Subagent | 將大量中間分析移出主對話 | 多代理可能增加總用量 |
| Fork | 隔離後續不同研究方向 | 可能繼承大量既有上下文 |
| New Session | 重新建立乾淨上下文 | 需要重新取得必要資訊 |
| Compact | 壓縮目前工作上下文 | 壓縮本身也需要模型處理 |

**減少主對話的 Context 負擔，不代表一定能減少總 token 用量。** 這兩件事情必須分開考量。

另外，Side Chat、Subagent 及 Fork 都不應直接視為檔案隔離機制。如果允許它們修改程式碼，仍應考慮 Git Worktree、修改權限及工作範圍。

---

## 七、建議的日常使用原則

在專案開發過程中，可以記住以下口訣：

- **不懂就 Side Chat。**
- **分工就 Subagent。**
- **探索其他方案就 Fork。**
- **切換任務就 New Session。**
- **平行修改就 Worktree。**
- **任務接續就 Resume。**
- **上下文過長就 Compact。**

其中，Side Chat 特別適合一邊使用 Codex 開發、一邊學習軟體工程的使用者。你可以讓主 Session 專注完成開發任務，而將 Git、程式語法、系統架構等學習問題放在側邊對話中。

---

## 官方參考資料與限制

- [Codex Developer Commands：/side](https://learn.chatgpt.com/docs/developer-commands)
- [OpenAI Subagents 官方教學](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [OpenAI — Mastering remote engineering work from your phone](https://learn.chatgpt.com/blog/mastering-codex-remote-for-engineering)

以上以 Codex 的 Side Chat 功能為準，實際介面、保存方式及支援指令可能依桌面版、CLI、IDE 版本而異。

本文件為前一則教學的 Markdown 格式轉換，未重新查核官方文件的版本更新，也未在使用者的本機環境逐項實測指令。原互動式圖表及判斷器已轉換為文字流程圖與靜態決策表；範例中的技術方案僅供說明功能使用情境，不代表已驗證的程式錯誤根因或修正方案。
