---
title: "Termux 深度指南：Bionic 依赖真相、Root 权限边界与 OpenCode 原生实战"
tags:
  - 报纸
---



在《导言》的热身里，我们第一次提到了手机上的神器 **Termux**；在 B2、C《输入秩序》和 C《包管理器》里，你已经能用它跑命令、配键盘、查依赖链。但只要你开始在 Termux 里装编程工具、拉 GitHub 上的开源二进制程序，或者跑起 `npm`/`pip`/AI Coding Agent，迟早会被一连串诡异现象拦住去路：

* 明明从官方 Releases 下载了写着 `linux-arm64` 的可执行文件，文件也 `chmod +x` 了，一运行却报错 `No such file or directory` 或 `libm.so.6: not found`；
* 明明在 Debian 上畅通无阻的 `pip install`，到了 Termux 里编译 C 扩展却满屏找不到 `<stdio.h>` 或 `/bin/sh`；
* 本想在 Termux 里切一次 `su` 搞定某个高权限操作，结果退出来之后，连最基本的 `pkg update` 都彻底报废了……

这一篇专门把 Termux 的**底层依赖特殊性（Bionic libc）**、**Root 设备的能与不能（以及致命权限坑）**，以及 2026 年在手机本地跑通 **OpenCode AI 编程助手（配合免费 DeepSeek 额度）** 的原生路线一次讲透。

---

## 一、为什么 Linux ARM64 软件在 Termux 里跑不起来？—— `Bionic libc` 与四重环境隔离

很多人误以为“Android 用的也是 Linux 内核，我的手机又是 64 位 ARM（`aarch64`），那 Ubuntu/Debian ARM64 的软件直接拷进 Termux 就能跑”。

大错特错。**“内核相同”不代表“用户态 C 标准库（libc）和系统目录秩序相同”**。

### 1.1 `glibc` vs `Bionic libc`：同一套内核上的两种“方言”

几乎所有桌面与服务器 Linux 发行版（Ubuntu、Debian、Fedora）都站在 **GNU `glibc`** 这块地基上。程序编译时，编译器会默认把动态链接器路径写死在文件头里——比如 `/lib/ld-linux-aarch64.so.1`，并期待运行时去 `/lib` 和 `/usr/lib` 里寻找 `libc.so.6`、`libm.so.6`。

而 Google 为 Android 手机打造的并不是 GNU 用户态，而是轻量化重写的 **`Bionic libc`**（动态链接器位于 `/system/bin/linker64`）：

1. **没有 `/lib` 和 `/usr/bin`**：在标准 Android 文件系统里，根目录下压根不存在 `/usr/bin/env`、`/bin/sh` 或 `/lib/ld-linux-aarch64.so.1`。当你直接运行一个桌面 Linux 编出来的可执行文件时，内核加载器找不到它文件头里写死的链接器路径，甚至不会报“缺库”，而是直接给你甩出一句让人摸不着头脑的 **`No such file or directory`**！
2. **ABI 与头文件差异**：Bionic 为了省内存和适配手机环境，在线程库（直接并入 `libc.so`，没有独立的 `libpthread.so`）、部分系统调用包装以及 DNS 解析机制（没有传统 `/etc/resolv.conf` 体系，走 Android `netd`）上与 `glibc` 存在大量细微差异。
3. **App 沙盒与 `$PREFIX` 迁徙**：Termux 本质上仍是一个受 Android 权限与 SELinux 沙盒约束的普通 App，它无权在系统根目录 `/` 下新建 `/usr`。于是 Termux 开发者把整套 Unix 根目录搬进了 App 私有目录里：
   * `$HOME` = `/data/data/com.termux/files/home`
   * `$PREFIX` = `/data/data/com.termux/files/usr`（这里才是 Termux 自己的 `bin/`、`lib/`、`etc/`）
   * 所有你通过 `pkg install` 装进来的软件包，全都是 Termux 社区用 Android NDK 对着 **Bionic libc** 重新打补丁编译、并把路径硬改写为 `$PREFIX` 后的专属产物。

### 1.2 为什么官方 APK 死守 `targetSdkVersion 28`？以及 `termux-exec` 的魔法

