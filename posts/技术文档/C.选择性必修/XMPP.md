---
title: "XMPP 协议进阶：联邦架构、加密原理与权限边界"
tags:
  - 作者：7762
  - 报纸
---





> **作者按：**
>
> 在《网络安全进阶》里，我推荐过用基于自由软件与联邦架构的 **XMPP** 作为高敏交流通道。但真正用起来之后，很多人很快就会被一连串反直觉的现象绕晕：为什么很多老玩家说“XMPP 公开群和私密内部群没有本质天堑”？为什么群权限拆成了 `Role` 和 `Affiliation` 两套词？为什么服务端配置里 `Make room moderated` 和 `Default users as participants` 要拆成两个独立开关？为什么 OMEMO 端到端加密不能像大家直觉想的那样“彼此加个好友、从服务器上拉个公钥直接加密”就完事，甚至在部分公开群里压根开不了？在主打隐私加固的安卓客户端 **Monocles Chat** 里，满屏的 DNSSEC、DANE、Channel Binding、BTBV、忽略陌生人邀请又各自管着哪一段边界？
>
> 写这篇技术长文的目的，就是把 XMPP 当成一套分布式系统与权限网络来解剖，按**联邦通信拓扑 → 权限边界模型 → 群聊双维控制 → OMEMO 与“拉取公钥”误区 → 陌生人隔离机制 → Monocles Chat 实战设置**这条主线逐层剥开。

---

## 序言：为什么 XMPP 看起来“又散又怪”

和 Telegram、Signal、微信这类“单一中心服务器（或单一服务商集群）+ 专属闭源/半闭源后端”的现代商业通讯软件不同，XMPP（Extensible Messaging and Presence Protocol，早期称 Jabber）是一套诞生于 1999 年、以 **IETF RFC 6120 / 6121** 为核心、外加数百份 **XEP（XMPP Extension Protocols，扩展协议）** 拼接而成的**开放联邦标准**。

它本质上更像**实时版的电子邮件**：

* **没有“XMPP 官方服务器”**：你的账号（**JID**，Jabber ID，形如 `alice@example.org`）注册在自己信任的某台服务器上（即你的家庭服务器 Home Server）；而你的朋友可以注册在另一台完全独立的服务器 `bob@other.net` 上。
* **多设备资源标识（Resource）**：同一个账号同时在手机和电脑登录时，会在 Bare JID（`alice@example.org`）后面拼上不同的资源后缀，构成 **Full JID**（如 `alice@example.org/phone` 与 `alice@example.org/laptop`），以此区分“到底投递到哪一台在线终端”。
* **XML 流与三类核心节（Stanza）**：客户端与服务器之间维持一条持久 XML 数据流，一切动作都浓缩为三种基本报文节——**`<message>`**（发聊天内容与文件链接）、**`<presence>`**（广播/订阅在线状态与进出群组）和 **`<iq>`**（Info/Query，类似请求-响应式的远程过程调用，用于拉取花名册、修改群配置、发布和读取公钥节点）。

这套联邦分权的代价是客户端与服务端对 XEP 及表单扩展的实现参差不齐；而它换来的核心优势，是**没有任何单一实体能靠封号、配合取证或拔电源一次性团灭整张通信网**。

---

## 一、 联邦架构与全域权限边界

理解 XMPP 里“谁能偷窥你、谁能封杀你、谁能篡改消息”，必须先把通信链路拆成四个物理控制节点来看。

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
  \draw[dashed, thick, green!55!black, rounded corners=6pt] (-6.55, 2.55) rectangle (6.55, 4.75);
  \node[font=\scriptsize\bfseries, text=green!55!black] at (0.0, 4.45) {OMEMO 端到端加密保护区间（仅限消息正文与加密文件密钥；群外或未验指纹时受制于服务器推送的公钥列表）};
  \draw[fill=gray!10, draw=gray!60, rounded corners=3pt] (-6.4, 2.8) rectangle (-4.2, 4.1);
  \node[align=center, text width=2.0cm] at (-5.3, 3.45) {\textbf{客户端 A}\\{\scriptsize Full JID / 私钥}};
  \draw[fill=blue!6, draw=blue!55, rounded corners=3pt] (-3.3, 2.8) rectangle (-0.4, 4.1);
  \node[align=center, text width=2.7cm] at (-1.85, 3.45) {\textbf{家庭服务器 A}\\{\scriptsize Roster / MAM / PEP}};
  \draw[fill=teal!6, draw=teal!55!black, rounded corners=3pt] (0.4, 2.8) rectangle (3.3, 4.1);
  \node[align=center, text width=2.7cm] at (1.85, 3.45) {\textbf{对端服务器 B}\\{\scriptsize Roster / MAM / PEP}};
  \draw[fill=gray!10, draw=gray!60, rounded corners=3pt] (4.2, 2.8) rectangle (6.4, 4.1);
  \node[align=center, text width=2.0cm] at (5.3, 3.45) {\textbf{客户端 B}\\{\scriptsize Full JID / 私钥}};
  \draw[<->, thick] (-4.2, 3.45) -- (-3.3, 3.45) node[midway, above, font=\scriptsize] {C2S};
  \draw[<->, thick] (-0.4, 3.45) -- (0.4, 3.45) node[midway, above, font=\scriptsize] {S2S};
  \draw[<->, thick] (3.3, 3.45) -- (4.2, 3.45) node[midway, above, font=\scriptsize] {C2S};
  \draw[fill=orange!7, draw=orange!60!black, rounded corners=3pt] (-3.5, 0.35) rectangle (-0.3, 1.75);
  \node[align=center, text width=3.0cm] at (-1.9, 1.05) {\textbf{PEP 节点（PubSub）}\\{\scriptsize 存放 OMEMO 设备列表与预密钥包}};
  \draw[fill=purple!6, draw=purple!55!black, rounded corners=3pt] (0.3, 0.35) rectangle (3.5, 1.75);
  \node[align=center, text width=3.0cm] at (1.9, 1.05) {\textbf{MUC 组件（群服务）}\\{\scriptsize 维护成员权限表与群消息广播}};
  \draw[<->, thick, blue!60!black] (-1.9, 2.8) -- (-1.9, 1.75);
  \draw[<->, thick, purple!60!black] (-0.9, 2.8) -- (0.8, 1.75);
  \draw[<->, thick, purple!60!black] (1.9, 2.8) -- (1.9, 1.75);
  \node[font=\scriptsize, text=red!70!black, align=center] at (0.0, -0.25) {元数据边界：C2S/S2S/MUC 服务器始终知晓“谁、在何时、跟谁/在哪个群通信、拥有几台在线设备”};
