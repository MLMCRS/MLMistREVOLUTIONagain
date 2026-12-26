---
title: "输入秩序：从键鼠共识、触屏手势到跨模态控制还原"
tags:
  - 报纸
---



大多数人每天都在使用键盘、鼠标、触控板和手机屏幕，却习惯把它们拆成互不相关的塑料块与玻璃板：键盘负责“往屏幕上印字”，鼠标负责“指哪点哪”，手机屏负责“滑着玩”。

一旦离开普通聊天和网页浏览，这套朴素直觉就会在各种细节里让你寸步难行：为什么在终端里想复制按 `Ctrl + C`，正在跑的程序却当场暴毙？为什么写代码想按 `Ctrl + Space` 调出补全却切出了中文输入法？为什么按 `Ctrl + Y` 想“重做”，有些软件却直接删掉了整行代码？又为什么一拿起手机用 Termux 或 VNC 远程桌面（如 AVNC），平时顺滑无比的触摸屏立刻像缺胳膊少腿一样，连一个左键拖拽、右键菜单或 `Ctrl + Esc` 都按不出来？

用《导言》确立的**“对象（Object）与状态（State）”**眼光重看所有外设，迷雾瞬间消散：**一切输入设备都不是“内容生成器”，而是向操作系统实时汇报“物理开关通断、相对位移与多点接触状态”的传感器终端。** 真正高效的跨端操控，靠的是看透这套全局状态管线，并懂得在不同介质之间做准确的**“模态还原”**。

---

## 一、全局输入管线：从物理传感器到焦点窗口

无论你手上握着的是机械键盘、有线鼠标、笔记本触控板，还是 6 英寸的电容触摸屏，你的每一次人体动作到达软件界面之前，都必须穿过同一套四级状态管线：

1. **物理感知层（Discrete vs Continuous）**：
   * **离散开关（键盘）**：内部芯片（MCU）像网格一样扫描矩阵通断，它汇报的不是字符 `"a"`，而是“某个物理坐标开关刚刚闭合（`KeyDown`）或弹开（`KeyUp`）”外加标准编号（USB HID `Usage ID`）。
   * **连续坐标与力度（指针与触控）**：鼠标汇报光学引擎测出的**相对位移增量 `(dx, dy)`**、滚轮步进和左/中/右键位图；触控板和触摸屏则汇报电容矩阵上的**多指接触编号（`pointerId`）、绝对坐标、接触面积、压力与倾斜角**。
2. **内核裁决与安全边界层**：操作系统内核与图形合成器永远是第一道关卡。最高特权按键（如 Windows 的 `Ctrl + Alt + Del`）和系统级全面屏手势（如手机侧滑返回、国产系统三指截屏）在这里直接被截走；剩下的硬件扫描码被键位映射表（Keymap）翻译成当前布局的逻辑键名（`e.key`），指针坐标经过加速曲线后执行“命中测试（Hit-Test）”，决定把事件投递给哪个窗口。
3. **用户态路由分叉（直通控制流 vs 组词/手势缓冲）**：
   * **路径 3A（直通控制流）**：游戏里的 `WASD` 奔跑、软件快捷键、终端控制符、鼠标拖拽与远程桌面，需要**零延迟、原汁原味**的按下/抬起与坐标移动序列。
   * **路径 3B（IME 组词与手势缓冲）**：中文拼音输入法会拦截字母键放进私有候选框（`Preedit`），等你选词后才一次性提交文本（`CommitText`）；同样，浏览器或手机在手指刚触屏时往往先憋住不立刻派发点击，观察几十毫秒看你是不是要双击放大或滑动滚屏。
