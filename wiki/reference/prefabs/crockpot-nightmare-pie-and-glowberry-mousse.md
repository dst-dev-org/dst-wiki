---
title: "恐怖国王饼与发光浆果慕斯（nightmarepie、glowberrymousse）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "恐怖国王饼用两份噩梦燃料、生熟土豆之一和生熟洋葱之一，在食用回调中以两项百分比为目标调整生命和理智。发光浆果慕斯要求发光浆果或至少两份小发光浆果，另需至少 2 点水果值并排除肉和不可食值，进食后生成或续时强光代理。两道基础菜均登记在便携烹饪锅。"
aliases: [nightmarepie, nightmarepie_spice_garlic, nightmarepie_spice_sugar, nightmarepie_spice_chili, nightmarepie_spice_salt, glowberrymousse, glowberrymousse_spice_garlic, glowberrymousse_spice_sugar, glowberrymousse_spice_chili, glowberrymousse_spice_salt, 恐怖国王饼, 发光浆果慕斯, 生命理智百分比互换, 进食照明, 噩梦燃料入锅]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, componentactions.lua, components/deployable.lua, components/eater.lua, components/edible.lua, components/health.lua, components/sanity.lua, components/spell.lua, components/stewer.lua, constants.lua, containers.lua, cooking.lua, languages/chinese_s.po, networkclientrpc.lua, prefablist.lua, prefabs/foodbuffs.lua, prefabs/portablecookpot.lua, prefabs/portablespicer.lua, prefabs/preparedfoods.lua, prefabs/warly.lua, prefabs/wormlight.lua, preparedfoods_warly.lua, recipes.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 恐怖国王饼与发光浆果慕斯（nightmarepie、glowberrymousse）

## 快速判断