* **为什么不能把 Google Play 版和 F-Droid / GitHub 版混装？** 除了我们在《导言》提过的签名密钥不一致之外，背后还有一条死硬的系统规则：从 **Android 10（API 29）** 起，Google 强制收紧了 W^X 安全策略——**禁止普通 App 在自己可写的私有目录（`app_data_file`）里直接 `execve` 执行下载下来的二进制程序**！为了保住 `pkg install` 下载即运行的能力，F-Droid 与 GitHub 官方版本被迫长期将安装包声明的 `targetSdkVersion` 锁在 **28（Android 9 兼容模式）**（也正因此无法顺畅满足 Google Play 逐年抬高的目标 API 上架要求）。
* **`termux-exec` 如何骗过传统 Unix 脚本？** GitHub 上随便拉一个脚本，第一行往往写着 `#!/bin/sh` 或 `#!/usr/bin/env bash`。在没有 `/bin/sh` 的 Android 上按理说一句都跑不通。Termux 巧妙利用 **`LD_PRELOAD`** 机制，默认预加载了 `libtermux-exec-ld-preload.so`：每当进程发起 `execve()` 系统调用想执行 `/bin/...` 或 `/usr/bin/...` 时，它在用户态半路截胡，偷偷把路径翻译成 `$PREFIX/bin/...` 再真正交给内核执行！
* **`~/storage`（`/sdcard`）的物理禁区**：正如 A1《文件系统》所说，用 `termux-setup-storage` 映射进来的手机共享存储（`/sdcard`）在 Android 上挂载了 **`noexec` 且不支持标准 Unix 符号链接与权限位**。**永远把代码仓库、编译项目和脚本留在 `$HOME` 里，不要在 `~/storage/shared` 里做开发或 `chmod +x`！**

