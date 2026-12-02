# PrizePicker

單一 `index.html`，支援英國 Lotto / Set for Life / Thunderball / EuroMillions、美國 Powerball、香港六合彩。

## 資料夾內容（全部可以公開）
- `index.html`　網頁本體；`manifest.webmanifest`、`*.png`、`favicon.svg`　書籤／主畫面圖示
- `data/*.json`　只有「日期、期數、開出號碼」，冇獎金、冇投注額、冇個人資料
- `scripts/update.mjs`　更新資料用嘅程式；`scripts/add-draw.mjs`　處理手動新增嘅 Issue；`scripts/test-parsers.mjs`　解析測試（`node scripts/test-parsers.mjs`）
- `.github/workflows/pages.yml`　自動更新 + 發佈

## 設定步驟（一次過）
1. 喺 GitHub 開一個 **public** repo，將呢個資料夾內所有檔案（包括隱藏嘅 `.github`）上載到 `main` branch。
2. Settings → Pages → Build and deployment → Source 揀 **GitHub Actions**。
3. Actions 分頁 → 「Update data and deploy」→ Run workflow（games 填 `all`）。**第一次一定要睇清楚每個遊戲有冇成功**（Summary 有列表）。
4. 網址係 `https://<你嘅用戶名>.github.io/<repo名>/`。

## 自動更新時間（UTC 19:30，即香港凌晨 03:30）
只更新「前一日有開獎」嘅遊戲，星期一唔跑：
| 跑嘅日子 | 更新 |
|---|---|
| 日 | Lotto、Powerball、Thunderball |
| 二 | Set for Life、Powerball |
| 三 | EuroMillions、Thunderball |
| 四 | Lotto、Powerball、Thunderball |
| 五 | Set for Life |
| 六 | EuroMillions、Thunderball |

**六合彩**喺星期日、三、五（HK 時間）自動更新：首選 HKJC 官方網站用嘅 GraphQL 介面（最近 30 期，同現有資料嚴格對照，差異太大會拒收），後備係 Renavon CSV。如果 GitHub 嘅 IP 被封鎖，Actions 會變紅，改用手動新增或匯入 Renavon CSV。第一次請 Run workflow，games 填 `mk6` 睇結果。

## 手動更新
- GitHub：Actions → Run workflow，games 可填 `all` 或 `lotto,tb`。
- 網頁「更新資料」掣：只係重新讀取已發佈嘅 data，唔會去外面抓。想即刻抓新資料，要先喺 GitHub 手動 Run workflow（網頁有連結）。

## 手動新增一期（所有裝置都見到）
網頁頂部「新增(Admin)」→ 揀遊戲、日期、點號碼 →「提交到 GitHub」。會開一個已填好嘅 GitHub Issue，撳「Submit new issue」。
`.github/workflows/add-draw.yml` 會驗證、寫入 `data/`、重新發佈，再喺 Issue 回覆結果並關閉（1–2 分鐘）。之後網頁撳「更新資料」。
- 只處理 repo 擁有者開嘅、標題以 `[add-draw]` 開頭嘅 Issue。
- 預設日期 = 下一個應有嘅攪珠日；對話框會顯示最近三期對照，並警告：唔係攪珠日（要剔「特別攪珠日」）、同舊期一模一樣嘅號碼、期數接唔上。伺服器端再驗一次。
- 輸入錯誤可喺對話框底部「刪除一期」提交刪除。

## 自動分頁
開網頁時按裝置本地時間揀遊戲：一 Set for Life（20:00 後 Powerball）、二 EuroMillions、三 Lotto（20:00 後 Powerball）、四 六合彩、五 EuroMillions、六 Lotto（20:00 後 Powerball）、日 Set for Life。Thunderball 唔會自動揀。自動揀嘅分頁有細黃點；手動轉分頁之後就跟你揀。可用 `?game=mk6` 強制指定。
- 同日已有不同號碼會拒絕，除非勾選「覆蓋」（Issue 內 `force: yes`）。
- 每次修改都有 Issue 同 commit 記錄。

## 本機雙擊使用
直接開 `index.html`，照舊可以 **匯入 CSV**。想用已發佈資料：撳「網站網址」輸入你嘅 GitHub Pages 網址一次，再撳「更新資料」。

## 注意
- 資料來源：英國 national-lottery.co.uk CSV、紐約州 data.ny.gov（Powerball）、HKJC 六合彩 GraphQL（非官方公開 API，低頻個人用途）同 Renavon 嘅六合彩 CSV（第三方，授權未確認）。如果某來源改格式或封鎖，該遊戲會更新失敗（Actions 變紅、發電郵），但舊資料同網頁唔受影響，仍可手動匯入 CSV。
- 更新時如來源同已存資料有超過 5 期唔一致，會拒絕寫入，需確認後用 `force`。
- GitHub 規定 repo 60 日冇活動會暫停定時工作；到時去 Actions 重新啟用，或隨便 commit 一次。

## 介面主題、選號外框、號碼配搭
- 右上角「主題」按鈕輪流切換 自動／淺色／深色（淺色：淡金底配粉藍；深色：黑底配淺藍），設定會記低。
- 選號區：已揀號碼用彩色外框顯示（A 粉金、B 藍、C 灰、D 綠），格仔底色仍然顯示冷熱（紅＝熱、藍＝冷）。「新增(Admin)」對話框一樣。
- 「號碼配搭」（Pair Match）分頁：N×N 熱力圖，顯示兩個號碼喺同一期一齊開出嘅次數（只計主號）。範圍可揀最近 100／250／300 期或全部（預設 250）。撳號碼睇佢最常配搭嘅 10 個號碼，撳格仔將兩個號碼加入目前選號組。手機版可橫向、直向捲動。
  十字線：電腦移動游標會高亮該格所在嘅行同欄，並顯示「12 + 28：一齊開出 8 次」，撳格加入選號；手機第一下撳格顯示十字線同「加入 A 組」掣，再撳掣先加入。

## random.org 真隨機選號
選號區「用 random.org 選一注」：向 random.org 攞真隨機數（JSON-RPC v4 `generateIntegers`），再按你設定嘅規則（單雙、大細、和值、冷熱、連號、必選、排除）篩選，最多試 19 次，全部用同一次請求。
- API key 第一次撳掣時輸入，**只存喺呢部裝置嘅瀏覽器（localStorage），唔會寫入 repo 或上傳**；「random.org key」掣可以更換或刪除。每部裝置要輸入一次。
- 失敗（key 無效、額度用完、網絡）會顯示原因，並詢問是否改用瀏覽器隨機；唔會自動轉。
- 只用於「選一注」；「機選四組」「機選 N 注」仍用瀏覽器隨機。
