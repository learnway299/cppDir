# 07 - 原生能力概览

## 核心概念

Electron 通过 Main 进程 API 调用操作系统能力，让 Web UI 具备桌面行为。面试不要求背全 API，要能分类举例。

---

## 能力地图

| 类别 | 代表 API / 概念 | 用途 |
|------|-----------------|------|
| 窗口 | `BrowserWindow`、`BrowserView` | 多窗、嵌入视图 |
| 对话框 | `dialog` | 打开/保存文件、消息盒 |
| 菜单 | `Menu`、`MenuItem` | 应用菜单、上下文菜单 |
| 托盘 | `Tray` | 常驻、最小化到托盘 |
| 剪贴板 | `clipboard` | 读写剪贴板 |
| 全局快捷键 | `globalShortcut` | 系统级热键（注意注销） |
| 通知 | `Notification` | 系统通知 |
| 协议 | `protocol`、deep link | 自定义 scheme、唤起应用 |
| 电源/屏幕 | `powerMonitor`、`screen` | 休眠、多显示器 |
| 会话 | `session`、cookies、代理 | 网络与隔离会话 |
| 自动更新 | `autoUpdater` / electron-updater | 增量或全量更新 |
| Native 模块 | N-API / node-gyp | 性能敏感或系统调用 |

---

## 设计原则

1. **UI 在 Renderer，特权在 Main**  
2. 每个能力经桥暴露时写清权限与参数  
3. 全局快捷键、托盘在 quit 时清理  
4. macOS / Windows 菜单与关闭行为差异要测  

---

## 常见面试题

**Q1：如何做系统托盘应用？**  
答：Main 建 `Tray`+菜单；`close` 时 `preventDefault` 隐藏窗口；真退出走托盘菜单。

**Q2：自定义协议怎么用？**  
答：注册 scheme / 深链处理 `open-url` 或第二实例参数；注意校验 URL 防滥用。

**Q3：必须用 native addon 吗？**  
答：多数可用 Node/Electron API；驱动级、特殊硬件、极致性能再上 N-API。

---

## 实战要点

- 能力表写进架构文档，避免 Renderer 偷偷加特权。  
- 更新与签名流程纳入发布清单。  

---

## 下一步

- [08-build-packaging.md](08-build-packaging.md)
