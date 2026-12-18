---
title: "Bigzzh 的博客"
slug: bigzzh-blog
published: 2026-12-18
draft: false
description: "本站源码：基于 Astro + Firefly 主题构建，部署在 Cloudflare Workers，推送即自动构建发布。"
status: "published"
tags:
  - Astro
  - Cloudflare
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Bigzzh2022/bigzzh-blog"
  - label: "在线访问"
    icon: "material-symbols:public"
    value: "https://bigzzh-blog.2896780219.workers.dev"
---

本站的源代码仓库。

## 技术栈

- **框架**：Astro 7 + Svelte islands
- **主题**：Firefly（基于 Fuwari 二次开发）
- **搜索**：Pagefind
- **部署**：Cloudflare Workers（Git 集成，`pnpm build` + `npx wrangler deploy`）

## 写作流程

在 `src/content/posts/` 下新建 Markdown 文件，推送到 `main` 分支，Cloudflare 自动构建并发布。
