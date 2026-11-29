# 04 - 事件系统与事件循环

## 核心概念

Electron 里同时存在多套「循环/事件」心智：

1. **Main：Node 事件循环**（libuv）+ Electron/Chromium 在主进程的消息调度  
2. **Renderer：浏览器事件循环**（task / microtask、DOM 事件）  
3. **Electron 产品事件**：`app`、`BrowserWindow`、`webContents` 上的 EventEmitter 风格 API  

面试说「事件系统」时，要分清是 **DOM 事件**、**Node EventEmitter**，还是 **Electron 生命周期事件**。

```
[Main]
  app.on('ready')
  win.on('closed')
  ipcMain.handle('...')
  ← Node timers / I/O callbacks

[Renderer]
  click / input / fetch callbacks
  ← 浏览器 event loop
  preload 暴露的 API → ipcRenderer.invoke → Main
```

---

## Electron 常用生命周期事件

| 对象 | 事件例子 | 含义 |
|------|----------|------|
| `app` | `ready`、`before-quit`、`will-quit`、`quit`、`activate` | 应用级生死与 macOS 坞点击 |
| `BrowserWindow` | `ready-to-show`、`close`、`closed`、`focus` | 窗口级 |
| `webContents` | `did-finish-load`、`crashed`、`ipc-message` | 页面内容级 |

`close` 可 `event.preventDefault()` 做「点关闭藏托盘」；`closed` 后窗口已销毁，勿再碰引用。

---

## 主进程阻塞与「事件推不动」

Main 里同步狂算或同步大 IO：

- 窗口拖拽、菜单、IPC 响应都会顿  
- 表现像「整个应用卡死」  

对策：异步化、worker/utilityProcess、把重活移出 Main。

---

## Renderer 侧

- 标准 DOM：冒泡/捕获、`addEventListener`  
- 与 React 等合成事件并存时，仍要理解原生冒泡  
- `requestAnimationFrame` / microtask 影响卡顿体感  
- 页面死循环同样卡该窗口，一般不直接冻死 Main（仍可能拖垮机器）  

---

## IPC 也是事件

`ipcMain.on` / `ipcRenderer.on` 是跨进程事件总线；`handle`/`invoke` 是请求-响应糖。详见 [05](05-ipc-and-context-bridge.md)。

---

## 常见面试题

**Q1：Electron 有几个事件循环？**  
答：至少 Main 的 Node 循环与各 Renderer 的浏览器循环；不要当成单一 GUI 泵（对比 Qt 一个 `exec`）。

**Q2：主进程 `while(true)` 会怎样？**  
答：整应用无响应；IPC/窗口事件得不到调度。

**Q3：`close` 和 `closed` 区别？**  
答：`close` 可取消；`closed` 已销毁清理引用。

**Q4：和 Qt 信号槽比？**  
答：Qt 同进程对象信号槽；Electron 跨进程以 IPC 事件为主，页面内才是 DOM/框架事件。

---

## 实战要点

- 生命周期清理：定时器、托盘、全局快捷键在 quit 前卸掉。  
- 避免在 `ready` 前创建窗口。  

---

## 下一步

- [05-ipc-and-context-bridge.md](05-ipc-and-context-bridge.md)
