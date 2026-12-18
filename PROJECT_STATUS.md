# 首爾行程 2026（12/23–27）— 專案進度

最後更新：2026-12-18（v8.3，已上線 GitHub Pages）

> 接手第一步：先看 `git log --oneline` 確認最新改了什麼，這份文件可能落後。

## 這是什麼
Chieh 跟太太 12/23–27 去首爾的手機版行程網頁（單一 `index.html`，不需要建置）。
用手機開，分頁順序：行前（準備清單）→ 天氣 → 出發 → 12/23～12/27 → 資訊。
有 Naver 地圖按鈕、Naver 找路複製鈕、「給司機看／給店員看」字條、行前勾選清單、天氣圖表。
- 太太的使用方式：用 LINE 傳網址給她，建議加到手機主畫面；勾選清單各自存在自己手機，不會同步
- 使用者自己用手機看：Safari 開 `chiehmp3.github.io/seoul-2026` → 分享鈕 →「加入主畫面」。使用者不熟網址在哪找，問「手機怎麼開」時直接給完整網址

## 網址與部署（以這份為準）
- 網址：https://chiehmp3.github.io/seoul-2026/
- Repo：`chiehmp3/seoul-2026`（public），本機 `D:\Chieh\AI Asistant\首爾行程2026\seoul-2026`
- 改行程：改 `index.html` → commit → push，約 1 分鐘生效（手機要重新整理）
- 頁面有 `noindex`，搜尋引擎不會收錄；但 repo 是 public，知道帳號的人仍可在 GitHub 看到原始碼。
  真正「只有連結才能看」要 GitHub Pro + repo 改 private（使用者 2026-12-18 決定不升級，維持現狀）
- 使用者已決定內容照原樣公開（包含 Klook 訂單編號）
- 版本號寫在頁尾 `<footer>`，每次改版順便更新（目前 v8.3）

## 注意：只改這份
- 2026-12-18 使用者在 claude.ai 對話裡請另一個 Claude 加 fox vintage／ept，它直接改了本機 `index.html`（沒 commit），也改了 claude.ai artifact。
  之後由 Claude Code 檢查後 commit、push。claude.ai artifact 沒有天氣頁，兩邊已不同步，以這個資料夾＋GitHub 為準
- 本機有未 commit 的改動時，先 `git diff` 看清楚再推

## 試過但不用的分享方式（2026-12-18）
- 直接傳 HTML 檔：iPhone「檔案」App 只用預覽開，不跑 JavaScript，畫面只剩頁尾 → 不可行
- 改放 claude.ai 私人 artifact、刪 GitHub：使用者一度選了又改回，決定維持 GitHub，**repo 不刪**

## 舊位置（已不同步，不要再改）
- claude.ai artifact：https://claude.ai/artifact/MQhJPGU7PFCzVJuQUE5Afq（停在 2026-12-18 上線前的內容）
- 本機舊備份：`D:\Chieh\AI Asistant\首爾行程2026\首爾行程_手機版.html`（v7.3）

## 天氣（v8.1 加入，v8.2 改獨立分頁＋圖表）
- 資料來源：同事在 Teams 分享的「首爾氣象日報」2026/12/18 版（韓國氣象廳 12/17 中期預報＋12/18 第三方預報），不是即時
- `WX` 物件（d1–d5）：hi/lo 第三方高低溫、sky、kma 氣象廳低/高、rain 降水日/夜、wear 穿搭
- 獨立「天氣」分頁（`weatherHTML`，分頁 id `wx`，排在行前和出發之間）：氣溫折線圖（`wxChart`）、降水長條圖、每天穿搭
- 每天頁首另有小天氣卡（`wxHTML`）
- 出發前一兩天若有新預報，改 `WX` 數字即可

## Naver 按鈕（2026-12-18 已全部檢查）
- 有 `PID` 的按鈕直接開店家頁；沒有的用搜尋，店名精確時 Naver 也會直接跳店家（使用者已逐一點過，沒問題）
- 12/18 補上的 PID：新世界本店、乙支餃子、清溪川、Doota Mall、Shake Shack 斗山塔/龍山/聖水、山清炭火花園、Isaac Toast、
  Taco Bell 麻谷渡口/建大、梨泰院古董家具街、Five Guys 龍山、ATiiSSU、樂天 Outlet 首爾站、Olive Young、樂天超市首爾站
