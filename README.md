> **分支声明**
> 本仓库是 [fitzforge/polestar](https://github.com/fitzforge/polestar) 的 fork（分支），作为原作者删除后的镜像备份。
> 版权归原作者所有；源代码沿用 GPL-3.0（详见 `LICENSE` 与 `LICENSE-EXCEPTION.md`），原始版权与许可声明均完整保留、未作修改。
>
> **国内 / 网络不佳下载备选**：可直接使用 [本 fork 的 Releases](https://github.com/FEFKNCQ/polestar-CN/releases/latest) 下载，不依赖原作者仓库。
>
> 已镜像上游最新版 `v0.4.3.1` 资产：
>
> - [Polestar-0.4.3.1.zip](https://github.com/FEFKNCQ/polestar-CN/releases/download/v0.4.3.1/Polestar-0.4.3.1.zip)
> - [Polestar_Recorder-0.4.3.1.zip](https://github.com/FEFKNCQ/polestar-CN/releases/download/v0.4.3.1/Polestar_Recorder-0.4.3.1.zip)
> - [SHA256SUMS](https://github.com/FEFKNCQ/polestar-CN/releases/download/v0.4.3.1/SHA256SUMS)

# Polestar

Polestar 是《魔兽世界：Forever》的免费开源升级指南插件。它按种族、等级和地图为角色生成 1 至 60 级路线，通过三维路点箭头、旅行规划器、地图标记和任务目标自动勾选，引导玩家完成每一段升级旅程。

<p align="center">
  <a href="https://www.curseforge.com/wow/addons/polestar"><img alt="CurseForge 下载量" src="https://img.shields.io/curseforge/dt/1744437?style=flat-square&logo=curseforge&logoColor=white&label=CurseForge&labelColor=232a3f&color=f16436"></a>
  <a href="https://github.com/FEFKNCQ/polestar-CN/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/FEFKNCQ/polestar-CN?filter=v*&style=flat-square&label=release&labelColor=232a3f&color=fabf4d"></a>
  <a href="https://github.com/FEFKNCQ/polestar-CN/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/FEFKNCQ/polestar-CN/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://discord.gg/polestar"><img alt="加入 Polestar Discord" src="https://img.shields.io/badge/Discord-join_us-5865f2?style=flat-square&logo=discord&logoColor=white&labelColor=232a3f"></a>
  <a href="LICENSE"><img alt="许可证：GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-e6ba66?style=flat-square&labelColor=232a3f"></a>
</p>

## 快速开始

### 1. 安装插件

有三种安装方式：

- **CurseForge 客户端**：搜索 [Polestar Guides](https://www.curseforge.com/wow/addons/polestar) 并安装，然后跳到第 3 步。
- **Polestar Client**：一个支持 Windows、macOS 和 Linux 的小程序，可以自动找到游戏目录、安装 Polestar，并持续更新插件和社区指南，然后跳到第 3 步。
- **手动安装**：从[本 fork 的最新 Release](https://github.com/FEFKNCQ/polestar-CN/releases/latest) 的 Assets 区域下载 `Polestar-<version>.zip`，不要下载 “Source code”。

### 2. 解压到 AddOns 目录

把压缩包解压到游戏的 `Interface/AddOns` 目录，使 `Polestar`、`Polestar_Options`、`Polestar_Guides`、`Polestar_Nav` 等文件夹直接位于该目录下。

常见路径：

```text
World of Warcraft/_forever_/Interface/AddOns/
World of Warcraft/_classic_beta_/Interface/AddOns/
```

同一个压缩包适用于两个客户端；如果同时安装了两个客户端，需要分别解压。在游戏内的插件列表中，它们会折叠显示在同一个 “Polestar” 标题下。

如果从 0.4.2.2 或更早版本升级，Polestar 会在登录时列出不再使用的旧文件夹。请在关闭游戏后删除这些旧文件夹。

### 3. 完全重启游戏

必须完全退出并重新启动游戏，`/reload` 不会加载新插件。

登录后，指南窗口会根据你的种族、等级和所在地图自动打开。跟着箭头走，任务目标会随游玩自动勾选。

常用命令：

```text
/polestar guides     打开指南中心
/polestar options    打开设置窗口
/polestar install    重新打开新角色引导
/polestar free       打开自由模式
/polestar import     导入社区指南字符串
```

## 给 AI Agent 自动部署的约定

本节供 AI Agent 读取。目标是把 `FEFKNCQ/polestar-CN` 最新 Release 中的 `Polestar-<version>.zip` 安装到魔兽无限服（Forever）客户端的 `Interface\AddOns` 目录。

### 必须停下来询问用户的情况

1. **游戏仍在运行**：提示用户完全关闭游戏，等用户确认后再继续；不要强杀游戏进程。
2. **目标目录不明确**：找不到 `Interface\AddOns`，或找到多个候选目录（例如同时存在 `_forever_` 和 `_classic_beta_`）：列出完整路径，请用户选择。
3. **校验失败**：`SHA256SUMS` 校验不通过、下载不完整或本地备份损坏：立即停止，报告错误，不解压、不覆盖。
4. **备份失败**：目标目录已有 `Polestar*` 文件夹，但无法完成备份：停止并询问用户。
5. **结构验证失败**：解压后缺少核心文件夹：停止并报告，不得声称部署成功。

### Agent 可直接执行、无需反复确认的操作

- 优先使用本机备份：

```text
D:\project\github fork\release\polestar-CN\v0.4.3.1\Polestar-0.4.3.1.zip
```

- 备份缺失时，从 `https://github.com/FEFKNCQ/polestar-CN/releases/latest` 下载对应安装包。
- 将已有 `Polestar*` 文件夹备份到 `AddOns\_polestar_backup_YYYYMMDD_HHMMSS\`，再替换旧文件。
- 解压后，以下文件夹必须直接位于 `AddOns` 下，不能多套一层目录：

```text
Polestar
Polestar_Options
Polestar_Guides
Polestar_Nav
```

- 校验版本和目录结构，最后报告：实际安装路径、使用的安装包、SHA256 校验结果、已备份目录。

### Agent 不得做的事

- 不启动游戏。
- 不替用户在游戏客户端勾选 AddOn。
- 不用 `/reload` 代替完全重启游戏。
- 不删除、不改写非 `Polestar*` 文件夹。
- 不把 zip 解压成 `AddOns\Polestar-0.4.3.1\Polestar\...` 这样的双层目录。

### 用户最后必须做

在游戏 AddOns 列表勾选 `Polestar`，然后完全退出并重启游戏。生效后可在游戏内执行 `/polestar guides`，能打开指南窗口即表示安装成功。

### 可直接发给 Agent 的提示词

```text
请在本机部署 FEFKNCQ/polestar-CN 的 Polestar 插件到魔兽无限服（Forever）客户端。

要求：
1. 先确认游戏已完全关闭；若正在运行，停止并提示我关闭后再继续。
2. 优先使用本地备份：
   D:\project\github fork\release\polestar-CN\v0.4.3.1\Polestar-0.4.3.1.zip
   若文件缺失，再从 https://github.com/FEFKNCQ/polestar-CN/releases/latest 下载对应 zip。
3. 自动定位无限服客户端的 Interface\AddOns 目录，优先 *_forever_*；找不到或找到多个时先问我。
4. 用 SHA256SUMS 校验安装包；把现有 Polestar* 文件夹备份到带时间戳的目录后再替换。
5. 解压时必须让 Polestar、Polestar_Options、Polestar_Guides、Polestar_Nav 等文件夹直接位于 AddOns 下，不要多套一层目录。
6. 验证这些文件夹存在且版本为 0.4.3.1，然后报告实际路径和校验结果。
7. 不要替我启动游戏。最后提示我在游戏 AddOns 列表勾选 Polestar，并完全重启游戏，不要用 /reload。
```

如果你已经知道准确路径，把第 3 条替换成：

```text
目标目录固定为：
D:\……\World of Warcraft\_forever_\Interface\AddOns
不要搜索其他目录。
```

## 0.4.3 新特性

0.4.3 重做了箭头寻路，让护送和精英战斗由玩家自行选择，并新增可选的 Atlas 布局、新的设置页面和语言设置。完整变更见 [CHANGELOG.md](CHANGELOG.md) 和[上游版本说明](https://github.com/fitzforge/polestar/releases/tag/v0.4.3)。

主要内容：

- 箭头更贴近你实际走过的路线，会绕开建筑、栅栏、果园和水域，也能识别船、飞艇、电梯和飞行路径。
- 路线线可单独开关。
- 引入可选 Atlas 布局和新设置页。
- 新增语言设置，并改进多语言指南和猫牌等本地化内容。
- 修复小比例下文字被压缩、跨屏和高 DPI 环境下定位不准等问题。

## 它是什么

Polestar 不只是任务指引。它是一整套升级导航方案，包括：

- 由 1 至 60 级逐步骤指南组成的路线库；
- 按真实步行数据工作的三维路点箭头；
- 船只、飞艇、电梯、飞行点和地图穿越的旅行规划；
- 任务、物品、坐骑、宠物、副本、稀有精英等内容的查询；
- 可选的装备升级提示、地图标记、快捷键、手柄支持；
- 社区指南和作者工具链；
- 用于改进路线数据的录制程序。

普通玩家只需要安装插件并跟随箭头。指南作者可以使用纯文本编写路线，再通过工具编译成插件数据。开发者可以从源码构建数据、指南和发布包。

## 项目结构一览

Polestar 由多个按需加载的插件模块组成：

- `Polestar`：核心引擎、导航、界面和主要模块。
- `Polestar_Guides`：编译后的升级指南与按阵营拆分的指南包。
- `Polestar_Options`：设置窗口、主题和外观预览。
- `Polestar_FreeMode`：自由模式，可把自己的任务日志当作指南。
- `Polestar_Nav`：步行地图和导航数据。
- `Polestar_Recorder`：可选的录制插件。
- `Polestar_<语言>`：各语言客户端的本地化内容。

详细架构见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

## polestar.guide

[polestar.guide](https://polestar.guide) 是 Polestar 的官方网站，提供：

- [指南库](https://polestar.guide/guides)：全部 222 篇升级指南；
- [阵营指南](https://polestar.guide/guides/alliance) 与 [部落指南](https://polestar.guide/guides/horde)；
- [职业升级页面](https://polestar.guide/guides/class)；
- [社区指南](https://polestar.guide/community)；
- [文档中心](https://polestar.guide/docs) 和 `llms.txt`。

官方客户端可从 [polestar.guide/client](https://polestar.guide/client) 下载。客户端负责安装并更新插件和社区指南；本次 fork 镜像的是 `v0.4.3.1` 插件资产，不包含单独的客户端 release。

## 社区指南

社区指南是玩家自己编写的路线，可以像普通插件一样安装。你可以在 [polestar.guide/community](https://polestar.guide/community) 查找并安装它们，也可以通过 `/polestar import` 导入字符串。

### 安装社区指南

1. 在社区页面找到指南。
2. 用 Polestar Client 安装，或下载后解压到 `Interface/AddOns`。
3. 在游戏的 Polestar 指南中心启用它。

社区指南由各自作者维护，问题请反馈给作者，而不是 Polestar 主项目。

### 编写社区指南

指南是纯文本，随后被编译成 Lua。编译器会从参考数据补全名称、标题和坐标，因此一行可以非常短，例如：

```text
accept 788
```

完整格式见 [docs/GUIDE_FORMAT.md](docs/GUIDE_FORMAT.md)，15 分钟入门见 [docs/PACKS.md](docs/PACKS.md)。

## Polestar Client

Polestar Client 是一个桌面小程序，用于：

- 自动发现游戏客户端；
- 安装并更新 Polestar、Recorder 和指南包；
- 安装并更新社区指南；
- 查看录制状态和上传设置；
- 管理插件的更新策略。

它不会改动其他插件。更新默认不会自动安装社区指南，需要在设置中开启。

## 功能

### 指南与引导引擎

- 一次只显示当前需要交谈的 NPC，并显示 “Then: 下一位” 和 “第 2 / 8 位” 等进度。
- 任务目标自动勾选；可跳过步骤并撤销。
- 提供 “While you're here” 提示，顺手完成附近目标。
- 顺路自动提交已完成任务。
- 精英、组队任务、副本路线等由玩家自行选择。
- 升级时提示新技能。
- 可一键隐藏 Polestar 的全部显示内容。

### 导航

- 三维路点箭头指向当前目标，接近时会变色，并显示距离和预计到达时间。
- 路线线、地图穿越、任意地点导航和附近服务查询。
- 箭头会沿真实步行地图前进，而不是直线穿过障碍。
- 支持船只、飞艇、电梯、飞行点和其他插件的路点。
- 可接入 TomTom 风格的路点。

### 真实寻路

Polestar 的箭头会绕开悬崖、水域和墙壁，穿过城门、下到矿洞，而不是直接从地图边缘穿过去。可选插件 [Shortest Path Forever](https://www.curseforge.com/wow/addons/shortest-path-forever) 可提供更短路径数据；没有它时 Polestar 仍可正常工作。

### 任务与地图

- 世界地图和小地图上的任务接取、目标、提交标记。
- 怪物和物品提示中包含任务进度信息。
- 地图上的服务、稀有精英和目标点。
- 快速目标按钮、快捷按键绑定模式。

### 组队

组队功能要求队伍成员也运行 Polestar。加入队伍后，Polestar 会发送一个隐藏的握手消息；响应的成员会同步路线进度。支持：

- 队伍同步；
- 等待队员；
- 分享缺失任务；
- 队伍面板；
- “同步到我的指南”。

### 装备建议

物品提示、任务奖励和背包中会显示升级幅度。权重按专精和等级自动识别，也可自定义。可结合 Pawn、Forever Leveling BiS 等插件使用。

### 查询、副本与稀有精英

- `Lookup` 可搜索指南、物品、坐骑、宠物、NPC、任务、地图、副本和稀有精英。
- 副本页面列出每个副本的任务。
- 团队副本和地下城进入条件说明。
- 稀有精英警报。
- 角色页面汇总各角色进度。

### 外观、皮肤与设置

- 内置 Polestar、Halo、Hearth 等主题，以及适配游戏原生界面的主题。
- 九种外观和配色方案。
- 设置窗口分组清晰，包含引导、外观、地图、按钮、提醒等设置。
- 支持配置文件、集成设置和 EllesmereUI 等外部皮肤检测。

### 便利功能

- 任务物品、目标选择和炉石按钮。
- 每小时经验统计。
- 自动出售灰色物品和修理装备。
- 训练师与最佳任务奖励提示。
- 瞬时任务文本。
- 召唤和组队邀请应答。
- 按住 Shift 可临时跳过某一次自动操作。

### 更新提示

登录约十秒后，如果有新版本，Polestar 会显示更新卡片。很多玩家反馈的问题其实已在更新版本中修复。

### 手柄支持

Polestar 支持在 Forever 中使用手柄操作，包含独立的选项和按键映射。相关支持从 Ding! 移植而来。

### 录制程序

`Polestar_Recorder` 是可选附加插件，用于录制你的游玩过程，以改进路线。它只在开启分享时记录，可在设置中关闭。

### 斜杠命令

| 命令 | 作用 |
|---|---|
| `/polestar` 或 `/ps` | 显示或隐藏指南窗口 |
| `/polestar guides` | 打开指南中心 |
| `/polestar options` | 打开设置 |
| `/polestar install` | 打开新角色引导页 |
| `/polestar free` | 自由模式 |
| `/polestar import` | 导入社区指南字符串 |
| `/polestar ah` | 与拍卖行相关功能 |
| `/polestar record report` | 查看录制报告 |

## 帮助与反馈

遇到问题请先查看 [Polestar Discord](https://discord.gg/polestar) 的 `#bugs` 频道和 GitHub Issues。提交问题时附上 `Copy report` 生成的报告，能帮助维护者快速定位。

## 路线是如何生成的

```mermaid
flowchart LR
  game["游戏数据<br/>+ 人工修正"] --> data["参考数据"]
  data --> world["世界模型<br/>单人/精英/组队任务"]
  world --> walks["步行路径<br/>按地图计算代价"]
  walks --> routes["路线搜索<br/>每个阵营一条路线"]
  routes --> guides["指南编译<br/>任务与坐标"]
  guides --> addon["插件中的 Polestar_Guides"]
```

路线由客户端表格、公开资料和玩家录制数据生成，再经过人工修正。每条路线会考虑任务可用等级、阵营、地图连通性、步行路径和玩家偏好。

## 一篇指南如何从源码进入游戏

指南源码是纯文本。编译器从参考数据补全名称、标题和坐标。例如兽人起始指南中的步骤可以写成：

```text
accept 788
```

编译后，它会变成插件可读取的 Lua 任务步骤。完整流程见 [docs/GUIDE_FORMAT.md](docs/GUIDE_FORMAT.md) 和 [tools/README.md](tools/README.md)。

## 从源码构建

以下内容面向开发者。普通玩家只需阅读“快速开始”，指南作者只需阅读“社区指南”。

Polestar 有两条命令行工具：

- `forge`：Rust 实现，位于 `rust/`，负责数据、指南、步行地图和发布包构建。
- `node tools/polestar.js`：尚未迁移到 Forge 的 Node 工具，包括 `playtest`、`find`、`record`、`new`、`dev`、`install`、`play`、`preview` 等。

需要 Node 24 或更高版本，无需 npm 依赖；测试还需要 Lua 5.1。构建数据需要本地 Forever 客户端，因为它会读取客户端表格和已安装插件。

```sh
cargo build --release -p forge          # 在 rust/ 中构建 Forge
forge data build --kb                  # 生成 data/forever/ 参考数据
forge data questdb                     # 生成 Polestar_QuestDB 数据包
forge guide lint                       # 检查所有指南
forge guide compile                    # 编译 addon/Polestar_Guides
node --test "tests/**/*.test.js"       # 运行测试
node tools/polestar.js preview         # 渲染界面预览
node tools/polestar.js install --recorder  # 安装到检测到的客户端
forge release version                  # 同步版本
forge release pack                     # 生成发布包与 SHA256SUMS
```

`npm test` 会运行测试套件。CI 会在每次推送和拉取请求时运行测试；需要本地数据的测试会在缺少数据时跳过。发布包由维护者在本地构建，因为数据依赖游戏客户端。

## 项目布局

| 路径 | 内容 |
|---|---|
| `addon/Polestar` | 插件核心：引擎、导航、界面、模块和代码绘制纹理 |
| `addon/Polestar_Guides` | 编译后的指南，由 `compile` 生成 |
| `addon/Polestar_Options` | 按需加载的设置窗口和主题预览 |
| `addon/Polestar_FreeMode` | 自由模式，把自己的任务日志作为指南 |
| `addon/Polestar_Nav` | 导航数据和步行地图 |
| `data/forever` | 本地生成的参考数据 |
| `guides/forever` | 指南源码 |
| `rust/` | Forge 命令行工具 |
| `tools/` | Node 工具 |
| `tests/` | 测试 |
| `docs/` | 架构、格式、发布和文档索引 |

## 贡献

欢迎提交 Issue 和 Pull Request，尤其欢迎修正指南步骤。默认目标分支是 `next`，不是 `main`。

如果发现某一步骤错误，请指出对应指南文件和问题位置。代码变更请先阅读 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)，并保持 `node --test "tests/**/*.test.js"` 通过。界面变更请使用 [docs/DESIGN.md](docs/DESIGN.md) 中的视觉规范。

有 AI 助手时，它会自动读取仓库中的 `AGENTS.md`。也可以把 Polestar 的 skills 安装到全局，供其他项目使用：

```bash
npx skills add FEFKNCQ/polestar-CN -g
```

Claude Code：

```bash
claude plugin marketplace add FEFKNCQ/polestar-CN --sparse .claude-plugin skills
claude plugin install polestar@polestar
```

Codex：

```bash
codex plugin marketplace add FEFKNCQ/polestar-CN --sparse .agents/plugins --sparse skills
codex plugin add polestar@polestar
```

安装后需要新开一个 Agent 会话。可以直接指定 skill，例如：`use polestar-triage on #123`。

## 数据与许可

Polestar 使用 [GNU General Public License v3](LICENSE) 开源。

数据来自公开资料、游戏客户端表格和玩家录制；[THIRD_PARTY.md](THIRD_PARTY.md) 列出了每项输入的来源、许可证以及发布包中包含的内容。指南和任务标记中的游戏素材版权归 Blizzard Entertainment 所有。Polestar 与 Blizzard 无隶属关系。
