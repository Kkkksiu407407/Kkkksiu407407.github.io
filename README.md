# kk — Freelance 作品集網站

本地檔案，未發布。全部自包含 HTML/CSS/JS，唔使安裝、離線雙擊 `index.html` 就開到。

## 檔案結構

```
freelance-portfolio/
├── index.html                          ← 作品集主頁
├── README.md                           ← 本文件
└── demos/
    ├── curling-clash/index.html        ← Curling Clash 冰壺遊戲
    ├── engineering-calculator/index.html ← 工程計算小工具
    ├── shift-planner/index.html        ← 更表小工具
    └── reaction-game/index.html        ← 反應速度小遊戲
```

## 發布前要改嘅嘢

打開 `index.html`，搜尋「待填」，換返真實聯絡方式：

- 電郵
- WhatsApp 號碼（唔想公開可以刪走嗰行）
- GitHub 用戶名

## 免費發布方法

### 方法一：GitHub Pages（推薦，免費）

1. 登入 GitHub，開一個新的公開（public）repo，例如 `portfolio`。
2. 將呢個資料夾入面嘅所有檔案（`index.html`、`demos/` 等）上載到 repo 根目錄。
   - 網頁上載：repo 頁面 → Add file → Upload files，拖入檔案同資料夾。
   - 或者用 git：`git init` → `git add .` → `git commit` → push 上 GitHub。
3. repo 頁面 → Settings → Pages → Source 揀 `Deploy from a branch`，Branch 揀 `main` / `(root)`，Save。
4. 等一兩分鐘，網站會喺 `https://<GitHub用戶名>.github.io/portfolio/` 上線。
5. 之後改檔案再 push，網站會自動更新。

### 方法二：Netlify Drop（免費，唔使寫指令）

1. 去 https://app.netlify.com/drop
2. 將整個 `freelance-portfolio` 資料夾拖入去。
3. 即刻得到一個 `https://xxxx.netlify.app` 網址；註冊免費帳號可以改網址名同長期保留。

### 方法三：Vercel / Cloudflare Pages（免費）

- Vercel：https://vercel.com 註冊後 Import GitHub repo，Framework 揀 Other，直接 Deploy。
- Cloudflare Pages：https://pages.cloudflare.com 連接 GitHub repo 或直接上載資料夾。

## 注意

- 全部作品係靜態檔案，唔需要伺服器同資料庫，任何靜態網站寄存都放得。
- 更表小工具嘅資料儲存在用戶自己瀏覽器（localStorage），唔會上傳。
- 工程計算小工具嘅結果只供初步參考，頁面已註明須按工作守則核實。