4. **焦点窗口消费（Focus）**：键盘流严格交给当前拿到**输入焦点**的唯一控件；指针流通常发给光标正下方的窗口（但拖拽一旦开始，窗口会申请“指针捕获”——哪怕鼠标甩到屏幕外也不会丢线）。

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
\node[draw, rounded corners=3pt, fill=black!5, text width=5.3cm, align=center, minimum height=1.55cm] (kb) at (-3.3, 5.0) {\textbf{1A. 离散开关：物理 / 虚拟键盘}\\矩阵扫描 $\rightarrow$ KeyDown / KeyUp\\普通 Fn 本地切层；HID Usage ID + 修饰位};
\node[draw, rounded corners=3pt, fill=black!5, text width=5.3cm, align=center, minimum height=1.55cm] (pt) at (3.3, 5.0) {\textbf{1B. 连续指针：鼠标 / 触控板 / 触屏}\\相对位移、滚轮、左中右键位图\\电容多指坐标 (pointerId、面积、压力)};
\node[draw, rounded corners=3pt, fill=black!10, text width=11.6cm, align=center, minimum height=1.7cm] (os) at (0, 2.55) {\textbf{2. 操作系统内核、安全边界与手势裁决层}\\$\triangleright$ 最高权截留：Ctrl+Alt+Del (SAS) / SysRq / 全面屏侧滑返回 / 系统三指截屏\\$\triangleright$ 物理码转布局 (e.code $\rightarrow$ e.key)；指针命中测试 (Hit-Test) 与焦点窗口锁定};
\node[draw, rounded corners=3pt, fill=white, text width=5.3cm, align=center, minimum height=1.85cm] (raw) at (-3.3, 0.0) {\textbf{3A. 直通事件通道 (KeyEvent / Pointer)}\\快捷键 (Ctrl+C $\rightarrow$ 0x03)、游戏操作\\拖拽状态机 (Down $\rightarrow$ Move $\rightarrow$ Up)\\AVNC 远程桌面与物理还原键盘走此路};
\node[draw, rounded corners=3pt, fill=black!5, text width=5.3cm, align=center, minimum height=1.85cm] (ime) at (3.3, 0.0) {\textbf{3B. IME 输入法与手势识别缓冲}\\拼音/滑行拦截字母进 Preedit 组词\\触屏等待区分轻点、双击、长按或甩动\\选词后提交文本 (CommitText, keyCode=229)};
\node[draw, rounded corners=3pt, fill=black!8, text width=11.6cm, align=center, minimum height=1.0cm] (app) at (0, -2.1) {\textbf{4. 当前焦点窗口 / 控件}：浏览器 / 终端 / 编辑器 / 远程桌面画布};
\draw[->, thick] (kb.south) -- (-3.3, 3.8) -- (0, 3.8) -- (os.north);
\draw[->, thick] (pt.south) -- (3.3, 3.8) -- (0, 3.8) -- (os.north);
\draw[->, thick] (os.south) -- (0, 1.35) -- (-3.3, 1.35) -- (raw.north);
\draw[->, thick] (os.south) -- (0, 1.35) -- (3.3, 1.35) -- (ime.north);
\draw[->, thick] (raw.south) -- (-3.3, -1.25) -- (0, -1.25) -- (app.north);
\draw[->, thick] (ime.south) -- (3.3, -1.25) -- (0, -1.25) -- (app.north);
\end{tikzpicture}
```

> **拓展延伸（选读）：USB HID 8 字节与 6KRO、W3C `PointerEvent` 统一模型**
>
> * **为什么老式 USB 键盘最多只支持“6 键无冲（6KRO）”？** 因为标准 USB HID 启动协议（Boot Protocol）的键盘数据包固定只有 8 字节：第 0 字节用 8 个 bit 表达左右 `Ctrl`、`Shift`、`Alt`、`GUI` 修饰状态；第 1 字节保留（Apple 用它塞过私有 `Fn`）；第 2–7 字节只有 6 个槽位，因此最多同时报出 6 颗普通键。所谓全键无冲（NKRO）是改用自定义 HID 描述符把报文改成上百个 bit 的全盘位图（但进 BIOS 时仍常需回退兼容 6KRO）。
> * **为什么网页和现代应用不再只听 `MouseEvent`？** 过去浏览器把鼠标（`mousedown`）和手指（`touchstart`）拆成两套互不兼容的事件。现代 W3C **`PointerEvent` 规范**将鼠标、触摸手指、手写笔统一抽象成“指针（Pointer）”：它们共用 `pointerdown / pointermove / pointerup / pointercancel`，再用 `e.pointerType`（`'mouse'` / `'touch'` / `'pen'`）、`e.pointerId`（多指编号）和 `e.pressure`（压感）区分硬件差异。

---

## 二、进入窗口之后：树状事件劫持与事件驱动引擎

当输入事件穿过内核到达焦点窗口，事情并没有结束。任何现代界面（网页 DOM 树、Android `ViewGroup` 视图树、桌面控件树）本质上都是一棵**嵌套树**，事件并不是直接“空降”到目标按钮，而是沿着树结构双向流动，并由事件驱动引擎调度。

### 2.1 树状事件流：自顶向下劫持（Capture/Intercept）与自底向上冒泡

1. **自顶向下的捕获与半路劫持（Capture / Intercept）**：事件先从根容器（`Window` / `Activity`）一路向下穿过父容器。Web 端开启 `{ capture: true }` 的监听、Android 父容器的 `onInterceptTouchEvent()` 都站在这条下行通道上——例如你在手机 `ScrollView` 里的按钮按下手指并滑动，外层容器会**半路劫持**手势接管滚屏；此时系统**必须向下层按钮补发 `ACTION_CANCEL` / `pointercancel`**，让按钮及时退出“按下高亮”态而不至于状态卡死。反之，AVNC 或地图画布等内嵌控件需显式声明“别抢我手指”（Android `requestDisallowInterceptTouchEvent(true)` 或 CSS `touch-action: none`）。
2. **自底向上的冒泡（Bubble）与两把剪刀**：未被劫持且命中目标后，事件再一层层向上冒泡回父级（这也是“事件委托”只挂一个父监听就能管上千列表项的原理）。冲突时需分清两把剪刀：**`stopPropagation()`** 只剪断树向上传播（防止内层弹窗按 `Esc` 顺手关掉外层弹窗），**`preventDefault()`** 则禁止浏览器/系统执行默认动作（如按 `Ctrl + F` 时拦截系统查找框，让给网页编辑器自己处理）。

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
\node[draw, rounded corners=3pt, fill=black!5, text width=10.6cm, align=center, minimum height=1.05cm] (root) at (0, 4.5) {\textbf{1. 根容器 / 窗口 (Window / Activity / Document)}\\全局快捷键、外层弹窗遮罩与根级监听节点};
\node[draw, rounded corners=3pt, fill=black!10, text width=10.6cm, align=center, minimum height=1.25cm] (parent) at (0, 2.2) {\textbf{2. 父容器 (ScrollView / 分栏 / div)}\\下行捕获期可\textbf{半路劫持}；抢夺后必须向下发 \texttt{CANCEL} 复位状态};
\node[draw, rounded corners=3pt, fill=white, text width=10.6cm, align=center, minimum height=1.1cm] (child) at (0, -0.1) {\textbf{3. 命中目标 (Button / Input / 内嵌编辑器)}\\\texttt{preventDefault()} 禁默认行为；\texttt{stopPropagation()} 截断冒泡};
\draw[->, thick] ([xshift=-1.4cm]root.south) -- node[midway, left, xshift=-2pt] {1. 下行：捕获 (Capture)} ([xshift=-1.4cm]parent.north);
\draw[->, thick] ([xshift=-1.4cm]parent.south) -- node[midway, left, xshift=-2pt] {2. 未劫持则透传（劫持发 CANCEL）} ([xshift=-1.4cm]child.north);
\draw[->, thick] ([xshift=1.4cm]child.north) -- node[midway, right, xshift=2pt] {3. 上行：冒泡 (Bubble)} ([xshift=1.4cm]parent.south);
\draw[->, thick] ([xshift=1.4cm]parent.north) -- node[midway, right, xshift=2pt] {4. 未截断则上报（事件委托）} ([xshift=1.4cm]root.south);
\end{tikzpicture}
```

### 2.2 事件驱动引擎：事件循环、队列堵塞与高频治理

在 B4 我们从编程思维接触过“事件驱动”，而在底层输入工程里，它决定了软件会不会卡死：

1. **事件队列与单线程循环（Event Loop）**：程序不能像老式命令行那样死等某一个 `input()`，而是靠操作系统把键盘、鼠触中断排进异步输入队列，由主 UI 线程在循环里逐条取出回调并渲染下一帧。**如果在点击或按键回调里塞进耗时几秒的同步操作，后面成百上千个移动和输入事件全会被堵在队列外**——这就是 Windows“程序未响应”和 Android **ANR** 的直接病因。
2. **高频输入治理（节流、防抖与 `passive`）**：电竞鼠标一秒汇报 1000 次位移、触控屏一秒采 120–240 次点位。连续移动/拖拽回调必须用**节流（Throttle）**按屏幕刷新率合并渲染；搜索框联想输入则需用**防抖（Debounce）**等手指停顿后再发请求；而在移动端网页滚动监听里加上 **`{ passive: true }`**，则是明确向浏览器承诺“我不调用 `preventDefault()`”，让底层渲染线程不用干等 JS 跑完就能立刻丝滑滚屏。

---

## 三、键盘控制与修饰键的“五层分权”：`Fn`、`Shift`、`Ctrl`、`Command`、`Alt`、`Win`

很多新手盯着键盘左下角一排英文按键发怵，其实它们各自管辖着操作系统里的不同权力层，互不越界（或因历史包袱发生冲突）：

### 3.1 `Fn`（Function）：潜伏在硬件固件里的“法外之地”

在轻薄本和紧凑型机械键盘（60%、65%、75%）上，厂商把“调节亮度/音量/第二层方向键”直接写进了键盘自己的芯片（MCU）或笔记本嵌入式控制器（EC）里。

* **状态特性**：普通 PC 键盘按住 `Fn` 时，**USB 线上没有任何数据包发出，操作系统根本看不见 `Fn`**。改键软件抓不到它，只有部分电脑进 BIOS 才能对调 `Fn` 与 `Ctrl`。
* **国内笔记本最高频暗坑——`FnLock`**：如今大量笔记本出厂把顶部 `F1–F12` 默认锁成“多媒体优先”，导致按 `F5` 刷新网页变成调亮度，按 `Alt + F4` 关窗口毫无反应。**只需看一眼 `Esc` 键帽上的小锁头，按一次 `Fn + Esc` 切换 `FnLock` 状态**，就能把标准功能键拿回来。
* **Apple 键盘的例外**：Mac 键盘的 `Fn`（新款印有地球仪图标）会通过私有 HID 扩展真实上报给系统（Linux 下由 `hid_apple` 驱动处理），因此 macOS 可以用它切输入法、呼出表情或参与系统组合键。

