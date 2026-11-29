# 01 - 历史与主流版本特性

## 核心概念

**Electron**（早期 **Atom Shell**）用 **Chromium** 做界面渲染、**Node.js** 做主进程与系统能力，让 Web 技术栈开发跨平台桌面应用。

一句话：**用网页技术写桌面壳，内核是浏览器 + Node。**

> 版本号随发行很快变化；面试抓 **能力里程碑与安全默认值**，不必背每一个 patch。

---

## 发展脉络（简述）

| 阶段 | 要点 |
|------|------|
| 2013 前后 | GitHub 为 Atom 编辑器打造 Atom Shell |
| 2015 | 更名为 **Electron**，生态独立扩张 |
| 中期 | VS Code、Slack、Discord 等带火「Web 做桌面」 |
| 安全转向 | 逐步收紧 Renderer 的 Node 能力，推广 preload + contextBridge |
| 今日 | 仍跟 Chromium/Node 火车；与 Tauri/WebView2 等形成选型竞争 |

**版本怎么说**：Electron 大版本 ≈ 绑定的 Chromium 大版本能力 + Node 版本 + Electron API 变更。升级要同时看三方 breaking changes。

---

## 主流版本特性（按能力归纳）

### 早期（nodeIntegration 宽松时代）

| 特性 | 说明 |
|------|------|
| Renderer 可直接 `require('fs')` | 开发爽，但页面 XSS ≈ 系统权限 |
| `remote` 模块流行 | Renderer 直接调主进程对象，易埋序列化/死锁/安全坑 |
| 快速出产品 | 生态与示例以此为主，大量遗留项目仍可见 |

### 安全默认值收紧（面试最爱问）

| 方向 | 说明 |
|------|------|
| `nodeIntegration` 默认 false | Renderer 不再默认拥有完整 Node |
| `contextIsolation` 默认 true | preload 与页面 JS 世界隔离 |
| `sandbox` 推荐/默认演进 | Renderer 更接近浏览器沙箱模型 |
| **`remote` 弃用/移除** | 改为显式 IPC；减少隐式跨进程对象 |
| preload + `contextBridge` | 唯一推荐的「有限 API 暴露」方式 |

### 工程与平台能力演进（近年共性）

| 方向 | 说明 |
|------|------|
| 多窗口 / `BrowserView` / WebContentsView | 复杂壳布局更灵活（API 名称随大版本演进） |
| 原生主题 / 暗色 | 更好跟随系统 appearance |
| 协议与深层链接 | `protocol`、自定义 scheme、open-url |
| 自动更新 | 与 Squirrel / electron-updater 等方案成熟 |
| 性能相关 API | 指标、进程指标、BG throttling 等可观测性增强 |
| ESM / 现代打包 | 主进程与构建工具链向现代 JS 靠拢（视版本） |

### 与 Chromium/Node 火车

| 点 | 面试口径 |
|----|----------|
| 安全补丁 | 旧 Electron = 旧 Chromium CVE |
| Web API | 新 CSS/JS 能力随 Chromium 升级而来 |
| Native 模块 | Node ABI 变了要重编 `node-gyp` 模块 |

---

## 和 Qt / CEF 的历史定位差

| | Electron | Qt | CEF |
|---|----------|-----|-----|
| 起源目标 | Web 技术做桌面应用 | C++ 跨平台 GUI | C++ 嵌浏览器 |
| 主语言 | JS/TS | C++/QML | C++ 宿主 + Web 内容 |
| 包体 | 自带 Chromium，偏大 | 相对可控 | 同样 Chromium 级 |

---

## 常见面试题

**Q1：Atom Shell 和 Electron？**  
答：同一路线产品更名；现统称 Electron。

**Q2：为什么说「升级 Electron 很痛苦」？**  
答：Chromium + Node + Electron API 三线变更；安全默认值变了要改架构（去 remote、加 bridge）；native 模块要重编。

**Q3：举一个破坏性安全变化？**  
答：`remote` 弃用 + `contextIsolation` 默认开启，逼项目改用 IPC 白名单 API。

---

## 实战要点

- 新项目按**当前安全默认值**起盘，不要抄 2017 年教程的 `nodeIntegration: true`。  
- 升级前读 Release notes 的 Breaking Changes，并回归 IPC/登录/更新/原生模块。  

---

## 下一步

- [02-architecture.md](02-architecture.md)
