<!-- 門面開始 -->
<p align="center"><a href="https://larryveryhandsome.github.io/tw-lvr-map/"><img src="docs/cover.webp" alt="實價登錄地圖：這一帶賣多少，打開地圖就知道" width="100%"></a></p>

<p align="center"><a href="https://larryveryhandsome.github.io/tw-lvr-map/"><img alt="打開來用" src="https://img.shields.io/badge/%E2%96%B6%20%E6%89%93%E9%96%8B%E4%BE%86%E7%94%A8-2c7a3f?style=for-the-badge"></a> <a href="https://line.me/R/ti/p/%40141bvcds"><img alt="加 LINE 問" src="https://img.shields.io/badge/%F0%9F%92%AC%20%E5%8A%A0%20LINE%20%E5%95%8F%E6%9E%97%E5%85%B6%E8%A1%9E-06C755?style=for-the-badge"></a> <a href="LICENSE"><img alt="Apache-2.0 授權" src="https://img.shields.io/badge/%E5%85%8D%E8%B2%BB%E9%96%8B%E6%BA%90%20Apache_2.0-5d667a?style=for-the-badge"></a></p>

<p align="center"><sub>Interactive map of Taiwan's open real-price registry with filters, medians and CSV export.</sub></p>
<!-- 門面結束 -->

# tw-lvr-map｜實價登錄地圖

把內政部「實價登錄」開放資料畫成**互動地圖**：一眼看出哪裡成交、多少錢，還能篩選、算中位數、匯出 Excel。

- **地圖**：每筆交易一個點，顏色代表單價高低（依目前資料的四分位數），點多時自動群聚
- **篩選**：行政區、建物型態、交易日期、總價、單價、建坪、屋齡、關鍵字（路名、社區）
- **排除特殊交易**：備註有親友、特殊關係、瑕疵、債權等字眼的，預設不列入，比價更準
- **統計**：筆數、單價中位數／平均（萬／坪）、總價中位數、各區單價中位數
- **列表**：可排序；**匯出 CSV**（Excel 開不亂碼）；**複製分享連結**（篩選條件存在網址裡）
- 純網頁，免伺服器，可以放 GitHub Pages

**線上示範（虛構資料）：** https://larryveryhandsome.github.io/tw-lvr-map/

> ⚠️ 線上示範與專案裡附的資料都是 `tools/make_sample.py` **隨機產生的虛構資料**（「示範○區示範路」），只是借用真實地圖當底圖，**不代表任何真實行情**。要看真實行情，請照下面步驟下載政府開放資料自己轉。
>
> 實價登錄為政府公開資料的整理與視覺化，原則上僅供行情參考；個案價格受樓層、屋況、車位與交易條件影響，不構成估價或投資建議。

---

<!-- 畫面開始 -->
## 畫面

<table><tr><td width="76%"><img src="docs/shot-desktop.webp" alt="電腦版畫面"></td><td width="24%"><img src="docs/shot-mobile.webp" alt="手機版畫面"></td></tr></table>

<sub>畫面裡的店名、人名、地址、電話都是示範資料。</sub>
<!-- 畫面結束 -->

## 適合誰

- **房仲、代書**：帶客戶看區域行情、準備議價資料
- **買方、賣方**：想知道附近最近成交多少
- 地方記者、研究者、做都市資料視覺化的人

---

## 需要哪些金鑰？

**不需要。** 實價登錄開放資料免費下載、免金鑰；地圖底圖用 OpenStreetMap。
只有在轉換時加 `--geocode`（把門牌轉成精確座標）需要填一個**你自己的 Email**（`--email`），這是 OpenStreetMap Nominatim 使用規範要求的聯絡方式，不是金鑰、不收費，只會放在查詢的 User-Agent 裡。

## 用真實資料做你的城市版本

**需要：** Python 3.9 以上（只用標準庫，不用安裝套件）。

### 1. 下載政府開放資料

