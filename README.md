
# 文化創意與設計學系｜系網

純 HTML、CSS 與 JavaScript 製作，無需建置步驟或安裝套件。直接以瀏覽器開啟 index.html 可預覽。

## 榮譽牆

作品資料集中在 app.js 的 works 陣列。每筆資料包含名稱、學生、獎項、類別、年份及簡介，新增後會自動提供關鍵字搜尋、類別和年份篩選，以及作品詳情視窗。現有內容是展示用範例，正式使用前請核對系名、地址、聯絡方式、活動資訊及獲獎資料。

## GitHub 與 Render

1. 在 GitHub 建立空白 repository，將本資料夾內容上傳到預設分支。
2. 在 Render Dashboard 選擇 New → Blueprint，連結此 GitHub repository。
3. Render 會讀取 render.yaml，建立 Static Site，發布目錄為 repository 根目錄。
4. 部署完成後 Render 會提供 onrender.com 網址。之後 push 到已連線分支即可自動更新。

若使用 Render 的 New → Static Site，Publish Directory 設為 .，Build Command 留空。
