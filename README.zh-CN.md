<p align="center">
  <img src="docs/media/v1.1.9/icon-underwater.png" width="88" alt="海底主题 CarcaGem 游戏图标">
  &nbsp;&nbsp;
  <img src="docs/media/v1.1.9/icon-twilight.png" width="88" alt="黄昏主题 CarcaGem 游戏图标">
</p>

<h1 align="center">CarcaGem</h1>

<p align="center"><strong>手绘水彩海岛拼图游戏 · 在线版本 1.1.9</strong></p>

<p align="center">
  <a href="https://carcagem.online/"><strong>开始游玩 ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/CarcaGem_AI_Product_Manager_Interview_Reflection.zh-CN.md">AI 产品经理项目复盘</a>
  &nbsp;·&nbsp;
  <a href="docs/CarcaGem_AI_Product_Manager_Interview_Reflection.md">English Project Reflection</a>
  &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

CarcaGem 是一款适用于电脑和手机浏览器的回合制海岛拼图游戏。放置水彩拼图，连接沙滩与木栈道，用开拓者占据资源区域，并争取更高总分。你可以在本地与 AI 对战、共用一台设备轮流游戏，或邀请朋友进入在线房间。

本文档根据线上 **1.1.9 · build 103943** 的实际界面和规则编写。游戏缺省采用 **海底** 主题，也可在设置中切换为 **黄昏** 主题。

## 两套水彩主题

蓝色开拓者站在拼图棋盘前，是两套主题共同的游戏主图标。切换 Watercolor Theme 后，首页主视觉、拼图、桌布、玩家信息框、弹窗、按键和计分图标都会同步切换。

| 海底 · 缺省主题 | 黄昏 |
| --- | --- |
| <img src="docs/media/v1.1.9/icon-underwater.png" width="96" alt="海底主题图标：蓝色开拓者立于碧蓝海岛拼图前"> | <img src="docs/media/v1.1.9/icon-twilight.png" width="96" alt="黄昏主题图标：蓝色开拓者立于蓝紫色日落海岛拼图前"> |
| <img src="docs/media/v1.1.9/theme-underwater.webp" width="100%" alt="海底主题首页主视觉：清澈蓝绿色海面环绕灯塔岛"> | <img src="docs/media/v1.1.9/theme-twilight.webp" width="100%" alt="黄昏主题首页主视觉：粉金日光照亮蓝紫色海面与灯塔岛"> |
| 透明水光、奶油白沙与明亮日光。 | 蓝紫海面、粉金霞光与温暖暮色。 |

### 首页 · 线上 1.1.9

| 海底 · 缺省主题 | 黄昏 |
| --- | --- |
| <img src="docs/media/v1.1.9/home-underwater.jpg" width="100%" alt="CarcaGem 1.1.9 海底主题首页实际截图"> | <img src="docs/media/v1.1.9/home-twilight.jpg" width="100%" alt="CarcaGem 1.1.9 黄昏主题首页实际截图"> |

首页提供 **Local Game**、**Online Game**、**How to Play** 和 **Settings**。如果已有本地存档，可以继续之前的对局；右下角按钮用于进入或退出全屏。

## How to Play｜游戏说明

### 1. 选择游戏方式

**Local Game｜本地游戏**

1. 选择 2 人、3 人或 4 人对局。
2. 为每个席位选择头像、名字、5 种玩家颜色之一，以及 Human 或 AI 身份。缺省为 Player 1 是人类，其他席位为 AI。
3. 选择 AI 难度 **Standard** 或 **Professional**，再选择地图：**Standard · 80 tiles** 或 **Expansion · 160 tiles**。
4. 点击 **Start Game** 开始。游戏会保存本地对局，之后可从首页点击 **Resume Local Game** 继续。

**Online Game｜在线游戏**

1. 创建私人房间，或输入朋友提供的 5 位房间码加入。
2. 选择头像、席位颜色并填写名字。房主选择总席位数（2 至 4 人）、地图和 AI 难度。
3. 房主可以用 AI 补齐空位。人类玩家点击 Ready；房间准备就绪后由房主开始游戏。

