# Canta Per Me

个人博客。Hugo + PaperMod，纯白极简。

线上：https://lllyteins.github.io/

## 本地写文章

```bash
# 新建一篇
hugo new content posts/my-new-post.md

# 本地预览（含草稿）
hugo server -D
# → http://localhost:1313/
```

文章放 `content/posts/`，front matter：

```yaml
---
title: "标题"
date: 2026-01-01
draft: false
tags: ["rust", "systems"]
summary: "列表页显示的一句话摘要"
---
```

## 部署

推送到 `master` 即可，GitHub Actions 自动构建并发布：

```bash
git add .
git commit -m "post: 新文章标题"
git push
```

## 改样式

所有定制都在 `assets/css/extended/custom.css`，主题本身不要改（升级会覆盖）。
目前的方向：纯白背景、衬线标题、去卡片、细分隔线、正文最大宽度 720px。

## 目录

```
hugo.yaml                  站点配置
content/posts/             文章
assets/css/extended/       自定义样式（唯一的样式改动处）
themes/PaperMod            主题（git submodule）
.github/workflows/         自动部署
```

更新主题：

```bash
git submodule update --remote themes/PaperMod
```
