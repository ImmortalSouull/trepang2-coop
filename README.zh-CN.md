<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="trepang2-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/trepang2-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/trepang2-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/327"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

一个非官方模组，为 **Trepang2** 加入**最多 4 人的合作模式**：**部落（生存）模式**和完整的**剧情战役**（包括支线任务）。
基于虚幻引擎自带的联网功能和模组加载器 [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)。

> 本模组由 AI（Claude）按照一位玩家的设计制作，与 Trepang Studios / Team17 无关。这里不存放、不分发任何游戏文件。

**当前版本：v1.0.47** — 在 [Releases](../../releases) 下载。每个版本的说明：[docs/releases](docs/releases)。

![房主看到队友](screenshots/host_sees_client.png)

## 安装（每位玩家）
1. 关闭游戏，解压发布包并运行 `install.bat`（它会通过 Steam 找到 Trepang2）。
   Linux / Steam Deck（Proton）：改为运行 `bash install.sh`，并在 Steam 启动选项中填写 `WINEDLLOVERRIDES="dwmapi=n,b" %command%`（新功能，我还没在 Linux 上测试过）。
2. 启动一次游戏。如果模组提示 “restart the game once”，请重启游戏。
3. 所有人需要使用相同的模组版本。
- **卸载：** 运行压缩包里的 `uninstall.bat`。如果还有别的 UE4SS 模组（例如 DeadPixel）在用 UE4SS 加载器，它会保留。
- **与 DeadPixel 一起使用：** 两个模组可以按任意顺序装进同一个游戏。它们共用同一个 UE4SS，每个安装程序只添加自己的设置。
  **DeadPixel 联机**（每位玩家都需要 DeadPixel 1.2.0+ 和 Trepang2 Co-op 1.0.31+）：主机的 Minecraft 世界由大家共享，
  队友的 Minecraft 会自动加入；需要 IP 模式或 VPN，主机还要开放 TCP 25565。F4 菜单的网络一行会显示 DeadPixel 的
  Minecraft 端口 / 地址。Steam 模式：暂不支持。

## 玩法
所有功能都在一个菜单里：**F4**（主菜单或关卡中都可以）。
- **创建游戏 (HOST)** 由你主持游戏，**加入 (JOIN)** 连接到主机的地址（IP；Steam 模式下为 SteamID64 或好友代码），**离开 (LEAVE)** 退出；下一个竞技场 选择部落模式竞技场。
- **网络模式：** IP（房主开放 **UDP 端口 7777**，或所有人使用 Porthole / Radmin VPN / ZeroTier）或 Steam（无需端口转发：
  房主按 **邀请（STEAM）** 并在 Steam 界面中选择好友；好友接受邀请，或在 F4 菜单的 “正在主持的 Steam 好友” 中点击房主）。
  切换模式后需要重启游戏。
- **本机第二位玩家 (SECOND PLAYER ON THIS PC)**（v1.0.47 新增）：两个人用一台电脑一起玩。接上手柄（Xbox 手柄，或被 Windows 识别为 Xbox 的手柄），在 F4 菜单里按这个按钮：游戏会打开第二个窗口，
  每位玩家各占半个屏幕。你继续用键盘和鼠标，第二位玩家用手柄；他会自动加入你的游戏，他的窗口也会随你的游戏一起关闭。需要 IP 模式，电脑也要能同时
  运行两个游戏（第二个窗口约占 3 GB 内存）。第二个窗口没有声音：两个人都听你这边的声音。
  第二位玩家有自己的存档文件夹（从你的存档复制而来），不会改动你的进度。
- **敌人生命值 (ENEMY HEALTH)：** 玩家越多敌人越强（每多一名玩家 +0..200%，默认 +50%）。
- **PVP**（v1.0.30 新增，由主机开启，默认关闭）：玩家的射击、近战、飞踢和手雷会伤到彼此（爆头有效）。被其他玩家击杀的人
  5 秒后满血站起，无需救援、不会重开；击杀数显示在 F4 玩家列表中。关闭时完全没有友军伤害。也可在 config.txt 写 `pvp=1`。
