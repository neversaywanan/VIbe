# VIbe · 让每一趟旅程更有感觉

> 原 VI-MOD / VI 系列。GTA VI 非官方社区增强 MOD 套件。
>
> **原生风格字幕 · 四大音乐电台 · 游戏内统一设置**

[下载 1.0.0 正式版](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0) · [VIbe Manager 一键安装](https://github.com/neversaywanan/VIbe-Manager/releases) · [全部版本](https://github.com/neversaywanan/VIbe/releases) · [更新日志](CHANGELOG.md) · [反馈问题](https://github.com/neversaywanan/VIbe/issues)

**当前版本：1.0.0 正式版（Windows x64）**  
内置 VISE 1.2.6；CNF 2.0 / VISE 1.3.0 已有电台注册、原生 MOD 标签和网易云暂停恢复的实机日志。Darner Native、VODKA Continued、Tequila Native、LMB 等仍是重点兼容平台。1.0.0 的字幕和图标升级已通过离线回归并部署到 CNF；不同核心的全部功能仍需实机验收。没有原生 MOD 标签时按 **F11**。

> **首次安装选 Full（146.46 MiB）；已有字幕资源、覆盖升级选 Lite（77.25 MiB）。** 两者 MOD 程序相同。

## 01 · VIbe 是什么？

VIbe 希望让字幕与音乐真正融入游戏，而不是在游戏之外再打开一个播放器。

- 原生风格的字幕增强，支持电台对白、歌词、路人对白和警情通报。
- 网易云、QQ 音乐、酷狗、汽水音乐直接接入游戏电台轮盘，使用本人账号已获得完整播放权限的曲目。
- 从游戏原生设置中的 MOD 标签管理各项功能，支持手柄；原生入口异常时保留 F11 备用。
- 1.0.0 优化 3D 路人字幕跟随与显示稳定性，四个电台可独立切换原版、VI 风格、艺术三套图标。

## 02 · 模组与实机截图

以下截图来自早期 VI 系列实际游戏画面，布局、文案可能与 1.0.0 不同。

### VIbe-Sub · 字幕增强

四路独立 HUD，支持单语/双语、字号、颜色、透明度和位置设置。音乐支持 KTV 逐字高亮、当前歌词突出及长间奏显示；路人支持 3D 头顶字幕，1.0.0 改善跟随、坐标稳定性与人物关联。警情采用新捕获与文本关联方案，无需大型警情数据库即可运行，若检测到现有兼容数据库会自动使用，最多三条独立播报。R15 增加自动兼容：字幕数据读取失败时通过 VISE 官方接口传输，恢复后切回原路径。

![双语歌词与 KTV](docs/screenshots/03-vi-sub-bilingual-lyrics.jpg)
![3D 路人字幕](docs/screenshots/04-vi-sub-3d-npc.jpg)
![警情通报](docs/screenshots/05-vi-sub-dispatch.jpg)

### VIbe-Netease-Radio · 网易云音乐

扫码登录，选择每日推荐、我的最爱及自建/收藏歌单。支持原生电台混音、预加载、模拟真实电台、顺序/随机及缓存；Alpha.7 修复大量自建/收藏歌单不显示。

![网易云电台](docs/screenshots/01-netease-radio-wheel.jpg)

### VIbe-QQ-Radio · QQ 音乐

支持 QQ 或微信扫码登录、今日推荐和喜欢的歌单，原生轮盘及歌词联动。没有完整播放权限的歌曲自动过滤。

![QQ 音乐电台](docs/screenshots/02-qq-radio-wheel.jpg)

### VIbe-KG-Radio · 酷狗音乐

扫码登录，播放今日推荐、自建歌单或收藏歌单。与其他电台共享游戏内混音和歌词显示。Alpha.7 改善歌单切换与 Worker 稳定性；不同账号与启动器仍需反馈。

### VIbe-QS-Radio · 汽水音乐

扫码登录，选择个人歌单，在游戏轮盘中收听有权限的歌曲。支持与其他三台电台同时使用。

每个电台的配置页均有「图标风格」选项，可独立选择原版（默认）、VI 风格或艺术，支持运行中切换。

四个电台均支持在轮盘开启时按住 **← + X/B** 切歌、**← + LT/RT** 预选歌单，松开 ← 后提交歌单切换。键鼠用户可在轮盘内按 **PageUp/PageDown** 切歌、**Shift + PageUp/PageDown** 切换歌单。

### VIbe-Radio-Manager · 电台管理

负责四个平台的游戏内电台、空间音效、播放状态和歌词显示。它不是独立播放器，不需要玩家单独操作。

### VIbe-Native-Setting-Menu · 原生设置

在原版游戏设置末尾新增 MOD 标签，管理字幕与四大电台，包括扫码和配置预览。支持兼容性渲染选项。F11 菜单已采用原版设置风格并显示实际输入设备提示；不同核心若未显示原生 MOD 标签时使用 F11，不在暂停菜单主页另设入口。

![原生设置菜单](docs/screenshots/06-native-settings-subtitles.jpg)

### 组件依赖

| 组件 | 安装属性 | 说明 |
| --- | --- | --- |
| VISE / ViceHook / Luau | 必装 | 包内基线 1.2.6；目标已有较新 VISE 时不覆盖，兼容性视实际核心而定 |
| VIbe-Native-Setting-Menu | 基础组件 | 原生配置、扫码与预览 |
| VIbe-Sub | 基础组件 | 四路字幕及电台歌词联动，功能在游戏内开关 |
| VIbe-Radio-Manager | 基础组件 | 公共电台注册和混音 |
| VIbe-Netease-Radio | 选装 | 网易云电台 |
| VIbe-QQ-Radio | 选装 | QQ 音乐电台 |
| VIbe-KG-Radio | 选装 | 酷狗电台 |
| VIbe-QS-Radio | 选装 | 汽水音乐电台 |

四个电台共享部分运行组件，请不要手动删除共享文件。所需环境随主包提供，玩家无需另装。

## 03 · 下载、安装和使用

### 推荐：VIbe Manager 一键安装

[![VIbe Manager](https://img.shields.io/badge/VIbe%20Manager-下载最新版-ff649d)](https://github.com/neversaywanan/VIbe-Manager/releases)

不必自己寻找 MOD 目录、解压更新包或逐个复制插件。

1. 前往 [VIbe Manager 发布页](https://github.com/neversaywanan/VIbe-Manager/releases)，下载最新 Windows x64 便携 ZIP（请勿继续使用旧版 1.0.0）。
2. 完整解压至独立文件夹，运行 `VIbe-Manager.exe`。Windows 10/11 x64，无需安装 Python、Node.js 或 Rust。
3. 选择实际游戏核心，核对目标核心已安装并启用兼容 VISE（包内基线 1.2.6）。安装或升级前请正常退出游戏。
4. 点击一键下载并安装 VIbe，选择要使用的电台。也可导入已下载的 Full/Lite 安装包。如旧版 Manager 提示版本不兼容，请更新 Manager 或使用随包 install.bat。
5. 管理器可检测资源、开关 MOD、检查更新、备份、回滚、安全卸载及导出脱敏诊断包。识别到核心不等于所有游戏内功能都已适配。

[管理器项目主页](https://github.com/neversaywanan/VIbe-Manager) · [管理器问题反馈](https://github.com/neversaywanan/VIbe-Manager/issues)

### 下载安装包（BAT 方式）

前往 [1.0.0 正式版发布页](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0)。

| 文件 | 适合谁 |
| --- | --- |
| **[Full 全量包（146.46 MiB）](https://github.com/neversaywanan/VIbe/releases/download/v1.0.0/VIbe-1.0.0-VISE1.2.6-Full.zip)** | 首次安装，含四电台和基础原版字幕、环境音乐识别资料。 |
| **[Lite 精简包（77.25 MiB）](https://github.com/neversaywanan/VIbe/releases/download/v1.0.0/VIbe-1.0.0-VISE1.2.6-Lite.zip)** | 已有兼容资源，或只需要自定义电台与 MOD 程序的玩家。 |
| Corresponding-Source | 开发者、源码审查及构建。 |
| SHA256SUMS.txt | 下载完整性校验。 |

全量与精简两个包的 MOD 程序相同，均不包含约 2.3GB 的可选警情数据库、游戏本体、账号、音乐音频或缓存。

1. 关闭游戏，完整解压安装包。启动器须具备兼容 VISE。包内基线为 1.2.6，已有较新 VISE 不会被覆盖。
2. 双击 `install.bat`，根据实际核心路径选择目标；如果有 Native/Classic 两种模式，请选实际使用的一种。
3. 选择四电台中需要的组件。安装器检查冲突、校验文件、备份旧版，保留符合要求的本地账号、配置和资料。
4. 启动游戏，进入「设置 → MOD」，原生标签没有显示则按 F11。卸载可通过管理器或已安装 VIbe 目录内的 `uninstall.cmd`。

出现未知插件冲突时不要自行删除其他 MOD。保留安装器日志和备份。

### 兼容性

| 平台 | 状态 |
| --- | --- |
| LARP CNF 2.0 / VISE 1.3.0 | 已观察电台注册、原生设置以及网易云暂停恢复；完整控制与全部功能仍待回归 |
| Darner Native | 重点开发与实机反馈平台，最终组合需要回归 |
| VODKA Continued（Native） | 已有电台实机反馈，最终组合需要回归 |
| Tequila Native、LMB | 安装路径与离线兼容检查，实际原生设置和播放仍需验证 |
| 其他 VISE 兼容核心 | 可尝试安装；若没有原生设置入口，使用 F11 |

请先确保核心自己的 VISE 正常运行。安装器按照实际 VISE 加载目录部署，不会把整个安装包直接复制进游戏根目录。更多路径说明见压缩包内的 `README-A7-Installer.zh-CN.md`。

### 字幕资源

Full 已含基础原版字幕及环境音乐识别资料；Lite 优先保留已有的本地资料，缺失时按安装器说明导入有权使用的资料。约 2.3GB 警情数据库是独立可选资源，本地检测到兼容数据库会自动使用，非必装。参考 [LeonidaSub](https://github.com/Rakanrkk/LeonidaSub)、[LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus) 与 [以前的资源说明](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.6)。原游戏、音乐及歌词的权利归各自权利人。

## 04 · 更新历史

从 VI-MOD 到 VIbe，是同一个项目持续迭代，不重新计算版本。

- [1.0.0 正式版](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0)：3D 路人字幕跟随优化、字幕稳定性、三套电台图标与正式版安装卸载兼容。
- [Alpha.8](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.8)：地图暂停恢复、原生电台注册、通用输入与原生设置兼容、运行依赖和安装包体积优化。
- [Alpha.7](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.7)：电台稳定性、大歌单、字幕、F11 菜单、键鼠适配、日志导出、VISE 1.2.6。
- [Alpha.6](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.6)：汽水电台、四台同时显示在电台轮盘中、字幕性能提升、VISE 1.2.2 与菜单修复。
- [Alpha.5](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.5)：更名、VISE 1.2.0、字幕与电台体验、安装结构升级。
- [Alpha.4](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.4)：轮盘切歌/切歌单、播放模式拆分、去大型警情库、实时预览。
- [Alpha.3](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.3)：安装迁移、字幕及三电台修复。
- [Alpha.2](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.2)：酷狗、空间音效、菜单优化。
- [Alpha.1](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.1)：首个内测版。

## 05 · 上游与致谢

| 项目 | 角色 |
| --- | --- |
| [VISE](https://github.com/letilav0/VISE) / [ViceHook](https://github.com/0x000NULL/vicehook) | 运行框架、游戏原生接口与 UI |
| [LeonidaSub](https://github.com/Rakanrkk/LeonidaSub) | 字幕、接收器判断与原始语音处理参考 |
| [Veyra-LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus) / [GameSub Overlay](https://github.com/jimokulou2-ops/gamesub-overlay) / [GTAVI-Radio-ZH](https://github.com/liusihang/GTAVI-Radio-ZH) | 字幕与 HUD 上游贡献 |
| [GTA-VI-Spotify-Radio](https://github.com/c4k3ss/GTA-VI-Spotify-Radio) / [Custom Radio](https://github.com/kunaiss/GTA-6-Custom-Radio-Station) | 原生电台、播放架构参考 |
| [NeteaseCloudMusicApiEnhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) | 网易云连接器 |
| [qq-music-api](https://github.com/yakult-green-tea/qq-music-api) / [QQMusicApi-rs](https://github.com/jinzhongjia/QQMusicApi-rs) / [QQMusicApi](https://github.com/L-1124/QQMusicApi) | QQ 音乐连接器及参考 |
| [kugouMusic-api-cpplayer](https://github.com/Aurora-Nasa-1/kugouMusic-api-cpplayer) / [MoeKoeMusic](https://github.com/MoeKoeMusic/MoeKoeMusic) | 酷狗连接器和播放业务参考 |
| [Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc) | OFL 开源字体 |

原创代码采用 [GPL-3.0-only](LICENSE)，第三方依赖各自保留原许可，见随包 licenses 及对应源码附件。原游戏、商标、音乐及字幕归各权利人所有，本项目并非 Rockstar Games 或音乐平台官方产品。

## 06 · 已知问题（1.0.0）

| 模块 | 仍需实机反馈的情况 |
| --- | --- |
| 警情 | 0 星、升星或消星可能漏报、延迟、误报、缺少翻译 |
| 路人/歌词 | 复杂场景可能卡顿、字幕闪烁或不同步；环境音乐识别依赖设置与本地索引 |
| 电台 | 特定地图退台场景、首播、快速切台、耳机及收音机仍需回归；离车后可听空间音频的字幕可能提前隐藏；个别自定义电台歌曲不显示歌词仍需排查 |
| 登录与权限 | 二维码可能慢、过期或失败；没有完整播放权限的歌曲会被过滤 |
| 原生设置与补帧 | 不同核心、分辨率和 FG 组合可能存在菜单或 HUD 异常；其他核心原生 MOD 标签未逐一适配，可使用 F11 |

## English summary

VIbe (formerly VI-MOD) is an unofficial GTA VI enhancement suite with native-style subtitles, NetEase/QQ/Kugou/Qishui custom radio stations and unified settings. Version 1.0.0 uses VISE 1.2.6 as baseline. CNF 2.0 with VISE 1.3.0 has actual radio registration, native settings and NetEase pause/resume evidence; Darner Native, VODKA Continued, Tequila Native and LMB remain priority compatibility targets. Full in-game regression remains ongoing. The 1.0.0 release adds three selectable icon themes per station and improved 3D NPC subtitle tracking. Final in-game checks across launcher and frame-generation combinations remain ongoing. Use VIbe Manager or extract an installation archive and run install.bat; use F11 if the native settings tab is unavailable. Respect third-party rights and platform playback authorization.

## 07 · 问题反馈

遇到安装、登录、电台播放、字幕或性能问题，欢迎加入 **VIbe 反馈群**，也可以通过 [GitHub Issues](https://github.com/neversaywanan/VIbe/issues) 或小黑盒私聊作者。

**QQ群：1093281584**

<img src="docs/VIbe-feedback-qq.jpeg" alt="VIbe 内测反馈群二维码（QQ群 1093281584）" width="360">

反馈时请尽量提供：

- VIbe 版本、游戏版本、启动器及核心版本。
- 问题表现、复现步骤及相关截图。
- 在 VIbe 设置里点击「导出日志」，将脱敏后的日志包与错误截图一起反馈。

请先对日志脱敏，不要发送账号凭证、Cookie、登录二维码、真实播放链接、私人歌单或存档。
