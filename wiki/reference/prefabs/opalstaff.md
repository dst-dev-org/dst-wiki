---
title: "唤月者魔杖（opalstaff）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "唤月／冷星／极光法杖这一施法物品的 50 次地点召唤、月台转换来源，以及与极光实体和皮肤 build 的区分。"
aliases: ["opalstaff", "唤月者魔杖", "唤月", "冷星", "极光", "唤月法杖", "Moon Caller's Staff", "召唤极光", "moonstaff_chess", "moonstaff_crystal", "moonstaff_portal", "moonstaff_relic", "moonstaff_swamp"]
tags: [prefab, item, equipment, callback, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/staff.lua", "prefabs/staff_common.lua", "prefabs/stafflight.lua", "prefabs/moonbase.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "standardcomponents.lua", "tuning.lua", "entityscript.lua", "languages/chinese_s.po", "prefabskins.lua", "stategraphs/SGwilson.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 唤月者魔杖（opalstaff）

## 快速判断

- 职责与适用：这里是消耗次数、在地点生成 [[reference/prefabs/staffcoldlight|极光（staffcoldlight）]] 的法杖；“唤月、冷星、极光”按用户提供收录，不把物品与产物合成同一实体。[生成选择](../../../raw/current/scripts/prefabs/staff_common.lua#L804-L822)
- 优先使用：查法杖来源／次数／选点读本页；查照明、制冷与存续读产物页；通用施法与消耗流程复用 [[reference/prefabs/yellowstaff#施法与消耗应修改哪一层]]。
- 重要副作用：本工厂最大／初始次数 50，每次普通 createlight 消耗 1，并经持有者精神路径结算；耗尽移除物品。[工厂次数](../../../raw/current/scripts/prefabs/staff.lua#L283-L287)、[共用消耗](../../../raw/current/scripts/prefabs/staff_common.lua#L808-L821)、[耗尽](../../../raw/current/scripts/prefabs/staff.lua#L13-L16)
- 修改边界：与黄色法杖共享 commonfn 但 hasshadowlevel=false；opal_client 与主模拟 opal 分别配置选点和实际施法。没有给本法杖挂 heater 来提供制冷，制冷属于产物。[工厂](../../../raw/current/scripts/prefabs/staff.lua#L272-L298)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `opalstaff` | opal → commonfn("opal", …, true, false) → opal_client → 主模拟 opal 与 50 次 finiteuses | 普通／皮肤持握由 commonfn 处理；注册位于 staff.lua，非 opalstaff.lua。[共用构造](../../../raw/current/scripts/prefabs/staff.lua#L31-L113)、[月杖工厂](../../../raw/current/scripts/prefabs/staff.lua#L272-L298)、[注册](../../../raw/current/scripts/prefabs/staff.lua#L309) |

名称键 `STRINGS.NAMES.OPALSTAFF` 为“唤月者魔杖”／Moon Caller's Staff。[简中条目](../../../raw/current/scripts/languages/chinese_s.po#L348835-L348837)、[默认名称](../../../raw/current/scripts/entityscript.lua#L840-L844)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| finiteuses | 最大／初始 50；createlight 消耗一次，耗尽执行共用碎裂移除回调 | 主模拟；没有自动充能配置 | [[reference/components/finiteuses#关键接口]]；[初始化](../../../raw/current/scripts/prefabs/staff.lua#L74-L75)、[本体次数](../../../raw/current/scripts/prefabs/staff.lua#L286-L287)、[数值](../../../raw/current/scripts/tuning.lua#L211) |
| inspectable／inventoryitem／tradable／equippable | 共用物品、检视、交易、穿脱外观 | 主模拟；本分支未启用 shadowlevel | [[reference/components/inspectable#关键接口]]；[[reference/components/inventoryitem#关键接口]]；[[reference/components/tradable#关键接口]]；[[reference/components/equippable#关键接口]]；[共用挂载](../../../raw/current/scripts/prefabs/staff.lua#L77-L104)、[分支参数](../../../raw/current/scripts/prefabs/staff.lua#L272-L275) |
| floater／hauntable | commonfn 公共漂浮；主模拟作祟发射并加稀有召星反应 | 召星反应共用 createlight，按本体 prefab 选择冷星 | [[reference/components/floater#关键接口]]；[[reference/components/hauntable#按效果选工厂]]；[漂浮](../../../raw/current/scripts/prefabs/staff.lua#L58-L65)、[作祟调用](../../../raw/current/scripts/prefabs/staff.lua#L283-L284)、[追加反应](../../../raw/current/scripts/prefabs/staff_common.lua#L881-L895) |
| reticule／spellcaster | 手柄选点与主模拟地点施法，陆地点／水面均配置允许 | helper 位于 staff_common，reticule 不代替最终地点验证 | [[reference/components/reticule#关键接口]]；[[reference/components/spellcaster#关键接口]]；[选点](../../../raw/current/scripts/prefabs/staff_common.lua#L871-L879)、[效果绑定](../../../raw/current/scripts/prefabs/staff_common.lua#L881-L895) |
| 生成物：staffcoldlight | createlight 显式生成并放到 pos | 由本法杖 prefab 标识选中，不靠 skin_build 选中 | [[reference/prefabs/staffcoldlight]]；[实际创建](../../../raw/current/scripts/prefabs/staff_common.lua#L804-L806) |
| 来源：yellowstaff／moonbase | 月台转换分支移除原杖并生成 opalstaff，可携带 morph_skin／skin_id | 月台 Wiki 待建；本页不覆盖整场启动与防守 | [[reference/prefabs/yellowstaff#皮肤差异与转换对应]]；[转换](../../../raw/current/scripts/prefabs/moonbase.lua#L459-L489) |
| 关联 Prefab：staffs | 共用施法工厂（同文件 yellow／opal 两工厂）与效果实现 | —| [[reference/prefabs/staffs]] |
| 关联 Prefab：staffs-more | 法杖补充族，同族施法物品对照 | —| [[reference/prefabs/staffs-more]] |
| 资源／皮肤 | staffs／swap_staffs 资源，共用持握／音效皮肤初始化 | 皮肤标识和视觉 build 可不同 | [资源](../../../raw/current/scripts/prefabs/staff.lua#L1-L9)、[持握](../../../raw/current/scripts/prefabs/staff.lua#L85-L104)、[皮肤共用入口](../../../raw/current/scripts/prefabskin.lua#L3332-L3358) |

### 皮肤差异与 build 对应

Steam build `26797476` 中，`opalstaff` 的五个皮肤为 `moonstaff_chess`（主教月光魔杖）、`moonstaff_crystal`（棱镜唤月者魔杖）、`moonstaff_portal`（月亮魔杖）、`moonstaff_relic`（扭曲唤月者魔杖）、`moonstaff_swamp`（原始唤月者魔杖）。各项 `base_prefab` 均为 `opalstaff`，各自的 `build_name_override` 与 init 参数取同后缀的 `starstaff_*`。名称取 `STRINGS.SKIN_NAMES.<注册>`。见 [清单](../../../raw/current/scripts/prefabskins.lua#L1422-L1426)、[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8776-L8834)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L404780-L404802)。

月亮魔杖 `moonstaff_portal` 配置 `cast` 音效。共用 `caststaff_init_fn` 按实例皮肤名读取音效配置，因此即便使用 `starstaff_portal` build，通用玩家 `castspell` 状态仍按月杖的 `skin_castsound` 播放。`createlight` 按 `staff.prefab` 选 `staffcoldlight`。见 [配置](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8799-L8810)、[共用初始化](../../../raw/current/scripts/prefabskin.lua#L3349-L3358)、[字段写入](../../../raw/current/scripts/prefabskin.lua#L20-L43)、[状态的音效消费](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16293-L16314)、[生成选择](../../../raw/current/scripts/prefabs/staff_common.lua#L804-L806)。

## 典型接入

### 来源与唤星法杖的区别

两种物品都使用 createlight，唯 opalstaff 分支生成 staffcoldlight；当前最大次数分别是 20／50。月台在 mooncharge 完成且所示条件成立的分支将黄色法杖换为月杖，转换皮肤来自原杖 morph_skin；本页没有审校月相、启动、守卫和失败恢复等完整条件。[效果选择](../../../raw/current/scripts/prefabs/staff_common.lua#L804-L822)、[次数](../../../raw/current/scripts/tuning.lua#L208-L212)、[月台分支](../../../raw/current/scripts/prefabs/moonbase.lua#L459-L489)

### 查询冷星时先区分施法物品与产物

想改有限次数或精神消耗：复用 [[reference/prefabs/yellowstaff#施法与消耗应修改哪一层]]，再对照本工厂配置。想改极光持续时间、降温或精神光环：进入 [[reference/prefabs/staffcoldlight#制冷光环与存续时间]]，法杖皮肤和次数不直接替代产物组件。

## 常见陷阱与限制

- **误区：moonstaff_* 是实际 SpawnPrefab 的法杖名**：它们是皮肤标识；实际法杖注册名为 opalstaff，且视觉 build 可以用 starstaff_*。[定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8776-L8834)、[注册](../../../raw/current/scripts/prefabs/staff.lua#L309)
- **误区：staffcoldlightfx 就是这支法杖平时召出的冷星**：createlight 明确生成 staffcoldlight。staffcoldlightfx 是同族另一个工厂，已在 [[reference/prefabs/staffcoldlight#月台附属变体-staffcoldlightfx]] 区分。
- **误区：改名或换皮肤能改变召唤类型**：共用函数判断 staff.prefab 是否为 opalstaff；修改时须分清注册名与皮肤字段。[分支](../../../raw/current/scripts/prefabs/staff_common.lua#L804-L806)

## 验证记录

- 整页基线为 Steam build `26474873`。本次用 `26797476` 定向核验「皮肤差异与 build 对应」的五个注册、简中名、共用 build 与月亮魔杖音效。

- 源码审阅：2026-10-29，Steam buildid 26230496；核验 staff 共用／月杖工厂、staff_common 选点与效果配置、五种 moonstaff 皮肤、月台转换分支、星体实际注册和中文名称。消费流程与组件行为按已核验公共页复用。
- 游戏运行：未运行；未审校月台完整生命周期、全部施法动作／SG／重皮肤调用、资源包或模组兼容。无新增 Lua 示例。

返回 [[index/reference/prefabs/staffs-character-index|法杖与角色道具]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-07）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
