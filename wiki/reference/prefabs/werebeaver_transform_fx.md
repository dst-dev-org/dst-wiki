---
title: "变身切换烟（werebeaver_transform_fx）"
created: "2026-10-31"
updated: "2026-12-20"
type: prefab
summary: "八个通用表注册承载三类形态切换烟团：伍迪三形态变身（含鹿形态中断补烟与鹅毛色覆写）、露西斧收编与还原（possessedaxe 两字段），以及被全玩家接住抛射物复用的 lucy_transform_fx；切斯特／哈奇形态切换烟同为死亡烟资源。"
aliases: ["werebeaver_transform_fx", "weremoose_transform_fx", "weremoose_transform2_fx", "weremoose_revert_fx", "weregoose_transform_fx", "lucy_transform_fx", "lucy_ground_transform_fx", "chester_transform_fx", "变身烟", "变形特效", "接住烟", "形态切换特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "stategraphs/SGwilson.lua", "prefabs/woodie.lua", "components/possessedaxe.lua", "prefabs/lucy.lua", "prefabs/chester.lua", "stategraphs/SGchester.lua", "prefabs/hutch.lua", "stategraphs/SGhermitcrab.lua", "languages/chinese_s.po", "prefabs/fx.lua", "util/pool.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 变身切换烟（werebeaver_transform_fx）

## 快速判断

- 职责与适用：八个通用表注册承载三类"形态切换"烟团——伍迪三形态变身（5 名：海狸／鹿两段＋回退／鹅）、露西斧收编／还原（2 名）、切斯特／哈奇形态切换（1 名）；另被全玩家接住抛射物复用。工厂协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目组](../../../raw/current/scripts/fx.lua#L1040-L1090)、[切斯特](../../../raw/current/scripts/fx.lua#L574-L578)
- 优先使用：查"变身烟／接住烟／形态切换特效"到本页；露西斧字段接线读 [[reference/components/possessedaxe|possessedaxe]]。
- 收编、接住抛射物和装备中还原露西斧时，`Follower` 加在代理上。鹅烟在本地表现回池时清除毛色覆盖。[接住烟](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18994-L18997)、[清理鹅毛](../../../raw/current/scripts/fx.lua#L1079-L1090)
- 修改边界：八名均无 fx 显示名称键，标题中文为效果描述；接住烟路径是全玩家共享行为，改动影响所有角色。[equip 分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2126-L2127)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `werebeaver_transform_fx` | 通用表条目，无 fn | bank／build=`werebeaver_fx`，anim=`transform_back`，sound=`deathpoof`。[条目](../../../raw/current/scripts/fx.lua#L1052-L1056) |
| `weremoose_transform_fx` | 同上协议 | bank／build=`weremoose_poof_fx`，anim=`transform`，**无 sound**（吼声由 SG 播）。[条目](../../../raw/current/scripts/fx.lua#L1059-L1062) |
| `weremoose_transform2_fx` | 同上协议 | 同 bank，anim=`transform2`，sound=`deathpoof`。[条目](../../../raw/current/scripts/fx.lua#L1065-L1069) |
| `weremoose_revert_fx` | 同上协议 | 同 bank，anim=`revert`，sound=`deathpoof`。[条目](../../../raw/current/scripts/fx.lua#L1072-L1076) |
| `weregoose_transform_fx` | 条目带 fn：覆写 `were_fur01` 符号为 `weregoose_fx` 版，回池由 `onrecyclefn` 清除覆盖 | bank=`weregoose_fx`、**build 复用 `werebeaver_fx`**，anim=`transform_back`，sound=`deathpoof`。[条目](../../../raw/current/scripts/fx.lua#L1079-L1090) |
| `lucy_transform_fx` | 同上协议，无 fn | bank=`lucy_axe_fx`、build=`axe_transform_fx`，anim=`transform_chop`，无 sound。[条目](../../../raw/current/scripts/fx.lua#L1046-L1050) |
| `lucy_ground_transform_fx` | 同上协议，无 fn | 同 bank／build，anim=`transform_ground`，无 sound。[条目](../../../raw/current/scripts/fx.lua#L1040-L1044) |
| `chester_transform_fx` | 同上协议，无 fn | **bank=`die_fx`、build=`die`、anim=`small`**（死亡烟资源）。[条目](../../../raw/current/scripts/fx.lua#L574-L577) |

八名在简中 .po 均无 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。伍迪／露西斧／切斯特／哈奇官方名见 [po:355240-355242](../../../raw/current/scripts/languages/chinese_s.po#L355240-L355242)、[po:347620-347622](../../../raw/current/scripts/languages/chinese_s.po#L347620-L347622)、[po:344290-344292](../../../raw/current/scripts/languages/chinese_s.po#L344290-L344292)、[po:346800-346802](../../../raw/current/scripts/languages/chinese_s.po#L346800-L346802)。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 主模拟代理约 1 秒回池。非专服端用零延时任务启动本地表现，八名中仅鹅烟有 `fn`，启动时直接调用 | 海狸、鹿第二段与回退、鹅烟在本地启动时直接播 `deathpoof`，回池时停声 | [[reference/mechanisms/generic-fx-factory]]、[播声](../../../raw/current/scripts/prefabs/fx.lua#L116-L126)、[清理](../../../raw/current/scripts/prefabs/fx.lua#L24-L32) |
| 生成者：伍迪变身状态族 | SGwilson 六状态在动画关键帧／animover 以 `Transform:SetPosition(玩家位置)` 落点生成 | 服务端；`transform_werebeaver`／`transform_beaver_person`（beaver，animover）、`transform_weremoose`（10 帧 transform、27 帧 transform2、中断退出仍有 `transform`、已过 `transformpre`、尚未变身且有回调才补 transform2）、`transform_moose_person`（14 帧 revert）、`transform_weregoose`／`transform_goose_person`（animover） | [beaver](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3028)、[beaver 回](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3092)、[moose 帧组](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3145-L3163)、[中断补烟](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3180-L3195)、[moose 回](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3240)、[goose](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3320)、[goose 回](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3373-L3376) |
| 复用：闪避烟 | 鹅形态闪避技能（[[reference/components/attackdodger|attackdodger]] 消费方 `OnDodgeAttack`）落 `weregoose_transform_fx` 并放大 1.3 倍 | 服务端；`woodie_curse_goose_3` 技能线 | [OnDodgeAttack](../../../raw/current/scripts/prefabs/woodie.lua#L916-L921)、[技能接线](../../../raw/current/scripts/prefabs/woodie.lua#L953-L958) |
| 复用：接住抛射物烟 | 玩家 `equip` 排除 `acting`、胡须和优先处理的负重分支后，物品带 `projectileowner` 时，非 `wereplayer` 且处于 `idle` 或 `channeling` 走 `catch_equip`（第 9 帧出烟，未播则退出补烟，第 13 帧另播接住声），其余直接出烟 | 主模拟给 `lucy_transform_fx` 代理加 `Follower` 跟随 `swap_object`（50, -25, 0）。玩家共用，寄居蟹隐士也有直接出烟分支 | [equip 分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2101-L2128)、[catch_equip](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18994-L19015)、[隐士](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L385-L401) |
| 生成者：露西斧收编／还原 | `woodie` 收编流程读 `possessedaxe.transform_fx` 落烟（代理跟随手部符号）；`PossessedAxe:Revert()` 落 `revert_fx`——地上分支在原地落点、装备中分支由代理跟随持有者的符号、**容器槽位分支无特效** | 服务端；字段由 lucy.lua 装配 | [收编](../../../raw/current/scripts/prefabs/woodie.lua#L685-L704)、[Revert 三分支](../../../raw/current/scripts/components/possessedaxe.lua#L167-L201)、[字段](../../../raw/current/scripts/prefabs/lucy.lua#L225-L226) |
| 生成者：切斯特／哈奇切换 | SGchester `transition`（56 帧，y+1；`CheckForMorph` 在满月或关容器时按容器内容物选暗影／雪切斯特）与 `morph`（36 帧，y+1；哈奇经 `PushEvent("morph")` 走 [[reference/components/amorphous|amorphous]] 表单切换）落 `chester_transform_fx` | 服务端；pop／raise 等声音由 SG 另播 | [CheckForMorph](../../../raw/current/scripts/prefabs/chester.lua#L528-L533)、[transition 帧](../../../raw/current/scripts/stategraphs/SGchester.lua#L313-L316)、[morph 帧](../../../raw/current/scripts/stategraphs/SGchester.lua#L363-L366)、[哈奇入口](../../../raw/current/scripts/prefabs/hutch.lua#L305-L305) |
| 资源 | 变身烟三套 bank（werebeaver_fx／weremoose_poof_fx／weregoose_fx）、露西一套（lucy_axe_fx）、切斯特复用死亡烟（die） | 动画时长与循环性未核验 | [条目组](../../../raw/current/scripts/fx.lua#L1040-L1090)、[死亡烟](../../../raw/current/scripts/fx.lua#L574-L578) |

## 典型接入

### 模组变身入口复用变身烟

- 前提与选择：模组自定义形态切换想沿用原版视觉时，直接落 `werebeaver_transform_fx`（自带通用烟声）；需要手部位置的表现再参考接住烟的符号跟随写法。
- 这里的落点烟在本地 `animover` 时回池。代理单独计时，可被其他条目复用，不宜保存为长期句柄。[本地结束](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[代理调度](../../../raw/current/scripts/prefabs/fx.lua#L178-L204)、[复用](../../../raw/current/scripts/prefabs/fx.lua#L248-L261)
- 原版依据：[SGwilson 落点写法](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3028)、[possessedaxe 字段](../../../raw/current/scripts/prefabs/lucy.lua#L225-L226)。

```lua
-- 服务端（如人物 master_postinit 的变身入口回调）：
local function OnMyTransform(inst)
    local fx = SpawnPrefab("werebeaver_transform_fx")
    fx.Transform:SetPosition(inst.Transform:GetWorldPosition())
end
-- 伍迪收编时读取 transform_fx，PossessedAxe:Revert() 读取 revert_fx。
-- inst.components.possessedaxe.transform_fx = "lucy_transform_fx"
-- inst.components.possessedaxe.revert_fx = "lucy_ground_transform_fx"
```

- 调整与验证：换注册名即换表现（狸／鹿／鹅／露西）；鹅烟自动换毛色符号，无需额外覆写。

## 常见陷阱与限制

- **误区：`chester_transform_fx` 是变形专属动画**：实为死亡烟资源（`die` build `small`）；切斯特与哈奇的切换音效（raise／pop／clap）全部由 SG 播放，fx 本身无声。[条目](../../../raw/current/scripts/fx.lua#L574-L577)
- **边界：鹅烟与海狸烟同 build**：`weregoose_transform_fx` build 复用 `werebeaver_fx`，仅凭条目 fn 覆写 `were_fur01` 换鹅毛色；回池时要保留 `onrecyclefn` 的 `ClearOverrideSymbol`，以免后续使用同一表现实体时残留覆盖。[条目](../../../raw/current/scripts/fx.lua#L1079-L1090)
- **边界：鹿形态首段无声**：`weremoose_transform_fx` 无 sound 字段，吼声由 SG 在 25 帧播放；transform2／revert 自带通用烟声。[帧组](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3145-L3163)
- **误区：`lucy_transform_fx` 是伍迪专属**：玩家共用的接住分支与寄居蟹隐士的装备分支都能生成它；修改该注册或其资源会改变全部角色的接住表现。[equip 分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2120-L2128)、[隐士](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L399-L401)
- **边界：possessedaxe 还原的容器分支无特效**：`Revert()` 只在"无容器（原地）"与"装备中（符号跟随）"两分支生成 `revert_fx`，物品静躺在容器槽位时还原无表现。[分支](../../../raw/current/scripts/components/possessedaxe.lua#L167-L201)
- **边界：`transform_fx` 字段的消费方在伍迪收编流程**：其他实体给 possessedaxe 设该字段不会被自动消费（原版读取点在 woodie.lua）；复用表现请直接落点或自写跟随。[收编](../../../raw/current/scripts/prefabs/woodie.lua#L685-L704)
- **区分代理和表现上的 `Follower`**。代理回池时停止跟随并解绑。启动本地表现时若代理有父级就挂到同一父级，再调用一次 `SetFromProxy`。露西两款没有给表现另加 `Follower`，通常在 `animover` 回池。只有表现自身带 `Follower` 时结束回调才直接删除它。符号取位与移动时的实际对齐需实测。[跟随写法](../../../raw/current/scripts/components/possessedaxe.lua#L189-L194)、[代理回收](../../../raw/current/scripts/util/pool.lua#L168-L183)、[本地取位](../../../raw/current/scripts/prefabs/fx.lua#L105-L114)、[结束分流](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)

## 验证记录

- 源码审阅：2026-10-31，Steam buildid 26230496。八注册配置（bank／build／anim／sound／fn）、SGwilson 六变身状态帧位与中断补烟、接住烟两条路径与珍珠复用、收编／还原三分支、切斯特／哈奇两状态与入口、po 四名核验。未覆盖：动画资源内容、wereness 组件触发链、wereplayer 技能树分支细节、晚加入时序。
- 游戏运行：未运行；烟团视觉未实测。

返回 [[index/reference/prefabs/fx-transition-index|变身、召唤、传送与退场]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-04）。

- 2026-12-20 按 Steam buildid 27519578 核对。鹅烟回池清除 were_fur01。收编、装备中还原和接住烟的跟随器加在代理上，不能据此判定本地表现结束时会直接删除。鹿形态补烟有中断条件。仅静态核对，未实机测试。
