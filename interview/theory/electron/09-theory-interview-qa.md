# 09 - Electron 理论考察题

---

## 定位与版本

**Q1：Electron 是什么？**  
答：用 Chromium 渲染 UI、Node.js 作主进程的跨平台桌面框架。

**Q2：和 Qt、CEF、Tauri 怎么选？**  
答：强 Web 生态→Electron；C++ 原生 UI→Qt；已有 C++ 嵌网页→CEF；要轻+Rust→Tauri。

**Q3：举安全相关版本演进？**  
答：nodeIntegration 默认关、contextIsolation 默认开、remote 弃用，preload+contextBridge 成标配。

---

## 架构与进程

**Q4：Main 和 Renderer 职责？**  
答：Main：生命周期、窗口、特权；Renderer：页面 UI。

**Q5：preload 作用？**  
答：隔离环境下向页面暴露有限 API。

**Q6：为何不能卡 Main？**  
答：主进程阻塞导致整应用无响应。

---

## 事件与 IPC

**Q7：事件循环如何理解？**  
答：Main 用 Node 循环；Renderer 用浏览器循环；另有 app/window 生命周期事件。

**Q8：invoke/handle vs send/on？**  
答：前者请求响应；后者单向通知。

**Q9：remote 为何废弃？**  
答：隐式跨进程对象，安全与复杂度差；改显式 IPC。

**Q10：contextBridge 必要性？**  
答：contextIsolation 下安全暴露 API，防原型污染。

---

## 安全

**Q11：安全三件套？**  
答：`nodeIntegration:false`、`contextIsolation:true`、最小 preload API（+sandbox）。

**Q12：XSS 在 Electron 为何更危险？**  
答：若特权桥或 Node 暴露，XSS 可升到本地代码执行。

---

## 工程

**Q13：包为什么大？**  
答：捆绑 Chromium。

**Q14：ASAR？**  
答：资源归档打包格式。

**Q15：升级痛点？**  
答：Chromium/Node/API 三线 + native 重编 + 安全默认值回归。

---

## 速记清单

- [ ] Chromium + Node  
- [ ] Main / Renderer / preload  
- [ ] 安全默认值与 remote 弃用  
- [ ] invoke + contextBridge  
- [ ] 别堵 Main  
- [ ] 跟版本修 CVE  
