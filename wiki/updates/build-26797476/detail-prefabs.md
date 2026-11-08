# 预制物明细

Steam build `26474873` → `26797476`。证据链接中的「旧」与「新」各指向本报告使用的实际快照。核验状态指 Lua 静态核验。

| 编号 | 变化 | 影响接入／条件 | 证据位置 | 核验状态 |
|---|---|---|---|---|
| <a id="prefab-1"></a>prefab-1 | `prefabs/skinprefabs.lua`（+10，新增功能）。通过 `CreatePrefabSkin` 注册 `firepit_baker`，基础 prefab 为 `firepit`，类型 `item`，稀有度 `Loyal`，发布分组 `187`，标签 `FIREPIT`、`CRAFTABLE`。初始化复用 `firepit_init_fn`，火焰偏移传 `Vector3(0, -30, 0)`。 | `CreatePrefabSkin` 产出皮肤注册，由 `prefablist.lua` 的 `skinprefabs` 入口加载。placer 分支两端可设皮肤，落地实例的偏移与重启走主模拟。此注册未提供 `fx_prefab`，原版 `SKIN_FX_PREFAB` 不会为它挂火鸟火盆的添柴 FX。**建议调整**：维护热火坑皮肤枚举、白名单、预览或滤镜时纳入新键；按默认热／冷火坑宿主和原有皮肤键继续接入的用法未命中新增条件。具体客户端拥有条件见 script-5。 | [旧注册接点](../../../raw/archive/build-26474873/scripts/prefabs/skinprefabs.lua#L5439-L5452)、[新注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5443-L5451)、[加载入口](../../../raw/current/scripts/prefablist.lua#L1156)、[加载循环](../../../raw/current/scripts/gamelogic.lua#L200-L205)、[皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4015-L4037)、[FX 注册条件](../../../raw/current/scripts/prefabskin.lua#L4089-L4097)、[初始化与分端](../../../raw/current/scripts/prefabskin.lua#L2327-L2359) | 已核验 |

### prefab-1 的 Wiki 复查

[火坑页](../../reference/prefabs/firepit.md) 增补家用炉灶，[火鸟 FX 页](../../reference/prefabs/firepit_firebird_puff_fx.md) 则核到原先引用的简中行在旧快照已指向另一皮肤键。按实际 `STRINGS.SKIN_NAMES.firepit_firebird` 重定位，火鸟名称与 `fx_prefab` 取值均沿用。[旧正确名称键](../../../raw/archive/build-26474873/scripts/languages/chinese_s.po#L397110-L397112)、[新名称键](../../../raw/current/scripts/languages/chinese_s.po#L397120-L397122)、[新版火鸟注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5487-L5498)
