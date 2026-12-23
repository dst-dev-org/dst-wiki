---
title: 石虾与岩石大师（rocky、rocky_boss）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查石虾吃矿物、招募与长大，洞穴怎样升级岩石大师，以及两者缩成岩石后如何挖破护壳和取得硝石。
aliases: [rocky, rocky_boss, rockyherd, 石虾, 岩石龙虾, 岩石大师, 石虾招募, 岩石大师生成, 石虾缩壳, 岩石大师掉落]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/rocky.lua, prefabs/rocky_boss.lua, prefabs/rockyherd.lua, prefablist.lua, prefabs/cave.lua, map/rooms/cave/rocky.lua, stategraphs/SGrocky.lua, components/rockybossspawner.lua, components/herd.lua, components/herdmember.lua, components/periodicspawner.lua, components/trader.lua, components/follower.lua, components/scaler.lua, components/acidlevel.lua, components/acidinfusible.lua, entityscript.lua, mainfunctions.lua, simutil.lua, util.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 石虾与岩石大师（rocky、rocky_boss）

## 快速判断

- `rocky` 的简中名是「石虾」，可喂元素食物招募。`rocky_boss` 是「岩石大师」，洞穴生成器可把满体型且模拟休眠的石虾换成它。两者缩壳都能被挖，普通大师死亡掉嶙峋甲壳。攻击与护壳执行看[[reference/stategraphs/SGrocky|共享状态图]]，先打、先躲还是先吃看[[reference/mechanisms/ai/rockybrain|两种行为树]]。[两注册](../../../raw/current/scripts/prefabs/rocky.lua#L597) [大师注册](../../../raw/current/scripts/prefabs/rocky_boss.lua#L1166-L1169) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L351475-L351482) [升级候选](../../../raw/current/scripts/components/rockybossspawner.lua#L138-L167)

## 石虾

- 洞穴石虾房间可直接放置 `rocky`。个体建群与群体补员见下节。[房间](../../../raw/current/scripts/map/rooms/cave/rocky.lua#L63-L75)
- 基准生命 3000、伤害 75，出生体型 0.75、最大 1.2。体型缩放伤害、攻击及命中距离、碰撞，并保留生命百分比重设上限。增长任务在约 60 至不足 70 秒间隔推进，每次增长按 60 秒基数；处在可下酸雨的地点且未获避雨免疫时，酸雨改做缩小，达到下限后的检查可停止任务，在不缩小时也会于已满体型时停止增长。体型检查也按所在生物群系是否允许酸雨同步设置酸浸表现等级（3 或 0）。宿主存颜色，`scaler` 独立保存体型。[酸浸表现等级](../../../raw/current/scripts/components/acidinfusible.lua#L124-L130) [增长与缩小](../../../raw/current/scripts/prefabs/rocky.lua#L56-L127) [尺寸及任务](../../../raw/current/scripts/prefabs/rocky.lua#L130-L161) [颜色存读](../../../raw/current/scripts/prefabs/rocky.lua#L260-L274) [出生尺寸](../../../raw/current/scripts/prefabs/rocky.lua#L582-L592) [体型存读](../../../raw/current/scripts/components/scaler.lua#L7-L31) [常量](../../../raw/current/scripts/tuning.lua#L2400-L2414)
- `trader` 按食物的 `foodtype` 接收 `ELEMENTAL`，交付后还要确认物品实际归石虾，或物品失效但库存已有同种叠堆。给物者若正被它锁定，这次先清敌。否则给物者有 `leader` 才走亲近分支，参加小游戏时跳过 `makefriend` 和加入领袖，但仍调用加忠诚与舔石动画。普通给物加 180 秒，带 `polite` 加至 240 秒基数，再受忠诚上限等组件门禁。缩壳会禁用交易，大师没有交易和跟随装配。[接收与回调](../../../raw/current/scripts/prefabs/rocky.lua#L214-L258) [交换顺序](../../../raw/current/scripts/components/trader.lua#L129-L162) [忠诚组件](../../../raw/current/scripts/components/follower.lua#L365-L388) [装配与上限](../../../raw/current/scripts/prefabs/rocky.lua#L497-L502) [调值](../../../raw/current/scripts/tuning.lua#L2409-L2413) [时段](../../../raw/current/scripts/tuning.lua#L19-L20) [大师食性等装配](../../../raw/current/scripts/prefabs/rocky_boss.lua#L613-L653)
- 石虾工厂没有定时重选。受击会尝试锁定攻击者，并向范围参数 20 内至多两次返回成功的石虾候选分享；受寄生时换成寄生宿主标签与上限 10。石虾的常规入睡检查要求已醒超过两个世界日，再看通用睡眠门禁。常规唤醒检查须已睡超过半个世界日且满足通用唤醒条件；岩石大师关闭自发入睡。[睡眠与受击](../../../raw/current/scripts/prefabs/rocky.lua#L35-L54) [战斗装配](../../../raw/current/scripts/prefabs/rocky.lua#L490-L498) [受击接线](../../../raw/current/scripts/prefabs/rocky.lua#L567-L579) [大师睡眠](../../../raw/current/scripts/prefabs/rocky_boss.lua#L65-L66) [大师接线](../../../raw/current/scripts/prefabs/rocky_boss.lua#L634-L641)

### 石虾群

| 注册名 | 加载与构造 | 职责 |
|---|---|---|
| `rockyherd` | [加载表](../../../raw/current/scripts/prefablist.lua#L1069) · [同名工厂](../../../raw/current/scripts/prefabs/rockyherd.lua#L44-L77) | 非联网的 `herd` 实体，聚集成员并离屏补员。简中 PO 无此注册的精确 `NAMES` 键，「石虾群」描述职责。 |

- `rocky` 和 `rocky_boss` 的 `herdmember` 都指向该注册。组件装配后排 8.1 秒建群检查；成员启用且存活、无有效群时，生成群实体、放到成员所在点并立即招集周边成员。群的构造向 `TheWorld` 发 `ms_registerrockyherd`，洞穴的岩石大师管理器接收并登记，群移除时注销。[石虾接线](../../../raw/current/scripts/prefabs/rocky.lua#L501-L520)、[大师接线](../../../raw/current/scripts/prefabs/rocky_boss.lua#L634-L641)、[建群任务](../../../raw/current/scripts/components/herdmember.lua#L10-L25)、[建群门禁](../../../raw/current/scripts/components/herdmember.lua#L51-L61)、[洞穴装配](../../../raw/current/scripts/prefabs/cave.lua#L578)、[群注册事件](../../../raw/current/scripts/prefabs/rockyherd.lua#L69-L77)、[登记与注销](../../../raw/current/scripts/components/rockybossspawner.lua#L87-L108)、[监听](../../../raw/current/scripts/components/rockybossspawner.lua#L173-L174)
- 群的 `periodicspawner` 只补普通 `rocky`。默认每四个世界日尝试一次，春季基准乘 0.75，季节改变时重排。执行要求群实体 `IsAsleep()`、群内少于 6 个成员、40 范围内同时带 `herdmember` 与 `rocky` 标签且未被寄生的实体少于 12。组件随后另查 20 范围内的同注册密度，排除 `INLIMBO`，达到 6 也拒绝。离屏或自定义门禁失败时按当前基准的四分之一重试，密度门禁失败时回到普通间隔。[群回调与寄生筛选](../../../raw/current/scripts/prefabs/rockyherd.lua#L6-L17)、[季节与装配](../../../raw/current/scripts/prefabs/rockyherd.lua#L39-L72)、[基准及范围](../../../raw/current/scripts/tuning.lua#L2397-L2416)、[密度调值](../../../raw/current/scripts/tuning.lua#L6076-L6077)、[群容量](../../../raw/current/scripts/tuning.lua#L9642)、[春季公式](../../../raw/current/scripts/simutil.lua#L563-L565)、[春季倍率](../../../raw/current/scripts/tuning.lua#L2294)、[组件门禁](../../../raw/current/scripts/components/periodicspawner.lua#L126-L180)、[重排](../../../raw/current/scripts/components/periodicspawner.lua#L210-L214)
- 组件在群点生成后，群回调依次尝试半径 8、12、16 的可走偏移，检查路径并避洞；全失败则留在群点。回调再登记新成员并设最小体型。`herd` 还周期招集或合并附近的同类群，群心可跟随在更新范围内、没有战斗目标的成员。成员死亡或移除触发出群，最后一员离开时删除群。存档由 `herd` 保存成员 GUID 并在后处理时登记成功重建的个体，补员组件另存剩余秒数。[补员和偏移](../../../raw/current/scripts/prefabs/rockyherd.lua#L19-L37)、[空群回调](../../../raw/current/scripts/prefabs/rockyherd.lua#L55-L68)、[生成及回调](../../../raw/current/scripts/components/periodicspawner.lua#L183-L208)、[偏移检查](../../../raw/current/scripts/simutil.lua#L330-L348)、[成员监听](../../../raw/current/scripts/components/herd.lua#L5-L13)、[退群](../../../raw/current/scripts/components/herd.lua#L127-L149)、[招集到更新](../../../raw/current/scripts/components/herd.lua#L151-L241)、[成员存读](../../../raw/current/scripts/components/herd.lua#L243-L266)、[补员计时存读](../../../raw/current/scripts/components/periodicspawner.lua#L236-L252)

## 岩石大师如何出现

- [[reference/components/rockybossspawner|洞穴岩石大师生成器]]注册世界计时，默认 10 至不足 20 个世界日。计时到点时按成员数加权逐个尝试群，并打乱群内成员。选的是 `rocky` 且 `IsAsleep()` 模拟休眠并已满体型；`sleeper` 睡眠动画不是该检查。没有合格成员而仍有群时，默认再等 1 至不足 2 个世界日重试。无群时尝试从带石虾密度的地块找远离玩家视距的点补四只；找不到时这个分支直接返回。[洞穴接线](../../../raw/current/scripts/prefabs/cave.lua#L578) [补生、抽选、重试](../../../raw/current/scripts/components/rockybossspawner.lua#L114-L167) [世界计时](../../../raw/current/scripts/components/rockybossspawner.lua#L180-L183) [体型门槛](../../../raw/current/scripts/prefabs/rocky.lua#L403-L405) [默认调值](../../../raw/current/scripts/tuning.lua#L9675-L9680) [随机区间](../../../raw/current/scripts/util.lua#L547-L549)
- 升级按旧坐标生成新 `rocky_boss`，删原体，再尝试用之前取得的群引用加入新成员。替换内部只复制位置，旧跟随与生命不交接。若原体是群里最后一员，删除它可先触发空群删除，后续不能把这段调用当成保留一个有效旧群的保证。管理器记录大师引用，死亡或移除触发开下一轮，存档用 GUID 恢复登记。[升级调用](../../../raw/current/scripts/components/rockybossspawner.lua#L48-L77) [换体](../../../raw/current/scripts/mainfunctions.lua#L439-L448) [移除事件](../../../raw/current/scripts/entityscript.lua#L1738-L1760) [群监听](../../../raw/current/scripts/components/herd.lua#L5-L13) [最后一员](../../../raw/current/scripts/components/herd.lua#L127-L149) [空群接口](../../../raw/current/scripts/prefabs/rockyherd.lua#L55-L60) [存读登记](../../../raw/current/scripts/components/rockybossspawner.lua#L189-L207)
- 大师体型固定 1.4，生命 4000、基础伤害 100。平时每秒查范围参数 10 内的敌人，缩壳有 `workable` 时跳过主动重选。受击会尽量保留已在近战距离内且类型匹配的旧目标，否则尝试换到攻击者。每次收到新目标事件，若还有失敌时排下的 10 秒脱战任务，就取消任务并保留已有的冲刺冷却状态。没有该任务、确有新目标且旧目标为空时，才重开 4 秒 `dashcd`。酸浸时冲刺范围基准由 9 变 6，另切伤害、受伤和速度倍率。[索敌和分享](../../../raw/current/scripts/prefabs/rocky_boss.lua#L68-L106) [冲刺与脱战](../../../raw/current/scripts/prefabs/rocky_boss.lua#L425-L456) [装配](../../../raw/current/scripts/prefabs/rocky_boss.lua#L545-L578) [酸浸接线](../../../raw/current/scripts/prefabs/rocky_boss.lua#L613-L641) [常量](../../../raw/current/scripts/tuning.lua#L9616-L9632)

## 护壳、硝石与死亡

- 两种活体缩成「岩石」时，质量设为 0，碰撞胶囊半径增大，碰撞掩码只保留 `CHARACTERS` 和 `GIANTS`。此时接 `MINE`，需 4 点工作量，生命吸收为 95%。挖掘量为正、工人有战斗组件且没有 `explosive` 组件时，暂清吸收，请工人按手持工具执行一次攻击，并尝试避免重复扣工具。只有仍在护壳时才恢复吸收，仍处 `shield` 时重启再生。挖完向状态图立即发 `breakshield`。离壳时移除 `workable`，恢复常规碰撞。石虾还恢复交易。[石虾挖掘和护壳](../../../raw/current/scripts/prefabs/rocky.lua#L291-L377) [大师挖掘和护壳](../../../raw/current/scripts/prefabs/rocky_boss.lua#L159-L261) [岩石名](../../../raw/current/scripts/languages/chinese_s.po#L351484-L351497) [吸收值](../../../raw/current/scripts/tuning.lua#L2409-L2414)
- 两者的酸度上升达到 50% 时会置硝石标记并推到满酸度，下降到 0 才清除。长硝石且挖完时，石虾掉两份、大师四份硝石，并清酸度。死亡战利品也按当时硝石标记换表。普通石虾的固定表为石头 ×2、燧石 ×2、肉 ×1；岩石大师在同表外另有[[reference/prefabs/armor-classic|嶙峋甲壳]]。枯萎岩石大师是另一个注册，枯萎钳爪来自它的表，剪击和冲刺表现见[[reference/prefabs/rocky_snip_fx|相关特效]]。普通石虾还有共用成尸与寄生死亡路径，大师装配时禁用通常成尸。[酸度百分比与事件](../../../raw/current/scripts/components/acidlevel.lua#L275-L288) [石虾表](../../../raw/current/scripts/prefabs/rocky.lua#L32-L33) [硝石开关](../../../raw/current/scripts/prefabs/rocky.lua#L163-L202) [挖完](../../../raw/current/scripts/prefabs/rocky.lua#L327-L333) [大师表](../../../raw/current/scripts/prefabs/rocky_boss.lua#L48-L60) [大师硝石](../../../raw/current/scripts/prefabs/rocky_boss.lua#L108-L147) [大师挖完](../../../raw/current/scripts/prefabs/rocky_boss.lua#L195-L203) [装备译名](../../../raw/current/scripts/languages/chinese_s.po#L341580-L341582) [死亡结算](../../../raw/current/scripts/stategraphs/SGrocky.lua#L743-L780) [大师禁尸](../../../raw/current/scripts/prefabs/rocky_boss.lua#L573-L578)

## 验证记录

- 源码审阅：Steam build 26797476 的石虾群建群、补员、成员存读与大师换体，及两种活体的元素招募边界、酸雨、壳护和掉落。
- 未覆盖：地图全部地块、枯萎变体的全部战斗、寄生和动画资源实机。游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
