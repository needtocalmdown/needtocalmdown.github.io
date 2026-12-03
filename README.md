# 博客

这是一个用 Jekyll 和 Minima 构建的 Markdown 博客，由 GitHub Pages 从 `main` 分支根目录部署。

## 发布文章

只把准备公开的定稿放进 `_posts/`。草稿和私人笔记留在本地，不要提交到公开仓库。新建 `YYYY-MM-DD-slug.md`，例如：

```markdown
---
layout: post
title: 文章标题
slug: example
---

正文。
```

提交到 `main` 后，在仓库的 Actions 页面确认 Pages 部署成功，再检查首页和文章链接。

## 分类

在文章开头加 `categories: [分类名]`，例如 `categories: [站点记录]`。首页自动显示有文章的分类，未填分类的文章归入「未分类」。

## 撤回或回滚

要撤下文章，在 `main` 删除对应的 Markdown 文件并提交；要撤销一次修改，提交反向变更（`git revert`）。等待重新部署后检查页面。仓库是公开的，删除文件不会清除 Git 历史。