### 1.3 当你想跑原版 Linux 软件时的五条路（从 Bionic 到 pKVM 主线内核）

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
\node[draw, rounded corners=3pt, fill=black!12, text width=11.75cm, align=center, minimum height=1.05cm] (el2) at (0.10, -2.45) {\textbf{物理芯片 + ARM EL2 Hypervisor 隔离层 (pKVM)}\\位于宿主机内核之下，以 Stage-2 页表硬件级隔离主机与虚拟机内存};
\node[draw, rounded corners=3pt, fill=black!6, text width=8.25cm, align=center, minimum height=1.05cm] (host) at (-1.65, -0.85) {\textbf{Android 宿主机内核 (EL1) + SELinux 沙盒}\\限制普通 App 只能读写各自 UID 沙盒目录};
\node[draw, rounded corners=3pt, fill=white, text width=2.45cm, align=center, minimum height=2.65cm] (bionic) at (-4.55, 1.60) {\textbf{1. 原生 Bionic}\\(免 Root 主力)\\\texttt{pkg} + \texttt{bun}\\\texttt{termux-exec}\\原生快、省电};
\node[draw, rounded corners=3pt, fill=black!4, text width=2.45cm, align=center, minimum height=2.65cm] (proot) at (-1.65, 1.60) {\textbf{2. PRoot 模拟}\\(免 Root 容器)\\\texttt{ptrace} 截调用\\跑 glibc Debian\\假 \texttt{uid=0} 较慢};
\node[draw, rounded corners=3pt, fill=black!10, text width=2.45cm, align=center, minimum height=2.65cm] (root) at (1.25, 1.60) {\textbf{3. Root 提权域}\\(需 \texttt{tsu}/Magisk)\\真 \texttt{uid=0}/\texttt{chroot}\\可控硬件网络\\易染坏 \texttt{\$PREFIX}};
\node[draw, rounded corners=3pt, fill=white, text width=2.85cm, align=center, minimum height=4.30cm] (pkvm) at (4.55, 0.775) {\textbf{4. pKVM / AVF}\\\textbf{硬件虚拟机}\\(免 Root 独立内核)\\可跑\textbf{完整主线}\\\textbf{Linux 内核}\\原生 glibc/Docker\\与 Wayland GPU\\(视 OEM 放行 EL2)};
\draw[->, thick] (bionic.south) -- (-4.55, -0.325);
\draw[->, thick] (proot.south) -- (-1.65, -0.325);
\draw[->, thick] (root.south) -- (1.25, -0.325);
\draw[->, thick] (host.south) -- (-1.65, -1.925);
\draw[->, thick] (pkvm.south) -- (4.55, -1.925);
\end{tikzpicture}
```


| 技术方案                       | 是否需要 Root                       | 底层原理                                                                                                   | 优缺点与典型场景                                                                                                                                                                                                          |
| :----------------------------- | :---------------------------------- | :--------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **原生 Termux Bionic** (`pkg`) | **不需要**                          | 为 Android Bionic 专门重编的原生二进制                                                                     | **性能最快、耗电最低**；日常开发（Git/Python/Node/Bun/Rust/OpenCode）绝对首选                                                                                                                                             |
| **`glibc-repo` 混合方案**      | 不需要                              | 借助独立 glibc 运行时 + 用户态 ELF 加载器/补丁                                                             | 可跳过 PRoot 跑部分闭源或桌面 ARM64 Linux 二进制，但兼容性依赖维护补丁                                                                                                                                                    |
| **`proot-distro` 容器**        | **不需要**                          | 用 Linux `ptrace` 在用户态拦截并伪造系统调用与假根目录                                                     | 可免 Root 完整跑起 Ubuntu/Debian/Arch 及 `apt`；但每次系统调用都会触发调试拦截，**磁盘编译明显偏慢**，且没有真内核权限（注：手敲原始 `proot` 需先 `unset LD_PRELOAD` 避开 `termux-exec` 冲突，`proot-distro` 已内置处理） |
| **真 `chroot` 容器**           | **必须 Root**                       | 直接调用内核级 `chroot` 切换根目录与挂载 `/dev` `/proc` `/sys`                                             | 接近原生芯片满血速度、能动底层网络与系统工具，但打破沙盒隔离                                                                                                                                                              |
| **AVF / `pKVM` 虚拟机**        | **不需要**(依赖硬件/OEM 放行 `EL2`) | 利用 ARM **`EL2`（pKVM）** + `crosvm` 运行独立虚拟机（Android 15/16 内置 **Linux Terminal** / `pocketvm`） | **可跑原生 glibc、Docker、Wayland 图形应用甚至完整 Linux 主线内核**；硬件强隔离；但内存占用较高且部分 OEM 锁死 `EL2` 导致不可用                                                                                           |

**2025–2026 年的新浪潮——`pKVM` 与手机里的“完整主线 Linux 内核”**：随着 Android 15/16 全面推广 **AVF（Android Virtualization Framework）** 与基于 ARM `EL2` 特权级（详见《Android 刷机进阶》）的 **`pKVM`（Protected KVM）**，手机终于不需要靠 `ptrace` 模拟，也能在**免 Root** 前提下用 `crosvm` 拉起一台拥有**真正独立 Linux 内核（甚至直接引导未魔改的 Linux 主线内核，如 `Ferrochrome` 与开源项目 `pocketvm`）**的完整 Debian 虚拟机！不仅系统自带的“Linux 开发环境 / 终端”能原生跑 `apt`、`gcc`、Docker 与基于 `virtio-gpu` 的图形软件，且客机内存连被攻破的 Android 宿主机（`EL1`）也无法偷窥。不过受限于芯片厂商与 OEM 策略（如部分骁龙固件仅开放受保护 VM 而卡住非受保护终端模式，或三星 Knox 与 `EL2` 冲突），并非所有国产手机都能开箱即用——因此 **Termux 凭借极低开销、直通宿主机存储与跨全机型通吃的能力，依然是日常命令行不可或缺的基石**。

---

## 二、手机上有 Root 权限时：能做什么，以及绝对不能踩的雷

不少极客玩家（尤其是读过《Android 刷机进阶》已经解过 Bootloader 锁、刷了 **Magisk / KernelSU / APatch** 的玩家）手里的机器自带 Root。**在 Termux 里用 Root 是一把极其锋利的双刃剑——用对了如虎添翼，用错了瞬间把整个 Termux 环境搞瘫痪甚至危及整部手机安全。**

### 2.1 千万别在 Termux 里傻敲原版 `su`，请用 `tsu`

如果直接在 Termux 里敲安卓系统自带的 `su`，你会发现自己瞬间被踢进 `/system/bin` 下的简陋安卓 Shell，原本装好的 `git`、`python`、`nano`、`$PREFIX` 环境变量全都没了（报错 `not found`）。

正确做法是留在普通 Termux 下先装 Termux 官方包装工具：

```bash
pkg install tsu
```

装好之后，`tsu`（或者新版附带的 `sudo`）会在请求 Root 授权的同时，**把 Termux 自己的 `$PREFIX/bin`、`$HOME` 和终端配置优雅地继承过去**。

### 2.2 高频灾难警告：为什么绝对不能用 Root 身份运行 `pkg` / `npm` / `pip`？

这是 Termux 玩家踩得最多、最惨痛的坑（甚至官方在 `apt` 里专门加过防呆警告）：

1. **UID 属主污染原理（回顾 A1《文件系统》）**：平时 Termux 以普通 App 身份运行（例如系统分配的 `uid=10411`），`$PREFIX` 和 `$HOME` 里所有缓存、索引、配置文件都属于这个普通 UID。一旦你在 `tsu` 提权成 `uid=0 (root)` 后顺手敲了 `pkg update`、`npm install` 或修改配置文件，**新生成的文件与索引会被强行盖上 `root:root` 的所有权印章（还可能改写 SELinux 安全上下文）**！
2. **退回普通用户瞬间全盘瘫痪**：当你退出 Root 回到普通 Termux，所有日常命令都会立刻炸出 `Permission denied`——因为 `uid=10411` 已经改不动 `uid=0` 占着坑的 `/var/lib/apt/lists`、锁文件甚至 `~/.bashrc`！
3. **补救与防呆铁律**：
   * **绝对禁止**在 Root 状态下跑 `pkg`、`apt`、`pip`、`npm` 或编译普通项目；
   * 只有确实需要操作安卓系统底层（比如读取其他分区、抓无线网卡包、挂载真 `chroot` 容器、调整系统路由表）时，用单条 **`sudo <具体命令>`** 精确提权，干完立刻退回普通用户；
   * 如果以前不小心弄乱了属主，必须借用 Root 身份对照 `/data/data/com.termux` 本身正确的 UID/GID 与 SELinux 上下文，对 `/data/data/com.termux/files` 执行恢复修复（`chown -R` 与 `chcon -R`）。

### 2.3 Root 环境下运行 AI Agent 的核弹级风险

后面我们要介绍在 Termux 里跑 **OpenCode** 这类终端 AI Coding Agent。这类工具的本质就是**“能替你读文件、改代码并自主执行 Shell 命令的自动化代理人”**。

* 在**免 Root** 的标准 Termux 里，哪怕 AI 发癫执行了什么糊涂指令，Android 的 App 沙盒与 SELinux 也把它死死锁在 `com.termux` 自己的几个文件夹里，伤不到你的微信数据、银行 App 和系统引导分区；
* **一旦你在一个开启了免密码 `tsu`/Root 的 Shell 里启动 OpenCode**，等于把整台手机的最高内核控制权（`uid=0`）直接交给了大模型——无论是模型幻觉敲错一行路径，还是某段仓库 README / 网页里藏着“提示词注入”诱使 Agent 删掉关键分区或偷读 `/data/data` 隐私，造成的都是**不可逆的整机级灾难**！**铁律：永远只在普通非 Root 用户的 Termux 会话里启动 AI Agent！**

---

## 三、在手机原生跑起 AI 编程终端：`OpenCode` 与免费 `DeepSeek` 实战

### 3.1 为什么普通方式装不上 OpenCode？社区 `Spectra010s/opencode-termux` 的原生 Bionic 破局

**OpenCode** 是 2025–2026 年在终端极客圈极其流行的一款开源 AI Coding Agent（TUI 终端交互体验出众，支持接入两百多种模型、内置工具调用、Build/Plan 双模式与本地 Web 界面）。

然而官方发布的 Linux ARM64 安装包和 `npm` 包在手机端一度把无数人挡在门外——**官方 CLI 用 `Bun` 编译出来默认绑定桌面 GNU `glibc`，内部还嵌着 glibc 版的终端界面原生库 `libopentui.so`**，直接跑在 Termux 上必定撞上 `Bionic` 链接失败；用 `npm` 装也会因为平台检测是 `android` 而直接拒绝。

2026 年社区开发者们（例如大家常提及的 **`Spectra010s/opencode-termux`**、以及 `Hope2333/opencode-termux` 等原生移植项目）完成了一次极漂亮的工程“嫁接”，彻底绕开了笨重的 `proot` 和 `glibc`：

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
\node[draw, rounded corners=3pt, fill=black!5, text width=3.4cm, align=center, minimum height=1.3cm] (off) at (-4.3, 2.2) {\textbf{官方 Linux 版 OpenCode}\\编译时动态/内嵌链接\\GNU \texttt{glibc} + \texttt{libopentui.so}};
\node[draw, rounded corners=3pt, fill=white, text width=3.8cm, align=center, minimum height=1.3cm] (err) at (0.1, 2.2) {\textbf{尝试直接运行失败}\\寻找 \texttt{/lib/ld-linux-aarch64}\\与 \texttt{libm.so.6} 均找不到！};
\node[draw, rounded corners=3pt, fill=black!15, text width=3.2cm, align=center, minimum height=1.3cm] (fail) at (4.4, 2.2) {\textbf{Termux 报错阻断}\\(\texttt{No such file} 或\\ \texttt{CANNOT LINK})};
\draw[->, thick] (off.east) -- (err.west);
\draw[->, thick] (err.east) -- (fail.west);
\draw[dashed, black!50] (-6.0, 1.15) -- (6.0, 1.15);
\node[fill=white, inner sep=2pt] at (0, 1.15) {\textbf{Termux 原生 Bionic 嫁接方案 (官方源 / Spectra010s 路线)}};
\node[draw, rounded corners=3pt, fill=white, text width=3.4cm, align=center, minimum height=1.35cm] (bun) at (-4.3, -0.1) {\textbf{1. 纯 JS 包 + 原生依赖}\\OpenCode JS Bundle\\跑在 Termux 原生 \texttt{bun} 上};
\node[draw, rounded corners=3pt, fill=black!5, text width=3.8cm, align=center, minimum height=1.35cm] (so) at (0.1, -0.1) {\textbf{2. 重编 Bionic 原生库}\\用 Android NDK 重编 \texttt{libopentui.so}\\与 \texttt{ripgrep} / \texttt{libc++}};
\node[draw, rounded corners=3pt, fill=black!10, text width=3.2cm, align=center, minimum height=1.35cm] (run) at (4.4, -0.1) {\textbf{3. Android 链接器直通}\\无需 PRoot 零损耗原生运行\\可接入 Free DS 或自带 Key};
\draw[->, thick] (bun.east) -- (so.west);
\draw[->, thick] (so.east) -- (run.west);
\end{tikzpicture}
```

