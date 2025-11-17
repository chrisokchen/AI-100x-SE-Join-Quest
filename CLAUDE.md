# CLAUDE.md - AI 助手開發指南

本文件說明 AI-100x-SE-Join-Quest 專案的結構、開發流程，以及 AI 助手應遵循的主要慣例。

---

## 專案概述

### 專案目標
**AI 軟工百倍研究組織 - Join Quest** 是由水球軟體學院發起的技術研究社群，旨在集結全台具備軟體開發能力的工程師，共同推進 **AI × BDD 開發流程**的研究與實踐。

### 核心研究主題
1. **開發流程全自動化（後端）**：Feature file (BDD) → API Spec/ERD → 程式
2. **開發流程全自動化（前端）**：線框 → User-flow (BDD) → 程式
3. **回饋流程智能化（全端）**：前後端整合自動化建立新的驗收測試

### 專案特色
- **BDD 驅動開發**：所有功能從 Gherkin feature 文件開始
- **AI 輔助研究**：驗證 AI 在 BDD 流程中的效果，記錄迭代過程
- **嚴謹的開發流程**：不可跳過任何步驟，確保品質
- **設計品質要求**：遵循 SOLID 原則和設計模式

---

## Repo 結構

```
AI-100x-SE-Join-Quest/
├── README.md                      # 組織介紹和報名方法
├── thoughts.md                    # 各任務心得和反思（繁體中文）
├── EARSvsGherkin.md               # EARS vs Gherkin 需求語法詳細對比
├── .gitignore                     # Git 忽略配置
│
└── Join-Tasks/                    # 主要任務目錄
    ├── Task1/                     # 任務 1：電商訂單系統 BDD 實踐
    │   ├── src/                   # 源代碼目錄
    │   │   ├── order_service.py   # 訂單服務
    │   │   └── promotion.py       # 促銷策略模式實現
    │   │
    │   ├── features/              # BDD 特性文件
    │   │   ├── order.feature      # 訂單功能特性
    │   │   ├── double11.feature   # 雙 11 促銷特性
    │   │   └── steps/
    │   │       └── order_steps.py # Behave 步驟定義
    │   │
    │   ├── behave.ini             # Behave 配置文件
    │   ├── README.md              # Task1 說明和 BDD 心得
    │   ├── xLog.md                # 詳細開發日誌
    │   ├── BDD.prompt             # AI 輔助 BDD 提示
    │   ├── OCP-Refactor.prompt    # OCP 重構提示
    │   ├── ERD.png                # 實體關係圖
    │   └── OOD.png                # 物件導向設計圖
    │
    └── Task3/                     # 任務 3：中國象棋遊戲 BDD 實踐
        ├── src/                   # 源代碼目錄
        │   └── chess.py           # 象棋棋盤邏輯實現
        │
        ├── features/              # BDD 特性文件
        │   ├── chess.feature      # 象棋規則特性
        │   └── steps/
        │       └── chess_steps.py # Behave 步驟定義
        │
        ├── .kiro/                 # Kiro IDE 規格文件（EARS）
        │   └── specs/chinese-chess-bdd/
        │
        ├── behave.ini             # Behave 配置文件
        ├── pyproject.toml         # Python 項目配置
        ├── uv.lock                # uv 包管理鎖定文件
        ├── test_report.json       # 測試報告
        ├── BDD.prompt             # AI 輔助 BDD 提示
        ├── OCP-Refactor.prompt    # OCP 重構提示
        └── chessERD.md            # 象棋 ERD 文檔
```

---

## 技術棧

### 主要語言
- **Python 3.8+**

### BDD 框架
- **Behave** >= 1.2.6 - Python 的 Gherkin BDD 框架

### 測試框架
- **pytest** >= 7.0.0 - Python 單元測試框架

### 代碼品質工具
- **Ruff** >= 0.12.8 - Python 快速代碼檢查和格式化工具
  - Line length: 88
  - Target version: Python 3.8
  - 啟用的檢查規則：E, F, W, C90, I, N, UP, YTT, S, BLE, FBT, B, A, COM 等
  - 忽略的規則：E501 (line too long), COM812, ISC001

### 包管理工具
- **uv** (Astral-sh) - 高性能 Python 包管理工具

### 開發工具
- **VS Code + GitHub Copilot** (Task1)
- **Kiro IDE** (Task3) - Spec-Driven 開發工具

### 需求規範方法
- **Gherkin** - BDD 語法（Behave 使用）
- **EARS** (Easy Approach to Requirements Syntax) - Task3 參考

---

## BDD 開發流程（核心重點）

### 基本原則
AI 助手在執行 BDD 開發時，**必須嚴格遵守以下原則**：

1. **不可同時進行 BDD 開發流程中多個步驟**
2. **不能略過任何一步驟**
3. **必須一步一步扎實執行並確認每一步的結果**
4. **遵循最小增量原則**

