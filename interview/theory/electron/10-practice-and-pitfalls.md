# 10 - 实战注意事项与常见坑

## 核心概念

实战考察看你是否按**安全默认值 + 清晰进程边界 + 可打包路径**做事，而不是 demo 能跑。

---

## 工程注意清单

| 项 | 建议 |
|----|------|
| 起盘模板 | 关 Node 集成、开隔离、preload 桥 |
| 环境区分 | dev 热更新 URL vs prod `loadFile` |
| 路径 | 打包后 `__dirname`、asar 内外路径 |
| 单实例 | `requestSingleInstanceLock`，第二实例聚焦首窗 |
| 日志 | Main/Renderer 分流，保留崩溃 dump 策略 |
| 配置 | 用户目录存设置，勿写进安装目录 |
| 崩溃 | `render-process-gone` / child crash 监控与重载策略 |

---

## 常见翻车

### 1. 抄过时教程

`nodeIntegration: true` + 页面里 `require('fs')` → 过不了安全面试，也有真实风险。

### 2. 关窗逻辑

Windows 点 X 要退出还是托盘？macOS 关窗应用仍在？需按平台处理 `window-all-closed`。

### 3. 多开与协议

深链唤起第二个进程却没把 URL 交给首实例 → 用户以为失灵。

### 4. 同步 IPC / 主进程重活

界面整体卡死；应异步 + 拆分进程。

### 5. 打包才挂

只测 `electron .`；生产路径、csp、file 协议、原生模块缺失。

### 6. 更新与签名

未签名包被 SmartScreen/Gatekeeper 拦；更新未校验被劫持。

### 7. 内存泄漏错觉

没关的窗口、未移除的 listener、前端框架泄漏；先确认是否窗口没销毁。

---

## 实战场景口述

**场景：给现有 React 管理端套桌面壳**  
1. 独立 Main 工程  
2. 窗口加载构建产物  
3. 需要的系统能力列 API 表走 bridge  
4. 安全配置打底  
5. builder 出包 + 冒烟清单  

**场景：历史项目去掉 remote**  
1. 列出 remote 调用点  
2. 改成 handle/invoke  
3. 开 contextIsolation  
4. 回归全业务  

---

## 与前端容器模块

容器对比视角仍见 [frontend-container/05-electron.md](../frontend-container/05-electron.md)；本篇偏工程落地。

---

## 下一步

- [11-performance-optimization.md](11-performance-optimization.md)
