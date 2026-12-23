---
title: "巨兽雕塑与变异款（chesspiece）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "17 款巨兽造型的重物雕塑，含装甲熊獾、晶体独眼巨鹿和附身座狼。对应草图经死亡结算、双子魔眼收尾或大霜鲨换鱼取得，交给陶轮后按台面材料制成大理石、石砖或月亮碎片雕塑。"
aliases: ["巨兽雕塑", "Boss 雕塑", "变异巨兽雕塑", "巨兽雕塑草图怎么获得", "蚁狮雕塑", "chesspiece_antlion", "chesspiece_antlion_builder", "chesspiece_antlion_marble", "chesspiece_antlion_moonglass", "chesspiece_antlion_stone", "熊獾雕塑", "chesspiece_bearger", "chesspiece_bearger_builder", "chesspiece_bearger_marble", "chesspiece_bearger_moonglass", "chesspiece_bearger_stone", "装甲熊獾雕塑", "chesspiece_bearger_mutated", "chesspiece_bearger_mutated_builder", "chesspiece_bearger_mutated_marble", "chesspiece_bearger_mutated_moonglass", "chesspiece_bearger_mutated_stone", "蜂王雕塑", "chesspiece_beequeen", "chesspiece_beequeen_builder", "chesspiece_beequeen_marble", "chesspiece_beequeen_moonglass", "chesspiece_beequeen_stone", "帝王蟹雕塑", "chesspiece_crabking", "chesspiece_crabking_builder", "chesspiece_crabking_marble", "chesspiece_crabking_moonglass", "chesspiece_crabking_stone", "独眼巨鹿雕塑", "chesspiece_deerclops", "chesspiece_deerclops_builder", "chesspiece_deerclops_marble", "chesspiece_deerclops_moonglass", "chesspiece_deerclops_stone", "晶体独眼巨鹿雕塑", "chesspiece_deerclops_mutated", "chesspiece_deerclops_mutated_builder", "chesspiece_deerclops_mutated_marble", "chesspiece_deerclops_mutated_moonglass", "chesspiece_deerclops_mutated_stone", "龙蝇雕塑", "chesspiece_dragonfly", "chesspiece_dragonfly_builder", "chesspiece_dragonfly_marble", "chesspiece_dragonfly_moonglass", "chesspiece_dragonfly_stone", "恐怖之眼雕塑", "chesspiece_eyeofterror", "chesspiece_eyeofterror_builder", "chesspiece_eyeofterror_marble", "chesspiece_eyeofterror_moonglass", "chesspiece_eyeofterror_stone", "克劳斯雕塑", "chesspiece_klaus", "chesspiece_klaus_builder", "chesspiece_klaus_marble", "chesspiece_klaus_moonglass", "chesspiece_klaus_stone", "邪天翁雕塑", "chesspiece_malbatross", "chesspiece_malbatross_builder", "chesspiece_malbatross_marble", "chesspiece_malbatross_moonglass", "chesspiece_malbatross_stone", "远古守护者雕塑", "chesspiece_minotaur", "chesspiece_minotaur_builder", "chesspiece_minotaur_marble", "chesspiece_minotaur_moonglass", "chesspiece_minotaur_stone", "麋鹿鹅雕塑", "chesspiece_moosegoose", "chesspiece_moosegoose_builder", "chesspiece_moosegoose_marble", "chesspiece_moosegoose_moonglass", "chesspiece_moosegoose_stone", "大霜鲨雕塑", "chesspiece_sharkboi", "chesspiece_sharkboi_builder", "chesspiece_sharkboi_marble", "chesspiece_sharkboi_moonglass", "chesspiece_sharkboi_stone", "毒菌蟾蜍雕塑", "chesspiece_toadstool", "chesspiece_toadstool_builder", "chesspiece_toadstool_marble", "chesspiece_toadstool_moonglass", "chesspiece_toadstool_stone", "双子魔眼雕塑", "chesspiece_twinsofterror", "chesspiece_twinsofterror_builder", "chesspiece_twinsofterror_marble", "chesspiece_twinsofterror_moonglass", "chesspiece_twinsofterror_stone", "附身座狼雕塑", "chesspiece_warg_mutated", "chesspiece_warg_mutated_builder", "chesspiece_warg_mutated_marble", "chesspiece_warg_mutated_moonglass", "chesspiece_warg_mutated_stone"]
tags: [prefab, item, equipment, recipe, loot]
dst_build: "steam-buildid:27519578"
sources:
  - prefabs/chesspieces.lua
  - prefabs/sketch.lua
  - prefabs/sculptingtable.lua
  - prefabs/antlion.lua
  - prefabs/bearger.lua
  - prefabs/beequeen.lua
  - prefabs/crabking.lua
  - prefabs/deerclops.lua
  - prefabs/dragonfly.lua
  - prefabs/eyeofterror.lua
  - prefabs/klaus.lua
  - prefabs/klaus_sack.lua
  - prefabs/malbatross.lua
  - prefabs/minotaur.lua
  - prefabs/moose.lua
  - prefabs/sharkboi.lua
  - prefabs/toadstool.lua
  - prefabs/warg.lua
  - components/builder.lua
  - components/chessunlocks.lua
  - components/craftingstation.lua
  - components/health.lua
  - components/klaussackloot.lua
  - components/lootdropper.lua
  - components/lunarriftmutationsmanager.lua
  - stategraphs/SGantlion_angry.lua
  - stategraphs/SGbearger.lua
  - stategraphs/SGbeequeen.lua
  - stategraphs/SGcrabking.lua
  - stategraphs/SGdeerclops.lua
  - stategraphs/SGdragonfly.lua
  - stategraphs/SGeyeofterror.lua
  - stategraphs/SGklaus.lua
  - stategraphs/SGmalbatross.lua
  - stategraphs/SGminotaur.lua
  - stategraphs/SGmoose.lua
  - stategraphs/SGsharkboi.lua
  - stategraphs/SGtoadstool.lua
  - stategraphs/SGwarg.lua
  - stategraphs/commonstates.lua
  - entityscript.lua
  - recipes.lua
  - tuning.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 巨兽雕塑与变异款（chesspiece）