### 3.2 `Shift`：不只是大写，它是“上档、逆转与选区锚点”

`Shift` 源于机械打字机物理抬高字锤篮的动作，在现代软件里代表三种直觉状态：

1. **字符上档（区别于 `CapsLock`）**：`CapsLock` 亮灯只把字母 `a–z` 变大写，数字 `1` 仍是 `1`；而 `Shift` 同时把数字和标点抬到上档（`1` $\rightarrow$ `!`，`/` $\rightarrow$ `?`）。*（中国大陆用户踩坑：Windows 微软拼音与不少国产输入法默认劫持“单按一次 `Shift`”切中英文，打代码或打游戏时极易误触发，建议在输入法设置里关掉单键切换。）*
2. **极性逆转（Reverse）**：几乎一切向前推进的动作，加上 `Shift` 立刻倒车——`Tab` 向前跳焦点 / **`Shift + Tab`** 倒退回上一控件（见 B1）；`Enter` 发消息 / **`Shift + Enter`** 换行；`Ctrl + T` 新建标签 / **`Ctrl + Shift + T`** 复活误关的标签；`Ctrl + Z` 撤销 / **`Ctrl + Shift + Z`** 重做。
3. **选区锚定与高危跳过**：配合任意移动键或鼠标点击，`Shift` 等于**“在起点钉一颗图钉拉出选区”**；而在 Windows 文件管理器里，`Del` 进回收站，**`Shift + Del`** 则直接跳过回收站抹除索引（见 A1）。

### 3.3 `Ctrl` 与 `Command`：Unix 控制流与桌面快捷键的“历史大分裂”

`Ctrl` 比鼠标和桌面图形界面早诞生二十年。在早期的电传打字机（TTY）终端里，ASCII 字符表 `0x00`–`0x1F` 划为控制字符，**按住 `Ctrl` 再敲任意字母，系统就把该字母 ASCII 编码的高位剥掉（按位与 `0x1F`，即编码值减去 64）**，直接生成控制信号：

* `Ctrl + C` (`0x43 & 0x1F = 0x03`, `^C`) $\rightarrow$ 向终端进程发出 **`SIGINT` 中断信号**（见 B2）；
* `Ctrl + D` (`0x04`, `^D`) $\rightarrow$ **`EOF` 文件结束 / 退出当前 Shell**；
* `Ctrl + H` (`0x08`, `^H`) $\rightarrow$ 退格 `Backspace`；`Ctrl + I` (`0x09`, `^I`) $\rightarrow$ `Tab`；
* `Ctrl + J` (`0x0A`, `^J`) $\rightarrow$ `\n` 换行；`Ctrl + M` (`0x0D`, `^M`) $\rightarrow$ `\r` 回车（A1 里的 `^M` 换行灾变正是它）；
* `Ctrl + [` (`0x5B & 0x1F = 0x1B`, `^[`) $\rightarrow$ **`ESC`（完全等价于按 `Esc` 键）**；`Ctrl + Space` $\rightarrow$ 空字节 `0x00` (`NUL`)。

当图形界面兴起时，两条技术路线彻底分岔：

* **Apple / macOS 路线**：1984 年在空格键旁边专门新造了 **`Command (⌘)`** 接管所有图形软件指令（`Cmd + C / V / W / Q`），**把 `Control` 键完整保留给了 Unix 控制流和 Emacs 光标控制**（因此在 macOS 终端里按 `Ctrl + C` 杀进程、`Cmd + C` 复制文本永远不会撞车；且全系统原生输入框都能直接用 `Ctrl + A/E` 跳行首行尾、`Ctrl + K` 删至行尾）。
* **Windows / Linux 桌面路线**：PC 键盘没有额外大拇指快捷键，直接征用 `Ctrl` 来干 `Ctrl + C / V / Z` 的活。这在办公软件里很顺手，一进命令行终端就当场撞车——选中报错按 `Ctrl + C` 想复制却一刀把进程宰了！于是现代 Windows Terminal 和 Linux 终端只好发明 **`Ctrl + Shift + C / V`** 来绕开信号冲突。

### 3.4 `Alt`（`Option`）与 `Win`（`Super`）：第二维度与系统总管

* **`Alt` / `Option (⌥)`**：Windows/Linux 图形界面里，`Alt` 专管**窗口与菜单助记符**（单按激活菜单、`Alt + Tab` 切窗、`Alt + F4` 关窗、`Alt + D` 聚焦地址栏）；进到 Unix 终端，它化身 **`Meta`** 键发送 `ESC` 前缀（如 B2 里的 `Alt + .` 吐出上条命令最后的参数、`Alt + B / F` 按词跳跃、`Alt + Backspace` 删掉前一个单词）。而在 macOS 上，**`Option (⌥)`** 专门负责**按词粒度跳跃/删除**（`Opt + 左/右`）以及**按住揭示隐藏菜单**（例如按住 `Opt` 点顶部 Wi-Fi 图标可看当前 IP、信道与握手速率）。
* **`Win` / `Super`**：在 USB HID 协议里，Windows 的 **`Win`**、Linux 桌面的 **`Super`** 与 macOS 的 **`Command`** **竟然是同一个硬件编号（`0xE3` / `0xE7` GUI 键）**！在 Windows 和 Linux 上，它专属于操作系统外壳全局调度：**`Win + L`** 锁屏、**`Win + D`** 显示桌面、**`Win + R / X`** 运行框与极客菜单、**`Win + E`** 文件管理器、**`Win + Shift + S`** 原生区域截图、**`Win + V`** 剪贴板历史、**`Win + 方向键`** 分屏贴靠。