\end{tikzpicture}
```

### 1.1 五类参与实体的真实权力与可见面


| 控制实体                  | 能直接控制什么                                                                        | 在**未开 E2EE** 时可见                                                       | 在**开启 OMEMO 且核验指纹**后可见                                                           |
| :------------------------ | :------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **终端客户端**            | 生成/销毁端到端密钥、签名校验、决定发送策略与本地存盘                                 | 全部明文与密钥                                                               | 全部明文与自身私钥                                                                          |
| **己方家庭服务器（C2S）** | 认证登录、保管 Roster 通讯录、存储 MAM 消息归档、托管 PEP 公钥节点、转发/拒收进出报文 | **全部聊天明文**、文件 URL、通讯录、在线状态、IP 地址                        | 密文载荷与历史密文归档（解不开正文）；**仍完整掌握联系图谱、上下线时间、设备数量与连接 IP** |
| **对端服务器（S2S）**     | 决定是否接收来自己方域名或 JID 的报文、托管对方 Roster/MAM/PEP                        | 发往其用户的**全部聊天明文**                                                 | 仅可见密文载荷；**仍掌握“谁在何时向本站谁发消息”与自己用户的设备列表**                    |
| **MUC 群组件服务器**      | 执行入群检查、修改 `Role`/`Affiliation`、路由或拦截群消息与私聊、保留群 MAM 归档      | **群内全部发言明文**、全员真实 Bare JID（哪怕设为半匿名群！）                | 群内密文载荷；**仍完整掌握全群成员的真实 Bare JID、每次上下线与发言时间**                   |
| **网络中间人 / 审查者**   | 阻断 IP/SNI/5222 或 5269 端口、投毒 DNS                                               | 若未强制 TLS 则全明文；强制 TLS 1.3 后不可读正文，但可见服务器 IP 与连接特征 | 仅见 TLS 加密隧道、服务器 IP/端口、包长与时间序列                                           |

看清这张表，就能打破两个常见幻想：

1. **“我连上了靠谱朋友自建的 XMPP 服务器，对方用的却是野生高危服务器，我的消息安全吗？”**——只要开了并核验过 OMEMO，正文依然安全；但**你和谁聊、什么时候聊、你账号有几台设备**，对端服务器照样看得清清楚楚。
2. **“我建了一个半匿名（`whois = moderators`）公开群，是不是所有人都查不到我真实身份？”**——只是群里其他**普通群友**看不到你的 Bare JID；**托管这个 `conference.xxx` 房间的 MUC 服务器管理员**、以及**拥有管理员权限的群主/管理**，在后台和协议包里一眼就能看到你的真实 Bare JID！

---

## 二、 群聊权限深剖：`Role` 与 `Affiliation`、以及“公开群和内部群无天堑”

### 2.1 为什么 XMPP 要把群权限劈成 `Role` 和 `Affiliation` 两个正交维度？

在 QQ、微信或 Telegram 里，群权限基本是一条单线树（群主 → 管理员 → 普通群员）。但 XMPP 多人聊天扩展 **XEP-0045（Multi-User Chat，MUC）** 在设计时直接对标了 IRC 频道与线上大型会议室，刻意把一个人在群里的位置劈成了**互不一一绑定**的两个正交维度：

1. **`Affiliation`（归属 / 岗位）：长期持久的身份，绑定在 Bare JID（`alice@example.org`）上**
   它记录在房间的持久化数据库里，**不管你现在在不在群里、退没退出房间、下没下线，这个身份始终跟着你的 Bare JID 跨会话保留**（唯一例外是无归属路人 `none`）。共 5 种：

   * **`owner`（群主）**：最高持久归属。只有 `owner` 有权修改房间配置（`muc#roomconfig`）、销毁房间、任命或撤销其他 `owner` 与 `admin`；**协议规定 `owner` 绝对免疫被踢出和封禁**。
   * **`admin`（管理员）**：可管理房间名单——负责把人加入/移出 **`member`（白名单）**、把捣乱者拉黑为 **`outcast`（放逐名单）**，以及给在线成员授予或撤销 **`moderator`（主持人）** 权限。但 `admin` **无权修改房间核心配置、无权销毁房间、也无权改动 `owner`/`admin` 名单**；同样免疫被踢与封禁（必须先由 `owner` 把他降级为 `member` 或 `none`，才能踢或封）。
   * **`member`（正式成员）**：进入“仅限成员房间（`members-only`）”的入场白名单，或在开放房间中完成注册的长期成员（通常借此保留房间内专属昵称）。
   * **`none`（无归属）**：未列入上述名单的普通路人，离开房间后服务端不会持久留存其 `none` 记录。
   * **`outcast`（被放逐者 / 封禁黑名单）**：俗称 Ban。一旦某个 Bare JID 被管理员设为 `outcast`，**只要还在房间里就会被立刻强行驱逐，且在解除封禁前永远无法再次进房**。
