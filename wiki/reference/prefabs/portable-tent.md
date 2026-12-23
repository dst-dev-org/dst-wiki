---
title: "宿营帐篷（portabletent）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "Walter 的可收放帐篷：建筑态是带 10 次耐久的睡袋，每次睡醒扣 1 次、次数耗尽播放销毁动画并在动画结束后移除、不返还；收起是唯一异步转换（先播 disassemble，动画结束才 ReplacePrefab 成「帐篷卷」并搬剩余次数），部署再把次数搬回去。配方限 Walter，部署不限角色。"
aliases: ["portabletent", "portabletent_item", "portabletent_item_placer", "宿营帐篷", "帐篷卷", "便携帐篷", "camper's tent"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/portabletent.lua", "components/sleepingbag.lua", "components/finiteuses.lua", "components/portablestructure.lua", "components/deployable.lua", "components/workable.lua", "components/burnable.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "mainfunctions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 宿营帐篷（portabletent）

## 快速判断

- 职责与适用：Walter 的可收放帐篷。建筑态 `portabletent` 就是带耐久的睡袋（`sleepingbag`＋`finiteuses`，10 次），物品态 `portabletent_item` 是「帐篷卷」；两者名字不同，是靠 `ReplacePrefab` 换出来的两个注册。[注册](../../../raw/current/scripts/prefabs/portabletent.lua#L310-L312)、[耐久配置](../../../raw/current/scripts/prefabs/portabletent.lua#L222-L225)
- 优先使用：改次数 → `TUNING.PORTABLE_TENT_USES`（见[典型接入](#改帐篷的次数与单次回复)）；改睡眠回复／干燥／温度 → `sleepingbag` 的 `health_tick`／`hunger_tick`／`dryingrate`／温度回调；查睡袋与耐久的通用语义 → [[reference/components/sleepingbag]]、[[reference/components/finiteuses]]；查草席卷与帐篷的配方关系 → [[reference/prefabs/bedroll]]。
- 重要副作用：**收起是唯一异步转换**——`ChangeToItem` 先移除 sleepingbag／portablestructure／workable、加 `NOCLICK`、播 `disassemble`，等 `animover` 才 `ReplacePrefab` 并把剩余次数写进物品。次数为 0 时帐篷不会弹出物品：播 `destroy`，`animover` 后才移除（`persists=false`）。[收起](../../../raw/current/scripts/prefabs/portabletent.lua#L19-L39)、[耗尽](../../../raw/current/scripts/prefabs/portabletent.lua#L159-L167)
- 修改边界：部署／收回、燃烧与存读档的公共骨架见 [[reference/prefabs/portable-cookpot#便携结构公共工厂]]，本页只写睡眠、耐久与它独有的延迟转换。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `portabletent`（宿营帐篷，建筑态） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → `SetDeploySmartRadius(DEPLOYSPACING.DEFAULT/2)` → `MakeObstaclePhysics(.5)` → 小地图 `portabletent.png` → `tent`／`portabletent`／`structure` 标签 → bank＝build `tent_walter`、播 `idle` → `SetPristine` → 主模拟：portablestructure→inspectable→lootdropper→workable(HAMMER×4)→sleepingbag→finiteuses→`MakeHauntableWork`→`MakeLargeBurnable(inst, nil, nil, true)`＋`MakeMediumPropagator`→OnSave/OnLoad | 无容器、无皮肤；`sleep_anim = "sleep_loop"`；[工厂](../../../raw/current/scripts/prefabs/portabletent.lua#L169-L238) |
| `portabletent_item`（帐篷卷，背包／部署态） | `itemfn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → 同 bank／build、播 `idle_item` → `portableitem` 标签 → `MakeInventoryFloatable(nil, 0.05, 0.7)` → `SetPristine` → 主模拟：finiteuses（`OnFinished` 同样走销毁序列：播 `destroy`、`animover` 后移除）→inspectable、inventoryitem、deployable（**没有 restrictedtag**＋`ondeploy`）、hauntable、`MakeMediumBurnable`＋`MakeSmallPropagator` | 注册在第三行；[物品工厂](../../../raw/current/scripts/prefabs/portabletent.lua#L263-L308)、[部署回调](../../../raw/current/scripts/prefabs/portabletent.lua#L244-L261) |
| `portabletent_item_placer` | `MakePlacer("portabletent_item_placer", "tent_walter", "tent_walter", "idle")` | 放置预览，不是物品；[注册行](../../../raw/current/scripts/prefabs/portabletent.lua#L310-L312) |

名称：`STRINGS.NAMES.PORTABLETENT`＝宿营帐篷，`PORTABLETENT_ITEM`＝帐篷卷——**两个注册名字不同**，不是同名的两形态（[po](../../../raw/current/scripts/languages/chinese_s.po#L350004-L350012)）。没有皮肤。

配方：`bedroll_straw` 1＋`twigs` 4＋`rope` 2，`TECH.SCIENCE_ONE`，`builder_tag = "pinetreepioneer"`——制作限 Walter；但部署用的 `restrictedtag` 被注释掉，**任何人拿到帐篷卷都能部署**（[recipes.lua](../../../raw/current/scripts/recipes.lua#L213-L213)、[部署注释](../../../raw/current/scripts/prefabs/portabletent.lua#L297-L299)）。

## 与共用工厂的差异

- **只有它用 `ReplacePrefab`**：其余四件是 `SpawnPrefab` 后 `Remove`；`ReplacePrefab` 只做「同位重生＋删旧对象」，组件数值不跟着走，所以帐篷要手动 `SetUses`（[ReplacePrefab](../../../raw/current/scripts/mainfunctions.lua#L439-L448)、[搬次数](../../../raw/current/scripts/prefabs/portabletent.lua#L19-L27)）。
- **转换是延迟的**：`ChangeToItem` 先移除三个组件再播收起动画，`OnAnimOver` 还要确认当前动画确实是 `disassemble` 且已播完才替换；这段窗口内帐篷不能锤也不能拆（workable 已移除）。[收起](../../../raw/current/scripts/prefabs/portabletent.lua#L29-L39)
- **部署要搬次数**：`OnDeploy` 生成新帐篷后 `SetUses(帐篷卷剩余的 uses)`，再移除物品（[部署](../../../raw/current/scripts/prefabs/portabletent.lua#L244-L261)）。
- **可燃档更高**：建筑用 `MakeLargeBurnable`（默认 30 秒、火苗 4 级）＋中型蔓延器；`OnBurnt` 只做 `DefaultBurntStructureFn` ＋移除 `portablestructure`，**不生成灰**、也不改 `persists`，而且不会摘掉 `workable`——`DefaultBurntStructureFn` 把它的 workleft 重置为 1（同时移除 burnable／sleepingbag），所以烧毁后还能锤、且 1 下即触发（锅／研磨器／香料台那一支被摘掉 `workable`，实际不可达）；锤烧毁的帐篷走 `DropLoot()`（本文件没登记掉落）＋`collapse_big`（wood）FX（[OnBurnt](../../../raw/current/scripts/prefabs/portabletent.lua#L85-L93)、[锤击](../../../raw/current/scripts/prefabs/portabletent.lua#L41-L56)）。
- **部署不限角色**：`deployable.restrictedtag` 那行是注释，配方角色限制不延伸到部署；拆解也不看角色，只看有没有人在睡。

## 睡眠、耐久与销毁

| 项 | 取值与来源 | 行为与证据 |
|---|---|---|
| 总次数 | `TUNING.PORTABLE_TENT_USES = 10`；建筑与帐篷卷都按它初始化 `max` 与当前 `uses` | [常量](../../../raw/current/scripts/tuning.lua#L2356)、[建筑](../../../raw/current/scripts/prefabs/portabletent.lua#L222-L225)、[物品](../../../raw/current/scripts/prefabs/portabletent.lua#L289-L292) |
| 扣次数时机 | 醒来时 `finiteuses:Use()`（`onwake` 内），不是躺下时 | 一位玩家睡一次扣 1；[醒来](../../../raw/current/scripts/prefabs/portabletent.lua#L135-L144) |
| 单次回复 | `health_tick = SLEEP_HEALTH_PER_TICK * 2`（＝2／tick）、`hunger_tick = SLEEP_HUNGER_PER_TICK`（−1／tick）、`dryingrate` 由 `SLEEP_WETNESS_PER_TICK / SLEEP_TICK_PERIOD` 换算 | 数值归 [[reference/components/sleepingbag]]；[赋值](../../../raw/current/scripts/prefabs/portabletent.lua#L211-L220)、[常量](../../../raw/current/scripts/tuning.lua#L3085-L3094) |
| 温度 | `TemperatureTick` 把睡者温度向 `SLEEP_TARGET_TEMP_TENT`（40）拉，每次 1；本帐篷没设 `is_cooling`，只升温 | [回调](../../../raw/current/scripts/prefabs/portabletent.lua#L146-L157) |
| 被打断 | 锤一下（`OnHit`）把 `sleepingbag.sleeper` 叫醒；帐篷着火时 `OnSleep` 挂的 `onignite` 监听也会叫醒 | 睡眠中的玩家不会跟着帐篷被收走；[打断](../../../raw/current/scripts/prefabs/portabletent.lua#L58-L67)、[着火](../../../raw/current/scripts/prefabs/portabletent.lua#L122-L133) |
| 次数耗尽 | `OnFinished`：停睡眠声、播 `destroy`、`animover` 后 `Remove`，`persists = false` | **不返还帐篷卷**；物品态共用同一函数，0 次的帐篷卷也会自毁（[耗尽](../../../raw/current/scripts/prefabs/portabletent.lua#L159-L167)） |
| 收起／部署 | 建筑→物品搬 `GetUses()`；物品→建筑再 `SetUses()` | 收起动画中保存会读回**建筑**（替换未发生、动画进度不存）；满次数不写 `uses`，旧满次帐篷读档会拿到新上限（[耐久存档](../../../raw/current/scripts/components/finiteuses.lua#L48-L58)） |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：sleepingbag | 挂 `onsleep`／`onwake`／`health_tick`／`hunger_tick`／`dryingrate`／`SetTemperatureTickFn`；`sleep_anim` 驱动睡姿循环与循环声 | 主模拟；睡觉与唤醒由玩家动作触发 | [[reference/components/sleepingbag]]；[装配](../../../raw/current/scripts/prefabs/portabletent.lua#L211-L220) |
| 组件：finiteuses | 10 次；`OnFinished` 播 `destroy`、`animover` 后移除；`OnSave` 只在非满时写 `uses` | 主模拟；物品与建筑各一份 | [[reference/components/finiteuses]]；[装配](../../../raw/current/scripts/prefabs/portabletent.lua#L222-L225)、[存档](../../../raw/current/scripts/components/finiteuses.lua#L48-L58) |
| 组件：portablestructure | `SetOnDismantleFn(OnDismantle)` → 延迟收起；收起时被移除，阻断再次拆解 | 主模拟 | [[reference/components/portablestructure]]；[挂载](../../../raw/current/scripts/prefabs/portabletent.lua#L199-L200) |
| 组件：deployable（物品态） | `ondeploy = OnDeploy`；无 `restrictedtag`；默认地面放置与默认间距 | 主模拟；客户端靠 replica 预览 | [[reference/components/deployable]]；[挂载](../../../raw/current/scripts/prefabs/portabletent.lua#L297-L299) |
| 组件：workable | `HAMMER`、正常 4 下；烧毁时被 `DefaultBurntStructureFn` 重置为 1 下。`onwork` 播 hit 并叫醒睡者，`onfinish` 非烧毁走收起、烧毁走掉落 | 主模拟 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/portabletent.lua#L205-L209) |
| 组件：burnable | 大型可燃（structure=true，默认 30 秒、火苗 4 级）＋中型蔓延器；`OnBurnt` 见上文 | 双端挂载，服务端结算 | [[reference/components/burnable]]；[挂载](../../../raw/current/scripts/prefabs/portabletent.lua#L229-L232) |
| 关联 Prefab：`portabletent_item` | 收起产物；由 `ReplacePrefab` 生成 | 主模拟 | 本页；[替换](../../../raw/current/scripts/prefabs/portabletent.lua#L19-L27) |
| 关联 Prefab：`collapse_big` | 烧毁后锤击的 FX（wood 材质）；`prefabs` 声明表里写的是 `collapse_small` | 主模拟生成 | [声明](../../../raw/current/scripts/prefabs/portabletent.lua#L8-L12)、[使用](../../../raw/current/scripts/prefabs/portabletent.lua#L46-L50) |
| 资源 | `anim/tent_walter.zip`、小地图 `portabletent.png`；睡眠循环声复用通用 `tent_sleep` | 静态声明；压缩包内容未验证 | [资源](../../../raw/current/scripts/prefabs/portabletent.lua#L3-L6) |

## 典型接入

### 改帐篷的次数与单次回复

- 前提与选择：目标文件 `modmain.lua`。**次数改 `TUNING.PORTABLE_TENT_USES`**（建筑与帐篷卷都在构造时读它，新建实例直接拿到新上限）；**单次回复用 PostInit 改 `sleepingbag.health_tick`**（纯运行字段，不参与存档比较）。
- 生效与撤销：`TUNING` 只影响之后构造的实例；存档里**部分使用过**的实例按保存的 `uses` 恢复，而满次数时不写 `uses`（`finiteuses` 只在不等于上限时保存），所以旧档满次帐篷读档会按新上限恢复。`health_tick` 每次构造都重设，停用后新帐篷恢复原值，已存在的帐篷要重新构造才回滚。
- 原版依据：[次数初始化](../../../raw/current/scripts/prefabs/portabletent.lua#L222-L225)、[回复赋值](../../../raw/current/scripts/prefabs/portabletent.lua#L214-L218)、[常量](../../../raw/current/scripts/tuning.lua#L3085-L3094)。

```lua
-- modmain.lua：帐篷 20 次，每次睡眠回血速度改为原版 1.5 倍（2 -> 3 每 tick）
GLOBAL.TUNING.PORTABLE_TENT_USES = 20

AddPrefabPostInit("portabletent", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return -- sleepingbag 只在服务端结算
    end
    if inst.components.sleepingbag ~= nil then
        inst.components.sleepingbag.health_tick = GLOBAL.TUNING.SLEEP_HEALTH_PER_TICK * 3
    end
end)
```

- 调整与验证：`PORTABLE_TENT_USES` 同时作用于建筑初始 `max/uses` 与帐篷卷；部分使用过的存档按保存 `uses` 恢复，满次数（10/10）不写 `uses`，这类旧帐篷读档会拿到 20 次；收起动画中保存则读回建筑。`health_tick` 是「每 tick」值，总回复取决于睡了多久，不是单次固定回血。示例仅做语法检查，未进游戏运行。

## 常见陷阱与限制

- **误区：次数耗尽能回收帐篷卷。** `OnFinished` 只播 `destroy`、把 `persists` 置 false，并等 `animover` 才 `Remove`，没有任何生成物品的分支；0 次的帐篷卷也会同样自毁（[耗尽](../../../raw/current/scripts/prefabs/portabletent.lua#L159-L167)）。
- **误区：收起是瞬时的。** 它要等 `disassemble` 动画播完才替换；这段窗口里 workable／sleepingbag／portablestructure 都已移除，所以既不能锤也不能再拆，也不会中途变成物品（[收起](../../../raw/current/scripts/prefabs/portabletent.lua#L29-L39)）。
- **边界：帐篷着火不等于烧成灰。** 建筑的 `OnBurnt` 不做灰、只做焦架并移除 portablestructure；烧毁后锤击的 `DropLoot()` 也没登记任何掉落（[OnBurnt](../../../raw/current/scripts/prefabs/portabletent.lua#L85-L93)、[锤击](../../../raw/current/scripts/prefabs/portabletent.lua#L46-L50)）。
- **边界：有人在睡时不能右键拆解。** 服务端门禁只看 `sleepingbag:InUse()` 就返回 `INUSE`；锤击则可以打断睡者后继续（[门禁](../../../raw/current/scripts/actions.lua#L4590-L4592)、[打断](../../../raw/current/scripts/prefabs/portabletent.lua#L58-L67)）。
- **边界：配方限 Walter、部署不限。** `restrictedtag` 是注释掉的，所以别的角色拿到帐篷卷也能放；这不代表他们能制作。`prefabs` 声明表写的是 `collapse_small`，实际烧毁锤击用 `collapse_big`——复制时别只抄声明表（[声明](../../../raw/current/scripts/prefabs/portabletent.lua#L8-L12)）。
- **待核验：** 收起动画被打断（例如帐篷被点燃）时的顺序、多人同时睡／收的表现、读档发生在收起窗口内的结果，均未运行验证。

## 验证记录

- 源码审阅：2026-11-16，`steam-buildid:26474873`。实读 `prefabs/portabletent.lua` 全文，核验 sleepingbag／finiteuses 的装配与回调、延迟收起与 `ReplacePrefab` 的次数搬运、部署回填、DISMANTLE 的睡袋门禁、燃烧与锤击分支、`TUNING.PORTABLE_TENT_USES` 与睡眠数值常量、`chinese_s.po` 的两个名称键。
- 未覆盖：`sleepingbag` 的完整睡眠结算（归组件页）、睡眠与收起动画资源内容、多人竞态与读档中间态。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/portable-cookpot#便携结构公共工厂]]（本组部署／收回／燃烧／存读档共用链）
- [[reference/components/sleepingbag]]、[[reference/components/finiteuses]]、[[reference/components/portablestructure]]、[[reference/components/deployable]]
- [[reference/prefabs/bedroll]]（草席卷与帐篷卷的配方关系）、[[reference/prefabs/portable-firepit]]（同为 Walter 的可收放设备）
- [[reference/prefabs/portable-blender]]、[[reference/prefabs/portable-spicer]]、[[reference/prefabs/ashes-and-charcoal]]
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
