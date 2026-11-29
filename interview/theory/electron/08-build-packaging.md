# 08 - 构建与打包分发

## 核心概念

开发态：`electron .` / Vite+Electron 插件热更新。  
发布态：打出带 Chromium 的安装包（dmg/nsis/AppImage 等），常配合 **electron-builder** 或 **Electron Forge**。

---

## 流水线心智

```
源码 (Main + Renderer 构建产物)
  → 打包 ASAR（可选）
  → 生成平台安装包
  → 代码签名 / 公证 (macOS)
  → 发布更新通道
```

| 步骤 | 注意 |
|------|------|
| Renderer 构建 | 前端工具链产出静态资源，Main `loadFile`/`loadURL` |
| ASAR | 源码归档；原生模块/需解压路径要配置 `asarUnpack` |
| 签名 | Windows Authenticode、macOS notarization |
| 自动更新 | 差分/全量、HTTPS、签名校验 |
| 体积 | 百 MB 级常见；压缩与架构（x64/arm64）分包 |

---

## 多平台 CI

- 矩阵：Win / macOS / Linux  
- Native 模块按平台编译  
- 证书存在 CI 密钥库  

---

## 常见面试题

**Q1：ASAR 是什么？**  
答：把应用资源打成归档，提高读取与弱保护；不是强加密。

**Q2：为什么安装包那么大？**  
答：内嵌 Chromium + Node；可用不打包多余 locale、拆架构、对比 Tauri/WebView2 选型。

**Q3：自动更新如何保证安全？**  
答：HTTPS + 包签名校验；防劫持更新通道。

---

## 实战要点

- 本地能跑 ≠ 打包能跑：注意路径、`__dirname`、dev/prod URL。  
- 准备「打包后检查清单」：开窗、IPC、更新、托盘、协议。  

---

## 下一步

- [09-theory-interview-qa.md](09-theory-interview-qa.md)