## 快速判断

- **制作雕塑。** 把该造型的草图交给要使用的陶轮，再用已收录的配方制作。陶轮台面放大理石、石砖或月亮碎片来选成品材质。配方、存读档和中转器的失败与后备分支见 [[reference/prefabs/chesspiece-sculptures#共享雕刻工厂]]。[交图](../../../raw/current/scripts/prefabs/sculptingtable.lua#L17-L31) [按台面材质结算](../../../raw/current/scripts/prefabs/sculptingtable.lua#L215-L225)
- **找草图。** 熊獾和独眼巨鹿各有普通与变异表。双子魔眼由协调器收尾时分配。大霜鲨只在首次结算 2 件换靴档时发草图，换帽不补发。共享表 `1.00` 保证进入基础清单，落地另看死亡结算与释放条件。[熊獾两表](../../../raw/current/scripts/prefabs/bearger.lua#L76-L99) [独眼巨鹿两表](../../../raw/current/scripts/prefabs/deerclops.lua#L329-L354) [双子补表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L722-L730) [大霜鲨收鱼与分档](../../../raw/current/scripts/prefabs/sharkboi.lua#L296-L325) [重鱼阈值](../../../raw/current/scripts/tuning.lua#L337) [大霜鲨特礼](../../../raw/current/scripts/prefabs/sharkboi.lua#L378-L402) [死亡掉落分流](../../../raw/current/scripts/entityscript.lua#L2189-L2200)
- **搬运与锤击。** 成品是可在身体槽搬运的重物。本组 17 款的 `gymweight` 均为 `4`，造型表的 `moonevent` 均为 `false`，没有主教等棋型的原版月相活化入口。非月亮碎片实例的共用咆哮监听见下文。[造型配置](../../../raw/current/scripts/prefabs/chesspieces.lua#L16-L57) [职责与标签](../../../raw/current/scripts/prefabs/chesspieces.lua#L295-L315) [搬运与锤击组件](../../../raw/current/scripts/prefabs/chesspieces.lua#L331-L344)

## 注册与构造

`PIECES` 每个造型注册本名、中转器和三种材质。`steam-buildid:27519578` 追加 [wintersfeastbug](../../../raw/current/scripts/prefabs/chesspieces.lua#L70) 和[对应草图](../../../raw/current/scripts/prefabs/sketch.lua#L57)，全表 52 款。本组仍为 17 款、85 个注册，本轮按源码静态复核。[材质表](../../../raw/current/scripts/prefabs/chesspieces.lua#L76-L82) [成品注册](../../../raw/current/scripts/prefabs/chesspieces.lua#L370-L383) [中转注册](../../../raw/current/scripts/prefabs/chesspieces.lua#L400-L425) [返回循环](../../../raw/current/scripts/prefabs/chesspieces.lua#L429-L438)

公共端建重物物理、网络和造型，主模拟接搬运与锤击。显式材质注册名带后缀，实例 `prefab` 和 `STRINGS.NAMES` 仍用本名。`_builder` 是非联网、不可存档的中转实体，主模拟设置 `OnBuiltFn`，其配方文案单独用 `_BUILDER` 名称键。构造与结算细节见 [[reference/prefabs/chesspiece-sculptures#共享雕刻工厂]]。[成品公共端](../../../raw/current/scripts/prefabs/chesspieces.lua#L287-L320) [命名实现](../../../raw/current/scripts/entityscript.lua#L840-L844) [主模拟与材质初始化](../../../raw/current/scripts/prefabs/chesspieces.lua#L326-L377) [中转构造](../../../raw/current/scripts/prefabs/chesspieces.lua#L400-L425)

| 简中名 | 本名与中转注册 | 三个显式材质注册 | 造型与名称键 |
|---|---|---|---|
| 蚁狮雕塑 | `chesspiece_antlion`、`chesspiece_antlion_builder` | `chesspiece_antlion_marble`、`chesspiece_antlion_moonglass`、`chesspiece_antlion_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L44) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343625-L343632) |
| 熊獾雕塑 | `chesspiece_bearger`、`chesspiece_bearger_builder` | `chesspiece_bearger_marble`、`chesspiece_bearger_moonglass`、`chesspiece_bearger_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L17) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343650-L343657) |
| 装甲熊獾雕塑 | `chesspiece_bearger_mutated`、`chesspiece_bearger_mutated_builder` | `chesspiece_bearger_mutated_marble`、`chesspiece_bearger_mutated_moonglass`、`chesspiece_bearger_mutated_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L55) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343660-L343667) |
| 蜂王雕塑 | `chesspiece_beequeen`、`chesspiece_beequeen_builder` | `chesspiece_beequeen_marble`、`chesspiece_beequeen_moonglass`、`chesspiece_beequeen_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L43) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343690-L343697) |
| 帝王蟹雕塑 | `chesspiece_crabking`、`chesspiece_crabking_builder` | `chesspiece_crabking_marble`、`chesspiece_crabking_moonglass`、`chesspiece_crabking_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L38) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343800-L343807) |
| 独眼巨鹿雕塑 | `chesspiece_deerclops`、`chesspiece_deerclops_builder` | `chesspiece_deerclops_marble`、`chesspiece_deerclops_moonglass`、`chesspiece_deerclops_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L16) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343845-L343852) |
| 晶体独眼巨鹿雕塑 | `chesspiece_deerclops_mutated`、`chesspiece_deerclops_mutated_builder` | `chesspiece_deerclops_mutated_marble`、`chesspiece_deerclops_mutated_moonglass`、`chesspiece_deerclops_mutated_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L53) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343855-L343862) |
| 龙蝇雕塑 | `chesspiece_dragonfly`、`chesspiece_dragonfly_builder` | `chesspiece_dragonfly_marble`、`chesspiece_dragonfly_moonglass`、`chesspiece_dragonfly_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L30) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343870-L343877) |
| 恐怖之眼雕塑 | `chesspiece_eyeofterror`、`chesspiece_eyeofterror_builder` | `chesspiece_eyeofterror_marble`、`chesspiece_eyeofterror_moonglass`、`chesspiece_eyeofterror_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L47) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343880-L343887) |
| 克劳斯雕塑 | `chesspiece_klaus`、`chesspiece_klaus_builder` | `chesspiece_klaus_marble`、`chesspiece_klaus_moonglass`、`chesspiece_klaus_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L42) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343940-L343947) |
| 邪天翁雕塑 | `chesspiece_malbatross`、`chesspiece_malbatross_builder` | `chesspiece_malbatross_marble`、`chesspiece_malbatross_moonglass`、`chesspiece_malbatross_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L39) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343960-L343967) |
| 远古守护者雕塑 | `chesspiece_minotaur`、`chesspiece_minotaur_builder` | `chesspiece_minotaur_marble`、`chesspiece_minotaur_moonglass`、`chesspiece_minotaur_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L45) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343990-L343997) |
| 麋鹿鹅雕塑 | `chesspiece_moosegoose`、`chesspiece_moosegoose_builder` | `chesspiece_moosegoose_marble`、`chesspiece_moosegoose_moonglass`、`chesspiece_moosegoose_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L18-L29) [普通、替代及配方译名](../../../raw/current/scripts/languages/chinese_s.po#L344015-L344027) |
| 大霜鲨雕塑 | `chesspiece_sharkboi`、`chesspiece_sharkboi_builder` | `chesspiece_sharkboi_marble`、`chesspiece_sharkboi_moonglass`、`chesspiece_sharkboi_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L57) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344085-L344092) |
| 毒菌蟾蜍雕塑 | `chesspiece_toadstool`、`chesspiece_toadstool_builder` | `chesspiece_toadstool_marble`、`chesspiece_toadstool_moonglass`、`chesspiece_toadstool_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L40) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344125-L344132) |
| 双子魔眼雕塑 | `chesspiece_twinsofterror`、`chesspiece_twinsofterror_builder` | `chesspiece_twinsofterror_marble`、`chesspiece_twinsofterror_moonglass`、`chesspiece_twinsofterror_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L48) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344135-L344142) |
| 附身座狼雕塑 | `chesspiece_warg_mutated`、`chesspiece_warg_mutated_builder` | `chesspiece_warg_mutated_marble`、`chesspiece_warg_mutated_moonglass`、`chesspiece_warg_mutated_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L54) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344190-L344197) |

麋鹿鹅造型的成品在公共端用 `_altname` 同步名称分支，由主模拟初建和每隔 5 秒重抽。回调可改从 `_ALT` 键取英文 `Goose Figure`，默认英文键为 `Moose Figure`。简中两键同译「麋鹿鹅雕塑」，所以切换时简中基础名称一致。[随机取值](../../../raw/current/scripts/prefabs/chesspieces.lua#L1-L3) [同步变量与造型回调](../../../raw/current/scripts/prefabs/chesspieces.lua#L18-L29) [名称优先级](../../../raw/current/scripts/entityscript.lua#L687-L692) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344015-L344027)

## 草图获取与配方解锁

本页每个 `chesspiece_<造型>` 对应一张同键 `_sketch`，草图映射到同键 `_builder`。草图工厂按 `_BUILDER` 的简中名套用「{item}草图」，交图时陶轮记下草图／配方这一对键，同台重复交会被拒收。草图实体与交图、回收细节见 [[reference/prefabs/sketches#获取入口]] 和 [[reference/prefabs/sculptingtable#草图材料与塑像结算]]。[逐键映射](../../../raw/current/scripts/prefabs/sketch.lua#L14-L44) [读取两键](../../../raw/current/scripts/prefabs/sketch.lua#L97-L103) [草图生成名](../../../raw/current/scripts/prefabs/sketch.lua#L159-L175) [草图简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352240-L352242) [接收](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L31) [同台检查](../../../raw/current/scripts/prefabs/sculptingtable.lua#L129-L144)

本组 17 条 `_builder` 配方均为 `TECH.LOST`、`nounlock`，需要 `SCULPTING` 门槛 2 和 `rocks` ×2。交图后建造者从当前启用的陶轮取得已知配方。[雕塑配方](../../../raw/current/scripts/recipes.lua#L888-L918) [陶轮学习](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L24) [读取当前台子的配方](../../../raw/current/scripts/components/builder.lua#L267-L302) [已知配方判定](../../../raw/current/scripts/components/builder.lua#L883-L887)

按 17 个造型键定向查 `recipes.lua`，没有本组的 `_sketch` 草图制作配方。可制作的 `chesspiece_claywarg_sketch` 解锁黏土座狼配方。附身座狼配方用其自己的 `chesspiece_warg_mutated_sketch` 解锁。陶轮按台保留已学记录，原版交图未设置制作次数上限，后续制作仍可使用这条记录。`chessunlocks` 的世界供给锁表也未列本组造型。[本组草图键](../../../raw/current/scripts/prefabs/sketch.lua#L8-L44) [黏土座狼草图配方](../../../raw/current/scripts/recipes.lua#L1182-L1183) [附身座狼键](../../../raw/current/scripts/prefabs/sketch.lua#L39-L44) [学习与上限初值](../../../raw/current/scripts/components/craftingstation.lua#L1-L14) [按有无上限结算](../../../raw/current/scripts/components/craftingstation.lua#L40-L55) [世界供给锁表](../../../raw/current/scripts/components/chessunlocks.lua#L13-L21)

### 常规死亡清单

下表每条共享表的草图项都是 `1.00`。`GenerateLoot` 对该值直接入表，死亡状态须先走到 `DropDeathLoot`。该方法在直落时调用 `DropLoot`，符合留尸分支时先暂存清单供尸体结算。若休眠使留尸宿主在延后结算前切入尸体态，该死亡帧可能落空。`DropLoot` 的燃烧转换也发生在出物时。下表的固定一张以生成基础清单为准。[清单生成](../../../raw/current/scripts/components/lootdropper.lua#L213-L226) [直落与暂存](../../../raw/current/scripts/entityscript.lua#L2189-L2200) [休眠与留尸](../../../raw/current/scripts/components/health.lua#L561-L563) [休眠切入门禁](../../../raw/current/scripts/components/health.lua#L584-L609) [燃烧转换](../../../raw/current/scripts/components/lootdropper.lua#L414-L445)

| 草图注册 | 触发与适用宿主 | 掉落表 → 绑定 → 提交 |
|---|---|---|
| `chesspiece_antlion_sketch` | [[reference/prefabs/antlion|蚁狮]]战斗图死亡第 42 帧，要求仍可存档。 | [表](../../../raw/current/scripts/prefabs/antlion.lua#L37-L44) [绑定](../../../raw/current/scripts/prefabs/antlion.lua#L473-L480) [提交](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L252-L260) |
| `chesspiece_bearger_sketch` | 普通[[reference/prefabs/bearger|熊獾]]进入死亡动画后第 48 帧。 | [表](../../../raw/current/scripts/prefabs/bearger.lua#L76-L88) [绑定](../../../raw/current/scripts/prefabs/bearger.lua#L581) [提交](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1561-L1565) |
| `chesspiece_beequeen_sketch` | [[reference/prefabs/beequeen|蜂王]]死亡状态执行战利品帧，要求仍可存档。 | [表](../../../raw/current/scripts/prefabs/beequeen.lua#L24-L43) [绑定](../../../raw/current/scripts/prefabs/beequeen.lua#L411-L412) [提交](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L395-L402) |
| `chesspiece_crabking_sketch` | [[reference/prefabs/crabking|帝王蟹]]进入公共 `death` 时提交草图。第 26 帧另抛卷轴，随后才查珍珠。 | [表](../../../raw/current/scripts/prefabs/crabking.lua#L82-L91) [绑定](../../../raw/current/scripts/prefabs/crabking.lua#L1713-L1715) [时间线](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L840-L851) [提交](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) |
| `chesspiece_deerclops_sketch` | 普通[[reference/prefabs/deerclops|独眼巨鹿]]进入 `death` 时。 | [表](../../../raw/current/scripts/prefabs/deerclops.lua#L329-L341) [绑定](../../../raw/current/scripts/prefabs/deerclops.lua#L505-L511) [提交](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L765-L776) |
| `chesspiece_dragonfly_sketch` | [[reference/prefabs/dragonfly|龙蝇]]死亡第 29 帧，要求仍可存档。 | [表](../../../raw/current/scripts/prefabs/dragonfly.lua#L38-L45) [绑定](../../../raw/current/scripts/prefabs/dragonfly.lua#L562) [提交](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L864-L869) |
| `chesspiece_eyeofterror_sketch` | 单体[[reference/prefabs/eyeofterror|恐怖之眼]]死亡第 36 帧，要求仍可存档。 | [表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L461-L474) [宿主与绑定](../../../raw/current/scripts/prefabs/eyeofterror.lua#L521-L524) [共用绑定](../../../raw/current/scripts/prefabs/eyeofterror.lua#L385-L387) [提交](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L967-L979) |
| `chesspiece_malbatross_sketch` | [[reference/prefabs/malbatross|邪天翁]]常规死亡时，位于视觉地面、有当前平台或 `IsOnOcean()` 为假，任一成立便走公共 `death`，入态时提交。其余开放海面走 `death_ocean`，第 42 帧提交。 | [表](../../../raw/current/scripts/prefabs/malbatross.lua#L396-L412) [绑定](../../../raw/current/scripts/prefabs/malbatross.lua#L509-L510) [地面条件](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L78-L80) [死亡状态选择](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L111-L118) [公共状态安装](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L789-L810) [入态提交](../../../raw/current/scripts/stategraphs/commonstates.lua#L1450-L1456) [海上提交](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L502-L507) |
| `chesspiece_minotaur_sketch` | [[reference/prefabs/minotaur|远古守护者]]入死亡态先交本体清单，另起奖励箱生成器。 | [表](../../../raw/current/scripts/prefabs/minotaur.lua#L49-L62) [绑定](../../../raw/current/scripts/prefabs/minotaur.lua#L569-L570) [清单与箱子两路](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L341-L354) |
| `chesspiece_moosegoose_sketch` | 成体[[reference/prefabs/moose|麋鹿鹅]]是 `moose`，进入公共 `death` 时。 | [表](../../../raw/current/scripts/prefabs/moose.lua#L26-L42) [绑定](../../../raw/current/scripts/prefabs/moose.lua#L227-L228) [安装](../../../raw/current/scripts/stategraphs/SGmoose.lua#L505-L510) [提交](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) |
| `chesspiece_toadstool_sketch` | [[reference/prefabs/toadstool|毒菌蟾蜍与悲惨的毒菌蟾蜍]]共用同一张草图，两型各自的表均有一条。死亡状态执行战利品帧时要求仍可存档。 | [普通表](../../../raw/current/scripts/prefabs/toadstool.lua#L88-L98) [悲惨表](../../../raw/current/scripts/prefabs/toadstool.lua#L113-L124) [普通绑定](../../../raw/current/scripts/prefabs/toadstool.lua#L1006-L1008) [悲惨绑定](../../../raw/current/scripts/prefabs/toadstool.lua#L1035) [提交](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L461-L467) |

### 月亮变异款

三个变异宿主独立注册，生成清单时才通过 `lootsetupfn` 选中各自的共享表。草图始终随各自 `1.00` 表项进入该清单。变异种在当前击杀表中首次登记时推进世界进度，`wagboss_tracker` 门禁控制额外核化液，草图项没有这两道门禁。普通熊獾和独眼巨鹿各只填自己的草图，普通座狼表无附身座狼草图。[先跑清单回调](../../../raw/current/scripts/components/lootdropper.lua#L186-L191) [首次击败记录](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L75-L89) [普通座狼表](../../../raw/current/scripts/prefabs/warg.lua#L96-L108)

| 草图注册 | 实际宿主与提交 | 表项与回调 |
|---|---|---|
| `chesspiece_bearger_mutated_sketch` | `mutatedbearger`，装甲熊獾。仍走死亡动画第 48 帧。[注册](../../../raw/current/scripts/prefabs/bearger.lua#L845-L846) [提交](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1561-L1565) | [变异表](../../../raw/current/scripts/prefabs/bearger.lua#L90-L99) [回调内容](../../../raw/current/scripts/prefabs/bearger.lua#L754-L756) [安装](../../../raw/current/scripts/prefabs/bearger.lua#L828) |
| `chesspiece_deerclops_mutated_sketch` | `mutateddeerclops`，晶体独眼巨鹿。进入 `death` 时。[注册](../../../raw/current/scripts/prefabs/deerclops.lua#L710-L711) [提交](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L765-L776) | [变异表](../../../raw/current/scripts/prefabs/deerclops.lua#L343-L354) [回调内容](../../../raw/current/scripts/prefabs/deerclops.lua#L651-L654) [安装](../../../raw/current/scripts/prefabs/deerclops.lua#L689) |
| `chesspiece_warg_mutated_sketch` | `mutatedwarg`，[[reference/prefabs/mutatedwarg|附身座狼]]。进入 `death` 时。旧档 [looted](../../../raw/current/scripts/prefabs/warg.lua#L453-L462) 缺失或为假时归 `nil`，真值仍设死亡掉落等级 1。[宿主参数](../../../raw/current/scripts/prefabs/warg.lua#L1105-L1112) [提交](../../../raw/current/scripts/stategraphs/SGwarg.lua#L369-L375) | [变异表](../../../raw/current/scripts/prefabs/warg.lua#L143-L160) [回调内容](../../../raw/current/scripts/prefabs/warg.lua#L778-L781) [普通与变异接线](../../../raw/current/scripts/prefabs/warg.lua#L949-L956) |

### 克劳斯与双子魔眼的战斗收尾

- **克劳斯雕塑草图 `chesspiece_klaus_sketch`。** [[reference/prefabs/klaus|克劳斯]]自身的 `SetLoot` 清单固定含一张。死亡第 27 帧须已脱链且 `persists` 仍为真，才抛真钥匙并提交本体清单。首次未脱链时会走复活分支。[[reference/prefabs/klaus_sack|赃物袋]]用真钥开启时另读世界包裹表，巨兽池变动不影响本体草图。[固定表](../../../raw/current/scripts/prefabs/klaus.lua#L23-L28) [绑定](../../../raw/current/scripts/prefabs/klaus.lua#L550-L555) [终死门禁与复活](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L327) [开袋](../../../raw/current/scripts/prefabs/klaus_sack.lua#L55-L68) [巨兽池表](../../../raw/current/scripts/components/klaussackloot.lua#L1-L34)、[随机包裹与输出](../../../raw/current/scripts/components/klaussackloot.lua#L82-L154)
- **双子魔眼雕塑草图 `chesspiece_twinsofterror_sketch`。** [[reference/prefabs/eyeofterror#死亡清场与掉落|双子的协调器]]在成员的死亡事件检查两个跟踪位置是否都为空或已死。条件成立时，将草图和恐怖盾牌设进触发此次死亡的成员的额外固定表，保留该成员原有的共享表。成员在死亡第 36 帧且仍可存档才提交掉落。另一个位置仍有活体时，先死成员没有这笔额外表。读档重接时，若至少还追踪到一个死者且两个位置均无活体，会给 `t1 or t2` 恢复该表。[协调器补表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L688-L688) [死亡监听](../../../raw/current/scripts/prefabs/eyeofterror.lua#L722-L730) [固定表如何并入](../../../raw/current/scripts/components/lootdropper.lua#L26-L35) [两类表消费](../../../raw/current/scripts/components/lootdropper.lua#L213-L239) [提交帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L967-L979) [读档恢复](../../../raw/current/scripts/prefabs/eyeofterror.lua#L922-L944)
- 两只双子各自的共享表里，`chesspiece_eyeofterror_sketch` 行是注释。普通恐怖之眼草图由单体的 `eyeofterror` 表提供，双子草图由协调器分配。协调器死亡检查没有世界首杀记录门禁。[单眼表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L461-L474) [激光眼表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L545-L550) [魔焰眼表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L615-L621) [协调器条件](../../../raw/current/scripts/prefabs/eyeofterror.lua#L722-L730)

### 大霜鲨投降后的换鱼

`chesspiece_sharkboi_sketch` 来自[[reference/prefabs/sharkboi#投降换鱼与结算|大霜鲨]]的活体交易。常规战斗达到生命下限 1 后进入投降流程，收尾复判通过时安装 `trader`。工厂里的死亡掉落器安装处在注释中。[生命下限](../../../raw/current/scripts/prefabs/sharkboi.lua#L844-L847) [生命事件](../../../raw/current/scripts/components/health.lua#L566-L592) [安装商人](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2431-L2450) [掉落器注释](../../../raw/current/scripts/prefabs/sharkboi.lua#L826-L832)

有待发奖励时拒收。正库存要求 `oceanfish` 和 `weighable` 且绝对重量至少 150，重量比例达到 0.8 记 2 件，否则 1 件。`give` 第 12 帧仅数值 2 且 `sketchgiven == nil` 时另发草图并记标志，平时直抛，冬季盛宴装进 `gift`。五笔后若 `skaterhatgiven == nil`，重鱼只换帽，待发值为字符串 `SKATERHAT`。生命不高于下限才恢复交易字段，零和负库存可保留。[收鱼与分档](../../../raw/current/scripts/prefabs/sharkboi.lua#L296-L325) [2 件档定义](../../../raw/current/scripts/prefabs/sharkboi.lua#L38-L40) [重鱼阈值](../../../raw/current/scripts/tuning.lua#L337) [发礼时点](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L724-L740) [特礼与标志](../../../raw/current/scripts/prefabs/sharkboi.lua#L359-L407) [存读档](../../../raw/current/scripts/prefabs/sharkboi.lua#L597-L639)

## 关联机制导航

| 对象 | 与本组的关系 | 入口 |
|---|---|---|
| 重物、物品与工作组件 | 成品共用 `MakeHeavyObstaclePhysics`、`heavyobstaclephysics`、`inspectable`、`lootdropper`、`inventoryitem`、`equippable`、`workable`、`submersible`、`symbolswapdata`、`hauntable`。主模拟接搬运、锤击、沉底及材质掉落，成品的 `gymweight` 另供健身房读。 | [[reference/prefabs/chesspiece-sculptures#关联机制导航]] [共用装配](../../../raw/current/scripts/prefabs/chesspieces.lua#L295-L303) [主模拟](../../../raw/current/scripts/prefabs/chesspieces.lua#L323-L351) |
| `shadowchessroar` 与 `chess_moonevent` | 本组未获得 `chess_moonevent`、`event_trigger`、`nightmarecorruptable` 标签，也未安装该分支的月相及强制挣扎监听。非月亮碎片的工厂入口仍会监听咆哮，模组手动发此事件可写 `forcebreak`，后续会按造型键拼生物名。逐款目标是否有效不在本页保证范围。 | [[reference/prefabs/chesspiece-sculptures#月相咆哮与锤碎]] [标签门禁](../../../raw/current/scripts/prefabs/chesspieces.lua#L302-L309) [监听条件](../../../raw/current/scripts/prefabs/chesspieces.lua#L356-L368) [回调](../../../raw/current/scripts/prefabs/chesspieces.lua#L225-L228) [拼名和生成](../../../raw/current/scripts/prefabs/chesspieces.lua#L173-L195) |
| 造型资源与材质产物 | 成品共用 `chesspiece` 动画 bank，按本名与材质选择 build／物品栏图标。台面材料按 `_marble`、`_stone`、`_moonglass` 选择入口。 | [[reference/prefabs/chesspiece-sculptures#成品材质与存读档]] [资源声明与选取](../../../raw/current/scripts/prefabs/chesspieces.lua#L253-L278) [基础动画](../../../raw/current/scripts/prefabs/chesspieces.lua#L298-L300) [材料到入口](../../../raw/current/scripts/prefabs/sculptingtable.lua#L17-L20) [台面结算](../../../raw/current/scripts/prefabs/sculptingtable.lua#L215-L225) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。新增冬宴造型在本组之外，17 款、85 个注册及 17 张草图映射沿用。帝王蟹入死亡态提交草图，第 26 帧另抛卷轴。大霜鲨仅首次 2 件换靴给草图，换帽不补。仅静态核对，未实机测试。
- 整页基线为 Steam build `26474873`。在 `27075228` 定向核对雕塑、配方和草图译名及三种变异草图。瓦格斯塔夫移位后的[引用检查](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L104-L111)不参与草图入表。
- 源码审阅 2026-11-26，Steam build 26474873。核对分片 1 的 85 个注册、简中键、17 张关联草图的宿主与消费配方、死亡或交易的提交条件，以及本组对共享工厂的接入差异。
- 未覆盖动画资源内容、各首领完整的生成与战斗流程、各尸体完整的再处理过程及模组脚本强制咆哮的逐款结果。
- 游戏运行未执行。

返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]。
