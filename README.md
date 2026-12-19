# 江東・九美桃源城

《三國志國際 IP》三國九美 AI 世界。與九位跨越時空的三國佳人相遇，在浪漫的 3D 世界中戀愛、生活、成長，讓她們成為懂你、陪伴你，也能幫你完成任務的 AI 智慧夥伴——AI 數位下的桃花源。

## 版本說明（重要）

- **正式版（V4 主城）**：在 Muse Space「三國九美 AI 智慧世界 3D」（slug `san-guo-jiu-mei-ai-zhi-hui-shi-jie-3d`），含九美 AI 對話、生活狀態機、任務、學宮、約會、存檔。Muse 伺服器版程式碼無法匯出，因此不在本 repo。
- **公開靜態版（本 repo）**：Three.js 城景，第一層 V2 佈局（6 座九美特色宅＋7 處公共設施）＋美術統一規格 V1。可拖曳縮放觀看；存檔與 AI 對話不在此版。供外部協作者檢視與協助修美學／介面，合併後由 Muse 同步回正式版。
- **舊版本**：舊城景、V2 測試頁、美術版已封存在 `archive/before-cleanup-2026-12-19` 分支。

公開頁：https://openstartx.github.io/sanguo-nine-beauties-city/

## 結構

- `index.html` — 唯一主線（第一層 V2 佈局＋美術統一規格 V1）
- `taoyuan_plots.json` — 13 塊地的座標與屋主
- `assets/*.b64` — 22 件 Meshy GLB 素材的 base64，index.html 執行時解碼載入
- `design/` — 地形地表總規劃、精品示範區設計、土地層討論、驗收清單
- `design/images/*.b64` — 土地層圖與 V2 截圖（base64，解碼：`base64 -d 檔案.b64 > 圖片.jpg`）
- `CONTRIBUTING.md` — 協作規則（協作者與 AI 修改前必讀）

## 待修（美學／介面）

角色可見度、手機 UI 精簡、iPhone 實機 FPS 驗證（目標穩定 30 FPS，未實機不宣稱）。