- 恐怖国王饼精确读取两份噩梦燃料、土豆和洋葱的原料键。食者有生命和理智组件且没有 `oldager` 时，食物先结算基础三维，效果再尝试按当前生命和理智百分比交叉调整。[配方与回调](../../../raw/current/scripts/preparedfoods_warly.lua#L4-L27)、[食用结算顺序](../../../raw/current/scripts/components/eater.lua#L244-L275)
- 发光浆果慕斯用一份发光浆果或至少两份小发光浆果满足点名条件，还需累计至少 2 点水果值。进食后尝试挂载 `wormlight_light_greater`，已有同型号时续期。[配方与照明回调](../../../raw/current/scripts/preparedfoods_warly.lua#L52-L89)
- 两道原味菜只加入 `portablecookpot`，四种调味分表进入 `portablespicer`。沃利的设备门禁和成品食性是不同入口。成品为 `VEGGIE` 食物，食者按自己的食性与进食条件判定。[锅具与香料站登记](../../../raw/current/scripts/cooking.lua#L189-L208)、[食物类型装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L124)、[食性判断](../../../raw/current/scripts/components/eater.lua#L288-L321)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中基础名 |
| --- | --- | --- |
| `nightmarepie` | `nightmarepie_spice_garlic`、`nightmarepie_spice_sugar`、`nightmarepie_spice_chili`、`nightmarepie_spice_salt` | [恐怖国王饼](../../../raw/current/scripts/languages/chinese_s.po#L348955-L348957) |
| `glowberrymousse` | `glowberrymousse_spice_garlic`、`glowberrymousse_spice_sugar`、`glowberrymousse_spice_chili`、`glowberrymousse_spice_salt` | [发光浆果慕斯](../../../raw/current/scripts/languages/chinese_s.po#L346080-L346082) |

`preparedfoods_warly` 以表键赋名，调味生成器为每道浅复制四个条目，以基础成品名和调味料名作为香料站匹配条件，优先级 100、烹饪系数 0.12。原味和调味均通过共用工厂注册。调味显示由基础名套简中模板，例如「蒜香恐怖国王饼」。回调和正保质数据由主模拟上的 `edible`、`perishable` 接收，见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]。[基础赋名](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L233)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[专属菜表入口](../../../raw/current/scripts/spicedfoods.lua#L80-L83)、[工厂注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[预载清单](../../../raw/current/scripts/prefablist.lua#L960)、[效果与保质装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146)、[显示函数](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配方与基础收益

原版 [[reference/prefabs/portable-cookpot|便携烹饪锅]] 和 [[reference/prefabs/portable-spicer|便携香料站]] 的物品建造、部署与常规开盖都涉及 `masterchef`。沃利在角色初始化加该标签，已部署的两件设备带 `mastercookware`，开盖或向未打开的容器交互会经过服务器上的角色检查。面板点击还要求操作者打开容器且满足按钮条件，实际出锅按锅具名选菜。成品食用仍走 `eater` 的食性与偏好判断。[沃利标签](../../../raw/current/scripts/prefabs/warly.lua#L18-L19)、[建造](../../../raw/current/scripts/recipes.lua#L97-L99)、[锅部署](../../../raw/current/scripts/prefabs/portablecookpot.lua#L369-L370)、[香料站部署](../../../raw/current/scripts/prefabs/portablespicer.lua#L361-L362)、[部署字段判定](../../../raw/current/scripts/components/deployable.lua#L89-L102)、[锅标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262)、[香料站标签](../../../raw/current/scripts/prefabs/portablespicer.lua#L249-L254)、[角色检查](../../../raw/current/scripts/actions.lua#L1024-L1027)、[开盖](../../../raw/current/scripts/actions.lua#L1094-L1103)、[容器交互](../../../raw/current/scripts/actions.lua#L2512-L2519)、[面板按钮](../../../raw/current/scripts/networkclientrpc.lua#L551-L567)、[场景动作](../../../raw/current/scripts/componentactions.lua#L846-L863)、[起锅](../../../raw/current/scripts/components/stewer.lua#L122-L147)、[饮食分组](../../../raw/current/scripts/constants.lua#L2048-L2062)、[食性与偏好](../../../raw/current/scripts/components/eater.lua#L288-L321)

| 料理 | 四格候选条件 | 优先级 | 食性 | 生命／饥饿／理智 | 基础保质期 | 烹饪系数 |
| --- | --- | ---: | --- | --- | --- | ---: |
| [恐怖国王饼](../../../raw/current/scripts/preparedfoods_warly.lua#L4-L27) | `nightmarefuel == 2`，土豆 `potato`／`potato_cooked` 二选一，洋葱 `onion`／`onion_cooked` 二选一 | 30 | `VEGGIE` | +1／+25／+5 | 10 天 | 2 |
| [发光浆果慕斯](../../../raw/current/scripts/preparedfoods_warly.lua#L52-L89) | `wormlight` 或至少两份 `wormlight_lesser`（[[reference/prefabs/wormlight-fruit#获取与使用|两种发光浆果]]），累计水果值 ≥2，无肉与不可食标签 | 30 | `VEGGIE` | +3／+37.5／+10 | 8 天 | 1 |

表中三维和保质为原味配置。满鲜度基础保质按 480 秒游戏日换算。便携锅耗时用 `BASE_COOK_TIME × 烹饪系数 × 0.8` 计算，分别约 32 秒、16 秒。食材的新鲜度传递、锅内存放与最终食用收益见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[日长与基础参数](../../../raw/current/scripts/tuning.lua#L19-L47)、[食物数值](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[基础时长](../../../raw/current/scripts/tuning.lua#L2106)、[便携锅倍率](../../../raw/current/scripts/tuning.lua#L4632)、[倍率接线](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L286)、[计时与新鲜度](../../../raw/current/scripts/components/stewer.lua#L146-L172)

- 两份 [[reference/prefabs/nightmare-fuel|噩梦燃料]]、一份烤土豆和一份生洋葱通过恐怖国王饼的点名测试。噩梦燃料入锅提供 `inedible=1`、`magic=1`，一份噩梦燃料换成一根同样有不可食值的树枝就失去计数条件。两份土豆也无法代替洋葱。[生熟与标签](../../../raw/current/scripts/cooking.lua#L46-L64)、[蔬菜登记](../../../raw/current/scripts/cooking.lua#L100-L101)、[树枝](../../../raw/current/scripts/cooking.lua#L134-L135)、[噩梦燃料](../../../raw/current/scripts/cooking.lua#L150-L151)、[点名条件](../../../raw/current/scripts/preparedfoods_warly.lua#L4-L7)
- 两份小发光浆果仅累计 1 点水果值，再加两份浆果便达到 2。把其中一份小发光浆果换成水果值为 1 的石榴，水果值虽提高到 2.5，点名仍失配。另一例为一份发光浆果、两份榴莲和一份冰，同批满足 [[reference/prefabs/crockpot-monster-tartare|怪物鞑靼]] 的怪物值条件。在便携锅中，两道均为最高优先级 30、权重 1，出锅在两者间按权重抽取。[水果和怪物值](../../../raw/current/scripts/cooking.lua#L85-L98)、[冰](../../../raw/current/scripts/cooking.lua#L137-L137)、[慕斯条件](../../../raw/current/scripts/preparedfoods_warly.lua#L52-L55)、[怪物鞑靼条件](../../../raw/current/scripts/preparedfoods_warly.lua#L163-L177)、[默认权重](../../../raw/current/scripts/preparedfoods_warly.lua#L227-L233)、[最高优先级与抽取](../../../raw/current/scripts/cooking.lua#L217-L288)

## 进食效果

### 恐怖国王饼的百分比调整

1. `Eater:Eat` 先结算三维，执行食者本身的进食回调，再调成品的 `Edible:OnEaten`。有 `sanity`、`health` 且无 `oldager` 的食者才进入国王饼专属效果。缺少这些门槛时，三维仍按正常食用链结算。[基本结算和回调](../../../raw/current/scripts/components/eater.lua#L198-L255)、[调用顺序](../../../raw/current/scripts/components/eater.lua#L270-L276)、[食物回调](../../../raw/current/scripts/components/edible.lua#L183-L186)、[交换门禁](../../../raw/current/scripts/preparedfoods_warly.lua#L14-L25)
2. 先同时读取 `sanity:GetPercent()`、`health:GetPercent()`，再以「生命比例 × 理智上限」为理智目标，以「理智比例 × 生命上限」为生命目标，分别计算差值传给 `DoDelta`，先理智后生命。比例取两个组件的 `GetPercent`，理智受诱发疯狂或启蒙状态影响，生命分母是未扣惩罚的 `maxhealth`。[目标与顺序](../../../raw/current/scripts/preparedfoods_warly.lua#L15-L23)、[理智比例](../../../raw/current/scripts/components/sanity.lua#L284-L299)、[生命比例](../../../raw/current/scripts/components/health.lua#L474-L483)
3. 比例是目标输入，最终读值仍受组件限制。理智 `DoDelta` 有重定向、忽略与上限钳制，生命 `DoDelta` 保留无敌、传送和负伤吸收等分支。假设无额外修正、上限生命 150 和理智 200，直接三维把 74 生命、45 理智变为 75、50，回调按 50% 和 25% 请求变为 37.5 生命、100 理智。[理智结算](../../../raw/current/scripts/components/sanity.lua#L377-L387)、[生命上限](../../../raw/current/scripts/components/health.lua#L566-L582)、[生命结算](../../../raw/current/scripts/components/health.lua#L614-L643)

### 发光浆果慕斯的强光代理

- 进食时如已有 `wormlight_light_greater`，把 spell 的 `lifetime` 归零并 `ResumeSpell`。若已有其他型号，先调用旧实例 `OnFinish`，再生成强光代理并设置食者为目标。成功设目标后开始更新。带 `wormlight` 标签的目标会被 `Spell:SetTarget` 跳过，目标为鬼魂或带 `overcharge` 时代理会自移除。[回调分支](../../../raw/current/scripts/preparedfoods_warly.lua#L65-L86)、[开始、续期、设目标](../../../raw/current/scripts/components/spell.lua#L114-L144)、[目标门禁](../../../raw/current/scripts/prefabs/wormlight.lua#L246-L272)
- 强光配置时长为 `WORMLIGHT_DURATION × 4`，即 `30 × 8 × 4 = 960` 秒（两个完整游戏日）。到期触发 `OnFinish` 并清理代理及其光效。其他型号的发光浆果回调也会在型号不同时结束旧代理，直接吃对应浆果可替换正在生效的慕斯照明。代理、联网光效和清理入口见 [[reference/prefabs/wormlight#生成父挂与清理|发光浆果光效]]。[基础时长](../../../raw/current/scripts/tuning.lua#L1181-L1182)、[时间单位](../../../raw/current/scripts/tuning.lua#L19-L20)、[浆果的替换规则](../../../raw/current/scripts/prefabs/wormlight.lua#L23-L58)、[清理与强光构造](../../../raw/current/scripts/prefabs/wormlight.lua#L278-L338)、[到期处理](../../../raw/current/scripts/components/spell.lua#L31-L66)

### 调味对效果的影响

蒜、甜、辣的派生回调先请求调味效果，再调用原味回调。蒜香防护成功附加时会先设置生命吸收来源，国王饼随后请求的负生命差值仍走该吸收。盐味给生命读取额外 +0.25 倍数，会影响国王饼采样前的基础增量。辣味还为两道原味无腹温的料理写入升温 40、15 秒和 `nochill`，腹温在专属回调之后结算，需要食者有 `temperature`。通用门槛与新鲜度分支见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[派生顺序](../../../raw/current/scripts/spicedfoods.lua#L5-L23)、[回调合成与升温](../../../raw/current/scripts/spicedfoods.lua#L47-L75)、[蒜味吸收](../../../raw/current/scripts/prefabs/foodbuffs.lua#L5-L14)、[生命吸收分支](../../../raw/current/scripts/components/health.lua#L624-L630)、[盐味配置](../../../raw/current/scripts/tuning.lua#L4635-L4637)、[生命与腹温读取](../../../raw/current/scripts/components/edible.lua#L121-L142)、[腹温时序](../../../raw/current/scripts/components/edible.lua#L183-L208)、[辣味数值](../../../raw/current/scripts/tuning.lua#L2336-L2342)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
| --- | --- | --- | --- |
| 组件：`edible`、`inventoryitem`、`stackable`、`perishable` | 成品可食、入栏、堆叠及腐坏替换，与其他料理共用构造 | 原味及调味，主模拟；两菜保质值为正 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|共用工厂]]，[组装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L146) |
| 组件：`stewer` | 取原料、按锅具名选菜并计时 | 便携烹饪锅出基础菜，便携香料站用基础菜与对应调味料 | [[reference/components/stewer]]，[锅滤及按钮](../../../raw/current/scripts/containers.lua#L373-L390)、[香料站两槽](../../../raw/current/scripts/containers.lua#L425-L444) |
| 组件：`sanity`、`health` | 国王饼读取比例，再按目标差值请求组件结算 | 原味及调味，食者有这两组件且无 `oldager` | [[reference/components/sanity]]、[[reference/components/health]]，[回调](../../../raw/current/scripts/preparedfoods_warly.lua#L14-L25) |
| 关联 Prefab：`wormlight_light_greater` | 慕斯的回调续期或生成强光代理 | 原味及调味；通过目标门禁后启动 spell | [[reference/prefabs/wormlight#生成父挂与清理|光效与代理]]，[回调](../../../raw/current/scripts/preparedfoods_warly.lua#L63-L86)、[代理与 FX 注册](../../../raw/current/scripts/prefabs/wormlight.lua#L426-L433) |

## 验证记录

- 源码审阅：同版核对精确配料、锅具分表、定向候选竞争、简中显示、注册、食用时序、交换门槛、照明续期和调味。
- 未覆盖：全部投料组合、全部角色修正、照明实际帧表现与存读档、客户端实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。