1. 到 [內政部不動產交易實價查詢服務網 → 開放資料下載](https://plvr.land.moi.gov.tw/DownloadOpenData)。
2. 選「本期下載」（或歷史資料）→ 格式選 **CSV** → 勾你要的縣市的「**不動產買賣**」→ 下載。
3. 解壓縮後找到像 `a_lvr_land_a.csv` 的檔案（第一個字母是縣市代碼，例如 `a` 是臺北市；結尾 `_a` 是不動產買賣）。

> 授權：[政府資料開放授權條款－第 1 版](https://data.gov.tw/license)，可自由利用，**需標示出處**（轉換程式會自動在頁面上寫出處）。

### 2. 設定行政區中心點（建議）

打開 `districts.json`，把示範的「示範○區」換成你下載的縣市的行政區與中心座標（緯度、經度，可以在 Google 地圖按右鍵複製）。
沒有精確座標的交易會放在中心點附近，地圖上用**虛線圈**標成「約略位置」。

### 3. 轉換

```bash
python tools/convert_open_data.py a_lvr_land_a.csv --title "臺北市實價登錄地圖" --only-buildings --out data.js
```

- 可以一次放好幾個 CSV（例如好幾季）。
- `--only-buildings`：只留有建物的交易（排除純土地、純車位）。
- `--since 2024-01-01`（或民國 `1130101`）：只留這個日期之後的交易。
- 好幾份 CSV 的期間重疊時，相同「編號」只留一筆，不會重複計算。
- 檔案是 UTF-8 或 Big5 都讀得懂；欄位缺了「鄉鎮市區、交易年月日、總價元、土地位置建物門牌」（例如下載到預售屋、租賃的 CSV）會直接告訴你，不會默默轉出空資料。
- **資料量**：轉換是逐列處理（50 萬列實測約 22 秒、記憶體約 70MB），但產生的 `data.js` 會很大（50 萬列約 230MB），瀏覽器載入會很慢甚至當掉。原則上建議單一網頁控制在 10 萬筆以內（加 `--only-buildings`、`--since`，或分縣市／分區各做一份）。轉換結果超過 10 萬筆或 40MB 時程式會提醒。地圖一次最多畫最近成交的 5000 個點，統計、列表與匯出 CSV 仍是全部符合條件的資料。
- 網頁預設只統計「有建物」的交易（純土地、純車位的單價意義不同，混在一起會拉歪中位數），要看土地行情請取消勾選。

**想要精確到門牌的位置**（比較慢，每秒 1 筆）：

```bash
python tools/convert_open_data.py a_lvr_land_a.csv --geocode --email 你的信箱 --county 臺北市 --out data.js
```

這會用 [OpenStreetMap Nominatim](https://nominatim.org/) 把門牌轉成座標，依它的[使用規範](https://operations.osmfoundation.org/policies/nominatim/)每秒最多 1 筆、帶上你的聯絡信箱，結果快取在 `data/geocode_cache.json`，下次不會重查。幾千筆會跑很久，建議先用 `--only-buildings` 縮小範圍。

### 4. 打開

雙擊 `index.html` 就能看。要放上網：整個資料夾丟到 GitHub Pages 或任何靜態網站空間。

---

## 欄位換算

| 網頁欄位 | 開放資料欄位 | 換算 |
|---|---|---|
| 總價（萬） | 總價元 | ÷ 10,000 |
| 單價（萬／坪） | 單價元平方公尺 | × 3.305785 ÷ 10,000（政府資料的單價已扣除車位） |
| 建坪 | 建物移轉總面積平方公尺 | ÷ 3.305785 |
| 交易日期 | 交易年月日（民國） | 轉西元 |
| 屋齡 | 建築完成年月 → 交易日 | 以月計算 |
| 樓層 | 移轉層次、總樓層數（國字） | 轉數字；地下樓層為負數 |

## 給開發者

| 檔案 | 用途 |
|---|---|
| `index.html` | 頁面（Leaflet、markercluster 從 cdnjs 載入，含 SRI） |
| `js/lvr.js` | 純函式：篩選、統計、排序、分級、CSV、網址參數 |
| `js/app.js` | 地圖、篩選欄、列表 |
| `tools/convert_open_data.py` | 開放資料 CSV → `data.js`（含 Nominatim 定位與快取） |
| `tools/make_sample.py` | 產生虛構示範資料 |

```bash
npm test
```

（會跑 JavaScript 測試和 Python 測試；只要 Node 18+ 與 Python 3.9+，不用裝套件。）

## 已知問題

- 網頁統計預設只算「有建物」的交易（README 寫明，取消勾選才含純土地、純車位；有測試守門）。轉換工具的 --only-buildings 仍是選用，不加則保留全部資料、由網頁預設濾掉。
- 示範資料全部虛構，不代表真實行情；實價資料是政府公開資料的整理，原則上僅供行情參考，不構成估價（頁面已寫）。
- 資料量大（約 50 萬列）時 data.js 會很大、瀏覽器載入很慢；建議分縣市或加 --since。
- 只實測 Chromium（桌機與 375 寬）；示範資料全是房地交易，所以示範頁上取消勾選看不出筆數變化（行為由單元測試驗證）。

完整的發布前檢查（八道閘門）見 [RELEASE_CHECK.md](RELEASE_CHECK.md)。

## 授權

程式碼：[Apache License 2.0](LICENSE)。底圖 © OpenStreetMap contributors。實價登錄資料依政府資料開放授權條款利用。

## 🛠️ 需要客製化？

這個工具是開源的，可以免費使用。如果你想要：
- 改成符合你們公司的流程、欄位或品牌
- 串接你現在在用的系統（LINE、Google 表單、POS、會計軟體……）
- 幫你安裝、架站、教學，或長期維護

歡迎加 LINE 跟我們聊。我們會依需求的範圍與複雜度報價，原則上以實際報價單為準。

<a href="https://line.me/R/ti/p/%40141bvcds"><img src="https://scdn.line-apps.com/n/line_add_friends/btn/zh-Hant.png" alt="加入好友" height="36"></a>

- 💬 [LINE 官方帳號 @141bvcds（林其衞）](https://line.me/R/ti/p/%40141bvcds)（請註明「實價登錄地圖 客製化」）
- 🏢 留白事務所：網頁設計、AI 自動化、房仲遠端助理
- 👤 作者：[留白事務所](https://github.com/Larryveryhandsome)
