---
title: "远古哨兵蜈蚣（archive_centipede）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查警戒光球附身后如何生成远古哨兵蜈蚣，以及活动范围、索敌、碰撞破坏、睡醒和死后留壳。"
aliases: ["archive_centipede", "远古哨兵蜈蚣", "档案馆蜈蚣", "远古哨兵蜈蚣怎么激活", "档案馆蜈蚣掉齿轮", "档案馆蜈蚣回家"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/archive_centipede.lua", "prefabs/archive_props.lua", "brains/archive_securitypulsebrain.lua", "stategraphs/SGcentipede.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/health.lua", "components/workable.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古哨兵蜈蚣（archive_centipede）

## 快速判断

`archive_centipede` 实显「远古哨兵蜈蚣」。主模拟装[[reference/stategraphs/SGcentipede|状态图]]和[[reference/mechanisms/ai/centipedebrain|行为树]]，是单个活动实体。基础生命 1200、普攻 40、范围攻击 20、普攻距离参数 3、攻击周期 5 秒、步速 4。工厂挂战斗、睡眠、溺水、位置记忆和跟随组件。 [注册](../../../raw/current/scripts/prefabs/archive_centipede.lua#L518) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341439-L341442) · [装配](../../../raw/current/scripts/prefabs/archive_centipede.lua#L273-L315) · [参数](../../../raw/current/scripts/tuning.lua#L5722-L5733)

## 光球附身、活体与死壳

- [[reference/prefabs/archive_props#警戒光球与巡逻路点|警戒光球]]的脑会找 20 内的供电点。有领袖时跳过带生命组件的候选，无领袖时照样筛血量；实际尝试附身是另一路每 0.25 秒运行的检查，在半径 0.2 内按 `security_powerpoint` 搜索，过滤低血后向第一个候选发 `possess`，这一步先于球的领袖检查。[[reference/prefabs/archive-centipede-husk|哨兵蜈蚣壳]]用于这次普通筛选的血量门是 66%。 [导航筛选](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L118-L135) · [近距参数和标签](../../../raw/current/scripts/prefabs/archive_props.lua#L424-L427) · [发送先后](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L533) · [周期](../../../raw/current/scripts/prefabs/archive_props.lua#L611-L630) · [壳的阈值](../../../raw/current/scripts/prefabs/archive_centipede.lua#L351-L356) · [阈值装配](../../../raw/current/scripts/prefabs/archive_centipede.lua#L494-L509)
- 壳收到 `possess` 后只要求传来的对象存在并有 `power_point` 标签。移除光球，原位生成新的活蜈蚣并切 `spawn`，再清任务和移除原壳。活体不继承原壳血量或光球领袖，零延时任务把自己的当前位置记成 `home`。死亡动画的 `animover` 回调在当前动画为 `death` 时原位生成默认新壳，复制朝向，再移除旧活体。基础掉落调用仍存在，活体挂的掉落组件没有设置齿轮掉落表。 [附身搬接](../../../raw/current/scripts/prefabs/archive_centipede.lua#L408-L421) · [出场态](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L117-L140) · [家坐标](../../../raw/current/scripts/prefabs/archive_centipede.lua#L183-L185) · [活体装配与死亡回调](../../../raw/current/scripts/prefabs/archive_centipede.lua#L292-L328) · [齿轮依赖](../../../raw/current/scripts/prefabs/archive_centipede.lua#L12-L16) · [普通死亡掉落入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1461)

## 活动范围、睡醒和碰撞

- 3 秒重选回调在无领袖且已有家点、自身离家不小于 12 时停止找新敌；其余情况在自身 12 内找可见、可攻击的角色或怪物，排同族无领袖单位。领袖本身被排除，领袖为玩家时也不主动选其他玩家或同一玩家的跟随者。无领袖的留敌要求已知家点且目标严格近于该点 40，另过战斗组件外层。受击忽略带同族标签的攻击者，其他攻击者尝试设为目标，并向基准 40 内同族最多分享 5 次被接受的建议。没有攻击者时仍调用清目标路径。 [本体重选、留敌与受击](../../../raw/current/scripts/prefabs/archive_centipede.lua#L132-L182) · [重选装配](../../../raw/current/scripts/prefabs/archive_centipede.lua#L295-L301) · [候选可见性](../../../raw/current/scripts/simutil.lua#L31-L42) · [战斗外层](../../../raw/current/scripts/components/combat.lua#L309-L343) · [分享计数](../../../raw/current/scripts/components/combat.lua#L188-L238) · [设目标](../../../raw/current/scripts/components/combat.lua#L471-L480)
- 有家点且离家严格小于 1 才可能自然入睡。已有战斗目标、自身燃烧或冻结、20 内查到其他 `character` 对象，都会触发检查中的唤醒条件。这条附近对象查询只走标签，脚本没有再筛活玩家。已有家点且距离达到 1 也可唤醒。 [睡醒条件](../../../raw/current/scripts/prefabs/archive_centipede.lua#L102-L130) · [组件装配](../../../raw/current/scripts/prefabs/archive_centipede.lua#L283-L290) · [标签查询](../../../raw/current/scripts/simutil.lua#L233-L237)
- 实际碰撞先查两对象有效、对方无近期撞击记号且当前速度向量长度平方至少 42，随后摇镜并延 2 帧执行。本次排程不先占记号，同一对象可以多次入队。每个延时回调重新查对象有效性和记号，继续走以下分支。对带 `smashable` 且有生命组件的对象尝试 `Kill`，这一路不写 3 秒记号。其次破坏仍可工作的非网捕对象；再其次对活墙或结构尝试攻击。工作物破坏后仍有效且可工作才记 3 秒，墙或结构在攻击前就记 3 秒。 [物理碰撞与延时](../../../raw/current/scripts/prefabs/archive_centipede.lua#L188-L225) · [实体有效性](../../../raw/current/scripts/entityscript.lua#L1807-L1809) · [Kill 请求](../../../raw/current/scripts/components/health.lua#L529-L536) · [接入](../../../raw/current/scripts/prefabs/archive_centipede.lua#L273-L276) · [工作门](../../../raw/current/scripts/components/workable.lua#L69-L77)

## 验证记录

- Steam build 26474873 静态核对活体工厂、两条光球候选路径、家点、索留敌人、碰撞以及死后换壳。哨所供电和死壳逐档恢复由既有条目承接。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/mechanical-creatures-index|发条与机械生物]]。
