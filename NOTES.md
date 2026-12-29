# 构建备注

- 实例源：`versions\Azusa-26.3-lite`（Minecraft 26.3 / Fabric 0.20.1）
- 打包：`D:\1sd_dt\packs\_tmp\build_mrpack_lite.py` → `_tmp\mrpack-lite\Azusa-26.3-lite-1.0.1.mrpack`
- overrides：`mods/` 111（仅 `.jar`，不含 `.disabled`）、`config/` 159、`resourcepacks/` 8、`shaderpacks/` 5、`options.txt`
- 打包时从 config 剔除的玩家个人数据：`config/oleda/`（127 MB waypoints.bin + device.key + 遥测）、`config/tslmod/beacon-terrain-cache/`、`config/xplus_keyhint/seen_players.json`、`config/roughlyenoughitems/hints.json`（含 UUID）、`config/voicechat/username-cache.json`、`config/resourceful-config-web.json`；`config/instance_mover.json` 的 `firstRunDone` 置 false；litematica / tweakermore 的绝对路径置空
- 配置里 cherry → azusa：xaero 小地图 3 个 cherry 残留文件删除（azusa 已存在且 current_profile=azusa）；world-map 的 cherry.cfg 改名为 azusa.cfg 且 profile_name/注释改 azusa、client.cfg 的 current_profile=azusa
- 保留的 cherry：minecraft 原生物品名（cherry_boat / cherry_chest_boat / cherry_leaves）
- mrpack sha256 `c086c230be5d73ce3a208b9f2ca4d626195117a52a3f459b37e45a0858861b05`，449,477,377 B
- 1.0.1：更新 titlechanger 为 2.4.0-azusa2（ImageUtils.setWindowIcon 修正：主线程 execute + SDL_DestroySurface + stbi_image_free）
- 1.0.2：以 1.0.1 mrpack 为底，仅替换 `overrides/config/xplus_keyhint/{tutorial.json,lang/zh_cn.json,lang/en_us.json}` 为新版（61 条提示 / 6 页）；脚本 `_tmp\build_mrpack_lite_v102.py`；mrpack sha256 `63990c1c7e8eb2b32e1d56633a7058e313e04172ed0093f46c7e5197c7bbee6b`，449,477,777 B
- 1.0.3：以 1.0.2 mrpack 为底，删除 `overrides/mods/ItemPhysicLite_FABRIC_v1.6.13_mc26.3.jar`、`overrides/config/itemphysiclite-client.json`、`overrides/config/carpet/default_carpet.conf`；脚本 `_tmp\build_mrpack_lite_v103.py`；mods 110 / config 157；mrpack sha256 `50ff17f147778e01b424645ea417bb2ea53581573a8a4cdd444afe1104c5d4f3`，449,451,765 B

- 1.0.4：以 1.0.3 mrpack 为底，仅替换 `overrides/mods/[投影打印机]litematica-printer-EMT.jar` 为补丁版（原 EMT+261223 的 26.3 子 jar 里 `MixinBlockModelRendererSchematic.printer$renderFaceIfNeighborHidden` 参数多一个 `boolean`，与 litematica 0.29.2 的 5 参 `shouldRenderModelSide` 不匹配 → `InvalidInjectionException`；ASM 去掉 `Z`、字节码槽位 5→4 / 6→5、maxLocals-1 重打）；脚本 `_tmp\build_mrpack_lite_v104.py`；mrpack sha256 `f2b82dcb0122937ee45d762f150fa4290eac37cba6a703e0192f6d74c0a6a3ee`，449,556,850 B
- 1.0.5：以 1.0.4 mrpack 为底，从 1.0.2 zip 取回 `overrides/mods/ItemPhysicLite_FABRIC_v1.6.13_mc26.3.jar`(28095B sha256 7efaf610…) 与 `overrides/config/itemphysiclite-client.json`(332B sha256 c049665d…)；脚本 `_tmp\build_mrpack_lite_v105.py`；mrpack sha256 `c417e197d3cd00d54e626eacae89cdb7b81537a88b6c1eea8c9ab2e81a2c219b`，449,582,560 B；mods 111 / config 158
