# 沐空簡奔

[English](https://jbmnkdesign.com/) · [中文](https://jbmnkdesign.com/zh/) · [中文網誌](https://jbmnkdesign.com/zh/journal/)

## 寫文章

1. 若合夥人還沒有權限，由儲存庫擁有者從 GitHub 的 Settings → Collaborators 發出邀請。
2. 在儲存庫的 Code 頁面選擇 Add file → Create new file。輸入路徑，例如 `_posts/2026-12-06-a-walk-through-the-site.md`。檔名日期可改為發表日期，後面是文章網址使用的英文名稱。
3. 貼上以下格式並改成你的文章。標題、作者及摘要用引號包住。

```markdown
---
title: "文章標題"
author: "作者姓名"
description: "文章列表顯示的簡短摘要"
---

在這裡寫正文，可以用 Markdown 加小標、連結與圖片。
```

4. 要先校稿，可以選擇提交到新分支並開啟 Pull Request。文章合併到 `main` 後，GitHub Pages 會重新部署，並在「誌」依日期顯示文章。儲存庫是公開的，分支與 Pull Request 上的內容也可被瀏覽。未公開的草稿可先在本機或私人文件中撰寫。

## 中英文文章

原有文章預設歸入中文版。在英文文章的檔頭加入 `lang: en`，並使用與中文版不同的檔名，例如 `2026-12-06-a-walk-through-the-site-en.md`。如果兩篇是同一篇文章的譯本，在兩篇的檔頭都加入相同的 `translation_key: a-walk-through-the-site`。文章頁的語言連結就會連到譯本；只有單一語言版本時，會連到另一語言的文章列表。
