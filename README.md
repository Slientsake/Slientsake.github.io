# Slientsake.github.io

[Slientsake](https://slientsake.github.io) 的个人博客源码。

- **框架**：[Hexo 8](https://hexo.io/)
- **主题**：[Butterfly 5.7](https://butterfly.js.org/)
- **部署**：推送到 `main` 后由 GitHub Actions 自动构建并发布到 GitHub Pages

## 本地开发

```bash
npm install        # 安装依赖
npm run server     # 本地预览 http://localhost:4000
npm run build      # 生成静态文件到 public/
npm run clean      # 清理缓存与 public/
```

## 写文章

```bash
npx hexo new post "文章标题"      # 新建 source/_posts/文章标题.md
```

文章 front-matter 示例：

```yaml
---
title: 文章标题
date: 2026-12-16 14:30:00
categories:
  - 随笔
tags:
  - 标签
description: 摘要，用于首页卡片与 SEO
cover: /img/cover-1.svg
---
```

写完提交并推送，Actions 会自动发布：

```bash
git add . && git commit -m "post: 文章标题" && git push
```

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `_config.yml` | Hexo 站点配置（标题、作者、URL、生成器等） |
| `_config.butterfly.yml` | Butterfly 主题配置（导航、侧边栏、样式、特效等） |
| `source/_posts/` | 文章 |
| `source/about/` | 关于页 |
| `source/img/` | 图片资源（头像、Banner、封面、favicon） |
| `.github/workflows/deploy.yml` | 自动构建部署工作流 |
