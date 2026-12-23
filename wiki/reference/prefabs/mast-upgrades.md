---
title: "桅杆升级件（甲板照明灯与避雷导线）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "桅杆的两个互斥挂载件七注册：甲板照明灯把 fueled 组件装在桅杆本体上、灯实体只是跟随表现的纯装饰（可用 BURNABLE 燃料续航）；避雷导线按 lightningrod 标签参与落雷结算——原落点未被挡雷物接走时，导线与岸针可在原落点 40 单位内被选来改道，最终雷型仍为普通闪电或月风暴闪电时才受击充能，充能维持到第三次昼夜更替并周期打电花；安装入口与存读协议归 mast 页的挂载件接入主章节。含甲板灯与避雷导线的物品及挂载皮肤。"
aliases: ["mastupgrade_lamp", "mastupgrade_lamp_item", "mastupgrade_lamp_yotd", "mastupgrade_lamp_item_yotd", "mastupgrade_lightningrod", "mastupgrade_lightningrod_item", "mastupgrade_lightningrod_top", "甲板照明灯", "桅杆灯", "避雷导线", "桅杆避雷针", "龙蝇灯套装", "龙蝇灯", "mastupgrade_lightningrod_nautical", "mastupgrade_lightningrod_nautical_top", "mastupgrade_lightningrod_item_nautical", "mastupgradelamp_item_nautical", "mastupgradelamp_nautical"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mastupgrade_lamp.lua", "prefabs/mastupgrade_lightningrod.lua", "prefabs/mast.lua", "components/fueled.lua", "components/weather.lua", "components/lootdropper.lua", "actions.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po", "components/clock.lua", "prefabs/staff_common.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 桅杆升级件（甲板照明灯与避雷导线）

## 快速判断

- 职责与适用：`prefabs/mastupgrade_lamp.lua` 注册灯的四名（物品＋挂载表现＋龙蝇皮两件），`prefabs/mastupgrade_lightningrod.lua` 注册避雷针的三名（物品＋底座＋顶饰）。两件都是装到桅杆 `mast` 上的升级物品：给船提供夜间照明，或在 lightningblocker 两层门禁都不拦且本件是原落点 40 单位范围内扫描选中的 lightningrod 候选时承接落雷，换一段到第三次昼夜更替为止的充能期（期间周期打电花）。安装入口、存读与掉落协议的**主章节归 [[reference/prefabs/mast#挂载件接入协议共享主章节|桅杆页·挂载件接入]]**，本页只写两件自身的行为与差异。[灯注册](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L189-L193)、[避雷针注册](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L264-L266)
- 优先使用：查"桅杆怎么装灯／怎么加燃料／避雷针能撑几天"读本页；查安装动作与一桅一件的门禁去桅杆页；对照便携灯具见 [[reference/prefabs/mini-boat-lantern|漂浮灯笼]]（不可补燃料的海面漂灯，与本页可续燃的挂载灯不同物）。
- 重要副作用：灯的 fueled 组件在**桅杆本体**上（灯实体只是 `NOCLICK`+`DECOR` 的跟随表现，`persists=false`）；避雷针底座与顶饰同为不落盘子件，充能数据存桅杆侧。[灯实体](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L94-L108)、[底座](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L155-L176)
- 修改边界：升级逻辑在主模拟，客户端的 `OnEntityReplicated` 把子件挂进宿主 `highlightchildren`。龙蝇（yotd）有独立灯注册；普通避雷导线有一组 [底座、顶饰与物品皮肤](#灯与避雷导线皮肤)。[复制回调](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L59-L69)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mastupgrade_lamp_item` | `itemfn`：库存物理＋漂浮（`"med", nil, 0.68`，第 4 参缩放）→ `tradable`＋`inventoryitem:SetSinks(false)`＋`upgrader(upgradetype=MAST, upgradevalue=1)`＋作祟击飞 | 升级物品；持有时带 `mast_upgrader` 标签（upgrader 组件同步）。[itemfn](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L127-L165)、[upgrader 标签](../../../raw/current/scripts/components/upgrader.lua#L1-L8) |
| `mastupgrade_lamp` | `fn`：Transform/AnimState/SoundEmitter/Network → `NOCLICK`+`DECOR` → 主模拟 `persists=false`＋lootdropper＋七个事件监听 | 挂载表现实体：动画/循环音随 `mast_lamp_on`/`mast_lamp_off` 事件切换；`onremove` 清宿主 `_lamp` 引用。[fn](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L79-L125) |
| `mastupgrade_lamp_yotd` | `yotd_fn`：调 `fn()` 后换 build `yotd_mastupgrade_lamp` | 龙蝇灯：仅换 build，光参数同源（光在桅杆上）。[yotd_fn](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L167-L173) |
| `mastupgrade_lamp_item_yotd` | `yotd_itemfn`：调 `itemfn()` 换 build 后置 `upgrade_override = "mastupgrade_lamp_yotd"` | 龙蝇灯套装：供奉配方 `lucky_goldnugget`×3；安装时桅杆按 override 生成 yotd 灯。[override](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L184)、[配方](../../../raw/current/scripts/recipes.lua#L1119) |
| `mastupgrade_lightningrod_item` | `itemfn`：同灯物品结构，`upgradevalue = 2` | 避雷导线升级物品。[itemfn](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L226-L262) |
| `mastupgrade_lightningrod` | `basefn`：Transform/AnimState/Light/SoundEmitter/Network → `lightningrod`+`DECOR`+`NOCLICK` → 主模拟 `persists=false`、暴露 `inst._setchargedfn = setcharged`、监听 `lightningstrike` 等 | 底座实体：Light 参数半径 1.5／强度 0.5／暖橙色，初始关闭。[basefn](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L140-L196) |
| `mastupgrade_lightningrod_top` | `topfn`：Transform/AnimState/Network，`NOCLICK`+`DECOR`，`persists=false` | 顶饰实体：由桅杆 `upgrade_lightningrod` 生成并以 `FollowSymbol("mastupgrade_lightningrod_top")` 挂桅杆顶；随底座同步充能表现。[topfn](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L198-L224) |

名称经简中 po 核验：甲板照明灯（普通两形态）、龙蝇灯套装（物品）／龙蝇灯（挂载表现）、避雷导线（两形态），[NAMES 区](../../../raw/current/scripts/languages/chinese_s.po#L347950-L347977)；`mastupgrade_lightningrod_top` 无 NAMES 键（按精确 msgctxt 检索），仅注册名。配方：灯 `boards`×1＋`rope`×2＋`flint`×4、避雷针 `goldnugget`×5（`TECH.SEAFARING_ONE`），[recipes.lua#L622-L623](../../../raw/current/scripts/recipes.lua#L622-L623)。

### 灯与避雷导线皮肤

Steam build 26797476 的皮肤注册均为 `type = "item"`。灯的皮肤键用 `mastupgradelamp` 前缀，实际宿主以 `base_prefab` 和 `PREFAB_SKINS` 为准。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8199-L8250) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L1241-L1260) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L404515-L404537)

| 外观 | 升级物品皮肤 → 宿主 | 挂载部件皮肤 → 宿主 |
|---|---|---|
| 贝壳甲板照明仪 | `mastupgradelamp_item_nautical` → `mastupgrade_lamp_item` | `mastupgradelamp_nautical` → `mastupgrade_lamp` |
| 巨蛇风暴吞噬者 | `mastupgrade_lightningrod_item_nautical` → `mastupgrade_lightningrod_item` | `mastupgrade_lightningrod_nautical` → `mastupgrade_lightningrod`、`mastupgrade_lightningrod_nautical_top` → `mastupgrade_lightningrod_top`（顶饰译名键为 `n/a`） |

升级物品的皮肤回调把 build 写入 `linked_skinname` 并更新物品栏图像。主模拟安装时，桅杆保留 `linked_skinname`、`skin_id`，并在生成灯或底座时转交。避雷导线顶饰从实体注册名和皮肤名各拼接 `_top`，沿用同一 ID。读档从桅杆保存的升级信息重建子件。子件皮肤初始化切换 build，照明燃料和落雷充能仍由既有升级逻辑处理。[物品与子件回调](../../../raw/current/scripts/prefabskin.lua#L2719-L2768) · [灯的生成](../../../raw/current/scripts/prefabs/mast.lua#L122-L145) · [导线和顶饰](../../../raw/current/scripts/prefabs/mast.lua#L177-L232) · [存档](../../../raw/current/scripts/prefabs/mast.lua#L300-L306) · [恢复](../../../raw/current/scripts/prefabs/mast.lua#L328-L343)

## 关联机制导航

### 桅杆灯：燃料在桅杆，灯是表现

| 类型／对象 | 行为 | 端与条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：fueled（装在 mast 上） | `upgrade_lamp` 给桅杆加 fueled：`InitializeFuelLevel(TUNING.MAST_LAMP_LIGHTTIME)`＝(夜＋黄昏)×2 秒、`SetDepletedFn(lamp_turnoff)`、`SetTakeFuelFn(lamp_turnon)`、`accepting=true`；该键只在安装（`OnUpgrade`）与读档重建（`onload` 重走 `upgrade_lamp`）时读取 | 主模拟；耗尽只熄灯不删灯 | [upgrade_lamp](../../../raw/current/scripts/prefabs/mast.lua#L156-L175)、[LIGHTTIME](../../../raw/current/scripts/tuning.lua#L5616) |
| 补燃料 | fueled 默认 `fueltype=BURNABLE`＋`accepting=true` → 火把／木板等 BURNABLE 燃料可对桅杆使用，`SetTakeFuelFn` 接回点亮；桅杆带 `firefuellight` 标签，Willow 燃料大师加成适用 | 加燃料动作按 `CanAcceptFuelItem` 匹配类型 | [CanAcceptFuelItem](../../../raw/current/scripts/components/fueled.lua#L169-L175)、[标签](../../../raw/current/scripts/prefabs/mast.lua#L166)、[Willow 加成](../../../raw/current/scripts/prefabs/willow.lua#L62-L66) |
| 手动熄灭 | 桅杆 `canbespecialextinguished=true` → `EXTINGUISH` 动作走 `fueled:ChangeSection(-1)` 扣燃料 | 非燃烧态才可特熄 | [EXTINGUISH](../../../raw/current/scripts/actions.lua#L2888-L2890)、[标志](../../../raw/current/scripts/prefabs/mast.lua#L164) |
| 灯实体联动 | `mast_lamp_on`：lightOverride 1＋`full` 循环＋循环音；`mast_lamp_off`：`off` 动画＋停音；灯的可见亮度由桅杆自带的 Light（半径 2→5、强度 0.4→0.8 随燃料百分比 Lerp）承担 | 事件由桅杆侧 `lamp_turnon`/`lamp_turnoff` 推送 | [灯侧监听](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L35-L51)、[桅杆侧推送](../../../raw/current/scripts/prefabs/mast.lua#L114-L154)、[光参](../../../raw/current/scripts/prefabs/mast.lua#L68-L71) |
| 拆解与烧毁掉落 | `ondeconstructstructure`：宿主有拆解条目、被拆解杖命中并收到转发事件后，按自身 DeconstructRecipe **全量**经桅杆 lootdropper 逐件掉（普通灯 boards 1＋rope 2＋flint 4，龙蝇灯 lucky_goldnugget 3）；`mast_burnt`：桅杆 onburnt 先向本件发事件再移除——本件经**自身** lootdropper 在桅杆位置按同配方 ×`HAMMER_LOOT_PERCENT`（0.5）向上取整掉（普通灯 boards 1＋rope 1＋flint 2，龙蝇灯 2）＋`collapse_small`；锤拆：桅杆 `lootsetup` 按**仍挂载的**本件配方 ×0.5 算子件部分（宿主本体配方返料另算，归桅杆页口径） | 事件来自拆解杖转发／桅杆 onburnt——龙翼桅（mast_yotd）无本体拆解条目，杖无法选中宿主，其挂载灯没有 `ondeconstructstructure` 路径；本件自身不带 burnt 标签，烧毁半价出自配方 helper 的通用 ×0.5 而非 burnt ×0.25 折率 | [灯侧 handler](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L18-L33)、[DeconstructRecipe](../../../raw/current/scripts/recipes.lua#L1615-L1617)、[折率与取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[宿主条目过滤](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L642) |
| 清理 | 灯 `onremove` 清宿主 `_lamp`；桅杆烧毁／移除时由桅杆侧 Remove 灯（父挂实体） | 灯不落盘，读档按桅杆存档重建 | [onremove](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L53-L57)、[桅杆侧移除](../../../raw/current/scripts/prefabs/mast.lua#L254-L258) |
| 存读与读档 | `lamp_fuel`／`saved_upgraded_from_item` 存桅杆侧；读档重走 `upgrade_lamp`（未传跳过标志，**会**向本件补推 `onbuilt`），先按当前 TUNING 初始化、再以存档值写当前燃料——上限抬到 max(新配置, 存量)，存档 0 时直接熄灯 | 主模拟；旧灯剩余取存档值，容量由新配置与更大的存量共同决定，影响后续补燃上限 | [桅杆存档](../../../raw/current/scripts/prefabs/mast.lua#L300-L307)、[灯读档](../../../raw/current/scripts/prefabs/mast.lua#L328-L336)、[InitializeFuelLevel](../../../raw/current/scripts/components/fueled.lua#L289-L302) |

### 避雷导线：截雷、充能与周期电花

| 环节 | 行为 | 条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 截雷 | 从拟落点半径 40 扫描三类标签。覆盖原落点的 `lightningblocker` 优先接雷，该分支跳过向导线派发。否则选中的 `lightningrod` 承接改道，按已扫到的挡雷物复查导线落点。后置挡雷会调用挡雷物并尝试改为 `thunder`，月风暴中可覆盖成 `moonstorm_lightning` | 改道分支最终雷型为 `lightning` 或 `moonstorm_lightning` 时才向本件推 `lightningstrike`。[[reference/prefabs/lightning_rod|岸上避雷针]]参与同一次扫描 | [标签与半径](../../../raw/current/scripts/components/weather.lua#L627-L629)、[候选扫描](../../../raw/current/scripts/components/weather.lua#L635-L660)、[覆盖与派发](../../../raw/current/scripts/components/weather.lua#L666-L699) |
| 充能 | `onlightning`→`setcharged(3)`：底座＋顶饰加 bloom 与 lightOverride 0.75、开 Light、开始监听 `cycles`，并**立即**打一次电花；`chargeleft` 取 max(现有, 3) | 掉到 3 以下后再次被雷刷新回 3（已是 3 则不变）；每次 `setcharged` 都会立即打电花 | [setcharged](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L77-L92)、[onlightning](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L94-L96) |
| 计时放电 | 监听世界 `cycles` 变化（昼夜更替）：每次更替**先**打一次电花再 `chargeleft` 减 1；第三次更替时（`chargeleft` 不再大于 1）打完电花后 `discharge`：关光、停监听、清 chargeleft、取消电花任务 | 充能期到第三次昼夜更替为止，首段剩余取决于被击时刻距下一次天亮多久——`cycles` 只在进入 day 相位时递增（昼夜更替即「天亮」），夜末被击时第一段可能很短，不是固定三个完整昼夜；电花即 `dozap`：音效＋`mastupgrade_lightningrod_fx` 落点生成＋10–40 秒随机再排一次 | [ondaycomplete](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L68-L75)、[dozap](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L34-L43)、[discharge](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L47-L66)、[cycles 递增点](../../../raw/current/scripts/components/clock.lua#L346-L354) |
| 存读 | 充能数据 `lightningrod_chargeleft` 存桅杆侧；读档经 `inst._lightningrod:_setchargedfn(剩余次数)` 复原（进入充能态并立即打一次电花） | 装载走 `upgrade_lightningrod(inst, true)` 跳过 onbuilt，与灯的读档分支不同（灯会补推 onbuilt） | [桅杆存档](../../../raw/current/scripts/prefabs/mast.lua#L303-L306)、[避雷针读档](../../../raw/current/scripts/prefabs/mast.lua#L337-L343) |
| 拆解与烧毁 | `ondeconstructstructure`（宿主有拆解条目、收到杖的事件后才触发）全量掉 `goldnugget`×5；`mast_burnt` 在桅杆位置掉 `goldnugget`×3（×0.5 向上取整）＋`collapse_small`；`onremove` 自删顶饰 | 与灯同构：事件来自拆解杖转发（仅宿主有拆解条目，yotd 桅同样没有杖路径）／桅杆 onburnt；烧毁半价同样出自配方 helper 通用折率（子件自身 lootdropper，不带 burnt） | [handler](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L17-L32)、[onremove](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L110-L118) |

## 典型接入

### 调整桅杆灯续航

- 前提与选择：服务端 `modmain.lua` 改 `TUNING.MAST_LAMP_LIGHTTIME`——该键只在安装（`OnUpgrade`）与读档重建（`onload` 重走 `upgrade_lamp`）时读取，改全局即改所有**后续**安装／重建的灯；已装灯读档后的剩余燃料仍取存档值，本示例不重置当前实例的剩余量。
- 生效与撤销：单位为秒（原版＝(夜＋黄昏)×2＝`seg_time`×(2＋4)×2＝360 秒，约 0.75 个标准昼夜）。`total_day_time` 是 tuning.lua 的局部变量，公开键为 `TUNING.TOTAL_DAY_TIME`（默认 480），4 倍即 1920；模组环境已直接提供 `TUNING`。撤销即移除赋值，下次读档按存档恢复剩余。
- 原版依据：[InitializeFuelLevel](../../../raw/current/scripts/prefabs/mast.lua#L158)、[键定义](../../../raw/current/scripts/tuning.lua#L5616)、[公开键](../../../raw/current/scripts/tuning.lua#L63)。

```lua
-- modmain.lua：桅杆灯续航改为 4 个昼夜（默认 480×4＝1920 秒）
GLOBAL.TUNING.MAST_LAMP_LIGHTTIME = GLOBAL.TUNING.TOTAL_DAY_TIME * 4
```

- 调整与验证：读档分支（[onload](../../../raw/current/scripts/prefabs/mast.lua#L328-L331)）先按新配置初始化、再以存档值调用 `InitializeFuelLevel`——后者只在实参大于现有上限时抬高上限并直接写当前燃料（[fueled.lua#L289-L302](../../../raw/current/scripts/components/fueled.lua#L289-L302)）。因此旧灯的剩余量不变，但容量变成 max(新配置, 存量)：调大后旧灯可补燃到新容量，调小时存量更大的旧灯容量仍按大者保留。

## 常见陷阱与限制

- **误区：灯是可以单独开关的灯具**：灯实体无 machine／lighter 类组件，无独立开关——开关完全由桅杆 fueled 的耗尽／补燃驱动；灯自身连 Light 都没有（光实体在桅杆上）。对照：[[reference/prefabs/mini-boat-lantern|漂浮灯笼]] 也无开关但燃料不可补，本件可续燃。[灯实体标签](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L94-L95)、[光在桅杆](../../../raw/current/scripts/prefabs/mast.lua#L358-L362)
- **边界：一桅一件、灯与避雷针互斥**：安装任一件后 `upgradetype=nil` 摘 `mast_upgradeable` 标签，后续升级动作不再被提供；对已装桅杆再喂另一件不会触发安装分支（`numupgrades` 只认 1/2）。[OnUpgrade](../../../raw/current/scripts/prefabs/mast.lua#L214-L232)、[标签摘除](../../../raw/current/scripts/components/upgradeable.lua#L13-L15)
- **边界：岸针和导线共用候选扫描**。半径从拟落点计算。原落点被挡时直接走挡雷分支，针位复查命中挡雷物后则还要看最终雷型。月风暴的雷型覆盖能让后置挡雷分支仍派发 `lightningstrike`。同桅杆只有一根。[扫描与派发](../../../raw/current/scripts/components/weather.lua#L627-L699)
- **边界：充能期电花是纯表现**：`dozap` 只出音效与 FX 实体，无伤害逻辑；昼夜计数以世界 `cycles` 状态变化为准，跨存档按 `chargeleft` 恢复。[dozap](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L34-L43)
- **边界：三条返料入口各自独立取整**：锤拆走**桅杆** lootdropper——`lootsetup` 按仍挂载的子件配方 ×0.5 向上取整算子件部分（普通灯 boards 1＋rope 1＋flint 2、龙蝇灯幸运金块 2、避雷针金块 3），`GenerateLoot` 末尾还会叠加**宿主本体**配方返料（口径归桅杆页）；烧毁走**子件自身** lootdropper——同配方 ×0.5 向上取整（`GetRecipeLoot` 的 self.inst 是子件，不带 burnt，burnt ×0.25 折率不在子件链路生效，只作用于烧毁宿主的本体返料）；拆解杖要求**宿主**有拆解条目（仅 mast／mast_broken／mast_malbatross），宿主收到 `ondeconstructstructure` 才转发子件、按子件配方**全量**掉——龙翼桅（mast_yotd）无本体条目，杖够不着宿主，其挂载件也没有杖路径。烧毁回调先移除子件并清引用，烧毁后锤拆无子件追加，若宿主有本体配方则按 ×0.25 返料，另独立掷 40% 木炭（见桅杆页）。[折率与取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[烧毁通知与清引用](../../../raw/current/scripts/prefabs/mast.lua#L254-L264)、[全量链](../../../raw/current/scripts/prefabs/mastupgrade_lamp.lua#L18-L26)、[宿主条目过滤](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L642)
- **边界：无 yotd 避雷针**：龙蝇皮只有灯四名；`upgrade_override` 机制对避雷针代码路径存在但原版未配置该变体。[注册块](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L264-L266)

## 验证记录

- 整页基线 Steam build 26474873。“灯与避雷导线皮肤”按 Steam build 26797476 定向核对五个键及译名、安装参数、顶饰生成和随桅杆恢复。

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行核对 `prefabs/mastupgrade_lamp.lua` 与 `prefabs/mastupgrade_lightningrod.lua` 全文（七注册、工厂分界、事件监听与清理链）；核桅杆侧 `upgrade_lamp`/`upgrade_lightningrod`/`OnUpgrade`/`lootsetup`/存读（prefabs/mast.lua 区间）、fueled 接收与类型匹配、weather 落雷目标扫描与派发、EXTINGUISH 特熄分支、Willow 燃料大师标签消费、recipes/tuning 数值与 po 名称键。2026-11-19 第二轮复验补核：lootdropper 的 `GetRecipeLoot` self.inst 与 ×0.5／×0.25 折率、`GenerateLoot` 本体配方叠加与木炭分支、staff_common `destroystructure` 的 AllRecipes 目标过滤与 `ondeconstructstructure` 推送时序、clock.lua 的 cycles 递增点（进入 day 相位才计次）。
- 未覆盖：电花实体与换肤资源的实显、龙蝇灯 build 的 zip 内容、避雷针与 lightningblocker 同场时的重定向细节（按 weather 代码条件记录）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；安装协议与宿主行为见 [[reference/prefabs/mast|桅杆]]；便携灯具对照 [[reference/prefabs/mini-boat-lantern|漂浮灯笼]]。