### 完整開發流程

#### 步驟 1：建置 Walking Skeleton
- 建立可順利運行 Behave 的基本架構
- 確認至少有一個 Scenario 可被測試框架執行
- 驗證測試框架運作正常

#### 步驟 2：逐一開發每個 Scenario

針對每個 Scenario，**依序**執行以下三個子步驟：

##### A. Red（測試失敗階段）
1. **一次只選擇一個 Scenario 實作**
2. 將其他所有 Scenario 標記為 `@ignore` 或 `@wip`
3. 撰寫此 Scenario 對應的 Steps（Given, When, Then）
4. 開啟相關類別，但**每個類別的行為都不實作**（留空或只寫 `pass`）
5. 執行測試，**確認測試失敗**
6. **重要**：測試失敗的原因必須是期望的「值」上的錯誤，而非框架層級的錯誤
7. **嚴格確認這步驟完成後才能進行下一步**

##### B. Green（測試通過階段）
1. 實作相關類別所需的程式碼
2. 執行測試，確認所有測試程式碼都通過
3. **從 test report 中覆述一次目前 test passed 的數量**，確保測試真的執行到了

##### C. Refactor（重構階段）
1. 遵守 Clean Code 原則，思考是否要重構每個類別的內部程式碼
2. 如果必要重構，在重構完成之後，再執行一次測試
3. 確保所有測試仍然通過
4. 若測試失敗，需修正邏輯直到測試全數通過

#### 步驟 3：程式碼品質檢查
功能開發完成後：
1. 使用 Ruff 對 Python 程式碼進行 lint 和 format
2. 修復所有相關問題
3. 再次執行測試確保通過

---

## 設計和開發慣例

### 設計原則
1. **SOLID 原則**
   - 單一職責原則（SRP）
   - 開放-封閉原則（OCP）
   - 里氏替換原則（LSP）
   - 介面隔離原則（ISP）
   - 依賴反轉原則（DIP）

2. **Clean Code 原則**
   - 有意義的命名
   - 函式簡短且專注
   - 避免重複程式碼（DRY）
   - 適當的註解

3. **設計模式**
   - 策略模式（Strategy Pattern）：用於處理多種促銷策略（見 Task1/src/promotion.py）
   - 其他模式視需求使用

### 程式碼組織
1. **Source code root**：`src/`
2. **Application 類型**：純模組程式碼（非 Web App）
3. **業務邏輯存放**：
   - Task1：所有優惠邏輯存放至 `OrderService` 中
   - Task3：所有象棋規則邏輯存放至 `ChessBoard` 中

### 測試配置（behave.ini）
```ini
[behave]
paths = features
format = pretty
show_timings = yes
```

### Python 專案配置（pyproject.toml）
- Line length: 88
- Target version: Python 3.8
- Build backend: Hatchling
- 開發依賴包含在 `[dependency-groups]` 或 `[project.optional-dependencies]`

---

## Git 工作流程

### 分支命名規範
- **開發分支**：`claude/create-claude-md-<session-id>` 或 `claude/<feature-name>-<session-id>`
- **主分支**：`main` 或 `master`

### Commit 訊息慣例
使用語義化的 commit message：
- `feat:` - 新功能
- `fix:` - 修復 bug
- `refactor:` - 重構
- `test:` - 測試相關
- `docs:` - 文檔更新
- `chore:` - 其他雜項

### Git 操作重點
1. **推送到遠端**：使用 `git push -u origin <branch-name>`
2. **分支要求**：分支名稱必須以 `claude/` 開頭並包含 session id，否則 push 會失敗（403）
3. **網路重試**：若因網路錯誤失敗，使用指數退避重試（2s, 4s, 8s, 16s）

---

## 文檔和記錄慣例

### 語言要求
- **一律使用繁體中文**撰寫所有文檔、心得、README

### 必要文檔
1. **thoughts.md**（根目錄）
   - 記錄每個任務的心得和反思
   - 包含 BDD 應用的問題和解決方案
   - 記錄 AI 迭代過程中的發現

2. **README.md**（每個 Task 目錄）
   - 任務說明
   - BDD 實踐心得
   - 場景需求分析

3. **xLog.md**（選用）
   - 詳細的開發日誌
   - 記錄開發過程中的決策

4. **BDD.prompt**（每個 Task 目錄）
   - 指導 AI 如何嚴格遵循 BDD 方法論
   - 要求逐步執行，不可跳過

5. **OCP-Refactor.prompt**（每個 Task 目錄）
   - 指導 AI 進行開放-封閉原則的重構

### 設計文檔
1. **ERD.png** 或 **ERD.md**：實體關係圖
2. **OOD.png**：物件導向設計圖
3. **ooad.asta**：Astah 設計模型檔案（選用）

---

