# Azusa-26.3-lite

> Azusa 的 Minecraft **26.3 / Fabric 0.20.1** 轻量客户端整合包。12 个模组 + 1 个材质包随包内置，另 106 个文件（96 模组 + 5 材质包 + 5 光影）走 Modrinth 站内 CDN 引用。
>
> 108 个模组 · 158 个配置文件 · 6 个材质包 · 5 个光影 · 1 个 `options.txt`

从 Azusa 26.3 主线包精简而来：保留完整的优化 / 体验模组，按实际按键环境重写了提示与键位配置，去掉了玩家个人数据。

---

## 包内容

- **108 个模组**：96 个由 `modrinth.index.json` 的 `files[]` 指向 Modrinth 站内 CDN（sha1/sha512 与站内版本逐字节一致）；12 个随包内置在 `overrides/mods/`（自建 / 打过补丁 / 站内无同 hash 文件），逐项申报见下方「外部内容申报（Modrinth Permissions 页）」
- **TSLmod 0.3.1**（替换 0.2.8）：新版内嵌 chord 0.8.1 / mcedia 1.3.4+mc26.3 / tobyscamera 0.2.15 / yuimorph / yuiroad；独立的 `chord-fabric-0.8.1.jar`、`mcedia-mtv-allinone-versionpack-1.4.9.jar`、`tobyscamera-0.2.14+build.29+mc26.3.jar`、`TSLmod-0.2.8-26.3.jar` 已移除（独立旧版会遮蔽 TSLmod 内嵌的新版，导致其 bundled-compat 注入失败）
- `config/` 158 个文件；材质包 6 个（5 CDN + 1 内置）、光影 5 个（全部 CDN）；`options.txt`
- 渲染与优化：Sodium 0.9.2 + Sodium Extra 0.9.5 + Reese's Sodium Options 2.2.5 + Iris 1.11.7 + Voxy 0.2.20-beta（同一套已验证兼容的组合）+ Lithium、C2ME、ImmediatelyFast、ModernFix、Entity Culling、Chunks Fade In 3.0.29、Ixeris、Voxy Server Side
- 体验模组：Xaero 小地图/世界地图、Jade、REI、Litematica + malilib + Tweakeroo + MiniHUD + TweakerMore + Item Scroller、Litematica Printer、XPlus KeyHints、Zoomify、Toby's Camera、Voice Chat、WorldEdit、Flashback、Chord、InventoryProfilesNext、MouseTweaks、Controlling、BetterF3、AppleSkin 等
- `options.txt` 已默认启用材质包与光影，语言 zh_cn

## 比主线包多做的事

| 项 | 说明 |
|---|---|
| **visual-keymap 1.5.0+26.3-hotfix2** | 26.3 的 `InputConstants` 改成 SDL scancode 后，旧版把键盘 C（scancode 6）误判成「鼠标按键6」；本版统一用 `KeyBinding.encode/decode`（鼠标取负值、键盘取 scancode） |
| **titlechanger 2.4.0-azusa2（已打补丁）** | ①原版只在保存配置时选一次随机标题；补丁 `TitleRotator` 让标题栏按 `updateInterval`（默认 10 秒）在 `randomTitles` 里自动轮换，前缀 `Azusa TSL tips: `，图标使用自定义头像；②原版 `ImageUtils.setWindowIcon` 用 try-with-resources 调 LWJGL `SDL_Surface.close()`（jemalloc `je_free`）释放 SDL 自己分配的 surface，属未定义行为会偶发 JVM 崩溃（`hs_err_pid24920.log`）；改为主线程调用 + `SDL_DestroySurface` + `stbi_image_free` |
| **instance-mover 1.2.3** | 界面与 1.21.11 最新版一致（面板式 WelcomeScreen + 居中标题 + 右下角提示），**去掉所有 maumm 联动**，只保留原版实例迁移功能 |
| **mcedia 1.4.9（已打补丁）** | 线程池 `McediaExecutors$1` 没设 daemon，导致退出游戏 20 秒后被 `ClientShutdownWatchdog` 写误报崩溃报告；补丁把 `newThread` 加上 `setDaemon(true)` |
| **XPlus KeyHints 配置** | 按本包真实按键环境重写 `tutorial.json`（61 条提示 / 6 页）与中英双语翻译，剔除已失效的按键项 |
| **投影打印机 EMT+261223（已打补丁）** | 新版的 `MixinBlockModelRendererSchematic.printer$renderFaceIfNeighborHidden` 仍多一个 `boolean` 参数，与 Litematica 0.29.2 的 `shouldRenderModelSide(…, Direction, BlockPos)`（5 参）不匹配，会抛 `InvalidInjectionException` 导致原理图方块不渲染（只看到框）；补丁去掉该参数并修正字节码局部变量槽位，重打 26.3 子 jar |
| **XAero 配置** | 配置档案全部改名为 `azusa`（清除 cherry 整合包残留） |

