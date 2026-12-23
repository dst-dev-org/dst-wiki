---
title: "皮弗娄牛、胡萝卜鼠、龙蝇、发条骑士与兔人神龛"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对五座神龛的建造与供奉科技，定位牛年、胡萝卜鼠和龙舟赛状态显示、骑士年舞台联动及兔人召出的实际条件。"
aliases: ["yotb_beefaloshrine", "yotb_beefaloshrine_placer", "yotc_carratshrine", "yotc_carratshrine_placer", "yotd_dragonshrine", "yotd_dragonshrine_placer", "yoth_knightshrine", "yoth_knightshrine_placer", "yotr_rabbitshrine", "yotr_rabbitshrine_placer", "皮弗娄牛神龛", "胡萝卜鼠神龛", "龙蝇神龛", "发条骑士神龛", "兔人神龛", "赛事神龛", "神龛奖品状态", "兔年神龛放置"]
tags: [prefab, building, event, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "gamelogic.lua", "prefabutil.lua", "constants.lua", "simutil.lua", "recipes.lua", "tuning.lua", "components/builder.lua", "components/map.lua", "components/placer.lua", "componentactions.lua", "prefabs/yotb_beefaloshrine.lua", "prefabs/yotc_carratshrine.lua", "prefabs/yotd_dragonshrine.lua", "prefabs/yoth_knightshrine.lua", "prefabs/yotr_rabbitshrine.lua", "prefabs/forest.lua", "prefabs/cave.lua", "components/yotb_stagemanager.lua", "components/yotc_raceprizemanager.lua", "components/yotd_raceprizemanager.lua", "components/yoth_knightmanager.lua", "components/yoth_hecklermanager.lua", "prefabs/charlie_stage.lua", "prefabs/statueharp_hedgespawner.lua", "brains/cozy_bunnymanbrain.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 皮弗娄牛、胡萝卜鼠、龙蝇、发条骑士与兔人神龛

## 快速判断

- **职责与适用**。这五座建筑以各自活动的科技建造，正常落地后收供品换为原型台。牛、胡萝卜鼠和龙蝇神龛另显示世界赛事或奖品状态；发条骑士和兔人神龛接出不同的活动玩法。[建造](../../../raw/current/scripts/recipes.lua#L1463-L1469) [牛年显示](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L187-L195) [鼠年显示](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L204-L218) [龙年显示](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L271-L287)
- **优先使用**。查供品与专属制作物见[活动建造与供奉科技](#活动建造与供奉科技)；查比赛与活动效果见[各族的消费者](#各族的消费者)。
- **重要副作用**。发条骑士神龛的供品接线登记世界来源；兔人神龛在供品接线后排延时任务，先检查 `YOTR`，再尝试补出现有追踪槽缺少的舒适的兔人。[骑士登记](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L108-L142) [兔人调度](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L230-L240) [活动与槽位](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L171)
- **修改边界**。神龛本体按 `ismastersim` 划分网络外观与主端玩法；placer 用本地 `MakePlacer`，兔人神龛的地面环检查挂在预览组件。其他五座及共用原型台流程见 [[reference/prefabs/year-shrines-offerings#活动建造与供奉科技|火鸡、猪、座狼、浣猫与洞穴蠕虫神龛]]。[主端分界示例](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L395-L424) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L58) [兔人预览](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L457-L511)

## 注册与构造

五个文件经常规 `PREFABFILES` 清单加载，分别返回本体 `Prefab` 与一个 `MakePlacer` 调用；下表的十个名称是注册名，关联的兔人、查理帮手、预览子环各有独立的派生入口。简中名以本体的 `STRINGS.NAMES` 键为准。[文件清单](../../../raw/current/scripts/prefablist.lua#L1545-L1572) [常规加载](../../../raw/current/scripts/gamelogic.lua#L297-L301) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L64)

| 本体／预览注册 | 落地与预览 | 证据 |
|---|---|---|
| 皮弗娄牛神龛 `yotb_beefaloshrine`／`yotb_beefaloshrine_placer` | 本体主端构造先装原型台，`onbuilt` 清空；预览用 `beefaloshrine` bank、`yotb_beefaloshrine` build 的 `placer`。 | [构造](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L216-L243) [落地](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L129-L137) [注册](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L275-L276) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355620-L355622) |
| 胡萝卜鼠神龛 `yotc_carratshrine`／`yotc_carratshrine_placer` | `onbuilt` 清空；预览用 `carratshrine` bank、`yotc_carratshrine` build 的 `placer`。 | [构造](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L240-L267) [落地](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L137-L145) [注册](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L298-L299) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355715-L355717) |
| 龙蝇神龛 `yotd_dragonshrine`／`yotd_dragonshrine_placer` | `onbuilt` 清空；预览使用同名 bank／build 的 `placer`。 | [构造](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L211-L246) [落地](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L130-L138) [注册](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L292-L293) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355825-L355827) |
| 发条骑士神龛 `yoth_knightshrine`／`yoth_knightshrine_placer` | `onbuilt` 清空进入 `idle_off`；主端构造另生成 `charlie_heckler` 并用 Follower 绑定 `bird1`，在拆除实体时显式移除。预览使用同名 bank／build 的 `placer`。 | [构造](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L321-L346) [落地](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L224-L232) [帮手生成](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L263-L268) [移除](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L82-L88) [注册](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L378-L379) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355860-L355862) |
| 兔人神龛 `yotr_rabbitshrine`／`yotr_rabbitshrine_placer` | `onbuilt` 清空；预览在 `idle` 隐藏供品，post-init 直接创建本地子环，子环随预览关联，无独立注册名。 | [构造](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L395-L424) [落地](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L290-L298) [子环](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L479-L512) [注册](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L514-L515) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355950-L355952) |

### 活动建造与供奉科技

世界通过主活动或同名额外活动把每行的建造科技降为 `SCIENCE=0`，公共调用链见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]] 与 [[reference/prefabs/year-shrines-offerings#活动建造与供奉科技|神龛建造、原型台流程及十座共用的 UI 站定义]]。五座配方各用普通金块×4、木板×2。供品交入后换回 `prototyper`，本表五棵树均提供 `PERDOFFERING=1` 和各自专属科技 3 级；`nounlock` 供奉产物按选中的原型台和配方要求制作。各行效果门槛见下节。[建造配方](../../../raw/current/scripts/recipes.lua#L1463-L1469) [活动键](../../../raw/current/scripts/constants.lua#L847-L856) [建造科技](../../../raw/current/scripts/constants.lua#L1313-L1322) [科技门槛变化](../../../raw/current/scripts/simutil.lua#L624-L659) [科技树](../../../raw/current/scripts/tuning.lua#L1344-L1377)

| 神龛 | 世界设置键／建造科技 | 交付谓词 | 专属科技与配方消费者 |
|---|---|---|---|
| 皮弗娄牛 | `year_of_the_beefalo`／`TECH.YOTB` | `beefalowool`。[接收](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L82-L88) | `BEEFOFFERING=3`，消费者包括 [[reference/prefabs/yotb-stage|裁判席]]、[[reference/prefabs/yotb-post|拴牛评选桩]]、[[reference/prefabs/yotb-sewingmachine|缝纫机]]套装与礼服款式碎片。[挂载](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L30-L38) [配方](../../../raw/current/scripts/recipes.lua#L1158-L1164) |
| 胡萝卜鼠 | `year_of_the_carrat`／`TECH.YOTC` | `carrot` 或带 `edible_SEEDS` 标签的物品。[接收](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L89-L96) | `CARRATOFFERING=3`，消费者包括 [[reference/prefabs/carrat-race-track|赛道]]、[[reference/prefabs/rat-gym|健身房]]、[[reference/prefabs/carrat-scale|秤]]套装；`yotc_shrinecarrat` 配方产出 `carrat`。[挂载](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L31-L39) [配方](../../../raw/current/scripts/recipes.lua#L1166-L1177) |
| 龙蝇 | `year_of_the_dragonfly`／`TECH.YOTD` | `charcoal`。[接收](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L67-L73) | `DRAGONOFFERING=3`，消费者包括 [[reference/prefabs/yotd-boats|龙蝇船套装]]、`yotd_oar`、赛道套装和船装配方。其中普通船套装、桨和起点套装使用普通金块。[挂载](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L15-L23) [配方](../../../raw/current/scripts/recipes.lua#L1110-L1122) |
| 发条骑士 | `year_of_the_knight`／`TECH.YOTH` | `gears`、`trinket_6` 或 `transistor`。[接收](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L145-L154) | `KNIGHTOFFERING=3`，供 [[reference/prefabs/staffs-more|滑稽马]] `yoth_knightstick`、`yoth_chair_rocking_item` 和活动棋子图纸使用。[挂载](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L62-L75) [配方](../../../raw/current/scripts/recipes.lua#L1103-L1105) |
| 兔人 | `year_of_the_bunnyman`／`TECH.YOTR` | `carrot`。[接收](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L243-L249) | `RABBITOFFERING=3`，消费者包括 [[reference/prefabs/yotr_fightring_torch|枕头大战坑]]套装、挑战手套、兔灯、食物、睡帽和手枕／身枕。[挂载](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L190-L198) [配方](../../../raw/current/scripts/recipes.lua#L1124-L1147) |

## 关联机制导航

### 各族的消费者

| 对象 | 接线、触发与结果 | 入口 |
|---|---|---|
| 牛神龛 ← `yotb_stagemanager` | 主端监听 `yotb_contestenabled`、`yotb_contestfinished`；经理表示比赛已开放或进行中就显示 `idol2`。裁判席的开赛动作候选另查 `YOTB` 和 `yotb_conteststartable`。 | [显示条件](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L187-L195) [监听](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L263-L264) [派发](../../../raw/current/scripts/components/yotb_stagemanager.lua#L131-L167) [动作候选](../../../raw/current/scripts/componentactions.lua#L1024-L1028) |
| 鼠神龛 ← `yotc_raceprizemanager` | 主端监听 `yotc_ratraceprizechange`。读取 `_prize < TheWorld.state.cycles` 的结果，有奖显示 `idol_3`，否则显示 `idol_1`，事件可播放切换动画。该显示路径按经理的状态工作，`HasPrizeAvailable` 本身是竞赛日数比较。 | [显示](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L204-L218) [监听](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L288-L292) [奖品状态](../../../raw/current/scripts/components/yotc_raceprizemanager.lua#L64-L89) |
| 龙蝇神龛 ← `yotd_raceprizemanager` | 主端监听 `yotd_ratraceprizechange` 并在构造末尾主动刷新。有奖显示 `idol_2`，否则 `idol_1`。经理初始化时在 `YOTD` 未生效的分支清奖，跨天补奖分支要求 `YOTD`，发奖后减少数量并通知。 | [显示与监听](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L271-L287) [补奖／初始化／扣奖](../../../raw/current/scripts/components/yotd_raceprizemanager.lua#L32-L70) |
| 骑士神龛 → `yoth_knightmanager`／`yoth_hecklermanager` | 安放供品发 `ms_knightshrineactivated`，有供品的 `OnLoadPostPass` 再发。地面经理记录神龛，`IsKnightShrineActive` 要求记录非空且 `YOTH` 生效。查理舞台据此进入公主剧单检查，树篱取得公主服与头饰候选。原型台启用尝试让帮手落地，停用请求离开；经理另查演出、落地名额和返回计时。 | [登记](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L108-L142) [读档](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L279-L293) [经理](../../../raw/current/scripts/components/yoth_knightmanager.lua#L18-L40) [舞台](../../../raw/current/scripts/prefabs/charlie_stage.lua#L431-L450) [树篱](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L59-L65) [原型台回调](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L39-L75) [落地门槛](../../../raw/current/scripts/components/yoth_hecklermanager.lua#L147-L168) |
| 兔人神龛 → `cozy_bunnyman` | 交胡萝卜或从存档恢复供品后延时 3 秒检查 `YOTR`。为最多 9 个兔人槽计算环形家点和可走落点，给未追踪的槽排最多 5 秒的随机延时，槽位有可走落点才生成。神龛与兔人互相追踪，兔人脑通过该神龛维护枕头大战状态及赢家，神龛监听赢家移除时清空引用。 | [[reference/prefabs/cozy-bunnyman|舒适的兔人]] · [供品与恢复](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L230-L240) [读档](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L340-L348) [活动与地点](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L171) [槽数](../../../raw/current/scripts/tuning.lua#L6918) [生成与双向追踪](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L96-L111) [赢家](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L357-L374) [脑结算](../../../raw/current/scripts/brains/cozy_bunnymanbrain.lua#L508-L509) |

牛、鼠与龙的经理在地面和洞穴均挂载，骑士的两种经理在地面工厂挂载。五座本体在主端接入 `inspectable`、`lootdropper`、`workable`、`burnable`、`propagator`、`hauntable`，供品状态动态切换 `trader`／`prototyper`；兔人另有 `entitytracker`、`timer`，骑士另有 `timer`。鼠和兔人监听供品 `perished`，各自回调会清空并抛出 `spoiled_food`。[地面](../../../raw/current/scripts/prefabs/forest.lua#L698-L702) [洞穴](../../../raw/current/scripts/prefabs/cave.lua#L543-L545) [兔人组件](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L413-L451) [骑士组件](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L338-L373) [鼠腐烂回调](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L170-L177) [兔腐烂回调](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L323-L330)

## 常见陷阱与限制

- **兔人环形预览与主端落地分别检查**。本地 `override_testfn` 先做 `IsDeployPointClear2`，通过后检查距神龛 10 单位的 9 个环点是不是地面。主端 `MakeRecipeAtPoint` 走该配方的 `Map:CanDeployRecipeAtPoint`，使用配方的通行地面和 `min_spacing=2.2`；环点检查挂在预览组件。实际出兔另按半径 7 的家点向附近查可走偏移，允许出现有槽未生成的情形。[环参数](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L31-L32) [本地测试](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L457-L482) [配方](../../../raw/current/scripts/recipes.lua#L1466) [主端调用](../../../raw/current/scripts/components/builder.lua#L1113-L1123) [地图检查](../../../raw/current/scripts/components/map.lua#L624-L642) [出兔落点](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L171)
- **骑士来源与帮手实体分别管理**。供品的 `DropOffering` 与神龛自身 `onremove` 发注销，后者还显式移除 `inst.heckler`。供品的 `onremove` 走 `MakeEmpty`，该分支撤下原型台、取消待触发的帮手落地尝试，该清空函数没有发注销事件。[注销与取回](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L78-L106) [清空](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L156-L188) [供品及本体移除接线](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L336) [移除监听](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L372-L373)

## 验证记录

- 源码审阅：2026-11-28，Steam build `26797476`，核对五座本体／预览、同版简中名、活动建造、供品和配方，并取证各神龛的经理、赛事或生成接线。
- 未覆盖：各赛事的完整开赛与发奖流程、引擎内部地图测试、查理帮手演出状态全集。
- 游戏运行：未运行；未实测环点和出兔落点差异、活动跨天奖品状态或带供品读档。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施]]。
