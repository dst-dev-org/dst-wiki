---
title: "漏雨的小屋与鱼人工艺屋（mermhouse、mermhouse_crafted）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "天然与沃特建造的鱼人屋共用昼夜放鱼人、应战和回巢入口。核对两种房屋的住户上限、海带盘加速、万圣夜木乃伊及烧拆掉落。"
aliases: ["mermhouse", "mermhouse_crafted", "mermhouse_placer", "mermhouse_crafted_placer", "漏雨的小屋", "鱼人工艺屋", "鱼人屋刷鱼人", "鱼人屋冬天", "鱼人回巢", "木乃伊鱼人屋", "拆鱼人屋掉鱼", "mermhouse_crafted_fantasy", "mermhouse_crafted_mystical", "mermhouse_crafted_swamp", "魔幻鱼人屋", "神秘鱼人屋", "苔藓鱼人屋"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mermhouse.lua", "languages/chinese_s.po", "prefabutil.lua", "map/rooms/forest/merms.lua", "map/rooms/forest/terrain_marsh.lua", "recipes.lua", "prefabs/wurt.lua", "tuning.lua", "worldsettings_overrides.lua", "components/childspawner.lua", "worldsettingsutil.lua", "components/worldsettingstimer.lua", "prefabs/merm.lua", "brains/mermbrain.lua", "brains/mummymermbrain.lua", "stategraphs/SGmerm.lua", "stategraphs/commonstates.lua", "actions.lua", "prefabs/offering_pot.lua", "containers.lua", "mathutil.lua", "components/workable.lua", "standardcomponents.lua", "components/lootdropper.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 漏雨的小屋与鱼人工艺屋（mermhouse、mermhouse_crafted）

## 快速判断

- 职责与适用：两种屋都放普通鱼人 `merm`，常规放出按昼夜和冬季处理。默认漏雨的小屋有 3 个普通名额和 3 个应急名额，鱼人工艺屋有 1 个普通名额。沃特的海带盘只改工艺屋的补充周期。守卫和鱼人王门禁见 [[reference/prefabs/mermwatchtower|鱼人堡垒]]。[共同开停](../../../raw/current/scripts/prefabs/mermhouse.lua#L122-L158)、[昼夜](../../../raw/current/scripts/prefabs/mermhouse.lua#L210-L218)、[野生配置](../../../raw/current/scripts/prefabs/mermhouse.lua#L329-L344)、[工艺屋配置](../../../raw/current/scripts/prefabs/mermhouse.lua#L410-L427)、[默认值](../../../raw/current/scripts/tuning.lua#L4761-L4766)
- 优先使用：放员、回巢与补充见[放出、回巢与补充](#放出回巢与补充)，两种屋的名额与放出门禁从[共同开停](../../../raw/current/scripts/prefabs/mermhouse.lua#L122-L158)核对。
- 重要副作用：锤击、点燃、作祟和附近住户应战可直接请求放出屋内鱼人。漏雨的小屋拆出淡水鱼，烧尽再拆会把鱼改为熟小鱼块。[锤击](../../../raw/current/scripts/prefabs/mermhouse.lua#L99-L119)、[点燃与作祟](../../../raw/current/scripts/prefabs/mermhouse.lua#L200-L237)、[住户应战](../../../raw/current/scripts/prefabs/merm.lua#L194-L229)、[固定掉落](../../../raw/current/scripts/prefabs/mermhouse.lua#L21-L26)、[烧焦掉落](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)、[鱼的覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4548)
- 修改边界：共用工厂在主模拟端接锤拆、掉落、作祟和存档。各变体继续进入自己的服务端初始化。[共同工厂](../../../raw/current/scripts/prefabs/mermhouse.lua#L240-L316)

## 注册与构造

两个建筑共享 `MakeMermHouse`。端分界前装网络、障碍物理、覆雪外观和各自的动画资源。服务端安装掉落、锤拆、子体、作祟、燃烧与存读档回调，再进入各自的服务端初始化。[共同工厂](../../../raw/current/scripts/prefabs/mermhouse.lua#L240-L316)

### 漏雨的小屋

- `mermhouse` 的自然来源包括 `MermTown` 和沼泽地貌房间。默认常规放出间隔基数 10 秒、补充基数 4 游戏日，普通／应急上限各 3。地图世界设置可改普通上限和补充周期，关闭时初始化清普通池，关闭应急释放和两项定时器。旧档可恢复池内库存及旧调度状态，显式释放另按组件门禁判断。[注册](../../../raw/current/scripts/prefabs/mermhouse.lua#L440-L443)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L348125-L348127)、[鱼人镇](../../../raw/current/scripts/map/rooms/forest/merms.lua#L5-L21)、[沼泽](../../../raw/current/scripts/map/rooms/forest/terrain_marsh.lua#L16-L26)、[服务端配置](../../../raw/current/scripts/prefabs/mermhouse.lua#L329-L344)、[默认值](../../../raw/current/scripts/tuning.lua#L4761-L4766)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1260-L1295)、[旧档状态](../../../raw/current/scripts/components/childspawner.lua#L434-L452)

### 鱼人工艺屋

- `mermhouse_crafted` 的建造配方要求 `merm_builder`、`SCIENCE_ONE` 和沼泽地块。沃特带建造标签，配方消耗木板 4、芦苇 3、[[reference/prefabs/freshwater-fish|淡水鱼]] 2。普通上限固定为 1，共用应急子体名和探测半径配置，未配置应急名额，组件初始上限为 0。默认放出间隔基数 10 秒、补充基数 2 游戏日。非专用端为两个海带盘预览安装范围提示。[注册](../../../raw/current/scripts/prefabs/mermhouse.lua#L440-L443)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L348130-L348132)、[配方](../../../raw/current/scripts/recipes.lua#L107)、[地块测试](../../../raw/current/scripts/recipes.lua#L61-L64)、[沃特标签](../../../raw/current/scripts/prefabs/wurt.lua#L408)、[共用子体配置](../../../raw/current/scripts/prefabs/mermhouse.lua#L273-L279)、[应急默认值](../../../raw/current/scripts/components/childspawner.lua#L85-L94)、[摆放提示](../../../raw/current/scripts/prefabs/mermhouse.lua#L347-L361)、[独立配置](../../../raw/current/scripts/prefabs/mermhouse.lua#L410-L427)、[默认值](../../../raw/current/scripts/tuning.lua#L4761-L4766)
- 同文件的 `mermhouse_placer`、`mermhouse_crafted_placer` 是摆放预览。工艺屋的预览还能在鼠标未受阻时播放无效摆放台词，地块判定由配方测试完成。[预览工厂](../../../raw/current/scripts/prefabs/mermhouse.lua#L430-L443)、[摆放 helper](../../../raw/current/scripts/prefabutil.lua#L1-L64)、[配方测试](../../../raw/current/scripts/recipes.lua#L61-L64)

## 放出、回巢与补充

1. **常规放出。** 初始化及回屋条件满足时可尝试启动放出调度，启动检查生成组件、烧焦状态和冬季，木乃伊屋可过冬季门禁。`isday` 转真时停放出，转假时未烧焦的屋会检查季节，非冬季或属于木乃伊屋时先显式放屋内子体，再尝试开调度。常规到期还查放出状态、屋内库存与唤醒门禁，休眠时可排队。组件从可行走的落点生成住户，成功后才扣屋内名额并登记巢属。[设施调度](../../../raw/current/scripts/prefabs/mermhouse.lua#L122-L158)、[昼夜](../../../raw/current/scripts/prefabs/mermhouse.lua#L210-L218)、[监听与初始化](../../../raw/current/scripts/prefabs/mermhouse.lua#L283-L293)、[定时到期](../../../raw/current/scripts/worldsettingsutil.lua#L34-L48)、[唤醒队列](../../../raw/current/scripts/components/childspawner.lua#L579-L595)、[落点与生成](../../../raw/current/scripts/components/childspawner.lua#L532-L573)、[登记](../../../raw/current/scripts/components/childspawner.lua#L615-L645)
2. **住户怎样回屋。** 普通鱼人的 Brain 在白天且无领主时才考虑 `GOHOME`。有家和子体组件时还要求普通巢外数大于 1，留下一只在外。实际动作还要求无战斗目标、家有效且未燃烧或烧焦。`SGmerm` 执行动作后，`GOHOME` 交给屋的 `childspawner`，接回登记过的子体并移除实体、恢复对应池内名额。回屋回调早于移出巢外表，白天放出回调则早于新子体加入巢外表，两处判断读到的都是回调当时的普通巢外数。[Brain](../../../raw/current/scripts/brains/mermbrain.lua#L302-L328)、[动作接线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L43)、[动作状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1336)、[执行 helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L493-L511)、[动作分派](../../../raw/current/scripts/actions.lua#L2957-L2967)、[入屋顺序](../../../raw/current/scripts/components/childspawner.lua#L668-L715)、[出屋顺序](../../../raw/current/scripts/components/childspawner.lua#L554-L573)、[巢外登记](../../../raw/current/scripts/components/childspawner.lua#L615-L645)、[屋的回调](../../../raw/current/scripts/prefabs/mermhouse.lua#L134-L158)
3. **补名额与供奉。** 放出和补充使用两项独立的世界设置定时器。补充到期时每个未满池各补 1，池满时停计时。鱼人工艺屋只接收 7 距离内有效的 [[reference/prefabs/offering_pot|食堂海带盘]] 状态事件，按盘的 GUID 记占用格数，取已登记的盘中占用格数最高的一个，用 0 至 6 格把倍率从 1 线性映射到 0.5。新建工艺屋的记录为空。先装盘后建屋，要等该盘新增或取走海带、发出合格的非零格数更新，才会计入加速。普通盘 4 格满时倍率为 2/3，高级盘满 6 格为 1/2。它同时按比例缩放已启用计时器的剩余时间并改组件后续补充周期，放出间隔另计。[补充到期](../../../raw/current/scripts/worldsettingsutil.lua#L50-L59)、[按池补充](../../../raw/current/scripts/components/childspawner.lua#L185-L194)、[建成回调](../../../raw/current/scripts/prefabs/mermhouse.lua#L364-L367)、[接线](../../../raw/current/scripts/prefabs/mermhouse.lua#L410-L427)、[海带盘发出的数量](../../../raw/current/scripts/prefabs/offering_pot.lua#L130-L148)、[海带盘的格数更新入口](../../../raw/current/scripts/prefabs/offering_pot.lua#L358-L359)、[海带盘格数](../../../raw/current/scripts/containers.lua#L838-L904)、[屋的增益选择](../../../raw/current/scripts/prefabs/mermhouse.lua#L375-L405)、[范围与倍率](../../../raw/current/scripts/tuning.lua#L8309-L8310)、[换算](../../../raw/current/scripts/mathutil.lua#L18-L21)、[计时重标](../../../raw/current/scripts/components/worldsettingstimer.lua#L153-L167)
4. **木乃伊与存档。** 万圣夜期间，两种屋构造时各有 30% 概率标为木乃伊屋，初次调度调用在掷骰前。该屋放出的同一 `merm` 注册由回调换成木乃伊外观和 Brain，使用追击与绕家活动的行为树。木乃伊屋仍在进入白天时收到停放出事件。保存时以 `ismummyhouse` 非 `nil` 为写入木乃伊标记的条件。载入时若万圣夜关闭，旧值仅放入运行期的 `wasmummyhouse`。此时 `ismummyhouse` 仍为 `nil`，再次保存会略过这个标记。旧档缺标记时另有按巢外装备撤销木乃伊标记的处理，两种屋还分别迁移旧刷怪定时值。[掷骰和顺序](../../../raw/current/scripts/prefabs/mermhouse.lua#L283-L306)、[概率](../../../raw/current/scripts/tuning.lua#L9848)、[换形回调](../../../raw/current/scripts/prefabs/mermhouse.lua#L134-L158)、[鱼人换形](../../../raw/current/scripts/prefabs/merm.lua#L1343-L1372)、[木乃伊 Brain](../../../raw/current/scripts/brains/mummymermbrain.lua#L21-L47)、[昼夜分支](../../../raw/current/scripts/prefabs/mermhouse.lua#L210-L218)、[保存门槛](../../../raw/current/scripts/prefabs/mermhouse.lua#L161-L168)、[读取及旧档处理](../../../raw/current/scripts/prefabs/mermhouse.lua#L170-L198)、[野生迁移](../../../raw/current/scripts/prefabs/mermhouse.lua#L325-L327)、[工艺屋迁移](../../../raw/current/scripts/prefabs/mermhouse.lua#L369-L371)、[计时器迁移](../../../raw/current/scripts/worldsettingsutil.lua#L71-L85)

## 应战、作祟与锤拆

- 锤击向锤击者放，点燃时不指定目标。作祟需要普通 `CanSpawn` 成功，再按 50% 概率寻找 25 距离内的 `character`，过滤 `merm`、`playerghost`、`INLIMBO`，找到对象才复用锤击回调。普通住户已有目标、家在分享目标范围内且攻击者可被选中时，受击也可请求家中释放。显式释放先尝试普通池，再按 15 探测半径内非幽灵玩家数计算应急提交上限，实际放出仍看库存、唤醒和落点。[锤击](../../../raw/current/scripts/prefabs/mermhouse.lua#L112-L119)、[点燃与作祟](../../../raw/current/scripts/prefabs/mermhouse.lua#L200-L237)、[作祟常量](../../../raw/current/scripts/tuning.lua#L3061)、[住户受击](../../../raw/current/scripts/prefabs/merm.lua#L194-L229)、[应急配置](../../../raw/current/scripts/prefabs/mermhouse.lua#L273-L279)、[探测距离](../../../raw/current/scripts/tuning.lua#L4766)、[应急人数](../../../raw/current/scripts/components/childspawner.lua#L649-L665)、[门禁和释放](../../../raw/current/scripts/components/childspawner.lua#L717-L792)
- 两屋的锤击工作量为 2。结束锤击先熄火，再移除子体组件、掉落和生成木质 `collapse_big`。漏雨的小屋固定掉木板、石头、淡水鱼各 1。鱼人工艺屋按配方返料，正常拆得木板 2、芦苇 2、淡水鱼 1，烧焦后先按四分之一向上取整，得到各 1。两屋烧焦再拆都将淡水鱼换成熟小鱼块，并有 40% 概率多给木炭。烧尽时停用地图图标、将工作量降到 1，屋存在超过 5 秒时再尝试释放，然后移除子体组件。存档记录的燃烧中房屋按烧焦恢复。[工作量](../../../raw/current/scripts/prefabs/mermhouse.lua#L265-L279)、[锤击顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[拆除回调](../../../raw/current/scripts/prefabs/mermhouse.lua#L99-L119)、[野生掉落](../../../raw/current/scripts/prefabs/mermhouse.lua#L21-L26)、[固定表接线](../../../raw/current/scripts/prefabs/mermhouse.lua#L329-L330)、[配方](../../../raw/current/scripts/recipes.lua#L107)、[返料计算](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[返料系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[掉落与木炭](../../../raw/current/scripts/components/lootdropper.lua#L236-L254)、[烧焦覆盖](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)、[熟鱼表](../../../raw/current/scripts/tuning.lua#L4545)、[通用烧尽](../../../raw/current/scripts/standardcomponents.lua#L52-L75)、[烧焦存读](../../../raw/current/scripts/prefabs/mermhouse.lua#L161-L185)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `childspawner`、`worldsettingstimer`、`homeseeker` | 管普通和应急池，给放出的住户登记归属，分别保存补充与放出计时 | [[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]。[名额和子体存档](../../../raw/current/scripts/components/childspawner.lua#L332-L454)、[归属](../../../raw/current/scripts/components/childspawner.lua#L457-L480) |
| `merm` | 两种屋的普通和应急子体名都配置为 `merm` | [[reference/prefabs/merm#招募与住处|鱼人的招募与住处]]。[子体配置](../../../raw/current/scripts/prefabs/mermhouse.lua#L273-L279) |
| `workable`、`burnable`、`propagator`、`lootdropper` | 服务端锤拆、燃烧和传播处理，实际掉落走显式调用；倒塌效果为木质 | [[reference/components/workable]]、[[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/prefabs/collapse_big]]、[[reference/prefabs/fishmeat#获得与消费]]。[工作与掉落接线](../../../raw/current/scripts/prefabs/mermhouse.lua#L265-L271)、[燃烧接线](../../../raw/current/scripts/prefabs/mermhouse.lua#L295-L298)、[拆除效果](../../../raw/current/scripts/prefabs/mermhouse.lua#L99-L110) |
| 鱼人工艺屋皮肤 | 魔幻鱼人屋 `mermhouse_crafted_fantasy`、神秘鱼人屋 `mermhouse_crafted_mystical`、苔藓鱼人屋 `mermhouse_crafted_swamp` 均由皮肤工厂注册，换用工艺屋的皮肤动画 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8348-L8379)、[映射](../../../raw/current/scripts/prefabskins.lua#L1282-L1287)、[皮肤初始化](../../../raw/current/scripts/prefabskin.lua#L1696-L1697)、[动画替换](../../../raw/current/scripts/prefabskin.lua#L106-L112)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L404575-L404587) |

## 验证记录

- 核验两个建筑、同厂预览、简中名及跨厂皮肤归属，追踪生成、归巢、供奉、木乃伊、烧拆和存档入口。
- 未覆盖鱼人全行为、皮肤逐款表现及活动切换与旧档恢复的实机表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