在线房间最多 4 个总席位，可由真人与 AI 共同组成。房主负责房间选项和 AI 行动节奏。

<img src="docs/media/v1.1.9/setup-local.jpg" width="100%" alt="本地开局设定实际画面：人数、头像、名字、五种席位颜色、人类或 AI、AI 难度与地图大小">

### 2. 认识游戏桌面

| 区域 | 用途 |
| --- | --- |
| **Next Tile** | 显示当前手牌、牌堆剩余数量和行动提示。右侧 **+** 按钮可打开 25 种拼图的数量列表。 |
| **Players** | 显示每位玩家的头像、颜色、名字、身份和当前分数。展开后可查看剩余开拓者、已获得宝石奖励次数，以及道路、沙滩、灯塔和海面的预计终局分数。 |
| **Action History** | 显示近期得分、宝石额外回合和最终排名。每条记录带有玩家颜色，以及对应的区域或宝石图标。 |
| **棋盘** | 显示已经拼接的海岛，以及当前可放置的位置。 |
| **左下角控制区** | 放大、缩小、Undo 和全屏按钮。 |

组件左上角的六点把手可以拖动组件。Players 和 Action History 都能折叠。横屏时 Next Tile 和 Players 默认位于左侧，Action History 位于右侧；竖屏手机上，Players 位于左上，Next Tile 位于右上，Action History 位于右下。

<img src="docs/media/v1.1.9/table-desktop.jpg" width="100%" alt="CarcaGem 1.1.9 横屏游戏桌面：Next Tile、Players、Action History、迷雾揭示和可放置区域">

<p align="center"><img src="docs/media/v1.1.9/table-mobile.jpg" width="360" alt="CarcaGem 1.1.9 手机竖屏桌面：收缩的玩家栏、Next Tile、Action History 和棋盘控制"></p>

### 3. 每回合如何行动

1. **放置抽到的拼图。** 在高亮的空位中选择一个与海岛相连的位置。拼图接触到的海面、沙滩和木栈道边缘都必须对应一致。电脑端将鼠标移到空位可预览拼图；点击预览或按 **R** 可以旋转。
2. **派出开拓者，或保留开拓者。** 确认位置后，可以点击新拼图上的一个可用彩色小点，将开拓者派到道路、沙滩、灯塔或海面区域。已被占据的区域不能再次占领。也可以点击勾号或按 **Space**，本回合不放开拓者。
3. **结束回合。** 完成的道路、沙滩和灯塔会结算分数，并返还对应开拓者。海面上的开拓者留到终局。之后系统自动为下一位玩家抽牌；获得宝石奖励时，会额外行动一回合。

开局时，桌面覆盖柔和迷雾。放置拼图后，周围 3×3 范围逐步显现。新打开的合法空位会用淡色底纹提示；电脑端悬停、手机端点击合法空位时，才显示当前手牌预览。拼图必须和现有海岛连在一起，不能远距离放置。

<img src="docs/media/v1.1.9/gameplay-walkthrough.gif" width="800" alt="游戏动画演示：初始棋盘、待放置拼图和可占据区域提示、随后进入下一位玩家回合">

*动画来自 1.1.9 实际界面：初始棋盘 → 拼图与占领位置预览 → 下一位玩家行动。*

### 4. 四类区域如何计分

只有已经派出开拓者占据的区域才参与计分。连通区域中开拓者数量最多的玩家获得该区域全部分数；如果最高数量相同，所有并列玩家都获得完整分数。

| 区域 | 拼图示例 | 完成时 | 游戏结束仍未完成时 |
| --- | --- | --- | --- |
| **道路 Road** | <img src="docs/media/v1.1.9/feature-road.jpg" width="92" alt="包含木栈道道路的水彩图块"> | 连通道路中的每块不同拼图计 1 分。 | 每块不同拼图计 1 分。 |
| **沙滩 Beach** | <img src="docs/media/v1.1.9/feature-beach.jpg" width="92" alt="包含连通沙滩的水彩图块"> | 连通沙滩中的每块不同拼图计 2 分。 | 每块不同拼图计 1 分。 |
| **灯塔 Lighthouse** | <img src="docs/media/v1.1.9/feature-lighthouse.jpg" width="92" alt="灯塔水彩图块"> | 周围八个位置全部放置拼图（包括四个对角）时计 9 分。 | 灯塔所在拼图计 1 分，周围每个已放置的拼图再计 1 分。 |
| **海面 Sea** | <img src="docs/media/v1.1.9/feature-sea.jpg" width="92" alt="海面水彩图块"> | 海面分数在游戏结束时结算。 | 每片与该连通海面通过边缘相接的不同已封闭沙滩计 3 分。 |

