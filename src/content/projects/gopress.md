---
title: "GoPress"
slug: gopress
published: 2026-11-21
draft: false
description: "基于 Go、React 与 MySQL 的全栈博客系统，包含公开阅读站点与完整后台管理。"
status: "developing"
tags:
  - Go
  - React
  - MySQL
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Bigzzh2022/GoPress"
---

基于 Go、React 与 MySQL 的现代全栈博客，包含公开阅读站点与完整后台管理。

## 技术栈

- **后端**：Go、Gin、GORM、JWT、goldmark、bluemonday
- **前端**：React 19、Vite、TypeScript、Tailwind CSS、Ant Design 5
- **状态与编辑器**：Zustand、TanStack Query、Vditor、react-markdown、highlight.js
- **基础设施**：MySQL 8.0、Redis、Docker Compose、Nginx

## 快速启动

```bash
cp .env.example .env      # 先把 .env 中的占位值替换为真实密钥
openssl rand -hex 32      # 生成 JWT_SECRET
docker compose up --build -d
```

- 博客首页：`http://localhost:3000`
- 后台管理：`http://localhost:3000/admin`
