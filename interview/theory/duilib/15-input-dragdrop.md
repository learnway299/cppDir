# 15 - 输入法、光标与拖放

## 概述

自绘控件没有系统给的光标和输入法位置。编辑体验靠子 HWND（见 [14-native-hwnd.md](14-native-hwnd.md)）或者自己响应 `WM_IME_*`。拖放则是 OLE，不是 `WM_LBUTTONDOWN` 的延续。

---

## 1. 输入法

系统用 `ImmGetContext` 关联的窗口决定候选窗放哪。纯自绘控件若不处理：

- 候选条出现在窗口左上角或屏幕外
- 组合字符串（未上屏的拼音）不显示

`CEditWnd` 这类真子窗口会自己处理。若坚持不建子窗口，就要在 `WM_IME_STARTCOMPOSITION` / `WM_IME_COMPOSITION` 里用 `ImmSetCompositionWindow` 把候选窗移到光标矩形，并把组合串画进控件。这条路容易漏半套消息，所以 Duilib 的单行输入默认交回系统 Edit。

---

## 2. 光标

自绘文本要用 `CreateCaret` / `SetCaretPos` / `ShowCaret`，窗口是父 HWND，坐标换成客户区坐标。失焦 `HideCaret` 并 `DestroyCaret`，否则光标留在下一个获得焦点的控件上。

定时器闪烁不要和系统光标各做一套，否则会出现双光标。已有子 Edit 时，不要再在 `DoPaint` 里画一根竖线。

---

## 3. 拖放

窗口内拖动一个逻辑控件，用鼠标捕获（`SetCapture`）即可，见消息循环那一章。  
从资源管理器拖文件进来，是 **OLE Drop**：窗口要 `RegisterDragDrop`，实现 `IDropTarget`。

| 现象 | 原因 |
|------|------|
| 拖进来没反应 | 没注册 DropTarget，或窗口还没创建完就注册 |
| 管理员身份运行时，普通进程拖不进来 | **UIPI**。低完整性/普通权限进程的拖放消息到不了高权限窗口 |
| 放下后路径是空的 | `IDataObject` 的格式用了 `CF_HDROP` 以外的自定义格式，没解析 |

管理员问题不能靠多 `SetCapture` 解决。要么不做提权运行，要么用提权助手进程中转，要么接受「高权限窗口不接收外部拖放」。[12-common-issues.md](12-common-issues.md) 里提到的拖放失败，机制就是 UIPI。

---

## 4. 面试题

**Q1：候选窗跑到窗口外面怎么查？**  
答：先看输入落在子 Edit 还是自绘控件。自绘路径要查有没有在组合开始时设置 composition 窗口位置。

**Q2：程序以管理员运行，为什么拖不了文件？**  
答：UIPI 挡住低权限进程的拖放。这是系统隔离，不是 HitTest 没写对。

**Q3：窗口里拖控件和从桌面拖文件是同一条消息吗？**  
答：不是。前者是鼠标消息加捕获。后者是 OLE `IDropTarget`。
