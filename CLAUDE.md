# 部落格整理規則（給 LLM / AI agent 讀）

這是一個 Obsidian 筆記庫（`content/`），用 Quartz 發佈到 GitHub Pages。
作者專注寫作；你（LLM）負責整理標籤與交叉引用。

## 鐵則
1. **不改寫作者的文字。** 只能動 frontmatter 的 `tags`，以及在正文中加上 `[[連結]]`。
2. **只提議，不自動 commit / push。** 修改留在工作目錄，由作者用 `git diff` 審查。
3. 一次任務結束時，列出「改了哪些檔案、為什麼改」。

## 目錄結構
- `content/posts/`：文章
- `content/concepts/`：概念頁（一個概念一頁，文章連到它）
- `content/templates/`、`content/private/`：不會發佈
- `content/private/標籤清單.md`：**標籤的唯一詞彙表**

## 文章 frontmatter 格式
```yaml
---
title: 標題
date: YYYY-MM-DD
description: 一句話摘要（可留空）
tags:
  - 標籤
---
```

## 標籤規則
- 新增標籤前先查 `content/private/標籤清單.md`，優先重用。
- 同義詞只留一種寫法（例如不要同時有 AI、ai、人工智慧）。
- 每篇文章 2–5 個標籤。
- 新增了標籤，就同步更新標籤清單。

## 交叉引用規則
- 使用 Obsidian 格式 `[[資料夾/檔名]]` 或 `[[資料夾/檔名|顯示文字]]`。
- 正文提到已存在的概念頁或文章時，首次出現處加上連結。
- 某個概念在 3 篇以上文章出現、但還沒有概念頁時，**提議**建立 `content/concepts/<概念>.md`（先問作者）。
- 概念頁底部維護「出現在：」清單，列出相關文章。

## 定期檢查項目
- 壞連結（指向不存在的檔案）
- 孤立文章（沒有任何連入或連出）
- 缺少 `title` / `date` / `tags` 的文章
- 標籤是否都在標籤清單內

## 語言
全站使用繁體中文（台灣用語）。
