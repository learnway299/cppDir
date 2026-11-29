# 05 - IPC 与 contextBridge

## 核心概念

跨进程通信是 Electron 的神经系统。现代推荐模式：

```
Renderer (页面)
  → window.api.xxx()          // contextBridge 暴露
  → preload 内 ipcRenderer.invoke
  → Main ipcMain.handle
  → 执行特权操作并返回结果
```

---

## API 形态对比

| 模式 | Main | Renderer/preload | 特点 |
|------|------|------------------|------|
| 火忘 | `ipcMain.on` | `ipcRenderer.send` | 单向，无返回值 |
| 请求响应 | `ipcMain.handle` | `ipcRenderer.invoke` | Promise，推荐 |
| 主→渲染 | `webContents.send` | `ipcRenderer.on` | 推送事件 |

**反模式（历史）**：`remote` 让 Renderer 直接拿 Main 对象 — 已弃用，面试要能说危害（安全、序列化、隐藏同步 IPC）。

---

## contextBridge

```text
// preload（示意）
contextBridge.exposeInMainWorld('api', {
  openFile: () => ipcRenderer.invoke('dialog:openFile')
})
```

原则：

1. 只暴露**需要的**函数  
2. 参数校验、频道名白名单  
3. 不直接暴露 `ipcRenderer`  
4. 返回可结构化克隆的数据（避免不可克隆对象）  

---

## 序列化与限制

- 走 IPC 的数据需可克隆（类似结构化克隆算法约束）  
- 函数、DOM 节点、原生句柄不能直接当返回值乱传  
- 大文件用路径/流/临时文件，别塞巨型 Buffer 狂发  

---

## 安全

| 风险 | 缓解 |
|------|------|
| 任意 channel | preload 封装固定 channel |
| XSS 调特权 API | 假设页面不可信；API 最小权限 |
| 主进程执行 shell | 禁止或严格参数校验 |

详见 [06-security-model.md](06-security-model.md)。

---

## 常见面试题

**Q1：invoke/handle 和 send/on 怎么选？**  
答：要返回值/错误用 invoke；通知用 send。

**Q2：contextBridge 解决什么？**  
答：在 contextIsolation 下安全地向页面暴露 API，隔离原型链污染。

**Q3：为什么弃用 remote？**  
答：隐式跨进程、易绕过边界、性能与死锁风险；显式 IPC 更清晰安全。

---

## 实战要点

- 频道命名空间：`fs:read`、`win:minimize`。  
- 超时与错误码约定，避免 Renderer 一直 pending。  

---

## 下一步

- [06-security-model.md](06-security-model.md)
