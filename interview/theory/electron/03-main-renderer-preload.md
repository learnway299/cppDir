# 03 - Main / Renderer / Preload

## 核心概念

三个角色：

| 角色 | 运行环境 | 典型职责 |
|------|----------|----------|
| **Main** | Node.js | 应用生命周期、创建窗口、菜单/托盘、文件系统、自动更新、IPC 服务端 |
| **Renderer** | Chromium 页面 | UI、DOM、前端框架；默认**无**完整 Node |
| **preload** | 窗口加载前脚本 | 在隔离环境下，用 `contextBridge` 向页面暴露**有限** API |

```
app.whenReady()
  → new BrowserWindow({ webPreferences: { preload, contextIsolation, sandbox }})
  → loadURL / loadFile
  → preload 执行 → 页面脚本执行
```

---

## Main 进程要点

- 单例 `app`：`ready`、`window-all-closed`、`activate`（macOS）  
- `BrowserWindow` 管理窗口；关闭策略影响托盘常驻  
- **阻塞 Main = 全应用卡顿**（含所有窗口）  
- 可 `utilityProcess` / 业务子进程拆重活（视版本）  

---

## Renderer 要点

- 每个窗口（或视图）通常对应渲染内容  
- 崩溃一般可隔离到该 WebContents，Main 仍在  
- 通过暴露的 bridge 调系统能力，而不是直接 `require('fs')`  

---

## Preload 要点

| 原则 | 说明 |
|------|------|
| 越薄越好 | 只做转发与参数校验 |
| `contextBridge.exposeInMainWorld` | 向页面暴露纯数据/函数 |
| 不要把整个 `ipcRenderer` 扔给页面 | 防止任意频道通信 |
| 与页面隔离 | `contextIsolation: true` 时页面改不了 preload 闭包 |

---

## 生命周期口述

1. 启动 Main → `app.ready`  
2. 创建 BrowserWindow，指定 preload  
3. 加载页面；preload 先于页面脚本  
4. 用户交互 → IPC → Main 执行 → 回传  
5. 关窗 / `before-quit` → 清理托盘、子进程  

---

## 常见面试题

**Q1：为什么需要 preload？**  
答：在安全隔离下，给页面受控的原生能力入口，避免 `nodeIntegration: true`。

**Q2：Main 和 Renderer 谁能碰文件系统？**  
答：默认应在 Main（或受控桥）；Renderer 直接 fs 是过时危险模式。

**Q3：一个应用几个 Main？**  
答：一个主进程；可多窗口多 Renderer。

---

## 实战要点

- 窗口配置集中管理，禁止每个窗随手开 Node。  
- preload 类型用 TS 声明，避免页面乱调。  

---

## 下一步

- [04-event-loop-and-events.md](04-event-loop-and-events.md)
