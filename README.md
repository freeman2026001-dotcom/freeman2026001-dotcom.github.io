# 我的积累

个人博客，基于 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod)，通过 GitHub Actions 自动发布到 GitHub Pages。

## 写新文章

在 `content/posts/` 下新建一个 `.md` 文件：

```markdown
---
title: "文章标题"
date: 2026-12-01T20:00:00+08:00
tags: ["标签1", "标签2"]
summary: "一句话摘要"
---

正文用 Markdown 写。
```

提交并 push 到 `main` 分支，几分钟后自动上线。草稿可以在头部加 `draft: true`。

## 本地预览（可选）

```bash
git clone --depth 1 https://github.com/adityatelange/hugo-PaperMod themes/PaperMod
hugo server
```
