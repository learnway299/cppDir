# 06 - 安全模型

## 核心概念

Electron 应用 = **迷你浏览器 + 本地特权**。页面一旦被 XSS 或加载不可信内容，就可能碰到文件系统/Shell——必须按浏览器产品做威胁建模。

官方安全基线（面试常背）：

| 项 | 推荐 |
|----|------|
| `contextIsolation` | `true` |
| `nodeIntegration` | `false` |
| `sandbox` | `true`（能开则开） |
| preload | 最小 API + contextBridge |
| 远程内容 | 慎用；需要则加固 CSP/校验 |
| `webSecurity` | 保持开启 |

---

## 常见漏洞模式

| 模式 | 说明 |
|------|------|
| nodeIntegration + XSS | 网页脚本直接 fs/child_process |
| 关闭 contextIsolation | 页面可篡改 preload 暴露对象 |
| 暴露全能 ipcRenderer | 恶意页乱发频道 |
| 加载任意 http 页并开特权 | 中间人/恶意站直达本地能力 |
| Shell open 未校验 | 命令注入 |
| 旧 Electron | 已知 Chromium CVE |

---

## 内容安全策略 (CSP)

给页面加 CSP，限制脚本源、禁 inline（按业务调整），降低 XSS 危害面。本地 `file://` 与自定义协议要单独设计。

---

## 权限与系统能力

- 通知、媒体、摄像头：按 OS 权限模型申请  
- 自动启动、辅助功能：说明用途，避免恐吓式权限  
- 更新通道：签名校验，防劫持  

---

## 常见面试题

**Q1：Electron 安全最重要的三配置？**  
答：关 nodeIntegration、开 contextIsolation、preload+contextBridge；并尽量 sandbox。

**Q2：能否加载远程 URL？**  
答：能但不推荐当特权壳；若必须，远程页零 Node、严格 CSP、桥 API 极缩。

**Q3：和 CEF 安全对比？**  
答：都有 Chromium 沙箱；Electron 多了「历史错误示范把 Node 塞进页面」；CEF 默认特权在 C++ 宿主。

---

## 实战要点

- 安全 Checklist 进 CI/Code Review。  
- 定期升 Electron 跟 CVE。  
- 审计所有 `shell.openExternal`、`exec` 入口。  

---

## 下一步

- [07-native-capabilities.md](07-native-capabilities.md)