| 按键名            | 底层 HID 角色             | Windows / Linux 桌面职责                                      | macOS 职责                                                | 终端 / 命令行内的真实作用                                       |
| :---------------- | :------------------------ | :------------------------------------------------------------ | :-------------------------------------------------------- | :-------------------------------------------------------------- |
| **`Fn`**          | 硬件本地切层 (Apple 除外) | 切换 `F1–F12` 与亮度/音量 (`Fn+Esc` 锁层)                    | 上报给系统，切输入法/表情/窗口快捷键                      | 外设可用于切出方向键与功能键                                    |
| **`Shift`**       | 瞬时上档 (`0xE1`/`0xE5`)  | 上档符号、逆转操作 (`Shift+Tab`)、锚定选区、`Shift+Del` 直删  | 同左 (`Cmd+Shift+3/4/5` 截图)                             | `Ctrl+Shift+C/V` 终端内复制粘贴                                 |
| **`Ctrl`**        | 修饰位 (`0xE0`/`0xE4`)    | **软件快捷键主力** (`Ctrl+C/V/S/Z`)、按词移动 (`Ctrl+方向键`) | **保留 Unix/Emacs 血统** (`Ctrl+A/E/K` 光标控制)          | **生成 ASCII 控制码** (`^C` 杀进程、`^D` 退出、`^[` 等同 `Esc`) |
| **`Command`**     | GUI 修饰 (`0xE3`/`0xE7`)  | (PC 键盘此物理位即 `Win`/`Super`)                             | **所有图形快捷键主力** (`Cmd+C/V/S/Q`) + `Cmd+Space` 搜索 | 复制粘贴 (`Cmd+C/V`)，与 `^C` 零冲突                            |
| **`Alt`/`Opt`**   | 修饰位 (`0xE2`/`0xE6`)    | 菜单焦点、`Alt+Tab`、`Alt+F4`、`Alt+D` 地址栏                 | **按词跳跃/删除**、特殊字符、按住看菜单隐藏参数           | **化身 `Meta` 键** (`Alt+.` 末参、`Alt+B/F` 词跳转)             |
| **`Win`/`Super`** | GUI 修饰 (`0xE3`/`0xE7`)  | **OS 全局调度** (`Win+L` 锁屏、`Win+D` 桌面、`Win+方向` 分屏) | (此物理位在 Mac 键盘上是 `Command`)                       | 留给系统/平铺窗口管理器管窗口与工作区                           |

---

## 四、全球通行的“键鼠输入共识（Common Practices）”与隐形坑

B1 已经带大家认识了基础快捷键与多格式剪贴板；在这一节，我们从“系统架构与历史惯性”出发，把全球通用却最容易踩坑的**高阶键鼠习惯**一次性理透。

### 4.1 `Z-X-C-V` 与 `Ctrl + Y` / `Ctrl + Shift + Z` 的“重做内战”

1970 年代在 Xerox PARC 工作的 **Larry Tesler**（后加入 Apple，1983 年率先在 Apple Lisa 上落地，1992 年微软在 Windows 3.1 全面跟进）把文本编辑从痛苦的“切换模式”里解放出来，亲自挑了左下角排成一行的四个字母，让你左手能盲按、右手不离开鼠标：

* **`Z`**（紧邻边缘）：Undo（撤销）；
* **`X`**（一把张开的剪刀 / 删除叉号）：Cut（剪切）；
* **`C`**（Copy 首字母）：Copy（复制）；
* **`V`**（倒过来的校对插入符号 `^`）：Paste（粘贴）。

**最坑的分叉发生在“重做（Redo）”身上**：

* **微软 / Office 阵营习惯 `Ctrl + Y`**：大概是当年挑中了 `Z` 前面的 `Y`，至今 Word、Excel、Windows 记事本都在用 `Ctrl + Y` 重做；
* **Mac / 设计软件 / Linux / 现代跨平台阵营坚持 `Ctrl + Shift + Z`（Mac `Cmd + Shift + Z`）**：理由极其符合“正交语法”——**既然 `Shift` 代表动作逆转，那“逆转撤销（Undo）”自然就该是 `Shift + 撤销`**！
* **为什么建议你尽快戒掉 `Ctrl + Y`、改练 `Ctrl + Shift + Z`？** 因为在 macOS 全系统输入框、Bash 终端和 Emacs 系软件里，**`Ctrl + Y` 根本不是重做，而是 `Yank`（把刚才 `Ctrl + K` 剪切掉的文本吐回来）**；而在不少代码编辑器/IDE（如部分 JetBrains 默认配置）里，**`Ctrl + Y` 的意思是“整行删除（Delete Line）”**！无数人撤销过头想按 `Ctrl + Y` 恢复，结果啪一下把自己整行代码删得干干净净。记住 **`Ctrl / Cmd + Shift + Z` 才是更安全、跨平台一致的重做习惯**。

### 4.2 `Ctrl + Space` 与 `Ctrl + Shift`：中文生态与开发工具的世纪撞车

在欧美键盘上不存在“中英文输入法切换（IME Toggle）”，所以全世界编程 IDE（VS Code、IntelliJ、Eclipse）和 Emacs 才放心把 **`Ctrl + Space`** 绑定为**“强制触发代码自动补全 / 设置选区标记”**。

但自 Windows 95 / XP 时代起，中文 Windows 就定下了两套延续至今的交互习惯：

* **`Ctrl + Space`**：在当前输入法里切换“中文 / 英文输入态”；
* **`Ctrl + Shift` / `Alt + Shift`**：在多个已安装的输入法之间轮换（后来的 Windows 10/11 新增了不跟任何软件撞车的 **`Win + Space`** 专门切输入法列表）。

于是中国开发者必然撞上两个经典故障：

1. 在 VS Code 里想按 **`Ctrl + Space`** 看代码提示，输入法一闪切成了中文拼音（解决办法：在 Windows `时间与语言 → 输入 → 高级键盘设置 → 输入语言热键` 里把 `Ctrl + Space` 禁用，日常统一切英文态改用 `Shift` 或只用 **`Win + Space`** 切换全英文键盘布局）。
2. 在按三指快捷键（如 `Ctrl + Shift + P` 或 `Ctrl + Shift + F`）时半途犹豫松手了，结果单纯触发了一次 **`Ctrl + Shift`**，等你继续打字时发现键盘突然变成了全角搜狗或五笔——顺手检查关闭多余的输入法热键，能省去 80% 莫名其妙的打字故障。

### 4.3 文本导航与编辑的正交乘法表

高手打字改文档几乎不碰鼠标，也不是靠死记上百个快捷键，而是掌握了一套**“移动粒度 $\times$ `Shift` 选区”**的乘法口诀：


| 操作意图               | Windows / Linux                                                                                                                                                                                                          | macOS                                 | 加上 `Shift` 后的正交效果                      |
| :--------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------ | :--------------------------------------------- |
| **按单词跳转**         | `Ctrl + 左 / 右`                                                                                                                                                                                                         | `Option + 左 / 右`                    | 一次选中整个单词                               |
| **跳到行首 / 行尾**    | `Home / End`                                                                                                                                                                                                             | `Cmd + 左 / 右` (终端 `Ctrl + A / E`) | 从光标一口气选中到行首 / 行尾                  |
| **跳到文档头 / 尾**    | `Ctrl + Home / End`                                                                                                                                                                                                      | `Cmd + 上 / 下`                       | 从光标全选到文章开头 / 结尾                    |
| **删掉前一个单词**     | `Ctrl + Backspace`                                                                                                                                                                                                       | `Option + Backspace`                  | （终端里通用 `Ctrl + W` 或 `Alt + Backspace`） |
| **全选 / 保存 / 查找** | `Ctrl + A / S / F`                                                                                                                                                                                                       | `Cmd + A / S / F`                     | `Shift + F3` / `Ctrl+Shift+G` 反向查找上一个   |
| **高频撞车提醒**       | `Ctrl + W`（浏览器关标签，**但在 Linux/Bash 终端里是“删前一个词”！**）；`Ctrl + D`（浏览器收藏，**在终端是退出 `EOF`**，在 VS Code 是**选中下一个相同词**）；`Ctrl + P`（浏览器打印，在 VS Code 是**快速打开文件**）。 |                                       |                                                |

