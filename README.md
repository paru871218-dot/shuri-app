# 緒日 SHU RI｜皮膚管理客卡與收支帳本 APP

專為個人皮膚管理／清粉刺工作室設計的輕量化行動 Web APP（PWA），可免費部署於 **GitHub Pages**，並透過 **Google Apps Script** 自動同步至您的 **Google 試算表（6 大財務報表）**。

## 上傳至 GitHub Pages 的檔案（僅需上傳這 5 個）

- `index.html`：手機 APP 風格主程式（支援場地費時數快選、單客耗材試算、斜槓總收入追蹤）
- `manifest.json`：PWA 應用程式設定檔
- `sw.js`：離線快取與 APP 安裝支援
- `icon.svg`：緒日 SHU RI 品牌圖示
- `README.md`：專案說明

## 本機專用檔案（⚠️ 請勿上傳至公開 GitHub）

- `google-apps-script.gs`：貼進 Google 試算表 Apps Script 即可自動建立 6 大報表與雲端備份
- `《緒日SHURI》成本表.xlsx`：原始 Excel 成本表
- `緒日2026歷史資料匯入檔_勿上傳GitHub.json`：含 2026 年 6～12 月歷史帳務的私密匯入檔，請在 APP「設定 → 從 JSON 匯入／還原」載入後再同步至個人 Google 試算表
