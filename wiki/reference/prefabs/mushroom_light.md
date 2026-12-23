---
title: "蘑菇灯与菌伞灯（mushroom_light、mushroom_light2）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "四个单件槽用灯芯直接供光，蘑菇灯收发光物和光容器，菌伞灯追加孢子并可按灯芯染色。照明半径按合格槽数，启迪碎片让半径固定到 5.5，并把直属槽内容物的保鲜基础倍率设为 0。"
aliases: ["mushroom_light", "mushroom_light2", "mushroom_light_placer", "mushroom_light2_placer", "蘑菇灯", "菌伞灯", "蘑菇灯灯芯", "菌伞灯调色", "菌伞灯孢子", "蘑菇灯保鲜", "mushroom_light_an", "mushroom_light_cawnival", "mushroom_light_festive", "mushroom_light_hallowed", "mushroom_light_tiffany", "mushroom_light2_an", "mushroom_light2_cawnival", "mushroom_light2_hallowed", "mushroom_light2_lily", "mushroom_light2_victorian"]
tags: [prefab, building, energy]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mushroom_light.lua", "prefablist.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabs/toadstool.lua", "prefabs/mushtree_spores.lua", "prefabs/mushtree_moonspore.lua", "prefabs/alterguardianhatshard.lua", "prefabs/lightbulb.lua", "prefabs/lightflier.lua", "prefabs/winter_ornaments.lua", "containers.lua", "components/container.lua", "components/inventoryitem.lua", "components/preserver.lua", "components/perishable.lua", "components/lootdropper.lua", "standardcomponents.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蘑菇灯与菌伞灯（mushroom_light、mushroom_light2）

## 快速判断

