---
title: "蜡封农田植株与杂草"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "15 种农田植株和 4 种杂草的蜡封地面实体，按喷蜡时的阶段选外观，名称取原植株的固定键，挖掘完成后淡出。"
aliases: ["farm_plant_asparagus_waxed","farm_plant_carrot_waxed","farm_plant_corn_waxed","farm_plant_dragonfruit_waxed","farm_plant_durian_waxed","farm_plant_eggplant_waxed","farm_plant_garlic_waxed","farm_plant_onion_waxed","farm_plant_pepper_waxed","farm_plant_pomegranate_waxed","farm_plant_potato_waxed","farm_plant_pumpkin_waxed","farm_plant_randomseed_waxed","farm_plant_tomato_waxed","farm_plant_watermelon_waxed","weed_firenettle_waxed","weed_forgetmelots_waxed","weed_ivy_waxed","weed_tillweed_waxed","被吓得一动不动 芦笋蕨","被吓得一动不动 胡萝卜植株","被吓得一动不动 玉米杆","被吓得一动不动 火龙果藤","被吓得一动不动 榴莲藤","被吓得一动不动 茄子杆","被吓得一动不动 大蒜植株","被吓得一动不动 洋葱植株","被吓得一动不动 辣椒植株","被吓得一动不动 石榴枝","被吓得一动不动 土豆植株","被吓得一动不动 南瓜植株","被吓得一动不动 种下的种子","被吓得一动不动 番茄植株","被吓得一动不动 西瓜植株","被吓得一动不动 火荨麻","被吓得一动不动 必忘我","被吓得一动不动 刺针旋花","被吓得一动不动 犁地草","打蜡作物植株","蜡封农田植株","蜡封杂草","蜡封农田植株能挖吗","未识别种子喷蜡"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/waxed_plants.lua","prefabs/waxed_plant_common.lua","prefabs/farm_plant_defs.lua","prefabs/farm_plants.lua","prefabs/weed_defs.lua","prefabs/weed_plants.lua","prefabs/plantables.lua","standardcomponents.lua","components/lunarhailbuildup.lua","components/workable.lua","components/inspectable.lua","componentactions.lua","actions.lua","entityscript.lua","dlcsupport_strings.lua","tuning.lua","languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜡封农田植株与杂草

## 快速判断

- 防腐喷雾把地里的原株替换成对应 `*_waxed` 实体，样式按原株当时的阶段配置。随机种子植株始终取播种坑样式，成型前喷蜡的指定作物也直接显示该作物的名称。[作物及杂草接线](../../../raw/current/scripts/prefabs/waxed_plants.lua#L142-L227)、[名称构造](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L307-L320)、[喷蜡与替换顺序](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L585)
- 这 19 种的挖掘动作都是 `DIG`，默认 1 点工作量。完成后淡出并移除，缺少对应库存注册，挖不回蜡封移栽件。积满过且仍可清理的月雹堆积可另掉碎片。[地面工作与默认回收](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L338-L357)、[工作结束分流](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176)、[库存工厂数据与导出](../../../raw/current/scripts/prefabs/plantables.lua#L119-L193)
- 蜡封的巨型农田植株可保留巨型外观。搬运巨型重物、提交到农产品秤或用普通蜂蜡换形时，查另一组注册，详见 [[reference/prefabs/giant-crops#打蜡换手与称重|巨型作物产物]]。[巨型植株外观键](../../../raw/current/scripts/prefabs/waxed_plants.lua#L142-L165)

## 注册与构造

`PLANT_DEFS` 把品种键拼成 `farm_plant_<品种>`，`WEED_DEFS` 直接用杂草键。加载文件分别遍历两表，地面工厂在对应原株名后加 `_waxed`。两条工厂都沿用各定义的 bank 和 build，设置智能部署半径 0.5；主模拟在后置初始化覆写 `soil01` 贴图，设置物理半径覆写值 0.5。[作物定义](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L5-L19)、[作物拼名及资源](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L254-L268)、[杂草定义](../../../raw/current/scripts/prefabs/weed_defs.lua#L12-L15)、[杂草拼名](../../../raw/current/scripts/prefabs/weed_defs.lua#L272-L278)、[遍历登记](../../../raw/current/scripts/prefabs/waxed_plants.lua#L848-L854)、[工厂导出](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L380)、[部署半径](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L294-L301)、[农田两类工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L168-L227)、[物理半径常量](../../../raw/current/scripts/tuning.lua#L5778)

### 简中实显与检视

下表是原版世界成品的默认显示，`displaynamefn` 直接查原株的 `STRINGS.NAMES` 键，`waxedplant` 标签再加「被吓得一动不动」前缀。检视台词另由 `inspectable` 的 `waxed_plant` 覆写决定。活作物的图鉴显名会区分种子、未知幼株与腐烂阶段，活杂草也有未识别的「植株」回退。蜡封厂的固定键跳过这些判定，指定作物的种子与腐烂外观仍显示种属名，蜡封随机种子则始终显示「被吓得一动不动 种下的种子」。活随机种子给识别者的检视品种提示也未装到新实体。[工厂名字](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L180-L182)、[两端显示设置](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L307-L326)、[台词接线](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L349-L357)、[检视调用](../../../raw/current/scripts/components/inspectable.lua#L77-L81)、[基本名读取](../../../raw/current/scripts/entityscript.lua#L687-L692)、[前缀逻辑](../../../raw/current/scripts/entityscript.lua#L694-L711)、[拼接](../../../raw/current/scripts/dlcsupport_strings.lua#L77-L101)、[简中前缀](../../../raw/current/scripts/languages/chinese_s.po#L449840-L449842)、[活作物名字](../../../raw/current/scripts/prefabs/farm_plants.lua#L648-L674)、[活种子识别](../../../raw/current/scripts/prefabs/farm_plants.lua#L700-L717)、[活杂草名字](../../../raw/current/scripts/prefabs/weed_plants.lua#L412-L425)、[通用检视译文](../../../raw/current/scripts/languages/chinese_s.po#L22595-L22597)

### 农田作物

| 注册名 | 默认简中实显 | 证据 |
|---|---|---|
| `farm_plant_asparagus_waxed` | 被吓得一动不动 芦笋蕨 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345295-L345297) |
| `farm_plant_carrot_waxed` | 被吓得一动不动 胡萝卜植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345300-L345302) |
| `farm_plant_corn_waxed` | 被吓得一动不动 玉米杆 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345305-L345307) |
| `farm_plant_dragonfruit_waxed` | 被吓得一动不动 火龙果藤 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345310-L345312) |
| `farm_plant_durian_waxed` | 被吓得一动不动 榴莲藤 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345315-L345317) |
| `farm_plant_eggplant_waxed` | 被吓得一动不动 茄子杆 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345320-L345322) |
| `farm_plant_garlic_waxed` | 被吓得一动不动 大蒜植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345325-L345327) |
| `farm_plant_onion_waxed` | 被吓得一动不动 洋葱植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345330-L345332) |
| `farm_plant_pepper_waxed` | 被吓得一动不动 辣椒植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345335-L345337) |
| `farm_plant_pomegranate_waxed` | 被吓得一动不动 石榴枝 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345340-L345342) |
| `farm_plant_potato_waxed` | 被吓得一动不动 土豆植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345345-L345347) |
| `farm_plant_pumpkin_waxed` | 被吓得一动不动 南瓜植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345350-L345352) |
| `farm_plant_randomseed_waxed` | 被吓得一动不动 种下的种子 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345355-L345357) |
| `farm_plant_tomato_waxed` | 被吓得一动不动 番茄植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345370-L345372) |
| `farm_plant_watermelon_waxed` | 被吓得一动不动 西瓜植株 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L345380-L345382) |

