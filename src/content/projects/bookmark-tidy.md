---
title: "Bookmark Tidy"
slug: bookmark-tidy
published: 2026-12-12
draft: false
description: "纯本地的浏览器收藏夹整理插件，零后端零 API，所有改动先出建议清单、人工确认后才应用，并可一键撤销。"
status: "developing"
tags:
  - JavaScript
  - 浏览器扩展
  - Manifest V3
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/Bigzzh2022/bookmark-tidy"
---

纯本地的浏览器收藏夹整理插件（Manifest V3，支持 Chrome / Edge）。零后端、零 API、零运行成本，所有改动先生成建议清单、人工勾选后才应用，应用前自动备份，可一键撤销。

## 功能

- **标题清洗**：正则去除「(3 封私信)」「【5 条消息】」类噪声，超长标题截短
- **去重**：URL 剔除 `utm_*`、`fbclid` 等跟踪参数后归一化比对，支持精确与近似重复分组
- **死链三态**：区分页面失效、整站疑似失效、暂时不可达/反爬，默认只勾选确认失效项
- **账号与版本链接标记**：识别带身份参数的链接、特定语言/版本页，给出改存建议
- **AI 自动归类**：支持 DeepSeek / OpenAI / Ollama / Gemini 等端点，先 review 再应用，密钥只存本机
- **导入导出**：标准 NETSCAPE 书签 HTML，保留 `ADD_DATE` 与 favicon
- **可逆**：每批改动先抓取逆操作快照，一键撤销
