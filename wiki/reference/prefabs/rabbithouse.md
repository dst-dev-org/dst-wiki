---
title: "兔屋（rabbithouse）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "兔屋管理单个兔人住户。按洞穴相位、酸雨结束和住户变异追踪开门回家，并定位重生、皮肤光晕和拆除。"
aliases: ["rabbithouse", "rabbithouse_placer", "兔屋", "兔屋刷兔人", "酸雨结束兔人出门", "兔人回巢", "rabbithouse_carrat", "rabbithouse_hallowed", "rabbithouse_yule", "胡萝卜村舍", "胡萝卜石棺", "倒挂树屋"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rabbithouse.lua", "languages/chinese_s.po", "prefabutil.lua", "recipes.lua", "tuning.lua", "components/spawner.lua", "worldsettingsutil.lua", "components/worldsettingstimer.lua", "worldsettings_overrides.lua", "prefabs/bunnyman.lua", "brains/bunnymanbrain.lua", "brains/vampirebunnybrain.lua", "stategraphs/SGbunnyman.lua", "actions.lua", "components/workable.lua", "components/lootdropper.lua", "standardcomponents.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 兔屋（rabbithouse）

## 快速判断

- 职责与适用：普通兔屋有住户时，在洞穴白昼结束时排队开门，洞穴非白昼期间结束酸雨也可走同一门任务。住进吸血兔人会改变房屋监听的洞穴相位。屋内、屋外和等待重生是三种不同状态。[时相与酸雨](../../../raw/current/scripts/prefabs/rabbithouse.lua#L72-L143)、[住户状态](../../../raw/current/scripts/components/spawner.lua#L212-L244)
- 优先使用：先在出门、归巢与重生一节辨别住户状态，再按相位或酸雨事件查排门。[依据](../../../raw/current/scripts/prefabs/rabbithouse.lua#L72-L143)
- 重要副作用：调整世界的兔人设置会改变重生定时。新屋的首住户通过初始化直接认领，建造或读档期间还会单独按当前相位判断是否放出屋内住户。[首住户](../../../raw/current/scripts/prefabs/rabbithouse.lua#L101-L157)、[重生接线](../../../raw/current/scripts/prefabs/rabbithouse.lua#L237-L242)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2091-L2106)
- 修改边界：地图外观和结构标签在端分界前接入，放兔、烧拆和存档由服务端处理。[入口](../../../raw/current/scripts/prefabs/rabbithouse.lua#L198-L271)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `rabbithouse` 兔屋 | `fn` 建立网络实体、障碍物理、结构与地图外观，`SetPristine` 后只在服务端安装拆除、燃烧、生成与存读档逻辑 | 炼金引擎级 `SCIENCE_TWO` 配方为木板 4、胡萝卜 10、兔绒 4。[注册和配置](../../../raw/current/scripts/prefabs/rabbithouse.lua#L198-L271)、[配方](../../../raw/current/scripts/recipes.lua#L583)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L351220-L351222) |
| `rabbithouse_placer` | 同文件经 `MakePlacer` 返回摆放预览 | 预览使用 `rabbit_house` 的 `idle`；摆放组件由预览工厂安装。[工厂返回](../../../raw/current/scripts/prefabs/rabbithouse.lua#L270-L271)、[预览 helper](../../../raw/current/scripts/prefabutil.lua#L1-L64) |

## 出门、归巢与重生

1. **首住户和后续重生。** 构造把 `bunnyman` 配给 `spawner` 并取消初建计时。若无住户、无等待定时且有子体名，`oninit` 尝试实例化兔人、认领并收进屋内。失去住户或住户脱离归属后，组件才安排后续重生，默认 1 个游戏日。关闭世界的兔人生成设置会停走该计时。到期直接进 `ReleaseChild`，可以生成新住户并放出，独立于房屋的相位监听。[配置](../../../raw/current/scripts/prefabs/rabbithouse.lua#L237-L242)、[首住户](../../../raw/current/scripts/prefabs/rabbithouse.lua#L145-L157)、[失去住户](../../../raw/current/scripts/components/spawner.lua#L186-L209)、[组件放出](../../../raw/current/scripts/components/spawner.lua#L230-L292)、[重生计时](../../../raw/current/scripts/worldsettingsutil.lua#L156-L209)、[停走](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L100)、[时长](../../../raw/current/scripts/tuning.lua#L6060-L6063)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2091-L2106)
2. **普通住户。** `stopcaveday` 事件为仍有住户、未烧焦的兔屋安排 1 至不足 3 秒后出门；洞穴非白昼时酸雨结束也会调用同一入口。初始化检查遇到洞穴非白昼或着火，可直接放出当时在屋内的住户。普通兔人 Brain 有酸雨归巢和白昼归巢分支，白昼分支还检查 `beardlord`，酸雨中可出现兔人出门后再尝试回去。[兔屋门任务](../../../raw/current/scripts/prefabs/rabbithouse.lua#L72-L119)、[Brain 回家动作](../../../raw/current/scripts/brains/bunnymanbrain.lua#L94-L113)、[归巢分支](../../../raw/current/scripts/brains/bunnymanbrain.lua#L178-L194)
3. **吸血兔人。** 变异消息按住户的归属接到 `EnableVampireBunnyHouse`。房屋改监听 `stopcavenight`，停止此模式下的酸雨结束监听。事件在有住户且屋未烧焦时延迟 2 至不足 6 秒出门，初始化时在洞穴白昼或着火可直接放出。住户失去后恢复普通模式。吸血兔人 Brain 则在洞穴非白昼尝试归巢。[归属和变异](../../../raw/current/scripts/prefabs/bunnyman.lua#L406-L423)、[变异接线](../../../raw/current/scripts/prefabs/bunnyman.lua#L484-L495)、[房屋门禁](../../../raw/current/scripts/prefabs/rabbithouse.lua#L86-L143)、[吸血兔人归巢](../../../raw/current/scripts/brains/vampirebunnybrain.lua#L17-L55)
4. **动作落地。** 两种 Brain 的 `GOHOME` 都交兔人 SG 执行，动作调用目标的 `spawner:GoHome`。组件只让管理的该住户进屋，设置父实体并将其移出场景。未烧焦时出门会恢复住户生命，派发 `onvacatehome` 并按 `drownable` 检查落点。[SG 动作](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L1-L12)、[SG 执行](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L573-L582)、[动作分派](../../../raw/current/scripts/actions.lua#L2957-L2967)、[入屋](../../../raw/current/scripts/components/spawner.lua#L295-L320)、[出门回调](../../../raw/current/scripts/prefabs/rabbithouse.lua#L26-L40)

## 拆除、燃烧与存档

- 常态锤击工作量为 4。最后一锤熄火、清门任务、尝试放出屋内住户、结算返料并生成木质倒塌效果。普通返料按配方各半向上取整，为木板 2、胡萝卜 5、兔绒 2，烧焦后再锤按配方四分之一向上取整。点燃会先尝试放出住户；烧尽置工作量为 1，停用地图图标和生成组件。通用燃烧回调在屋已存在超过 5 秒且组件仍有入居住户时会先尝试放出，房屋自己的烧尽监听还取消待执行的相位检查及门任务，清理皮肤光晕。[锤拆](../../../raw/current/scripts/prefabs/rabbithouse.lua#L42-L70)、[点燃和烧尽](../../../raw/current/scripts/prefabs/rabbithouse.lua#L159-L195)、[锤击配置](../../../raw/current/scripts/prefabs/rabbithouse.lua#L230-L235)、[锤击顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[掉落结算](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[返料系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[通用烧尽](../../../raw/current/scripts/standardcomponents.lua#L52-L110)
- 燃烧中的屋保存为烧焦，载入烧焦记录时执行烧尽回调。屋内兔人保存实体记录，屋外兔人通过 GUID 回连。旧档的重生延迟由 `OnPreLoad` 迁移到世界设置定时器。[房屋存读档](../../../raw/current/scripts/prefabs/rabbithouse.lua#L159-L195)、[室内实体记录](../../../raw/current/scripts/components/spawner.lua#L152-L183)、[室外引用](../../../raw/current/scripts/components/spawner.lua#L212-L224)、[迁移](../../../raw/current/scripts/worldsettingsutil.lua#L182-L190)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `spawner`、`homeseeker`、`worldsettingstimer` | 单住户所有权、进出屋和重生定时。落点由组件搜索，必要时回退到随机偏移 | [[reference/components/spawner]]、[[reference/components/homeseeker]]、[[reference/components/worldsettingstimer]]、[[reference/prefabs/pighouse]]。[认领和放出](../../../raw/current/scripts/components/spawner.lua#L230-L292)、[挂载](../../../raw/current/scripts/prefabs/rabbithouse.lua#L237-L242) |
| `bunnyman` | 兔屋把 `bunnyman` 配为住户 | 住户的招募与形态变化见 [[reference/prefabs/bunnyman|兔人]]。[住户配置](../../../raw/current/scripts/prefabs/rabbithouse.lua#L237-L242) |
| 拆除、燃烧、倒塌和作祟 | 使用 `workable`、`lootdropper`、建筑的燃烧和传播 helper；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作。锤拆生成木质 `collapse_big` | [[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/hauntable]]、[[reference/prefabs/collapse_big]]。[接线](../../../raw/current/scripts/prefabs/rabbithouse.lua#L219-L270)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[锤拆特效](../../../raw/current/scripts/prefabs/rabbithouse.lua#L42-L62) |
| 兔绒 | 配方材料和返料，由独立物品页说明 | [[reference/prefabs/manrabbit-tail]]。[配方](../../../raw/current/scripts/recipes.lua#L583) |
| 兔屋皮肤 | 胡萝卜村舍 `rabbithouse_carrat`、胡萝卜石棺 `rabbithouse_hallowed`、倒挂树屋 `rabbithouse_yule` 由皮肤工厂注册。倒挂树屋的光晕由皮肤初始化在非预览且未烧焦的屋上生成并挂父实体，清除皮肤和烧尽时显式移除，锤击则为光晕播放受击动画 | [[reference/prefabs/rabbithouse_yule_glow_fx|倒挂树屋光晕]]。[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10224-L10256)、[基础设施映射](../../../raw/current/scripts/prefabskins.lua#L1564-L1569)、[特效初始化和清理](../../../raw/current/scripts/prefabskin.lua#L1782-L1803)、[烧尽清理](../../../raw/current/scripts/prefabs/rabbithouse.lua#L177-L190)、[受击动画](../../../raw/current/scripts/prefabs/rabbithouse.lua#L60-L68)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L410105-L410117) |

## 验证记录

- 核验主体、预览、配方和简中名，追踪普通与变异住户的相位、酸雨、归巢、重生及烧毁，核验倒挂树屋光晕的生成与移除。
- 未覆盖兔人全行为、逐款皮肤表现和相位切换同帧处理的实机表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