### 杂草

| 注册名 | 默认简中实显 | 证据 |
|---|---|---|
| `weed_firenettle_waxed` | 被吓得一动不动 火荨麻 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L354740-L354742) |
| `weed_forgetmelots_waxed` | 被吓得一动不动 必忘我 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L354745-L354747) |
| `weed_ivy_waxed` | 被吓得一动不动 刺针旋花 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L354750-L354752) |
| `weed_tillweed_waxed` | 被吓得一动不动 犁地草 | [基础名键](../../../raw/current/scripts/languages/chinese_s.po#L354755-L354757) |

## 原株喷蜡与外观

- 两类活株在主模拟的普通构造中直接调用 `MakeWaxablePlant`。这两处接线未按种子、成熟、腐烂或着火另设喷雾门，实际候选与执行仍走 [[reference/prefabs/waxed-plant-transplants#蜡封挖起与重新部署的共用规则|蜡封公用规则]] 的标签、工具与当前阶段键校验。阶段键不在目标动画表时移除临时实体、保留原株，喷雾不扣次数。[活作物接线](../../../raw/current/scripts/prefabs/farm_plants.lua#L898-L917)、[活杂草接线](../../../raw/current/scripts/prefabs/weed_plants.lua#L576-L592)、[阶段键校验](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L88-L98)、[替换失败分支](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L567)
- 指定作物按原株现在的阶段名选 `seed`、`sprout`、`small`、`med`、`full` 或 `rotten`。原株的 `is_oversized` 为真时附 `_oversized`，表内有成熟和腐烂的巨型键；其他阶段若被外部代码强行加上这个标记，键可能无效。缺少生长阶段时回落 `full`。随机种子定义优先返回 `randomseed` 对应的 `sow_idle`，即使活种子已确定将来长成什么，蜡封也只储存这一外观。正常活随机种子进入出芽阶段便替换自己，蜡封后缺少这条成长回调。[取样与动画表](../../../raw/current/scripts/prefabs/waxed_plants.lua#L142-L165)、[随机种子定义](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L154)、[活随机种子成长](../../../raw/current/scripts/prefabs/farm_plants.lua#L412-L435)、[活巨型产物阶段](../../../raw/current/scripts/prefabs/farm_plants.lua#L514-L565)
- 杂草按原株阶段选小株、中株、成熟或抽薹动画。原株 `mature` 为真且当前是 `small` 时取 `small_mature`，显示 `crop_picked`。正常采摘过后退回小阶段可出现这一形态，刺针旋花没有这条采摘入口；四种中只有必忘我配置了成熟后继续抽薹的时长。缺少当前阶段则回落 `full`。[杂草取样与动画表](../../../raw/current/scripts/prefabs/waxed_plants.lua#L191-L211)、[采后回小株](../../../raw/current/scripts/prefabs/weed_plants.lua#L124-L130)、[小株动画](../../../raw/current/scripts/prefabs/weed_plants.lua#L190-L206)、[无刺针旋花采摘产物](../../../raw/current/scripts/prefabs/weed_defs.lua#L48-L51)、[抽薹定义](../../../raw/current/scripts/prefabs/weed_defs.lua#L17-L36)、[成熟采摘门](../../../raw/current/scripts/prefabs/weed_plants.lua#L230-L252)
- 成品循环播放所选阶段的配置动画。直接生成实体且尚未 `Configure` 时，随机种子从 `sow_idle` 起，其他从 `crop_full` 起；读档有 `savedata` 时走 `Configure` 恢复有效阶段键。即时喷蜡可用原株的动画帧，保存表没有这一帧，读档从配置动画抽随机帧。绘制阶段与恢复的外观参数详见共用规则。[原始动画默认](../../../raw/current/scripts/prefabs/waxed_plants.lua#L174-L187)、[杂草默认](../../../raw/current/scripts/prefabs/waxed_plants.lua#L214-L227)、[采集即时帧](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L569-L581)、[动画键与帧](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L35-L75)、[存读档](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L227-L237)

## 挖除及其余交互

- 两类工厂均未提供 `inventoryitem` 参数。完成 `DIG` 时共享工厂用 `dug_<原株注册名>_waxed` 查注册；本版 19 个候选查找名均未在分片 1 注册表中命中，库存工厂的十种数据也没有农田作物或杂草。该分支停止保存、清理碰撞，播放淡出并约 2 秒后移除。原株耗时、采摘或直接挖毁时的产物与这条分支分开结算。[作物工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L174-L187)、[杂草工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L214-L227)、[默认及查找](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L342-L357)、[挖掘分流](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176)、[库存工厂表](../../../raw/current/scripts/prefabs/plantables.lua#L119-L190)、[淡出时长](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L3-L4)、[清除与淡出](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L102-L155)
- 成品的阶段只影响外观。通用厂加检视、可工作、覆盖积雪及作祟接线，两种地面厂的后置仅处理土壤图层和半径。成品没有生长、照料、研究、采摘或再喷蜡组件，也未重挂原火荨麻近身触发、犁地草碎屑计时、刺针旋花防御与杂草蔓延。若原刺针旋花已有根须，移除原株仍走原株的 `onremove` 清理。积雪 helper 在主模拟附带月雹堆积组件。[地面组件](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L332-L377)、[农田后置](../../../raw/current/scripts/prefabs/waxed_plants.lua#L168-L171)、[火荨麻监听](../../../raw/current/scripts/prefabs/weed_defs.lua#L127-L137)、[犁地草计时](../../../raw/current/scripts/prefabs/weed_defs.lua#L164-L170)、[刺针旋花清理链](../../../raw/current/scripts/prefabs/weed_defs.lua#L175-L195)、[防御和移除监听](../../../raw/current/scripts/prefabs/weed_defs.lua#L258-L269)、[活杂草计时](../../../raw/current/scripts/prefabs/weed_plants.lua#L336-L345)、[积雪接线](../../../raw/current/scripts/standardcomponents.lua#L850-L863)、[月雹组件](../../../raw/current/scripts/standardcomponents.lua#L895-L899)、[堆积初值与监听](../../../raw/current/scripts/components/lunarhailbuildup.lua#L1-L15)
- 月雹积满会挂上 `worked` 监听，积量衰减到零或清完月雹才撤去。监听仍在时，普通 `DIG` 把植株工作量扣至零便先发送 `worked`，按默认奖励量 2 乘破坏倍率 0.5 后向下取整，抛出 1 片[[reference/prefabs/moonglass-materials|月亮碎片或注能月亮碎片]]并撤掉监听，随后才运行挖除淡出回调。注能基础概率根据当时积量插值，抽取再按作业者幸运判定。派发 `worked` 时若未登记该监听，本次挖除不经此奖励分支。[积满与衰减](../../../raw/current/scripts/components/lunarhailbuildup.lua#L176-L211)、[工作时序](../../../raw/current/scripts/components/workable.lua#L145-L166)、[事件入口](../../../raw/current/scripts/entityscript.lua#L1343-L1345)、[同步派发](../../../raw/current/scripts/entityscript.lua#L1312-L1326)、[结算](../../../raw/current/scripts/components/lunarhailbuildup.lua#L151-L173)、[默认量](../../../raw/current/scripts/components/lunarhailbuildup.lua#L1-L15)、[倍率与概率](../../../raw/current/scripts/tuning.lua#L7940-L7950)
- 要保留植株，可先清除月雹。携带或装备工具收集 `REMOVELUNARBUILDUP` 候选时，目标需在场景中并带 `LunarBuildup`，工具需有 `MINE_tool`。使用物分支还过滤工具的装备限制。服务器动作另查堆积组件可工作状态及拟态，动作的有效性回调也查工具限制；每次默认扣 1 点堆积工作量，具一次清完字段的角色可扣全额。本组默认堆积工作量 3，清完合计抛出 2 片，每片分别按积量和作业者幸运判为月亮碎片或注能月亮碎片，植株留在原位。该动作处理堆积组件自己的工作量。[使用物候选](../../../raw/current/scripts/componentactions.lua#L1854-L1865)、[装备工具候选](../../../raw/current/scripts/componentactions.lua#L2516-L2529)、[服务器动作](../../../raw/current/scripts/actions.lua#L6638-L6659)、[清除及有月雹时重排](../../../raw/current/scripts/components/lunarhailbuildup.lua#L129-L143)、[逐片结算](../../../raw/current/scripts/components/lunarhailbuildup.lua#L151-L161)、[初值与数量](../../../raw/current/scripts/tuning.lua#L7940-L7950)、[月亮碎片译名](../../../raw/current/scripts/languages/chinese_s.po#L348420-L348422)、[注能月亮碎片译名](../../../raw/current/scripts/languages/chinese_s.po#L348435-L348437)

## 验证记录

- Steam build `26474873`。核对分片 1 的 19 个世界态注册及查找对应库存名、简中词条、两类宿主接线、阶段映射、工作完成路径和月雹堆积的两种清除结算。
- 未验证所有阶段的具体动画资源、网络帧表现、蜂蜡喷雾特效、月雹掉落实测或多人交互。未运行游戏。

活体接线见 [[reference/prefabs/farm-plants#阶段链与生长结算|农田植株生长]]、[[reference/prefabs/weeds#生成与增殖|普通杂草]]、[[reference/prefabs/weed-ivy#挖除求援与缠绕根须|刺针旋花的防御]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/plants-and-transplants-index|植株、树木与移植件]]。