2. **`Role`（角色）：临时会话权限，只绑定在你“本次待在房间内”的那条在线会话上**
   它绑定在房间内占领者身份（`room@conference.domain/你的昵称`）或当前 Full JID 上，**一旦退出房间（或被踢出）便立刻清零归为 `none`**，下次进房再根据当时的 `Affiliation` 和房间设置重新分配。共 4 种：

   * **`moderator`（主持人 / 版主）**：掌握当前房间现场秩序——可以 **Kick（临时踢出，把某人当前 `Role` 设为 `none`，对方改天还能再重新加入，区别于永久封号 `Ban`）**、可以授予或剥夺他人的 **发言权（Voice，在 `participant` 与 `visitor` 之间切换）**，以及按房间配置修改房间主题。**硬边界**：主持人不能撤销同等或更高 `Affiliation` 人员（如 `admin`/`owner`）的主持权或发言权。
   * **`participant`（参与者）**：在启用发言权审核的房间中拥有**向全房间广播群消息的正常发言权**。
   * **`visitor`（访客 / 旁听者）**：处于“无发言权”低位角色。**在开启了发言权审核（`Make room moderated`）的房间里，`visitor` 发的群消息会被房间拦截，只能旁听或申请发言权**（注：若房间本身未开启 `moderated`，`visitor` 标签实际上并不阻止群内发言，见下文拆解）。
   * **`none`（不在房内）**：代表尚未加入、已退出或刚刚被 Kick 踢出。

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
  \node[font=\footnotesize\bfseries, text=blue!70!black] at (-4.3, 5.0) {持久归属 Affiliation（绑定 Bare JID）};
  \node[font=\footnotesize\bfseries, text=orange!70!black] at (3.8, 5.0) {在线角色 Role（仅限本次会话）};

  \draw[fill=purple!8, draw=purple!60!black, rounded corners=3pt] (-6.5, 3.82) rectangle (-2.1, 4.60);
  \node[align=center, text width=4.2cm] at (-4.3, 4.21) {\textbf{Owner（群主）}\\{\scriptsize 改房间配置 / 销群 / 任免 Admin}};

  \draw[fill=blue!8, draw=blue!55, rounded corners=3pt] (-6.5, 2.86) rectangle (-2.1, 3.64);
  \node[align=center, text width=4.2cm] at (-4.3, 3.25) {\textbf{Admin（管理员）}\\{\scriptsize 管 Member 白名单 / 封禁 Outcast}};

  \draw[fill=teal!8, draw=teal!55!black, rounded corners=3pt] (-6.5, 1.91) rectangle (-2.1, 2.69);
  \node[align=center, text width=4.2cm] at (-4.3, 2.30) {\textbf{Member（正式成员）}\\{\scriptsize 进私密群白名单 / 保留昵称}};

  \draw[fill=gray!8, draw=gray!55, rounded corners=3pt] (-6.5, 0.95) rectangle (-2.1, 1.73);
  \node[align=center, text width=4.2cm] at (-4.3, 1.34) {\textbf{None（无归属路人）}\\{\scriptsize 无持久记录，退群即抹除}};

  \draw[fill=red!8, draw=red!65!black, rounded corners=3pt] (-6.5, 0.00) rectangle (-2.1, 0.78);
  \node[align=center, text width=4.2cm] at (-4.3, 0.39) {\textbf{Outcast（封禁黑名单）}\\{\scriptsize Ban 永久拒止进房}};

  \draw[fill=orange!10, draw=orange!65!black, rounded corners=3pt] (1.7, 3.65) rectangle (5.9, 4.60);
  \node[align=center, text width=4.0cm] at (3.8, 4.125) {\textbf{Moderator（主持人）}\\{\scriptsize Kick 踢出 / 管发言权 Voice}};

  \draw[fill=green!7, draw=green!55!black, rounded corners=3pt] (1.7, 2.43) rectangle (5.9, 3.38);
  \node[align=center, text width=4.0cm] at (3.8, 2.905) {\textbf{Participant（参与者）}\\{\scriptsize 拥有全房间广播发言权}};

  \draw[fill=yellow!10, draw=yellow!65!black, rounded corners=3pt] (1.7, 1.22) rectangle (5.9, 2.17);
  \node[align=center, text width=4.0cm] at (3.8, 1.695) {\textbf{Visitor（旁听访客）}\\{\scriptsize 仅在审核群中被禁言旁听}};

  \draw[fill=gray!12, draw=gray!60, rounded corners=3pt] (1.7, 0.00) rectangle (5.9, 0.95);
  \node[align=center, text width=4.0cm] at (3.8, 0.475) {\textbf{None（已离房 / 被 Kick）}\\{\scriptsize 非 Ban 者可随时再进房}};

  \draw[->, thick, purple!70!black] (-2.1, 4.21) -- (1.7, 4.21);
  \draw[->, thick, blue!70!black] (-2.1, 3.25) -- (1.7, 3.95);
  \draw[->, thick, teal!70!black] (-2.1, 2.30) -- (1.7, 3.05);
  \draw[->, thick, gray!70!black] (-2.1, 1.52) -- (1.7, 2.58) node[midway, below, sloped, font=\scriptsize] {默认参与=开};
  \draw[->, thick, yellow!60!black] (-2.1, 1.18) -- (1.7, 1.695) node[midway, below, sloped, font=\scriptsize] {默认参与=关};
  \draw[->, dashed, thick, red!70!black] (-2.1, 0.39) -- (1.7, 0.39) node[midway, above, font=\scriptsize] {拒绝入房（Ban）};

  \draw[->, thick, red!60!black] (5.9, 2.905) -- (6.55, 2.905) |- (5.9, 0.475);
  \node[font=\scriptsize, text=red!65!black, rotate=90] at (6.32, 1.69) {Kick 临时踢出};
  \node[font=\scriptsize, text=gray!70!black, align=center] at (0.0, -0.45) {注：只有同时开启 Make room moderated 时，Visitor 的群消息才会被拦截，管理员也才能单点降权禁言};
\end{tikzpicture}
```

### 2.2 权限控制中最容易踩的三个协议与配置坑

1. **`Make room moderated` 与 `Default users as participants` 是两个独立开关！**
   在标准 **XEP-0045** 文档的表述里，往往只笼统提了一个 `muc#roomconfig_moderatedroom`；但现实中绝大多数 XMPP 服务端（特别是 **ejabberd**，也是 `conversations.im`、`monocles.eu`、`xmpp.jp` 等大站的后台）会把房间配置拆成**两个彼此正交的独立布尔项**直接暴露在 Monocles Chat / Conversations / Gajim 的“房间配置”表单里：

   * **`Make room moderated`（`moderated` / 使房间受审核）**：决定**房间是否实际执行 Voice（发言权）检查与禁言控制**。开启它之后，只有 `participant` 和 `moderator` 能发群消息，**管理员可以把某个闹事的在线用户从 `participant` 降级为 `visitor`（实现“只禁言不踢群”）**；若关闭它，房间根本不拦截 `visitor` 发言，任何单个禁言操作也无从谈起。
   * **`Default users as participants`（`members_by_default` / 默认用户为参与者）**：独立控制**无归属路人（`affiliation = none`）进房的一瞬间，初始分配 `participant` 还是 `visitor`**。

   这两个开关组合出四种完全不同的真实房间形态，很多群主就是因为没分清而踩坑：


   | `Make room moderated` | `Default users as participants` | 实际效果与适用场景                                                                                                                                                                        |
   | :-------------------- | :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | **关（`false`）**     | **开（`true`）**                | **完全自由群**：路人进来即发言，但管理员**无法单点禁言任何人**，遇到捣乱只能直接 `Kick` 或 `Ban`。                                                                                        |
   | **开（`true`）**      | **开（`true`）**                | **“先给发言权 + 保留单点禁言能力”的常规管理群**：日常进人直接能聊不用审批；但一旦有人刷屏杠精，管理可直接撤其发言权降为 `visitor` 禁言旁听（**ejabberd 等服务常用推荐组合**）。         |
   | **开（`true`）**      | **关（`false`）**               | **严格审核 / 发言白名单大厅**：路人进来一律先当 **`visitor` 禁言旁听**，只有本身是 `member`/`admin`/`owner`、或举手申请发言权并获批的才能发群消息（适合广播频道、答疑直播或防爆破大群）。 |
   | **关（`false`）**     | **关（`false`）**               | **常见新手失效配置**：人进来虽然被挂了个 `visitor` 角色名头，但因为 `moderated` 没开，**房间照样放行 `visitor` 全部发言**——群主以为开了“新人禁言”，实际毫无拦截！                     |
2. **降级 `Affiliation` 不会自动撤销当前在线的 `Role`**：
   XEP-0045 规范明确指出，当 `owner` 或 `admin` 进房时，服务会稳定自动赋给他 `moderator` 角色；但反过来，当你撤销一个在线管理员的 `admin` 归属（把他降成 `member` 或 `none`）时，**协议并没有硬性规定必须同时取消他本场在线的 `moderator` 角色**（因为协议本身允许让毫无持久归属的 `none` 用户充当临时会议主持）。因此客户端在彻底革除某人管理权时，必须显式连发两步请求：既改 `affiliation`，又把在线 `role` 降成 `participant`/`visitor` 或直接 Kick 出去。
