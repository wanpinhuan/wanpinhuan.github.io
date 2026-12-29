---
title: Milo 是一款轻量的 Hexo 博客主题部署教程
date: 2026-12-23 16:17:00
categories:
  - Hexo教程
tags:
  - Hexo
  - 博客主题
cover: https://raw.githubusercontent.com/twhao/hexo-theme-milo/v0.6.0/docs/images/guide/home-zh.jpg
---

# Milo
简体中文 · [English](README.en.md)

Milo 是一款轻量的 Hexo 博客主题。它把文章和个人主页放在首位，使用 EJS、CSS 和原生 JavaScript，页面随屏幕尺寸调整。

[在线 Demo](https://demo.tanwenhao.com) · [完整使用指南](docs/zh-CN/README.md) · [配置参考](docs/zh-CN/configuration.md)



截图展示 Milo v0.6.1。更多功能截图见[使用指南](docs/zh-CN/README.md)。

## 功能概览
- 简体中文和英文界面，浅色、深色及跟随系统模式。
- 文章封面与摘要、预生成 WebP、目录、阅读进度、代码复制与可选灯箱。
- 作者卡片、自定义菜单与社交链接、静态全文搜索、归档、分类和标签。
- 内置 Atom 订阅、分享元数据及可选 Disqus 评论。

## 快速开始
需要 Node.js、npm 和一个可构建的 Hexo 站点。Git 安装还需要 Git。Milo 声明 Node.js 18+，Hexo 8.1.2 要求 Node.js 20.19+。建议使用仍受支持的 Node.js LTS，已验证 Node.js 22、24、26 和 Hexo 8.1.2。初次使用 Hexo 可从[新建站点](docs/zh-CN/README.md#安装与入门)开始。

### 用 npm 安装
在 Hexo 站点根目录执行：
```sh
npm install hexo-theme-milo
