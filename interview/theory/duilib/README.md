# Duilib 框架知识

## 概述

Duilib 是 Windows 平台下的轻量级 DirectUI 框架，采用"无句柄控件"设计——整个窗口只有一个 HWND，所有 UI 控件均为逻辑绘制。广泛应用于国内 IM 客户端、安全软件、工具类桌面应用。

---

## 主题列表 (18 个主题)

### 基础层

| # | 文件 | 主题 | 核心内容 |
|---|------|------|----------|
| 01 | 01-architecture.md | 框架概述与架构 | DirectUI 理念、单 HWND 架构、与 Win32/MFC 对比、源码结构 |
| 02 | 02-message-loop.md | 消息循环与窗口机制 | CPaintManagerUI 核心角色、Windows 消息泵、WndProc 分发流程 |
| 03 | 03-xml-layout.md | XML 布局与控件树 | XML 解析流程、控件工厂模式、控件树构建、布局计算 |
| 04 | 04-control-system.md | 控件体系 | CControlUI 基类设计、继承层次、属性系统 |
| 05 | 05-event-notify.md | 事件与通知机制 | Notify 机制、INotifyUI 接口、DUI_MSGTYPE、事件分发 |

### 进阶层

| # | 文件 | 主题 | 核心内容 |
|---|------|------|----------|
| 06 | 06-rendering.md | 渲染机制与自绘 | GDI/GDI+ 双缓冲、DoPaint 流程、脏区域、Alpha 混合 |
| 07 | 07-custom-control.md | 自定义控件开发 | 继承扩展、重写关键虚函数、注册控件工厂 |
| 08 | 08-layout-manager.md | 布局管理器 | 水平/垂直/Tile/Tab 布局、布局算法、自适应 |
| 09 | 09-resource-skin.md | 资源管理与换肤 | 图片加载、资源路径解析、全局样式、动态换肤 |

### 深度层

| # | 文件 | 主题 | 核心内容 |
|---|------|------|----------|
| 10 | 10-performance.md | 性能优化 | 减少重绘、延迟布局、虚拟列表、内存优化 |
| 11 | 11-thread-ui.md | 多线程与 UI 更新 | PostMessage 回主线程、异步加载、线程安全 |
| 12 | 12-common-issues.md | 常见问题与调试 | 内存泄漏、控件查找、消息吞噬、DPI 适配 |
| 13 | 13-history-and-forks.md | 版本与分支 | 原版、公司分支、与 SOUI 的边界 |
| 14 | 14-native-hwnd.md | 原生子窗口 | CEditUI、RichEdit、滚动错位 |
| 15 | 15-input-dragdrop.md | 输入法、光标与拖放 | IME 位置、OLE 拖放、UIPI |
| 16 | 16-borderless-window.md | 无边框窗口 | 拖动缩放、阴影、菜单、托盘 |
| 17 | 17-interview-qa.md | 面试题汇总 | 高频题与追问链 |
| 18 | 18-practice-scenarios.md | 实战场景 | 列表卡顿、换肤闪、错位、线程崩溃 |

---

## 学习路径

1. **入门**（01-05）：理解 Duilib 整体架构和核心机制
2. **进阶**（06-09）：掌握渲染原理和自定义开发能力
3. **深入**（10-12）：具备性能优化和问题排查能力
4. **补充**（13-18）：分支差异、子 HWND、输入拖放、无边框窗口，以及考前题和场景

---

## 面试高频考点

- DirectUI 与传统控件的本质区别
- CPaintManagerUI 的核心职责
- XML 解析到控件树的完整流程
- 消息从 WndProc 到控件的分发路径
- 双缓冲绘制原理
- 自定义控件的开发步骤
- 大数据量列表的性能优化方案
- 原版 Duilib、公司分支与 SOUI 的差别
- CEditUI 子窗口为何存在、滚动后为何错位
- 无边框窗口的 NCHITTEST、阴影和 UIPI 拖放