同一片沙滩即使多处接触同一个海面，也只计算一次。未完成沙滩、灯塔和只通过对角线接触的区域都不会产生海面分数。

玩家卡里的 Road、Beach、Light、Sea 图标显示当前已占据区域的预计终局分数。区域尚未封闭时，这些预计分数尚未计入实时总分。

### 5. 宝石、终局与分数复盘

部分拼图带有宝石。如果被占据的**道路或沙滩**中包含宝石拼图，并且该区域完成，开拓者数量最多的玩家（若并列则所有并列者）会自动获得 **额外一回合**。宝石奖励无需手动确认：与玩家颜色一致的 **+1 turn** 宝石从拼图上升起，在玩家卡边缘稍作停留后，飞入宝石次数并翻转计数。

牌堆抽完，或剩余拼图都无法合法放置时，对局结束。最终会为已占据但未完成的道路、沙滩和灯塔计算终局分数，再结算符合条件的海面。最高总分获胜；并列最高分共同获胜。打开声音后，当前玩家会听到对应的胜利或失败提示音。Winner 区域会显示获胜玩家的颜色、名字和头像，并播放彩带庆祝效果。

在 Final Standings 中选择 **Score Stats**，可按六个类别比较分数：

- **Road、Beach、Light** 显示已完成分数 / 区域最终总分；第二个数字包含未完成区域的终局分数。
- **Sea** 是终局海面分数。
- **Total** 是玩家最终总分。
- **Gems** 是本局获得的宝石额外回合次数。

各统计列中的最高数值会加粗。旧版存档缺少详细分项时显示短横线。

游戏内置的 **How to Play** 对话框也包括拼图示例、剩余拼图数量、控制方式、策略提示和常见问题。

<img src="docs/media/v1.1.9/how-to-play.jpg" width="100%" alt="CarcaGem 1.1.9 How to Play 说明对话框，含图文示例和规则章节">

<img src="docs/media/v1.1.9/remaining-tiles.jpg" width="100%" alt="剩余拼图面板，列出全部 25 种拼图和牌堆数量">

### 6. 设置与操作方式

**Settings** 包含三项设置：

- **Game Sound Effects**：打开或关闭放置、得分和终局音效。
- **The Pace Of AI Turns**：选择 Relaxed、Balanced 或 Fast。它调整 AI 行动之间的等待节奏，不改变 AI 难度。
- **Watercolor Theme**：在 Underwater 与 Twilight 之间切换。预览图使用相应主题的一张拼图。

<img src="docs/media/v1.1.9/settings-themes.jpg" width="100%" alt="设置对话框：音效拨动开关、AI 节奏档位，以及海底和黄昏主题预览">

| 输入方式 | 功能 |
| --- | --- |
| **R** | 旋转待放置的拼图。 |
| **Space** | 不放置开拓者并结束回合。 |
| **Esc** | 关闭对话框或拼图列表，或取消暂未确认的放置。 |
| **Ctrl / ⌘ + Z** | 撤销可撤销的本地回合，或取消尚未确认的在线放置。 |
| **电脑端** | 拖动或滚动来移动棋盘；按住 Ctrl 滚动可缩放。 |
| **手机或平板** | 拖动移动棋盘，双指缩放，点击拼图或区域小点。 |

对局中点击 **Return to Home** 会先提示确认，避免误退。本地对局可以从首页恢复；离开或刷新在线对局会断开房间连接。

## 版本范围

本文档和图片介绍线上 **1.1.9 · build 103943**。本次 GitHub 更新只包含 README 说明和展示素材，按要求不包含游戏源代码。

