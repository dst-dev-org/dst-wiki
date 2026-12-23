---
title: "肉块雕像（resurrectionstatue）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "建造时付生命并自动调谐；已调谐的玩家幽灵可从复活按钮回到雕像处，实际复活即移除雕像。"
aliases: ["resurrectionstatue", "resurrectionstatue_placer", "肉块雕像", "肉像复活", "雕像调谐", "远程复活", "制作肉块雕像扣血", "resurrectionstatue_barber", "resurrectionstatue_monster", "慕块雕像", "野兽雕像"]
tags: [prefab, building, recipe, actions, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/resurrectionstatue.lua", "languages/chinese_s.po", "recipes.lua", "tuning.lua", "components/builder.lua", "components/attunable.lua", "components/attuner.lua", "components/playercontroller.lua", "components/lootdropper.lua", "components/oldager.lua", "components/health.lua", "prefabs/wanda.lua", "prefabs/player_common_extensions.lua", "prefabutil.lua", "componentactions.lua", "actions.lua", "constants.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "stategraphs/SGwilsonghost.lua", "stategraphs/SGwilsonghost_client.lua", "widgets/resurrectbutton.lua", "networkclientrpc.lua", "standardcomponents.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 肉块雕像（resurrectionstatue）

## 快速判断

- **建造要扣生命，放下后尝试绑定建造者。** 配方是木板 4、胡须 4、生命 40，科技 `MAGIC_TWO`，最小间距 2。配方扣款和完工调谐是两步，后一步不重复扣款。[配方](../../../raw/current/scripts/recipes.lua#L580)、[扣款](../../../raw/current/scripts/components/builder.lua#L567-L575)、[完工](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L97-L114)
- **活人可改绑，死后用复活按钮。** 玩家调谐新雕像或[[reference/prefabs/wendy_resurrectiongrave|多年生植物祭坛]]会替换原来的等价调谐。复活结算时雕像立即移除。烧尽也会移除可调谐组件，随之丢失调谐。[等价类别](../../../raw/current/scripts/constants.lua#L2961-L2962)、[绑定替换](../../../raw/current/scripts/components/attunable.lua#L20-L30)、[一次性结算与烧尽](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L37-L40)、[结算监听](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L168-L176)
- 核制作或掉落见[建造与拆除](#建造与拆除)，核调谐与按钮见[调谐与远程复活](#调谐与远程复活)。

## 注册与构造

| 注册名 | 工厂与职责 | 同版证据 |
|---|---|---|
| `resurrectionstatue` | 肉块雕像，地面建筑与远程复活来源。全端用 `wilsonstatue` bank/build、`resurrect.png` 小地图图标和 `structure`／`resurrector` 标签。 | [工厂](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L116-L145)、[注册](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L181)、[简中名键](../../../raw/current/scripts/languages/chinese_s.po#L351410-L351412) |
| `resurrectionstatue_placer` | 配方放置预览，使用相同的 bank/build 与 `idle`。预览走 `MakePlacer`，实际扣款及生成由建造组件处理。 | [注册](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L182)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[配方](../../../raw/current/scripts/recipes.lua#L580) |
| `resurrectionstatue_barber`／`resurrectionstatue_monster` | 跨厂皮肤「慕块雕像」「野兽雕像」，使用雕像换肤函数。玩家进入 `rebirth` 时读取来源的 skin build 覆盖雕像符号，退出该状态清理符号。 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10904-L10924)、[皮肤简中键](../../../raw/current/scripts/languages/chinese_s.po#L410420-L410427)、[换肤](../../../raw/current/scripts/prefabskin.lua#L3897-L3902)、[玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3530-L3541)、[退出清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3570-L3583) |

## 建造与拆除

- **普通建造**：建造检查向上取整的当前生命。普通角色必须严格大于 40，带 `health_as_oldage` 标签的旺达则与 `ceil(40 × 60/150) = 16` 比较。先过门槛，建造结算仍请求 `DoDelta(-40)`。旺达通过生命重定向交给 `oldager`，按年龄系数计入待结算伤害，再随更新逐步完成扣减。预制时扣材料并缓存配方，落地判到已预制便跳过重复扣费。放置后触发 `onbuilt`，设施临时解除调谐费用与连接表演回调，尝试给建造者绑定，再恢复回调。[建造扣费](../../../raw/current/scripts/components/builder.lua#L567-L575)、[材料门槛](../../../raw/current/scripts/components/builder.lua#L593-L600)、[年龄系数](../../../raw/current/scripts/tuning.lua#L2750)、[旺达重定向](../../../raw/current/scripts/prefabs/wanda.lua#L410-L415)、[年龄结算](../../../raw/current/scripts/components/oldager.lua#L33-L72)、[预制扣费](../../../raw/current/scripts/components/builder.lua#L1131-L1182)、[落地结算](../../../raw/current/scripts/components/builder.lua#L690-L693)、[放置事件](../../../raw/current/scripts/components/builder.lua#L799-L825)、[自动调谐](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L97-L114)
- **锤与火**：工作量 4，锤击未焦雕像有命中表演。最后一下先熄现有火，完好框架走配方返料与大塌陷；已焦框架剩一次工作，锤出 1 个木炭和小塌陷特效。点燃配置 10 秒，烧尽先移除 `attunable` 再进入通用焦架。正在燃烧或已经烧焦时存档，读档直接应用烧尽回调。[锤、烧、存读](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L16-L59)、[工作与燃烧配置](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L147-L166)、[焦架工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[默认配方返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)

## 调谐与远程复活

1. 交互候选检查动作人有 `attuner` 且此前未绑到眼前目标。活人两端用 `dolongaction`，实际动作调用主模拟 `attunable:LinkToPlayer`。该组件要求非空 `userid`、`attuner` 与此对象未绑。手动绑定要求向上取整的当前生命严大于 40，年龄生命标签则以 `ceil(40 × 60/150) = 16` 比较门槛。失败返回 `NOHEALTH`，成功发 `consumehealthcost` 并以 `statue_attune` 原因请求 `DoDelta(-40)`。旺达另由生命重定向送 `oldager` 处理，16 是门槛，和调用参数 40 分开。[候选](../../../raw/current/scripts/componentactions.lua#L168-L173)、[状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1457)、[客户端状态图](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L726)、[主模拟动作](../../../raw/current/scripts/actions.lua#L4102-L4107)、[组件门槛](../../../raw/current/scripts/components/attunable.lua#L86-L103)、[扣生命](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L61-L73)、[费用](../../../raw/current/scripts/tuning.lua#L2183)、[年龄系数](../../../raw/current/scripts/tuning.lua#L2750)、[生命重定向](../../../raw/current/scripts/components/health.lua#L614-L626)、[旺达接线](../../../raw/current/scripts/prefabs/wanda.lua#L410-L415)、[年龄结算](../../../raw/current/scripts/components/oldager.lua#L33-L52)
2. 成功绑定生成 `attunable_classified` 代理并发 `attuned`。旧同类或等价类对象收到事件时解除同一玩家的旧绑定。雕像组件按玩家表保存连接，可被多个不同玩家各自调谐，但成功复活消耗的是整座雕像。对象被移除、组件被移除时拆掉在线代理；存档按用户 ID 恢复，未上线者等世界加入事件，以 loading 模式跳过重新扣费。[新旧绑定](../../../raw/current/scripts/components/attunable.lua#L20-L60)、[代理与清理](../../../raw/current/scripts/components/attunable.lua#L93-L135)、[存读](../../../raw/current/scripts/components/attunable.lua#L137-L164)、[槽位等价](../../../raw/current/scripts/constants.lua#L2961-L2962)
3. 玩家幽灵要处于空闲或移动且控制器允许，复活按钮通过控制器并由主模拟重取动作。幽灵状态 `remoteresurrect` 先做 2 秒淡出，再执行缓冲动作，服务端此时以 `attuner` 按类别取本世界的目标实体，先试 `remoteresurrector` 后试 `gravestoneresurrector`，无目标回落 `haunt`。客户端状态做预演。[按钮](../../../raw/current/scripts/widgets/resurrectbutton.lua#L56-L58)、[控制器](../../../raw/current/scripts/components/playercontroller.lua#L2441-L2486)、[RPC](../../../raw/current/scripts/networkclientrpc.lua#L205-L210)、[幽灵 SG](../../../raw/current/scripts/stategraphs/SGwilsonghost.lua#L159-L204)、[客户端预演](../../../raw/current/scripts/stategraphs/SGwilsonghost_client.lua#L121-L148)、[服务端按代理查实体](../../../raw/current/scripts/components/attuner.lua#L38-L46)、[动作](../../../raw/current/scripts/actions.lua#L4118-L4130)
4. 成功动作发 `respawnfromghost`，主模拟把幽灵移动到来源位置，约 24 帧后进入实际结算，期间检查来源仍有效且不在 limbo，来源移除则恢复幽灵控制与显示。换回玩家 SG 后先对来源发 `activateresurrection`，雕像立即移除，玩家随后进 `rebirth`，动画结束归 idle，退出解锁输入、无敌与 HUD。[复活入口](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L569-L592)、[移动及失效](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L482-L536)、[结算顺序](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L327-L376)、[移除监听](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L168-L176)、[复活动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3523-L3584)

## 关联机制导航

| 关系 | 实际接入与边界 | 已有入口或源码 |
|---|---|---|
| `attunable`、玩家 `attuner` | 雕像主模拟设置 `remoteresurrector` 并注册扣费、绑定和解绑回调。玩家代理支持远距离查询，结算时按代理取实体。 | [[reference/components/attunable#典型接入]]、[[reference/components/attuner]]（组件页旧版，本文按同版源码核实），[构造](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L168-L172)、[代理查询](../../../raw/current/scripts/components/attuner.lua#L26-L46) |
| `inspectable`、`workable`、`lootdropper`、`burnable`、`propagator` | 主模拟检查、锤击、掉落、烧尽和扩火。雪覆盖分别走 pristine 与服务端 helper。 | [接线](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L137-L176)、[[reference/components/lootdropper]] |
| 关联 Prefab | [[reference/prefabs/wendy_resurrectiongrave|多年生植物祭坛]]共用按钮调谐槽，分开结算退场；雕像动态蓝图 `resurrectionstatue_blueprint` 沿[[reference/prefabs/blueprints|蓝图]]的独立入口。倒塌在锤毁分支，复活直接 Remove。 | [等价映射](../../../raw/current/scripts/constants.lua#L2961-L2962)、[锤拆与复活](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L16-L35)、[移除监听](../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L176) |

## 验证记录

- 按 Steam build 26474873 静态核对候选与预览、皮肤、配方费用、存读绑定、鬼魂动作到结算、SG 以及拆毁烧毁。未运行游戏，未测多人同时复活、跨分片绑定恢复及皮肤资源实播。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-rituals-index|复活、传送与月相]]。
