---
title: "sanity"
created: "2026-10-12"
updated: "2026-12-20"
type: component
summary: "修改精神值与上限、持续精神贡献和启蒙状态，区分主模拟真值与 sanity_replica 同步给客户端的状态和数值。"
aliases: ["精神值", "精神上限", "回精神", "精神每分钟提升三点", "持续精神恢复", "启蒙", "sanity", "sanity_replica", "精神值同步", "sanitydirty", "GetPercentNetworked"]
tags: [component, lifecycle, mechanism, server-client, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["components/sanity.lua", "components/equippable.lua", "components/health.lua", "prefabs/player_common.lua", "prefabs/wintersfeastbuff.lua", "util/sourcemodifierlist.lua", "modutil.lua", "entityscript.lua", "tuning.lua", "components/sanity_replica.lua", "entityreplica.lua", "prefabs/player_classified.lua", "constants.lua", "widgets/statusdisplays.lua", "widgets/sanitybadge.lua", "mods.lua", "mainfunctions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# sanity

## 快速判断

- 职责与适用：人物精神当前值、上限／惩罚、清醒／疯狂／启蒙及持续变化；装备提供 dapperness，sanity 汇总为人物速率。[sanity.lua:377](../../../raw/current/scripts/components/sanity.lua#L377)、[:510](../../../raw/current/scripts/components/sanity.lua#L510)
- 优先使用：即时变化 DoDelta，上限 SetMax；独立持续贡献用 externalmodifiers；只有装备生效时优先 [[reference/components/equippable#修改已有手杖装备加速与精神基础贡献]]。[sanity.lua:312](../../../raw/current/scripts/components/sanity.lua#L312)、[:590](../../../raw/current/scripts/components/sanity.lua#L590)
- 重要副作用：DoDelta 封顶并更新 sanitydelta／清醒状态事件；SetMax 先把当前值设为新上限，GetPercent 可被强制疯狂／启蒙覆盖，不总等于 current/max。[sanity.lua:288](../../../raw/current/scripts/components/sanity.lua#L288)、[:377](../../../raw/current/scripts/components/sanity.lua#L377)
- 修改边界：服务端配置；速率按点／秒，最终受环境、装备、rate_modifier 与暂停条件影响。增加三点／分钟的贡献不保证净增三点。[sanity.lua:437](../../../raw/current/scripts/components/sanity.lua#L437)、[:590](../../../raw/current/scripts/components/sanity.lua#L590)。客户端显示见[精神值同步与客户端事件](#精神值同步与客户端事件)。

## 关键接口

| 接口／字段 | 签名或约定 | 条件、作用与证据 |
|---|---|---|
| `SetMax(amount)`／`SetCurrent(amount)` | 正数上限／绝对值 | 两者先赋值，SetMax 同时将 current 设为 amount。随后 DoDelta(0) 才按惩罚封顶，redirect／ignore 可跳过后处理。[sanity.lua:312](../../../raw/current/scripts/components/sanity.lua#L312-L320) |
| `DoDelta(delta, overtime?)`／`SetPercent(per, overtime?)` | 相对量／基础 max 比例 | redirect 接管或 ignore 时返回；DoDelta 限制到惩罚后上限并更新状态，无实际增量返回约定。[sanity.lua:302](../../../raw/current/scripts/components/sanity.lua#L302)、[:377](../../../raw/current/scripts/components/sanity.lua#L377) |
| `GetRealPercent()`／`GetPercent()`／`GetPercentWithPenalty()` | 真值比例／有效状态比例／惩罚后比例 | 真实值用 current/max；后两项考虑 inducedinsanity／inducedlunacy，分母不同。[sanity.lua:284](../../../raw/current/scripts/components/sanity.lua#L284-L299) |
| `externalmodifiers` | 加法 SourceModifierList，基础 0 | SetModifier(source, rate, key?)／RemoveModifier(source, key?)；rate 点／秒，不是倍率；实体 source 删除自动撤销。[sanity.lua:87](../../../raw/current/scripts/components/sanity.lua#L87)、[sourcemodifierlist.lua:64](../../../raw/current/scripts/util/sourcemodifierlist.lua#L64-L97) |
| `custom_rate_fn` | `(inst, dt) -> number` | 返回尚未乘 dt 的附加速率，单函数字段；独立效果优先列表，避免替换人物原函数。[sanity.lua:592](../../../raw/current/scripts/components/sanity.lua#L592-L598) |
| `AddSanityPenalty(key, mod)`／`RemoveSanityPenalty(key)` | 惩罚比例贡献 | 同 key 替换，重算后刷新；按当前 max 重算时惩罚至多为 `1-5/max`，常规 max ≥ 5、总惩罚非负时至少保留 5 点。[sanity.lua:189](../../../raw/current/scripts/components/sanity.lua#L189-L210) |
| `EnableLunacy(enable, source)` | 启用标志＋来源 key | 汇总来源，模式变化时发 sanitymodechanged；主组件的 SetSanityMode 已是空的弃用接口。[sanity.lua:159](../../../raw/current/scripts/components/sanity.lua#L159)、[:184](../../../raw/current/scripts/components/sanity.lua#L184) |
| `SetInducedInsanity(src, val)`／`SetInducedLunacy(src, val)` | 来源＋开关 | 强制状态并刷新；不等同于耗尽／加满真实精神值。[sanity.lua:331](../../../raw/current/scripts/components/sanity.lua#L331-L373) |

### 精神值同步与客户端事件

**改数值用主模拟的 `components.sanity`，读显示用 `replica.sanity`。** 玩家工厂在[分端](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2615)后先[生成并挂接 player_classified](../../../raw/current/scripts/prefabs/player_common.lua#L2646-L2647)，再[添加 sanity](../../../raw/current/scripts/prefabs/player_common.lua#L2772-L2774)。`AddComponent` [先复制再构造](../../../raw/current/scripts/entityscript.lua#L648-L656)。`sanity` 在[复制表](../../../raw/current/scripts/entityreplica.lua#L22)中，主模拟和按标签复制的客户端均通过 [ReplicateComponent](../../../raw/current/scripts/entityreplica.lua#L34-L59) 加载 `components/sanity_replica.lua`。主模拟指定[同步目标](../../../raw/current/scripts/prefabs/player_common.lua#L1014-L1016)，不能假定每个可见玩家的数值都已送到本机。

| 数据位置 | 写入与读取 |
|---|---|
| 玩家实体上的两个 `net_bool` | `_issane` 存结合模式和强制来源后的清醒状态，`_isinsanitymode` 为真表示疯狂模式。只有前者为假，后者才区分当前疯狂或启蒙。Replica 的 `SetSanityMode` 实际写布尔量，与主组件的弃用空函数不同。[属性回调](../../../raw/current/scripts/components/sanity.lua#L13-L18) · [定义](../../../raw/current/scripts/components/sanity_replica.lua#L4-L12) · [读写](../../../raw/current/scripts/components/sanity_replica.lua#L193-L210) |
| `player_classified` 的 `currentsanity`、`maxsanity` | 两个 `net_ushortint`。主模拟经 `SetValue` 校验 0–65535 后向上取整。传入的当前值优先取强制疯狂的 0，其次取强制启蒙的惩罚后上限，否则取真实 current。[强制覆盖](../../../raw/current/scripts/components/sanity.lua#L4-L10) · [来源更新](../../../raw/current/scripts/components/sanity.lua#L48-L65) · [转写](../../../raw/current/scripts/components/sanity_replica.lua#L95-L103) · [取整](../../../raw/current/scripts/prefabs/player_classified.lua#L11-L13) |
| `sanitypenalty`、`sanityratescale`、`issanityghostdrain` | 惩罚比例检查在 `[0, 1]` 内，按 `floor(p*200+0.5)` 写 `net_byte`，客端除以 200。速率档位用 `net_tinybyte`，幽灵消耗倍率只同步是否大于 0。后两项未指定 `sanitydirty`，徽章更新时读取。[字段与脉冲](../../../raw/current/scripts/prefabs/player_classified.lua#L1382-L1391) · [惩罚](../../../raw/current/scripts/components/sanity_replica.lua#L107-L110) · [档位](../../../raw/current/scripts/components/sanity_replica.lua#L177-L189) · [幽灵](../../../raw/current/scripts/components/sanity_replica.lua#L230-L237) · [徽章](../../../raw/current/scripts/widgets/sanitybadge.lua#L158-L193) |

**同一个读取接口可能得到不同结果。** 有主组件时 `GetCurrent()` 返回真实 current，`GetPercent()` 用主组件的有效比例。无主组件时改读网络值，`GetPercentNetworked()` 在两端有 classified 时都直接用同步的当前值除以同步上限，缺少 classified 时返回 1。例如未强制、上限 100、当前 10.2 时，主组件比例为 10.2%，同步比例为 11%。`GetPercentWithPenalty()` 在客端改用 `maxsanity*(200-sanitypenalty)/200` 作分母。[读取分支](../../../raw/current/scripts/components/sanity_replica.lua#L114-L173) · [客端分母](../../../raw/current/scripts/components/sanity_replica.lua#L83-L90)

既没有主组件也没有 classified 时，当前值和两种上限回退到 100，比例回退到 1，惩罚为 0，速率档为中性，幽灵消耗为假。这些默认值不能证明精神已满。清醒和模式判断仍读实体上的布尔量。

1. **挂接。** 主模拟构造时直接保存 classified。客户端的 `AttachClassified` 注册监听后依次调用 `OnModeDirty` 和 `OnIsSaneDirty`，两者都要先取到 `inst.replica.sanity` 才比较缓存。若首次构造时已有 classified，构造器内即挂接，但 `cmp(self)` 返回后 `rawset` 才登记实例，此时两次调用均取不到新实例。若由 [classified 复制回调](../../../raw/current/scripts/prefabs/player_classified.lua#L247-L254)给[已登记的实例补挂](../../../raw/current/scripts/entityreplica.lua#L88-L94)，还要玩家带 `_sanity` 标签，两次调用才能实际比对。classified 移除时清引用并撤销玩家的 `issanedirty`、`isinsanitymodedirty` 监听。[构造](../../../raw/current/scripts/components/sanity_replica.lua#L9-L12) · [登记](../../../raw/current/scripts/entityreplica.lua#L59) · [读取](../../../raw/current/scripts/entityscript.lua#L208-L211) · [标签门禁](../../../raw/current/scripts/entityreplica.lua#L30-L31) · [挂接与解绑](../../../raw/current/scripts/components/sanity_replica.lua#L63-L77)
2. **状态变化。** 客户端发现清醒状态与缓存不同时向玩家发送 `gosane`、`goinsane` 或 `goenlightened`。模式与缓存不同时，`sanitymodechanged` 的 `data.mode` 在客户端为“是否疯狂模式”的布尔值，主组件发送的却是模式常量（疯狂 0、启蒙 1）。跨端判断可直接读 `IsInsanityMode()`。模式变更还会在缓存为非清醒时重发对应状态事件，有 classified 时向其推 `sanitydirty`。[客端事件](../../../raw/current/scripts/components/sanity_replica.lua#L32-L57) · [服务端事件](../../../raw/current/scripts/components/sanity.lua#L175-L180) · [常量](../../../raw/current/scripts/constants.lua#L1238-L1239) · [模式读取](../../../raw/current/scripts/components/sanity_replica.lua#L218-L227)
3. **数值变化。** classified [延时注册](../../../raw/current/scripts/prefabs/player_classified.lua#L1657-L1674) [两端监听](../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1294)。主模拟[监听玩家事件](../../../raw/current/scripts/prefabs/player_classified.lua#L1174-L1178)，非持续变化且比例升降时[写对应脉冲](../../../raw/current/scripts/prefabs/player_classified.lua#L75-L87)。客户端[监听 sanitydirty](../../../raw/current/scripts/prefabs/player_classified.lua#L1199-L1206)，有父实体时用新旧网络比例与脉冲方向重建 `overtime`，清本地脉冲后向玩家发 `sanitydelta`。HUD 据此更新比例、惩罚和警告。[重建事件](../../../raw/current/scripts/prefabs/player_classified.lua#L362-L384) · [HUD 监听](../../../raw/current/scripts/widgets/statusdisplays.lua#L36-L39) · [显示](../../../raw/current/scripts/widgets/statusdisplays.lua#L861-L875)

## 典型接入

### 给人物增加每分钟三点精神贡献

目标模组 `modmain.lua`，普通生存模式；已有人物组件，无新增资源。使用独立 key，不自建每秒 DoDelta 任务，不覆盖人物 custom_rate_fn。原版盛宴 buff 用同一加法列表增删贡献。[modutil.lua:586](../../../raw/current/scripts/modutil.lua#L586)、[wintersfeastbuff.lua:57](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L57)、[:64](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L64)。[模组环境](../../../raw/current/scripts/mods.lua#L289) · [回调分发](../../../raw/current/scripts/mainfunctions.lua#L409-L410)

```lua
AddPlayerPostInit(function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    if inst.components.sanity ~= nil then
        inst.components.sanity.externalmodifiers:SetModifier(
            inst, 3 / 60, "dstwiki_sanity_passive")
    end
end)
```

按 60 秒模拟时间换算成 0.05／秒；这是该实例常驻贡献，最终速率还乘 rate_modifier。临时 buff 结束时用同列表 `RemoveModifier(inst, "dstwiki_sanity_passive")`；独立 buff／物品可改用其实体作 source，状态失效时成对撤销，不能只等待来源删除。此页不实现物品栏持有检测，按 [[reference/components/inventoryitem]] 的 owner／移出边界组装。[sanity.lua:590](../../../raw/current/scripts/components/sanity.lua#L590)、[sourcemodifierlist.lua:103](../../../raw/current/scripts/util/sourcemodifierlist.lua#L103-L121)

### 装备、随身物品与附近光环如何选择

- 装备贡献：Recalc 从 inventory.equipslots 汇总装备贡献，`SANITY_DAPPERNESS = 1`。普通物品栏里有 equippable.dapperness 不生效。卸下即不再汇总，无需自己撤销速率任务。[sanity.lua:510](../../../raw/current/scripts/components/sanity.lua#L510-L523)、[取值](../../../raw/current/scripts/components/equippable.lua#L196-L211)、[系数](../../../raw/current/scripts/tuning.lua#L2193)
- 仅持有者受益：用 inventoryitem 的实际持有范围决定给哪个人物挂 externalmodifiers，转移／掉落时移除旧人物项；机制链接 [[reference/components/inventoryitem#生命周期]]，来源删除只是兜底清理。
- 附近实体光环：Recalc 按 sanityaura 标签找周围实体并排除 INLIMBO；不要把入栏物品当稳定世界光环。发送值／范围／去重见 [[reference/components/sanityaura#关键接口]]。[sanity.lua:488](../../../raw/current/scripts/components/sanity.lua#L488)、[:546](../../../raw/current/scripts/components/sanity.lua#L546)

## 生命周期

- 构造启动组件更新；OnUpdate 在无敌、出生保护、睡眠、传送和`ignore` 且无 `redirect`下暂停速率计算。直接 DoDelta 的限制仅 redirect／ignore，不能把持续更新的限制推广到所有入口。[sanity.lua:122](../../../raw/current/scripts/components/sanity.lua#L122)、[:377](../../../raw/current/scripts/components/sanity.lua#L377)、[:437](../../../raw/current/scripts/components/sanity.lua#L437-L452)、[无敌检查](../../../raw/current/scripts/components/health.lua#L486-L489)
- OnSave 保存 current／sane／mode，不保存持续修饰列表、上限或强制状态来源；OnLoad 恢复，存档有 current 时调用 DoDelta(0)。组件没有自己的 OnRemoveFromEntity；宿主 RemoveComponent 会停止更新。[sanity.lua:258](../../../raw/current/scripts/components/sanity.lua#L258-L276)、[entityscript.lua:670](../../../raw/current/scripts/entityscript.lua#L670-L682)、[:1936](../../../raw/current/scripts/entityscript.lua#L1936)

## 常见陷阱与限制

- **把外部贡献写成倍率 1.2**：externalmodifiers 是加法速率，将变成额外 1.2／秒，再参与总速率计算。[sanity.lua:87](../../../raw/current/scripts/components/sanity.lua#L87)
- **custom_rate_fn 返回 rate * dt**：Recalc 最后还乘 dt，会重复乘时间；返回原速率或改用独立列表。[sanity.lua:592](../../../raw/current/scripts/components/sanity.lua#L592)、[:609](../../../raw/current/scripts/components/sanity.lua#L609)
- **直接 current 赋值代表清醒状态更新**：属性只同步当前网络值；状态阈值和事件在 DoDelta，优先用公开入口。[sanity.lua:30](../../../raw/current/scripts/components/sanity.lua#L30)、[:377](../../../raw/current/scripts/components/sanity.lua#L377)
- **低精神必定疯狂／高精神必定清醒**：lunacy 模式阈值方向不同，还有强制来源；按 IsInsane／IsEnlightened 判定。[sanity.lua:138](../../../raw/current/scripts/components/sanity.lua#L138)、[:391](../../../raw/current/scripts/components/sanity.lua#L391)

## 验证记录

- 源码审阅：2026-12-12，Steam buildid 26797476。核对精神值、状态与速率、持续贡献示例、装备和光环接收、存读档、玩家和 Replica 接线、网络字段及客户端事件与显示。
- 未覆盖全部光环免疫、角色特例、不同网络字段同时变化时的到达顺序和其他模组协作。
- 游戏运行：未运行，分钟贡献、模式切换和重连后的显示待实测。

相关：[[reference/components/hunger]]、[[reference/components/eater]]、[[reference/components/equippable]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/components/topics/character|人物状态与外观组件索引]]。