## 怎么装

1. 在 [Releases](https://github.com/sd-dt/Azusa-26.3-lite/releases/latest) 下载 **`Azusa-26.3-lite-1.0.9.mrpack`**（95,977,639 B ≈ 91.5 MiB）。
2. Prism Launcher / MultiMC：直接「导入整合包」；PCL2：把 `.mrpack` 拖进 PCL 窗口，或用「安装整合包 → 从本地文件」；Axolotl / Modrinth App：`整合包 → 从文件安装`。
3. 启动即玩。材质包 / 光影已在 `options.txt` 里默认启用；12 个模组 + 1 个材质包随包内置，安装时需联网从 Modrinth CDN 拉取 106 个文件（96 模组 + 5 材质包 + 5 光影，约 313 MB）。
4. 首次进入时，实例酱的搬家服务（instance-mover）会询问是否从其它版本目录迁移游戏数据，按需选即可。

## 目录说明

| 文件 | 说明 |
|---|---|
| `modrinth.index.json` | Modrinth 格式清单（`files` 106 条：96 模组 + 5 材质包 + 5 光影，全部指向 Modrinth 站内 CDN） |
| Release 附件 | `v1.0.9` 完整包（`overrides/` 含 12 个模组 + config 158 + 材质包 1 + `options.txt`；另 106 个文件在 `files[]`） |

## 已知限制

- 26.3 的 Sodium 家族版本互相有 `breaks` 声明：Sodium 0.9.4 与 Iris 1.12.3 同 Voxy 0.2.20/0.2.21 不可共存，本包固定使用 Sodium 0.9.2 + Iris 1.11.7 + Voxy 0.2.20-beta + Chunks Fade In 3.0.29 的组合；更新这些模组前请先核对 `breaks` 声明。
- `titlechanger 2.4.0-azusa2`、`mcedia 1.4.9` 与 `litematica-printer-EMT（EMT+261223）` 是打过补丁的 jar，Modrinth 上没有对应版本。
- `worldplaytime` 与 `titletweaks` 沿用 26.2 构建（Modrinth 暂无 26.3 构建），可正常加载。
- 自建 / 补丁 jar 与 `overrides/` 里 13 个外部文件需要在 Modrinth Permissions 页逐项申报（见下表）。

## 外部内容申报（Modrinth Permissions 页）

`overrides/` 里剩下 13 个文件无法用站内引用（自建 / 打补丁 / 站内无同 hash 文件），在项目的 Permissions 页按表逐项申报：

| 文件 | 建议申报 | 依据 |
|---|---|---|
| `mods/azusa-1.0.53-public-263.jar` | Your project / License: MIT | 作者 sd_dt（MIT） |
| `mods/stickwood-1.1.0-263.jar` | Your project / License: MIT | 作者 sd-dt（MIT） |
| `mods/instance-mover-fabric-v26-1.2.3.jar` | Your project / Special permission | 作者 sd_dt & deepseek；https://github.com/sd-dt/instance-mover |
| `mods/Oleda-Versionpack-1.13.151-lite.jar` | Special permission（作者之一） | authors 含 sd_dt；CC0-1.0 + LGPL-3.0-or-later + BSD-3-Clause |
| `mods/ModernUI-Fabric-26.3-sdfix3.14.8.2-universal.jar` | License: LGPL-3.0-or-later | Modern UI / ModernUI-Unofficial-Port（Huziyang520），改版构建 |
| `mods/[投影打印机]litematica-printer-EMT.jar` | License: AGPL-3.0 | PetraSM / litematica-printer，改版构建 |
| `mods/titlechanger-fabric-2.4.0.jar` | License: GPL-3.0-only | TitleChanger Next（lijinhong11），改版 2.4.0-azusa2 |
| `mods/visual-keymap-26.3-1.5.0+26.3-hotfix2.jar` | License: GPL-3.0-or-later | Visual Keymap（XeF2），26.3 修复版 |
| `mods/emergency_exit-fabric-0.1.5+26.3.jar` | License: CC0-1.0 | EXIT（Ryan100C） |
| `mods/litematicafastmove-1.0.3+26.3.jar` | License: CC0-1.0 | Litefastica（Ryan100C） |
| `resourcepacks/§cCozyUI§b  §7v1.11 §0.zip` | License: GPL-3.0-only | CozyUI+ v1.11（Fogg05）改版 |
| `mods/TSLmod-0.3.1-26.3.jar` | Special permission | TSL 服务器（TSL Server，https://zenoxs.cn/files）**无偿分发**的官方客户端模组，无独立仓库、无许可声明 |
| `mods/yuisync-0.1.6-26.3.jar` | License: Apache-2.0 | 仓库 https://github.com/Cherry7593/YuiSync 的 LICENSE 为 Apache-2.0（作者 Chryui / Cherry7593）；jar 内 fabric.mod.json 的 license 字段仍是 All-Rights-Reserved（构建残留） |

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| 1.0.0 | 2026-12-22 | 首个版本：449,478,043 B（≈428.7 MiB）；111 模组 / config 160 / 材质包 8 / 光影 5 / `options.txt`；去除 cherry 配置残留、玩家个人数据（oleda 路径点、设备密钥等） |
| 1.0.1 | 2026-12-22 | 修复 titlechanger 启动设置窗口图标时的原生崩溃（`ImageUtils.setWindowIcon` 错用 SDL_Surface.close → jemalloc free SDL 内存）：改主线程 + `SDL_DestroySurface` + 释放 STB 像素缓冲；449,477,377 B |
| 1.0.2 | 2026-12-24 | 打包最新版 XPlus KeyHints 配置（按本包真实按键重写：61 条提示 / 6 页，新增 TSLmod、Oleda 介绍等）；其余同 1.0.1；449,477,777 B |
| 1.0.3 | 2026-12-28 | 去掉物理掉落物模组 ItemPhysicLite（`ItemPhysicLite_FABRIC_v1.6.13_mc26.3.jar`）与 carpet 配置文件（`config/carpet/default_carpet.conf`、`config/itemphysiclite-client.json`）；110 模组 / config 157；449,451,765 B |
| 1.0.4 | 2026-12-29 | 投影打印机换为 EMT+261223 并打补丁（去掉 `MixinBlockModelRendererSchematic` 注入参数里多余的 `boolean`，对齐 Litematica 0.29.2 的 5 参 `shouldRenderModelSide`），修复原理图方块不渲染的问题；其余同 1.0.3；449,556,850 B |
| 1.0.5 | 2026-12-29 | 轻量版物品物理掉落（ItemPhysicLite）加回包内（`mods/ItemPhysicLite_FABRIC_v1.6.13_mc26.3.jar` + `config/itemphysiclite-client.json`）；其余同 1.0.4；111 模组 / config 158；449,582,560 B |
| 1.0.6 | 2026-12-29 | ① Modrinth 审核适配：ClickThrough Plus / Fzzy Config / Peek / Photon 四个外部文件移出 `overrides/`，改由 `modrinth.index.json` 的 `files[]` 引用 Modrinth CDN（sha1/sha512 与站内版本一致）；② TSLmod 0.2.8 → **0.3.1**（内嵌 chord 0.8.1 / mcedia 1.3.4 / tobyscamera 0.2.15 / yuimorph / yuiroad），移除独立 `chord-fabric-0.8.1.jar`、`mcedia-mtv-allinone-versionpack-1.4.9.jar`、`tobyscamera-0.2.14+build.29+mc26.3.jar`、`TSLmod-0.2.8-26.3.jar`；总模组 111→108、overrides 模组 108→105、光影 5→4；409,598,775 B |
| 1.0.7 | 2026-12-29 | ① `mods/` 92 个 / `resourcepacks/` 5 个 / `shaderpacks/` 4 个与 Modrinth 站内版本 sha1 逐字节一致的文件全部移出 `overrides/`，改由 `files[]` 指向 Modrinth CDN（连同 1.0.6 的 4 条共 106 条：96 模组 + 5 材质包 + 5 光影）；② `autoreconnectrf` 换为官方站内文件（仅 MANIFEST 时间戳不同）走 `files[]`；③ 去掉与 `FA+Player-vJE.zip` 逐字节相同的重复材质包 `[眨眼补丁]FA+Player-vJE.zip`；④ `overrides/` 剩 12 模组 + 2 材质包 + config 158 + `options.txt`（14 个外部文件另见 Permissions 申报表）；95,931,699 B |
| 1.0.8 | 2026-12-29 | 移除未声明许可的 `resourcepacks/FA+Player-vJE.zip`（overrides 剩 13 个外部文件：12 mods + 1 材质包）；`yuisync` 按仓库 Apache-2.0、`TSLmod` 按服务器无偿分发申报；材质包 7 → 6；95,918,050 B |
| 1.0.9 | 2027-01-02 | Oleda-Versionpack 1.13.138-lite → **1.13.151-lite**（`overrides/mods/Oleda-Versionpack-1.13.151-lite.jar`，7,051,598 B）；其余同 1.0.8；95,977,639 B |
