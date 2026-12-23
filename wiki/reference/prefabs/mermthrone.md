---
title: "皇家地毯与皇家手工套装（mermthrone）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "皇家手工套装交齐材料后替换成皇家地毯并登记王座。候选鱼人吃够食物且到位后才开始变身。成为主王座后禁锤并移除可燃组件，王离场后恢复。"
aliases: ["mermthrone", "皇家地毯", "mermthrone_construction", "皇家手工套装", "鱼人王座", "皇家地毯怎么建", "鱼人选王", "鱼人王座候选", "鱼人王座拆除", "mermthrone_construction_placer"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mermthrone.lua", "components/mermkingmanager.lua", "components/mermcandidate.lua", "prefabs/merm.lua", "prefabs/wurt.lua", "brains/mermbrain.lua", "stategraphs/SGmerm.lua", "entityscript.lua", "recipes.lua", "constants.lua", "languages/chinese_s.po", "prefabutil.lua", "components/playercontroller.lua", "components/placer.lua", "components/builder.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 皇家地毯与皇家手工套装

## 快速判断

- 先在沼泽放置皇家手工套装，再交齐海带叶、猪皮和牛毛。完工事件把皇家地毯登记给本世界，地毯能成为鱼人王的主王座。[摆放](../../../raw/current/scripts/recipes.lua#L61-L64) [配方](../../../raw/current/scripts/recipes.lua#L108) [完工](../../../raw/current/scripts/prefabs/mermthrone.lua#L17-L31) [登记](../../../raw/current/scripts/components/mermkingmanager.lua#L27-L38)
- 王座未烧且无王尸堵住时可接收候选。成功选王后，主王座禁锤、卸下可燃与火传播组件。王实体移除后，仍在的主王座可恢复使用。[候选门禁](../../../raw/current/scripts/components/mermkingmanager.lua#L176-L206) [王座资格](../../../raw/current/scripts/components/mermkingmanager.lua#L216-L229) [主座变化](../../../raw/current/scripts/prefabs/mermthrone.lua#L145-L171) [离场](../../../raw/current/scripts/components/mermkingmanager.lua#L47-L65)

## 皇家手工套装

`mermthrone_construction` 实显「皇家手工套装」。沃特的 `merm_builder` 标签可用科技 1 的科学配方，木板 5、绳子 5，在沼泽地皮放置该施工实体。配方指定的本地预览为 `mermthrone_construction_placer`，无独立显示名。[注册](../../../raw/current/scripts/prefabs/mermthrone.lua#L252-L254) [预览入口](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1568) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348145-L348147) [沃特标签](../../../raw/current/scripts/prefabs/wurt.lua#L408) [地皮检查](../../../raw/current/scripts/recipes.lua#L61-L64) [配方](../../../raw/current/scripts/recipes.lua#L108) [木板](../../../raw/current/scripts/languages/chinese_s.po#L342320-L342322) [绳子](../../../raw/current/scripts/languages/chinese_s.po#L351580-L351582) [科技](../../../raw/current/scripts/constants.lua#L1245)

鼠标左击命中 HUD 时，控制器先取消摆放并返回。进入放置分支后，鼠标左击和手柄动作键 `CONTROL_CONTROLLER_ACTION` 都在 `can_build` 为假时才调用失败回调。有预览时，普通动作键 `CONTROL_ACTION` 还会在缺建造 Replica 或建造者正忙时调用该回调。三处都把预览实体传给 `onfailedplacement`。回调在实体字段 `placer.mouse_blocked` 为真时直接返回。原版 Lua 中只找到遮挡状态写入组件字段 `placer.components.placer.mouse_blocked`。回调继续执行且玩家有 `talker` 时，沃特会说「这地方不适合沼泽之王！」。[鼠标分支](../../../raw/current/scripts/components/playercontroller.lua#L4760-L4779) [手柄键接线](../../../raw/current/scripts/components/playercontroller.lua#L672-L673) [手柄放置](../../../raw/current/scripts/components/playercontroller.lua#L797-L816) [普通动作键接线](../../../raw/current/scripts/components/playercontroller.lua#L632-L636) [普通动作键放置](../../../raw/current/scripts/components/playercontroller.lua#L2322-L2331) [回调槽](../../../raw/current/scripts/prefabutil.lua#L40-L46) [组件字段](../../../raw/current/scripts/components/placer.lua#L522-L531) [失败回调](../../../raw/current/scripts/prefabs/mermthrone.lua#L242-L249) [沃特台词](../../../raw/current/scripts/languages/chinese_s.po#L295075-L295077)

确认放置时主模拟生成配方产物，也就是带施工组件的套装实体。其施工容器收海带叶 20、猪皮 10、牛毛 15，各项够量时将工地替换为皇家地毯，再向世界发 `onthronebuilt`。施工态受锤会停止施工，敲完 4 点工作量时先走通常建筑掉落、另退已交材料，随后移除工地。[实际产物](../../../raw/current/scripts/components/builder.lua#L723-L727) [施工态接线](../../../raw/current/scripts/prefabs/mermthrone.lua#L124-L137) [材料表](../../../raw/current/scripts/recipes.lua#L1535) [施工进度](../../../raw/current/scripts/prefabs/mermthrone.lua#L17-L31) [锤击与退料](../../../raw/current/scripts/prefabs/mermthrone.lua#L41-L71)

## 皇家地毯与选王

`mermthrone` 实显「皇家地毯」，挂 `mermthrone` 标签。完工登记后，本世界已有活王时跳过主动寻找。否则尝试从王座 50 内找活的、未登记为候选的鱼人，排除玩家、鱼人王和守卫。鱼人的行为也可发现附近带王座标签的实体，再向同一管理器申请。[注册](../../../raw/current/scripts/prefabs/mermthrone.lua#L252) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348140-L348142) [标签](../../../raw/current/scripts/prefabs/mermthrone.lua#L208) [完工登记](../../../raw/current/scripts/components/mermkingmanager.lua#L27-L32) [主动寻找](../../../raw/current/scripts/components/mermkingmanager.lua#L155-L174) [活王门禁](../../../raw/current/scripts/components/mermkingmanager.lua#L282-L286) [行为入口](../../../raw/current/scripts/brains/mermbrain.lua#L160-L171)

- **登记候选。** 每张合格地毯只有一个候选位。申请要有有效地毯，未燃烧、未烧焦，且半径 0.1 内没有可点击的鱼人王尸体。暗影随从不参与。管理器若已有王引用也会拒绝新候选，因而死亡动画仍挂着王时要等实体离场。[登记](../../../raw/current/scripts/components/mermkingmanager.lua#L176-L193) [尸体门禁](../../../raw/current/scripts/components/mermkingmanager.lua#L216-L229) [死亡与移除](../../../raw/current/scripts/components/mermkingmanager.lua#L41-L65)
- **变身。** 只有已登记候选吃下的食物才计入其饱食值，默认累计至少 50。进入变身还要求与所属地毯的水平距离严格小于 0.5，且没有别的候选正在变身。变身动画结束发到位事件，管理器重查候选及其王座引用后换成鱼人王，将该地毯记为主王座并清理其他候选。组件协议详见 [[reference/components/mermkingmanager|鱼人王管理器]]，即位后的进食、贸易与召卫见 [[reference/prefabs/mermking|鱼人之王]]。[饱食计入](../../../raw/current/scripts/prefabs/merm.lua#L1192-L1198) [门槛](../../../raw/current/scripts/components/mermcandidate.lua#L1-L19) [位置和并发](../../../raw/current/scripts/components/mermkingmanager.lua#L195-L214) [水平距离比较](../../../raw/current/scripts/entityscript.lua#L1433-L1441) [状态图](../../../raw/current/scripts/stategraphs/SGmerm.lua#L333-L356) [到位重查](../../../raw/current/scripts/components/mermkingmanager.lua#L12-L25) [换王](../../../raw/current/scripts/components/mermkingmanager.lua#L123-L152)

## 主王座与拆除

普通皇家地毯有 4 点锤击工作量和可燃组件。主王座收到选王事件后禁锤，卸下可燃和火传播，换占用地图标。王实体移除让管理器广播恢复，仍有该地毯时恢复锤击与点燃资格。锤拆、烧尽、拆解和已登记地毯的直接移除会通知管理器。主王座另有拆解配方，若实际触发主王座销毁，管理器清主座并对仍在场且存活的王调用击杀。套装和地毯都保存正在燃烧或已经烧焦的状态，载入按已烧焦处理。[成品锤击](../../../raw/current/scripts/prefabs/mermthrone.lua#L219-L232) [主座状态](../../../raw/current/scripts/prefabs/mermthrone.lua#L145-L171) [恢复事件](../../../raw/current/scripts/components/mermkingmanager.lua#L41-L65) [销毁通知](../../../raw/current/scripts/prefabs/mermthrone.lua#L33-L39) [敲完](../../../raw/current/scripts/prefabs/mermthrone.lua#L59-L63) [移除补发](../../../raw/current/scripts/prefabs/mermthrone.lua#L174-L184) [拆解配方](../../../raw/current/scripts/recipes.lua#L1650) [主座销毁](../../../raw/current/scripts/components/mermkingmanager.lua#L99-L120) [火态存读](../../../raw/current/scripts/prefabs/mermthrone.lua#L80-L90)

## 验证记录

- 源码核验两形态、施工与毁坏、候选资格、到位变身和主王座保护。
- Steam build 26797476 复核套装的配方预览、沼泽门禁、失败提示和施工替换及简中名称。原有关键 Lua 沿用。
- 未展开鱼人王本体交易、王室装备和分片同步。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