### 4.4 鼠标、滚轮与触控板被严重低估的“正统玩法”

鼠标和触控板同样是状态机，很多人用了一辈子电脑却只发挥了它们 30% 的功能：

1. **左键点击的“反悔窗口”与连击粒度**：
   * 按钮激活发生在 **`PointerDown` 之后、且在同一个目标范围内 `PointerUp` 的那一瞬间**。如果你不小心在网页或软件里按中了一个危险的“清空/删除”按钮，**只要手指还没松开，把鼠标拖出按钮范围之外再松手，操作就会被安全取消！**
   * 文本区里：**单击**定光标，**双击**选中整个单词，**三击**直接选中整行/整段（比拿鼠标小心翼翼从行头拖到行尾快十倍）。
2. **被遗忘的宝藏——鼠标中键（把滚轮直接按下去！）**：
   * **全平台浏览器神技**：用**中键**点任何网页链接 $\rightarrow$ 后台新标签页静默打开（再也不用右键选“新标签页打开”）；用**中键**点顶部任何标签页 $\rightarrow$ 直接关闭，根本不用去瞄那个小得要命的 `×`！
   * **Linux X11 / Wayland 的“双剪贴板”绝学（Primary Selection）**：在 Linux 桌面上，除了常规的 `Ctrl + C / V` 剪贴板（Clipboard）之外，还有一套独立的**“主选区（Primary）”**——**鼠标左键只要划蓝选中任何文字，它就已经就位；把光标移到终端或另一个窗口按下鼠标中键，立刻直接粘贴，全程不覆盖你 `Ctrl + C` 存着的内容！**（而在 Windows 浏览器里，中键点击空白处则会激活“万向自动平滑滚屏锚点”。）
3. **修饰键 + 滚轮 / 点击的组合威力**：
   * **`Shift + 滚轮`**：**横向滚动！** 处理极宽的 Excel 表格、时间轴、长代码对比时无比顺滑（不用去拉底部细如发丝的滚动条）；
   * **`Ctrl + 滚轮`**（Mac `Cmd + +/-`）：无极缩放网页、代码字体或画布，按 **`Ctrl + 0`** 一秒恢复 `100%`；
   * **`Ctrl + 点击`**（Mac `Cmd + 点击`）：多选不连续的文件/行（或在浏览器里后台打开链接）；**`Shift + 点击`**：先点开头、按住 `Shift` 点末尾，一秒框选中间全部几百个文件。
4. **拖拽状态机与触控板多指手势**：
   * 拖拽并非单纯的“按住移动”——系统内置了**拖拽防抖阈值（约 4–8 像素）**：按下后位移小于阈值并松手算“点击”；位移超过阈值才进入 `DragStart` 状态（若在拖拽半途后悔了，**手不松开直接按一下 `Esc` 键，拖拽立刻作废还原！**）。
   * 现代精密触控板（Mac 与 Windows Precision Touchpad）：**单指轻点** = 左键、**双指轻点** = 右键、**双指滑动** = 平滑滚轮、**双指捏合** = 缩放、**三指（或四指）左右滑** = 切换桌面 / 窗口（在 Mac 开启“辅助功能 $\rightarrow$ 指针控制 $\rightarrow$ 三指拖移”后，连按住窗口拖拽都不用费力按压触控板）。

---

## 五、触屏玻璃的物理真相：为什么一到手机上“全乱了套”？

拿一把物理键鼠和一块 6 英寸手机玻璃屏对比，触屏天然缺失了**三个桌面交互的根基**：

1. **没有“悬停态（Hover）”**：桌面鼠标在屏幕上划过时，光标一直在汇报坐标（`mousemove`），因此悬停弹出二级菜单、悬浮提示框（Tooltip）和改变光标形状（变手型/工字型）理所当然。而手机手指要么压在玻璃上（`Down`），要么悬在空中完全失联——**所以依赖 `Hover` 才能点开的网页菜单，在纯触屏手机上经常变成“永远点不进去的死结”**（只有带悬停感应的手写笔 `pointerType = "pen"` 才能短暂恢复悬停）。
2. **手指遮挡与按键坍缩**：手指肚直径大约 8–10 毫米，盖下去直接遮死 40×40 像素的小按钮；同时玻璃屏上既没有左右中三键，也没有滚轮和实体修饰键。所有操作只能靠**触点数量、停留时长、位移速度和屏幕边缘**去硬挤出来：
   * **单指轻点（Tap）与双击（Double Tap）**：注意历史上著名的 **“300ms 点击延迟”**——为了区分用户是要点链接还是“双击放大网页”，老版本手机浏览器每次单击都硬等 300 毫秒才派发点击（现代响应式网页靠禁止或声明 `viewport` 才消除了它）。
   * **长按（Long Press）**：被迫顶替“右键菜单”或“进入拖拽排序态”。
   * **拖移（Drag/Pan）vs 甩动（Swipe/Fling）**：手指贴着玻璃慢拖决定页面跟手移动量；手指快速一甩抬起，系统测出末速度，交给惯性物理引擎继续滑行。
   * **双指捏合（Pinch）与旋转**：同时接管缩放与画布旋转。
