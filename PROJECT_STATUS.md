# 首爾行程 2026（12/23–27）— 專案進度

最後更新：2026-12-18（v8.0）

## 這是什麼
Chieh 跟太太 12/23–27 去首爾的手機版行程網頁（單一 `index.html`，不需要建置）。
用手機開，有日期分頁、Naver 地圖按鈕、Naver 找路複製鈕、「給司機看／給店員看」字條、行前準備勾選清單、資訊頁。

## 原本的位置
- claude.ai artifact：https://claude.ai/artifact/MQhJPGU7PFCzVJuQUE5Afq（太太也有權限開）
- 本機舊備份：`D:\Chieh\AI Asistant\首爾行程2026\首爾行程_手機版.html`（停在 v7.3，已過時）
- 這份 `index.html` = artifact 2026-12-18 最新版內容，只把頁尾版本字樣改成 v8.0

## 下一步：發布到 GitHub Pages（公開）
使用者已決定：內容照原樣公開（包含 Klook 訂單編號）。
1. 在 GitHub 帳號 `chiehmp3` 建一個 public repo（建議名稱 `seoul-2026`）
2. 把這個資料夾的檔案推上去（`index.html`、`.nojekyll`、這份文件）
3. Settings → Pages → Source 選 `main` branch、`/ (root)`
4. 網址會是 `https://chiehmp3.github.io/seoul-2026/`，傳給太太
5. 之後改行程：改 `index.html` → commit → push，約 1 分鐘生效

## 頁面結構（改內容時看這裡）
- `DAYS` 陣列：每天一個物件（d0 出發、d1 12/23 … d5 12/27），`stops` 每站欄位：
  - `t` 時間、`n` 標題、`kr` 韓文店名（會產生 Naver 按鈕和找路框）、`d` 說明
  - `tg` 標籤（`must:` / `opt:` / `book:` / `friend:` / `wife`）、`k:1` 重點站
  - `maps` 額外按鈕 `[[顯示文字, 韓文搜尋詞]]`、`split` 分頭逛、`card` 給店員看字條 `{kr, zh}`
- `ZH`：韓文店名 → 中文名對照
- `PID`：韓文店名 → Naver 地點 ID，有 ID 的按鈕會直接開店家頁（不跳搜尋清單）
  - 要新增：在 Naver 點進店家，網址 `place/` 後面那串數字就是 ID
- `PREP`：行前清單（勾選存在各自手機的 localStorage `seoulPrep`；中間插入項目會讓後面的勾選位置錯開）
- `infoHTML()`：資訊頁（飯店、換錢、航班、Naver 使用說明）

## 已定案的安排（摘要）
- 12/23：BR170 10:30 到仁川 T1 → Klook 點對點接機到飯店（不能中途停；集合點 3 號門外 A6 或 12 號出口外 H4，要跟司機確認）→ 又來屋 → Hell Cafe Music → check-in 請櫃台代訂 12/25、12/26 晚餐 → 樂天本店 Conran Shop → Money Box 換錢 → 新世界 → 跟 Denver 吃乙支餃子 → 清溪川（太冷改 Doota Mall）
- 12/24：全天跟 kim.goon 開車，順序照他安排：一山 Bellenuit → 登村午餐 → 木洞 CAYL（12/25 公休，只能這天去；Snow Peak HQ 可略）→ 漢南 HCC → 帳篷面交 OHDE ARCO
- 12/25：Pigments 早餐 → 梨泰院古董家具街 → 海食堂 → 漢南彈性 → On Store → Helinox Wear 島山旗艦店 → 晚上跟同事吃孔陵一隻雞（鍾路 5 街店）→ 外帶豬腳
- 12/26：河東館早餐 → 聖水（Goodrunner、Malbang、Beton、分頭逛 EQL／VERISH、thisisneverthat／ATiiSSU、Odd Flat、Samuel Smalls、Anderson C）→ 跟同事吃牛大砲 Black 明洞店
- 12/27：首爾站樂天 Outlet、Olive Young、樂天超市 → 15:00 AREX → T1 退稅 → BR159 19:45
- Taco Bell 備案：12/24 麻谷渡口店、12/26 建大 Star City 店、機場 T1

## 還沒處理／待確認
- Klook 司機集合點：A6 還是 H4（出發前在 Klook App 問司機）
- 行前清單 eSIM 項目還寫 Ubigi／Nomad；如果確定買 Studio A（SKT 原生），要更新
- Upsidedown（업사이드다운，聖水洞 2 街，開到 19:00）找到了，要不要加回 12/26 還沒決定
- 營業時間未確認：Hell Cafe Music、Pigments／孔陵一隻雞（12/25 假日）、Helinox Wear、SAN SAN GEAR、兩家 Taco Bell
- Naver 清單「Seol 2026」還沒存：CAYL、樂天免稅店、Money Box 2 號店（備案）