他们把 OpenCode 拆解成纯 JavaScript 模块图直接运行在 Termux 原生编译的 **`bun` + `ripgrep` + `libc++`** 之上，再用 Android NDK 把关键的 `libopentui.so` 重编成纯 **Bionic** 动态库——**无需 Root、无需 PRoot、无需 glibc，在手机上实现原生零损耗启动！** 而到了 2026 年底，这条路线已经成熟到 **`opencode` 直接进入了 Termux 官方默认仓库**（连 `Spectra010s/opencode-termux` 仓库首页也在 2026 年 12 月最新说明中宣布优先推荐直接 `pkg install opencode`，自身脚本转为归档备选）。

### 3.2 免费 `DeepSeek` 额度与隐私底线（避开白嫖里的坑）

很多同学在手机上装 OpenCode，是冲着它内置的 **OpenCode Console（原名 OpenCode Zen）免绑卡免费模型额度**来的——其中最热门的正是官方直接提供的一定每日限额免费 **`DeepSeek` 编码模型**（例如 2026 年下半年主力上线的 **`DeepSeek V4.1 Flash Free`**，`deepseek-v4.1-flash-free`，拥有 200K 上下文窗口）。

使用时务必看清三条真实规则与安全边界：

1. **免费额度的边界**：`DeepSeek V4.1 Flash Free` 属于限时限额的每日免费模型，**仅限在 OpenCode 客户端内部使用**（通过终端里的 `/connect` 连接 OpenCode 官方免费网关并在 `/models` 中选定，不能拿去给其他第三方软件当无限白嫖 API），高频重度跑大工程时会撞上每日配额限制；额度用完或想求极致稳定，随时可以在 `/connect` 里换绑你自己的 DeepSeek 官方 API Key 或其他服务商 Key。
2. **擦亮眼睛看清免费模型的数据留存协议！** OpenCode 免费列表里同时轮换着十来个模型，它们的隐私政策天差地别——根据 2026 年底官方模型条款：**`DeepSeek V4.1 Flash Free`**（与 `HY4 Flash Free`）明确承诺**零数据留存且不用你的代码做模型训练（Zero Retention & No Training）**；而免费列表中另一些带体验/匿名代号的模型（如部分测试期/隐身模型）**会明确保留日志甚至用于反馈训练**！哪怕用前两者，**也绝不要把包含真实生产私钥、`.env` 密码或涉密商业代码的目录直接敞开喂给任何外部云端免费模型。**
3. **远离“自动切 IP / 无限白嫖插件”**：网上流传着一些打着“无限白嫖 OpenCode 免费额度”旗号、靠脚本疯狂自动切换代理节点刷匿名配额的第三方插件或魔改脚本。不仅极易触发风控封号，让陌生脚本替你代理 AI 对话和接管本地目录还带有极高的供应链投毒风险，得不偿失。