- 纛島站是車站（網址格式 `subway-station/210`），維持搜尋即可
- 以後新增地點：點開若停在搜尋清單，就從 Naver 店家網址 `place/` 後面的數字補進 `PID`

## 頁面結構（改內容時看這裡）
- `DAYS` 陣列：每天一個物件（d0 出發、d1 12/23 … d5 12/27），`stops` 每站欄位：
  - `t` 時間、`n` 標題、`kr` 韓文店名（會產生 Naver 按鈕和找路框）、`d` 說明
  - `tg` 標籤（`must:` / `opt:` / `book:` / `friend:` / `wife`）、`k:1` 重點站
  - `maps` 額外按鈕 `[[顯示文字, 韓文搜尋詞]]`、`split` 分頭逛、`card` 給店員看字條 `{kr, zh}`
- `ZH`：韓文店名 → 中文名對照
- `PID`：韓文店名 → Naver 地點 ID，有 ID 的按鈕會直接開店家頁（不跳搜尋清單）
  - 要新增：在 Naver 點進店家，網址 `place/` 後面那串數字就是 ID
- `PREP`：行前清單（勾選存在各自手機的 localStorage `seoulPrep`；中間插入項目會讓後面的勾選位置錯開）
- `VIEWS`：分頁清單與順序（prep、wx、d0–d5、info）；`show()` 依 id 決定畫哪一頁
- `WX`、`wxHTML()`、`wxChart()`、`weatherHTML()`：天氣資料、每日小卡、折線圖、天氣頁
- `infoHTML()`：資訊頁（飯店、換錢、航班、Naver 使用說明、小提醒；天氣已移到天氣頁）
- 本機用瀏覽器開 `index.html` 會記住上次的分頁（localStorage `seoulView`），測試時直接點分頁比改網址 # 可靠

## 已定案的安排（摘要）
- 12/23：BR170 10:30 到仁川 T1 → Klook 點對點接機到飯店（不能中途停；集合點 3 號門外 A6 或 12 號出口外 H4，要跟司機確認）→ 又來屋 → Hell Cafe Music → check-in 請櫃台代訂 12/25、12/26 晚餐 → 樂天本店 Conran Shop → Money Box 換錢 → 新世界 → 跟 Denver 吃乙支餃子 → 清溪川（太冷改 Doota Mall）
- 12/24：全天跟 kim.goon 開車，順序照他安排：一山 Bellenuit → 登村午餐 → 木洞 CAYL（12/25 公休，只能這天去；Snow Peak HQ 可略）→ 漢南 HCC → 帳篷面交 OHDE ARCO
- 12/25：Pigments 早餐 → 梨泰院古董家具街 → 海食堂 → 漢南彈性 → On Store → Helinox Wear 島山旗艦店 →（順路 fox vintage 狎鷗亭羅德奧，明洞也有分店）→ 晚上跟同事吃孔陵一隻雞（鍾路 5 街店）→ 外帶豬腳
- 12/26：河東館早餐 → 聖水（Goodrunner、Malbang、Beton、分頭逛 EQL（順路 ept 聖水店）／VERISH、thisisneverthat／ATiiSSU、Odd Flat、Samuel Smalls、Anderson C）→ 跟同事吃牛大砲 Black 明洞店
- 12/27：首爾站樂天 Outlet、Olive Young、樂天超市 → 15:00 AREX → T1 退稅 → BR159 19:45
- Taco Bell 備案：12/24 麻谷渡口店、12/26 建大 Star City 店、機場 T1

## 還沒處理／待確認
- 天氣是 12/18 預報：出發前一兩天（12/21–22）有新預報就更新 `WX`
- Klook 司機集合點：A6 還是 H4（出發前在 Klook App 問司機）
- 行前清單 eSIM 項目還寫 Ubigi／Nomad；如果確定買 Studio A（SKT 原生），要更新
- Upsidedown（업사이드다운，聖水洞 2 街，開到 19:00）找到了，要不要加回 12/26 還沒決定
- 營業時間未確認：fox vintage、ept（12/25 聖誕節）、Hell Cafe Music、Pigments／孔陵一隻雞（12/25 假日）、Helinox Wear、SAN SAN GEAR、兩家 Taco Bell
- Naver 清單「Seol 2026」還沒存：CAYL、樂天免稅店、Money Box 2 號店（備案）
