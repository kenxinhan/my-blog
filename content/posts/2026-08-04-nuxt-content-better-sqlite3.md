---
title: 记录一个构建报错：Nuxt Content 需要 better-sqlite3
description: 搭建博客时遇到 Nuxt Content 依赖缺失，记录排查过程。
date: 2026-08-04
tags:
  - 开发
---

# 记录一个构建报错：Nuxt Content 需要 better-sqlite3

搭建这个博客的时候，第一次跑 `npm run dev`，页面能打开，但控制台报了一个错：

```
Nuxt Content requires better-sqlite3 module to operate.
```

## 问题

Nuxt Content 3 在开发模式下使用 SQLite 作为内容查询的存储引擎，需要 `better-sqlite3` 这个原生模块。它没有被自动安装。

## 解决方案

```bash
npm install better-sqlite3
```

重新启动就正常了。

## 小结

这种报错信息里其实已经给出了答案——`requires ... module to operate` 就是在告诉你少了哪个依赖。遇到陌生的报错，先读原文，通常比搜索快。
