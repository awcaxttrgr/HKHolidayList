# 香港公眾假期

香港公眾假期資料單頁網頁應用程式，支援資料檢視與匯出。部署於 **GitHub Pages**。

→ **[開啟應用程式](https://awcaxttrgr.github.io/HKHolidayList/index.html)** &nbsp;·&nbsp; **[關於頁面](https://awcaxttrgr.github.io/HKHolidayList/readme.html)**

---

## 資料來源

假期資料直接來自香港特別行政區政府開放數據平台 **[data.gov.hk](https://data.gov.hk)**，透過數字政策辦公室發佈的 iCal JSON 數據源：

| 語言 | 網址 |
|---|---|
| English (en-GB) | https://www.1823.gov.hk/common/ical/en.json |
| 中文 (zh-HK) | https://www.1823.gov.hk/common/ical/tc.json |

資料由香港特別行政區政府數字政策辦公室公開發佈，受 [data.gov.hk 使用條款](https://data.gov.hk/tc/terms-and-conditions) 約束。

---

## 更新頻率

儲存庫中的原始資料檔案（`data/en.json` 及 `data/tc.json`）由 GitHub Actions 工作流程（[`.github/workflows/update-holidays.yml`](.github/workflows/update-holidays.yml)）**每週一 02:00 UTC 自動更新**。

工作流程在伺服器端抓取兩個 JSON 數據源並將變更提交回儲存庫，確保 GitHub Pages 網站的資料最多只有一週舊。亦可在儲存庫的 **Actions** 分頁中手動觸發工作流程。

---

## 轉換後的資料檔案

應用程式可透過工具列中的 **⬇ 下載** 按鈕，將所有假期以五種格式匯出。匯出欄位會跟隨目前列表設定：日期會使用目前選定的日期格式，而 **星期** 欄只會在畫面中顯示時才輸出。

| 格式 | 說明 | 可用程式開啟 |
|---|---|---|
| **CSV** | UTF-8 逗號分隔值，含 BOM 以相容 Excel | Excel、Google 試算表、Numbers、任何文字編輯器 |
| **JSON** | 物件陣列，機器可讀，適合進一步處理 | 任何開發工具、瀏覽器、文字編輯器 |
| **ODS** | OpenDocument 試算表，ISO 標準開放格式 | LibreOffice Calc、Google 試算表、Excel 2007+ |
| **XLSX** | Microsoft Excel 活頁簿（Office Open XML） | Microsoft Excel、Google 試算表、LibreOffice |
| **XLS** | 舊版 Excel BIFF8 二進制格式 | Microsoft Excel（所有版本）、LibreOffice |

部署至 GitHub Pages 後，原始 JSON 檔案亦可透過以下同源網址直接存取：

- [data/en.json](./data/en.json)
- [data/tc.json](./data/tc.json)

---

## 關於本專案

> 本專案為 **速成程式（Vibe-code）項目**，以最短時間迅速建置可用的解決方案。程式碼由 GitHub Copilot 協助生成，未經正式程式碼審查或完整測試。請自行評估風險後使用。

歡迎透過儲存庫的 Issues 及 Pull Requests 提出貢獻、錯誤回報或改進建議。

---

# Hong Kong Public Holidays

A single-page web application for browsing and exporting Hong Kong public holiday data. Deployed via **GitHub Pages**.

→ **[Open the app](https://awcaxttrgr.github.io/HKHolidayList/index.html)** &nbsp;·&nbsp; **[About / Readme page](https://awcaxttrgr.github.io/HKHolidayList/readme.html)**

---

## Data Source

Holiday data is sourced directly from **[data.gov.hk](https://data.gov.hk)**, the Hong Kong SAR Government's open data platform, via iCal JSON feeds published by the Digital Policy Office:

| Language | URL |
|---|---|
| English (en-GB) | https://www.1823.gov.hk/common/ical/en.json |
| Chinese (zh-HK) | https://www.1823.gov.hk/common/ical/tc.json |

The data is published by the Digital Policy Office, Hong Kong SAR Government and is openly available under the [data.gov.hk Terms and Conditions](https://data.gov.hk/en/terms-and-conditions).

---

## Update Frequency

The raw data files (`data/en.json` and `data/tc.json`) in this repository are refreshed **automatically every Monday at 02:00 UTC** by the GitHub Actions workflow defined in [`.github/workflows/update-holidays.yml`](.github/workflows/update-holidays.yml).

The workflow fetches both JSON feeds server-side and commits any changes back to the repository. This means the GitHub Pages site serves data that is at most one week old. The workflow can also be triggered manually from the **Actions** tab.

---

## Transformed Data Files

The app can export all loaded holidays in five formats via the **⬇ Download** button in the toolbar. Export columns mirror the current table settings: the date uses the selected date format, and the **Weekday** column is only included when it is visible in the UI.

| Format | Description | Opens in |
|---|---|---|
| **CSV** | UTF-8 comma-separated values with BOM for Excel compatibility | Excel, Google Sheets, Numbers, any text editor |
| **JSON** | Array of objects, machine-readable and suitable for further processing | Any developer tool, browser, text editor |
| **ODS** | OpenDocument Spreadsheet, an ISO standard open format | LibreOffice Calc, Google Sheets, Excel 2007+ |
| **XLSX** | Microsoft Excel workbook (Office Open XML) | Microsoft Excel, Google Sheets, LibreOffice |
| **XLS** | Legacy Excel BIFF8 binary format | Microsoft Excel (all versions), LibreOffice |

The raw source JSON files are also directly accessible at these same-origin paths once deployed to GitHub Pages:

- [data/en.json](./data/en.json)
- [data/tc.json](./data/tc.json)

---

## About This Project

> This is a **Vibe-code project** built quickly to provide a working solution in the shortest possible time. The code was generated with the help of GitHub Copilot and has not undergone formal code review or extensive testing. Use at your own discretion.

Contributions, bug reports, and improvements are welcome via the repository's Issues and Pull Requests.