---

## 四、零依赖/轻量实战：亲眼看见 Bionic 内存映射、安全跑通 OpenCode

*(提醒：以下全部实验请确保处于**普通非 Root 的 Termux 窗口**中执行；仅实验 3 针对已 Root 设备的玩家做只读权限体检。)*

### 实验 1（全设备免 Root）：从内核 `/proc/self/maps` 揪出 Bionic libc 与 `termux-exec`

不用装任何额外分析软件，直接利用 Linux 内核暴露给每个进程的 `/proc/self/maps` 内存映射表，看一眼一条普通的 Termux 命令运行时到底加载了什么底层库：

```bash
echo "CPU架构: $(getprop ro.product.cpu.abi)"
echo "PREFIX=$PREFIX"
echo "LD_PRELOAD=$LD_PRELOAD"
grep -E 'bionic|linker64|termux-exec' /proc/self/maps | head -n 12
```

盯紧屏幕输出的三样铁证：

1. `LD_PRELOAD` 里躺着 **`libtermux-exec...so`**——这就是替你半路改写 `#!/bin/sh` 的隐形翻译官；
2. `grep` 进程的内存空间里赫然挂着 **`/system/bin/linker64`** 和 **`/.../bionic/libc.so`**——没有一丝 GNU `glibc` 的影子！

