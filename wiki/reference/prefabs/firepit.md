---
title: "火坑与吸热火坑（firepit、coldfirepit）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "核对固定火坑的四档燃料、雨耗、火苗的冷热与照明，以及火坑烤制和木炭结算。"
aliases: ["firepit", "coldfirepit", "火坑", "吸热火坑", "火坑燃料", "火坑烤制", "吸热火坑降温", "火坑烧木炭", "firepit_placer", "coldfirepit_placer", "firepit_advent", "节庆壁炉", "firepit_baker", "家用炉灶", "firepit_chess", "firepit_fanged", "firepit_fangedp", "firepit_firebird", "firepit_hole", "firepit_hole_alt", "firepit_kiln", "firepit_kiln_alt", "firepit_lava", "firepit_stonehenge", "firepit_victorian", "coldfirepit_an", "coldfirepit_chess", "coldfirepit_flower", "coldfirepit_gothic", "coldfirepit_teeth"]
tags: [prefab, building, energy, recipe, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/firepit.lua", "prefabs/coldfirepit.lua", "prefabs/campfirefire.lua", "prefabs/coldfirefire.lua", "prefabs/nitre.lua", "components/burnable.lua", "components/fueled.lua", "components/firefx.lua", "components/temperature.lua", "components/heater.lua", "components/cooker.lua", "components/lootdropper.lua", "components/workable.lua", "components/storytellingprop.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "languages/chinese_s.po", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火坑与吸热火坑（firepit、coldfirepit）

## 快速判断

- 火坑与吸热火坑是可续燃的固定设施，均用四档燃料驱动带光的火苗。火坑随档升温并可烤制，吸热火坑随档降温且额外接受硝石。[火坑接线](../../../raw/current/scripts/prefabs/firepit.lua#L197-L224)、[吸热火坑接线](../../../raw/current/scripts/prefabs/coldfirepit.lua#L139-L165)、[硝石燃料](../../../raw/current/scripts/prefabs/nitre.lua#L41-L43)
- 默认燃料上限 360，建成从 180 起步。普通未受修正时每秒消耗 1，雨天且没有 `rainimmunity` 组件时按降雨强度加快。火坑到第四档可登记一份待掉木炭，降为零档时兑现。[配置](../../../raw/current/scripts/tuning.lua#L19-L29)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1707-L1715)、[木炭记录](../../../raw/current/scripts/prefabs/firepit.lua#L52-L68)
- 持物烤制走 `cooker` 与 `COOK`，可续燃的火堆状态走 `fueled` 与 `burnable`。沃尔特背包携带的火源另见 [[reference/prefabs/portable-firepit|便携营火]]。[烤制候选](../../../raw/current/scripts/componentactions.lua#L1105-L1113)、[主模拟执行](../../../raw/current/scripts/actions.lua#L2014-L2041)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `firepit` 火坑 | 独立 `fn`，公共端创建联网建筑、地图图标与 `cooker` 等标签。`SetPristine` 后主模拟挂组件。 | 木头 ×2、岩石 ×12，`TECH.NONE`。`campfirefire` 供光与热，服务端组件负责烤制和木炭记录。[注册](../../../raw/current/scripts/prefabs/firepit.lua#L266-L267)、[构造](../../../raw/current/scripts/prefabs/firepit.lua#L142-L194)、[配方](../../../raw/current/scripts/recipes.lua#L427)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L345560-L345562) |
| `coldfirepit` 吸热火坑 | 另一工厂在公共端加 `blueflame`。主模拟挂化学燃料副类型并用 `coldfirefire`。 | 硝石 ×2、石砖 ×4、电子元件 ×2，`TECH.SCIENCE_TWO`。主模拟接入燃料、点火和讲故事。吸热火坑不挂 `cooker`，燃料档位回调只负责点火、熄火与火苗档位，不登记或掉落木炭。[注册](../../../raw/current/scripts/prefabs/coldfirepit.lua#L189-L190)、[构造](../../../raw/current/scripts/prefabs/coldfirepit.lua#L105-L174)、[分档回调](../../../raw/current/scripts/prefabs/coldfirepit.lua#L51-L61)、[配方](../../../raw/current/scripts/recipes.lua#L429)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L344345-L344347) |
| `firepit_placer`、`coldfirepit_placer` | 各自工厂返回对应 `preview` 预览。 | 建造配方各点名自己的 placer。[火坑注册](../../../raw/current/scripts/prefabs/firepit.lua#L266-L267)、[吸热火坑注册](../../../raw/current/scripts/prefabs/coldfirepit.lua#L189-L190)、[配方](../../../raw/current/scripts/recipes.lua#L427-L429) |

## 关联机制导航

燃料耗尽后会消失的临时地火，见 [[reference/prefabs/campfires|营火与吸热营火]]。

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `fueled`、`burnable` | 段位进入 1–4 时确保点火并校准火苗。点火启动消耗，实际熄火停止消耗、清理火苗并通知宿主清零。火苗挂在建筑 `firefx` 符号，是随宿主清理的子实体。 | [[reference/components/fueled]]、[[reference/components/burnable]]。[火坑回调](../../../raw/current/scripts/prefabs/firepit.lua#L31-L68)、[吸热火坑回调](../../../raw/current/scripts/prefabs/coldfirepit.lua#L30-L60)、[启动](../../../raw/current/scripts/components/burnable.lua#L369-L385)、[熄火](../../../raw/current/scripts/components/burnable.lua#L465-L492)、[子实体挂接](../../../raw/current/scripts/components/burnable.lua#L503-L538)、[档位应用到火苗光源](../../../raw/current/scripts/components/firefx.lua#L88-L114)、[宿主移除](../../../raw/current/scripts/entityscript.lua#L1787-L1791) |
| `campfirefire`、`coldfirefire` | 四档光照半径的配置均为 2、3、4、5。热焰的 `heater` 输入为 70、85、100、115，冷焰的吸热输入为 −10、−20、−30、−40。附近 `temperature` 消费放热／吸热属性，按距离和潮湿等因素修正。 | [[reference/prefabs/fire#注册与构造|两种火苗]]、[[reference/components/heater]]、[[reference/components/temperature]]。[热焰档位](../../../raw/current/scripts/prefabs/campfirefire.lua#L15-L22)、[冷焰档位](../../../raw/current/scripts/prefabs/coldfirefire.lua#L12-L23)、[吸热接线](../../../raw/current/scripts/prefabs/coldfirefire.lua#L51-L58)、[热源类型与热量接口](../../../raw/current/scripts/components/heater.lua#L25-L56)、[温度消费](../../../raw/current/scripts/components/temperature.lua#L432-L477) |
| `cooker`、`storytellingprop` | 普通火坑在服务端加 `cooker`。`COOK` 取出人物库存里的一份原料，检查燃料、`cookable` 等门槛，成功后给出熟品。两种火坑都有给讲故事动作使用的标签与组件。 | [[reference/components/cooker]]。[烤制检查](../../../raw/current/scripts/components/cooker.lua#L12-L28)、[动作](../../../raw/current/scripts/actions.lua#L2014-L2041)、[火坑安装](../../../raw/current/scripts/prefabs/firepit.lua#L211-L224)、[吸热火坑安装](../../../raw/current/scripts/prefabs/coldfirepit.lua#L153-L165)、[故事道具标签](../../../raw/current/scripts/components/storytellingprop.lua#L1-L10)、[动作接线](../../../raw/current/scripts/componentactions.lua#L872-L879) |
| `workable`、`lootdropper`、`inspectable`、`hauntable` | 两厂的锤击工作量均为 4。完成按配方返料，额外生成一个灰烬和石质小倒塌。检查文本取 0–4 档。作祟需已有燃料且通过稀有概率，直接增加 `MED_FUEL`。 | [[reference/prefabs/ashes-and-charcoal]]、[[reference/prefabs/collapse_big]]。[火坑锤拆](../../../raw/current/scripts/prefabs/firepit.lua#L16-L28)、[吸热火坑锤拆](../../../raw/current/scripts/prefabs/coldfirepit.lua#L15-L28)、[火坑工作量](../../../raw/current/scripts/prefabs/firepit.lua#L203-L208)、[吸热火坑工作量](../../../raw/current/scripts/prefabs/coldfirepit.lua#L145-L150)、[工作量及完成回调](../../../raw/current/scripts/components/workable.lua#L130-L166)、[结算配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[检查与作祟](../../../raw/current/scripts/prefabs/firepit.lua#L72-L105)、[吸热对应](../../../raw/current/scripts/prefabs/coldfirepit.lua#L69-L96) |
| 皮肤 | 热焰接入 `firepit_init_fn`，冷焰接入 `coldfirepit_init_fn`。皮肤修改火苗偏移并调用宿主重启，热坑重启保留原木炭标记且避开临时清零出炭。带翅膀的火盆按皮肤专属配置在添加正燃料值后另发添柴烟焰。 | [[reference/prefabs/firepit_firebird_puff_fx|添柴烟焰]]。[热火坑皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5592-L5730)、[吸热火坑皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3401-L3452)、[挂接](../../../raw/current/scripts/prefabskin.lua#L2365-L2408)、[冷焰偏移](../../../raw/current/scripts/prefabskin.lua#L2453-L2475)、[保留标记](../../../raw/current/scripts/prefabs/firepit.lua#L249-L258)、[皮肤简中](../../../raw/current/scripts/languages/chinese_s.po#L400655-L400657) |

- **节庆壁炉 `firepit_advent`** 在 Steam build `27075228` 插入 `PREFAB_SKINS.firepit` 首位，原 12 款序号各加 1，家用炉灶 `firepit_baker` 现居第二。两款均未配置添柴 FX。预览在两端只换外观，主模拟实体通过 `SetFXOffset` 设附加偏移 `(0, -30, 0)`，火焰重建时叠加基础偏移 `(0, 25, 0)`，传给 `FollowSymbol` 的 Y 为 −5。通过制作入口传皮肤名，远端数字序号按同版皮肤表转换。[新注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5592-L5610)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L400630-L400637)、[皮肤顺序](../../../raw/current/scripts/prefabskins.lua#L847-L862)、[预览与主模拟](../../../raw/current/scripts/prefabskin.lua#L2365-L2396)、[基础偏移](../../../raw/current/scripts/prefabs/firepit.lua#L197-L199)、[附加偏移](../../../raw/current/scripts/components/burnable.lua#L170-L173)、[偏移合并](../../../raw/current/scripts/components/burnable.lua#L522-L528)、[[reference/components/playercontroller#未覆盖范围流程索引|制作 RPC]]。

### 燃料进出与木炭

- 两厂的基础燃料类型为 `BURNABLE`，吸热火坑额外设 `CHEMICAL`。普通投料按燃料配置值乘 2，还会经过受潮和投料者燃料专精等修正，累计燃料夹在零与上限内。动作成功接受后即消耗该件；已满仍可能接受，因为服务端只核接受开关、类别和可选回调。[初值](../../../raw/current/scripts/components/fueled.lua#L83-L102)、[火坑设置](../../../raw/current/scripts/prefabs/firepit.lua#L213-L222)、[吸热火坑设置](../../../raw/current/scripts/prefabs/coldfirepit.lua#L153-L162)、[投料门槛和倍率](../../../raw/current/scripts/components/fueled.lua#L169-L229)、[夹值](../../../raw/current/scripts/components/fueled.lua#L305-L322)、[动作](../../../raw/current/scripts/actions.lua#L2189-L2214)
- 主模拟扣量先吃当前倍率，再按本拍读取到的雨况重算下一拍。基础雨耗倍率为 `1 + 2 × precipitationrate`，实体有 `rainimmunity` 组件时回到 1。段位按 `floor(percent × 4) + 1` 并限制到 4，零燃料单列为 0，因此新建半槽处于第三档，燃料到四分之三便进第四档。[火坑雨耗](../../../raw/current/scripts/prefabs/firepit.lua#L41-L48)、[吸热火坑雨耗](../../../raw/current/scripts/prefabs/coldfirepit.lua#L40-L47)、[扣量顺序](../../../raw/current/scripts/components/fueled.lua#L325-L337)、[分档](../../../raw/current/scripts/components/fueled.lua#L177-L179)
- 普通火坑在进入第四档时设置 `queued_charcoal`，有这个标记才在到零时掉一个木炭并清标记。外部熄火确实发生时也会通知 `InitializeFuelLevel(0)`，因此可触发同一零档结算。锤拆走独立的返料、灰烬与直接移除路径。`quagmire` 分支给火坑设置禁登记标记，并接入活动专属构造。[木炭与熄火](../../../raw/current/scripts/prefabs/firepit.lua#L31-L68)、[熄火事件](../../../raw/current/scripts/components/burnable.lua#L465-L492)、[锤拆](../../../raw/current/scripts/prefabs/firepit.lua#L16-L24)、[活动入口](../../../raw/current/scripts/prefabs/firepit.lua#L170-L185)、[活动主模拟](../../../raw/current/scripts/prefabs/firepit.lua#L227-L229)
- `fueled` 存非满燃料并在读档时重走档位回调。精确满值没有该组件记录，普通构造仍从 180 起步。火坑单独保存待掉炭标记，组件载入后再尝试恢复它。[燃料存读](../../../raw/current/scripts/components/fueled.lua#L133-L143)、[组件载入顺序](../../../raw/current/scripts/entityscript.lua#L1936-L1967)、[组件先于宿主](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[木炭标记](../../../raw/current/scripts/prefabs/firepit.lua#L114-L121)

## 验证记录

- Steam build 27075228 核对节庆壁炉与家用炉灶的表序、译名、挂点偏移和重启条件。其余结论沿用 26797476 的未变证据。
- 2026-11-28，Steam build `26797476` 定点复核。核对家用炉灶的注册、序号、简中键和火焰偏移，对照热火坑与火鸟皮肤的注册区间。燃料、烤制和存读档等既有结论沿用原始字节相同的 Lua 证据。 [复查记录](../../updates/build-26797476/index.md#wiki-沿用记录)。

- 2026-11-21，Steam build 26474873。定向核对固定火坑与临时营火的归零边界，补临时地火导航。

- Steam build `26474873` 源码核验。核对两主体、预览、相关皮肤注册、组件接入、冷热与燃料、烤制、拆除及存读档。
- 两种火苗保留原主页。逐款皮肤外观、活动服务器扩展、多玩家动作、旧档表现与实际即时温度未实测。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
