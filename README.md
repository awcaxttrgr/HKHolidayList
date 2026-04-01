# 香港公眾假期

顯示香港公眾假期的單頁網頁應用程式，提供列表及日曆檢視，並支援資料匯出。部署於 **GitHub Pages**。

→ **[開啟應用程式](./index.html)** &nbsp;·&nbsp; **[關於頁面](./readme.html)**

---

## 資料來源

假期資料直接來自香港特別行政區政府開放數據平台 **[data.gov.hk](https://data.gov.hk)**，透過 **1823 聯絡中心**發佈的 iCal JSON 數據源：

| 語言 | 網址 |
|---|---|
| 英文 (en-GB) | https://www.1823.gov.hk/common/ical/en.json |
| 中文 (zh-HK) | https://www.1823.gov.hk/common/ical/tc.json |

資料由香港特別行政區政府公開發佈，受 [data.gov.hk 使用條款](https://data.gov.hk/tc/terms-and-conditions) 約束。

---

## 更新頻率

儲存庫中的原始資料檔案（`data/en.json` 及 `data/tc.json`）由 GitHub Actions 工作流程（[`.github/workflows/update-holidays.yml`](.github/workflows/update-holidays.yml)）**每週一 02:00 UTC 自動更新**。

工作流程在伺服器端抓取兩個 JSON 數據源並將變更提交回儲存庫。亦可在儲存庫的 **Actions** 分頁中手動觸發。

---

## 轉換後的資料檔案

應用程式可透過工具列的 **⬇ 下載** 按鈕，將所有假期以五種格式匯出。匯出欄位會跟隨目前列表設定：日期會使用目前選定的日期格式，而星期欄只會在畫面中顯示時才輸出。

| 格式 | 說明 |
|---|---|
| **CSV** | UTF-8 逗號分隔值，含 BOM 以相容 Excel |
| **JSON** | 物件陣列 — 機器可讀 |
| **ODS** | OpenDocument 試算表（ISO 標準開放格式） |
| **XLSX** | Microsoft Excel 活頁簿（Office Open XML） |
| **XLS** | 舊版 Excel BIFF8 二進制格式 |

部署至 GitHub Pages 後，原始 JSON 檔案亦可透過以下同源網址直接存取：

```
https://<your-github-pages-domain>/data/en.json
https://<your-github-pages-domain>/data/tc.json
```

---

## 功能

- **列表檢視** — 按年份分組，支援年份分頁
- **日曆檢視** — 資料集所有年份的迷你月份格
- **日期格式選擇器** — `YYYY-MM-DD`、`DD/MM/YYYY` 或完全自訂格式符記
- **星期欄位** — 可開關；可選擇縮寫（`一`）或全稱（`星期一`）
- **語言切換** — English (en-GB) / 中文 (zh-HK)，自動從對應數據源重新載入資料
- **下載** — 匯出 CSV、JSON、ODS、XLSX、XLS 格式的全部假期資料

---

## 部署方式

1. 將此儲存庫推送至 GitHub。
2. 前往 **Settings → Pages**，將來源設為 **Deploy from a branch → `main` / root**。
3. 手動執行一次 **Update Holiday Data** 工作流程以確認正常運作。

---

## ⚡ 速成程式（Vibe-Code）聲明

> 本專案為**速成程式（vibe-code）項目**，以最短時間迅速建置可用的解決方案。程式碼由 GitHub Copilot 生成，未經正式程式碼審查或完整測試。請自行評估風險後使用。

---

# Hong Kong Public Holidays

A single-page web application that displays Hong Kong public holidays in a table and calendar view, with export functionality. Deployed via **GitHub Pages**.

→ **[Open the app](./index.html)** &nbsp;·&nbsp; **[About / Readme page](./readme.html)**

---

## Data Source

Holiday data is sourced directly from **[data.gov.hk](https://data.gov.hk)** — the Hong Kong Government's open data platform — via the 1823 Contact Centre iCal JSON feeds:

| Language | URL |
|---|---|
| English (en-GB) | https://www.1823.gov.hk/common/ical/en.json |
| Chinese (zh-HK) | https://www.1823.gov.hk/common/ical/tc.json |

Data is published by the Hong Kong SAR Government under the [data.gov.hk Terms and Conditions](https://data.gov.hk/en/terms-and-conditions).

---

## Update Frequency

The raw data files (`data/en.json` and `data/tc.json`) are refreshed **automatically every Monday at 02:00 UTC** by the GitHub Actions workflow defined in [`.github/workflows/update-holidays.yml`](.github/workflows/update-holidays.yml).

The workflow fetches both JSON feeds server-side and commits any changes back to the repository. The workflow can also be triggered manually from the **Actions** tab.

---

## Transformed Data Files

The app exports holidays in five formats via the **⬇ Download** button. Export columns mirror the current table settings: the date uses the selected date format, and the Weekday column is only included when it is visible in the UI.

| Format | Description |
|---|---|
| **CSV** | UTF-8 comma-separated values (with BOM for Excel compatibility) |
| **JSON** | Array of objects — machine-readable |
| **ODS** | OpenDocument Spreadsheet (ISO open standard) |
| **XLSX** | Microsoft Excel workbook (Office Open XML) |
| **XLS** | Legacy Excel BIFF8 binary format |

The raw source JSON files are available directly once deployed:

```
https://<your-github-pages-domain>/data/en.json
https://<your-github-pages-domain>/data/tc.json
```

---

## Features

- **Table view** — holidays grouped by year with year pagination
- **Calendar view** — mini month grids for all years in the dataset
- **Date format selector** — `YYYY-MM-DD`, `DD/MM/YYYY`, or fully custom tokens
- **Weekday column** — toggle on/off; choose short (`Mon`) or long (`Monday`) form
- **Language switch** — English (en-GB) / 中文 (zh-HK), reloads data from the matching feed
- **Download** — CSV, JSON, ODS, XLSX, XLS exports of all holidays

---

## Deployment

1. Push this repository to GitHub.
2. Go to **Settings → Pages**, set source to **Deploy from a branch → `main` / root**.
3. Run the **Update Holiday Data** workflow once manually to verify it works.

---

## ⚡ Vibe-Code Disclaimer

> This is a **vibe-code project** built quickly to provide a working solution in the shortest possible time. The code was generated with GitHub Copilot and has not undergone formal review or extensive testing. Use at your own discretion.


A single-page web application that displays Hong Kong public holidays in a table and calendar view, with export functionality. Deployed via **GitHub Pages**.

→ **[Open the app](./index.html)** &nbsp;·&nbsp; **[About / Readme page](./readme.html)**

---

## Data Source

Holiday data is sourced directly from **[data.gov.hk](https://data.gov.hk)** — the Hong Kong Government's open data platform — via the 1823 Contact Centre iCal JSON feeds:

| Language | URL |
|---|---|
| English (en-GB) | https://www.1823.gov.hk/common/ical/en.json |
| Chinese (zh-HK) | https://www.1823.gov.hk/common/ical/tc.json |

Data is published by the Hong Kong SAR Government under the [data.gov.hk Terms and Conditions](https://data.gov.hk/en/terms-and-conditions).

---

## Update Frequency

The raw data files (`data/en.json` and `data/tc.json`) are refreshed **automatically every Monday at 02:00 UTC** by the GitHub Actions workflow defined in [`.github/workflows/update-holidays.yml`](.github/workflows/update-holidays.yml).

The workflow fetches both JSON feeds server-side and commits any changes back to the repository. The workflow can also be triggered manually from the **Actions** tab.

---

## Transformed Data Files

The app exports holidays in four formats via the **⬇ Download** button. Each file covers all available years and respects the current date format and language settings.

| Format | Description |
|---|---|
| **CSV** | UTF-8 comma-separated values (with BOM for Excel compatibility) |
| **JSON** | Array of objects — machine-readable |
| **ODS** | OpenDocument Spreadsheet (ISO open standard) |
| **XLS** | Legacy Excel BIFF8 binary format |

The raw source JSON files are available directly once deployed:

```
https://<your-github-pages-domain>/data/en.json
https://<your-github-pages-domain>/data/tc.json
```

---

## Features

- **Table view** — holidays grouped by year with year pagination
- **Calendar view** — mini month grids for all years in the dataset
- **Date format selector** — `YYYY-MM-DD`, `DD/MM/YYYY`, or fully custom tokens
- **Weekday column** — toggle on/off; choose short (`Mon`) or long (`Monday`) form
- **Language switch** — English (en-GB) / 中文 (zh-HK), reloads data from the matching feed
- **Download** — CSV, JSON, ODS, XLS exports of all holidays

---

## Deployment

1. Push this repository to GitHub.
2. Go to **Settings → Pages**, set source to **Deploy from a branch → `main` / root**.
3. Run the **Update Holiday Data** workflow once manually to verify it works.

---

## ⚡ Vibe-Code Disclaimer

> This is a **vibe-code project** built quickly to provide a working solution in the shortest possible time. The code was generated with GitHub Copilot and has not undergone formal review or extensive testing. Use at your own discretion.