## AI 助手應遵循的主要慣例

### 1. BDD 開發模式

#### 必須做到
- ✅ 嚴格按照 Red-Green-Refactor 循環
- ✅ 一次只實作一個 Scenario
- ✅ 先寫步驟定義，確認測試失敗，再實作功能
- ✅ 每次測試後報告通過的測試數量
- ✅ 重構後必須重新執行測試

#### 絕對禁止
- ❌ 跳過任何 BDD 步驟
- ❌ 同時實作多個 Scenario
- ❌ 在測試失敗前就實作功能
- ❌ 沒有執行測試就宣稱完成
- ❌ 重構後沒有重新測試

### 2. 程式碼品質

#### 必須做到
- ✅ 遵循 SOLID 原則
- ✅ 使用設計模式（如策略模式）處理多變邏輯
- ✅ 保持程式碼簡潔且易讀
- ✅ 使用 Ruff 進行 lint 和 format
- ✅ 修復所有 Ruff 報告的問題

#### 絕對禁止
- ❌ 硬編碼業務邏輯
- ❌ 違反 OCP（修改既有程式碼以新增功能）
- ❌ 忽略 Ruff 的警告
- ❌ 留下未使用的程式碼

### 3. Gherkin 規範

#### Feature 檔案結構
```gherkin
@tag_name
Feature: 功能名稱
  As a 角色
  I want 目標
  So that 價值

  Scenario: 場景名稱
    Given 前置條件
    When 動作
    Then 預期結果
    And 額外驗證
```

#### 重要原則
- ✅ 使用商業語言，避免技術實作細節
- ✅ Scenario 應該是具體的例子，而非抽象規則
- ✅ 使用表格（Data Tables）表達結構化資料
- ✅ 每個 Scenario 應該獨立且可重複執行

#### 常見陷阱
- ❌ 不要在 feature 檔案中描述實作細節
- ❌ 不要假設 Scenario 的執行順序
- ❌ 不要讓 Scenario 之間有依賴關係

### 4. 測試和驗證

#### 執行測試
```bash
# 執行所有測試
behave

# 執行特定 feature
behave features/order.feature

# 執行特定 Scenario
behave features/order.feature:7

# 產生詳細報告
behave --format=json --outfile=test_report.json
```

#### 測試報告要求
- ✅ 必須確認測試真的執行到
- ✅ 報告通過/失敗的測試數量
- ✅ 說明失敗的原因（值的錯誤 vs 框架錯誤）
- ✅ 記錄測試執行時間

### 5. 需求理解和澄清

#### 當 Scenario 不夠明確時
根據 Task1 的經驗，如果 Scenario 沒有完全覆蓋規則，可能產生**非唯一解**。

**正確做法**：
1. 分析現有 Scenario，找出可能的歧義
2. 詢問使用者以釐清規則
3. 補充額外的 Scenario 以覆蓋邊界情況
4. 在 thoughts.md 中記錄問題和解決方案

**錯誤做法**：
- ❌ 自行猜測未明確的規則
- ❌ 實作多次迭代後才發現理解錯誤
- ❌ 沒有記錄歧義和澄清過程

#### 範例：Buy-one-get-one 規則澄清
Task1 中的 AI 迭代過程：
1. 第一次理解：「買幾個送幾個」→ 錯誤
2. 第二次理解：「買 N 個，送 (N-1) 個」→ 錯誤
3. 第三次理解：「每個商品買 1 送 1」→ 錯誤
4. 正確理解：「每個商品類型最多送一個」

這個例子說明：**需要多次澄清和迭代才能達到一致**。

### 6. 重構原則

#### 何時重構
- 發現程式碼重複
- 違反 SOLID 原則
- 邏輯複雜難以理解
- 新增功能時需要修改既有程式碼（違反 OCP）

#### 重構範例（Task1）
AI 最初產生 `double11_service` 但內容為空，邏輯硬寫在 `order_service` 中。
經重構後，將各種促銷分離為獨立的策略類別（`promotion.py`）。

**重構後的優點**：
- ✅ 遵循 OCP：新增促銷不需修改既有程式碼
- ✅ 遵循 SRP：每個促銷類別只負責自己的邏輯
- ✅ 易於測試和擴展

### 7. 錯誤處理和除錯

#### 測試失敗時的處理
1. **確認失敗類型**：
   - 框架層級錯誤（import 失敗、語法錯誤）→ 修正設定或程式碼
   - 值的錯誤（期望 3，實際 4）→ 修正業務邏輯

2. **分析原因**：
   - 檢查 Given 條件是否正確設定
   - 檢查 When 動作是否正確執行
   - 檢查 Then 預期是否符合需求

3. **修正和驗證**：
   - 修正程式碼
   - 重新執行測試
   - 確認通過

---

## 常見問題和解決方案