3. **系统级手势的“最高拦截权”**：就像桌面端内核会抢走 `Ctrl + Alt + Del`，手机操作系统会死死抢走屏幕边缘和特定多指手势。最经典的国内用户痛点：**几乎所有国产 Android 定制系统（HyperOS / ColorOS / OriginOS / HarmonyOS）都在系统层9默认开启了“三指下滑截屏”或侧边全屏返回**——当你在远程桌面或绘图 App 里兴致勃勃设置“三指滑动”手势时，手还没滑完，手机“咔嚓”给你截了张图，App 根本收不到事件！

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
\node[draw, rounded corners=3pt, fill=black!5, text width=2.2cm, align=center, minimum height=1.25cm] (down) at (-4.8, 0.2) {\textbf{1. 按下起点}\\PointerDown\\记录初始坐标与时间};
\node[draw, rounded corners=3pt, fill=black!10, text width=2.5cm, align=center, minimum height=1.25cm] (judge) at (-1.5, 0.2) {\textbf{2. 裁决分支}\\等待抬起、超时\\或移动超阈值};
\node[draw, rounded corners=3pt, fill=white, text width=4.9cm, align=center, minimum height=1.2cm] (tap) at (3.4, 2.0) {\textbf{分支 A：未超阈值且迅速抬起}\\触发单击 / 双击；若按错，拖动移出\\目标区域再松手即可\textbf{取消点击}};
\node[draw, rounded corners=3pt, fill=black!8, text width=4.9cm, align=center, minimum height=1.3cm] (hold) at (3.4, 0.2) {\textbf{分支 B：原地按住超时 (Long Press)}\\直接松手 $\rightarrow$ 弹出右键菜单\\不松手接着滑 $\rightarrow$ \textbf{AVNC 按住左键拖拽}};
\node[draw, rounded corners=3pt, fill=white, text width=4.9cm, align=center, minimum height=1.2cm] (move) at (3.4, -1.6) {\textbf{分支 C：立即移动超阈值 ($>$6 px)}\\桌面 = 选中/拖拽；触控 = 页面滚动/甩动\\AVNC 触控板模式 = \textbf{光标相对移动}};
\draw[->, thick] (down.east) -- (judge.west);
\draw[->, thick] (judge.east) -- (0.35, 0.2) -- (0.35, 2.0) -- (tap.west);
\draw[->, thick] (judge.east) -- (hold.west);
\draw[->, thick] (judge.east) -- (0.35, 0.2) -- (0.35, -1.6) -- (move.west);
\end{tikzpicture}
```

---

## 六、核心专题：在触屏上还原物理键盘与物理鼠标（`Unexpected Keyboard` 与 `AVNC` 解剖）

既然手机屏既没有实体键帽、也没有鼠标微动，为什么市面上大多数手机软键盘和远程工具依然难用？答案就两个字：**设计偷懒**——它们把手机当成了“发微信的组词玩具”，而不是“控制通用计算设备的完整输入终端”。

真正优秀的触屏交互，靠两套开源方案向我们展示了什么叫**“在玻璃上完美还原物理秩序”**。

### 6.1 还原物理键盘：`Unexpected Keyboard` 与 `Termux` 附加键栏

#### 为什么普通手机输入法进不了终端和远程桌面？

当你用常规拼音/英文预测输入法敲字时，系统走的是第一节管线图的 **3B 组词通道**：输入法把字母扣在私有缓冲里预测纠错，最后只吐出一串文本（`CommitText`），在浏览器与 Web 终端里它的 `e.keyCode` 甚至干脆变成无意义的 `229`（W3C IME 占位符）。同时，它把 `Ctrl`、`Alt`、`Esc`、`Tab`、方向键全部删光，把 `Shift` 阉割成了“大小写字母按钮”。

#### 物理键盘还原的四大设计准则

1. **用“三态粘滞机”等价还原多指并行和弦**：物理键盘靠手指一直按住 `Ctrl` 再敲 `C`；手机通常单指操作，必须把 `Shift`、`Ctrl`、`Alt`、`Meta (Win)` 做成严格可见的三态机（同时兼容横屏双手按住的真实 Hold 和弦）：

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
\node[draw, rounded corners=3pt, fill=black!5, text width=11.6cm, align=center, minimum height=1.1cm] (phys) at (0, 2.75) {\textbf{物理键盘（空间并行和弦）}：一指持续压住 \texttt{Ctrl} (\texttt{KeyDown}) + 另一指敲击 \texttt{c} $\rightarrow$ 同时释放 (\texttt{KeyUp})};
\draw[dashed, black!50] (-6.0, 1.9) -- (6.0, 1.9);
\node[fill=white, inner sep=2pt] at (0, 1.9) {\textbf{触屏单指等价还原：修饰键三态机}};
\node[draw, rounded corners=4pt, fill=white, text width=2.85cm, align=center, minimum height=1.35cm] (idle) at (-4.5, 0.2) {\textbf{1. 闲置态 (Idle)}\\修饰键未激活\\敲 \texttt{c} 仅输出字母 \texttt{c}};
\node[draw, rounded corners=4pt, fill=black!10, text width=3.05cm, align=center, minimum height=1.35cm] (latch) at (0, 0.2) {\textbf{2. 单次挂起 (Latched)}\\按钮高亮等待下一键\\打包 \texttt{Ctrl+c} 后自动熄灭};
\node[draw, rounded corners=4pt, fill=black!20, text width=2.85cm, align=center, minimum height=1.35cm] (lock) at (4.5, 0.2) {\textbf{3. 锁定态 (Locked)}\\长按/双击加锁常亮\\连续执行组合快捷键};
\draw[->, thick] ([yshift=7pt]idle.east) to[bend left=18] node[above, yshift=2pt] {单击 \texttt{CTRL}} ([yshift=7pt]latch.west);
\draw[->, thick] ([yshift=-7pt]latch.west) to[bend left=18] node[below, yshift=-2pt] {点 \texttt{c} 后打包并复位} ([yshift=-7pt]idle.east);
\draw[->, thick] ([yshift=7pt]latch.east) to[bend left=18] node[above, yshift=2pt] {双击 / 长按} ([yshift=7pt]lock.west);
\draw[->, thick, rounded corners=8pt] (lock.south) -- (4.5, -1.75) -- (-4.5, -1.75) node[midway, below, yshift=-2pt] {再次点击 \texttt{CTRL} 解锁（适用于连续按多词选区或连续翻页）} -- (idle.south);
\end{tikzpicture}
```

2. **用“键帽四角短滑”替代多层符号翻页**：早期模拟键盘试图把 104 颗键硬塞进手机竖屏，结果每个键帽像芝麻一样大。Android 开源名作 **`Unexpected Keyboard`**（GPL-3.0 开源，F-Droid / GitHub 可装，无广告）给出了天才解法——**保留大指肚友好的四行主键帽，把数字、括号 `{ } [ ]`、管道符 `|`、`~`、方向键、`Esc`、`Tab`、`F1–F12` 印在键帽四个角落，往对应角短滑一下即可触发！** 这在心智模型上完全等价于物理键盘的“按住 `Shift` / `Fn` 敲上档符号”，无需反复切换键盘面板；同时在长按 `Ctrl` / `Alt` / `Meta` / `Shift` 处于激活态时，直接绕过组词引擎向系统吐出带完整修饰掩码的真实 **`KeyEvent`**（甚至能自定义连击宏与硬件级键码）。
3. **中文输入法与控制栏的嫁接（Termux `extra-keys` + 侧键应急）**：需要频繁打中文时，可以在保留开源中文输入法（如 **Fcitx5 for Android**）的同时，利用 **Termux** 自带的附加键盘栏（`extra-keys`）在输入法上方常驻一条 `ESC / TAB / CTRL / ALT / 方向键`（支持上滑副键，如 `-` 上滑变 `|`），并在紧急情况下使用机身侧面物理**音量+ 键**组合应急（`音量+ 配 Q` 显示/隐藏按键栏，`音量+ 配 E/T/W·A·S·D` 发 `Esc` / `Tab` / 方向键）。

### 6.2 还原物理鼠标与桌面触控：`AVNC` 开源远程控制手势架构

如果说 `Unexpected Keyboard` 解决的是“触屏还原键盘”，那么 Android 上广受赞誉的开源 VNC 客户端 **`AVNC`**（GPL-3.0，F-Droid / GitHub 可获取，内置 SSH 隧道且支持高度自由的手势配置），就是一本活生生的**“如何用几根手指还原鼠标、滚轮和桌面状态机”**的教科书。

当你用手机去控制一台远端 Windows 或 Linux 桌面时，你会立刻撞上两大难题：**桌面按钮极小被手指挡住**，以及**如何区分“拖动画布看局部”和“拖走远端电脑里的窗口/文件”**。`AVNC`（`Settings -> Input -> Gestures`）用极其严密的手势架构化解了这些矛盾：

