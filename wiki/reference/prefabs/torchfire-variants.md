---
title: "火炬火焰与照明（torchfire 族）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "13 个火炬火焰注册共用工厂，每个实例创建独立引擎光源。皮肤替换粒子或动画，火炬、神龛与擂台各自选名和清理。"
aliases: ["torchfire", "torchfire_barber", "torchfire_carrat", "torchfire_cawnival", "torchfire_nautical", "torchfire_pillar", "torchfire_pronged", "torchfire_rag", "torchfire_shadow", "torchfire_spooky", "torchfire_tesla", "torchfire_yotrpillowfight", "火炬火焰", "火把光源", "火炬皮肤特效", "枕头大战火焰", "torchfire_advent", "拐杖糖火炬火焰"]
tags: [prefab, fx, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/torchfire_common.lua", "prefabs/torchfire.lua", "prefabs/torchfire_barber.lua", "prefabs/torchfire_carrat.lua", "prefabs/torchfire_cawnival.lua", "prefabs/torchfire_nautical.lua", "prefabs/torchfire_pillar.lua", "prefabs/torchfire_pronged.lua", "prefabs/torchfire_rag.lua", "prefabs/torchfire_shadow.lua", "prefabs/torchfire_spooky.lua", "prefabs/torchfire_tesla.lua", "prefabs/torchfire_yotrpillowfight.lua", "prefabs/torch.lua", "prefabs/wargshrine.lua", "prefabs/yotr_decor.lua", "prefabs/yotr_fightring.lua", "prefabs/queen_torch.lua", "prefabs/player_common.lua", "components/grue.lua", "components/sanity.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "components/inventoryitem.lua", "components/inventory.lua", "components/equippable.lua", "emitters.lua", "update.lua", "tuning.lua", "debugcommands.lua", "languages/chinese_s.po", "prefabs/torchfire_advent.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火炬火焰与照明（torchfire 族）

## 快速判断

- 13 个注册均为带实际照明的 FX。这套工厂将跟随宿主符号的联网火焰，与独立的非联网 `Light` 实体分开。即使专服跳过本地粒子，仍构造光源。火焰工厂没有挂燃料、燃烧、传火或加热组件，燃烧与攻击引燃由宿主负责。[共用构造](../../../raw/current/scripts/prefabs/torchfire_common.lua#L66-L113) · [光源](../../../raw/current/scripts/prefabs/torchfire_common.lua#L1-L19) · [火炬燃烧配置](../../../raw/current/scripts/prefabs/torch.lua#L500-L511) · [宿主引燃](../../../raw/current/scripts/prefabs/torch.lua#L205-L209)
- `torch` 装备或投出时按皮肤数据选择火焰，`wargshrine` 插入火炬也沿用这套映射。枕头大战坑用宿主事件切换 `torchfire_yotrpillowfight` 与 `torchfire`。粒子外观、引擎照明与燃烧时长分属不同入口。[装备](../../../raw/current/scripts/prefabs/torch.lua#L145-L164) · [投掷](../../../raw/current/scripts/prefabs/torch.lua#L279-L314) · [神龛](../../../raw/current/scripts/prefabs/wargshrine.lua#L15-L45) · [兔人火炬切换](../../../raw/current/scripts/prefabs/yotr_fightring.lua#L809-L839)

## 注册与构造

各文件以首参确定对外注册名，`MakeTorchFire` 把该名传给 `Prefab`。名称以注册与效果用途为依据。简中 `.po` 按本表的各 FX 名精确查 `STRINGS.NAMES` 无匹配。正文的火炬指宿主 `torch`。[共用注册](../../../raw/current/scripts/prefabs/torchfire_common.lua#L116-L119) · [宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L353285-L353287)

表中 `(x, y)` 是火炬手持或抛出时给 `FollowSymbol` 的偏移，x 缺省取 0。兔灯点燃及 `OnInit` 重挂时均只传自身 GUID 和 `firefx`，没有显式传偏移。擂台的两种火焰跟随 `wick` 时都显式传入 `(0, -50, 0)`。两种宿主都不读取工厂偏移字段。[手持](../../../raw/current/scripts/prefabs/torch.lua#L149-L155) · [抛出](../../../raw/current/scripts/prefabs/torch.lua#L285-L292) · [兔灯点燃](../../../raw/current/scripts/prefabs/yotr_decor.lua#L26-L46) · [兔灯重挂](../../../raw/current/scripts/prefabs/yotr_decor.lua#L110-L114) · [擂台偏移](../../../raw/current/scripts/prefabs/yotr_fightring.lua#L809-L831)

表内色调与 α 表示各包装脚本声明并绑定的粒子包络参数，α 取归一化前的值。默认与擂台大火包装使用同名的烟、火颜色和缩放包络键，重复登记时实际采用哪套参数须在引擎中验证。引擎灯颜色见下文共用光源。[默认包络键](../../../raw/current/scripts/prefabs/torchfire.lua#L8-L11) · [擂台包络键](../../../raw/current/scripts/prefabs/torchfire_yotrpillowfight.lua#L8-L11)

| 注册名 | 非专用端表现与工厂偏移 | 命名位置与生成选择 |
|---|---|---|
| `torchfire` | 烟和火粒子，`(0, -110)`。[渲染](../../../raw/current/scripts/prefabs/torchfire.lua#L109-L147) 火色由棕橙经黄色关键点转红，末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire.lua#L50-L55) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire.lua#L180-L184) · 无皮肤火炬走默认。[兔灯](../../../raw/current/scripts/prefabs/yotr_decor.lua#L26-L35) 与[擂台 `gosmall`](../../../raw/current/scripts/prefabs/yotr_fightring.lua#L820-L831) 直接选名。 |
| `torchfire_advent` | 绿烟、由灰转绿的火与绿色余烬，三层末点 α 均为 0。非专服创建三个粒子发射器，偏移 `(0, -130)`，照明沿用共用光源。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_advent.lua#L34-L82) · [渲染](../../../raw/current/scripts/prefabs/torchfire_advent.lua#L151-L201) · [发射](../../../raw/current/scripts/prefabs/torchfire_advent.lua#L221-L245) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_advent.lua#L248-L252) · [皮肤 `torch_advent`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13047-L13057)（[拐杖糖火炬](../../../raw/current/scripts/languages/chinese_s.po#L411380-L411382)） |
| `torchfire_barber` | 烟、火、余烬，`(0, -120)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_barber.lua#L161-L202) 火由棕橙转红，余烬由橙转浅红，两者末点 α 为 0，烟的末点 α 为 20。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_barber.lua#L36-L83) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_barber.lua#L258-L262) · [皮肤 `torch_barber`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13059-L13068) |
| `torchfire_carrat` | 烟和火，`(20, -85)`，神龛专用 `(60, -140)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_carrat.lua#L125-L152) 火由棕橙转红，红色段的 α 由 180 降至 50，末点为 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_carrat.lua#L53-L58) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_carrat.lua#L186-L193) · 皮肤 [`torch_carrat`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13072-L13080)／[`torch_carrat_alt`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13084-L13093) |
| `torchfire_cawnival` | 烟、以 `animsmoke.tex` 表现的火、余烬，`(0, -140)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_cawnival.lua#L161-L201) 火由灰转黄，余烬由浅黄转黄，火与余烬的末点 α 都是 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_cawnival.lua#L59-L80) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_cawnival.lua#L248-L252) · [皮肤 `torch_cawnival`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13097-L13106) |
| `torchfire_nautical` | 烟、火、余烬，`(0, -120)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_nautical.lua#L162-L201) 火由棕橙转红，余烬由橙转浅红，两者末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_nautical.lua#L57-L83) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_nautical.lua#L248-L252) · [皮肤 `torch_nautical`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13110-L13118) |
| `torchfire_pillar` | 火与动画烟，`(0, -130)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_pillar.lua#L127-L153) 火由棕橙转红，动画烟为深灰，两者末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_pillar.lua#L34-L61) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_pillar.lua#L186-L190) · 皮肤 [`torch_pillar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13122-L13130)／[`torch_pillar_alt`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13134-L13143) |
| `torchfire_pronged` | 烟、以 `animsmoke.tex` 表现的火、余烬，`(0, -110)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_pronged.lua#L167-L210) 火由棕橙转红，中段 α 标称 256，余烬由橙转浅红，火与余烬的末点 α 都是 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_pronged.lua#L59-L85) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_pronged.lua#L255-L259) · [皮肤 `torch_pronged`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13147-L13156) |
| `torchfire_rag` | 烟、火、余烬，`(0, -120)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_rag.lua#L162-L201) 火由棕橙转红，余烬由橙转浅红，两者末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_rag.lua#L57-L83) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_rag.lua#L248-L252) · [皮肤 `torch_rag`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13160-L13168) |
| `torchfire_shadow` | 火与烟都用动画烟贴图，另发射手形贴图粒子，`(0, -100)`。[渲染](../../../raw/current/scripts/prefabs/torchfire_shadow.lua#L167-L210) 火由棕橙转红并在中段声明 α 256，烟与手形为深灰，三层末点 α 都是 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_shadow.lua#L34-L80) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_shadow.lua#L254-L258) · 皮肤 [`torch_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13173-L13181)／[`torch_shadow_alt`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13185-L13193) |
| `torchfire_spooky` | 一路烟粒子，`(0, -125)`，仍用共用光源。[渲染](../../../raw/current/scripts/prefabs/torchfire_spooky.lua#L81-L95) 烟的包络由深棕灰转深灰，末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_spooky.lua#L26-L29) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_spooky.lua#L116-L120) · 皮肤 [`torch_spooky`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13197-L13205)／[`torch_spookyp`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13210-L13220) |
| `torchfire_tesla` | 共用工厂按参数加 AnimState，循环 `torch_tesla_fx` 的 `idle`，主模拟提供 `AssignSkinData`，覆盖 `bolt_b`、`bolt_c` 和 `torch_overlay`。使用 Tesla 循环声，`(0, -125)`。[资源及动画](../../../raw/current/scripts/prefabs/torchfire_tesla.lua#L3-L20) 表现走动画及皮肤符号，包装中未设粒子颜色包络。 | [命名、偏移和覆写参数](../../../raw/current/scripts/prefabs/torchfire_tesla.lua#L23-L31) · [皮肤 `torch_tesla`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13224-L13232) |
| `torchfire_yotrpillowfight` | 烟和火粒子，火的缩放包络声明较宽，工厂字段 `(0, -110)`，实际擂台偏移如上。照明参数沿用共用工厂。[火粒子宽度](../../../raw/current/scripts/prefabs/torchfire_yotrpillowfight.lua#L59-L65) 火的标称包络由棕橙转橙，末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/torchfire_yotrpillowfight.lua#L50-L55) · [火粒子绑定](../../../raw/current/scripts/prefabs/torchfire_yotrpillowfight.lua#L135-L139) | [命名与偏移](../../../raw/current/scripts/prefabs/torchfire_yotrpillowfight.lua#L178-L182) · [擂台 `turnon`](../../../raw/current/scripts/prefabs/yotr_fightring.lua#L809-L818) |

`CreatePrefabSkin` 将 `info.prefabs` 交给皮肤注册作为依赖，同时把 `info.fx_prefab` 写入 `SKIN_FX_PREFAB[name]`。`torch` 的装备、抛出与神龛据后者动态生成。无皮肤时循环默认单项。存在皮肤但查不到映射时循环空表。`queen_torch` 只声明 `torchfire` 依赖，实际建自己的 `queen_torch_fx`／`queen_torchlight`。粒子调试命令还以列表刷出部分变体。[皮肤注册](../../../raw/current/scripts/prefabskin.lua#L4074-L4087) · [FX 数据表](../../../raw/current/scripts/prefabskin.lua#L4149-L4155) · [火炬读取](../../../raw/current/scripts/prefabs/torch.lua#L145-L158) · [神龛读取](../../../raw/current/scripts/prefabs/wargshrine.lua#L15-L32) · [女王火炬依赖](../../../raw/current/scripts/prefabs/queen_torch.lua#L9) · [实际生成](../../../raw/current/scripts/prefabs/queen_torch.lua#L92-L108) · [调试列表](../../../raw/current/scripts/debugcommands.lua#L146-L179) · [调试生成](../../../raw/current/scripts/debugcommands.lua#L14-L26)

## 创建、移除与端分工

- 火焰有 Transform、SoundEmitter、Network 并带 `FX`。共用阶段播放循环声，先建 `_light` 并临时挂到火焰，服务端的宿主再通过 `AttachLightTo` 转挂。火炬火焰的灯在目标有 `player` 标签时才带 `playerlight`。远程端复制时尝试取得火焰实体的父项并转挂自己的灯。父项为空时该回调跳过。移除火焰会显式移除 `_light`，主模拟的火焰与各端独立光源均设为不持久保存。[灯的父关系及移除](../../../raw/current/scripts/prefabs/torchfire_common.lua#L1-L40) · [共用构造与端分界](../../../raw/current/scripts/prefabs/torchfire_common.lua#L66-L113)
- 大多数变体在 `common_postinit` 对专服跳过粒子。房主与远程端把发射器装在火焰实体。粒子寿命与火焰实体寿命独立，`EmitterManager` 每次模拟后更新醒着的持续发射器，于 `onremove` 注销。Tesla 走动画路径，安装 AnimState 与播放 `idle` 的 Lua 路径没有专服判断。[普通粒子构造与跟踪](../../../raw/current/scripts/prefabs/torchfire.lua#L109-L175) · [发射器生命周期](../../../raw/current/scripts/emitters.lua#L16-L69) · [PostUpdate](../../../raw/current/scripts/update.lua#L142-L145) · [Tesla](../../../raw/current/scripts/prefabs/torchfire_tesla.lua#L9-L31)
- 火炬装备时将火焰父挂持有者、跟随 `swap_object`。投掷点燃时父挂火炬自身、跟随 `swap_torch`，落地继续亮。主模拟维护 `fires` 数组，卸装或装到模型、投掷火炬入包、未被持有且燃料未空时受外部灭火，以及地上耗尽燃料均有移除链。装备着被移除时，标准库存回收强制卸装，进入同一清理。[装备与卸装](../../../raw/current/scripts/prefabs/torch.lua#L130-L198) · [耗尽](../../../raw/current/scripts/prefabs/torch.lua#L232-L267) · [抛出与落地](../../../raw/current/scripts/prefabs/torch.lua#L279-L322) · [入包与外部熄灭](../../../raw/current/scripts/prefabs/torch.lua#L354-L393) · [库存回收](../../../raw/current/scripts/components/inventoryitem.lua#L485-L498) · [强制卸装](../../../raw/current/scripts/components/inventory.lua#L1424-L1430) · [回调](../../../raw/current/scripts/components/equippable.lua#L115-L122)
- 火炬 `OnSave` 在仍燃烧且 `IsInLimbo()` 为假时记录 `thrower` 或 `lit`。`OnLoad` 读到其中任一字段，且火炬仍不在 LIMBO 时，播放 `land`，设置 `inst.thrower` 后调用 `IgniteTossed`。有 `thrower` 记录时，重新应用其中的光照和燃料速率参数。[保存与载入](../../../raw/current/scripts/prefabs/torch.lua#L395-L413) · [恢复投掷参数](../../../raw/current/scripts/prefabs/torch.lua#L298-L301)
- 猎犬神龛把火炬物品放到自身 Lua 子实体表并从场景隐藏，另生成跟随神龛 `swap_torch` 的火焰。神龛取皮肤和 Tesla 符号数据时仍用插入的火炬。插入的火炬燃料见底时走物品的移除路径，神龛监听该物品的 `onremove`，再经 `MakeEmpty` 调 `HideFlame`。神龛自身烧毁时，`OnBurnt` 解除物品监听并清理火炬和火焰。锤拆也会清理火焰，读档复用 `SetTorch`。[神龛跟随](../../../raw/current/scripts/prefabs/wargshrine.lua#L15-L45) · [火炬燃料耗尽](../../../raw/current/scripts/prefabs/torch.lua#L232-L267) · [物品监听](../../../raw/current/scripts/prefabs/wargshrine.lua#L126-L148) · [置空](../../../raw/current/scripts/prefabs/wargshrine.lua#L173-L182) · [回调装配](../../../raw/current/scripts/prefabs/wargshrine.lua#L327-L336) · [神龛烧毁](../../../raw/current/scripts/prefabs/wargshrine.lua#L79-L94) · [锤拆与读档](../../../raw/current/scripts/prefabs/wargshrine.lua#L226-L262)
- 兔灯在点燃／熄灭回调部署或回收默认火焰。枕头大战火炬的 `turnon` 只在 `_fire` 空时造大火，`gosmall` 会直接替换成默认火焰，`turnoff` 清除。两种擂台火焰共用灯光参数。[兔灯](../../../raw/current/scripts/prefabs/yotr_decor.lua#L26-L46) · [擂台](../../../raw/current/scripts/prefabs/yotr_fightring.lua#L809-L839)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 端与生效条件 | Wiki／源码入口 |
|---|---|---|---|
| 引擎 Light／网络 `_lightrange` | 灯强度 0.75，RGB `(180,195,150)/255`。初始档 1，半径为 `2/3/4/5`，衰减为 `0.5/0.6/0.75/0.9`。 | 主模拟 `SetLightRange` 写同步值并直接更新。远程端在 `lightrangedirty` 按索引更新。宿主用威尔逊技能的 2–4 档，抛出时可用保存的投掷者档位。 | [默认灯](../../../raw/current/scripts/prefabs/torchfire_common.lua#L12-L17) · [半径更新](../../../raw/current/scripts/prefabs/torchfire_common.lua#L42-L52) · [端分支](../../../raw/current/scripts/prefabs/torchfire_common.lua#L86-L92) · [参数表](../../../raw/current/scripts/tuning.lua#L7062-L7074) · [技能档位及刷新](../../../raw/current/scripts/prefabs/torch.lua#L77-L115) · [投掷档位](../../../raw/current/scripts/prefabs/torch.lua#L298-L308) |
| 玩家照明消费者 | 玩家装配 `LightWatcher`。`grue` 接光暗事件并增减照明免疫，非地表白天分支的 `sanity` 可读光照值。各距离阈值的实际触发受场景和引擎采样影响。 | 玩法读取场景光照，粒子形态由各皮肤自己配置。 | [玩家光照探测](../../../raw/current/scripts/prefabs/player_common.lua#L2407-L2414) · [黑暗事件](../../../raw/current/scripts/components/grue.lua#L44-L55) · [理智光照分支](../../../raw/current/scripts/components/sanity.lua#L531-L542) |
| Follower／皮肤和资源 | 宿主添加跟随关系，工厂初始偏移及皮肤映射见上表。贴图/动画由包装文件自备，并在共用工厂合并资产。 | 宿主主模拟生成。粒子在非专用端，Tesla 的动画路径在公共段。 | [[reference/prefabs/torch]] · [资源合并](../../../raw/current/scripts/prefabs/torchfire_common.lua#L54-L74) · [附属关系](../../../raw/current/scripts/prefabs/torch.lua#L145-L158) |
| 宿主关系 | 兔灯与擂台直接选用火焰。火炬的点燃、油耗和点火伤害走其本体。 | 本体接线。视觉尺寸由各包装配置。 | [[reference/prefabs/yotr-decor#燃料与灯效]] · [[reference/prefabs/yotr_fightring_torch]] · [火炬配置](../../../raw/current/scripts/prefabs/torch.lua#L500-L511) |
| 同类 Prefab `lighterfire` 族 | 同样拆分表现和灯，使用独立工厂及初始光源参数。 | 薇洛打火机拥有自己的宿主选名和技能。 | [[reference/prefabs/lighterfire-variants]] |

## 验证记录

- Steam build `27075228`（对照 `26797476`）复核十三个注册及皮肤映射、拐杖糖火炬的粒子、偏移与共用照明，调试列表未变。
- Steam build `26797476` 源码审阅覆盖 12 个注册、资源与偏移、皮肤映射、共用光源、主要宿主创建和清理、正向字面入口与动态选名。
- 未覆盖引擎光照阈值的各场景实测、同名包络登记结果、粒子和 Tesla 动画实显或皮肤重换时的客户端复制时序。
- 游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
