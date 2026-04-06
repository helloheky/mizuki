# 🌸 Mizuki 博客主题

<img align='right' src='logo.png' width='200px' alt="Mizuki logo">

一个基于 [Astro](https://astro.build) 构建的现代化、功能丰富的静态博客模板，拥有极致的交互设计与完备的扩展功能。

> 💡 **在线应用实例**：本项目目前驱动着我的个人数字主页与博客系统，欢迎访问体验：[**0ky.top (贺开棪的个人主页)**](https://www.0ky.top/)

[![Node.js >= 20](https://img.shields.io/badge/node.js-%3E%3D20-brightgreen)](https://nodejs.org/)
[![pnpm >= 9](https://img.shields.io/badge/pnpm-%3E%3D9-blue)](https://pnpm.io/)
[![Astro](https://img.shields.io/badge/Astro-5.15.3-orange)](https://astro.build/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.2-blue)](https://www.typescriptlang.org/)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg?logo=apache)](https://opensource.org/licenses/Apache-2.0)

[**🖥️ 在线演示 (Demo)**](https://mizuki.mysqil.com/) | [**📝 官方文档**](https://docs.mizuki.mysqil.com/)

无论是自定义主题、配置特色功能，还是部署到生产环境，您都可以通过阅读全面的官方文档快速上手您的博客搭建之旅。

[📚 阅读完整文档](https://docs.mizuki.mysqil.com/) →

![Mizuki 预览图](./README.webp)

---

## 🚀 最新特性：自动化分辨率适配

> **🎯 智能分辨率算法** - 能够根据设备屏幕分辨率智能适配内容布局，为所有设备提供无死角的最佳阅读体验。

### 🔧 组件配置系统重构
- **统一的配置架构**：全新的模块化组件配置系统，支持组件的动态管理与排序。
- **配置驱动加载**：重构了侧边栏（SideBar）组件，实现完全基于配置的组件加载机制。
- **统一控制开关**：移除了音乐播放器和公告组件的独立开关，统一由 `sidebarLayoutConfig` 进行全局调度。
- **响应式布局适配**：组件全面支持响应式布局，根据设备类型自动调整显示策略。

### 📐 布局系统优化
- **动态侧边栏位置**：支持左/右侧边栏一键切换，布局自动完美适配。
- **智能文章目录定位**：当侧边栏居右时，文章内的目录导航会自动平移至左侧，提供更沉浸的阅读体验。
- **Grid 网格改进**：优化底层的 CSS Grid 布局，彻底解决了容器宽度异常的边缘问题。

---

## ✨ 核心功能矩阵

### 🎨 设计与交互界面
- [x] 基于现代化的 [Astro](https://astro.build) 与原子化 [Tailwind CSS](https://tailwindcss.com) 构建。
- [x] 借助 [Swup](https://swup.js.org/) 实现丝滑的页面过渡与 SPA 级路由动画。
- [x] 完美支持 24 小时动态明暗主题（感知系统偏好）。
- [x] 高度可定制的主题色，配合动态头图 Banner 轮播。
- [x] 沉浸式全屏背景图支持（含轮播、透明度调节与毛玻璃模糊特效）。
- [x] 优雅排版，默认集成 JetBrains Mono 极客字体。

### 🔍 内容与数据检索
- [x] 基于 [Pagefind](https://pagefind.app/) 的高性能本地离线搜索功能。
- [x] [增强型 Markdown 特性](#-markdown-扩展特性)（含代码高亮与复制功能）。
- [x] 交互式侧边栏目录 (TOC)，支持阅读进度自动滚动。
- [x] 自动生成 RSS 订阅源与文章阅读时长估算。
- [x] 完备的文章分类与标签检索系统。

### 📱 专属特色页面
- [x] **番剧追踪页** - 记录与追更你的动漫观看进度及评分。
- [x] **友情链接页** - 采用高颜值卡片化设计展示好友站点。
- [x] **日记/动态页** - 类似社交媒体的时间线流，用于分享生活瞬间。
- [x] **时间轴归档页** - 以清晰的时间线视图结构化展示所有文章。
- [x] **关于我页面** - 高度可定制的个人履历与介绍模块。

### 🛠 底层技术亮点
- [x] 基于 [Expressive Code](https://expressive-code.com/) 的增强型代码块渲染。
- [x] 原生支持 **KaTeX 数学公式** 高性能渲染。
- [x] 深度集成 PhotoSwipe 实现相册级画廊与**图片优化**体验。
- [x] 自动化 **SEO 优化**（自动生成 Sitemaps 与丰富的 Meta 标签）。
- [x] 集成 `Twikoo` 评论互动生态。

---

## 🚀 快速上手

### 📦 环境安装

1. **克隆项目到本地：**
   ```bash
   git clone [https://github.com/helloheky/mizuki.git](https://github.com/helloheky/mizuki.git)
   cd mizuki