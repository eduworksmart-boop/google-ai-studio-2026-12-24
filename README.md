# Google AI Studio 學習與實作專案（2026-12-24）

本專案用於系統化學習與實作 **Google AI Studio** 的核心功能、提示詞工程與多模態即時互動應用。

## 學習路線規劃

1. **階段一：`Playground` 核心調控**
   - 撰寫高穩定度的 `System instructions`（系統指令），鎖定角色、語氣與輸出格式。
   - 依任務複雜度調整 `Thinking level`（思考深度）與 `Media resolution`。
   - 運用超大上下文視窗（Context Window）分析長篇 PDF、圖片與多份文件。
2. **階段二：`Audio / Gemini 4 Live` 即時語音與螢幕共享**
   - 連結 Google Cloud 計費專案 API Key 解鎖 Live API。
   - 實作 `Call Live`、`Share my screen`（建議分享單一瀏覽器分頁以兼顧隱私）與 `Stream webcam` 即時輔助。
3. **階段三：`Tools` 聯網查證與多模態生成**
   - 開啟 Google Search Grounding 取得即時查證資訊。
   - 探索 `Images`、`Video` 與 `Decisions` 結構化決策功能。
4. **階段四：從 Prompt 到零程式／輕量小工具**
   - 透過 `<> Get code` 匯出調校完成的參數與系統指令，封裝為日常教學、行政或生活輔助小工具。

## 目錄與檔案說明

- `AGENTS.md`：專案固定工作規範與安全準則
- `ANTIGRAVITY.md`：Agent 快速導引入口
- `handoff.md`：跨次對話／跨裝置進度交接紀錄
- `.gitignore`：排除環境變數、API 金鑰、憑證與系統暫存檔

## 安全提醒

- 請勿將任何 `GEMINI_API_KEY`、`.env` 或帳單憑證寫入本儲存庫。
- 使用 `Gemini 4 Live` 結束測試後，請確認已中斷串流（Disconnect），並建議於 Google Cloud Billing 設定每月小額預算快訊提醒。

## 本機工作區與 Obsidian

- 本機工作區：`I:\我的雲端硬碟\3AI_os_2026-12-27\Google AI Studio 2026-12-24`。
- Obsidian 主庫內相對路徑：`專案/Google AI Studio 2026-12-24/專案工作流程.md`。