3. **`Kick`（改 `Role`）和 `Ban`（改 `Affiliation`）的本质区别**：
   普通 `Kick` 只把当前 `Role` 置为 `none`，并没有把对方 Bare JID 写进持久的 `outcast` 黑名单；更糟的是，如果在一个半匿名公开群里客户端操作不当，单纯按昵称 `Kick` 对方换个昵称照样一秒钟重连回来。

### 2.3 “公开群和内部群无天堑”：同一套 MUC 模型下的配置幻觉

在 Telegram 里，“公开频道（Channel）”和“内部私密群（Group）”是两套界面、权限与功能截然不同的产品形态；但在 XMPP（XEP-0045）的世界里，**公开群（Public Channel）和私密内部群（Private Group Chat）在协议底层根本没有结构性的“天堑”**——它们跑在同一个 `conference.domain` 组件上，用着同一套 MUC 协议，唯一的差异全在于创建者提交给房间的 **`muc#roomconfig` 配置表单里的几个参数开关**：


| 核心配置字段（XEP-0045 / ejabberd 常见项）                              | 私密内部群（Private Group）推荐标准          | 公开频道 / 大群（Public Channel）推荐标准             | 若配置错位会造成什么安全事故                                                                                                            |
| :---------------------------------------------------------------------- | :------------------------------------------- | :---------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **`membersonly`**（仅限成员入群）                                       | **`1`（是，`muc_membersonly`）**             | **`0`（否，`muc_open`）**                             | 把内部群只设为隐藏（`publicroom=0`）却忘开 `membersonly=1`，等于**门没上锁只把门牌摘了**，任何人猜出群 JID 都能直接潜入看历史！         |
| **`whois`**（谁能看见成员真实 Bare JID）                                | **`anyone`（全员可见，`muc_nonanonymous`）** | **`moderators`（仅管理员可见，`muc_semianonymous`）** | 公开群误设为 `anyone` 会瞬间暴露全体群友真实账号引发人肉骚扰；**内部群误设为 `moderators` 则会直接导致 OMEMO 端到端加密彻底无法启用**！ |
| **`publicroom`**（允许在服务器目录公开搜到）                            | **`0`（否，`muc_hidden`）**                  | **`1`（是，`muc_public`）**                           | 内部群误开此项会被全网任何 XMPP 服务发现爬虫直接收录展示                                                                                |
| **`Make participants list public`**（对外暴露在线占座列表）             | **`0`（关）**                                | 按需                                                  | 未入群的外部用户都能直接查询在线人数与昵称列表                                                                                          |
| **`Roles for which Presence is Broadcasted`**（广播哪些角色的在场状态） | 全选或按需                                   | 建议仅勾 **`Moderator`/`Participant`**                | 千人大群若广播所有 `Visitor` 上下线，会制造巨大流量风暴并暴露旁听进出时间                                                               |
| **`allowpm` / `allow_private_messages_from_visitors`**                  | **`none`（建议关闭，有真 JID 直接单聊）**    | 按需限制（如禁止 `Visitor` 发私聊）                   | 公开群放开随意私聊且连 `Visitor` 都能发 PM 时，被禁言的骚扰者会直接转战房间私聊轰炸群友                                                 |

**“无天堑”带来的两大实战隐患必须格外警惕：**

1. **防不胜防的“群属性热切换”风险**：因为两类群底层全在同一套 `muc#roomconfig` 里，只要群主（`owner`）愿意，一个原本看似安全的“私密内部群”，理论上在后台随时可以被 `owner` 发一个 `IQ` 配置包切换成 `membersonly=0`（放开入群）或把公开半匿名群突然改成 `whois=anyone`（瞬间让之前潜伏在里面的全部匿名围观者互相脱掉马甲、暴露真实 Bare JID）！虽然 Conversations / Monocles Chat 等现代客户端在 UI 上把“Private Group Chat”和“Public Channel”当成两种创建向导并将关键选项标为不可变预设，但只要对方用支持完整配置表单的桌面客户端（如 Gajim / 命令行）或服务端脚本修改配置，服务端就会直接变更状态（规范规定切换非匿名时服务端应向房间广播状态码提示如 `100` / `172`，但普通用户极少盯着状态提示）。
2. **最反直觉的隐私悖论**：新手总觉得“私密内部群更私密，所以更应该匿名隐藏 JID；公开大群随便聊聊无所谓才看得到 JID”。**在 XMPP 里这恰好完全颠倒**——公开频道才必须半匿名以防陌生人溯源你的账号；而你想要最高机密性的内部群，反而必须公开成员真实 JID（`whois = anyone`）并严格锁死白名单（`membersonly = 1`），否则客户端连群友的加密公钥都无处去拉。

---

## 三、 OMEMO 原理，以及“为什么不能只加密、拉取公钥、互相加即可？”

这是理解 XMPP 加密设计最核心的一问。很多有基础的读者会直观地想：

> “不就是加密吗？每个人生成一对公私钥挂在服务器上，聊天前先互相加个好友，从对方服务器上拉取公钥，拿公钥把消息加密发过去不就行了吗？为什么 OMEMO 要搞这么复杂的三层结构、PEP 节点、设备列表、双棘轮，而且在很多群里还不能‘大家互相加一加、拉个公钥就加密’？”

我们可以把这个问题拆成**密码学底线**与 **XMPP 网络拓扑硬约束**两个层面来回答。

### 3.1 密码学层面：为什么不能“拿对方长期公钥直接加密就完事”？

如果像早年基础 PGP 那样“每人一把长期公钥，每次发消息直接拿这把公钥加密”：

1. **没有前向保密（Forward Secrecy），一朝失守全盘皆输**：假设你和朋友用静态公钥聊了三年，中间消息密文全被家庭服务器的 MAM 归档（或监控设备）录了下来。只要三年后某一天你的手机被查扣破解，或者这把长期私钥意外泄露，**过去三年积累的所有历史密文会被一锅端全部解密**。
2. **无法支撑“一账号多设备”并保证安全性**：如今一个用户通常同时在手机、电脑、平板上登录同一个 JID。如果把同一套长期私钥到处拷给多台设备，不仅任意一台老旧设备丢失都会牵连所有终端，而且多设备并发修改同一个加密状态会直接导致会话损坏。

因此 **OMEMO（XEP-0384，全称 OMEMO Multi-End Message and Object Encryption）** 把 Signal 协议的 **X3DH + Double Ratchet（双棘轮算法）** 搬到了 XMPP 之上，**把加密与信任的最小原子单位从“人（JID）”精确切割到了“每台具体设备（Device ID）”**：