顺手再验证一遍共享存储的 `noexec` 禁区（假设你此前已做过 `termux-setup-storage`）：

```bash
echo '#!/bin/sh' > ~/test-home.sh && echo 'echo "OK from HOME"' >> ~/test-home.sh
chmod +x ~/test-home.sh && ~/test-home.sh
```

在 `$HOME` 里完美运行！接着把同一份脚本拷进 `~/storage/downloads` 再试一次执行，你会立刻撞上权限拒绝——今后凡是遇到克隆代码不能执行、`cargo` 或 `npm` 报符号链接/权限错误，先检查自己是不是误站进了 `/sdcard` 里！*(测完顺手 `rm -f ~/test-home.sh` 清理即可。)*

### 实验 2（免 Root）：安全安装原生 OpenCode 并配通免费 DeepSeek（带 Git 安全护栏）

1. **换好国内镜像并安装官方原生仓库版（推荐）**：
   先执行 `termux-change-repo` 选择国内较快镜像（如清华 Tuna / 南大 NJU / 中科大 USTC），然后更新并直接从 Termux 默认源安装原生 Bionic 版 OpenCode（约占用百余 MB 空间，要求 Android 9 及以上 `aarch64`/`x86_64` 机型）：

```bash
pkg update && pkg upgrade -y
pkg install -y git opencode
```

*(注：如果你当前所在的镜像源暂未同步最新 `opencode` 包，也可以前往开源仓库 `Spectra010s/opencode-termux` 查阅其 Release 安装说明——遵循 C《包管理器》的供应链防线，**在把任何 `install.sh` 喂给 `sh` 之前，务必先用 `curl -fsSL <链接> | less` 通读脚本内容、确认它只从官方 Release 拉包并校验 SHA-256，绝不闭眼运行陌生一键脚本！**)*

2. **搭好本地 Git 沙盒护栏再启动（呼应 C《Git 与版本管理》）**：
   永远不要直接在 `$HOME` 根目录启动 AI Agent！专门建一个小练习文件夹并用 `git init` 锁住底座：

```bash
mkdir -p ~/ai-sandbox && cd ~/ai-sandbox
git init
echo "print('hello termux')" > demo.py
git add demo.py && git commit -m "init: clean baseline"
```

3. **启动并选择免费 DeepSeek 模型**：

```bash
opencode
```

