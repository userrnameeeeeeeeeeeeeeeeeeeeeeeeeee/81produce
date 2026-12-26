# 81 Produce 2026 男性聲優共同出演網絡分析

## 專案內容
- `index.html`：互動式網絡視覺化網站
- `data.json`：由 Excel 工作表整理並計算中心性與社群分群後的資料

## 本機預覽
1. 將此資料夾下載並解壓縮。
2. 使用 VS Code 開啟資料夾。
3. 安裝 Live Server 擴充套件。
4. 在 `index.html` 按右鍵，選擇 **Open with Live Server**。
5. 網站即可在瀏覽器開啟。也可直接以瀏覽器開啟 `index.html`；若瀏覽器限制本機 `fetch`，請使用 Live Server。

## GitHub Pages 發布
1. 登入 GitHub，按右上角 `+` → `New repository`。
2. Repository name 輸入 `81produce-2026-network`，選擇 Public，按 `Create repository`。
3. 在新 repo 頁面選 `Add file` → `Upload files`。
4. 上傳 `index.html` 與 `data.json`（或將本資料夾內兩個檔案拖入）。
5. 按 `Commit changes`。
6. 進入 repo 的 `Settings` → `Pages`。
7. 在 `Build and deployment` 的 Source 選 `Deploy from a branch`。
8. Branch 選 `main`，資料夾選 `/ (root)`，按 `Save`。
9. 等待部署完成，網址通常為 `https://你的GitHub帳號.github.io/81produce-2026-network/`。
10. 回到 `Settings` → `Pages`，複製實際顯示的網址；repo 連結為 `https://github.com/你的GitHub帳號/81produce-2026-network`。

## 節點與關係定義
- 節點：目前至少有一筆出演紀錄的 81 Produce 男性聲優（由「出演明細」表的聲優ID去重）。
- 邊：兩位聲優至少共同出演一部收錄作品，即建立一條無向邊。
- 權重：兩位聲優共同出演的不同作品數（「關聯邊表」的 weight）。
- 未出現在網絡的官方名單成員，不代表沒有合作，只代表目前版本沒有收錄到出演紀錄。

## 分析方法
- Degree：直接合作對象數。
- Weighted Degree：合作權重總和，反映合作作品累積量。
- Betweenness centrality：節點作為其他節點最短路徑中介的程度。
- Closeness centrality：節點到其他可達節點的平均距離之倒數概念。
- Eigenvector centrality：與重要節點連結也會提高分數。
- 社群：使用加權模組度的 greedy modularity 社群偵測。

## 研究限制
資料來源 Excel 標示為 2026-12-02 初版、部分核對、非全年完整資料。結論應限定於目前收錄範圍。
