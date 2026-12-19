# 江東・九美桃源城

《三國志國際 IP》三國九美 AI 世界。與九位跨越時空的三國佳人相遇，在浪漫的 3D 世界中戀愛、生活、成長，讓她們成為懂你、陪伴你，也能幫你完成任務的 AI 智慧夥伴——AI 數位下的桃花源。

## 版本說明（重要）

- **正式版（V4 主城）**：在 Muse Space「三國九美 AI 智慧世界 3D」（slug `san-guo-jiu-mei-ai-zhi-hui-shi-jie-3d`），含九美 AI 對話、生活狀態機、任務、學宮、約會、存檔。Muse 伺服器版程式碼無法匯出，因此不在本 repo。
- **公開靜態版（本 repo）**：Three.js 城景版，載入 Meshy 3D 素材組裝，可拖曳縮放觀看；存檔與 AI 對話不在此版。供外部協作者檢視與協助修美學／介面。
- **V2 佈局測試版**：在 Muse Space 內「V2 測試」入口，座標檔見 PR #1（layout-v2 分支）。

公開頁（GitHub Pages 啟用後）：https://openstartx.github.io/sanguo-nine-beauties-city/
啟用方式：Settings → Pages → Source: Deploy from a branch → main / (root) → Save。

## 結構

- `index.html` — 靜態城景（Three.js，程序地形地板湖水道路植被融合）
- `assets/*.b64` — 22 件 Meshy GLB 素材的 base64（宅邸、石橋、水榭、城門、茶館、藏書閣、書院、棋院、演武場等），index.html 執行時解碼載入
- `design/` — 地形地表總規劃、精品示範區設計、土地層討論、驗收清單
- `design/images/*.b64` — 土地層圖與 V2 截圖（base64，解碼：`base64 -d 檔案.b64 > 圖片.jpg`）

## 待修（美學／介面）

地形地板湖水道路植被與建築融合、樹冠品質、角色可見度、手機 UI 精簡、iPhone 實機 FPS 驗證（目標穩定 30 FPS，未實機不宣稱）。
