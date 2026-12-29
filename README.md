# Azusa-26.3-lite

> Azusa 的 Minecraft **26.3 / Fabric 0.20.1** 轻量客户端整合包。全部模组内置、离线可装。
>
> 111 个模组 · 158 个配置文件 · 8 个材质包 · 5 个光影 · 1 个 `options.txt`

从 Azusa 26.3 主线包精简而来：保留完整的优化 / 体验模组，按实际按键环境重写了提示与键位配置，去掉了玩家个人数据。

---

## 包内容

- **111 个模组**，全部内置在 `overrides/mods/`（`files: []`，零 CDN 下载项，装完即玩）
- `config/` 158 个文件、`resourcepacks/` 8 个、`shaderpacks/` 5 个、`options.txt`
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

1. 在 [Releases](https://github.com/sd-dt/Azusa-26.3-lite/releases/latest) 下载 **`Azusa-26.3-lite-1.0.5.mrpack`**（449,582,560 B ≈ 428.8 MiB，完全离线完整包）。
2. Prism Launcher / MultiMC：直接「导入整合包」；PCL2：把 `.mrpack` 拖进 PCL 窗口，或用「安装整合包 → 从本地文件」；Axolotl / Modrinth App：`整合包 → 从文件安装`。
3. 启动即玩。材质包 / 光影已在 `options.txt` 里默认启用，模组全部就位，不需要再联网。
4. 首次进入时，实例酱的搬家服务（instance-mover）会询问是否从其它版本目录迁移游戏数据，按需选即可。

## 目录说明

| 文件 | 说明 |
|---|---|
| `modrinth.index.json` | Modrinth 格式清单（`files: []`，零 CDN 下载项） |
| Release 附件 | `v1.0.5` 完整包（`overrides/` 含 111 个模组 + config 158 + 材质包 8 + 光影 5 + `options.txt`） |

## 已知限制

- 26.3 的 Sodium 家族版本互相有 `breaks` 声明：Sodium 0.9.4 与 Iris 1.12.3 同 Voxy 0.2.20/0.2.21 不可共存，本包固定使用 Sodium 0.9.2 + Iris 1.11.7 + Voxy 0.2.20-beta + Chunks Fade In 3.0.29 的组合；更新这些模组前请先核对 `breaks` 声明。
- `titlechanger 2.4.0-azusa2`、`mcedia 1.4.9` 与 `litematica-printer-EMT（EMT+261223）` 是打过补丁的 jar，Modrinth 上没有对应版本。
- `worldplaytime` 与 `titletweaks` 沿用 26.2 构建（Modrinth 暂无 26.3 构建），可正常加载。

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| 1.0.0 | 2026-12-22 | 首个版本：449,478,043 B（≈428.7 MiB）；111 模组 / config 160 / 材质包 8 / 光影 5 / `options.txt`；去除 cherry 配置残留、玩家个人数据（oleda 路径点、设备密钥等） |
| 1.0.1 | 2026-12-22 | 修复 titlechanger 启动设置窗口图标时的原生崩溃（`ImageUtils.setWindowIcon` 错用 SDL_Surface.close → jemalloc free SDL 内存）：改主线程 + `SDL_DestroySurface` + 释放 STB 像素缓冲；449,477,377 B |
| 1.0.2 | 2026-12-24 | 打包最新版 XPlus KeyHints 配置（按本包真实按键重写：61 条提示 / 6 页，新增 TSLmod、Oleda 介绍等）；其余同 1.0.1；449,477,777 B |
| 1.0.3 | 2026-12-28 | 去掉物理掉落物模组 ItemPhysicLite（`ItemPhysicLite_FABRIC_v1.6.13_mc26.3.jar`）与 carpet 配置文件（`config/carpet/default_carpet.conf`、`config/itemphysiclite-client.json`）；110 模组 / config 157；449,451,765 B |
| 1.0.4 | 2026-12-29 | 投影打印机换为 EMT+261223 并打补丁（去掉 `MixinBlockModelRendererSchematic` 注入参数里多余的 `boolean`，对齐 Litematica 0.29.2 的 5 参 `shouldRenderModelSide`），修复原理图方块不渲染的问题；其余同 1.0.3；449,556,850 B |
| 1.0.5 | 2026-12-29 | 轻量版物品物理掉落（ItemPhysicLite）加回包内（`mods/ItemPhysicLite_FABRIC_v1.6.13_mc26.3.jar` + `config/itemphysiclite-client.json`）；其余同 1.0.4；111 模组 / config 158；449,582,560 B |
