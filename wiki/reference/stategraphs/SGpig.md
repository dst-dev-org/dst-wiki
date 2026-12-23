---
title: 猪人家族状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 对照 SGpig 与 SGwerepig 的攻击时序、缓冲动作、变身打断和死亡结算。
aliases: [SGpig, SGwerepig, 猪人攻击帧, 疯猪攻击帧, 科学怪猪扑击]
tags: [state-machine, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/pigman.lua, prefabs/corpses_defs.lua, stategraphs/SGpig.lua, stategraphs/SGwerepig.lua, stategraphs/commonstates.lua, components/combat.lua, components/werebeast.lua, entityscript.lua, bufferedaction.lua, stategraph.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 猪人家族状态图

## 快速判断

- 职责与适用：普通猪、猪人守卫、科学怪猪装 `SGpig`，同一普通或守卫实体进入疯猪形态后安装 `SGwerepig`。图定义名分别为 `pig`、`werepig`，均从 `init` 起步。[宿主设置](../../../raw/current/scripts/prefabs/pigman.lua#L338-L343)、[守卫设置](../../../raw/current/scripts/prefabs/pigman.lua#L460-L467)、[疯猪设置](../../../raw/current/scripts/prefabs/pigman.lua#L554-L562)、[科学怪猪设置](../../../raw/current/scripts/prefabs/pigman.lua#L607-L623)、[pig 定义](../../../raw/current/scripts/stategraphs/SGpig.lua#L663-L667)、[werepig 定义](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L391-L394)
- 优先使用：普通拳击及科学怪猪扑击查下节。疯猪的扑击、变身时受击与嚎叫查 [[reference/stategraphs/SGpig#sgwerepig-疯猪攻击与变身|疯猪分节]]。选行为和目标的上游区别见 [[reference/mechanisms/ai/pigbrain|猪人家族行为树]]与 [[reference/prefabs/pigman|Prefab 宿主]]。
- 重要副作用：`StartAttack` 会重启攻击冷却，攻击状态的时序事件随后才调用 `DoAttack`。三种攻击的该次调用均使用执行时的 `combat.target`，有效性、距离和命中角等检查在执行时发生。[开始攻击](../../../raw/current/scripts/components/combat.lua#L763-L768)、[目标读取与落空](../../../raw/current/scripts/components/combat.lua#L1120-L1154)、[命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1113)
- 修改边界：帧数从进入对应状态算。主模拟宿主在客户端返回分界之后才设置 SG。另有同厂月猪独用 `SGmoonpig`，其月台动作不在本页范围。[端边界](../../../raw/current/scripts/prefabs/pigman.lua#L922-L966)、[月猪分支](../../../raw/current/scripts/prefabs/pigman.lua#L1007-L1017)

## 关键流程

### SGpig 普通攻击与科学怪猪扑击

| 入口／条件 | 当前步骤与结果 | 后续／中断／证据 |
|---|---|---|
| `doattack` | 确认活着，且状态不忙，或处于非电击的 `hit`，再按 `inst.franken` 转入 `hn_attack` 或普通 `attack`。 | 带 `hit` 的允许分支看状态标签。受击时公共处理先尝试电击，普通受击动画还受恢复延迟及 `busy`／`caninterrupt`／`frozen` 门禁。[事件](../../../raw/current/scripts/stategraphs/SGpig.lua#L17-L38)、[受击处理](../../../raw/current/scripts/stategraphs/commonstates.lua#L282-L319) |
| 普通 `attack` | 入场停下并开始冷却，第 13 帧调 `DoAttack()`，即时移除 `attack`、`busy`，动画完成回 idle。 | 事件进场不保存目标快照。前摇内换目标，结算按第 13 帧的当前目标与命中检查。若此前离开攻击状态，则不能由该次状态的时序命中。[攻击态](../../../raw/current/scripts/stategraphs/SGpig.lua#L249-L273)、[结算目标](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| 科学怪猪 `hn_attack` | 入场清缓冲动作并启动冷却，动画从帧 4 起播。第 12 帧（`16 - 4`）调 `DoAttack()`，第 17 帧清运动覆盖、停止并撤 `jumping`，第 22 帧加 `caninterrupt`。 | 入场仅在有目标且目标无 `locomotor` 时按与它的平方距离计算前向运动倍数（以 1.883 截断并归一化），其余情况用 1。入态后沿用该倍数，第 12 帧从当前 `combat.target` 取命中目标。仍带 `jumping` 提前退出时清运动覆盖并停下；动画队列结束回 idle。[入场](../../../raw/current/scripts/stategraphs/SGpig.lua#L539-L565)、[时序与退出](../../../raw/current/scripts/stategraphs/SGpig.lua#L567-L609)、[结算目标](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |

### SGpig 工作、交易反馈与回家

- `CHOP` 进入 `chop` 后第 13 帧发起缓冲动作结算，`EAT` 进入 `eat` 后第 10 帧，`DROP`、`MARK` 共用 `dropitem` 的第 10 帧。交易拒绝由宿主回调直入 `refuse`。[动作表](../../../raw/current/scripts/stategraphs/SGpig.lua#L3-L15)、[砍伐与进食](../../../raw/current/scripts/stategraphs/SGpig.lua#L276-L320)、[丢弃](../../../raw/current/scripts/stategraphs/SGpig.lua#L348-L367)、[拒绝态](../../../raw/current/scripts/stategraphs/SGpig.lua#L640-L644)、[拒绝回调](../../../raw/current/scripts/prefabs/pigman.lua#L129-L134)
- `ADDFUEL` 等动作在公共 `pickup` 第 10 帧结算，`GOHOME` 在公共 `gohome` 第 4 帧。两态都播放 `pig_pickup`，可从映射及时间区别行为。选定目标后若动作被清掉，`PerformBufferedAction` 无事可做；若目标已失效，`BufferedAction:Do` 会先拒绝执行。目标还有效时，行为结果仍由对应动作函数按当前组件决定。[映射](../../../raw/current/scripts/stategraphs/SGpig.lua#L3-L15)、[状态生成](../../../raw/current/scripts/stategraphs/SGpig.lua#L640-L645)、[helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L493-L523)、[提交](../../../raw/current/scripts/entityscript.lua#L1687-L1720)、[缓冲动作门禁](../../../raw/current/scripts/bufferedaction.lua#L22-L47)

### SGwerepig 疯猪攻击与变身

- `doattack` 由公共 `OnAttack` 进入 `attack`，用同样的存活与忙／受击条件。扑入时清移动和缓冲动作，前摇动画从开头播。和科学怪猪扑击一样，只有入场目标存在且无 `locomotor` 时才按平方距离计算前向运动倍数，否则用 1；后续沿用进场记录的倍数。第 16 帧调用 `DoAttack()` 读取当时的 `combat.target`，第 21 帧清运动覆盖及 `jumping`。第 26 帧有战斗目标或命中随机分支时加 `caninterrupt`；动画队列结束，有该标签转 idle，否则转 `howl`。若尚带 `jumping` 就离开，同样清运动覆盖。[攻击事件绑定](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L9-L28)、[公共门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363)、[扑击](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L143-L214)、[结算目标](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- 切为疯猪时，`werebeast:SetWere` 先调用宿主换图，再发送 `transformwere`。活体进入 `transformWere`，加实体 `hostile` 标签，动画结束唤醒并嚎叫。变形态自身的 `attacked` 回调可转电击或 `hit` 而提前退出，退出仍设疯猪 build。[换图顺序](../../../raw/current/scripts/components/werebeast.lua#L113-L128)、[进入和受击](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L24-L28)、[变身状态](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L94-L124)
- 还原先由组件调用原工厂的复原回调换回 `SGpig`，再送 `transformnormal`。`transformNormal` 进场撤掉 `hostile`，完成后让 sleeper 入睡并进 `sleeping`，退出恢复外观并清变身覆盖符号。[复原回调](../../../raw/current/scripts/components/werebeast.lua#L130-L145)、[复原事件](../../../raw/current/scripts/stategraphs/SGpig.lua#L60-L64)、[还原状态](../../../raw/current/scripts/stategraphs/SGpig.lua#L214-L247)
- `EAT` 写在动作表并送入 `eat`，该图同时包含显式 `eat` 与 helper 生成的同名状态，两处都定在第 20 帧调用缓冲动作。进食函数会在当时检查对象及 eater，和普通图第 10 帧分开。[动作表](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L3-L7)、[显式时序](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L330-L344)、[helper 接线](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L382-L389)、[同名状态索引方式](../../../raw/current/scripts/stategraph.lua#L308-L317)、[实际吃](../../../raw/current/scripts/actions.lua#L799-L810)

### 死亡与尸体

`SGpig` 的 `death` 进场通常移除碰撞并调用 `DropDeathLoot()`，动画完成进入 `corpse`；若同时有暗影寄生托管死亡标记及世界管理组件，进场跳过该释放，动画事件交给 `ReviveHosted`。科学怪猪另设 `sg.mem.nocorpse` 及 `noparasitehost`。疯猪自身的 `death` 进场调用 `DropDeathLoot()`，动画完成使用公共尸体事件处理，组件生成掉落时会按尸体模式决定暂存还是就地释放。独立 `pigcorpse` 的数据也指定 `SGpig`。[普通死亡](../../../raw/current/scripts/stategraphs/SGpig.lua#L169-L194)、[科学怪猪限制](../../../raw/current/scripts/prefabs/pigman.lua#L632-L635)、[疯猪死亡](../../../raw/current/scripts/stategraphs/SGwerepig.lua#L47-L63)、[掉落暂存](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[尸体图配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L514-L517)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验两图在对应形态的主模拟安装，攻击目标、帧数、变身事件、工作缓冲动作与死亡交接。
- 未覆盖：月猪图、音画资源实显、暗影寄生管理器和后续尸体变异全流程。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
