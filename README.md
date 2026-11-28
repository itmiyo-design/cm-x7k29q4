# 咖啡地圖 Prototype（v1 插旗版／v2 杯子貼紙版）

可點擊的網頁原型，對應 Figma「Service App - Concept」Working files 的遊戲化地圖畫面。

## 怎麼看
直接用瀏覽器打開 `v1/index.html` 或 `v2/index.html`（Chrome 用 Cmd+O 開檔即可，不需要架伺服器）。

## 檔案結構
- 每個資料夾都是一個完整的頁面：`index.html`（所有 HTML／CSS／JS 都在裡面）＋同資料夾的 PNG 素材。
- PNG 是 Figma 截圖（1x）裁切出來的 UI 元件：`search.png`、`tabbar.png`、`eventsheet.png`、`pickssheet.png`、`picksdetail.png`、`sheet0.png`（範圍外地點卡）、`sheet1.png`（範圍內）、`map.png` / `map_warm.png`（底圖）等。
- v2 的杯子貼紙是 `index.html` 裡 `CUPS` 物件中的 inline SVG（latte、togo、iced、espresso、drip），是插畫示意。

## 規則
- 手機畫面內的文字一律英文；左側給設計者看的說明可以用中文。
- 拖動地圖時只收起導覽列與展開的精選浮卡；搜尋欄、頭像、定位、左下 WOC Tokyo 與 Picks 按鈕都要保留。
- v1 打卡成功：卡片按 Collect 後，旗子從卡片飛到地圖插上（之後才把照片由黑白轉彩色）。
- v2 打卡成功：拍照 → AI 去背 → Stick it on the map，貼紙飛到地圖。

## 下一步（想做的修改）
把 v2 的杯子貼紙從插畫換成真實照片去背（PNG 透明背景，保留光影），讓「虛實整合」更明顯：
1. 準備幾張真實咖啡照片的去背 PNG（例：iPhone 照片長按主體 → 拷貝／分享貼紙；或用 rembg 等工具去背）。
2. 把 `CUPS` 的 SVG 改成 `<img src="cup-xxx.png">`，沿用現有的白邊與陰影（`.stk` 的 drop-shadow 濾鏡）。
3. 拍照畫面（`#cam`）的背景換成真實照片，掃描動畫後顯示同一杯的去背結果。

## 放上 GitHub Pages ＋ iPhone 加入主畫面
1. 在 GitHub 建一個新 repo（例如 `coffee-map-prototype`），把這個資料夾的所有檔案推上去（含 `.nojekyll`）。
2. repo → Settings → Pages → Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)` → Save。
3. 等 1～2 分鐘，網址會是 `https://<你的帳號>.github.io/coffee-map-prototype/`（首頁可選 v1／v2）。
4. iPhone 用 **Safari** 打開 `…/v1/` 或 `…/v2/` → 分享 → 「加入主畫面」。兩版圖示不同（綠色 v1、橘色 v2），可以都加。

注意：
- repo 要是 **Public** 才能用免費的 GitHub Pages（Private repo 需付費方案）。
- 從主畫面打開時是全螢幕，假的狀態列圖會被真的 iOS 狀態列取代。
- 手機上沒有「重新開始」按鈕：從多工畫面把 App 滑掉再打開，就會回到初始狀態。
- v2 的「搖一搖」會跳出動作感測權限，需要 HTTPS（GitHub Pages 本身就是）。
- 每個版本的 `manifest.webmanifest`、`apple-touch-icon.png`、`icon-512.png` 是加入主畫面用的。改了圖示後，要先從主畫面刪掉再重新加入才會更新。
