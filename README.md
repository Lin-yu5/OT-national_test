# 專技高考職能治療師國考隨機抽題測驗系統

收錄 **100 年第一次～115 年**專技高考職能治療師考試共 **26 次考試、6 大科目、12,480 題**歷屆考畢試題與更正答案，支援免開伺服器本機離線開啟（`file://`）及手機桌面安裝（PWA）。

---

## 功能特色

- **彈性篩選與防重複抽題**：依「年分」與「科目」篩選或全範圍混合抽題，支援選項打亂、自動綁定「承上題／呈上題／同上題／依上題」題組，並提供範圍抽完前不重複與時效防重複。
- **即時解析與考卷模式**：預設開啟作答後立即顯示對錯與解答，全部題目完成後自動結算；關閉則維持交卷後統一批改（支援跳題空白交卷）。
- **錯題簿與各科統計**：自動收錄答錯或未作答題目、累計各科正確率與近期趨勢，並提供「問問 Gemini（網頁搜尋）」與「複製題目到 Gemini App」按鈕輔助查詢解析。
- **按需分塊與離線快取（PWA）**：題庫拆分為 156 個 gzip 壓縮分塊（`data/chunks/*.json.gz`，約 1.8 MB），支援加入手機主畫面與離線下載全題庫，亦內含 `data/local-bank.js` 供雙擊 `index.html` 直接使用。
- **自訂題庫與考選部同步**：支援匯入自訂 CSV 題庫（`template.csv`），並可透過 `sync-moex.js` 同步考選部考畢試題平臺與 OpenData 最新年度試題、答案與更正答案。

---

## 本機啟動與測試

```powershell
# 啟動本機伺服器（http://127.0.0.1:3000/）
node sync-moex.js --serve

# 執行語法檢查與整合測試
node --check app.js
node --check sw.js
node --check build-bank.js
node --check sync-moex.js
node --check test.js
node test.js
```

---

## 同步新年度題庫與重建

```powershell
# 同步最新或指定年度／考試代碼的「專技高考_職能治療師」試題並重建題庫
node sync-moex.js --opendata
node sync-moex.js --year 115

# 僅重新解析本地 題庫/ PDF 並更新 data/manifest.json 與 data/chunks/*.json.gz
node build-bank.js
```

若要補齊離線逐選項詳解，請依 `"考試別||科目||題號": ["選項A", "選項B", "選項C", "選項D"]` 格式編輯 `option-explains.json`，再執行 `node build-bank.js`。

---

## GitHub Pages 自動測試與部署

本專案已包含 `.github/workflows/jekyll-gh-pages.yml`：
1. 在 GitHub 建立 Repository，將程式碼推送至 `main` 分支。
2. 至 Repository 的 **Settings → Pages → Build and deployment → Source** 選擇 **`GitHub Actions`**。
3. 每次 `push` 至 `main` 分支時，GitHub Actions 會先執行語法檢查與 `node test.js`，全數通過後自動部署至 GitHub Pages。
