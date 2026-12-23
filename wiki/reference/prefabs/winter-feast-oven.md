---
title: "砖砌烤炉与冬季盛宴增益"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "冬季盛宴解锁砖砌烤炉配方。烤熟的成品可采摘，也可在锤拆待取的炉子时掉落。餐桌开宴另给就餐者叠加计时增益，死亡时按剩余时长决定是否掉落节日欢愉。"
aliases: ["wintersfeastoven", "wintersfeastoven_placer", "wintersfeastbuff", "砖砌烤炉", "冬宴烤炉", "砖砌烤炉放置预览", "冬季盛宴增益", "开餐增益", "开餐 buff", "取冬宴菜"]
tags: [prefab, building, event, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wintersfeastoven.lua", "prefabs/wintersfeastbuff.lua", "prefabs/forest.lua", "prefabs/cave.lua", "prefabutil.lua", "recipes.lua", "recipes_filter.lua", "recipe.lua", "techtree.lua", "constants.lua", "simutil.lua", "map/customize.lua", "tuning.lua", "wintersfeastcookedfoods.lua", "prefabs/wintersfeastcookedfoods.lua", "components/playercontroller.lua", "components/builder.lua", "components/prototyper.lua", "components/madsciencelab.lua", "components/pickable.lua", "components/lootdropper.lua", "components/feasts.lua", "components/debuffable.lua", "components/debuff.lua", "components/timer.lua", "components/hunger.lua", "components/sanity.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 砖砌烤炉与冬季盛宴增益

## 快速判断

- 砖砌烤炉的建造科技随冬季盛宴的主项或额外项启用而解锁。已放置的空闲烤炉提供自己的菜谱科技，烹饪及待取菜时停用制作站，取出真菜后重新启用。[活动科技](../../../raw/current/scripts/constants.lua#L1309-L1312) [双路应用](../../../raw/current/scripts/simutil.lua#L624-L659) [工厂接线](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L155-L188)
- 菜谱使用 `wintercooking_*` 占位注册，制造动作扣配料并启动两段烤制。烤熟后 `pickable` 保存真菜注册名，正常取菜会生成成品，锤拆待取的烤炉也会掉落真菜。菜谱与倍率见 [[reference/prefabs/wintersfeast-foods#假-prefab-与配方-product|冬宴菜品]]。[制造扣料](../../../raw/current/scripts/components/builder.lua#L712-L724) [烤炉接收](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L105-L114) [取菜生成](../../../raw/current/scripts/components/pickable.lua#L493-L513) [待取时锤拆](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L235-L239)
- `wintersfeastbuff` 由餐桌开宴结算挂给就餐者。就餐增加剩余时长，饱腹消耗乘数降为 0，并有生命、饥饿与理智收益。死亡时剩余至少 25 秒会掉 1 个“节日欢愉”。[附着与掉落](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L37-L60) [增时](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L78-L97) [调值](../../../raw/current/scripts/tuning.lua#L5194-L5205)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wintersfeastoven` | `fn`，网络结构。共用 Transform、AnimState、SoundEmitter、Light、小地图、障碍和积雪符号。pristine 后仅主模拟装制作、计时、取菜等组件 | 简中名“砖砌烤炉”。建造配方为石砖、大理石、木头各 ×1。[注册](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L413-L416) [构造](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L295-L365) [配方](../../../raw/current/scripts/recipes.lua#L1428) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355050-L355052) |
| `wintersfeastoven_placer` | `MakePlacer`，无网络、不存档，挂 `placer` | 采用同炉体的 `wintersfeast_oven` bank／build 和 `idle_closed`。树盆与烤炉均由玩家控制器读取 `recipe.placer` 生成预览并接测点。此名为内部放置预览标识。[注册](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L416) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L19) [预览组件](../../../raw/current/scripts/prefabutil.lua#L31-L43) [放置消费](../../../raw/current/scripts/components/playercontroller.lua#L1552-L1571) |
| `wintersfeastbuff` | `fn`，主模拟的隐藏无网实体，挂 `debuff` 与 `timer`。非主模拟分支排零延迟移除 | “冬季盛宴增益”为用途描述。附着后父挂目标，计时器 `buffover` 基础 7 秒。另有独立联网粒子 [[reference/prefabs/wintersfeastbuff_fx|冬季盛宴特效]]。[构造](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L103-L135) [注册](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L168) |

## 建炉、做菜与取菜

1. **建造门禁。** 建炉使用 `TECH.WINTERS_FEAST`，原始 SCIENCE 为 10。配方构造把传入科技表直接传给 `TechTree.Create` 补齐键，仍引用同一张表。因此主项 `ApplySpecialEvent` 或额外项 `ApplyExtraEvent` 应用冬季盛宴，都可把此配方的 SCIENCE 降到 0。本快照初始主项为 `SPECIAL_EVENTS.WINTERS_FEAST`，额外表为空。应用默认主项时会降低要求。世界设置可覆盖主项，选了其他主项时仍可用额外项 `winters_feast = "enabled"` 启用冬季盛宴。配置和应用时机见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]。[建炉配方](../../../raw/current/scripts/recipes.lua#L1428) [科技档](../../../raw/current/scripts/constants.lua#L1309-L1312) [配方引用](../../../raw/current/scripts/recipe.lua#L113-L117) [原表补键](../../../raw/current/scripts/techtree.lua#L73-L79) [活动初值](../../../raw/current/scripts/constants.lua#L843-L859) [活动设置项](../../../raw/current/scripts/map/customize.lua#L665-L675) [科技应用](../../../raw/current/scripts/simutil.lua#L624-L659)
2. **接收菜谱。** 菜谱用 `TECH.WINTERSFEASTCOOKING_ONE`，带 `nounlock`、`manufactured`，每条需要节日欢愉 ×1。炉子就绪时由 `MakePrototyper` 提供该制作站科技。正常制造要求有匹配科技的活动制作站，`Builder:DoBuild` 在制造分支扣配料并返回成功，构建成功回调再通过 `Prototyper:Activate` 把配方交给烤炉。烤炉在脚本加载时用 `orderedPairs(fooddef.foods)` 构造 18 项菜名数组，并生成 `wintercooking_` 占位映射和依赖。开炉时按 `product` 验证名单并开始两段计时，阶段开始移除 `prototyper`。此链由制作站能力驱动，既有烤炉的 `StartMakingScience` 不再查询活动旗标。[菜名与映射](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L35-L46) [菜谱](../../../raw/current/scripts/recipes.lua#L1440-L1457) [制作站树](../../../raw/current/scripts/tuning.lua#L1403-L1405) [制造检查](../../../raw/current/scripts/components/builder.lua#L670-L677) [扣料](../../../raw/current/scripts/components/builder.lua#L712-L724) [成功回调](../../../raw/current/scripts/components/builder.lua#L1045-L1088) [调用制作站](../../../raw/current/scripts/components/builder.lua#L68-L74) [派发](../../../raw/current/scripts/components/prototyper.lua#L80-L86) [CanCookPrefab](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L90-L103)、[开炉](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L105-L114) [制作站接线](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L155-L161) [停用制作站](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L183-L190)
3. **交付真菜。** 计时结束调 `OnScienceWasMade`，把占位 product 映成真菜名。炉子把它写入 `pickable`，用 `swap_food` 显示待取状态。正常 `PICK` 触发取菜，`pickable` 生成 1 件真菜并交给具有 inventory 的采摘者处理。无 inventory 的采摘者触发炉位落地分支。回调清显示、关取菜交互、重挂制作站，暂停状态阻止已取走的菜按 `pickable` 参数再生。[装盘](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L66-L75) [结算映射](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L217-L233) [动作](../../../raw/current/scripts/actions.lua#L1934-L1953) [候选](../../../raw/current/scripts/componentactions.lua#L665-L669) [取菜生成](../../../raw/current/scripts/components/pickable.lua#L493-L513) [份数默认值](../../../raw/current/scripts/components/pickable.lua#L222-L228) [取菜回调与再生门禁](../../../raw/current/scripts/components/pickable.lua#L535-L572) [恢复站点](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L163-L174) [暂停接线](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L345-L348)
4. **恢复与拆炉。** 保存待取菜时，炉体存真菜名，加载时重建待取状态。烹饪中由 `madsciencelab` 存占位 product、阶段和剩余时间，读档恢复本段剩余时间，炉的 `OnLoad` 按产品重设后续段时长并开灯。烤炉锤 4 下拆掉，`lootdropper` 走配方返料。已经烤熟且仍待取时，锤拆会把真菜名加入掉落表，由 `DropLoot` 生成并抛出成品。烹饪中锤拆尚无这道成品。[炉体上下线](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L279-L293) [组件恢复](../../../raw/current/scripts/components/madsciencelab.lua#L23-L41) [计时存档](../../../raw/current/scripts/components/madsciencelab.lua#L53-L68) [先恢复组件](../../../raw/current/scripts/entityscript.lua#L2013-L2021) [锤拆](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L235-L246) [锤击工作量](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L350-L355) [掉落表与返料](../../../raw/current/scripts/components/lootdropper.lua#L236-L250) [逐项生成](../../../raw/current/scripts/components/lootdropper.lua#L443-L445) [生成和抛出](../../../raw/current/scripts/components/lootdropper.lua#L382-L402)

## 开餐增益与死亡馈赠

- `feasts` 在桌组有就餐者时每 1/3 秒先让各桌扣份，再统计仍在槽内且带 `wintersfeastcookedfood` 的菜，逐位尝试 `AddDebuff`，取得实例后传入桌组就餐人数、按真实注册名去重的菜种数、冬宴菜总数。地表与洞穴均安装 `feasts`，地表安装处位于冬宴活动判断之外。[节奏](../../../raw/current/scripts/components/feasts.lua#L24) [每组结算](../../../raw/current/scripts/components/feasts.lua#L57-L101) [开始轮询](../../../raw/current/scripts/components/feasts.lua#L134-L139) [地表](../../../raw/current/scripts/prefabs/forest.lua#L687-L694) [洞穴](../../../raw/current/scripts/prefabs/cave.lua#L538-L544)
- 加成使用 `((人数^0.3 × 0.3 × 种类数) + (总菜数 − 种类数) × 0.2) × 总日长 ÷ 2 ÷ 180` 秒，每 tick 的正值追加到剩余时间。普通加 buff 请求复用同名实例，并且该 Prefab 只设置附着与脱离回调。50 秒用于反馈强度封顶和死亡掉落门槛，续时公式本身不把剩余时长截到 50 秒。[续时与强度](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L25-L35) [加时公式](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L78-L97) [回调接线](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L123-L132) [同名实例](../../../raw/current/scripts/components/debuffable.lua#L95-L108) [延长回调语义](../../../raw/current/scripts/components/debuff.lua#L53-L57) [计时器](../../../raw/current/scripts/components/timer.lua#L95-L114)
- 附着后每 2 秒对活着且非玩家鬼魂的目标回复 1 生命，有 hunger 时再回 0.3125 饥饿值。附着还把饥饿自然消耗的乘数置 0，给理智速率加约 0.167／秒。挂载需目标具备 hunger 与 sanity，定时回补另读 health。显示粒子间隔与循环声强度随剩余时长变化，细节见 [[reference/prefabs/wintersfeastbuff_fx#buff-fx-的触发链进食--debuff--变频投放|增益粒子]]。[回补与附着](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L9-L23) [附着与修正](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L37-L60) [默认时间和日耗](../../../raw/current/scripts/tuning.lua#L19-L41) [增益常量](../../../raw/current/scripts/tuning.lua#L5194-L5205) [饥饿消耗](../../../raw/current/scripts/components/hunger.lua#L153-L154) [理智速率](../../../raw/current/scripts/components/sanity.lua#L587-L595) [按时间结算](../../../raw/current/scripts/components/sanity.lua#L609)
- 目标 `death` 时剩余计时达到 `50 × 0.5 = 25` 秒，先生成并抛出 1 个节日欢愉，再停止 buff。到期或失去有效健康状态也会停止，但掉落挂在死亡监听上。脱离清两个 modifier 并移除 buff 实体，`onremove` 回调清除目标标签。[死亡监听](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L43-L59) [定时处理](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L9-L23) [脱离与到期](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L62-L76) [停止接口](../../../raw/current/scripts/components/debuff.lua#L28-L31)

## 关联机制导航

| 类型／对象 | 如何使用 | 适用范围 | Wiki／证据 |
|---|---|---|---|
| `prototyper`、`madsciencelab` | 空闲时提供菜谱科技。阶段队列消费产品映射和每段烹饪时长 | 主模拟炉体，忙或待取时移除制作组件 | [[reference/components/prototyper]]、[[reference/components/madsciencelab]]。[安装](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L334-L340) [时长更新](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L77-L88) [制作筛选组](../../../raw/current/scripts/recipes_filter.lua#L669-L687) |
| `pickable`、`inspectable` | 等待取菜、取菜后清空，检视按待取或烹饪进度给状态 | 主模拟炉体 | [[reference/components/pickable]]、[[reference/components/inspectable]]。[状态](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L267-L271) [安装](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L342-L348) |
| `lootdropper`、`workable`、`hauntable`、`lunarhailbuildup` | 拆炉掉落、受击音画、闹鬼值和积雪 helper 的冰雹覆层 | 主模拟炉体 | [[reference/components/lootdropper]]、[[reference/components/workable]]、[[reference/components/hauntable]]、[[reference/components/lunarhailbuildup]]。[工厂接线](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L350-L360) [积雪 helper](../../../raw/current/scripts/standardcomponents.lua#L850-L861) |
| `debuff`、`debuffable`、`timer` | 成员增益挂载与脱离、`keepondespawn`，计时与加时。独立实体不自存，宿主 `debuffable` 有附属增益存读路径 | 增益宿主与目标均在主模拟 | [[reference/components/debuff]]、[[reference/components/debuffable]]、[[reference/components/timer]]。[组件接线](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L113-L132) [附着门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2161) [宿主存读](../../../raw/current/scripts/components/debuffable.lua#L126-L149) |
| 餐桌、菜品与节日欢愉 | 冬宴餐桌负责开宴和扣份，真菜由同名菜品工厂注册，节日欢愉既是烤炉配料也是死亡馈赠 | 实际制造和开宴为主模拟操作 | [[reference/prefabs/table_winters_feast#开宴与结算|餐桌结算]]、[[reference/components/feasts]]、[[reference/prefabs/wintersfeast-foods]]、[[reference/prefabs/wintersfeast-consumables]]。[成品注册](../../../raw/current/scripts/prefabs/wintersfeastcookedfoods.lua#L72-L80) |
| 烤炉火层、灯、粒子 | 炉火 FX 父挂炉子并由炉子移除，灯光在炉子本体。buff 粒子在父挂增益实体当时的世界坐标独立生成 | 两个 FX 由各自宿主主模拟生成 | [[reference/prefabs/wintersfeastbuff_fx]]。[炉火父挂与移除](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L48-L64) [炉灯参数](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L310-L314) [粒子与父挂](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L29-L42) [定时调用实参](../../../raw/current/scripts/entityscript.lua#L1555-L1563) |

## 常见陷阱与限制

- 菜谱占位实体服务于配方注册，主模拟直接生成它只会创建一个排队移除的 `CLASSIFIED` 实体。扩展时需在生成菜名数组前加入数据，另配菜谱。`CanCookPrefab` 查找 `wintercooking_` 后比对余串，完成时则按整个 product 查映射，故额外前缀可能通过开炉检查却没有成品。占位注册用 `pairs`，不要依赖返回顺序。[CanCookPrefab](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L90-L103)、[开炉](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L105-L114) [装盘条件](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L217-L220)[占位工厂](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L396-L411) [动态注册](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L418-L421)
- 已知菜谱和制作站科技是不同条件。制造时仍须当前站有效并能提供所需科技，烤到一半或未取菜都不提供该站的制作组件。[制造门禁](../../../raw/current/scripts/components/builder.lua#L670-L677) [摘下站点](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L66-L75) [开炉](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L183-L190)
- 建造科技在应用世界活动设置时更新。已有餐桌结算、增益计时及死亡掉落链按各自状态运行。这些回调由餐桌和 debuff 接线，未在回调内复查活动。[科技应用](../../../raw/current/scripts/simutil.lua#L624-L659) [桌组结算](../../../raw/current/scripts/components/feasts.lua#L57-L101) [死亡回调](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L43-L52)

## 验证记录

- Steam build 27075228 复核砖砌烤炉译名、默认活动、主项与额外项的科技应用，其他来源字节未变。
- Steam build 26797476。静态核对砖砌烤炉、预览和增益实体的注册、显示名路径、活动配方与站点条件、两段烤制和成品消费、读档及开餐叠时和死亡馈赠。
- 未覆盖客户端实显、同时操作同一烤炉的实际时序、分片迁移和重连的增益恢复。未运行游戏。

返回 [[index/reference/prefabs/winter-feast-index|冬季盛宴]]。

- 2026-12-20 按 Steam buildid 27519578 核对。初始主项改为冬季盛宴，应用配置才更新科技。烤炉按数据生成 18 菜数组，开炉比对后缀，出菜查完整占位键。旧档仍分烤制和待取两条。仅静态核对，未实机测试。