- 职责与适用：蘑菇灯和菌伞灯是四个单件槽的放灯芯建筑。普通蘑菇灯只收 `lightbattery` 或 `lightcontainer`，菌伞灯还收满足容器通用准入的 `spore`，并按槽内颜色来源染色。[四槽与过滤](../../../raw/current/scripts/containers.lua#L650-L682)、[组件准入](../../../raw/current/scripts/components/container.lua#L269-L295)
- 优先使用：参考 `UpdateLightState` 做随容器变化的光源。四档半径取决于合格槽数，强度和衰减参数保持固定。启迪碎片作为灯芯时直接用最大半径，并让保鲜基础倍率归零。[档位](../../../raw/current/scripts/prefabs/mushroom_light.lua#L13-L26)、[更新](../../../raw/current/scripts/prefabs/mushroom_light.lua#L113-L158)、[碎片标签](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L104-L106)
- 重要副作用：灯芯作为物品留在槽里，由各自的腐坏或饥饿逻辑处理。旧灯芯耗尽移除时，清槽事件重新评估光照；装填、锤击卸货、烧焦和读档各有独立入口。[监听](../../../raw/current/scripts/prefabs/mushroom_light.lua#L303-L315)、[组件进出槽](../../../raw/current/scripts/components/container.lua#L534-L547)、[移除事件](../../../raw/current/scripts/components/container.lua#L1040-L1048)
- 修改边界：本页覆盖两座同厂灯及灯芯接线。填入噩梦燃料且带理智光环的设施见 [[reference/prefabs/nightlight|暗夜灯]]，活动代币开灯见 [[reference/prefabs/carnivaldecor-lamp|盛夏夜灯]]，树木生成孢子见 [[reference/prefabs/mushtree-spores|蘑菇树孢子]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mushroom_light` 蘑菇灯 | `MakeMushroomLight` 的 `onlywhite=true`，物理半径 0.25。两端建 Transform、AnimState、SoundEmitter、Light 和 Network，初始灯关闭，设 `structure` 与 `lamp`、雪覆盖入口后设 Pristine | 白光固定，四槽接受 `lightbattery` 或 `lightcontainer`。[构造及返回](../../../raw/current/scripts/prefabs/mushroom_light.lua#L242-L281)、[工厂调用](../../../raw/current/scripts/prefabs/mushroom_light.lua#L320-L326)、[简中 `MUSHROOM_LIGHT`](../../../raw/current/scripts/languages/chinese_s.po#L348815-L348817) |
| `mushroom_light2` 菌伞灯 | 同厂，`onlywhite=false`，物理半径 0.4。两者都由主模拟挂可燃、热传播、作祟、雪覆盖、锤拆、检查、掉落、容器和保鲜 | 四槽额外接受 `spore`，可改光色和动画乘色。[工厂调用](../../../raw/current/scripts/prefabs/mushroom_light.lua#L320-L326)、[主模拟接线](../../../raw/current/scripts/prefabs/mushroom_light.lua#L283-L315)、[简中 `MUSHROOM_LIGHT2`](../../../raw/current/scripts/languages/chinese_s.po#L348820-L348822) |
| `mushroom_light_placer`、`mushroom_light2_placer` | 两个 `MakePlacer` 各取主体同名 bank/build 的 `idle` | 两型放置预览。[返回](../../../raw/current/scripts/prefabs/mushroom_light.lua#L323-L326) |

加载清单登记 `mushroom_light` 主文件，其返回包含两主体。两配方都是 `TECH.LOST`，投入蘑菇皮 1、便便桶 1，菌伞灯另需木板 1。普通毒菌蟾蜍的特殊掉落在两张灯图纸中选 1 张（菌伞灯分支比较 `< .33`），悲惨形态的固定表含菌伞灯图纸，详细掉落沿 [[reference/prefabs/cave-drops|洞穴首领掉落]]。[加载](../../../raw/current/scripts/prefablist.lua#L838)、[配方](../../../raw/current/scripts/recipes.lua#L436-L437)、[普通特殊表](../../../raw/current/scripts/prefabs/toadstool.lua#L68-L77)、[悲惨固定表](../../../raw/current/scripts/prefabs/toadstool.lua#L134-L140)

皮肤另厂注册，按下列主体表调用原版换皮入口。两类 `init_fn` 共用 `basic_init_fn`，保留主体容器和光照配置。[皮肤表](../../../raw/current/scripts/prefabskins.lua#L1362-L1377)、[换皮入口](../../../raw/current/scripts/prefabskin.lua#L1508-L1512)、[实际替换](../../../raw/current/scripts/prefabskin.lua#L106-L121)

| 主体 | 同版皮肤入口 |
|---|---|
| 蘑菇灯 | `mushroom_light_an` 马赛克蘑菇灯、`mushroom_light_cawnival` 鸦年华蛋灯、`mushroom_light_festive` 节庆真菌灯、`mushroom_light_hallowed` 南瓜灯笼、`mushroom_light_tiffany` 现代艺术蘑菇灯。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8922-L8973)、[简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L404835-L404857) |
| 菌伞灯 | `mushroom_light2_an` 折衷蘑菇灯、`mushroom_light2_cawnival` 鸦年华灯、`mushroom_light2_hallowed` 南瓜灯柱、`mushroom_light2_lily` 百合帽灯、`mushroom_light2_victorian` 蘑菇灯柱。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8869-L8920)、[简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L404810-L404832) |

## 灯芯、染色与衰败

- **准入与启动。** 四个槽都不收堆叠；容器先核 `inventoryitem`、允许入箱及其余通用条件，再走各灯的标签过滤。普通蘑菇灯可装 [[reference/prefabs/lightbulb|荧光果]] 等 `lightbattery` 或启迪碎片这类 `lightcontainer`。菌伞灯还可直接装三色孢子。月亮孢子虽然带 `spore`，原版工厂主模拟没有 `inventoryitem`，用网会触发爆开，所以这个标签本身不足以让月亮孢子进槽。[准入](../../../raw/current/scripts/components/container.lua#L269-L295)、[四槽](../../../raw/current/scripts/containers.lua#L650-L682)、[荧光果标签](../../../raw/current/scripts/prefabs/lightbulb.lua#L31-L39)、[彩孢子库存](../../../raw/current/scripts/prefabs/mushtree_spores.lua#L132-L166)、[月孢子被网](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L33-L36)、[月孢子组件](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L123-L179)
- **照明。** `itemget`／`itemlose` 后按槽扫灯芯，每个匹配槽计 1，1／2／3／4 个得到半径 2.5／3.25／4.25／5.5；衰减 0.85、强度 0.75。任何匹配灯芯使光源开启，合格灯芯为零时关灯并恢复默认乘色。点亮且有 `fulllighter` 槽时直接用半径 5.5。启迪碎片同时带 `lightcontainer` 与 `fulllighter`，空碎片也够获得该档。[档位](../../../raw/current/scripts/prefabs/mushroom_light.lua#L13-L23)、[槽位扫描](../../../raw/current/scripts/components/container.lua#L763-L781)、[开关和档位](../../../raw/current/scripts/prefabs/mushroom_light.lua#L113-L190)、[碎片标签](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L104-L106)
- **菌伞灯染色。** 三色孢子与冬季盛宴灯珠分别提供 RGB，灯珠 1／5 为红、2／6 为绿、3／7 为蓝。颜色谓词也向槽位物品的子容器递归查询，所以碎片里装有三色孢子时可供色；计算的是每种颜色匹配的外层槽数，子容器里有多个同色物品仍只计其所在槽 1 次。白灯保持工厂色。标签或内层物品单独变化后，要等灯收到自己的槽变动事件才按此链重算。[颜色映射与递归](../../../raw/current/scripts/prefabs/mushroom_light.lua#L59-L111)、[三色公式](../../../raw/current/scripts/prefabs/mushroom_light.lua#L150-L158)、[刷新监听](../../../raw/current/scripts/prefabs/mushroom_light.lua#L309-L312)、[白灯色](../../../raw/current/scripts/prefabs/mushroom_light.lua#L262-L268)、[灯珠标签](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L176-L184)、[灯珠注册](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L324-L326)、[[reference/prefabs/winter-ornaments|冬季彩灯]]
- **保鲜。** 灯无独立耗油计时。`preserver` 的基础倍率通常 0.25，有合格灯芯且有 `fulllighter` 时设 0，作用于直属槽里的 `perishable` 消费者。0.25 仍乘温度、潮湿和物品自身系数等，不能直接换算成固定灯芯寿命。这里的 0 暂停普通灯芯的自然腐坏，不补回已经失去的鲜度；套在启迪碎片内的孢子读取直属的碎片保鲜组件。[灯倍率](../../../raw/current/scripts/prefabs/mushroom_light.lua#L128-L148)、[回落默认值](../../../raw/current/scripts/prefabs/mushroom_light.lua#L178-L182)、[倍率常量](../../../raw/current/scripts/tuning.lua#L2092)、[保鲜接口](../../../raw/current/scripts/components/preserver.lua#L1-L14)、[实际腐坏](../../../raw/current/scripts/components/perishable.lua#L60-L155)、[碎片保鲜](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L120-L128)
- **到期与重新判灯。** 进槽时物品成为该灯的库存子实体并移出场景。普通彩孢子到期若仍在 limbo 会直接移除，脱离库存的飞行表现另由自己的死亡事件和 SG 处理。普通球状光虫入库存后按小型牲畜链开始流失鲜度；到期对持有者发 `murdered`，按原饲养链生成战利品，删除光虫，再尝试把荧光果放回灯容器。荧光果也带 `lightbattery`，用虫的灯可因替换成功继续亮。此时光照和保鲜按先 `itemlose`、再 `itemget` 的实际槽内容评估。[库存接线](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360)、[孢子移除与持有倍率](../../../raw/current/scripts/prefabs/mushtree_spores.lua#L34-L64)、[光虫挂载](../../../raw/current/scripts/prefabs/lightflier.lua#L520-L529)、[荧光果掉落表](../../../raw/current/scripts/prefabs/lightflier.lua#L13-L16)、[到期结算](../../../raw/current/scripts/standardcomponents.lua#L937-L1002)、[槽事件](../../../raw/current/scripts/components/container.lua#L534-L547)、[离槽](../../../raw/current/scripts/components/container.lua#L1040-L1048)、[[reference/prefabs/mosquito-lightflier|球状光虫]]

## 卸货、烧焦与读档

- 普通锤击初始 3 点。在还有工作量且未焦时，`onworked` 卸全部灯芯并关容器。最后一锤按配方返料，生成木质倒塌特效，仍有容器才再执行卸货，随后移除。便便桶配方项标为可拆解，返料表递归取配方材料，实际回收材料而非便便桶成品。[锤击回调](../../../raw/current/scripts/prefabs/mushroom_light.lua#L193-L215)、[配置](../../../raw/current/scripts/prefabs/mushroom_light.lua#L292-L301)、[配方材料](../../../raw/current/scripts/recipes.lua#L436-L444)、[递归返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[实际入表](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)
- 烧尽走小型结构焦化，先加 `burnt` 并清待播音，后卸货和移除容器、禁灯，工作量重设为 1。焦化期间 `itemlose` 的普通灯更新会提前退出，实际关灯由结构清理完成。保存时如果正在燃烧或已烧焦，宿主记录 `burnt`；容器先按存档槽位 `GiveItem`（正常恢复会发 `itemget`），继而宿主 `OnLoad` 看到焦标记就执行结构焦化。因此燃烧中的存档恢复为焦架，读取时重建的槽内容随焦化卸下。[小型结构挂载](../../../raw/current/scripts/standardcomponents.lua#L166-L176)、[烧焦清理](../../../raw/current/scripts/standardcomponents.lua#L52-L83)、[关闭 Light](../../../raw/current/scripts/standardcomponents.lua#L120-L129)、[状态保存](../../../raw/current/scripts/prefabs/mushroom_light.lua#L123-L126)、[宿主存读](../../../raw/current/scripts/prefabs/mushroom_light.lua#L224-L240)、[事件接线](../../../raw/current/scripts/prefabs/mushroom_light.lua#L303-L315)、[容器存读](../../../raw/current/scripts/components/container.lua#L979-L1005)、[组件先于宿主](../../../raw/current/scripts/entityscript.lua#L2000-L2021)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `container`、`preserver` | 挂 `WidgetSetup` 四槽；进出槽更新光与倍率 | 主模拟写槽，Widget 和准入定义两灯各自配置 | [[reference/components/container]]、[[reference/components/preserver]]；[原版挂载](../../../raw/current/scripts/prefabs/mushroom_light.lua#L303-L315)、[定义](../../../raw/current/scripts/containers.lua#L650-L682) |
| 引擎 `Light`、`AnimState`、`SoundEmitter` | 从槽逻辑设半径、颜色、开关和光晕；菌伞灯已亮时更新有变色动效 | 主模拟结算，表现使用构造时的网络实体；载入填槽后的外观有 `POPULATING` 分支 | [基础构造](../../../raw/current/scripts/prefabs/mushroom_light.lua#L249-L280)、[表现与音效更新](../../../raw/current/scripts/prefabs/mushroom_light.lua#L128-L190) |
| `burnable`、`propagator`、`hauntable`、雪覆盖 | 小型可燃结构和传播辅助，雪覆盖分两端挂载；作祟 helper 当前对锤击回调为空路径 | 主模拟；焦态先禁普通槽更新 | [[reference/components/burnable]]；[挂载](../../../raw/current/scripts/prefabs/mushroom_light.lua#L270-L290)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| `workable`、`lootdropper`、`inspectable` | 负责锤拆、返料和 `BURNT`／`ON`／`OFF` 检查态 | 主模拟，倒塌 FX 按木质配置 | [构造配置](../../../raw/current/scripts/prefabs/mushroom_light.lua#L292-L301)、[状态](../../../raw/current/scripts/prefabs/mushroom_light.lua#L224-L228)、[[reference/prefabs/collapse_big|倒塌表现]] |
| 灯芯、资源、依赖 | 灯芯归其独立页；孢子文件加载在此提供三色注册常量。灯具动画包、四格 Widget 和音效按各厂声明 | 灯芯接受取决于实际标签与容器门禁 | [[reference/prefabs/alterguardianhatshard|启迪碎片]]、[[reference/prefabs/mushtree-spores|蘑菇树孢子]]；[模块](../../../raw/current/scripts/prefabs/mushroom_light.lua#L1-L7)、[资源](../../../raw/current/scripts/prefabs/mushroom_light.lua#L242-L247)、[声](../../../raw/current/scripts/prefabs/mushroom_light.lua#L28-L38) |

## 验证记录

- 源码审阅：Steam build `26474873`，核对两主体、放置与皮肤归属、槽过滤、光照／染色、保鲜及灯芯消失或产物接替、烧拆和读档。
- 未覆盖：光场实测、动画包与音频实际表现、多人同帧操作、灯芯生物在离槽后的完整 SG／Brain 流程。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
