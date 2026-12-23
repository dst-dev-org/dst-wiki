---
title: "遗迹地洞（cave_hole）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "遗迹地洞用环形碰撞隔开洞内物品。玩家持续停留才会经过延时预警和击退尝试，离开最后一个计数地洞可取消尚未执行的阶段。新建与遗迹重置按条件补出物品，读档恢复已登记物品的洞内状态。"
aliases: ["cave_hole", "遗迹地洞", "遗迹地洞掉落", "地洞击退"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cave_hole.lua", "prefabs/atrium_gate.lua", "components/objectspawner.lua", "components/map.lua", "components/inventoryitem.lua", "brains/wobycommon.lua", "stategraphs/SGwilson.lua", "actions.lua", "util.lua", "map/rooms/cave/ruins.lua", "map/layouts.lua", "map/tasks/ruins.lua", "map/maze_layouts.lua", "map/static_layouts/military_entrance.lua", "map/static_layouts/spiral.lua", "map/static_layouts/rooms/atrium_start/atrium_start.lua", "map/static_layouts/rooms/atrium_hallway/long.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 遗迹地洞（cave_hole）

## 快速判断

- 遗迹地洞是固定地形实体。玩家进入检测范围后，持续停留才会先收到延时预警，再尝试击退。离开最后一个计数地洞会取消尚未执行的预警或击退。跨分片入口与楼梯见 [[reference/prefabs/cave-passages|洞穴入口与楼梯]]。[延时与离开回调](../../../raw/current/scripts/prefabs/cave_hole.lua#L233-L278)
- 洞心没有已登记物品且允许生成时，按权重随机补一种物品。拾取或移除只清登记，下一次补出要等允许生成的入口。[生成与登记](../../../raw/current/scripts/prefabs/cave_hole.lua#L34-L69) · [接线](../../../raw/current/scripts/prefabs/cave_hole.lua#L343-L364)

## 注册与构造

| 注册 | 公共构造 | 主模拟专属接线 |
|---|---|---|
| `cave_hole` | `fn` 建立联网实体、`cave_hole.png` 地图标记和内外两圈静态三角网格，碰撞物品、角色与巨物。主动画显示洞，非专用端额外父挂一个无网络的地表动画，分层绘制阴影。 | `objectspawner` 管洞内物品，`playerprox` 逐玩家做洞心接近检测，零延迟任务尝试补物，并监听世界 `resetruins`。[碰撞](../../../raw/current/scripts/prefabs/cave_hole.lua#L95-L119) · [内圈网格](../../../raw/current/scripts/prefabs/cave_hole.lua#L147-L187) · [地表子体](../../../raw/current/scripts/prefabs/cave_hole.lua#L71-L93) · [构造至注册](../../../raw/current/scripts/prefabs/cave_hole.lua#L280-L369) |

「遗迹地洞」是本文描述。简中表无 `STRINGS.NAMES.CAVE_HOLE`，工厂没有 `inspectable`。[简中译文表](../../../raw/current/scripts/languages/chinese_s.po) · [主模拟构造](../../../raw/current/scripts/prefabs/cave_hole.lua#L328-L369)

## 布局与遗迹重置

- 遗迹房间表可用 `countprefabs.cave_hole` 固定或抽取数量。`MilitaryEntrance` 把布景的 `cave_hole_area` 映射到 `cave_hole`，`Spiral` 的布局直接出现同名对象。中庭迷宫在起始房与部分走廊候选中也布置地洞。各入口的实际放置仍依房间选取与地图生成结果。[房间数量例](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L120-L135) · [固定数量例](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L385-L392) · [遗迹任务选择](../../../raw/current/scripts/map/tasks/ruins.lua#L54-L100) · [布局注册](../../../raw/current/scripts/map/layouts.lua#L800-L831) · [入口点位](../../../raw/current/scripts/map/static_layouts/military_entrance.lua#L138-L150) · [螺旋点位](../../../raw/current/scripts/map/static_layouts/spiral.lua#L150-L162) · [中庭布局池](../../../raw/current/scripts/map/maze_layouts.lua#L174-L178) · [起始房点位](../../../raw/current/scripts/map/static_layouts/rooms/atrium_start/atrium_start.lua#L266-L279) · [长走廊点位](../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway/long.lua#L120-L132)
- 新建时 `allowspawn=true`，零延迟任务检查洞内登记列表；世界 `resetruins` 将它重新置真，并随机延迟不到 0.75 秒再查。条件满足时按权重抽一个注册并放到洞心。铥矿堆 1–3 块，铥矿碎片堆 5–7 块。其余候选为绿、黄、橙、紫宝石与梦魇表，表中值是相对权重。生成时洞清醒才另出 `small_puff`。每次尝试结束都会清 `allowspawn`，洞已有物品时也一样。[权重、堆数与尝试](../../../raw/current/scripts/prefabs/cave_hole.lua#L13-L59) · [加权抽签](../../../raw/current/scripts/util.lua#L733-L744) · [中庭大门发重置](../../../raw/current/scripts/prefabs/atrium_gate.lua#L412-L417) · [任务](../../../raw/current/scripts/prefabs/cave_hole.lua#L343-L352)
- 本体保存 `allowspawn`。有读档表时直接用其中字段覆盖，新建的零延迟任务仍按该值判断，缺字段会清掉构造默认值。物品另由 `objectspawner` 保存 GUID 关联，后置读档只给找回的实体重新登记，再调用同一入洞回调，停用物理并加 `outofreach`；没有找回物品本身并不会开启下一次生成许可。[本体读写](../../../raw/current/scripts/prefabs/cave_hole.lua#L34-L69) · [组件读写与回调](../../../raw/current/scripts/components/objectspawner.lua#L7-L40)

## 闯入判定与弹出

主模拟的逐玩家检测以外圈半径 2.75 为近／远阈值。进入后给玩家建每秒一次、零起延的检查。检查通过才开始约 2 秒的预警倒计时，预警出现后再等 2 秒尝试击退。多个地洞共享玩家身上的任务和近洞计数。接近组件判定玩家离开最后一个计数地洞时，清除周期检查与尚未执行的单次任务，预警前可以取消预警，预警后也可以在第二段到期前取消击退。死亡或幽灵会清任务，`wereplayer` 在检查、警示和击退时跳过。第二段到期且洞实体仍有效时，发出伤害字段为 0 的 `attacked` 与带 `disablecollision` 的 `knockback`，实际击退仍由玩家状态图按当前状态处理。[阈值](../../../raw/current/scripts/prefabs/cave_hole.lua#L95-L98) · [取消与跳过](../../../raw/current/scripts/prefabs/cave_hole.lua#L190-L211) · [事件](../../../raw/current/scripts/prefabs/cave_hole.lua#L213-L231) · [两段计时与离开回调](../../../raw/current/scripts/prefabs/cave_hole.lua#L233-L278) · [组件接线](../../../raw/current/scripts/prefabs/cave_hole.lua#L337-L341) · [玩家受击](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1883) · [击退消费](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2000) · [[reference/prefabs/cavehole_flick#注册与构造|预警及弹出 FX]]

## 关联机制导航

| 类型／对象 | 作用与直接消费者 | 证据 |
|---|---|---|
| 组件 [[reference/components/objectspawner|objectspawner]] | `onnewobjectfn` 停用物品物理，登记拾取和移除回调；库存物品发 `onpickup` 后洞解除 `outofreach`、恢复物理并解除登记。`outofreach` 被沃比等 AI 过滤；通用玩家拾取还按物品许可和动作条件处理。 | [入洞](../../../raw/current/scripts/prefabs/cave_hole.lua#L34-L39) · [解登记](../../../raw/current/scripts/prefabs/cave_hole.lua#L354-L364) · [拾取事件](../../../raw/current/scripts/components/inventoryitem.lua#L447-L458) · [沃比过滤](../../../raw/current/scripts/brains/wobycommon.lua#L25-L28) · [通用拾取](../../../raw/current/scripts/actions.lua#L894-L918) |
| 组件 [[reference/components/playerprox|playerprox]] | 按 `AllPlayers` 接近／离开分开调用洞的回调，弹出计时由洞的逻辑维护。 | [主模拟构造](../../../raw/current/scripts/prefabs/cave_hole.lua#L337-L341) |
| API `groundhole`、`blinkfocus` | 地图检查读取内外半径；本体把额外范围覆盖设为 0。闪现选点工具可以搜索 `blinkfocus`，此处提供选点信号。 | [标签与半径](../../../raw/current/scripts/prefabs/cave_hole.lua#L289-L294) · [地图消费](../../../raw/current/scripts/components/map.lua#L206-L237) · [闪现选点](../../../raw/current/scripts/util.lua#L1784-L1849) |

## 验证记录

- 源码审阅 2026-11-28，Steam build 26797476。核对布局入口、出物和重置、物品后置恢复、物理、接近检测与玩家状态图。精确名反查覆盖可读 Lua 的场景、布局、房间和生成链。未抽样地图库存、旧档实际时序与多洞边缘表现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
