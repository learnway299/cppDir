# Electron 框架考察

跨平台桌面应用框架面试专项 — 基于 Chromium + Node.js，由浅入深覆盖历史版本、进程架构、事件系统、IPC/安全、实战与性能。

> 对照阅读：  
> - [qt-framework/](../qt-framework/)（原生/自有控件跨平台 GUI）  
> - [cef/](../cef/)（C++ 嵌入 Chromium）  
> - [frontend-container/05-electron.md](../frontend-container/05-electron.md)（容器对比中的概览；本目录为完整专项）

---

## 主题列表 (11 个主题)

### 基础层

| # | 文件 | 主题 | 核心内容 |
|---|------|------|----------|
| 01 | [01-history-and-versions.md](01-history-and-versions.md) | 历史与版本特性 | Atom Shell→Electron、主流大版本与安全默认值演进 |
| 02 | [02-architecture.md](02-architecture.md) | 底层架构 | Chromium+Node、与 Qt/CEF/Tauri 定位 |
| 03 | [03-main-renderer-preload.md](03-main-renderer-preload.md) | 三层职责 | Main / Renderer / preload 生命周期 |
| 04 | [04-event-loop-and-events.md](04-event-loop-and-events.md) | 事件系统 | 多事件循环、app/BrowserWindow 事件 |

### 进阶层

| # | 文件 | 主题 | 核心内容 |
|---|------|------|----------|
| 05 | [05-ipc-and-context-bridge.md](05-ipc-and-context-bridge.md) | IPC 与桥接 | ipcMain/ipcRenderer、contextBridge、invoke |
| 06 | [06-security-model.md](06-security-model.md) | 安全模型 | 沙箱、隔离、CSP、常见漏洞模式 |
| 07 | [07-native-capabilities.md](07-native-capabilities.md) | 原生能力 | 菜单/托盘/协议/对话框/更新等 |
| 08 | [08-build-packaging.md](08-build-packaging.md) | 构建与打包 | electron-builder/forge、签名分发 |

### 深度层

| # | 文件 | 主题 | 核心内容 |
|---|------|------|----------|
| 09 | [09-theory-interview-qa.md](09-theory-interview-qa.md) | 理论考察题 | 高频概念与追问链 |
| 10 | [10-practice-and-pitfalls.md](10-practice-and-pitfalls.md) | 实战注意与坑 | 工程实践、常见翻车 |
| 11 | [11-performance-optimization.md](11-performance-optimization.md) | 性能问题与优化 | 启动、内存、卡顿、多窗口 |

---

## 学习路径

1. **01 → 04**：版本与定位 → 架构 → 三层模型 → 事件循环  
2. **05 → 08**：IPC/安全 → 原生能力 → 打包  
3. **09 → 11**：理论刷题 → 实战坑 → 性能优化  

---

## 面试高频考点

- Electron = Chromium + Node；Main vs Renderer
- 为何需要 preload + `contextBridge`（相对 `nodeIntegration: true`）
- `remote` 为何被弃用
- IPC：`send`/`on` vs `invoke`/`handle`
- 安全默认值演进（contextIsolation、sandbox）
- 与 Qt / CEF / Tauri 如何选型
- 启动慢、内存高、主进程阻塞的原因与对策

---

## 文件列表

```
electron/
├── README.md
├── 01-history-and-versions.md
├── 02-architecture.md
├── 03-main-renderer-preload.md
├── 04-event-loop-and-events.md
├── 05-ipc-and-context-bridge.md
├── 06-security-model.md
├── 07-native-capabilities.md
├── 08-build-packaging.md
├── 09-theory-interview-qa.md
├── 10-practice-and-pitfalls.md
└── 11-performance-optimization.md
```