1. **双模式切换：`Direct Touch（直接触控）` vs `Touchpad Mode（触控板模式）`**：
   * **`Direct Touch`（直接指哪打哪）**：手指点中屏幕哪个像素，鼠标就瞬间瞬移过去点击。适合在大平板上直接戳大按钮，但在小手机上极其难受——你的手指肚永远盖住那个 12 像素的小关闭按钮，而且光标贴着屏幕边缘时根本够不到角落菜单。
   * **`Do actions at pointer`（关掉 `Direct Touch`，把 `1-Finger Swipe` 设为 `Move Pointer`，即笔记本触控板模式）**：**一旦开启这个配置，整块手机玻璃就变成了一块“相对位移触控板”！** 手指在屏幕任意空白舒适区滑动，远端鼠标指针跟手移动、永远清晰暴露在指尖视线之外；单指轻点不再直接戳手指底下，而是点击**鼠标指针当前所在的位置**（`Do actions at pointer`）。这是手机单手精准操作桌面软件、甚至在 Inkscape/Photoshop 里修图的决定性设计。
2. **手势分流字典（单指、双指、三指与长按拖拽状态机）**：
   * **`Single Tap / Double Tap`**：左键单击 / 左键双击。
   * **`Long Press`**：默认触发**鼠标右键**（或可配置为按住左键不放）。
   * **`Drag (Long press and swipe)` 设为 `Drag remote content`（精妙之处！）**：第五节状态机图里的分支 B 在此展现威力——当你**长按不松手直接接着滑动**时，AVNC 判定你不是要弹右键菜单，而是立刻向远端系统发送 `MouseLeftDown + Move`，直到松手才发 `MouseLeftUp`！于是你可以精准拖动远程窗口的标题栏、拉动滚动条、或拉框选中多个文件。
   * **`Two-Finger`（双指手势）**：**双指轻点（`Tap2`）** 默认呼出/收起虚拟键盘；**双指捏合/滑动（`Swipe2`）** 既可设为缩放平移本地查看视野，也可以映射为向远端发送**鼠标滚轮上下左右滚动**。
   * **`Three-Finger`（三指手势）**：新版 AVNC 支持自定义三指轻点与三指滑动（提醒：如前所述，国产安卓 ROM 若把三指下滑占为系统截屏，请在手机系统设置里先调整手势或改用三指轻点/上滑）。
   * **外设直通与 IME 桥接**：如果给平板插上蓝牙或 OTG 实体鼠标，开启 `Mouse Passthrough` 即可跳过手势翻译直接把真实鼠标左中右键与滚轮送给远端；需要向远程电脑输入中文时，AVNC 顶部或底部虚拟功能条还支持左滑展开一个“本地文本输入框”，让你用国内拼音打完字再一次性同步送进远程桌面，完美绕开 VNC 协议对中文直输的先天短板。

### 6.3 从手机反哺桌面：物理键盘的人体工学夺权

体验过触屏上的粘滞修饰键与四角空间分层后，回到电脑键盘你会看清标准 104 键的最大浪费：左手小指每天正对着几乎不用的 **`CapsLock`**，高频的 **`Ctrl`** 和 **`Esc`** 却缩在边缘。

用开源改键工具把触屏的分层状态机搬回电脑，立竿见影：把 **`CapsLock` 改成“轻点一下是 `Esc`，按住不放是 `Ctrl`”**（Tap-Hold 双态映射）。

* **macOS**：`系统设置 → 键盘 → 修饰键` 可零依赖互换，进阶双态用开源 **Karabiner-Elements**；
* **Windows**：微软开源 **PowerToys** 键盘管理器或 **AutoHotkey**；
* **Linux**：桌面环境选项，或底层通用的守护进程 **`keyd` / `kanata`**；
* **硬件固件**：开源键盘固件 **QMK / VIA / ZMK** 可把整套双态和分层写进键盘芯片本身，插在任何手机、平板或陌生电脑上插上即生效。

---

## 七、输入里的安全边界：内核防伪造、BadUSB 与商业输入法隐私

1. **内核级防劫持底线（`Ctrl+Alt+Del` 与 `SysRq`）**：Windows 将 **`Ctrl + Alt + Del`** 绑死在系统核心 `Winlogon` 的安全注意序列（SAS）上，任何普通软件无法拦截或伪造它，保证你解锁时面对的绝对不是木马画出来的假锁屏框。Linux 死机时，可用 **`Ctrl + Alt + F1..F7`** 切回纯文本控制台，或在启用 `/proc/sys/kernel/sysrq` 时按 **`Alt + SysRq`** 依次慢敲 **`R-E-I-S-U-B`**，从内核态强行抢回键盘控制权、把内存脏页刷盘（`Sync`，见 A3）、只读挂载保护磁盘（见 A1）后再安全重启。
2. **输入法（IME）：合法常驻的“超级键盘记录器”**：输入法站在内核与全部应用中间，拥有读取你一切非密码框击键与剪贴板的天然特权。在国内桌面与移动生态下，主流商业闭源输入法普遍捆绑联网词库、云剪贴板与热词推送，客观上构成了巨大的隐私敞口。**务实对策是场景分层**：
   * 桌面端系统原生自带输入法关掉云同步，或使用全本地离线开源的 **Rime 引擎**（小狼毫 / 鼠须管 / `fcitx5-rime`）；
   * 手机端使用开源无广告、不强制联网的 **Fcitx5 for Android** 负责日常中文，而在进入 Termux、远程桌面、加密工具时切到无网络权限的 **Unexpected Keyboard**；高敏密码交由 B3 介绍的 **Bitwarden** 自动填充，根本不经过键盘与剪贴板。
3. **硬件伪装与窗口监听隔离**：正如 A2 硬件底座所揭示的，任何插进 USB 口的设备只要声明自己是 HID 键盘（**BadUSB**），系统就会照单全收它的高速盲敲指令；而在桌面隔离上，Linux 现代 **Wayland**、macOS“输入监控”强授权以及 Windows **UIPI（禁止低权限程序向管理员窗口注入模拟按键）**，共同封死了昔日普通程序静默挂钩偷窥全系统按键与鼠标坐标的漏洞。

---

## 八、零依赖动手实验（PC 浏览器 / 终端 + 手机 Termux）

本节所有实验依然**零重型第三方依赖**，用系统自带浏览器与终端即可亲手验证整套输入状态机。

### 实验 1（PC 浏览器通用）：用 `F12` 同时抓出键盘状态、指针类型与拖拽按钮掩码

打开桌面浏览器任意空白标签页，按 **`F12`** 切到 `Console`（若提示不允许粘贴，按提示输入 `allow pasting` 回车），输入下面两行合并监听代码并回车：

```javascript
window.addEventListener('keydown', e => console.log('KEY', { code: e.code, key: e.key, keyCode: e.keyCode, ctrl: e.ctrlKey, shift: e.shiftKey, alt: e.altKey, meta: e.metaKey }));
window.addEventListener('pointerdown', e => console.log('PTR', { type: e.pointerType, button: e.button, buttons: e.buttons, pressure: e.pressure }));
```

点击网页空白处交还焦点，依次做以下测试观察输出：