* **每台设备独立拥有一整套密钥材料**，并将两类公开信息发布在自己家庭服务器的 **PEP（Personal Eventing Protocol，XEP-0163）** 节点上：第一类是 **`devicelist` 节点**（列出我当前名下活跃的所有设备 ID，如手机 `10248`、电脑 `59311`）；第二类是 **`bundles:<DeviceID>` 节点**（每台设备各自一个预密钥包，包含长期身份公钥 `IK`、带身份签名的中期签名预密钥 `SPK`、以及约 100 个一次性预密钥 `OPK`）。
* **建链与双棘轮（X3DH + Double Ratchet）**：当 Alice 的手机首次给 Bob 的电脑发消息时，就算 Bob 电脑当时关机离线，Alice 也可以先从 Bob 服务器的 PEP 拉取该电脑的预密钥包，用 X3DH 算出初始共享根密钥（并消耗掉一个一次性 `OPK` 防重放，保证哪怕是离线首条消息也具备前向保密性；注：由于首包完成完整交换前存在轻微延迟窗口，XEP-0384 严谨地称之为弱前向保密，待 Bob 回包完成一次 DH 步进后即进入完整双棘轮保护）。此后每发消息对称链密钥向前单向棘轮演进并立刻销毁旧密钥；每次双方一来一回交替回复，又会推动 DH 棘轮刷新根密钥——从而同时实现**前向保密**（丢了今天的密钥解不开昨天的消息）与**未来保密 / 入侵恢复**（哪怕状态短暂泄密，后续正常来回沟通几轮后又能恢复安全）。
* **混合加密与多端同步**：发送一条消息时，客户端在本地先生成一把**一次性随机 AES-GCM 对称消息密钥**把正文加密（如果是图片/文件，在传统 OMEMO 下通过 `XEP-0454` 先用随机密钥加密文件后上传 HTTP File Upload，把 `aesgcm://` URL 与密钥放进加密正文；而在较新的 `PQ OMEMO2` 等完整信封标准中则可直接把密文文件描述放进 `XEP-0420` SCE 信封内，避免单纯靠外层正文泄露文件钥匙），接着利用已经与“Bob 的全部在线/离线设备”以及“Alice 自己的其他设备”分别建立好的多条双棘轮会话，**把这把极短的对称密钥分别逐一加密打包**，一并发给服务器转发。

（注：协议生态目前仍处于代际过渡中——移动端与全网存量最普及的依然是早期命名空间 **`eu.siacs.conversations.axolotl`** 即 OMEMO 0.3；而最新标准化的 **OMEMO 2 / `urn:xmpp:omemo:2`** 结合了 XEP-0420 内容加密封装与 `AES256/CBC`，两者并不直接互通，需客户端各自兼容或显式切换。）

```latex tikz
\begin{tikzpicture}[font=\footnotesize, >=latex]
  \draw[fill=gray!8, draw=gray!60, rounded corners=4pt] (-6.6, 0.2) rectangle (-2.6, 3.6);
  \node[font=\footnotesize\bfseries] at (-4.6, 3.3) {发送端（Alice 手机 A1）};
  \node[align=left, text width=3.6cm] at (-4.6, 2.35) {1. 生成随机 AES 密钥 $K$\\2. 用 $K$ 加密正文仅 1 份};
  \draw[fill=white, draw=blue!45, rounded corners=2pt] (-6.3, 0.5) rectangle (-2.9, 1.65);
  \node[align=center, text width=3.2cm] at (-4.6, 1.075) {\scriptsize 3. 用各自双棘轮会话分别加密 $K$\\{\scriptsize 打包给 B1 / B2 / A2（及群成员）}};

  \draw[fill=blue!5, draw=blue!55, rounded corners=3pt] (-1.5, 2.4) rectangle (2.1, 3.8);
  \node[align=center, text width=3.4cm] at (0.3, 3.1) {\textbf{对端服务器 PEP 节点}\\{\scriptsize devicelist 与 bundles}\\{\scriptsize （access\_model：open / presence）}};

  \draw[fill=teal!5, draw=teal!55!black, rounded corners=3pt] (-1.5, 0.2) rectangle (2.1, 1.5);
  \node[align=center, text width=3.4cm] at (0.3, 0.85) {\textbf{S2S / MUC 转发}\\{\scriptsize 透传多把密文钥匙 + 1 份密文}};

  \draw[fill=gray!8, draw=gray!60, rounded corners=4pt] (3.0, 0.2) rectangle (6.6, 3.6);
  \node[font=\footnotesize\bfseries] at (4.8, 3.3) {接收端（Bob 与自同步）};
  \draw[fill=white, draw=teal!50, rounded corners=2pt] (3.3, 2.15) rectangle (6.3, 2.85);
  \node[align=center, text width=2.8cm] at (4.8, 2.5) {\scriptsize Bob 设备 B1 / B2 解密 $K$};
  \draw[fill=white, draw=teal!50, rounded corners=2pt] (3.3, 1.25) rectangle (6.3, 1.95);
  \node[align=center, text width=2.8cm] at (4.8, 1.6) {\scriptsize Alice 其他设备 A2 同步};
  \draw[fill=red!8, draw=red!70!black, dashed, rounded corners=2pt] (3.3, 0.35) rectangle (6.3, 1.05);
  \node[align=center, text width=2.8cm, text=red!70!black] at (4.8, 0.7) {\scriptsize 恶意幽灵设备 X（若未验指纹）};

  \draw[->, thick, blue!65!black] (-2.6, 2.95) -- (-1.5, 2.95) node[midway, above, font=\scriptsize] {拉取公钥包};
  \draw[->, thick] (-2.6, 0.85) -- (-1.5, 0.85);
  \draw[->, thick] (2.1, 0.85) -- (3.0, 0.85);
  \draw[->, dashed, thick, red!70!black] (0.3, 2.4) -- (0.3, 1.8) -- (3.0, 0.7) node[midway, below, font=\scriptsize, text=red!70!black] {服务器偷塞伪造设备ID};
\end{tikzpicture}
```

### 3.2 拓扑与权限层面：为什么不能“进群互相加、拉取即可”？

把“互加好友、从服务器拉取公钥、加密发送”这几个动作放进 XMPP 真实的网络拓扑里，会立刻撞上四堵硬墙：

1. **第一堵墙：半匿名群聊里你连对方是谁都不知道，拿什么去“互加和拉取”？**
   前面刚讲过，公开或半匿名群（`whois = moderators`）里，群组件对普通群友隐藏了成员的真实 Bare JID，你在群里看到的只有 `room@conference.domain/老张`。你根本不知道“老张”的账户是在 `matrix-xmpp.de` 还是在 `conversations.im`，你的客户端连向哪台服务器发 `IQ` 去拉取 `devicelist` 和 `bundles` 都无从谈起！如果强迫全群为了发加密消息“先各自私下报出真实 Bare JID 互加好友”，那半匿名群防人肉的屏障直接就废了。因此 XEP-0384 硬性规定：**MUC 群里要跑 OMEMO，房间必须配置为 `non-anonymous`（`whois = anyone`）且应当为 `members-only`**。
