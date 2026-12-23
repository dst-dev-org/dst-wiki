---
title: "蜘蛛治疗与突变（spider_heal_fx）"
created: "2026-10-31"
updated: "2026-12-20"
type: prefab
summary: "四个通用表注册承载蜘蛛阵营的治疗与突变表现：护士蜘蛛 heal 状态 第 30 帧群疗（自身地面圈＋本体＋各受疗对象目标光）、韦伯治疗黏团使用链复用同三名，突变烟在蜘蛛两套状态图 animover 落点。治疗声由调用方播放，fx 无声。"
aliases: ["spider_mutate_fx", "spider_heal_fx", "spider_heal_target_fx", "spider_heal_ground_fx", "蜘蛛治疗", "护士蜘蛛", "治疗黏团", "蜘蛛突变", "治疗光效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/spider.lua", "prefabs/spider_healer_item.lua", "stategraphs/SGspider.lua", "stategraphs/SGspider_water.lua", "recipes.lua", "languages/chinese_s.po", "prefabs/fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜘蛛治疗与突变（spider_heal_fx）

## 快速判断

- 职责与适用：蜘蛛阵营两类表现——治疗（护士蜘蛛群疗与韦伯治疗黏团，三名）与蜘蛛突变（一名）；治疗声（heal_fartcloud）与突变声由调用方播放。工厂协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目组](../../../raw/current/scripts/fx.lua#L2234-L2258)
- 优先使用：查"蜘蛛治疗／护士蜘蛛／治疗黏团／蜘蛛突变"到本页；治疗量与组件结算读 [[reference/components/healer|healer]]（黏团对韦伯的手动治疗在物品侧）。
- 重要副作用：heal 三名均无 sound 字段；地面圈用 GroundOrientation 贴背景层。[条目](../../../raw/current/scripts/fx.lua#L2253-L2258)
- 修改边界：群疗范围与目标过滤在调用方（SPIDER_HEALING_RADIUS／HEALING_ITEM_RADIUS 两套）；护士蜘蛛的 DoHeal 是实体方法（spider.lua 装配）。[群疗](../../../raw/current/scripts/prefabs/spider.lua#L480-L510)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `spider_mutate_fx` | 通用表条目，无 fn | bank/build=`mutate_fx`，anim=`mutate`，`nofaced`，无声。[条目](../../../raw/current/scripts/fx.lua#L2234-L2239) |
| `spider_heal_fx` | 同上协议 | bank=`heal_fx`、build=`spider_heal_fx`，anim=`heal`，无声。[条目](../../../raw/current/scripts/fx.lua#L2241-L2245) |
| `spider_heal_target_fx` | 同上协议 | 同资源，anim=`heal_buff`（被疗个体光），无声。[条目](../../../raw/current/scripts/fx.lua#L2247-L2251) |
| `spider_heal_ground_fx` | 条目带 fn=`GroundOrientation`（OnGround＋LAYER_BACKGROUND） | 同资源，anim=`heal_aoe`（地面圈），无声。[条目](../../../raw/current/scripts/fx.lua#L2253-L2258)、[朝向与层](../../../raw/current/scripts/fx.lua#L29-L32) |

四名在简中 .po 均无 `STRINGS.NAMES` 键，标题中文为效果描述。相关实体官方名见[护士蜘蛛](../../../raw/current/scripts/languages/chinese_s.po#L352669-L352672)、[治疗黏团](../../../raw/current/scripts/languages/chinese_s.po#L352674-L352677)。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 突变代理由 `nofaced` 直接设无朝向。治疗三项默认四向，两个生成函数再给代理设无朝向。地面圈的背景层和贴地朝向在下次取用本地实体时重置 | 四项均按世界坐标落点 | [[reference/mechanisms/generic-fx-factory]]、[代理朝向](../../../raw/current/scripts/prefabs/fx.lua#L189-L199)、[本地重置](../../../raw/current/scripts/prefabs/fx.lua#L34-L42) |
| 生成者：护士蜘蛛群疗 | `spider_healer`（韦伯突变体，`mutator_healer` 配方）的 SG `heal` 状态 第 30 帧调 `inst:DoHeal()`：1.35 倍缩放落 ground＋heal 两枚于自身，`SPIDER_HEALING_RADIUS` 内候选需有 `spider`、`spiderwhisperer`、`spiderqueen` 之一，跳过无效、死亡及玩家幽灵，未显式排除自身。通过战斗关系过滤后按标签回血，另落 1 倍 target 光——过滤读**治疗者自身** `combat.target`：`targetting_us` 判断该目标是否为治疗者自身／领袖／领袖随从，`targetted_by_us` 判断治疗者／领袖／领袖随从是否正以候选蜘蛛为目标（源码注释措辞与变量来源不一致，以代码为准） | 服务端；第 6 帧播 `heal`，治疗声 `heal_fartcloud` 由 `DoHeal` 播 | [候选](../../../raw/current/scripts/prefabs/spider.lua#L104-L120)、[DoHeal](../../../raw/current/scripts/prefabs/spider.lua#L480-L510)、[heal 状态](../../../raw/current/scripts/stategraphs/SGspider.lua#L479-L490)、[装配](../../../raw/current/scripts/prefabs/spider.lua#L969-L994) |
| 生成者：治疗黏团 | 韦伯专属配方物品（蜂蜜2＋灰2＋蛛丝2）：工厂挂 `healer` 组件并 `SetHealthAmount(0)`、经 `SetOnHealFn(OnHealFn)` 接回调——具体回血全部由回调手动执行：目标有 SoundEmitter 时播声、带 spiderwhisperer 标签的主目标（原版即韦伯）手动回血并落 target 光、落 ground＋heal 两枚、地面圈和本体取目标坐标，范围查询另取物品 `inst` 的坐标。`SPIDER_HEALING_ITEM_RADIUS` 内符合筛选的蜘蛛回血并落 target 光，主目标无需带 `spiderwhisperer` 也会走范围分支 | 服务端；healer 组件只提供使用协议，治疗量为 0 | [组件接线](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L71-L73)、[OnHealFn](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L25-L47)、[配方](../../../raw/current/scripts/recipes.lua#L328-L328) |
| 生成者：蜘蛛突变 | 两套 `mutate` 状态都在宿主 `animover` 落点生成 `spider_mutate_fx`，延后 0.25 秒尝试生成 `mutation_target`。普通图用匿名回调，水蜘蛛图调用 `do_mutate` | 服务端，`webber2/common/mutate` 在普通图第 15 帧、水蜘蛛图进状态时播放 | [mutate 音效帧](../../../raw/current/scripts/stategraphs/SGspider.lua#L606-L609)、[SGspider](../../../raw/current/scripts/stategraphs/SGspider.lua#L614-L644)、[SGspider_water](../../../raw/current/scripts/stategraphs/SGspider_water.lua#L480-L497)、[do_mutate](../../../raw/current/scripts/stategraphs/SGspider_water.lua#L87-L107) |
| 生成 helper | spider.lua `SpawnHealFx(inst, name, scale)` 与物品侧 `SpawnFx`：SetNoFaced＋SetPosition＋可选 SetScale | 服务端；护士的 ground 和 heal 用 1.35，target 和黏团三项均为 1 | [SpawnHealFx](../../../raw/current/scripts/prefabs/spider.lua#L470-L478)、[SpawnFx](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L15-L23) |
| 关联 Prefab：spider-mutators | 生成方：涂鸦喂食后 SG mutate 落变异烟，0.25 秒后生成 mutation_target | —| [[reference/prefabs/spider-mutators]] |
| 关联 Prefab：spider-remedies | 生成方：治疗黏团的 OnHealFn 生成地面圈与 target 光，护士蜘蛛 heal 状态生成群疗 | —| [[reference/prefabs/spider-remedies]] |
| 资源 | 突变一套（mutate_fx）、治疗一套（heal_fx bank／spider_heal_fx build 三 anim） | 动画时长未核验 | [条目组](../../../raw/current/scripts/fx.lua#L2234-L2258) |

## 典型接入

### 模组复用治疗表现

- 前提与选择：给自定义"范围治疗"接原版视觉时，直接落 `spider_heal_ground_fx`（地面圈）＋`spider_heal_fx`（本体）组合，被治疗个体另落 `spider_heal_target_fx`；治疗声需自播（fx 无声）。
- 生效与撤销：落点动画正常到 `animover` 回池，主模拟另给代理排 1 秒回池任务。宿主的突变延迟任务不依赖这两个回收时点。[本地结束](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[监听](../../../raw/current/scripts/prefabs/fx.lua#L159)、[代理](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)
- 原版依据：[DoHeal 组合](../../../raw/current/scripts/prefabs/spider.lua#L483-L484)。

```lua
-- 服务端：范围治疗的表现组合（结算由模组自理）
local function DoHealFx(inst, scale)
    SpawnPrefab("spider_heal_ground_fx").Transform:SetPosition(inst.Transform:GetWorldPosition())
    SpawnPrefab("spider_heal_fx").Transform:SetPosition(inst.Transform:GetWorldPosition())
end
```

- 调整与验证：示例只演示两次落点，形参 `scale` 未使用。复刻护士效果要为两次 `SpawnPrefab` 返回的代理各调 `Transform:SetNoFaced()` 与 `Transform:SetScale(1.35, 1.35, 1.35)`。只加个体光时使用 target 项，缩放保留 1。[原版处理](../../../raw/current/scripts/prefabs/spider.lua#L470-L484)

## 常见陷阱与限制

- **误区：治疗量在 fx 里**：三名治疗注册只承担表现；黏团挂 healer 组件但治疗量置 0，回血数值与目标筛选（护士侧按治疗者自身 combat.target 双向检查）都在回调与 DoHeal 调用方，改表现不影响结算。[接线](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L71-L73)
- **边界：fx 全部无声**：治疗屁云声（`heal_fartcloud`，护士用 `SoundPath`，黏团用固定路径）与突变声（`webber2/common/mutate`）由调用方播放；条目无 sound 字段。[DoHeal](../../../raw/current/scripts/prefabs/spider.lua#L481-L482)、[黏团](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L25-L28)
- **边界：两套范围常量**：护士群疗用 `SPIDER_HEALING_RADIUS`，治疗黏团用 `SPIDER_HEALING_ITEM_RADIUS`；表现相同但范围与治疗对象不同（黏团链还单独手动治疗带 spiderwhisperer 标签的主目标）。[OnHealFn](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L36-L45)
- **边界：突变烟与变身解耦**：`spider_mutate_fx` 在 animover 先落，尝试生成新蜘蛛延迟 0.25 秒——表现先行不代表已完成突变。[时序](../../../raw/current/scripts/stategraphs/SGspider.lua#L614-L619)
- **群疗入口看标签和冷却**。普通蜘蛛图的 `doattack` 在非忙碌、存活且进入 `spider_healer` 分支后，还要求目标有效、首次治疗或冷却已过，才能进 `heal`。`DoHeal` 由护士蜘蛛装配，水蜘蛛的移动水迹独立于突变烟。[入口](../../../raw/current/scripts/stategraphs/SGspider.lua#L46-L83)、[装配](../../../raw/current/scripts/prefabs/spider.lua#L969-L994)、[水迹](../../../raw/current/scripts/stategraphs/SGspider_water.lua#L232-L242)

## 验证记录

- 源码审阅：2026-10-31，Steam buildid 26230496。四注册配置（含 GroundOrientation）、护士蜘蛛 heal 状态与 DoHeal 群疗（范围／过滤／缩放）、治疗黏团 OnHealFn 与配方、两套 mutate 状态时序、po 两名核验。未覆盖：mutate_fx 动画资源、heal 状态的 Brain 触发条件、healtime 冷却消费、晚加入时序。
- 游戏运行：未运行；治疗与突变视觉未实测。

返回 [[index/reference/prefabs/fx-status-index|增益、受击、护盾与状态反馈]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

- 2026-12-20 按 Steam buildid 27519578 核对。水蜘蛛水迹改动未替代突变烟。治疗的无朝向和缩放由生成者设置，护士仅给自身两项放大，黏团范围查询取物品位置。校正两处官方名引文。仅静态核对，未实机测试。
