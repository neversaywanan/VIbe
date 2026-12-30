# VIbe · 让每一趟旅程更有感觉

> 原 VI-MOD / VI 系列。GTA VI 非官方社区增强 MOD 套件。
>
> **原生风格字幕 · 四大音乐电台 · 游戏内统一设置**

[下载 Alpha.6](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.6) · [全部版本](https://github.com/neversaywanan/VIbe/releases) · [更新日志](CHANGELOG.md) · [反馈问题](https://github.com/neversaywanan/VIbe/issues)

**当前版本：1.0 Alpha.6 / VISE 1.2.2**  
**完整实机测试平台：VODKA Continued（Native）、Darner Native（Windows x64，游戏 Build 1.0.2.1）**。其他可正常运行 VISE 且游戏版本匹配的平台也可使用 MOD，原生设置尚未逐一适配，请按 F11 进入 VIbe 自定义菜单。VISE 1.2.2 升级已通过安装与离线兼容验证。

## 01 · VIbe 是什么？

VIbe 希望让字幕与音乐真正融入游戏，而不是在游戏之外再打开一个播放器。

- 原生风格的字幕增强，支持电台对白、歌词、路人对白和警情通报。
- 网易云、QQ 音乐、酷狗、汽水音乐直接接入游戏电台轮盘，使用本人账号已获得完整播放权限的曲目。
- 从游戏原生设置中的 MOD 标签管理各项功能，支持手柄；原生入口异常时保留 F11 备用。
- Alpha.6 新增汽水电台，优化切台与连续播放、字幕显示和性能，升级至 VISE 1.2.2。

## 02 · 模组与实机截图

以下截图来自早期 VI 系列实际游戏画面，布局、文案可能与 Alpha.6 不同。

### VIbe-Sub · 字幕增强

四路独立 HUD，支持单语/双语、字号、颜色、透明度和位置设置。音乐支持 KTV 逐字高亮、当前歌词突出及长间奏显示；路人支持实验性 3D 头顶字幕。警情采用新捕获与文本关联方案，不再要求原先的大型警情数据库，最多三条独立播报。R15 增加自动兼容：字幕数据读取失败时通过 VISE 官方接口传输，恢复后切回原路径。

![双语歌词与 KTV](docs/screenshots/03-vi-sub-bilingual-lyrics.jpg)
![3D 路人字幕](docs/screenshots/04-vi-sub-3d-npc.jpg)
![警情通报](docs/screenshots/05-vi-sub-dispatch.jpg)

### VIbe-Netease-Radio · 网易云音乐

扫码登录，选择每日推荐、我的最爱及自建/收藏歌单。支持原生电台混音、预加载、模拟真实电台、顺序/随机及缓存。

![网易云电台](docs/screenshots/01-netease-radio-wheel.jpg)

### VIbe-QQ-Radio · QQ 音乐

支持 QQ 或微信扫码登录、今日推荐和喜欢的歌单，原生轮盘及歌词联动。没有完整播放权限的歌曲自动过滤。

![QQ 音乐电台](docs/screenshots/02-qq-radio-wheel.jpg)

### VIbe-KG-Radio · 酷狗音乐

扫码登录，播放今日推荐、自建歌单或收藏歌单。与其他电台共享游戏内混音和歌词显示。仍为实验组件，首播和切换需要继续实测；独立截图待补。

### VIbe-QS-Radio · 汽水音乐

扫码登录，选择个人歌单，在游戏轮盘中收听有权限的歌曲。支持与其他三台电台同时使用。

四个电台均支持在轮盘开启时按住 **← + X/B** 切歌、**← + LT/RT** 预选歌单，松开 ← 后提交歌单切换。

### VIbe-Radio-Manager · 电台管理

负责四个平台的游戏内电台、空间音效、播放状态和歌词显示。它不是独立播放器，不需要玩家单独操作。

### VIbe-Native-Setting-Menu · 原生设置

在原版游戏设置末尾新增 MOD 标签，管理字幕与四大电台，包括扫码和配置预览。支持兼容性渲染选项。VODKA Continued 和 Darner Native 为本轮测试平台；其他平台未显示原生 MOD 标签时使用 F11，不在暂停菜单主页另设 VI MODS。

![原生设置菜单](docs/screenshots/06-native-settings-subtitles.jpg)

### 组件依赖

| 组件 | 安装属性 | 说明 |
| --- | --- | --- |
| VISE 1.2.2 / ViceHook / Luau | 必装 | 配套加载与运行环境，随主包提供 |
| VIbe-Native-Setting-Menu | 基础组件 | 原生配置、扫码与预览 |
| VIbe-Sub | 基础组件 | 四路字幕及电台歌词联动，功能在游戏内开关 |
| VIbe-Radio-Manager | 基础组件 | 公共电台注册和混音 |
| VIbe-Netease-Radio | 选装 | 网易云电台 |
| VIbe-QQ-Radio | 选装 | QQ 音乐电台 |
| VIbe-KG-Radio | 选装 | 酷狗电台 |
| VIbe-QS-Radio | 选装 | 汽水音乐电台 |

四个电台共享部分运行组件，请不要手动删除共享文件。所需环境随主包提供，玩家无需另装。

## 03 · 下载、安装和使用

### 兼容性

| 测试核心 | 配套版本 | 验证状态 |
| --- | --- | --- |
| **Darner Native** | **VISE 1.2.2** | A6 实机测试平台；本次内核升级通过安装及离线兼容验证 |
| **VODKA Continued（Native）** | **VISE 1.2.2** | A6 实机测试平台；本次内核升级通过安装及离线兼容验证 |

其他可运行 VISE 且游戏版本匹配的平台可使用 MOD，原生设置未逐一适配，按 F11 打开自定义菜单。游戏自身和核心不包含在发行包中。

普通玩家只需主包；开发者可在同一发布页下载对应源码包。

### 1. 一键安装（推荐）

1. 前往 [Alpha.6 发布页](https://github.com/neversaywanan/VIbe/releases/tag/v1.0.0-alpha.6) 下载主包 `VIbe-1.0.0-alpha.6-VISE1.2.2.zip` 并完整解压。
2. 正常退出游戏及启动器，双击 `install.bat`，输入 LMB、VODKA Continued 或 Darner Native 的实际核心目录（Darner 可选择包含 darner.exe 的 native 目录）。其他核心请参考手动安装。
3. 按提示选择网易云、QQ、酷狗、汽水是否安装。程序显示安装进度、检查冲突、备份已识别旧目录与配置，并迁移本地资源。
4. 完成后启动游戏，进入「设置 → MOD」。如果原生标签暂未显示，尝试 F11。

出现未知插件冲突会停止，不应擅自删除第三方插件。备份路径在安装结束时显示；遇到异常先保留日志与备份。

### 2. 手动安装

推荐使用 BAT 处理旧版迁移。熟悉结构的用户在退出游戏后可将 `payload/bootstrap/` 的文件复制至实际核心根目录，将 `payload/VIbe/` 复制至实际核心目录的 `Mods/VIbe/`。已有 vise.ini 时先备份并合并加载路径，避免重复加载旧版。不要将整个 payload 或安装包直接放入游戏根目录。结构如下：

```text
Darner-Native/native/
├── darner.exe                 （原有核心）
├── ViceHook.dll / vise_core.dll / xinput1_4.dll
├── vise-bundle.json / vise.ini
└── Mods/
    ├── VIbe/
    │   ├── plugins/           （Sub、Manager、Settings、四台电台）
    │   ├── scripts/           （菜单与 HUD）
    │   ├── profiles/          （游戏接口配置）
    │   ├── runtime/           （共享运行环境）
    │   ├── VI-Radio/          （网易云和共用辅助组件）
    │   ├── VI-QQ-Radio/
    │   ├── VI-KG-Radio/
    │   ├── VI-QiShui-Radio/
    │   ├── VISub/             （本地字幕/识别资源、字体）
    │   └── licenses/
    └── VIbe-backups/          （旧版备份，不加载）
```

vise.ini 中的 plugins_dir、scripts_dir、profiles_dir 应指向 Mods/VIbe 下对应目录。

### 3. 资源导入

主包包含 OFL 开源兼容字体和必要程序运行时。原版游戏字体、原版字幕/歌词数据库及环境音乐识别索引由玩家按上游许可自行准备，已有资源可迁移。也可将发布页中的 `resource.zip` 解压至实际核心目录的 `Mods/VIbe/`，保持其中的 VISub 结构。参考 [LeonidaSub](https://github.com/Rakanrkk/LeonidaSub) 与 [LocalizationPlus](https://github.com/liusihang/Veyra-LocalizationPlus)。导入自己有权使用的资料至：

- 字体：`native/Mods/VIbe/VISub/fonts/`
- 原版字幕：`native/Mods/VIbe/VISub/leonida-db/{music,npc,radio}/`
- 已准备的环境音乐识别资源：`native/Mods/VIbe/VISub/data/music/`

**不再使用旧 2.3GB 警情数据库，不用下载或导入 police 目录。** 原游戏文本、歌词、字体和音乐受原权利人保护；本项目 GPL 代码许可不授予上述资源的权利。

## 04 · 更新历史

从 VI-MOD 到 VIbe，是同一个项目持续迭代，不重新计算版本。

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

## 06 · 已知问题（Alpha.6）

| 模块 | 仍需内测的情况 |
| --- | --- |
| 警情 | 0 星、升星或消星可能漏报、延迟、误报、缺少翻译 |
| 路人/歌词 | 复杂场景可能卡顿、字幕闪烁或不同步；环境音乐识别依赖设置与本地索引 |
| 电台 | 首播、快速切台、耳机及收音机仍需回归；离车后可听空间音频的字幕可能提前隐藏；个别自定义电台歌曲不显示歌词仍需排查 |
| 登录与权限 | 二维码可能慢、过期或失败；没有完整播放权限的歌曲会被过滤 |
| 原生设置与补帧 | 不同核心、分辨率和 FG 组合可能存在菜单或 HUD 异常；其他核心原生 MOD 标签未逐一适配，可使用 F11 |

## English summary

VIbe (formerly VI-MOD) is an unofficial GTA VI enhancement suite with native-style subtitles, NetEase/QQ/Kugou/Qishui custom radio stations and unified settings. Alpha.6 supports VISE 1.2.2. Tested on VODKA Continued Native and Darner Native; other compatible VISE platforms can use the F11 menu. This is a pre-release. Extract the main archive and run install.bat. Respect third-party rights and platform playback authorization.

## 07 · 问题反馈

遇到安装、登录、电台播放、字幕或性能问题，欢迎加入 **VIbe 内测反馈群**，也可以通过 [GitHub Issues](https://github.com/neversaywanan/VIbe/issues) 或小黑盒私聊作者。

**QQ群：1093281584**

<img src="docs/VIbe-feedback-qq.jpeg" alt="VIbe 内测反馈群二维码（QQ群 1093281584）" width="360">

反馈时请尽量提供：

- VIbe 版本、游戏版本、启动器及核心版本。
- 问题表现、复现步骤及相关截图。
- 实际核心目录下的 `vise.log`、`Mods/VIbe/plugins/vi-radio-netease.log`（电台注册和播放），以及对应平台的性能日志；酷狗问题可附 `Mods/VIbe/VI-KG-Radio/kg-performance.log`，字幕与性能问题可附 `Mods/VIbe/plugins/LeonidaSubEnhance.probe.log`。

请先对日志脱敏，不要发送账号凭证、Cookie、登录二维码、真实播放链接、私人歌单或存档。
