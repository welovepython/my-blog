# 我的部落格

Obsidian 寫作 → GitHub → Quartz → GitHub Pages

## 第一次設定

1. 在 GitHub 建立一個**空的** repo（例如 `my-blog`）。
2. 在本資料夾執行：
   ```bash
   git init -b main
   git add .
   git commit -m "init blog"
   git remote add origin https://github.com/<你的帳號>/my-blog.git
   git push -u origin main
   ```
3. 到 GitHub repo 的 **Settings → Pages → Source**，選 **GitHub Actions**。
4. 到 **Actions** 分頁等待部署完成，網站位於 `https://<你的帳號>.github.io/my-blog/`。

## 用 Obsidian 寫作

- 用 Obsidian「開啟資料夾作為庫」，選本資料夾裡的 **`content/`**。
- 設定 → 檔案與連結：「新連結格式」選「相對於庫的絕對路徑」，並開啟「使用 [[Wikilinks]]」。
- 設定 → 核心外掛：開啟「範本」，範本資料夾指向 `templates`。
- 新文章從 `templates/文章範本.md` 建立。

## 日常發佈

```bash
git diff            # 審查修改
git add -A
git commit -m "新增文章：xxx"
git push            # 自動部署
```

## 本地預覽（選用）

需要 Node.js 22.22+ 與 npm 10.9.2+。另外 clone 一份 Quartz 當預覽引擎（不放進本 repo）：

```bash
git clone https://github.com/jackyzha0/quartz.git ~/quartz-preview
cd ~/quartz-preview && npm install && npx quartz plugin install
rm -rf content && ln -s /path/to/my-blog/content content
cp /path/to/my-blog/quartz.config.yaml .
npx quartz build --serve     # 開 http://localhost:8080
```

## 用 LLM 整理標籤與連結

用 Claude Code 之類的工具在本資料夾執行，它會讀取 `CLAUDE.md` 的規則。例如：

> 檢查所有文章的標籤是否符合標籤清單，並提議該加的 [[連結]]。

修改會留在工作目錄，用 `git diff` 審查後再 commit。
