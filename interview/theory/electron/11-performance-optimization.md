# 11 - 性能问题与优化

## 核心概念

Electron 性能投诉通常落在四类：**启动慢、内存高、交互卡、多窗口爆资源**。先测量再优化，区分「引擎基线」与「业务浪费」。

---

## 启动慢

| 原因 | 对策 |
|------|------|
| 启动即加载巨大前端包 | 代码分割、首屏瘦身、骨架屏 |
| ready 后同步干太多 | 延迟初始化、后台懒加载 |
| 过大的主进程依赖 | 减少启动 require 链 |
| 杀毒扫新装包 | 签名、用户感知优化 |

指标：从进程启动到 `ready-to-show` / 首屏可交互。

---

## 内存高

| 原因 | 对策 |
|------|------|
| Chromium 基线 | 预期管理；对比空白窗 |
| 多窗口多 WebContents | 能合并则合并；隐藏而非堆积 |
| 页面泄漏 | DevTools Memory；卸监听 |
| 大缓存 | session 分区与清缓存策略 |
| 残留窗 | 确认 `closed` 后解引用 |

---

## 交互卡顿

| 原因 | 对策 |
|------|------|
| Main 阻塞 | 重计算移出主进程 |
| Renderer 长任务 | 拆分、Web Worker、虚拟列表 |
| 过度 IPC | 合并消息、节流 |
| 无硬件加速/GPU 问题 | 开关对比、驱动 |

---

## 多窗口与复杂壳

- 能用单窗 + 路由代替十个重窗  
- 后台窗降频（背景节流相关行为随版本变化，需查证）  
- 大列表虚拟化，避免 DOM 爆炸  

---

## 可观测性

- `process.getProcessMemoryInfo` / `app.getAppMetrics`（名称以当前文档为准）  
- Chrome DevTools Performance  
- 主进程打点：IPC 耗时、启动阶段耗时  

---

## 常见面试题

**Q1：如何优化 Electron 启动？**  
答：减首包、延后非关键服务、尽快 ready-to-show、避免 Main 同步重活。

**Q2：内存比同类 Qt 应用高正常吗？**  
答：常正常（Chromium 基线）；若空白就远超基线或只涨不降，再查泄漏与窗数量。

**Q3：输入卡顿但 CPU 不高？**  
答：查主线程长任务、IPC 等待、强制同步布局；用 Performance 面板。

---

## 实战要点

- 建性能预算：启动秒数、空闲内存、窗口上限。  
- 优化前端往往比「换 Electron 小版本」更划算；引擎升级改善有限但要跟安全。  

---

## 相关阅读

- [04-event-loop-and-events.md](04-event-loop-and-events.md)  
- [09-theory-interview-qa.md](09-theory-interview-qa.md)  
- [cef/09-performance-memory.md](../cef/09-performance-memory.md)