1. **物理坐标 vs 逻辑字符**：先直接按 `a`，再按住 `Shift` 按 `a` $\rightarrow$ `code` 永远是 `'KeyA'`，只有 `key` 从 `'a'` 跳成 `'A'`。
2. **输入法拦截真相**：切到中文拼音输入法敲字母 `n` $\rightarrow$ 立刻看到 `key: 'Process'`、**`keyCode: 229`**，这正是前文说的输入法劫持组词通道！
3. **隐形硬件键与内核截留**：在普通 PC 笔记本上**单独按 `Fn`**，或按 **`Ctrl + Alt + Del`**（Windows），控制台静默无输出——一个没出芯片，一个被内核安全桌面拦腰截断。
4. **指针设备与按键掩码（Mouse / Touch）**：分别用**左键（`button: 0`）、中键按滚轮（`button: 1`）、右键（`button: 2`）**点击网页；再试试**先按住左键不放的同时按下右键** $\rightarrow$ 看 **`buttons`** 从 `1` 变成 `3`（二进制 `0b01 | 0b10` 和弦位图！）；用带触屏的电脑/平板屏幕点一下，你会看到 `type: 'touch'`！
5. **亲手验证树状捕获劫持与剪断冒泡**：再向控制台贴入下面一行（把测试页面切到一个够长可滚动的网页效果更好）：

```javascript
window.addEventListener('keydown', e => { if (e.code === 'Space') { console.log('2. 捕获期半路劫持空格!'); e.preventDefault(); e.stopPropagation(); } }, { capture: true });
```

点一下网页空白处按**空格键**：你会看到不仅页面不再往下滚动（`preventDefault()` 取消了默认翻页），而且最初挂在冒泡阶段的 `KEY` 日志也彻底消失了（`stopPropagation()` 截断了事件继续下传与冒泡）！

*(关闭该标签页即自动结束监听。)*

### 实验 2（Linux / macOS / 手机 Termux 终端）：用 `Ctrl + V` 抓出 `Ctrl` 砍掉高位的二进制原形

在任何 POSIX 终端（Linux / macOS / 手机 Termux）运行：

```bash
cat -v
```

`cat -v` 会把不可见的 ASCII 控制符以 `^字母` 的形式显形打印。按一下 **`Ctrl + V`**（告诉终端驱动“把紧接着的下一个按键原封不动打印，别执行”），然后依次验证：

1. **`Ctrl + V`** 后按 **`Enter`（回车）** $\rightarrow$ 打印 **`^M`**；再试 **`Ctrl + V`** 后按 **`Ctrl + M`** $\rightarrow$ 同样打印 **`^M`**（`0x0D`，A1 换行乱码的真身）！
2. **`Ctrl + V`** 后按 **`Esc`** $\rightarrow$ 打印 **`^[`**；再试 **`Ctrl + V`** 后按 **`Ctrl + [`** $\rightarrow$ 同样打印 **`^[`**（`0x1B`）。
3. **`Ctrl + V`** 后按 **`Ctrl + C`** $\rightarrow$ 这次没杀掉程序，忠实打印出 **`^C`**（`0x03`）。
4. 最后不按 `Ctrl + V`，在空行直接按 **`Ctrl + D`**（或 `Ctrl + C`）退出 `cat`。

### 实验 3（手机 Termux 实操）：配出还原物理键盘的双层控制条，体验粘滞与侧键

打开手机 **Termux**，我们把底栏升级为包含完整 `ESC` / `TAB` / `CTRL` / `ALT` / `HOME` / `END` / 方向键的物理还原操作条：

1. 先备份原配置并确认是否已有自定义：

```bash
mkdir -p ~/.termux && cp -n ~/.termux/termux.properties ~/.termux/termux.properties.bak 2>/dev/null || true
grep -n "extra-keys" ~/.termux/termux.properties 2>/dev/null || echo "尚无自定义按键栏"
```

2. 写入双层物理控制栏配置（若上方查询已显示存在旧的 `extra-keys`，请先用 `cat ~/.termux/termux.properties` 确认避免重复追加）：

```bash
cat << 'EOF' >> ~/.termux/termux.properties
extra-keys = [ \
  ['ESC','/','-','HOME','UP','END','PGUP'], \
  ['TAB','CTRL','ALT','LEFT','DOWN','RIGHT','PGDN'] \
]
EOF
termux-reload-settings
```

3. 动手验证状态机：
   * **单次粘滞（Latched）**：输入 `sleep 30` 回车卡住终端；**点一下**底栏 `CTRL`（高亮激活），再去点手机输入法上的字母 **`c`** $\rightarrow$ 瞬间触发 `^C` 杀掉 `sleep`，`CTRL` 自动复位熄灭！
   * **物理侧键兜底**：按住机身**音量+ 键**轻点 **`Q`** 切换显示/隐藏附加栏；输入字符时按住**音量+ 键**配 **`W/A/S/D`** 直接移动光标。
   * **（延伸体验）**：如果你常在手机上用终端或远程控制电脑，强烈建议在 F-Droid 下载体验开源的 **`Unexpected Keyboard`**（感受键帽四角短滑出所有括号/`|`/`~` 与粘滞物理修饰键）以及 **`AVNC`**（在 `Settings -> Input -> Gestures` 里试着关闭 `Direct Touch`、把 `1-Finger Swipe` 改为 `Move Pointer`、把 `Drag` 设为 `Drag remote content`，亲自体验一把手机变身精准电脑触控板与拖拽画布的震撼）。

*(如需还原实验 3 的配置，运行 `mv ~/.termux/termux.properties.bak ~/.termux/termux.properties 2>/dev/null || rm -f ~/.termux/termux.properties` 并执行 `termux-reload-settings` 即可。)*

---

## 本篇核心复盘

1. **一切输入皆状态机**：键鼠与触屏输出的从来不是表面上的“字符”或“点击结果”，而是通断状态（`KeyDown/Up`）、位移增量与多指触摸流（`PointerEvent`），中途还需经历内核安全拦截与 IME/手势缓冲分叉。
2. **窗口内部是双向树状分权与事件循环**：输入流沿着 UI 树**下行捕获劫持**（抢权需补发 `CANCEL` 善后）与**上行冒泡**（用 `stopPropagation` 断传播、`preventDefault` 禁默认行为），并在单线程事件循环与节流/防抖治理下防止主线程卡死。
3. **共识背后都有物理与历史逻辑**：`Z-X-C-V` 源于单手盲按与无模式编辑，`Ctrl + Shift + Z` 比常与编辑器/Emacs 撞车的 `Ctrl + Y` 更稳妥；鼠标左键松手前拖出可反悔，滚轮中键负责后台开/关标签与 Linux 主选区直贴，`Shift/Ctrl + 滚轮` 分别管横移与缩放。
4. **跨模态设计的关键在于“维度还原”**：没有按键与悬停的玻璃屏并不注定残废——**`Unexpected Keyboard`** 用三态粘滞机和四角短滑还原物理键帽，**`AVNC`** 用触控板模式（`Do actions at pointer`）与长按滑动状态机（`Drag remote content`）还原鼠标精度与拖拽，这正是“对象与状态”思维在交互设计中的最高体现。
