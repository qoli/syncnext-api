# SyncnextAPI

GitHub Pages 靜態 JSON。發布地址由 [CNAME](CNAME) 定義；實際 payload 直接查
根目錄的 `appData.json`、`sources*.json`、`source_ali.json`、`domainInfo.json`
與 `safeline_hosts.json`。

## Syncnext Desktop 更新

[desktop/appcast.xml](desktop/appcast.xml) 是 Sparkle 簽署的更新清單，透過
[GitHub Raw](https://raw.githubusercontent.com/qoli/syncnext-api/main/desktop/appcast.xml)
提供。首次發布前清單沒有更新項目。ZIP 放在本倉庫的
[GitHub Releases](https://github.com/qoli/syncnext-api/releases)，標籤為 `desktop-<建置編號>`。

清單由相鄰的 SyncnextDesktop 專案管理。發布腳本先上傳 ZIP 並核對公開下載內容，
再替換本機清單。只在 ZIP 可下載後才推送對應清單到 `main`。請保留原始位元組，
不要直接編輯或格式化 XML。此檔案不屬於 Notion 匯出範圍。

## Notion 資料同步

[Download JSON workflow](.github/workflows/ci.yml) 透過本地 Bun 匯出工具讀取 Notion，
再自動提交產物；觸發方式、排程與額外 app-version 更新以 workflow 為準。
Notion 表與輸出檔案對應只維護於
[export-json.ts](notion-api-worker/src/export-json.ts)。正式來源資料依 owning Notion
表更新，不手動更動匯出成品。

需要明確刷新本機 JSON 時：

```sh
cd notion-api-worker
bun install --frozen-lockfile
bun run export-json -- --out-dir ..
```

這會連線 Notion 並改寫本機 payload。修改後逐檔以 `python3 -m json.tool <file>`
檢查格式，再檢閱差異。一般文件清理不執行匯出或 dispatch workflow。

Notion wrapper 的路由以 [src/index.ts](notion-api-worker/src/index.ts) 為準，
不沿用舊 splitbee hosted API 的部署說明。上游 credits：Timo Lins、Tobias Lins、
Travis Fischer；來源為 [splitbee/notion-api-worker](https://github.com/splitbee/notion-api-worker)。
