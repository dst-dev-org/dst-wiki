---
title: "蛞蝓龟窝（slurtlehole）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "洞穴里的蛞蝓龟与蜗牛龟巢。平时补员，地震结束后开启短暂出巢，非致命受击或点燃也可触发放龟。常规击破后延迟掉三份蛞蝓龟黏液和一份外壳碎片，烧尽触发范围爆炸并立即移除，取消该延迟掉落。"
aliases: ["slurtlehole", "蛞蝓龟窝", "蜗牛龟窝", "地震放龟", "蛞蝓龟窝爆炸", "龟窝外壳碎片"]
tags: [prefab, building, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurtlehole.lua", "prefabs/cave_network.lua", "prefabs/slurtle.lua", "brains/slurtlebrain.lua", "brains/slurtlesnailbrain.lua", "stategraphs/SGslurtle.lua", "actions.lua", "bufferedaction.lua", "components/childspawner.lua", "components/quaker.lua", "components/burnable.lua", "components/explosive.lua", "components/combat.lua", "components/health.lua", "entityscript.lua", "tuning.lua", "worldsettings_overrides.lua", "map/rooms/cave/rocky.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蛞蝓龟窝（slurtlehole）

## 快速判断

- 职责与适用：这是[[reference/prefabs/slurtle-creatures#巢采食和黏液|蛞蝓龟与蜗牛龟]]的洞穴巢，子代为 `slurtle` 和 `snurtle`。查地震和攻击触发看[出巢与归巢](#出巢与归巢)，查黏液、外壳碎片及烧尽差异看[击破、点燃与烧尽](#击破点燃与烧尽)。
- 优先使用：沿出巢与归巢一节区分地震结束、攻击和库存判定，再按击破或烧尽判断掉落。[依据](../../../raw/current/scripts/prefabs/slurtlehole.lua#L131-L162)
- 重要副作用：350 生命归零触发延时掉落。烧到爆炸则在同次回调立即移除窝体，排好的掉落任务被撤掉。[生命与回调挂接](../../../raw/current/scripts/prefabs/slurtlehole.lua#L131-L162)、[死亡延时](../../../raw/current/scripts/prefabs/slurtlehole.lua#L44-L55)、[爆炸末尾](../../../raw/current/scripts/components/explosive.lua#L146-L157)、[实体移除](../../../raw/current/scripts/entityscript.lua#L1738-L1754)
- 修改边界：主模拟安装出巢、战斗、可燃和爆炸组件。本页只覆盖巢体及直接的出归巢。[入口](../../../raw/current/scripts/prefabs/slurtlehole.lua#L86-L174)

## 注册与构造

| 注册／显示名 | 构造与初始化 |
|---|---|
| `slurtlehole`／蛞蝓龟窝 | 文件只返回该结构。`fn` 初始化半径 2 障碍、`slurtle_mound` 动画和 `slurtle_den` 地图图标，并置 `cavedweller`、`hostile`、`explosive`、`structure` 标签。主模拟安装出巢、战斗、生命、掉落、可燃及爆炸，并监听洞穴地震结束。洞穴岩区房间可生成。[工厂](../../../raw/current/scripts/prefabs/slurtlehole.lua#L86-L174)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L352455-L352457)、[房间样例](../../../raw/current/scripts/map/rooms/cave/rocky.lua#L13-L22) |

## 关联机制导航

| 入口 | 用途与定位 |
|---|---|
| [[reference/components/childspawner|childspawner]] | 处理巢内外库存、选种、放龟和接收归巢。[窝体挂接](../../../raw/current/scripts/prefabs/slurtlehole.lua#L114-L129) |
| [[reference/components/explosive|explosive]]、[[reference/prefabs/explode_small|爆炸特效族]] | 伤害由窝体的 `explosive` 处理，窝体的爆炸回调另调用跨厂 FX `explode_small_slurtlehole`。[伤害绑定](../../../raw/current/scripts/prefabs/slurtlehole.lua#L151-L162)、[特效生成](../../../raw/current/scripts/prefabs/slurtlehole.lua#L77-L80) |
| [[reference/prefabs/slurtleslime|蛞蝓龟黏液]]、[[reference/prefabs/shell-materials|外壳碎片]] | 查常规击破的产物和后续用途。 |

## 出巢与归巢

- **平时**只开定时补员。普通设置下，每窝容量随机 1–2，补员基准 120 秒。出巢窗口内间隔基准 3 秒，周期各有 ±10% 波动。常规出蛞蝓龟，蜗牛龟的稀有判定基准为 10%。世界设置能改变开关、巢的容量与补员间隔，以及蜗牛龟的稀有率。[窝体设定](../../../raw/current/scripts/prefabs/slurtlehole.lua#L114-L129)、[默认参数](../../../raw/current/scripts/tuning.lua#L6065-L6069)、[基础时段](../../../raw/current/scripts/tuning.lua#L19-L20)、[周期波动](../../../raw/current/scripts/components/childspawner.lua#L153-L163)、[世界设置分档](../../../raw/current/scripts/worldsettings_overrides.lua#L2038-L2084)
- **地震结束**由洞穴网络上的 `quaker` 广播 `endquake`。龟窝收到后开启出巢，将首次出巢计时置零，另约在 15 秒后停止定时出巢。补员状态独立。实际生成仍看巢内库存、巢的唤醒与生命等门槛，并要求找到合法生成位置。[洞穴网络](../../../raw/current/scripts/prefabs/cave_network.lua#L5-L12)、[地震结束事件](../../../raw/current/scripts/components/quaker.lua#L480-L488)、[窝的订阅](../../../raw/current/scripts/prefabs/slurtlehole.lua#L142-L147)、[结束窗口](../../../raw/current/scripts/prefabs/slurtlehole.lua#L57-L61)、[开启计时](../../../raw/current/scripts/components/childspawner.lua#L262-L269)、[选位](../../../raw/current/scripts/components/childspawner.lua#L532-L568)、[出巢门槛](../../../raw/current/scripts/components/childspawner.lua#L717-L727)
- **受击**时可直接尝试生成一只，不必等地震。致命伤先执行死亡回调，出巢组件已被移除。[受击和死亡回调](../../../raw/current/scripts/prefabs/slurtlehole.lua#L34-L55)、[扣生命](../../../raw/current/scripts/components/combat.lua#L677-L681)、[归零事件](../../../raw/current/scripts/components/health.lua#L566-L591)、[受击回调顺序](../../../raw/current/scripts/components/combat.lua#L715-L720)
- **归巢**由两个 Brain 判定 `GetTime() - lastmeal > 70` 后尝试。`lastmeal` 初始为 0，未进食过也可满足。Brain 要求家仍有效且未燃烧，排在前面的行为仍可占用该次决策。`SGslurtle` 将 `GOHOME` 送入 `action` 状态，进入即执行缓冲动作。[蛞蝓龟条件](../../../raw/current/scripts/brains/slurtlebrain.lua#L16-L34)、[行为优先级](../../../raw/current/scripts/brains/slurtlebrain.lua#L133-L145)、[蜗牛龟条件](../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L22-L41)、[行为优先级](../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L141-L152)、[初值](../../../raw/current/scripts/prefabs/slurtle.lua#L188-L189)、[共用状态图](../../../raw/current/scripts/prefabs/slurtle.lua#L148)、[动作入口](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L5-L9)、[执行缓冲动作](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L106-L110)
- 活窝的 `childspawner` 核验窝外归属，移除归巢者并加回窝内库存。常规击破会先卸掉该组件，窝体仍可短暂有效。若龟此时执行有效的 `GOHOME`，通用动作对窝发 `onwenthome` 后移除龟，窝内库存没有回收。[库存回收](../../../raw/current/scripts/components/childspawner.lua#L668-L714)、[击破卸载](../../../raw/current/scripts/prefabs/slurtlehole.lua#L49-L55)、[延后蚀除](../../../raw/current/scripts/components/health.lua#L598-L603)、[缓冲动作有效性](../../../raw/current/scripts/bufferedaction.lua#L39-L47)、[通用归巢回退](../../../raw/current/scripts/actions.lua#L2962-L2972)

## 击破、点燃与烧尽

| 路径 | 巢体结果 |
|---|---|
| 常规击破 | `death` 移除出巢组件和碰撞，播放 `break`、接 `idle_broken`。死亡回调约 0.66 秒后掉蛞蝓龟黏液 ×3 和外壳碎片（`slurtle_shellpieces`）×1，并播破裂声。[概率表](../../../raw/current/scripts/prefabs/slurtlehole.lua#L18-L24)、[死亡与延时](../../../raw/current/scripts/prefabs/slurtlehole.lua#L44-L55)、[外壳碎片简中键](../../../raw/current/scripts/languages/chinese_s.po#L352465-L352467) |
| 刚点燃或熄灭 | 点燃时进入抖动、播放引信嘶声，尝试放出当前在窝全部龟，实际仍受出巢门槛约束。熄灭回调关嘶声并处理默认的熄灭恢复。[点燃与熄灭](../../../raw/current/scripts/prefabs/slurtlehole.lua#L63-L75)、[批量放出](../../../raw/current/scripts/components/childspawner.lua#L758-L777) |
| 烧尽 | 默认烧尽回调已被置空，`burnable` 转交 `explosive:OnBurnt`。炸点生成 `explode_small_slurtlehole`，`explosive` 搜半径 3，符合战斗条件的实体承受基础伤害 50，可工作目标另扣基础工作量 15。爆炸组件的二次点火已关闭。组件末尾主动发 `death` 后立即移除窝体，刚排的 0.66 秒掉落任务随移除取消。[烧尽派发](../../../raw/current/scripts/components/burnable.lua#L295-L308)、[特效回调](../../../raw/current/scripts/prefabs/slurtlehole.lua#L77-L80)、[窝体爆炸设置](../../../raw/current/scripts/prefabs/slurtlehole.lua#L151-L162)、[默认半径](../../../raw/current/scripts/components/explosive.lua#L3-L12)、[工作和战斗伤害](../../../raw/current/scripts/components/explosive.lua#L61-L105)、[范围、死亡和移除](../../../raw/current/scripts/components/explosive.lua#L137-L157)、[取消实例任务](../../../raw/current/scripts/entityscript.lua#L1738-L1754) |

## 验证记录

- 2026-11-21，Steam build 26474873。静态核对地震的世界事件、龟的 Brain／SG／动作、巢体库存及两条死亡路径，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
