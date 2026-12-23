---
title: "长猪、暴食碎肉与生火腺减益（meats）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "meats.lua 的长猪三态、暴食肉碎两态与火腺减益。覆盖默认关闭的长猪死亡生成门禁、模式碎肉的鸟类与烤制入口、火腺的温度修正。"
aliases: [humanmeat, humanmeat_cooked, humanmeat_dried, quagmire_smallmeat, quagmire_cookedsmallmeat, mitegland_debuff, 长猪, 熟长猪, 长猪肉干, 暴食肉碎, 熟碎肉, 火腺温度减益]
tags: [prefab, item, food, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [components/cookable.lua, components/cooker.lua, components/debuffable.lua, components/dryer.lua, components/lootdropper.lua, components/temperature.lua, constants.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/birds.lua, prefabs/meats.lua, stategraphs/SGwilson.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 长猪、暴食碎肉与生火腺减益（meats）

## 快速判断

- 长猪三态是 `common` 构造的肉类物品。默认 `HUMAN_MEAT_ENABLED = false`，玩家死亡的生长猪分支因此不执行；生品仍有烤制与晾晒目标。[默认开关](../../../raw/current/scripts/constants.lua#L2304-L2306)、[死亡分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3742-L3774)、[物品定义](../../../raw/current/scripts/prefabs/meats.lua#L228-L284)
- 暴食肉碎与熟碎肉各有注册，并走活动服务端后置函数。公用脚本可定位暴食鸽子的掉落候选、鸽子和肉碎的烤制出口。[模式工厂](../../../raw/current/scripts/prefabs/meats.lua#L670-L691)、[鸟类掉落](../../../raw/current/scripts/prefabs/birds.lua#L319-L328)、[鸟类烤制](../../../raw/current/scripts/prefabs/birds.lua#L351-L352)
- 生火腺的 `mitegland_debuff` 是独立的主模拟状态实体，给目标加体温目标值修正。火腺物品与食用链见 [[reference/prefabs/mitegland#生火腺的灼烧-debuff|生火腺的灼烧 debuff]]。[火腺食用回调](../../../raw/current/scripts/prefabs/meats.lua#L782-L800)、[状态工厂](../../../raw/current/scripts/prefabs/meats.lua#L832-L899)

## 注册与构造

`prefablist` 载入 `meats`。五项物品从 `common` 取得两端通用的动画、浮水与网络外壳，主模拟挂肉类 `edible`、库存、保质等组件，随后运行对应工厂分支。完整公用装配可查 [[reference/prefabs/meat|肉类共用工厂]]。[加载](../../../raw/current/scripts/prefablist.lua#L744)、[共用构造](../../../raw/current/scripts/prefabs/meats.lua#L142-L226)

| 注册名与名称 | 构造与分支 | 生成或转换 |
|---|---|---|
| `humanmeat` 长猪 | 生肉动画，挂 `selfstacker`。原版常量下生命／饥饿／理智基础值 −20／+12.5／−33，保质 6 天，快干 1 天。[注册](../../../raw/current/scripts/prefabs/meats.lua#L924)、[工厂](../../../raw/current/scripts/prefabs/meats.lua#L228-L247)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L346780-L346782) | 普通死亡结算分支或 WX-78 备份机体尝试失败分支中，开启开关才往库存给一块，然后调用死亡掉落。两套出口分别在步行死亡和下坐骑死亡路径。[步行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3742-L3774)、[下坐骑](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3881-L3912) |
| `humanmeat_cooked` 熟长猪 | 熟肉动画，基础值 −3／+18.75／−33，保质 15 天。[注册](../../../raw/current/scripts/prefabs/meats.lua#L925)、[工厂](../../../raw/current/scripts/prefabs/meats.lua#L250-L267)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L346785-L346787) | 生长猪的 `cookable.product`；通用烤制走产品键生成。[产品键](../../../raw/current/scripts/prefabs/meats.lua#L228-L230)、[烤制](../../../raw/current/scripts/components/cookable.lua#L18-L35) |
| `humanmeat_dried` 长猪肉干 | 晾架干肉动画，基础值 −3／+12.5／−15，保质 20 天。[注册](../../../raw/current/scripts/prefabs/meats.lua#L926)、[工厂](../../../raw/current/scripts/prefabs/meats.lua#L270-L283)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L346790-L346792) | 生长猪的 `dryable.product`；晾干后收取会生成该产品。[产品键](../../../raw/current/scripts/prefabs/meats.lua#L228-L230)、[收取](../../../raw/current/scripts/components/dryer.lua#L314-L326) |
| `quagmire_smallmeat` 肉碎 | 共用工厂给生动画、`catfood`／`rawmeat` 与烤制产品键，主模拟再调用 `master_postinit_smallmeat`。[注册](../../../raw/current/scripts/prefabs/meats.lua#L927)、[工厂](../../../raw/current/scripts/prefabs/meats.lua#L670-L679)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351115-L351117) | `quagmire_pigeon` 工厂在对应分支登记为随机掉落，1 个抽取名额；表经掉落组件消费。[鸽子注册](../../../raw/current/scripts/prefabs/birds.lua#L440)、[掉落表](../../../raw/current/scripts/prefabs/birds.lua#L319-L328)、[抽取](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) |
| `quagmire_cookedsmallmeat` 熟碎肉 | 共用工厂给熟动画，主模拟再调用 `master_postinit_cookedsmallmeat`。[注册](../../../raw/current/scripts/prefabs/meats.lua#L928)、[工厂](../../../raw/current/scripts/prefabs/meats.lua#L682-L691)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L350265-L350267) | 肉碎与暴食鸽子都配置这条烤制产品键，能否起火烤制还要看具体模式与烤炉入口。[肉碎](../../../raw/current/scripts/prefabs/meats.lua#L670-L677)、[鸟类](../../../raw/current/scripts/prefabs/birds.lua#L351-L352)、[烤制门禁](../../../raw/current/scripts/components/cooker.lua#L12-L28) |
| `mitegland_debuff` | 独立隐形实体；主模拟装 `debuff` 与 `timer`，非主模拟若直接构造会调度 0 秒后移除。简中无独立名称键，状态提示有角色台词译文。[注册](../../../raw/current/scripts/prefabs/meats.lua#L934)、[工厂](../../../raw/current/scripts/prefabs/meats.lua#L869-L899)、[威尔逊台词简中](../../../raw/current/scripts/languages/chinese_s.po#L6875-L6887) | 吃生火腺的食者未配置 `eatsrawmeat` 时请求添加；通过效果启用、非死亡／鬼魂门禁后，首次同键生成。[食用回调](../../../raw/current/scripts/prefabs/meats.lua#L782-L800)、[添加门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[同键生成](../../../raw/current/scripts/components/debuffable.lua#L95-L108) |

长猪数值以 [基础食物常量](../../../raw/current/scripts/tuning.lua#L2032-L2070) 换算，三维实收受食者和鲜度结算影响。

## 关联机制导航

| 对象 | 接入与清理 | 入口 |
|---|---|---|
| 火腺体温修正 | 有温度组件时，附着挂 `mitegland_debuff` 键的 +60 修正，改变体温结算的目标值。到期或宿主死亡后脱离，移除对应来源。同键重施把 60 秒计时重开，保留原台词节拍。 | [附着、脱离、续期](../../../raw/current/scripts/prefabs/meats.lua#L832-L866)、[配置](../../../raw/current/scripts/tuning.lua#L5843-L5844)、[温度来源](../../../raw/current/scripts/components/temperature.lua#L198-L229)、[温度消费](../../../raw/current/scripts/components/temperature.lua#L367-L368)、[[reference/prefabs/mitegland#生火腺的灼烧-debuff|宿主与体温机制]] |
| 火腺表现 | 附着后首跳 5 秒、之后每 10 秒，有 `talker` 且存活的目标在有 `idle` 标签时说台词。脱离时目标仍有效、有温度和台词组件且存活才发结束台词。 | [台词触发](../../../raw/current/scripts/prefabs/meats.lua#L826-L855) |
| 暴食活动后置 | 暴食模式下公用 `common` 先走活动通用后置，两项碎肉主模拟各自再走专属活动后置。活动包在本快照缺失，活动后置后的实际组件、食用值和烹饪效果待核。 | [通用后置门禁](../../../raw/current/scripts/prefabs/meats.lua#L213-L219)、[专属后置](../../../raw/current/scripts/prefabs/meats.lua#L670-L691)、[活动文件加载](../../../raw/current/scripts/entityscript.lua#L77-L87)、[[reference/prefabs/quagmire-world]] |

## 常见陷阱与限制

- 长猪保留注册、名称和转换能力，死亡入口还要检查全局开关与状态图路径。藤蔓救援、成功切换备份机体、可复活遗体等有各自的分支。[常量](../../../raw/current/scripts/constants.lua#L2304-L2306)、[死亡状态分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3742-L3774)、[坐骑死亡出口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3881-L3912)

## 验证记录

- 源码审阅（Steam build 26797476）覆盖六项注册、名称、长猪条件生成与转换、暴食公共入口、火腺状态施加与清理。
- 暴食活动服务端包缺失。未覆盖活动最终食用配置、跨档重挂与死亡生成路径实测。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