2. **第二堵墙：PEP 节点的默认访问权限（`presence`）与全员互加的社交爆炸**
   XMPP 的 PEP（XEP-0163）原本是给“个人状态订阅”设计的，因此服务端很多旧节点的**默认访问模型是 `access_model = presence`**——意思是只有跟你建立好友订阅关系（互加好友）的联系人，才能订阅和拉取你的 PEP 节点。
   * 如果维持默认的 `presence` 模型：一个 50 人的内部私密群里，就算房间设为非匿名暴露了所有人的 Bare JID，只要你没和其余 49 个人全部逐一互加为 Roster 好友，你去拉他们的设备列表就会直接吃到服务器返回的 `403` 拒绝访问，OMEMO 照样直接灰掉罢工！而且把 50 个群友全加进自己主通讯录互相广播上下线状态，也是灾难性的隐私暴露。
   * 于是现代 XEP-0384 只能反过来要求：**发布 OMEMO 设备列表和公钥包的 PEP 节点应当显式配置为 `access_model = open`**（对全网开放读取）！
   * **然而 `open` 又撕开了新的暴露面**：只要设成 `open`，全网任何陌生人（根本无需加你好友）都可以随时查询你的 Bare JID **目前一共登录了几台设备、设备 ID 列表如何变动**，甚至恶意反复向你的服务器请求预密钥包，强行耗尽你提前上传的 100 个一次性 `OPK`（迫使后续新建会话回退到重复使用同一个中期 `SPK`，削弱首包前向保密）。更现实的是，许多服务端或企业策略直接禁用外部 `open` PEP 查询，造成“不互加拉不动、互加又暴露全盘状态”的僵局。
3. **第三堵墙：扩展性与退群失效（$O(\sum M_i)$ 与成员变动）**
   不同于 Signal 群组在较新版本采用 Sender Keys 或 Matrix 采用 Megolm 群共享棘轮，OMEMO 对群聊采取的是**端到端逐一设备点对点复制加密**（$N$ 个人、每人平均 $M$ 台设备，你发一句话就得在 XML 头部里包 $N \times M - 1$ 个密文钥匙块）。人数上百之后包体急剧膨胀、掉线设备长期残留僵尸会话；而且**由于群成员变动信息由 MUC 服务器维护，一旦服务器恶意不把某个已被踢出的人从 `members` 列表里刷掉，或者延迟通知，发送端仍会傻傻地把新消息的密钥继续包一份给他**。
4. **第四堵墙：“从服务器拉取的公钥”根本不能自证清白（服务器注入幽灵设备风险）**
   最致命的一点：**替你保管 `devicelist` 和 `bundles` 的，恰恰就是中间最应该防备的“己方家庭服务器”和“对方家庭服务器”！** 如果真信了“能拉取到公钥就能直接加密”，只要对端服务器被入侵、或者管理员配合审查偷偷往 `bob@evil.org` 的 `devicelist` 列表里**多塞进一个管理员自己控制的幽灵设备 ID `99999` 及其公钥**，Alice 的客户端“自动拉取并加密”时，就会顺手用 AES 密钥多加密一份发给 `99999`——Alice 和 Bob 全程毫无察觉，聊天却已向服务器全透明。
   这正是为什么**光靠“拉取”远远不够，必须依赖面对面扫码比对指纹**，以及客户端在默认情况下不得不做出的安全妥协——**BTBV（Blind Trust Before Verification，首次验证前盲目信任）**：在你还没有核验过对方任何一台设备指纹之前，先暂时默认信任服务器拉来的设备（保证能开箱聊起来）；但**一旦你扫码认证过对方的哪怕一台设备，此后对方账号只要再冒出任何一台未核验的新设备，客户端就立刻拒绝向该新设备加密并弹窗警告**。

### 3.3 文件上传的相对独立性：`XEP-0363` 与 `aesgcm://`

在 XMPP 里，**发文件和 XMPP XML 消息流是两条完全分离的独立通道**：

1. **为什么走独立 HTTP（`XEP-0363`）**：XMPP 长连接专为短小报文节设计，塞进大文件会阻塞通道与归档。因此主流用 **`XEP-0363: HTTP File Upload`**：客户端先发 `<iq>` 向上传组件申请槽位拿到 `PUT` 与 `GET` 链接；接着**另起纯 HTTPS 连接**把文件传上 Web/对象存储；最后只在 XMPP `<message>` 里发一条下载链接。
2. **`aesgcm://` 与 `#fragment` 隐身术（`XEP-0454`）**：HTTP 上传点默认持链接就能 `GET`，未加密等于全裸。为此 **XEP-0454** 要求上传前本地生成 **12 字节 IV（24 位十六进制）+ 32 字节密钥（64 位十六进制）**，以 **AES-256-GCM**（附 16 字节认证标签）加密文件后再上传,,；再把 **`aesgcm://.../file#<88位IV+Key>`** 放进 **OMEMO 加密正文**发出（不可露在明文 OOB 标签）,。按 HTTP 规范，`#` 后片段永不发给服务器，下载端取回密文后再于本地内存解密。
3. **独立通道带来的两大隐私暗坑**：其一，**跨服务器直连暴露接收者 IP**——平时文字走 `C2S -> S2S -> C2S`，发件方服务器看不到收件人 IP；但文件寄存在**发送方的 HTTP 上传服务器**上，一旦跨服接收者去下载文件，手机会**直接向对方 HTTP 服务器发起 HTTPS `GET` 请求**，瞬间把己方公网 IP、客户端特征和下载时间裸露给对方服务器！（这也是 Monocles Chat 默认禁用自动下载与外链预览、高敏场景需全量走 Tor 的核心原因。）其二，**删除不同步**——聊天侧撤回或删消息（`XEP-0424`）不会清除上传服务器上的密文文件，文件留多久只看上传服务器自己的过期策略。

---

## 四、 “陌生人（Stranger）”概念在 XMPP 里的四层解剖

很多初用 XMPP 的人都会困惑：为什么我明明没加某人为好友，他却能直接给我发私信或拉我进群？而换了一台服务器之后，陌生人消息又忽然全部被拒收了？

因为不像中心化软件把“好友 vs 陌生人”做成一个单一全局开关，XMPP 里的“陌生人”横跨四个彼此独立的层级：

1. **RFC 6121 花名册与状态订阅层（谁是通讯录联系人）**
   XMPP 通讯录（Roster）用四个订阅状态描述你和某人的关系：

   * **`none`**：双方没有任何订阅关系（纯粹陌生人）；
   * **`to`**：你订阅了对方在线状态（看得到他在线，他看不到你）；
   * **`from`**：对方订阅了你，但你没反订阅他；
   * **`both`**：典型“双向好友”，互看在线状态并默认可访问彼此的 `presence` 模型 PEP 节点。

   **关键事实**：XMPP 核心协议**默认允许任何不在 Roster 里（`none` 状态）的陌生 JID 直接给你投递 `<message>` 节**，就像任何陌生邮箱都能给你的电子邮箱发邮件一样——这也导致裸奔公网的 XMPP 账号经常收到来自境外广告域名自动群发的垃圾消息（SPIM）和恶意群邀请。
