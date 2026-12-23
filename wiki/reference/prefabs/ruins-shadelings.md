---
title: "休憩恐惧、熔合暗影与绝望螨"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查休憩恐惧的座椅生成和唤醒掉落、熔合暗影的裂隙放出与退场、绝望螨的追踪和爆炸。"
aliases: [ruins_shadeling, fused_shadeling, fused_shadeling_bomb, 休憩恐惧, 熔合暗影, 绝望螨, 遗迹椅暗影, 绝望螨怎么爆炸]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/ruins_shadeling.lua, prefabs/fused_shadeling.lua, prefabs/fused_shadeling_bomb.lua, prefabs/smashables.lua, prefabs/queen_torch.lua, prefabs/shadowrift_portal.lua, prefabs/worm_boss.lua, prefabs/worm_boss_util.lua, components/ruinsshadelingspawner.lua, components/riftspawner.lua, components/timer.lua, components/entitytracker.lua, components/knownlocations.lua, components/lootdropper.lua, entityscript.lua, stategraphs/SGfused_shadeling.lua, stategraphs/SGfused_shadeling_bomb.lua, languages/chinese_s.po, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 休憩恐惧、熔合暗影与绝望螨

## 快速判断

| 注册与正式简中 | 驱动及接入 |
|---|---|
| `ruins_shadeling` 休憩恐惧 | 洞穴世界组件在合格座椅处生成。工厂接死亡、模拟休眠与更新回调，无状态图或行为树。 |
| `fused_shadeling` 熔合暗影 | 暗影裂隙直接放出，实装 `SGfused_shadeling` 和 `fused_shadelingbrain`。 |
| `fused_shadeling_bomb` 绝望螨 | 熔合暗影死亡、枯萎洞穴巨虫吐出分支或其战利品可生成。实装 `SGfused_shadeling_bomb`，由追踪、移动与计时器接线驱动，无独立行为树。工厂不挂生命或战斗组件，普通攻击无法靠扣生命将其击杀。 |