### Q1: BDD Scenario 如果沒有 cover 完全，是否可能產生非唯一解？
**A**: 是的。在 BDD / Specification by Example 中，Scenario 只是「具體例子」，本來就不追求列舉全部情況。若只寫了少數例子、又沒有把規則說清楚，確實可能出現多個彼此不同、但都能通過現有 Scenario 的實作。

**解決方案**：
- 補充更多 Scenario 覆蓋邊界情況
- 在 Feature 中明確描述規則（Rules）
- 與 Three Amigos（PO、Dev、QA）討論並澄清需求

### Q2: 非功能性需求（NFRs）能用 BDD 處理嗎？
**A**: 可以，但需要額外注意。只要 NFR 是可量測的（如效能、可用性），就可以寫成 BDD Scenario。但這些量測功能通常不是 Cucumber/Behave 的內建功能，需要額外的工具或擴展。

### Q3: 後續的實作就真的不管了嗎？
**A**: 不是。BDD 確保功能符合需求，但程式碼品質仍需人工審查。Task1 的經驗顯示，AI 可能產生不符合 OCP 的程式碼（如硬寫在 order_service 中），需要經過重構才能符合設計原則。

**建議**：
- 開發完成後進行程式碼審查
- 檢查是否遵循 SOLID 原則
- 必要時進行重構

---

## 快速參考

### 常用命令

```bash
# 執行 Behave 測試
behave

# 執行測試並產生 JSON 報告
behave --format=json --outfile=test_report.json

# 執行測試並顯示執行時間
behave --format=pretty --show-timings

# 使用 Ruff 進行 lint
ruff check .

# 使用 Ruff 進行 format
ruff format .

# 使用 uv 安裝依賴
uv pip install -r requirements.txt

# 使用 uv 同步依賴
uv sync
```

### 檔案位置速查

| 內容 | 路徑 |
|------|------|
| 組織介紹 | `/README.md` |
| 任務心得 | `/thoughts.md` |
| EARS vs Gherkin | `/EARSvsGherkin.md` |
| Task1 說明 | `/Join-Tasks/Task1/README.md` |
| Task1 開發日誌 | `/Join-Tasks/Task1/xLog.md` |
| Task1 訂單特性 | `/Join-Tasks/Task1/features/order.feature` |
| Task1 訂單步驟 | `/Join-Tasks/Task1/features/steps/order_steps.py` |
| Task1 源代碼 | `/Join-Tasks/Task1/src/order_service.py` |
| Task3 象棋特性 | `/Join-Tasks/Task3/features/chess.feature` |
| Task3 象棋步驟 | `/Join-Tasks/Task3/features/steps/chess_steps.py` |
| Task3 源代碼 | `/Join-Tasks/Task3/src/chess.py` |

### 重要資源

- **Discord 社群**：https://discord.gg/uWGTF7RSnW
- **Repo**：https://github.com/chrisokchen/AI-100x-SE-Join-Quest/
- **BDD in Action (2ed)**：推薦閱讀
- **Gherkin 語法**：https://cucumber.io/docs/gherkin/
- **Behave 文檔**：https://behave.readthedocs.io/

---

## 版本歷史

- **2025-11-17**：初始版本，基於 Task1 和 Task3 的開發經驗建立

---

## 附錄：設計參考

### Task1 - 電商訂單系統

#### 支援的促銷類型
1. **無促銷**：原價計算
2. **滿額折扣**：訂單金額達門檻時折扣固定金額
3. **買一送一**：指定分類商品買一送一（每個商品類型最多送一個）
4. **雙 11 促銷**：每 10 件商品打 8 折

#### 策略模式實作
- `Promotion` (ABC 抽象類)
  - `apply(items: List[OrderItem]) -> PromotionResult`
- `ThresholdDiscountPromotion`
- `BuyOneGetOnePromotion`
- `DoubleElevenPromotion`

### Task3 - 中國象棋遊戲

#### 棋盤規格
- 9×10 棋盤
- Red (紅) 在下方 (Row 1-3)
- Black (黑) 在上方 (Row 8-10)
- 中間為河界

#### 支援的棋子類型和移動規則
1. **將/帥 (General)**：宮內九宮移動
2. **士/仕 (Guard)**：宮內對角線移動
3. **象/相 (Elephant)**：對角線移動（蹩象腿）
4. **馬 (Horse)**：日字移動（蹩馬腿）
5. **車 (Rook)**：直線移動
6. **砲 (Cannon)**：直線移動（砲架規則）
7. **兵/卒 (Soldier)**：過河前只能前進，過河後可橫移

---

**AI 助手提醒**：本專案強調嚴謹的 BDD 流程和高品質的程式碼。請務必遵循本文件的所有慣例，不可跳過任何步驟。若有任何疑問，請參考 `thoughts.md` 中的經驗分享或詢問使用者。
