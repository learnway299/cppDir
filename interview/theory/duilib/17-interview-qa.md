# 17 - 面试题汇总

01–16 的问答按追问链收在这里，方便考前过一遍。细节仍以对应章节为准。

---

## 架构与分支

**Q：为什么整个界面只有一个 HWND？**  
答：省句柄、绘制和换肤都在同一张画布上。鼠标靠 HitTest，不靠系统给每个按钮发消息。

> 追问：编辑框呢？  
> 答：例外。`CEditUI` 聚焦时创建 `CEditWnd`，为了 IME 和光标。见 [14-native-hwnd.md](14-native-hwnd.md)。

**Q：Duilib 和 SOUI 是什么关系？**  
答：SOUI 是另一套 DirectUI，不是原版的新版本号。XML 不通用。见 [13-history-and-forks.md](13-history-and-forks.md)。

---

## 消息与事件

**Q：鼠标消息和键盘消息的分发差在哪？**  
答：鼠标按坐标 HitTest。键盘发给当前焦点控件。

> 追问：点了按钮却在拖窗口？  
> 答：`WM_NCHITTEST` 把按钮区域也当成了 `HTCAPTION`。见 [16-borderless-window.md](16-borderless-window.md)。

**Q：DoEvent 和 Notify 差在哪？**  
答：`DoEvent` 是控件处理输入。`Notify` 是控件通知窗口业务代码（点击、选择变化）。字符串类型的 Notify 要自己约定名字。

---

## 绘制与布局

**Q：双缓冲画的是什么？**  
答：先画到内存 DC，再一次性贴到窗口，避免背景擦除和逐个控件直画造成的闪烁。

**Q：NeedUpdate 和 Invalidate 的差别？**  
答：NeedUpdate 标记要重新布局。Invalidate 标记要重画。只改颜色不必重新 SetPos 整棵树。见 [10-performance.md](10-performance.md)。

**Q：十万行列表怎么做？**  
答：虚拟列表，只创建视口里的行控件，滚动时改数据再刷新。不要一万个 `CListElementUI` 常驻。

---

## 子窗口、输入、拖放

**Q：编辑框滚动后位置不对？**  
答：逻辑 `SetPos` 变了，子 HWND 没 `MoveWindow`。

**Q：管理员运行后资源管理器拖不进窗口？**  
答：UIPI，不是控件没收到 `WM_LBUTTONDOWN`。见 [15-input-dragdrop.md](15-input-dragdrop.md)。

---

## 线程与生命周期

**Q：工作线程能不能改控件文字？**  
答：不能。GDI 和控件树都属于创建窗口的线程。用 `PostMessage` 回主线程。见 [11-thread-ui.md](11-thread-ui.md)。

> 追问：PostMessage 和 SendMessage 选哪个？  
> 答：更新 UI 用 Post。Send 会堵工作线程，主线程若再等这把锁就死锁。

**Q：点击处理函数里能不能 delete 这个按钮？**  
答：不能同步删。Notify 栈还在用这个控件。Post 到消息队列末尾再删。

---

## 资源与 DPI

**Q：换肤为什么会闪？**  
答：清图片缓存和整窗 Invalidate 之间空了一帧，或先销毁再重建整棵控件树。能换图就不要重建树。见 [09-resource-skin.md](09-resource-skin.md)。

**Q：主屏正常、副屏发虚？**  
答：进程 DPI 只按主屏设了一次。Per-Monitor 下要在窗口移到新屏时重算布局和子 HWND。
