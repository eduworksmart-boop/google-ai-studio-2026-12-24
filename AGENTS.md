# 專案規範：Google AI Studio 2026-12-24

## 基本資訊
- **專案名稱**：Google AI Studio 2026-12-24
- **專案用途**：系統化學習與實作 Google AI Studio（`Playground`、`System instructions`、`Thinking level`、`Gemini 4 Live` 即時語音與螢幕共享、`Tools` 聯網查證及零程式小工具原型）。
- **本機工作目錄**：`I:\我的雲端硬碟\3AI_os_2026-12-27\Google AI Studio 2026-12-24`
- **預設分支**：`main`
- **遠端儲存庫**：`https://github.com/eduworksmart-boop/google-ai-studio-2026-12-24`（公開 Public）
- **Obsidian 專案駕駛艙**：`專案/Google AI Studio 2026-12-24/專案工作流程.md`（主庫 `2ndbrain` 之庫內相對路徑）
- **每日紀錄目錄**：`專案/Google AI Studio 2026-12-24/每日紀錄/`（本機主庫為 I 槽；跨裝置以當機主庫解析相對路徑）

## 工作規則
1. 所有對話、文件、提示詞範本與紀錄一律使用繁體中文（台灣習慣用語）。
2. **開工檢查**：讀取本檔、`ANTIGRAVITY.md`、`handoff.md` 與 Obsidian 專案駕駛艙，檢查 `git status` 與最近 commit，並於當日 `每日紀錄/YYYY-MM-DD.md` 記錄開工狀態（保留既有內容不覆蓋）；開工階段不自動執行 `pull`、`commit` 或 `push`。
3. **固定規則與進度分離**：本檔（`AGENTS.md`）僅記錄固定工作規則與專案架構；每日進度交接統一寫入 `handoff.md` 與 Obsidian 筆記。
4. **產出歸檔**：後續實作產出的提示詞模板、測試腳本或匯出成品，統一放置於 `output/` 或對應子目錄，並於檔名標註版本（如 `v1.0`）。
5. **收工同步**：先檢查敏感資料與 `git status --short`，更新 `handoff.md`、Obsidian `專案工作流程.md` 與當日 `每日紀錄/YYYY-MM-DD.md`；不使用 `git add .`，僅暫存指定檔案，經使用者確認後才執行 `commit` 與 `push`，並回讀遠端 commit 驗證。

## 禁止事項
- **嚴禁洩漏憑證與個資**：本儲存庫為**公開（Public）**，嚴禁將 `.env`、Gemini API Key、Google Cloud 憑證、Token、Cookie 或任何個人敏感資料寫入程式碼、Markdown 文件或推送至 GitHub。
- **嚴禁錯放筆記路徑**：嚴禁在 OneDrive、本機「文件（Documents）」或其他非指定目錄建立 Obsidian 筆記；所有知識庫與駕駛艙紀錄僅能讀寫 `I:\我的雲端硬碟\2ndbrain\`。
- **嚴禁未確認外部寫入**：未經使用者明確確認前，不得擅自推送遠端分支或執行破壞性 Git 指令。
