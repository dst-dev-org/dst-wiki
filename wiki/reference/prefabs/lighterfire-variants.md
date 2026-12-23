---
title: "打火机火焰与照明（lighterfire 族）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "7 种薇洛打火机火焰由同一联网工厂创建，皮肤更换粒子与跟随偏移，独立引擎光源按宿主技能档位同步。"
aliases: ["lighterfire", "lighterfire_glass", "lighterfire_haunteddoll", "lighterfire_heart", "lighterfire_old", "lighterfire_ragged", "lighterfire_rose", "打火机火焰", "打火机光源", "薇洛打火机皮肤特效", "玫瑰打火机花瓣"]
tags: [prefab, fx, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lighterfire_common.lua", "prefabs/lighterfire.lua", "prefabs/lighterfire_glass.lua", "prefabs/lighterfire_haunteddoll.lua", "prefabs/lighterfire_heart.lua", "prefabs/lighterfire_old.lua", "prefabs/lighterfire_ragged.lua", "prefabs/lighterfire_rose.lua", "prefabs/lighter.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "components/inventoryitem.lua", "components/inventory.lua", "components/equippable.lua", "components/burnable.lua", "emitters.lua", "update.lua", "tuning.lua", "netvars.lua", "debugcommands.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 打火机火焰与照明（lighterfire 族）

## 快速判断

- `lighter` 装备时按皮肤选名，共用工厂为每个火焰创建一个非联网 `Light`。皮肤主要改变粒子和手持偏移。专服跳过粒子，仍走光源构造。火焰有实际照明，燃料、点燃目标与烹饪伤害走打火机本体的组件和回调。[装备](../../../raw/current/scripts/prefabs/lighter.lua#L160-L191) · [共用工厂](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L60-L104) · [攻击](../../../raw/current/scripts/prefabs/lighter.lua#L231-L239) · [烹饪](../../../raw/current/scripts/prefabs/lighter.lua#L286-L299) · [构造配置](../../../raw/current/scripts/prefabs/lighter.lua#L374-L387)
- 光源的初始半径是 1，初始 `_lightrange` 档位也是 1。后续发生档位变更时会按 `TORCH_RADIUS`／`TORCH_FALLOFF` 重设，所以改过档再回档 1 时，Lua 所设半径是 2。此规则与各皮肤粒子半径无关。[初始化](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L10-L16) · [档位更新](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L36-L46) · [初始档](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L77-L83) · [参数表](../../../raw/current/scripts/tuning.lua#L7062-L7074)

## 注册与构造

下表首参为对外注册名，共用 `MakeLighterFire` 最终交给 `Prefab`。名称以注册及用途为依据，简中 `.po` 按本表各 FX 名精确查 `STRINGS.NAMES` 无匹配。打火机为宿主物品名称。[共用注册](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L107-L110) · [宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L347490-L347492)

各行的色调与 α 取自粒子颜色包络及其发射器绑定，α 为归一化前的值。引擎灯颜色见下文共用光源。

| 注册名 | 粒子资源与手持偏移 `(x, y)` | 命名位置与生成选择 |
|---|---|---|
| `lighterfire` | 一路 `torchfire.tex` 火焰粒子，`(56, -40)`。[渲染](../../../raw/current/scripts/prefabs/lighterfire.lua#L75-L85) 火色由棕橙经黄色关键点转红，末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/lighterfire.lua#L26-L31) | [命名与偏移](../../../raw/current/scripts/prefabs/lighterfire.lua#L108-L114) · [无皮肤默认](../../../raw/current/scripts/prefabs/lighter.lua#L176-L187) |
| `lighterfire_glass` | `torchfire.tex` 火焰和用 `snow.tex` 作贴图的余烬，`(56, -40)`。[渲染](../../../raw/current/scripts/prefabs/lighterfire_glass.lua#L119-L144) 火与余烬分别绑定内容相同的包络，由灰绿经黄色关键点回到灰绿，再转灰红，两者末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/lighterfire_glass.lua#L32-L59) | [命名与偏移](../../../raw/current/scripts/prefabs/lighterfire_glass.lua#L186-L192) · [皮肤 `lighter_glass`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7760-L7769) |
| `lighterfire_haunteddoll` | `animsmoke.tex` 主粒子和 `animsmoke2.tex` 烟，`(56, -55)`。[渲染](../../../raw/current/scripts/prefabs/lighterfire_haunteddoll.lua#L126-L156) 主粒子由紫转偏粉紫，末点 α 为 255。深灰烟末点 α 为 10。[颜色包络](../../../raw/current/scripts/prefabs/lighterfire_haunteddoll.lua#L33-L57) | [命名与偏移](../../../raw/current/scripts/prefabs/lighterfire_haunteddoll.lua#L197-L203) · [皮肤 `lighter_haunteddoll`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7773-L7782) |
| `lighterfire_heart` | `animsmoke.tex` 主粒子与 `snow.tex` 余烬，`(56, -55)`。[渲染](../../../raw/current/scripts/prefabs/lighterfire_heart.lua#L120-L149) 主粒子由红棕经橙色关键点转红，余烬由橙转浅红，两者末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/lighterfire_heart.lua#L32-L60) | [命名与偏移](../../../raw/current/scripts/prefabs/lighterfire_heart.lua#L182-L187) · [皮肤 `lighter_heart`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7786-L7795) |
| `lighterfire_old` | 一路 `animsmoke.tex` 粒子，`(52, -50)`。[渲染](../../../raw/current/scripts/prefabs/lighterfire_old.lua#L79-L94) 主粒子由灰紫、棕橙逐步转至橙红，末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/lighterfire_old.lua#L26-L31) | [命名与偏移](../../../raw/current/scripts/prefabs/lighterfire_old.lua#L114-L120) · [皮肤 `lighter_old`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7799-L7808) |
| `lighterfire_ragged` | 烟和以 `animsmoke.tex` 表现的火，`(56, -55)`。[渲染](../../../raw/current/scripts/prefabs/lighterfire_ragged.lua#L121-L148) 火由棕橙经黄色关键点转橙红，末点 α 为 0。烟由深棕灰转深灰，末点 α 为 20。[颜色包络](../../../raw/current/scripts/prefabs/lighterfire_ragged.lua#L34-L61) | [命名与偏移](../../../raw/current/scripts/prefabs/lighterfire_ragged.lua#L182-L188) · [皮肤 `lighter_ragged`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7812-L7821) |
| `lighterfire_rose` | `animsmoke.tex` 主粒子和 `petal.tex` 花瓣，`(56, -55)`。[渲染](../../../raw/current/scripts/prefabs/lighterfire_rose.lua#L122-L151) 主粒子由暗红转较亮的红，末点 α 为 255。花瓣包络从白色起步，末点 α 为 0。[颜色包络](../../../raw/current/scripts/prefabs/lighterfire_rose.lua#L33-L55) | [命名与偏移](../../../raw/current/scripts/prefabs/lighterfire_rose.lua#L192-L198) · [皮肤 `lighter_rose`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7825-L7834) |

## 生成、跟随及回收

- 各皮肤的数据由 `CreatePrefabSkin` 写入 `SKIN_FX_PREFAB[name]`。`lighter` 主模拟装备先点燃宿主，再在 `fires` 为空时建立列表，从无皮肤默认项或皮肤映射选名。已有皮肤却无映射时遍历空表。每个火焰父挂持有者，调用 `Follower:FollowSymbol` 跟随 `swap_object`，`AttachLightTo` 将灯单独转挂持有者。调试粒子列表还会独立刷出默认及 `haunteddoll`。[皮肤注册与数据](../../../raw/current/scripts/prefabskin.lua#L4074-L4087) · [映射](../../../raw/current/scripts/prefabskin.lua#L4149-L4155) · [装备](../../../raw/current/scripts/prefabs/lighter.lua#L160-L191) · [调试列表](../../../raw/current/scripts/debugcommands.lua#L146-L179) · [调试生成](../../../raw/current/scripts/debugcommands.lua#L14-L26)
- 卸下或装到模型时，宿主遍历 `fires` 移除后清引用，再熄灭打火机。燃料耗尽的回调会熄灭、移除打火机。若装备持有者有库存，库存移除对象时走强制卸装并触发同一清理。普通入袋回调自身只做熄灭。装备火焰的生命周期随宿主装卸，粒子的单粒寿命不决定火焰何时回收。[卸下、模型与入袋](../../../raw/current/scripts/prefabs/lighter.lua#L194-L229) · [耗尽](../../../raw/current/scripts/prefabs/lighter.lua#L261-L284) · [库存回收](../../../raw/current/scripts/components/inventoryitem.lua#L485-L498) · [强制卸装](../../../raw/current/scripts/components/inventory.lua#L1424-L1430) · [回调](../../../raw/current/scripts/components/equippable.lua#L115-L122)
- 共用段在火焰上安装 Transform、SoundEmitter、Network 与 `FX`，播放 `lighter_LP` 循环声并创建 `_light`。独立灯实体系非联网、`SetCanSleep(false)`、初始带 `playerlight`，先父挂火焰。远程端复制回调取得火焰父项时把自己的灯转挂该目标，父项为空则保持初始父关系。火焰移除显式删除 `_light`。主模拟设火焰不持久化，各端的独立灯也不持久化。[灯与复制](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L1-L34) · [共用构造与端分界](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L60-L104)
- 七种包装的粒子都在 `common_postinit` 对专服早退。房主和远程端把 `VFXEffect` 加在各自火焰实体上，发射器在醒着时随模拟 `PostUpdate` 持续工作，随 `onremove` 注销。火焰工厂没有挂 `temperature`、`heater`、`burnable` 或 `propagator`，引燃与燃料处理见宿主。燃烧组件只有宿主实际有 `propagator` 时才启动传火。[粒子接线例](../../../raw/current/scripts/prefabs/lighterfire.lua#L67-L106) · [发射器管理](../../../raw/current/scripts/emitters.lua#L16-L69) · [PostUpdate](../../../raw/current/scripts/update.lua#L142-L145) · [宿主燃烧装配](../../../raw/current/scripts/prefabs/lighter.lua#L374-L387) · [燃烧启动](../../../raw/current/scripts/components/burnable.lua#L369-L388)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 端与生效条件 | Wiki／源码入口 |
|---|---|---|---|
| 引擎 Light／`_lightrange` | 强度 `.75`，RGB `(200,150,50)/255`，衰减初值 `.5`。`SetLightRange` 在值不同时写 `net_tinybyte` 并就地更新，远程端监听 `lightrangedirty`。两边均用读取值索引同一档位表。 | 主模拟从装备者技能刷新，未改变档位时保留当前灯参数。 | [默认灯](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L10-L16) · [档位与端分支](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L36-L46) · [网络字段](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L77-L83) · [宿主刷新](../../../raw/current/scripts/prefabs/lighter.lua#L97-L103) |
| 皮肤／跟随与资源 | 包装脚本挂各自粒子和主模拟偏移，皮肤数据决定该次装备生成什么，跟随的是 `swap_object`。 | 主模拟挂父项和跟随，非专用端发粒子。 | [[reference/prefabs/lighter]] · [宿主生成](../../../raw/current/scripts/prefabs/lighter.lua#L176-L187) · [资产合并](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L48-L58) |
| 同类 Prefab `torchfire` 族 | 同样拆分联网火焰和实际光源。火炬族页也收录玩家读取场景光照的 Lua 接口。 | 火炬、神龛、兔灯与擂台。 | [[reference/prefabs/torchfire-variants#关联机制导航]] |

## 常见陷阱与限制

- `willow_lightradius_2` 优先提交 4，`willow_lightradius_1` 单独生效时提交 `2.5`，未命中时提交 1。`netvars.lua` 将 `net_tinybyte` 记为 3-bit unsigned integer，Lua 侧直接传浮点数，更新时直接用回读值索引整数档位表。当前源码没有显示引擎 `set` 对 `2.5` 的处理，第一档最终半径待实测。[技能选择](../../../raw/current/scripts/prefabs/lighter.lua#L127-L131) · [技能常量](../../../raw/current/scripts/tuning.lua#L7205-L7206) · [网络类型说明](../../../raw/current/scripts/netvars.lua#L6-L9) · [写入和回读](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L36-L46)

## 验证记录

- 源码审阅覆盖 7 个注册、皮肤映射、资源与偏移、光照字段、装备与移除回调和调试调用。
- 未覆盖 `net_tinybyte` 的浮点入参处理、引擎光照阈值、各皮肤实显与换皮复制时序。
- 游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