* 进入漂亮的全屏终端界面（TUI）后，输入 **`/connect`** 回车，选择官方 OpenCode（Console / Zen）通道完成免卡授权连接（或按需填入你自己的 DeepSeek API Key）；
* 输入 **`/models`** 回车，从列表中找到并选中 **`DeepSeek V4.1 Flash Free`**（若当期免费列表有轮换，注意挑选标注零留存/不用于训练的模型）；
* 先发一条只读指令测试：`"请只读取 demo.py 并解释它的作用，不要修改任何文件"`——感受一下原生 Bionic 跑在手机端几乎零延迟的流式响应；后续一旦让它动手改代码，随时退出来敲 `git diff` 逐行审计，改砸了一键 `git restore .` 还原！
* **触屏键位小贴士（呼应 C《输入秩序》）**：OpenCode 默认用 `Shift + Tab` 在 `Build（动手修改）` 与 `Plan（只规划不改文件）` 之间切换模式，而普通手机输入法发不出 `Shift + Tab`！你可以切到 **`Unexpected Keyboard`** 滑出组合键，或者直接在 `~/.config/opencode/` 配置文件里把这个按键重映射到顺手的组合键（同时 OpenCode 也内置 `opencode serve` 供你在手机浏览器里直接用 Web 触屏版操作）。

### 实验 3（仅限已 Root 设备玩家）：用 `tsu` 安全审计并检测是否存在权限污染

如果你在手机上开启了 Magisk / KernelSU / APatch Root 权限，请按下面三步建立安全边界（**切勿在以下只读体检外随意用 Root 跑日常命令**）：

1. 在**普通 Termux** 中安装并验证 `tsu`（检查你的普通用户 UID 和 `$PREFIX` 正常上下文）：

```bash
pkg install -y tsu
id
ls -Zd "$PREFIX"
```

2. 借用一次 Root 权限执行**纯只读隐患排查**——扫描你的 `$PREFIX` 和 `$HOME` 里有没有过去手滑在 Root 下留下的“毒瘤文件”（属主错写成 `root` 的文件）：

```bash
tsu -c 'find /data/data/com.termux/files -user root 2>/dev/null | head -n 20'
```

* **如果一行输出都没有**：恭喜，你的 Termux 目录非常干净健康！
* **如果真的扫出了一堆 `root` 属主文件**（且你平时 `pkg` 已报 `Permission denied`）：别慌，只需要对照 `/data/data/com.termux` 目录本身正确的应用 UID/GID（例如用 `stat -c "%u:%g"` 与 `stat -Z -c "%C"` 查出真实归属）再用 Root 把 `/data/data/com.termux/files` 全部 `chown -R` 归还给 Termux 自己，切忌以后再提权去跑 `pkg` 或 `npm`。

---

## 本篇核心复盘

1. **看穿 Termux 与 `pKVM` 的本质边界**：Termux 不是完整 Ubuntu，而是**原生跑在 Android `EL1` 内核 + Bionic libc + SELinux 沙盒之上的精巧移植环境**；靠 `$PREFIX` 迁徙路径、`targetSdkVersion 28` 避开不可执行禁令、`libtermux-exec` 翻译 `#!/bin/sh`，在任何手机上都能零开销运行。而随着 **`pKVM`（ARM `EL2`）与 AVF** 普及，支持开放虚拟化的设备更开辟出了**免 Root 运行独立完整主线 Linux 内核（原生 `glibc`/Docker/Wayland）**的新路线，与轻便全能的 Termux 形成互补。
2. **Root 是手术刀，不是日常工作服**：装了 Magisk/KernelSU 后要用 **`tsu`** 而不是原版 `su`；**严禁在 Root 身份下执行 `pkg`/`npm`/`pip`**，防止将 `$PREFIX` 染成 `root` 属主导致普通态彻底瘫痪；更**严禁在 Root 会话里跑 AI Coding Agent**，守住 Android 应用沙盒这最后一道物理防线。
3. **手机原生 AI 开发的新姿势**：借助社区在原生 Bionic 生态的移植攻坚（如 `Spectra010s/opencode-termux` 奠基到官方源直装 `pkg install opencode`），手机已经能不靠 `proot` 满血运行 `OpenCode` 终端，并合理利用零留存条款下的免费 `DeepSeek` 额度配合本地 `git` 沙盒完成移动端审计与轻开发。