2. **服务器边缘防御层（`mod_block_strangers` 与实时黑名单 RTBL）**
   为了治理 SPIM，主流 XMPP 服务端（ejabberd 与 Prosody）均提供了专门针对陌生人的过滤模块：

   * **`mod_block_strangers`**：直接在服务器 S2S/本地路由层拦截——只要发件人 Bare JID 不在收件人 Roster 中，直接静默丢弃或拒绝报错（如客户端常看到的 `messages from strangers are rejected (policy violation)`）。**这里存在一个极其经典的协议级连带误伤**：XEP-0045 的“中介群邀请（Mediated Invite）”是由**房间 JID（`room@conference.domain`）**发给你而不是由好友本人的 JID 发给你的！若服务器暴力开启阻断陌生人，常常连你双向好友拉你进私有群的邀请都会一并拦死。
   * **RTBL 联合黑名单（如 `mod_muc_rtbl` / `xmppbl.org`）**：各服务器订阅社区维护的垃圾发送者与恶意域名黑名单，陌生账户或整个垃圾域名直接被 S2S 网关拒之门外。
3. **MUC 群内“匿名陌生人”层（占用者地址私聊 PM 与 `XEP-0421`）**
   即使服务端允许你和联系人自由通信，在半匿名公开群里，一个你根本不知道真实 JID 的陌生人依然可以通过房间网关向你的占领者地址（`room@conf/你的昵称`）发送 **MUC 私聊（PM）**。这带来两重危险：第一是绕过你个人 JID 防火墙的群内骚扰；第二是历史上部分客户端实现粗糙，用户在半匿名群点击对方发来的 PM 回复或发起语音呼叫时，若未保持通过房间路由或未弹窗警示，可能不慎用真实 Bare JID 直接发包给对方，瞬间自我揭开匿名面具。（近年现代客户端与服务端逐步引入了 **`XEP-0421` 匿名占领者标识符 Occupant IDs**，在不暴露背后 Bare JID 的前提下为群内匿名成员提供稳定的局部伪 ID，从而在不泄密的情况下实现客户端侧拉黑和防冒充。）
4. **客户端层（拒收陌生邀请、消息请求隔离与防外链探针）**
   最后一道关卡由客户端守住：如果服务器允许陌生人消息穿透进来，客户端决定是否弹出醒目警告条、是否直接丢弃陌生群邀请、是否调用 **`XEP-0191`（Blocking Command）** 让自己的服务器在服务端彻底拉黑某个 JID 或整座垃圾域名，以及**绝不自动为陌生人发来的消息加载链接预览、地图瓦片或自动下载多媒体附件**——因为只要你的手机去请求对方发来的某个图片 URL，对方搭建的恶意 Web 服务器立刻就能在访问日志里抓到你的真实公网 IP 与设备指纹！

---

## 五、 Monocles Chat 各项安全与隐私设置全解析

在 Android 端，除了上游基准客户端 **Conversations** 之外，目前自由软件与隐私圈最受推崇、功能最完备的分支就是 **Monocles Chat**（Codeberg 开源仓库 `monocles/monocles_chat`，AGPL-3.0 协议，整合了 Conversations 主干与 blabber.im、Cheogram 的大量改进）。

**Monocles Chat 最大的结构性特点之一是完全移除了 Google FCM 推送（Firebase Cloud Messaging）**：你的消息状态和上线通知绝对不会经过 Google 推送服务器转手，但也因此必须自行处理好 Android 后台保活。下面按安全维度拆解它（截至 2.3.x 版）最关键的设置项与实战调优建议：


| 设置分类              | 具体功能 / 选项名称                                       | 底层机制与真实作用                                                                                                                                                                             | 实操建议                                                                                                                                                                                                         |
| :-------------------- | :-------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **网络与解析验证**    | **DNSSEC 与 DANE 强制校验**                               | 启动查询域名 SRV 记录时校验 DNSSEC 签名，并用 DANE（TLSA 记录）校验证书指纹，不单纯轻信全网几百家商业根 CA                                                                                     | 若你连接的服务器本身正确配置了 DNSSEC 与 TLSA（如官方/主流合规服务器），建议开启甚至强制校验；连自建未配 DNSSEC 的节点时注意别把自己锁死                                                                         |
| **网络与解析验证**    | **DNS over TLS（DoT）**                                   | 防止本地局域网或运营商通过明文 UDP 53 劫持、窥探你的 XMPP 域名 SRV 解析                                                                                                                        | 在未走全局透明代理 VPN 的网络环境下建议开启，避免被本地 DNS 投毒或泄露查询目标                                                                                                                                   |
| **网络与解析验证**    | **通过 Tor（Orbot）/ I2P 连接与预览**                     | 强制将全部 XMPP C2S、链接/地图预览、DANE 查询及附件下载流量转发至本地 Orbot SOCKS / I2P 端口，或直连服务器提供的 `.onion` 地址                                                                 | 高敏隐匿场景**强烈建议开启**，可彻底对自己的家庭服务器与外链目标隐藏真实公网出口 IP                                                                                                                              |
| **传输与登录加固**    | **强制 TLS 1.3 与仅后量子 TLS 选项**                      | 默认强制 C2S 连接必须走现代 TLS 1.3（剔除老旧弱加密套件）；新版（2.3.2）进一步提供了实验性“仅用后量子（Post-Quantum）TLS”选项                                                                | 常规保持默认 TLS 1.3 即可；除非确定自己服务器支持最新后量子混合密钥交换，否则勿盲目锁死仅 PQ TLS                                                                                                                 |
| **传输与登录加固**    | **SASL Channel Binding & SCRAM 防降级**                   | 实现 `XEP-0440` 通道绑定与 `XEP-0474` SCRAM 降级防御，确保哪怕遭遇强制 TLS 代理中间人（如公司监控网关重签了根证书），攻击者也无法把 TLS 里的登录凭据重放到真实上游服务器                       | 保持开启，属于底层硬核防中间人降级机制                                                                                                                                                                           |
| **加密策略**          | **OMEMO / OpenPGP / OTR / PQ OMEMO2**                     | 支持常规 OMEMO（默认兼容）、OpenPGP（依赖 OpenKeychain）、可选 OTR（默认关闭）；近期版本新增试验性后量子加密 **PQ OMEMO2**（`urn:monocles:omemo-pq:1`，基于 PQXDH/SPQR 与 ML-DSA-87）          | 日常跨平台（与 Dino / Gajim / Monal / Conversations）互通请用标准 **OMEMO**；注意 **PQ OMEMO2 目前属于 Monocles 自研非标准草案，尚未成为 XSF 标准且无法与普通 OMEMO 2 互通**，仅作实验或双端均用 Monocles 时测试 |
| **加密信任策略**      | **验证前盲信（BTBV，位于专家设置）**                      | 开启时自动信任新出现的未知设备，直到你首次手动扫码核验该联系人的某台设备；关闭后则对一切未手动验证过指纹的新设备直接拒发消息或弹窗拦截                                                         | 对普通朋友可保留默认值避免新换手机发不出消息；**面对高威胁对手或极高敏群聊，建议进入 Expert Settings 关闭 BTBV 并当面扫码核验所有设备指纹**                                                                      |
| **陌生人与防泄密**    | **忽略陌生人邀请（Ignore invites from strangers）**       | 自动拒收/忽略不在你 Roster 通讯录中的陌生账号发来的 MUC 群组邀请，拦截常见的广告拉群轰炸                                                                                                       | **建议开启**（需要别人拉进群时先加联系人或在已知渠道沟通）                                                                                                                                                       |
| **陌生人与防泄密**    | **关闭外发链接预览与附件自动下载**                        | Monocles 默认关闭外发链接预览、位置地图自动向外部服务器请求瓦片，以及自动下载未知大附件；位置预览支持在本地用 OpenStreetMap 或自选瓦片绘制                                                     | **强烈建议保持禁止自动请求**：自动拉取网页和附件链接会立刻向发件人服务器暴露你的真实公网 IP                                                                                                                      |
| **陌生人与防泄密**    | **允许消息事后修正（专家设置）**                          | 控制是否信任并允许联系人利用 `XEP-0308` 在发完消息后悄悄编辑替换历史文本（同时支持 `XEP-0424/0425` 撤回与审核删帖、`XEP-0466` 定时自毁消息）                                                   | 若涉及保留完整证据或严谨工作沟通，可在 Expert Settings 里审慎关闭事后修改                                                                                                                                        |
| **本地物理取证防御**  | **本地数据库加密 + 隐藏加密媒体存储 + App PIN 锁**        | 可为应用开启独立 PIN 锁与本地数据库加密启动密码；支持将收到的媒体文件、头像与贴纸全部加密存放在私有隐藏区（不暴露给系统共享相册）；支持每日加密本地备份（含文件与 Conversations/Quicksy 导入） | 高敏手机**务必开启本地数据库加密/PIN 锁与隐藏加密媒体存储**；同时确认手机通讯录绝不被上传到服务器（Monocles 仅在本地匹配显示昵称）                                                                               |
| **无 FCM 保活与细节** | **前台服务运行（Run service in foreground）与电池白名单** | 因为无 FCM，Android 休眠（Doze）杀后台后会收不到实时消息；需在系统设置关闭该应用电池优化，并在 Expert Settings 开启“前台常驻服务”（状态栏保留常驻小图标）                                    | 必须配合开启，否则锁屏十分钟后会断连漏消息；另外可在联系人界面单独定制通知或关闭单个联系人通话按键以防误触                                                                                                       |

