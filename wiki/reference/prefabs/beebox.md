---
title: "蜂箱（beebox、beebox_hermit）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "玩家蜂箱与隐士蜂箱共用工蜂回巢及休眠产蜜。按世界状态与生长任务诊断停产，按采收、锤拆和烧毁分别处理蜂与库存。"
aliases: ["beebox","beebox_hermit","beebox_placer","蜂箱","隐士蜂箱","蜂箱收蜜","蜂箱休眠产蜜","蜂箱冬季","蜂箱不产蜜","beebox_crystal","beebox_garden","beebox_house","beebox_insect","beebox_victorian","beebox_hermit_shiny","beebox_hermit_yule"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/beebox.lua","languages/chinese_s.po","prefabutil.lua","recipes.lua","tuning.lua","components/harvestable.lua","components/childspawner.lua","components/pollinator.lua","worldsettingsutil.lua","worldsettings_overrides.lua","prefabs/bee.lua","brains/beebrain.lua","brains/beecommon.lua","stategraphs/SGbee.lua","actions.lua","standardcomponents.lua","components/lootdropper.lua","map/static_layouts/hermitcrab_01.lua","components/hermitcrab_relocation_manager.lua","components/wagpunk_arena_manager.lua","components/worldsettingstimer.lua","components/pearldecorationscore.lua","prefabs/hermitcrab.lua","prefabs/skinprefabs.lua","prefabskins.lua","prefabskin.lua","item_blacklist.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜂箱（beebox、beebox_hermit）

## 快速判断

- 两种蜂箱通过带满花粉的工蜂回巢加蜜。实体休眠时另有基础 300 秒的计时入口，采收上限都是六份。查[产蜜如何推进](#产蜜如何推进)判断灯光、季节、花与蜂的影响。[回巢与休眠](../../../raw/current/scripts/prefabs/beebox.lua#L144-L174)、[挂载和监听](../../../raw/current/scripts/prefabs/beebox.lua#L280-L303)
- 采收先清空产量，再按季节和采收者技能判断是否尝试放蜂。普通蜂箱能锤拆和烧毁，隐士蜂箱使用场景布局及迁居接线。[采收](../../../raw/current/scripts/prefabs/beebox.lua#L122-L142)、[变体差异](../../../raw/current/scripts/prefabs/beebox.lua#L339-L369)
- 野外的[[reference/prefabs/beehive|蜂窝]]靠生命值、受击防卫和死亡战利品实现交互，蜂箱使用独立的产蜜与采收组件。

## 注册与构造

| 注册与显名 | 工厂及身份 | 变体入口 |
|---|---|---|
| `beebox` 蜂箱 | `MakeBeebox` 接普通主模拟初始化，四点锤击工作量 | 科学二级（炼金引擎可提供）建造，用木板×2、蜜脾×1、蜜蜂×4，配方最小间距 2.5。[普通主模拟](../../../raw/current/scripts/prefabs/beebox.lua#L333-L350)、[配方](../../../raw/current/scripts/recipes.lua#L450)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L341990-L341992) |
| `beebox_hermit` 蜂箱 | 共用工厂和产蜜、出蜂。变体换动画和图标、加 `antlion_sinkhole_blocker`，发隐士实体登记事件，专属主模拟初始化为空 | `hermitcrab_01` 布局直接放置。迁居管理器收集此类型、为现有实体匹配落点和 `hermitcrab_fx_small`，复用[[reference/prefabs/hermitcrab_fx_small|既有特效主页]]。瓦格斯塔夫竞技场管理器用其和隐士标记计算布局原点与朝向。[变体构造](../../../raw/current/scripts/prefabs/beebox.lua#L352-L369)、[布局](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L147-L154)、[迁居分派](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L286-L325)、[实体登记](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L460-L477)、[布局计算](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L361-L383)、[监听](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1844)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L341995-L341997) |
| `beebox_placer` | 普通蜂箱的放置预览，蜂箱动画 `idle` | 预览用途见工厂返回和配方引用，预览只承载放置表现。[同厂返回](../../../raw/current/scripts/prefabs/beebox.lua#L367-L369)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L8-L64) |

工厂在 `SetPristine` 之前准备网络实体、光照观察器、结构标签和表现。主模拟继承共用逻辑后才调用变体专属初始化。普通蜂箱基础 bank／build 为 `bee_box`，隐士变体使用 `bee_box_hermitcrab`。[构造与端边界](../../../raw/current/scripts/prefabs/beebox.lua#L241-L303)、[后置初始化](../../../raw/current/scripts/prefabs/beebox.lua#L305-L330)

珍珠的蜂箱装饰分要求实体带 `beebox` 标签且有 `workable`。评分区内，`BEE_BOXES` 分支的箱子每个得 1 分，当前类别分低于 5 才尝试计分。隐士自带箱没有 `workable`，因此不计入。珍珠的蜂箱评论也用同一筛选，在 35 内找对象，找不到就用自身位置。[类别配置](../../../raw/current/scripts/components/pearldecorationscore.lua#L39)、[单位积分](../../../raw/current/scripts/components/pearldecorationscore.lua#L86-L90)、[蜂箱筛选](../../../raw/current/scripts/components/pearldecorationscore.lua#L377-L379)、[计分门槛](../../../raw/current/scripts/components/pearldecorationscore.lua#L501-L511)、[常规分值](../../../raw/current/scripts/tuning.lua#L9243-L9244)、[评论定位](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1478-L1482)

### 蜂箱皮肤

Steam build `26797476` 的 7 个皮肤分属两种蜂箱。普通 `beebox` 的默认 build 是 `bee_box`，隐士布局中的 `beebox_hermit` 使用 `bee_box_hermitcrab`。各自的换皮回调采用对应默认 build。普通蜂箱另有配方放置预览。[两个实体与预览](../../../raw/current/scripts/prefabs/beebox.lua#L333-L369) [换皮](../../../raw/current/scripts/prefabskin.lua#L1651-L1655) [宿主清单](../../../raw/current/scripts/prefabskins.lua#L238-L250)

- `beebox`：`beebox_crystal` 水晶穹顶蜂巢、`beebox_garden` 复古蜂房、`beebox_house` 甜蜜的家、`beebox_insect` 黄油蜜蜂、`beebox_victorian` 蜜蜂篮子。
- `beebox_hermit`：`beebox_hermit_shiny` 珍珠蜂壳、`beebox_hermit_yule`（简中键为 `n/a`，列入冬日盛宴活动锁）。[逐名注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1956-L2027) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L394850-L394882) [活动锁](../../../raw/current/scripts/item_blacklist.lua#L462-L464)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `harvestable`、`inspectable` | 保存蜂蜜产量，生成、采收和检查状态由配置回调接管，外观为 0／1／3／6 阶 | [[reference/components/harvestable]]、[[reference/components/inspectable]]。[外观阈值](../../../raw/current/scripts/prefabs/beebox.lua#L22-L28)、[检查结果](../../../raw/current/scripts/prefabs/beebox.lua#L208-L215)、[挂载](../../../raw/current/scripts/prefabs/beebox.lua#L280-L308) |
| `childspawner`、`worldsettingstimer` | 常规放蜂与补充用世界设置计时器，休眠下常规放蜂可入队，唤醒再释放。PreLoad 兼容旧组件计时数据 | [[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]。[旧档接线](../../../raw/current/scripts/prefabs/beebox.lua#L237-L239)、[到期处理](../../../raw/current/scripts/worldsettingsutil.lua#L34-L58)、[旧档与计时接线](../../../raw/current/scripts/worldsettingsutil.lua#L71-L121)、[延迟放蜂](../../../raw/current/scripts/components/childspawner.lua#L579-L595) |
| `workable`、`lootdropper`、`burnable`、`propagator` | 普通箱独有的锤拆、返还和燃烧传播；倒塌视觉复用已有页面 | [[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/prefabs/collapse_big]]。[普通箱接线](../../../raw/current/scripts/prefabs/beebox.lua#L339-L350) |
| 作祟、覆雪与月雹 | 共用初始化。`MakeHauntableWork` 注册的空回调返回 false，不推进工作 | [[reference/components/hauntable]]、[[reference/components/lunarhailbuildup]]。[接线](../../../raw/current/scripts/prefabs/beebox.lua#L305-L319)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 工蜂、蜂蜜与蜜脾 | 工蜂是放蜂产物，蜂蜜是采收产物，蜜脾参与普通箱制作 | [[reference/prefabs/bee-fireflies]]、[[reference/prefabs/honey]]、[[reference/prefabs/honeycomb]]。[产物与子体](../../../raw/current/scripts/prefabs/beebox.lua#L280-L287)、[合成材料](../../../raw/current/scripts/recipes.lua#L450) |

## 产蜜如何推进

1. **放出工蜂。** 共用 `childspawner` 的普通子体为 `bee`，允许水面偏移参与落点搜索。默认普通池上限 4，后续放蜂和补充的周期基准分别是 37.5 与 120 秒，组件设置周期时默认各带 ±10% 波动。常规放蜂启动会把外部放蜂时钟设为 0，首次尝试的时点由当前计时启用和出蜂门禁决定。春季时两段周期除以 1.33，上限取向上整为 6，设上限会按巢外数重填巢内数。非默认数值由世界设置覆盖。[季节调整](../../../raw/current/scripts/prefabs/beebox.lua#L223-L235)、[出蜂接线](../../../raw/current/scripts/prefabs/beebox.lua#L285-L303)、[启动重置时钟](../../../raw/current/scripts/components/childspawner.lua#L262-L269)、[抽取周期](../../../raw/current/scripts/components/childspawner.lua#L113-L119)、[周期设置](../../../raw/current/scripts/components/childspawner.lua#L153-L163)、[设置上限](../../../raw/current/scripts/components/childspawner.lua#L315-L320)、[落点检查](../../../raw/current/scripts/components/childspawner.lua#L547-L551)、[时长定义](../../../raw/current/scripts/tuning.lua#L19-L29)、[默认参数](../../../raw/current/scripts/tuning.lua#L1149-L1165)、[春季倍率](../../../raw/current/scripts/tuning.lua#L433)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1760-L1796)
2. **回巢结算。** 巢体成功放蜂会交给 `childspawner` 登记归属。工蜂采到至少六个不同的带 `flower` 对象后，Brain 有携粉回家分支，`SGbee` 执行缓冲的 `GOHOME`，动作交巢体的 `GoHome` 校验已登记的外出子体。随后才发 `childgoinghome`，蜂箱读蜂的当前采粉计数并调用 `Grow`，满箱继续维持六份。工蜂生成花可清掉采粉记录，因而计数以归巢回调时为准。[归属](../../../raw/current/scripts/components/childspawner.lua#L457-L480)、[放蜂](../../../raw/current/scripts/components/childspawner.lua#L615-L631)、[工蜂构造](../../../raw/current/scripts/prefabs/bee.lua#L264-L284)、[决策顺序](../../../raw/current/scripts/brains/beebrain.lua#L57-L81)、[回巢资格](../../../raw/current/scripts/brains/beecommon.lua#L41-L49)、[动作分派](../../../raw/current/scripts/stategraphs/SGbee.lua#L5)、[执行](../../../raw/current/scripts/stategraphs/SGbee.lua#L77-L91)、[回巢动作](../../../raw/current/scripts/actions.lua#L2957-L2969)、[采粉及清空](../../../raw/current/scripts/components/pollinator.lua#L1-L39)、[回巢结算](../../../raw/current/scripts/components/childspawner.lua#L668-L715)、[增长回调](../../../raw/current/scripts/prefabs/beebox.lua#L144-L152)
3. **休眠计时。** 进入休眠或休眠时冬季状态变化，会重查未烧焦、非冬季、巢内外普通蜂总数大于零，且半径 30 内可找到带 `flower` 标签的实体。满足时把配置时长设为 300 秒（10 个白天段 × 30 秒），已有暂停余时优先沿用；不满足时暂停。构造时白天且非冬季才开始常规放蜂；之后 `iscaveday`／进出光照控制放蜂和已有生长计时。休眠门槛在检查入口使用，单次到期的 `Grow` 接着按组件当前状态计数或再排程。[休眠条件与监听回调](../../../raw/current/scripts/prefabs/beebox.lua#L20-L75)、[计时开关](../../../raw/current/scripts/prefabs/beebox.lua#L160-L174)、[睡眠和时序](../../../raw/current/scripts/prefabs/beebox.lua#L198-L221)、[事件接线](../../../raw/current/scripts/prefabs/beebox.lua#L285-L303)、[统计口径](../../../raw/current/scripts/components/childspawner.lua#L169-L175)、[定时器消费](../../../raw/current/scripts/components/harvestable.lua#L128-L165)、[白天段时长](../../../raw/current/scripts/tuning.lua#L19-L29)、[蜂箱常量](../../../raw/current/scripts/tuning.lua#L1162-L1164)
4. **唤醒与读档。** 唤醒清 `growtime` 后暂停当前任务，但 `PauseGrowing` 可保留剩余时间。随后若满粉回巢加蜜后仍未满，组件会用这段 `pausetime` 再排一次计时，即使蜂箱已醒。存档保存产量、暂停时间及活动剩余时间，读到活动余时直接传给 `StartGrowing`。[回巢与清计时](../../../raw/current/scripts/prefabs/beebox.lua#L144-L174)、[唤醒](../../../raw/current/scripts/prefabs/beebox.lua#L198-L206)、[组件存读](../../../raw/current/scripts/components/harvestable.lua#L97-L115)、[再次排程](../../../raw/current/scripts/components/harvestable.lua#L128-L165)

关闭蜂类世界设置时，`BEEBOX_ENABLED` 停用外部放蜂／补充计时，构造时清空普通池。季节回调仍会按上限和巢外数重算池内数，读档也会按存档恢复池内数。普通显式放蜂只查组件自身的门禁，休眠产蜜也只查箱的状态、蜂数与花等条件。池内数重填后，满足对应条件仍可在采收时尝试放蜂，或在休眠时开始计时加蜜。[产蜜门禁](../../../raw/current/scripts/prefabs/beebox.lua#L30-L37)、[采收显式放蜂](../../../raw/current/scripts/prefabs/beebox.lua#L122-L142)、[季更](../../../raw/current/scripts/prefabs/beebox.lua#L223-L235)、[构造开关](../../../raw/current/scripts/prefabs/beebox.lua#L285-L303)、[重填](../../../raw/current/scripts/components/childspawner.lua#L315-L320)、[读档恢复](../../../raw/current/scripts/components/childspawner.lua#L434-L454)、[普通释放门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L727)、[计时禁用](../../../raw/current/scripts/components/worldsettingstimer.lua#L98-L100)

## 采收和拆除

- `HARVEST` 交 `harvestable` 执行。产量归零后才调蜂箱回调，回调清增长配置和暂停余时、更新外观，非冬季且采收者没有 `wormwood_bugs` 时尝试把巢内普通蜂放出并在有采收者时交战斗组件设置目标。每份当时产量生成一个蜂蜜，有采收者库存则尝试给物，否则抛到附近。[采收动作](../../../raw/current/scripts/actions.lua#L2652-L2659)、[结算顺序](../../../raw/current/scripts/components/harvestable.lua#L176-L214)、[蜂箱回调](../../../raw/current/scripts/prefabs/beebox.lua#L122-L142)、[放蜂门禁](../../../raw/current/scripts/components/childspawner.lua#L758-L792)
- 普通箱最终锤击先熄灭正在燃烧的火，再直接调用无采收者的 `Harvest()`，然后走配方返料、木质倒塌特效及移除。点燃先尝试放蜂并停止常规放蜂；烧尽后结构回调移除产蜜与放蜂组件，并把锤击工作量置为 1。烧焦后再锤保留返料链，蜂蜜已不能由采收组件产出。存档把正在燃烧也记为烧焦，读档执行烧尽回调。[锤拆顺序](../../../raw/current/scripts/prefabs/beebox.lua#L77-L90)、[存读档](../../../raw/current/scripts/prefabs/beebox.lua#L154-L183)、[点燃](../../../raw/current/scripts/prefabs/beebox.lua#L191-L196)、[工厂接线](../../../raw/current/scripts/prefabs/beebox.lua#L339-L350)、[烧焦终态](../../../raw/current/scripts/standardcomponents.lua#L52-L95)、[结构燃烧配置](../../../raw/current/scripts/standardcomponents.lua#L178-L185)、[返料与附加战利品](../../../raw/current/scripts/components/lootdropper.lua#L236-L254)

## 常见陷阱与限制

- **休眠与日夜。** 休眠计时只在未烧焦、非冬季、巢内外仍有普通蜂且 30 单位内能找到带 `flower` 标签的实体时启动。入暗或洞穴白昼结束可暂停已配置的计时，白昼有光时再按门禁尝试恢复。唤醒时留下的暂停余时可在满粉蜂回巢加蜜后重新排程。[休眠门禁](../../../raw/current/scripts/prefabs/beebox.lua#L20-L37)、[日夜与光照回调](../../../raw/current/scripts/prefabs/beebox.lua#L39-L75)、[唤醒与回巢](../../../raw/current/scripts/prefabs/beebox.lua#L144-L174)、[余时排程](../../../raw/current/scripts/components/harvestable.lua#L128-L165)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- 核验两个主体与预览的注册、配方和简中名，追踪共用的产蜜、回巢、放蜂计时、采收、拆毁及隐士布局和迁居接线。
- Steam build `26797476` 定向核对两种蜂箱的皮肤宿主、注册、简中键、活动锁和换皮回调。
- 未覆盖逐款皮肤的外观、迁居现场和旧档中唤醒顺序的实机表现。未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
