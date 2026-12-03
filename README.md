# BATLAB 實驗室網站

腦與AI科技實驗室（國立陽明交通大學 電控工程研究所）網站。
整個網站只有一個檔案 `index.html`，**不需要安裝任何東西或建置**，放上 GitHub Pages 就能使用。
網站上的文字和資料都在 Google 試算表裡維護。

---

## 一、第一次上線（約 10 分鐘）

1. 用**實驗室的 GitHub 帳號**登入 https://github.com
2. 右上角 **＋ → New repository**
   - Repository name：
     - 想要網址是 `https://帳號名.github.io/`，就把 repository 取名為 **`帳號名.github.io`**（推薦）
     - 取其他名字也可以，例如 `website`，網址會變成 `https://帳號名.github.io/website/`
   - 選 **Public**，按 **Create repository**
3. 在新的 repository 頁面點 **uploading an existing file**
4. 點 **choose your files**，選 `index.html`、`README.md`、`og-image.png` 三個檔案 → 開啟
   → 按下方 **Commit changes**
5. 到 **Settings → Pages**
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**、資料夾選 **/(root)** → **Save**
6. 等 1–2 分鐘，重新整理 Settings → Pages，上方會出現網址，就上線了

> 之後每次修改檔案並 Commit，網站約 1 分鐘內會自動更新。

---

## 二、接上 Google 試算表（設定一次，約 5 分鐘）

網站上的文字和資料都改由 Google 試算表管理，之後更新**只要改試算表**，不用碰 GitHub。

1. 把 `BATLAB-data.xlsx` 上傳到實驗室的 Google 雲端硬碟，打開後按 **檔案 → 另存為 Google 試算表**
   （之後用這份 Google 試算表就好，原本的 xlsx 可以刪掉）
2. 右上角 **共用**：
   - 「一般存取權」改成 **知道連結的任何人 → 檢視者**（網站要能讀到資料）
   - 要幫忙維護的成員，另外用 Email 加成 **編輯者**
3. 複製試算表網址中 `/d/` 和 `/edit` 中間那一串，例如
   `https://docs.google.com/spreadsheets/d/`**`1AbCdEfGh...`**`/edit`
4. 到 GitHub 打開 `index.html` → 右上角 ✏️ → 最上面幾行有一行 `const SHEET_ID = "";`，把 ID 貼在兩個引號中間 → **Commit changes**
5. 約 1 分鐘後重新整理網站，內容就是讀試算表的了

> 試算表讀取失敗時（例如共用權限沒開），網站會顯示 `index.html` 內建的資料，不會變成空白。

---

## 三、日常更新：全部在 Google 試算表

| 想改的東西 | 試算表分頁 |
|---|---|
| 網站上所有固定文字：選單、各區塊標題與副標題、按鈕文字、首頁、關於我們、聯絡資訊、頁尾 | 基本資料 |
| 實驗室合照幻燈片 | 合照 |
| 實驗室前身 | 前身 |
| 教授姓名、照片、研究專長、學歷、經歷、榮譽、聯絡方式 | 教授 |
| 課程 | 課程 |
| 常見問題 | 常見問題 |
| 成員、照片、學長姐畢業 | 成員 |
| 最新消息 | 消息 |
| 論文 | 論文 |

填寫規則寫在試算表的「說明」分頁。改完不用存檔，重新整理網站就會更新（偶爾 Google 會延遲幾分鐘）。
格子清空，網站上那一項就跟著消失；分頁資料全刪，那一整區會隱藏。只有試算表整個讀不到時，網站才會顯示 `index.html` 內建的內容。

**只有這些事需要到 GitHub 改 `index.html`：** 換配色（搜尋 `--primary`）、改版面、換試算表（最上面的 `SHEET_ID`）。

---

## 安全須知

- 網站是純靜態網頁，沒有後台、資料庫或登入，別人沒辦法透過網站改到任何東西。
- 能改網站內容的只有：試算表的「編輯者」和 GitHub 帳號。請只把維護的人加成編輯者，GitHub 帳號開啟兩步驟驗證。
- 試算表是「知道連結的任何人都能檢視」，等於公開資料：**不要放手機、學號、住址、未公開的研究資料**。
- 試算表裡填的文字一律當成純文字顯示，連結只接受 http(s) 網址，就算有人填入程式碼也不會被執行。

---

## 四、檔案說明

```
index.html   整個網站（最上面是試算表 ID 設定，接著是樣式、版面、程式）
README.md    這份說明
og-image.png 分享到 LINE、Facebook 時顯示的預覽圖（1200×630）
```

需要放教授照片的話，可以在試算表「教授」分頁填雲端硬碟連結，不用上傳到 GitHub。

## 五、在自己電腦預覽

直接雙擊 `index.html` 就能預覽內建的內容。要預覽試算表的資料，在資料夾裡開終端機執行：

```
python -m http.server 8000
```

然後用瀏覽器打開 http://localhost:8000

## 六、分享預覽與 Google 搜尋

- 網址貼到 LINE、Facebook、Messenger 會顯示 `og-image.png` 和實驗室介紹。想換預覽圖，上傳同名的新圖片覆蓋即可（建議 1200×630）。
- **網址改變時**（例如 repository 改名），打開 `index.html` 搜尋 `batlab819-nycu.github.io/batlab-nycu.github.io`，全部換成新網址。
- 想讓 Google 更快收錄：到 https://search.google.com/search-console 新增網站，用「網址前置字元」方式驗證後，點「網址審查」→ 輸入首頁網址 →「要求建立索引」。

---

### 素材授權

首頁動畫的人頭形狀取自 3D 掃描模型「Lee Perry-Smith head」，作者 Infinite-Realities，以 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) 授權（模型來源：three.js 範例）。使用時需保留這段標示。