---

## 六、 综合权限与实战避坑清单

把前面所有架构、协议与客户端细节收拢到日常使用中，面对任意一次 XMPP 通讯或建群，只需要严格核对以下五条权限清单：

1. **绝不拿无端到端加密（明文）的房间或私聊谈敏感内容**：无 OMEMO 时，己方服务器、对方服务器、群组件管理员三方全透明；即便是开了 OMEMO 的常规群聊，若从未核验过所有群成员指纹且开启了 BTBV，依然存在服务器偷塞幽灵设备密钥的理论缝隙。
2. **建内部私密群前先看死六个核心选项**：`membersonly = 1`（白名单，不是仅仅隐藏不公开！）、`whois = anyone`（非匿名，为 OMEMO 提供 Bare JID 基础）、`publicroom = 0`（禁止目录收录）、`Make participants list public = 0`、`allowpm = none`（防通道外私聊绕过），并按需配合 `Make room moderated = 1` 以保留管理随时单点把闹事者降为 `visitor` 禁言的能力。建群后**核查群主权限是否掌握在可信人手中**，警惕任何群主擅自改配置把私密群改成开放或非匿名状态切换。
3. **跨端登录定期清理僵尸设备**：每次重装系统、卸载重装客户端或淘汰旧手机后，记得在任意还留存的终端的账号安全设置里，将已弃用的旧 OMEMO Device ID 从 PEP `devicelist` 中剔除——否则朋友每次发消息都在给一台早已报废的设备继续加密分发钥匙，不仅拖慢发送，还会因为这台僵尸设备永远不上线推进 DH 棘轮而破坏会话健康度。
4. **管理陌生人把“服务端过滤”和“客户端拒收”叠在一起**：服务端条件允许时开启合理频控与黑名单过滤（留意中介群邀请别被一刀切死）；客户端侧在 Monocles Chat 中开启“忽略陌生人邀请”、禁用自动下载与网页预览，遇到骚扰者善用 `XEP-0191` 直接整域或单 JID 拉黑，并在需要隐藏 IP 时强制全局挂载 Tor（Orbot）。
5. **认清元数据底线**：OMEMO 保护的是“你们说了什么”，而不是“你们彼此认识并在几点几分说过话”；且 `XEP-0363` 附件下载会直接跨过 S2S 连向发送方 HTTP 上传服务器暴露接收者 IP。在极高对抗场景下，哪怕开了端到端加密和强制 TLS 1.3，**必须配合匿名注册账号 + 全程 Tor 路由（含媒体下载与链接预览） + 关闭自动下载 + 彻底的设备/身份隔离**，才称得上完整闭环。

---

### 参考资料

* IETF RFC 6120 (*XMPP: Core*) 与 RFC 6121 (*XMPP: Instant Messaging and Presence*)。
* XMPP Standards Foundation (XSF)，*XEP-0045: Multi-User Chat*（Role 与 Affiliation 权限矩阵、状态机及房间配置表单规范）。
* ProcessOne ejabberd 文档与 `mod_muc_room` 源码 —— `moderated`（`Make room moderated`）与 `members_by_default`（`Default users as participants`）正交开关机制、`allow_private_messages_from_visitors` 及 `mod_block_strangers` 参考。
* XMPP Standards Foundation (XSF)，*XEP-0384: OMEMO Encryption*（双棘轮适配、PEP `access_model = open` 建议及非匿名群聊硬性约束）与 *XEP-0163: Personal Eventing Protocol*。
* Modern XMPP，*Multi-user Chats*（https://docs.modernxmpp.org/client/groupchat/）—— 现代私有群组与公开频道的配置对照及 PM 安全规范。
* Monocles Project，*monocles chat* 官方代码库、2.3.x 更新日志与 XMPP 合规页面（`codeberg.org/monocles/monocles_chat`、`xmpp.org/software/monocles-chat/`、`codeberg.org/monocles/pq-omemo-2`）—— TLS 1.3 / 仅 PQ TLS、DNSSEC/DANE/DoT、`XEP-0440`/`0474`、`XEP-0421`、无 FCM 架构、PQ OMEMO2 实验协议及隐私开关说明。
* Daniel Gultsch，*Blind Trust Before Verification* 与 Conversations 官方文档 —— BTBV 密钥信任折衷模型与客户端实现。
* XMPP Standards Foundation (XSF)，*XEP-0363: HTTP File Upload* 与 *XEP-0454: OMEMO Media sharing*（独立 HTTP 上传边界、`aesgcm://` URI `#fragment` 密钥编码规范）,。
* Prosody IM 文档 —— `mod_block_strangers`、`mod_muc_rtbl` 与反 SPIM 策略参考。
