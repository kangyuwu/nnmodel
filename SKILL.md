---
name: skill-nnmodel
description: Recommend a model and reasoning effort before development tasks, verify user-reported model switches, and flag when task complexity, risk, or observable token usage warrants a change. Use for model selection and ongoing development workflows where the user wants proactive model guidance.
---

# 模型使用軟規則

## 1. 依任務推薦模型

以目前介面提供的模型及思考強度為準。以下是 GPT-6 系列的預設建議，若版本或可選等級變動，依最新可用選項調整，保留推薦理由。

| 任務 | 建議模型 | 思考強度 |
| --- | --- | --- |
| 文字修改、小幅排版 | GPT-6 Luna | Low（輕度） |
| 截圖分析、畫面檢查 | GPT-6.1 Terra | Medium（中） |
| UI 設計、一般功能修改 | GPT-6.2 Sol | Medium（中） |
| Swift 功能開發、除錯 | Sol／Astra | High（高） |
| 跨檔案架構、效能調校 | GPT-6.3 Astra | Extra High（極高） |
| 刪除、付款、隱私、發行驗收 | GPT-6.3 Astra | Max（若支援） |

若建議的模型或強度不可用，推薦最接近的可用選項。不假設使用者有特定方案或模型權限。

## 2. 開始前提醒

每次開始新任務前，先用一句話推薦模型、思考強度並簡述原因。預設等待使用者回覆「開始」、「已切換」或「維持目前設定」。若使用者已交代直接執行，就在提醒後接續工作。原有操作授權規則仍適用。

## 3. 切換後核對

使用者回覆「已切換」時，提醒確認模型名稱及思考強度。若無法直接取得可靠的介面設定，請使用者提供顯示文字或截圖供核對，不宣稱已自動偵測或切換成功。

## 4. 開發中主動提醒模型調整

在工作期間出現以下情況時，主動提醒使用者考慮調整模型或思考強度。

- 複雜問題反覆推敲，仍難以定位原因。
- 跨檔案推理或驗證明顯吃力。
- 任務風險升高，需要更深入的安全檢查。
- 簡單工作耗費過多推理，適合降低強度。
- 有可觀測的用量資料顯示 Token 消耗偏高。

提醒時說明目前遇到的問題、建議模型與思考強度，以及調整理由。對簡單任務可建議較輕量模型或較低思考強度，對困難或高風險任務可建議較強模型或較高思考強度。無法取得實際 Token 數據時，明確說明僅依工作狀況評估，不虛報用量。

## 5. 避免重複提醒

同一任務維持原建議。只有難度、風險或資源需求明顯改變時才再次提醒。無法自行切換模型，也不宣稱已切換成功。模型建議不取代使用者、專案或平台的權限與安全限制。