查帧见[[reference/stategraphs/SGfused-shadelings|熔合暗影与绝望螨状态图]]，查跳扑、追打和绝望螨的追踪接线见[[reference/mechanisms/ai/fused_shadelingbrain|熔合暗影行为树]]。三个工厂分别返回独立实体，两个暗影的已核生成者各自直接调用本注册。 [休憩恐惧工厂](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L134-L193) · [熔合暗影接入](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L230-L257) · [绝望螨接入](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L250-L285) · [暗影与螨译名](../../../raw/current/scripts/languages/chinese_s.po#L345840-L345847) · [休憩恐惧译名](../../../raw/current/scripts/languages/chinese_s.po#L351665-L351667)

## 休憩恐惧的座椅占位和掉落

- [[reference/prefabs/ruins_chair|遗迹座椅]]模拟唤醒时排零延时尝试。[[reference/components/ruinsshadelingspawner|世界生成器]]要求无当前休憩恐惧、无掉落冷却、椅仍带 sittable 组件且没人占位，位置在 `Nightmare` 视觉节点。成功在椅坐标生成并把实体记为占位者。它有 1 点生命，留敌回调返回假，对处于疯狂判定的观察者施加中等负理智光环。 [椅的睡醒接线](../../../raw/current/scripts/prefabs/smashables.lua#L72-L87) · [占位与生成门](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L39-L57) · [光环和留敌](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L25-L33) · [组件装配](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L143-L163)
- 死亡回调播 `wake`，排第 25 帧加 `NOCLICK` 和 `notarget`，第 57 帧实际掉落后发 `ruins_shadeling_looted`，世界从此刻起计一天冷却。动画结束移除。实体构造与裂隙池变更时检查暗影裂隙，池中有暗影门户就加位面实体组件并切换掉表。常态给遗物椅蓝图及噩梦燃料，暗影裂隙打开时给蓝图及纯粹恐惧；这里用掉落时的表。 [死亡计时和事件](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L35-L56) · [两张固定表](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L13-L23) · [动态切表](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L168-L188) · [暗影门户判定](../../../raw/current/scripts/components/riftspawner.lua#L316-L323) · [冷却](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L1-L23)
- 世界监听过的椅移除时会通知当前在册恐惧退场。收到椅变为不可坐通知时，只检查该椅是否仍由当前恐惧占用，未占就退场。前一只恐惧移除只清世界引用，所以旧椅若还在场，后来拆它也可能赶走另一把椅上的新恐惧。更新时检测到水平距 `≤16` 的[[reference/prefabs/queen-torch|女王火炬]]光实体也会触发退场。已死或已退场者跳过。清醒时也播 `wake` 并在第 25 帧撤交互，睡着时直接移除，主动退场无第 57 帧掉落。模拟休眠另排 1 秒离屏检查，允许移除活体或已经处理掉落者，暂留正等掉落的尸身；提前醒来取消。实体与生成器的冷却都不入档。 [引用与椅子回调](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L20-L37) · [分别挂监听](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L39-L57) · [退场与离屏任务](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L58-L97) · [不持久化](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L159-L163) · [火炬距离](../../../raw/current/scripts/prefabs/queen_torch.lua#L17-L41) · [半径](../../../raw/current/scripts/tuning.lua#L9812-L9813) · [冷却的运行期推进](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L59-L67)

## 熔合暗影的裂隙、战利品和清理

- [[reference/prefabs/rift-portals#暗影裂隙|暗影裂隙]]在唤醒时启动出巢，三阶巢池上限为 1、3、5。子体生成回调追踪门户并进入默认 1 帧的隐形等待；初始化计时记录出生点。读档后追踪仍能解析到门户就重接移除监听，否则执行同一退场回调。门户移除时睡着就直接移除，清醒时派 `do_despawn`，关持久化并标记退场。下一次进入空闲时才转消失演出。睡眠直删和主动消失本身不掉落。若清醒个体在执行消失前被打死，仍可进死亡态并在第 12 帧生螨和掉落。 [装配与放出](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L432-L445) · [唤醒](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L238-L249) · [接子体与调速](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L41-L56) · [档位](../../../raw/current/scripts/tuning.lua#L7817-L7834) · [登记与初始化](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L63-L77) · [读档](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L106-L114) · [移除响应](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L246-L252) · [图入口](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L5-L58) · [死亡仍可结算](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L62-L101) · [消失态](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L449-L455)
- 生命 1250，基础伤害 40 加位面 10，攻击距参数 2、周期 2.5 秒。有敌时对当前目标施加较强负理智光环，对其余观察者施加中等负光环；无战斗目标时光环为零。死亡第 12 帧生成一只绝望螨并在原地结算战利品，有效死因实体给螨设追踪目标。战利品为 2 份必掉[[reference/prefabs/nightmare-fuel|纯粹恐惧]]，另分别以基础 75% 和 50% 判定各一份，概率进入通用运气计算。 [数值](../../../raw/current/scripts/tuning.lua#L7701-L7715) · [光环与掉表](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L16-L29) · [装配](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L187-L227) · [死亡结算](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L62-L101) · [运气修正和掉表结算](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) [逐项判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)

## 绝望螨的引信与爆炸

- 枯萎洞穴巨虫的吐出代码遍历吞入记录，在尾部处理占位条目时投螨。每条在普通暗影形态投 2 只、狂暴暗影投 3 只，可把当时有效敌人写入追踪；其战利品表还另列 1 只。首次生成会等 3 至不足 4.5 秒后进入出场，出场计时完成才恢复初始暂停的追踪时钟，并开 4 秒引信和提前长大的计时。实体在爆炸前可存档。读档时，存档计时覆盖构造的同名项，未保存的构造计时仍可能留着。工厂把届时存在的 `spawn_delay` 和 `finish_spawn` 剩余时间归零，构造的等待计时可与恢复的出场完成计时同时存在。若引信 `start_explosion` 已恢复，再调用同名启动会直接返回，沿用剩余时间。读档不保证重新等待完整出场和 4 秒引信。 [巨虫尾部分派](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L225-L255) · [巨虫战利品](../../../raw/current/scripts/prefabs/worm_boss.lua#L69-L81) [表的实际装配](../../../raw/current/scripts/prefabs/worm_boss.lua#L1641) · [正式译名](../../../raw/current/scripts/languages/chinese_s.po#L355310-L355312) · [出场、引信与追踪](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L58-L90) [构造计时](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L255-L283) · [读档后处理](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L198-L206) · [默认持久化](../../../raw/current/scripts/entityscript.lua#L222) · [计时器的存读合并](../../../raw/current/scripts/components/timer.lua#L122-L142) · [同名计时拒绝启动](../../../raw/current/scripts/components/timer.lua#L36-L54) · [引信常数](../../../raw/current/scripts/tuning.lua#L7712-L7715)
- 引信到点，螨以当时位置起爆。半径 3 内收 `_combat`，排暗影阵营、装饰、离场、`NOCLICK`、FX 和玩家鬼魂。筛中的实体各自接收 `GetAttacked`，输入 50 普通、20 位面，当前爆炸实体为施害者。中心结算同时计划三枚[[reference/prefabs/eye_charge#速爆弹fusedshadelingquickfusebomb|速爆弹]]，本体当下退出场景并停存档，0.2 秒后移除。速爆弹按自己的 35 帧任务调用同一伤害例程；本体有 `explosive` 标签，速爆弹的工厂未加此标签。[[reference/prefabs/groundpoundring_fx|爆点特效]]、[[reference/prefabs/crabking_claw_shadow|爆炸焦痕]]负责表现。螨身上的长大特效还是另一条非专服本地子实体链。 [中心与分弹](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L93-L140) · [本体标签及本地子实体](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L217-L248) · [速爆弹工厂](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L321-L371) · [计时驱动](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L176-L195) · [其它注册](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L450-L453)

## 验证记录

- Steam build 26474873 静态核对三项注册及直接生成者、座椅占位的生成门、两种退出链、掉落和爆炸计时。未实测临界帧、读档后计时同拍或碰撞，未展开门户全图选址、枯萎洞穴巨虫完整逻辑及外围 FX。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/shadow-creatures-index|梦魇与暗影生物]]。
