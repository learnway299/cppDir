# 18 - 实战场景

场景只写排查顺序。优化手段和崩溃类型以 [10-performance.md](10-performance.md)、[11-thread-ui.md](11-thread-ui.md)、[12-common-issues.md](12-common-issues.md) 为准。

---

## 场景 1：列表一滚就卡

1. 看是不是每一行都是完整控件树，行数是否上千。  
2. 是的话改虚拟列表，而不是先改双缓冲。  
3. 滚动处理函数里如果同步解码图片或访问网络，先挪走。  
4. 仍卡再看是不是每次滚动都 `NeedUpdate` 整窗。

---

## 场景 2：换肤闪一下

1. 确认是切换资源目录后重建了整棵 XML 树，还是只换了图片。  
2. 重建树会先空一帧。能替换皮肤图片缓存就不要 `RemoveAll` 再 `CDialogBuilder`。  
3. 替换后一次 `Invalidate`，不要每个控件各刷一次。

---

## 场景 3：编辑框和文字错位

1. 分清是自绘文字的 padding，还是子 HWND 没跟上。  
2. 滚动、最大化、拖到另一块 DPI 不同的屏幕，三种操作都做一遍。  
3. 只有滚动错：查滚动偏移有没有加进 `MoveWindow`。  
4. 只有换屏错：查 DPI，不要只改滚动代码。见 [14-native-hwnd.md](14-native-hwnd.md)。

---

## 场景 4：只有工作线程回调之后才崩

1. 回调里是不是直接 `SetText` / `Invalidate`。  
2. 改成 `PostMessage`，消息里带数据副本，不带控件指针。窗口关了以后这条消息要能安全丢掉。  
3. 若用了 `SendMessage`，再看主线程是不是在等工作线程。见 [11-thread-ui.md](11-thread-ui.md)。

---

## 场景 5：DPI 只有主屏正确

1. 看进程是 System DPI 还是 Per-Monitor。  
2. 启动时按主屏缩放过一次、之后不再算，就会在副屏上发虚或点击偏移。  
3. 子 Edit、阴影窗、Popup 菜单要一起改位置。见 [12-common-issues.md](12-common-issues.md) 和 [16-borderless-window.md](16-borderless-window.md)。

---

## 场景 6：无边框窗口拖不动或按钮跟着拖

1. 抓 `WM_NCHITTEST` 的返回值。  
2. 标题区应是 `HTCAPTION`，按钮和输入框应是 `HTCLIENT`，四边应是 `HTLEFT` 一类。  
3. 返回值反了，就会出现「能拖不能点」或「能点不能拖」。

---

## 场景 7：提权之后不能从文件夹拖文件

1. 确认进程完整性级别高于资源管理器。  
2. 这是 UIPI，不是没注册的普通鼠标消息。  
3. 产品上取消默认提权，或接受高权限窗口不接收外部拖放。见 [15-input-dragdrop.md](15-input-dragdrop.md)。
