---
title: "草鳄鱼（grassgator）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查草鳄鱼从大树干生成、受击追击、下潜换到浅水、抖落树枝和死亡掉落。"
aliases: [grassgator, 草鳄鱼, 草鳄, 草鳄鱼怎么刷, 草鳄鱼下潜, 草鳄鱼掉树枝]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/grassgator.lua, prefabs/watertree_pillar.lua, components/childspawner.lua, components/amphibiouscreature.lua, components/lootdropper.lua, prefabs/meats.lua, stategraphs/SGgrassgator.lua, worldsettingsutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 草鳄鱼（grassgator）

## 快速判断

- [[reference/prefabs/ocean-tree-pillar|大树干]]的子代生成器负责放出草鳄鱼。生成后从树干周边高处落下。草鳄鱼受击可反击，[[reference/mechanisms/ai/grassgatorbrain|行为树]]处理追击、逃离和游荡，深水换点由定时检查和[[reference/stategraphs/SGgrassgator|状态图]]接力。[生成回调](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L79-L99)、[子代配置](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L477-L489)、[受击](../../../raw/current/scripts/prefabs/grassgator.lua#L36-L47)、[周期检查](../../../raw/current/scripts/prefabs/grassgator.lua#L260-L268)

## 注册与生成

`grassgator` 简中显示为草鳄鱼。网络实体预置 `grassgator`、`largecreature` 等标签，非主模拟在 `SetPristine` 后返回。主模拟装 `SGgrassgator` 与 `grassgatorbrain`，默认生命 1000、普通伤害 50，食性为蔬菜类，另装舔盐与水陆转换组件。[注册](../../../raw/current/scripts/prefabs/grassgator.lua#L273)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L346145-L346147)、[分端](../../../raw/current/scripts/prefabs/grassgator.lua#L148-L178)、[主模拟](../../../raw/current/scripts/prefabs/grassgator.lua#L180-L194)、[组件及驱动](../../../raw/current/scripts/prefabs/grassgator.lua#L212-L242)、[数值](../../../raw/current/scripts/tuning.lua#L6337-L6350)

- 大树干的 `childspawner` 默认总上限为 1，内外子代都计数。释放和再生的基础配置分别为 30 秒、120 秒，外置世界设置计时处理实际周期。启用放出会把首次释放剩余时间设为 0，宿主正休眠则可先排到唤醒再生成。关闭草鳄鱼开关时，构造把巢内数量清零并关闭相应计时。[大树干装配](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L477-L489)、[启用放出](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L504-L506)、[上限计算](../../../raw/current/scripts/components/childspawner.lua#L169-L188)、[首次时限](../../../raw/current/scripts/components/childspawner.lua#L262-L269)、[世界计时](../../../raw/current/scripts/worldsettingsutil.lua#L34-L58)、[启用参数](../../../raw/current/scripts/worldsettingsutil.lua#L87-L121)、[时段](../../../raw/current/scripts/tuning.lua#L19-L20)、[常量](../../../raw/current/scripts/tuning.lua#L6347-L6350)
- 生成偏移距树干 6 到不足 16，直接使用覆盖函数给出的偏移，跳过通用的可走点搜寻。放出回调把草鳄鱼传到该水平位置高 35，发 `startfalling` 并记下树干坐标。随后 `TakeOwnership` 把它登记为在外子代并绑定家园。死亡或移除会注销在外登记，缺员才有再生空间。[落点与回调](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L79-L99)、[偏移优先及回调](../../../raw/current/scripts/components/childspawner.lua#L532-L573)、[家园与登记](../../../raw/current/scripts/components/childspawner.lua#L457-L474)、[放出扣数](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[注销监听](../../../raw/current/scripts/components/childspawner.lua#L38-L43)、[注销与更新](../../../raw/current/scripts/components/childspawner.lua#L739-L749)

## 水陆移动与掉落

- 两栖组件入水切海上动画 bank、加 `swimming`，跑速改为 3.5，跳距改为 4。离水切回陆地 bank，回调恢复陆跑 6.5 与已记录的跳距。每 2 秒另检查脚下水域，符合下潜条件时才由状态图搜索并搬到浅水。树干家园与浅水换点分别由行为树游荡和状态图消费。[进出海钩子](../../../raw/current/scripts/components/amphibiouscreature.lua#L83-L107)、[速度与跳距](../../../raw/current/scripts/prefabs/grassgator.lua#L222-L264)、[速度常量](../../../raw/current/scripts/tuning.lua#L6337-L6341)、[浅水检查](../../../raw/current/scripts/prefabs/grassgator.lua#L86-L112)
- `shed` 起始计时为半个完整游戏日加零到不足半日。计时到点只置 `shed_ready`，由状态图在空闲时消费。存档写就绪标志和仍存在的计时剩余量，实体加载有就绪字段先用它，否则按所存剩余时间设回计时器。[建立计时](../../../raw/current/scripts/prefabs/grassgator.lua#L207-L210)、[就绪及存读](../../../raw/current/scripts/prefabs/grassgator.lua#L55-L83)、[计时常量](../../../raw/current/scripts/tuning.lua#L6345-L6346)、[空闲消费](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L77-L92)
- 死亡正常战利品表为 7 份[[reference/prefabs/plantmeat|叶肉]]、2 草、2 树枝。生成掉落表时若正燃烧或带 `burnt`，改用 7 份叶肉表，实时掉出路径再换成熟叶肉。普通死亡若通过公共留尸条件，入态可先将战利品存进尸体。[两套表](../../../raw/current/scripts/prefabs/grassgator.lua#L20-L21)、[掉落表门禁](../../../raw/current/scripts/prefabs/grassgator.lua#L49-L53)、[生成时使用回调](../../../raw/current/scripts/components/lootdropper.lua#L186-L191)、[火中掉落换名](../../../raw/current/scripts/components/lootdropper.lua#L415-L444)、[熟叶肉注册](../../../raw/current/scripts/prefabs/meats.lua#L917)、[入态结算](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L186-L205)

## 验证记录

- Steam build 26474873 静态核对生成器、两栖状态、战利品与计时存读。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
