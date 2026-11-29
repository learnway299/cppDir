# 02 - Electron 底层架构

## 核心概念

Electron = **Chromium（渲染与 Web 平台）** + **Node.js（主进程运行时）** + **Electron 胶水 API**（窗口、菜单、IPC 等）。

```
┌────────────────────────────────────────────┐
│              Electron Application          │
│  Main Process (Node.js + Electron APIs)    │
│       │ IPC / contextBridge 暴露的 API      │
│       ▼                                    │
│  Renderer (Chromium: HTML/CSS/JS/DOM)      │
│  (+ 可选更多 BrowserWindow)                 │
└────────────────────────────────────────────┘
         │
    OS 原生能力 (文件/通知/托盘/…)
```

---

## 分层理解

| 层 | 内容 |
|----|------|
| 应用层 | 你的业务：React/Vue 页面 + 主进程业务服务 |
| Electron API | `app`、`BrowserWindow`、`ipcMain`、`dialog`… |
| Chromium | Blink、V8、网络栈、多进程（内部还有 GPU 等） |
| Node | fs、net、child_process、native addon |
| 操作系统 | Win/macOS/Linux 窗口与权限 |

底层仍是浏览器多进程思想，但产品模型简化成面试常说的 **Main + Renderer（+ preload）**。

---

## 与相近方案对比

| | Electron | Qt | CEF | Tauri |
|---|----------|-----|-----|-------|
| UI | Web | 控件/QML | 嵌入 Web | 系统 WebView + Web UI |
| 主逻辑 | Node/JS | C++ | C++ | Rust |
| 体积 | 大 | 中 | 大 | 相对小 |
| 适合 | 强 Web 生态、快速桌面化 | 性能/工控/复杂原生 UI | 已有 C++ 壳嵌网页 | 要轻、愿写 Rust |

---

## 关键设计取舍

**收益**：一套前端技能跨三平台；Chromium 能力完整；npm 生态。  
**代价**：包体与内存基线高；安全模型必须当浏览器产品做；主进程写不好会卡死全应用。

---

## 常见面试题

**Q1：Electron 底层是什么？**  
答：Chromium 负责界面与 Web；Node 跑在主进程提供系统能力；Electron 提供窗口与 IPC 等桥。

**Q2：和 CEF 架构差在哪？**  
答：CEF 宿主是 C++，页面是客；Electron 应用逻辑主要在 JS，主进程就是 Node。见 [cef/](../cef/)。

**Q3：为什么内存动辄几百 MB？**  
答：Chromium 多进程 + V8 堆基线；再加业务前端框架。需对比空白窗与业务页。

---

## 实战要点

- 架构图先画清：哪些逻辑在 Main，哪些在 Renderer，边界用 IPC。  
- 不要把 Electron 当「能随便 require 的网页」。  

---

## 下一步

- [03-main-renderer-preload.md](03-main-renderer-preload.md)
