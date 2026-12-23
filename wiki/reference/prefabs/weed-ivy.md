---
title: "刺针旋花（weed_ivy）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "农田杂草刺针旋花的生成、成熟与蔓延条件，以及挖除求援、缠绕根须和焚烧产物。"
aliases: ["weed_ivy", "ivy_snare", "刺针旋花", "缠绕根须", "刺针旋花蔓延", "挖杂草被缠住"]
tags: [prefab, loot, event]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: ["prefabs/weed_defs.lua", "prefabs/weed_plants.lua", "prefabs/farm_plants.lua", "prefabs/ivy_snare.lua", "prefabs/farm_soil.lua", "components/farming_manager.lua", "components/growable.lua", "components/map.lua", "prefabs/hermithotspring.lua", "prefabs/icefishing_hole.lua", "components/lootdropper.lua", "standardcomponents.lua", "plantregistrydata.lua", "entityscript.lua", "stategraphs/SGwilson.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 刺针旋花（weed_ivy）

## 快速判断

- 职责与适用：刺针旋花是农田杂草世界实体。由随机种子株或季节播种生成，成熟后可自行蔓延，并响应附近植株被挖时的求援。[杂草定义](../../../raw/current/scripts/prefabs/weed_defs.lua#L33-L51)、[防御接线](../../../raw/current/scripts/prefabs/weed_defs.lua#L234-L269)
- 优先使用：找生成和成熟用 `WEED_DEFS.weed_ivy`，找挖除反击从 `call_for_reinforcements` 顺着 `defend_farm_plant` 追到缠绕根须 `ivy_snare`。[杂草求援](../../../raw/current/scripts/prefabs/weed_plants.lua#L11-L22)、[根须生成](../../../raw/current/scripts/prefabs/weed_defs.lua#L205-L232)
- 重要副作用：成株也无采摘交互。挖除会在移除前求援，焚尽回调生成灰烬后移除植株。[产物配置](../../../raw/current/scripts/prefabs/weed_defs.lua#L48-L51)、[成熟判断](../../../raw/current/scripts/prefabs/weed_plants.lua#L230-L252)、[挖除与焚尽](../../../raw/current/scripts/prefabs/weed_plants.lua#L53-L88)
- 修改边界：生长、求援与生成根须都由主模拟处理，两端共享动画构造和图鉴阶段字段。[端分界](../../../raw/current/scripts/prefabs/weed_plants.lua#L488-L534)、[主模拟接线](../../../raw/current/scripts/prefabs/weed_plants.lua#L536-L594)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `weed_ivy` | 以 `WEED_DEFS` 的键确定 `prefab`，由 `weed_plants.lua` 循环交给 `MakeWeed`。两端设置 `weed_ivy` 动画 bank／build、植株与同种标签和图鉴阶段 netvar。主模拟安装生长、挖除、烧毁回调和刺针旋花的求援监听，由 `small` 开始生长。 | 成株 `full` 是自然生长终段，进入时挂 `farm_plant_defender` 并启动蔓延计时。简中键 `STRINGS.NAMES.WEED_IVY` 对应「刺针旋花」。[定义](../../../raw/current/scripts/prefabs/weed_defs.lua#L12-L36)、[命名分配](../../../raw/current/scripts/prefabs/weed_defs.lua#L272-L278)、[导出](../../../raw/current/scripts/prefabs/weed_plants.lua#L599-L610)、[成长终段](../../../raw/current/scripts/prefabs/weed_plants.lua#L230-L252)、[成熟标签](../../../raw/current/scripts/prefabs/weed_defs.lua#L258-L269)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L354750-L354752) |

阶段记录在两端共享的 `_research_stage`。基本显示名在当前阶段能揭名（刺针旋花为成熟期）、图鉴已记录可揭名阶段，或本地玩家带 `farmplantidentifier` 时回落到「刺针旋花」，其余显示「植株」。[研究阶段](../../../raw/current/scripts/prefabs/weed_plants.lua#L24-L34)、[命名入口](../../../raw/current/scripts/prefabs/weed_plants.lua#L412-L425)、[成长图鉴定义](../../../raw/current/scripts/prefabs/weed_defs.lua#L280-L312)、[图鉴判定](../../../raw/current/scripts/plantregistrydata.lua#L51-L62)、[名称回落](../../../raw/current/scripts/entityscript.lua#L687-L692)、[Prefab 默认名](../../../raw/current/scripts/entityscript.lua#L840-L844)、[未知植株译名](../../../raw/current/scripts/languages/chinese_s.po#L345375-L345377)

## 生成、生长与清除

| 环节 | 条件与结果 | 证据 |
|---|---|---|
| 随机种子株 | 没有预先确定作物的 `farm_plant_randomseed` 发芽替换时，有 20% 走杂草池。刺针旋花在杂草池的权重是 0.5，与火荨麻和犁地草相同，必忘我为 5。 | [随机替换](../../../raw/current/scripts/prefabs/farm_plants.lua#L130-L153)、[杂草权重](../../../raw/current/scripts/prefabs/weed_defs.lua#L43-L46)、[建表](../../../raw/current/scripts/prefabs/weed_defs.lua#L336-L341)、[常量](../../../raw/current/scripts/tuning.lua#L97-L103) |
| 季节播种 | 换季时，农田营养格秋 5%／春 15% 预约。生成时要求同格还有有效营养覆盖，优先占用同格 `soil` 实体，否则尝试可耕点。找到落点后才抽同一杂草权重表。 | [生成](../../../raw/current/scripts/components/farming_manager.lua#L238-L272)、[预约](../../../raw/current/scripts/components/farming_manager.lua#L274-L293)、[季节概率](../../../raw/current/scripts/tuning.lua#L5834-L5838) |
| 生长 | 自然经历 `small → med → full`，两个计时分别在 1.2–1.8 天与 0.8–1.2 天内独立取值。升至 `med` 或 `full` 前尝试消耗土壤养分，有养分格时，各类养分的实际扣除量取存量与配置扣除量的较小值。缺少养分格或存量不足时，生长组件仍会切阶段。起火暂停生长，熄灭可恢复。`full` 的阶段函数停掉自然成长并关闭魔法催长资格。 | [时长分配](../../../raw/current/scripts/prefabs/weed_defs.lua#L17-L36)、[阶段逻辑](../../../raw/current/scripts/prefabs/weed_plants.lua#L147-L161)、[阶段回调](../../../raw/current/scripts/prefabs/weed_plants.lua#L180-L256)、[养分入口](../../../raw/current/scripts/prefabs/weed_plants.lua#L40-L45)、[扣除上限](../../../raw/current/scripts/components/farming_manager.lua#L400-L418)、[写入并返回](../../../raw/current/scripts/components/farming_manager.lua#L451-L455)、[切阶段](../../../raw/current/scripts/components/growable.lua#L121-L136)、[起火与熄灭](../../../raw/current/scripts/prefabs/weed_plants.lua#L81-L98) |
| 自身蔓延 | 成株计时首次或失败后为 6–8 天，成功一次后隔 12–14 天。半径 10 内先试最多三个 `soil`，候选距母株须严格大于 7，候选周围半径 7 内无同种。没有合格土堆则在距母株 10–15 世界单位处最多试三个可耕点，同样筛同种。命中后消耗土堆或塌陷可耕点，生成一棵同种新株。 | [距离与时长](../../../raw/current/scripts/prefabs/weed_defs.lua#L38-L41)、[计时启停](../../../raw/current/scripts/prefabs/weed_plants.lua#L164-L172)、[落点和重排](../../../raw/current/scripts/prefabs/weed_plants.lua#L281-L341) |
| 挖除 | `DIG` 工作量 1。完成时走掉落回调、向附近植株求援、生成泥土特效，在农田地皮原位新建并塌陷 `farm_soil` 后移除本株。刺针旋花各生长阶段均无 `pickable`，`SetupLoot` 因此不登记采摘品。 | [工作量](../../../raw/current/scripts/prefabs/weed_plants.lua#L568-L574)、[挖除](../../../raw/current/scripts/prefabs/weed_plants.lua#L53-L79)、[土堆塌陷](../../../raw/current/scripts/prefabs/farm_soil.lua#L22-L31)、[掉落表](../../../raw/current/scripts/prefabs/weed_plants.lua#L104-L109)、[成株配置](../../../raw/current/scripts/prefabs/weed_plants.lua#L230-L237) |
| 焚烧 | 引火使用小型可燃 helper 的 10 秒燃烧时长。焚尽在植株位置生成 `ash`，调用 `DropLoot` 后移除。原版植株回调未设置树炭等额外产物。 | [燃烧时长与默认回调](../../../raw/current/scripts/standardcomponents.lua#L166-L176)、[植株覆盖回调](../../../raw/current/scripts/prefabs/weed_plants.lua#L576-L582)、[焚尽回调](../../../raw/current/scripts/prefabs/weed_plants.lua#L81-L88)、[掉落生成](../../../raw/current/scripts/components/lootdropper.lua#L186-L256) |

## 挖除求援与缠绕根须

1. 挖掉普通杂草或农田植株时，求援从被挖对象的位置查半径 10 内带 `farm_plant_defender` 的实体，并向第一个没在燃烧的候选发送 `defend_farm_plant`。杂草会先移除自身的防御标签，所以铲一株成熟刺针旋花时，参与求援的是附近其他合格成株。农田植株先筛掉 `plantkin` 作业者，刺针旋花的监听器也会拒绝空、无效或带 `plantkin` 的目标。[杂草求援](../../../raw/current/scripts/prefabs/weed_plants.lua#L11-L22)、[农田植株求援](../../../raw/current/scripts/prefabs/farm_plants.lua#L17-L28)、[农田植株挖除](../../../raw/current/scripts/prefabs/farm_plants.lua#L67-L82)、[目标过滤](../../../raw/current/scripts/prefabs/weed_defs.lua#L234-L255)、[搜索距离](../../../raw/current/scripts/tuning.lua#L5859-L5860)
2. 响应时先处理旧根须，再围绕目标当前位置布点。普通目标取 6 个角向候选，半径为目标物理半径＋0.4。带 `largecreature` 的目标取 12 个候选，额外半径改为 1.4。通行检查接受陆地格或可视地面，参数关闭水面通行与船平台回退。随后用 `IsPointNearHole` 按实体的 `groundhole` 标签与半径判定近孔，温泉和冰钓洞也带该标签。两关都通过才生成根须。[布点](../../../raw/current/scripts/prefabs/weed_defs.lua#L205-L232)、[目标尺寸和旧根须](../../../raw/current/scripts/prefabs/weed_defs.lua#L234-L254)、[通行判断](../../../raw/current/scripts/components/map.lua#L40-L72)、[近孔判定](../../../raw/current/scripts/components/map.lua#L206-L225)、[温泉标签](../../../raw/current/scripts/prefabs/hermithotspring.lua#L644)、[冰钓洞标签](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L125)
3. 至少生成一条根须才由母株预约 0.25 秒后的单次攻击。结算时重新校验目标有效、有 `health`、未死且有 `combat`，对其调用基础伤害 10 的 `GetAttacked`，接着派发 `snared`。派发不使用 `GetAttacked` 的返回值。活着的玩家收到事件后进入 `startle`，该状态在骑乘或兽化时持续 6 帧，其他情况为 9 帧。[伤害与派发](../../../raw/current/scripts/prefabs/weed_defs.lua#L198-L203)、[预约](../../../raw/current/scripts/prefabs/weed_defs.lua#L246-L254)、[基础伤害](../../../raw/current/scripts/tuning.lua#L5859-L5860)、[玩家事件](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1982-L1986)、[状态计时](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12930-L12966)
4. 「缠绕根须」是有碰撞的世界实体，主模拟生命 40，不存档。目标离开单条根须的验证范围、死亡或失效时，周期检查启动根须撤除。一条归属仍有效的根须死亡会触发母株清掉同批根须，母株移除也会清理根须。死亡回调立即关闭碰撞，约 1.5 秒后移除实体。[目标检查与死亡](../../../raw/current/scripts/prefabs/ivy_snare.lua#L11-L48)、[碰撞与组件](../../../raw/current/scripts/prefabs/ivy_snare.lua#L87-L123)、[归属清理](../../../raw/current/scripts/prefabs/weed_defs.lua#L175-L195)、[母株移除监听](../../../raw/current/scripts/prefabs/weed_defs.lua#L267-L269)、[根须简中名](../../../raw/current/scripts/languages/chinese_s.po#L346920-L346922)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `growable`、`timer` | 三段生长，`spread` 到期另行计算下一轮 | 主模拟。`growoffscreen` 开启，成株启动蔓延 | [[reference/components/growable#关键接口]]、[[reference/components/timer#关键接口]]、[初始化](../../../raw/current/scripts/prefabs/weed_plants.lua#L548-L563) |
| `farmsoildrinker`、`farmplanttendable` | 读定义用水速率，照料后预约 `farm_plant_happy` | 主模拟。小株与中株可照料，成株关闭 | [[reference/components/farmsoildrinker#关键接口]]、[[reference/components/farmplanttendable#关键接口]]、[照料与特效](../../../raw/current/scripts/prefabs/weed_plants.lua#L3-L9)、[初始化](../../../raw/current/scripts/prefabs/weed_plants.lua#L551-L555) |
| `inspectable`、`plantresearchable`、`_research_stage` | 检视状态、植物图鉴阶段；另按名称识别条件显示基本名 | 主模拟写入阶段，两端可读 | [[reference/components/inspectable#关键接口]]、[[reference/components/plantresearchable#关键接口]]、[阶段写入](../../../raw/current/scripts/prefabs/weed_plants.lua#L24-L38)、[两端字段](../../../raw/current/scripts/prefabs/weed_plants.lua#L521-L530)、[服务端组件](../../../raw/current/scripts/prefabs/weed_plants.lua#L539-L546) |
| `workable`、`lootdropper`、`hauntable` | 挖除工作量、按采摘能力设置掉落表、微小作祟收益 | 主模拟。成株依然无 `pickable` | [[reference/components/workable#关键接口]]、[[reference/components/lootdropper#关键接口]]、[[reference/components/hauntable#关键接口]]、[挂载](../../../raw/current/scripts/prefabs/weed_plants.lua#L565-L574) |
| `burnable`、`propagator`、`waxable` | 小型可燃和传播 helper，植株专用焚尽回调，打蜡使用喷雾入口 | 主模拟。详见对应 helper | [[reference/components/burnable#关键接口]]、[[reference/components/propagator#关键接口]]、[[reference/components/waxable#关键接口]]、[植株接线](../../../raw/current/scripts/prefabs/weed_plants.lua#L576-L584)、[蜡封 helper](../../../raw/current/scripts/standardcomponents.lua#L1681-L1685) |
| 农田压力 | 带 `farm_plant_killjoy`，由附近作物的压力检查读取 | 作物按自己的容差判定 | [[reference/prefabs/farm-plants#七类压力与照料]]、[标签](../../../raw/current/scripts/prefabs/weed_plants.lua#L503-L510)、[作物消费端](../../../raw/current/scripts/prefabs/farm_plants.lua#L169-L176) |
| `ivy_snare` | 合格落点生成的「缠绕根须」。主模拟带 `inspectable`、`combat`、`health` 和小型可燃／传播 helper | 根须负责碰撞、表现和生命周期；刺针旋花安排该次攻击 | [实体构造](../../../raw/current/scripts/prefabs/ivy_snare.lua#L69-L123)、[根须与攻击调度](../../../raw/current/scripts/prefabs/weed_defs.lua#L205-L255) |

## 常见陷阱与限制

- 清掉孤立的一株成熟刺针旋花时，求援先移除本株的防御标签。挖普通作物、幼株或集群内的成株时，邻近成株仍可能响应。[广播顺序](../../../raw/current/scripts/prefabs/weed_plants.lua#L11-L22)、[普通作物求援](../../../raw/current/scripts/prefabs/farm_plants.lua#L17-L28)
- 改写阶段时应检查成熟标签的反向分支。源码在已带 `farm_plant_defender` 的植株进入非成熟阶段时调用实体 `Remove("farm_plant_defender")`，该方法会发出 `onremove` 并移除实体。自然成长按小株、中株、成株向前推进。[阶段回调](../../../raw/current/scripts/prefabs/weed_defs.lua#L258-L265)、[实体移除](../../../raw/current/scripts/entityscript.lua#L1738-L1754)

## 验证记录

- 核验范围为 Steam build `26474873` 的动态登记、图鉴显名、生长蔓延、清除、求援和根须生命期。
- 未覆盖蜡封变体、特殊角色对伤害的结算、多人同时挖除和资源表现。
- 游戏运行未验证。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 其他杂草的采摘物、蔓延和挖除再生见 [[reference/prefabs/weeds#生成与增殖|杂草产物]]。

返回 [[index/reference/prefabs/crops-seeds-gathered-index|作物、种子与采集物]]。
