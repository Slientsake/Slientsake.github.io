---
title: Hello, World —— 博客 2.0 重新开张
date: 2026-12-16 14:30:00
updated: 2026-12-16 14:30:00
categories:
  - 随笔
tags:
  - Hexo
  - Butterfly
  - 博客
description: 折腾了一下午，把 2021 年那个只有 Hello World 的 Hexo 默认脚手架，换成了现在的样子。记录一下这次改版做了什么、怎么做到的，以及以后怎么在这里写文章。
hidden: true
cover: /img/cover-1.svg
top_img: /img/banner-page.svg
---

> 从 2021 年那篇默认的 "Hello World" 到这一篇，中间隔了五年多。博客终于不再是 Hexo 出厂设置了。

## 为什么要改

原来的站点是 2021 年 `hexo init` 直接生成的产物：landscape 默认主题、站点标题还叫 `Hexo`、唯一一篇文章是官方的欢迎示例。说它是博客，不如说是"占了个坑"。

这次干脆推倒重来，目标很简单：

- **好看**：极光渐变风格 Banner + 卡片式首页 + 深色模式
- **好用**：本地搜索、文章目录、阅读模式、字数统计、404 页面一个不少
- **好写**：源码即仓库，写完 Markdown `git push`，GitHub Actions 自动构建部署

## 现在的样子

首页顶部是极光夜空风格的 Banner，副标题会循环打字；文章以卡片形式排列，每篇有独立的渐变封面。右下角一排小按钮可以切换深色模式、进入阅读模式、回到顶部。

侧边栏放了公告、最近文章、分类、标签、归档和站点信息，其中「运行时间」从 2021 年 4 月 26 日算起——那是第一篇 Hello World 的日子。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 框架 | Hexo 8 |
| 主题 | Butterfly 5.7 |
| 搜索 | hexo-generator-searchdb（本地搜索，无需后端） |
| 部署 | GitHub Actions → GitHub Pages |
| 评论 | 暂未开启 |

字体图标、Fancybox、Share.js 等第三方静态资源全部本地化打包，不依赖公共 CDN，访问更稳。

## 以后怎么写作

在本地写好一篇 Markdown 放进 `source/_posts/`，推送到 `main` 分支就行：

```bash
npx hexo new post "我的新文章"
# 编辑 source/_posts/我的新文章.md
npx hexo server   # 本地预览 http://localhost:4000
git add . && git commit -m "post: 我的新文章" && git push
```

推送之后 Actions 会自动执行 `hexo generate` 并发布到 GitHub Pages，通常一两分钟生效。每篇文章用 front-matter 声明分类、标签和封面即可，例如这篇：

```yaml
---
title: Hello, World —— 博客 2.0 重新开张
date: 2026-12-16 14:30:00
categories: [随笔]
tags: [Hexo, Butterfly, 博客]
cover: /img/cover-1.svg
---
```

{% note info %}
评论系统、访问统计还留着空位。如果你觉得哪里可以更好看、更好用，欢迎到 GitHub 提 issue 或者发邮件告诉我。
{% endnote %}

## 接下来

- 把 CSDN 上的旧笔记挑一些整理迁移过来
- 写一些大模型应用和医学影像相关的内容
- 慢慢把这里填满

最后用一句话收尾：

> Do your own things.