- **比赛 (MATCH)**（v1.0.44 新增，由主机开启）：最先取得 5、10、15、20 或 30 次击杀的玩家获胜，所有人都会看到结果；之后 10 秒内玩家之间不会受到伤害，然后从零开始新的一局。也可在 config.txt 中设置 `pvp_limit=10`。在部落模式竞技场的 PvP 中被击杀后，你会在远离对手的地方重生，而不是在他们面前。
- **组队 (TEAMS)**（v1.0.44 新增，3–4 名玩家，由主机开启）：红队 为主机和他选择的玩家，蓝队 为其余玩家。队友之间不会互相伤害，全队击杀数合并计算。也可在 config.txt 中设置 `pvp_teams=1`。
- 模组的菜单和提示跟随游戏语言（v1.0.44 新增）：简体中文、英语、俄语、德语、西班牙语、波兰语、巴西葡萄牙语。其他语言：在 config.txt 中设置 `lang=en`。
- 有新版本时，模组会在主菜单和 F4 中提示（v1.0.44 新增）。只向 GitHub 查询版本号；在 config.txt 中设置 `check_updates=0` 可关闭。
- **外观 (LOOK)：** 别人看到的你的样子——安全屋服装，或 30 个阵营的 300 种敌人外观之一，可预览。
- **附加 (EXTRAS)**（每位玩家各自设置，关闭 = 原版游戏）：生命恢复、更多护甲、自动补给、击杀补给、处决回血、捡起的武器保留配件、
  记住作弊设置、随机化。
- **F6：** 随时改装武器；在安全屋可选任务、服装、战斗模拟器、作弊；在部落模式中打开商店。
- **X：** 给所有人的标记。**F7：** 发送错误报告（见下文）。

## 战役
照常游玩：在安全屋或任务中，房主按 **F4 → 创建游戏**（关卡从最近的检查点重新加载），好友加入。无论房主的游戏去往哪里
（开始任务、下一关、检查点、重开），好友都会跟随。剧情触发、门、终端、拉杆、电梯和脚本场景都是共享的，过场动画会等待所有
玩家并同时播放，所有人都能听到无线电和看到字幕，任务标记所有人可见。全员倒地则回到最近的检查点。结局在合作中同样可以完成。

## 共享内容
- 每位玩家操作自己的完整角色；敌人、波次和金钱由房主运行。
- 射击、伤害（包括爆头）和敌人死亡双向同步；敌人会攻击每一位玩家，血量最少的玩家会吸引更多敌人。
- 倒地与救援代替死亡；倒地时趴在地上，可以爬行并用手枪射击（没有手枪时会临时给一把），直到队友把你扶起。
- 部落模式 HUD、共享金钱的商店、拾取武器、队友击杀也给钱、首领血条。
- 换弹、近战、手雷、切换武器、手电（T）、慢动作（Q）和隐身（E）。
- 人肉盾牌（抓住、挟持、扔出敌人），队友的火焰会点燃真正的敌人。
- 解锁内容（任务、高价值目标、武器改装、双持）对每位玩家都有效。
- 掉出地图或卡住？会把你送回房主身边（或 F4 → 传送到主机）。

## 已知问题
- 尚未验证：在合作中从头到尾打完首领的脚本场景，以及在所有情况下两个真实 Steam 账号之间通过 Steam 加入。有人报告过尸体被
  拉伸、玩家离开后声音消失，但我们未能复现——发生时请按 F7。
- 如果无法通过 Steam 加入，可以使用 IP 模式加 Radmin VPN / ZeroTier。
- 安装其他模组后游戏一启动就崩溃：游戏的 `CPPFPS\Binaries\Win64` 文件夹里可能有同一个 DLL 加载器的两个名字
  （例如 `version.dll` 和 `winmm.dll`）。安装程序会提示（v1.0.32 起）；保留另一个模组需要的那个，把另一个改名为 `.off`。
- 游戏启动即崩溃，或运行时没有联机（没有 F4 菜单）：可能缺少 Microsoft Visual C++ 运行库（x64）——请安装 https://aka.ms/vs/17/release/vc_redist.x64.exe；或者杀毒软件删除了 `ue4ss\UE4SS.dll`（从隔离区恢复，或把游戏文件夹加入例外）。安装程序会对这两种情况给出提示（v1.0.33 起）。
- 每个版本的详细说明：[docs/releases](docs/releases)。

## 错误与崩溃报告
模组在自身出错、90 秒内未能连接成功，以及游戏崩溃后的下一次启动时，会自动发送报告（错误文本、调用栈、模组日志与游戏的错误行）。
合作游戏期间，它还会每 10 分钟发送一次日志的新增部分（每次启动最多 4 次）。
不会发送任何个人信息：名称（Windows、电脑、Steam、玩家）、IP 地址、SteamID 和文件夹路径都会事先删除，也不会发送内存转储。
随机的安装编号用于区分不同电脑的报告。
**F7** 会同时发送所有玩家的报告，编号相同。
关闭方法：在 `ue4ss\Mods\T2Coop\config.txt` 中设置 `send_reports=0`（全部关闭）或 `auto_logs=0`（只关闭会话日志）。

## 许可
© 2026 ImmortalSouull。保留所有权利——本模组**不是开源的**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/trepang2/mods/327)。你可以游玩、在视频和直播中展示（注明模组名、作者 ImmortalSouull 以及下载页面并附链接），也可以加入 Nexus Collections。重新上传、修改版本、翻译和复用代码需要我的许可——Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
