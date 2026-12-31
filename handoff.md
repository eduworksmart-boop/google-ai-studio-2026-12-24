# 專案交接紀錄（Handoff）

- **最後更新時間**：2026-12-31 10:55（UTC+8）
- **更新電腦**：本次 H → I 工作區移轉的電腦（先前 2026-12-24 由 M4690GWAPC2F 更新）
- **前次 GitHub 同步（2026-12-24）**：已推送至公開 GitHub（`https://github.com/eduworksmart-boop/google-ai-studio-2026-12-24`，分支 `main`）

---

## 本次完成事項（2026-12-24）

1. **建立 Google AI Studio 四階段學習地圖**：
   - 對照新版 Google AI Studio 介面（左側 `Playground`、`Images`、`Video`、`Audio`、`Decisions` 與右側 `Run settings`），結合參考影片（令狐 AI 複利實驗室《谷歌 Gemini 到底有多強？這才是正確的打開方式！》）整理出四階段實作路徑。
2. **開通 `Gemini 4 Live` 與計費觀念釐清**：
   - 完成 Google Cloud 專案計費綁定（Pay-as-you-go）與 API Key 連結，成功解鎖 `Gemini 4 Live`。
   - 釐清一般訂閱方案（PRO）與 API 按量計費的差異、付費層級資料不拿去訓練模型的隱私優勢，以及測試後掛斷串流／設定預算上限的安全習慣。
3. **實測 `Gemini 4 Live` 系統指令（`System instructions`）**：
   - 排查 `To change this setting, disconnect the stream first.` 鎖定機制：確認修改 `System instructions` 與聲線設定前須先中斷即時串流。
   - 建立第一組「台灣繁中即時螢幕助教」系統指令範本。
4. **完成新專案初始化與 Obsidian 駕駛艙建置**：
   - 建立工作區 `AGENTS.md`、`ANTIGRAVITY.md`、`README.md`、`.gitignore`、`handoff.md`。
   - 建立 Obsidian 駕駛艙 `H:\我的雲端硬碟\2ndbrain\專案\Google AI Studio 2026-12-24\專案工作流程.md` 與 `每日紀錄\2026-12-24.md`。

---

## 下一步待辦（Next Steps）

1. **實測 `Share my screen` 螢幕即時輔助**：套用「台灣繁中即時螢幕助教」`System instructions` 後，分享單一瀏覽器分頁（如旅遊訂房、比價或教學／行政網頁），實測即時語音問答與主動提醒（`Proactive video`）。
2. **練習階段一 `Playground` 核心功能**：切換至文字／多模態 `Playground`，實測不同 `Thinking level`（思考深度）與上傳 PDF／長文件的摘要規劃效果。
3. **測試階段三與階段四**：練習開啟 `Tools`（Google 搜尋查證），並嘗試用 `<> Get code` 將調校好的提示詞封裝成一個實用小工具。

---

## 阻礙與注意事項

- 目前無阻礙。
- **重要提醒**：`Gemini 4 Live` 為按量計費（Pay-as-you-go），每次語音或螢幕分享實測完畢務必確認已按下停止／中斷串流；分享螢幕時優先選擇「單一瀏覽器分頁」以保護桌面通知與個人隱私。

## 2026-12-31｜工作區移轉

- 現行工作區：`I:\我的雲端硬碟\3AI_os_2026-12-27\Google AI Studio 2026-12-24`。H 槽原始資料完整保留。
- Obsidian 主庫的專案駕駛艙：`專案/Google AI Studio 2026-12-24/專案工作流程.md`；每日紀錄位於同專案的 `每日紀錄/`（本機主庫 I 槽）。2026-12-24 的 H 槽路徑保留為當時歷史紀錄。
- 已逐檔複製並驗證 37 份專案與 Git 檔案。移轉前本機 main、origin/main 和 GitHub 遠端 main 均為 e3cfd76；新工作區的 git fsck --full 通過。
- 本次只調整工作區及 Obsidian 路徑，既有四階段學習目標與下一步待辦保持原樣。公開 GitHub 的 commit/push 依 AGENTS.md 取得使用者確認後執行。