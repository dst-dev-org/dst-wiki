---
title: "通用 FX 工厂（fx.lua 注册表）"
created: "2026-10-30"
updated: "2026-12-20"
type: mechanism
summary: "通用动画特效的注册与复用。区分网络代理、本地表现、暂停调度及回收回调，排查 fx_spawned 监听失效和残留状态。"
aliases: ["通用FX工厂", "fx.lua 通用工厂", "MakeFx", "fx_spawned", "通用特效注册", "通用 FX 工厂协议", "fx-table"]
tags: [mechanism, fx, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "entityscript.lua", "update.lua", "scheduler.lua", "util.lua", "prefabs/oceanfishingbobber.lua", "components/playerspawner.lua", "prefabs/world.lua", "components/inspectable.lua", "mainfunctions.lua", "util/pool.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 通用 FX 工厂（fx.lua 注册表）

## 快速判断

- **先看注册名。** `27519578` 的 `fx.lua` 包含 418 个直接定义和 87 个循环生成名，共 505 个。加载器遍历 `require("fx")`，用 `MakeFx` 建立 Prefab，同时按名登记定义。本页适用于这些名称。只给手写 Prefab 加 `FX` 标签不会进入这条复用路径。[直接定义](../../../raw/current/scripts/fx.lua#L51-L59)、[新增护甲命中特效](../../../raw/current/scripts/fx.lua#L3668-L3674)、[循环生成与返回](../../../raw/current/scripts/fx.lua#L3678-L3931)、[加载器](../../../raw/current/scripts/prefabs/fx.lua#L239-L246)
- 优先使用：查"某通用特效如何生成／如何借用或新增动画特效"读本页；查具体特效（水花、烟团、树叶、蒸汽、生成烟雾等）选对应同族页：[[reference/prefabs/splash|splash 族]]、[[reference/prefabs/sand_puff|sand_puff 族]]、[[reference/prefabs/green_leaves|green_leaves 族]]、[[reference/prefabs/spawn_fx_small|spawn_fx 族]]、[[reference/prefabs/crater_steam_fx1|温泉蒸汽族]]；索引见 [[index/reference/prefabs/fx-table-index|通用表 FX 索引]]。
- **把一次播放和一个实体分开。** `SpawnPrefab` 可取回一个曾供其他特效使用的网络代理。主模拟用普通计时器在约 1 秒后将它送回池。非专服端另取无网络的本地表现，动画结束时通常回池，带 `Follower` 时直接删除。[代理重启](../../../raw/current/scripts/prefabs/fx.lua#L175-L204)、[表现池](../../../raw/current/scripts/prefabs/fx.lua#L44-L83)、[结束分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)
- **迁移监听。** 通用工厂不再向世界推 `fx_spawned`。需要逐次处理本地表现时，在自己控制的定义上使用 `fn(inst, proxy)`，自有状态还要安排清理。专用服务器不执行这段表现逻辑。[旧事件](../../../raw/archive/build-27075228/scripts/prefabs/fx.lua#L107-L119)、[当前回调与返回](../../../raw/current/scripts/prefabs/fx.lua#L159-L173)、[调用条件](../../../raw/current/scripts/prefabs/fx.lua#L178-L187)

## 关键接口

按[登记入口](../../../raw/current/scripts/prefabs/fx.lua#L206-L246)、[代理重启](../../../raw/current/scripts/prefabs/fx.lua#L178-L204)和[本地启动](../../../raw/current/scripts/prefabs/fx.lua#L90-L173)区分各字段的使用对象。

| 接口／配置项 | 签名或数据约束 | 消费者、条件、作用与证据 |
|---|---|---|
| `name` | 注册名 | `Prefab(t.name, fn, assets)` 与按名查表共用此键。两类本地实体均由无参 `CreateEntity()` 创建，不要用表现的 `name` 反推注册名。[注册](../../../raw/current/scripts/prefabs/fx.lua#L236)、[按名查表](../../../raw/current/scripts/prefabs/fx.lua#L243-L246)、[本地构造](../../../raw/current/scripts/prefabs/fx.lua#L44-L83) |
| `bank`／`build`／`anim` | 字符串，`anim` 也可为函数 | 本地实体先 `SetBuild`，再 `SetBankAndPlayAnimation(t.bank, FunctionOrValue(t.anim))`。动画函数无参数，按端求值。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L142)、[FunctionOrValue](../../../raw/current/scripts/util.lua#L1718-L1724) |
| `sound`／`sound2` | 事件名，延时 `sounddelay`／`sounddelay2` 以秒计 | 两类池均自带发声器。延时大于 0 才挂任务，否则在启动时直接播放。回池取消未执行的任务并停止声音。[双路播放](../../../raw/current/scripts/prefabs/fx.lua#L116-L138)、[停止](../../../raw/current/scripts/prefabs/fx.lua#L11-L27) |
| `tint`／`tintalpha` | Vector3 ×RGB；alpha 缺省 1 | `SetMultColour`；只给 `tintalpha` 时按白色乘 alpha。[染色](../../../raw/current/scripts/prefabs/fx.lua#L143-L147) |
| `transform` | Vector3 | 设的是动画缩放 `AnimState:SetScale(t.transform:Get())`。省略时重设为 1，代理的实体缩放另行重置。[动画缩放](../../../raw/current/scripts/prefabs/fx.lua#L148-L152)、[代理复用](../../../raw/current/scripts/prefabs/fx.lua#L248-L259) |
| `autorotate` | 布尔 | 有父级时一次性复制父级旋转，不随父级后续转向更新。[旋转](../../../raw/current/scripts/prefabs/fx.lua#L112-L114) |
| `twofaced`／`eightfaced`／`sixfaced`／`nofaced` | 布尔 | 按此顺序取首个真值重设代理朝向。`nofaced` 显式调用 `SetNoFaced()`，全假则四向。[朝向](../../../raw/current/scripts/prefabs/fx.lua#L189-L199) |
| `update_while_paused` | 布尔 | 为真时本地启动、正延迟音效和延迟回调走静态任务，动画允许暂停时播放。代理 1 秒任务始终走普通时钟。[启动](../../../raw/current/scripts/prefabs/fx.lua#L178-L187)、[动画](../../../raw/current/scripts/prefabs/fx.lua#L140-L142)、[计时](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)、[例](../../../raw/current/scripts/fx.lua#L620-L627) |
| `animqueue` | 布尔 | 监听 `animqueueover` 或默认的 `animover`，两者都交给 `RecycleOrRemove`。[结束监听](../../../raw/current/scripts/prefabs/fx.lua#L159) |
| `bloom` | 布尔 | 本地动画挂 `shaders/anim.ksh` 泛光。[泛光](../../../raw/current/scripts/prefabs/fx.lua#L153-L157) |
| `nameoverride`／`description` | 字符串／函数 | 任一为真就从检视池取表现并写入名称与 `descriptionfn`。描述回调参数为 `(inst, viewer)`。只有基础池在创建表现时加 `FX` 标签。[选择](../../../raw/current/scripts/prefabs/fx.lua#L90-L101)、[回调](../../../raw/current/scripts/components/inspectable.lua#L71-L72)、[构造](../../../raw/current/scripts/prefabs/fx.lua#L44-L83) |
| `build_is_skin`／`renderpath` | 布尔／资产参数 | 皮肤 build 走 DYNAMIC_ANIM 资产声明；renderpath 透传给 ANIM 资产。[资产](../../../raw/current/scripts/prefabs/fx.lua#L206-L217) |
| `fn`／`fntime` | `fn(inst, proxy)`，延迟以秒计 | 第一参数是本地表现，第二参数是网络代理。省略延迟直接调用，填 0 也会排任务。回池会取消尚未执行的回调。长延迟还可能遇到已复用的代理。[调用](../../../raw/current/scripts/prefabs/fx.lua#L161-L170) |
| `onrecyclefn` | `onrecyclefn(inst)` | 本地表现回池时，先取消工厂维护的延时任务，解除两种结束监听并停声，再执行此函数。直接删除分支不经过它。[绑定](../../../raw/current/scripts/prefabs/fx.lua#L103)、[回收顺序](../../../raw/current/scripts/prefabs/fx.lua#L3-L32) |

## 关键流程

| 入口／条件 | 当前步骤与结果 | 后续／中断／清理及证据 |
|---|---|---|
| 主模拟生成 | `SpawnPrefab` 取路径末名、检查皮肤后，先调用 `TrySpawnServerPooledFx(name)`。命中定义则先取共享代理，池空时只把名称传给 `TheSim:SpawnPrefab` | 池路径取得实例时，皮肤和创建者等附加参数不会传入。未取得实例才走普通分支。[分派](../../../raw/current/scripts/mainfunctions.lua#L429-L437)、[取池与回退](../../../raw/current/scripts/prefabs/fx.lua#L248-L262) |
| 新建代理 | 创建 Transform、Network，加 `FX` 和 `nointerpolate`，重启特效，再 `SetPristine`，标记不存档 | 代理无 AnimState。正常创建链执行后置初始化，世界存在时发 `entity_spawned`，载荷是新实体。[构造](../../../raw/current/scripts/prefabs/fx.lua#L219-L233)、[创建链](../../../raw/current/scripts/mainfunctions.lua#L387-L417) |
| 复用代理 | 恢复场景后重设 Prefab 名称、旋转和缩放，再 `RestartFx` | 此路绕开 `SpawnPrefabFromSim`。不能指望每次复用都会执行 `AddPrefabPostInit`、`PrefabPostInitAny` 或触发上述创建事件。[恢复](../../../raw/current/scripts/util/pool.lua#L154-L166)、[重启](../../../raw/current/scripts/prefabs/fx.lua#L248-L259) |
| 非专服执行 `RestartFx` | 以零延迟任务排入 `DoStartLocalFx`，给调用方留出落位时间 | 专服跳过这一步。引擎对远端重用代理的实际时序未做联机验证。[分端](../../../raw/current/scripts/prefabs/fx.lua#L178-L187) |
| `DoStartLocalFx(proxy, t)` | 从对应池取得表现。代理有父级时挂到该父级，用 `SetFromProxy(proxy.GUID)` 取变换，再按需复制父级旋转 | 启动时播放声音和动画、设置色值、缩放及泛光并安排定义回调。[父挂及取位](../../../raw/current/scripts/prefabs/fx.lua#L90-L114)、[播放与回调](../../../raw/current/scripts/prefabs/fx.lua#L116-L173) |
| 本地动画结束 | 带 `Follower` 的表现直接 `Remove`，其余进入所属的 `ClientSleepableEntityPool` | 回池时允许休眠并离场，再取用时禁止休眠。仅设父级不会自动加 `Follower`。[回收](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[休眠开关](../../../raw/current/scripts/util/pool.lua#L196-L214) |
| 主模拟约 1 秒 | 代理经 `EntityPool:Recycle` 离场、解除父级、移出视野 | 离场发送无载荷 `enterlimbo`，不能依赖定时 `onremove`。本地表现的时长另看动画和自定义清理。[计时](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)、[回池](../../../raw/current/scripts/util/pool.lua#L168-L183)、[离场](../../../raw/current/scripts/entityscript.lua#L348-L376) |
| 服务器暂停 | `update_while_paused` 条目的任务在 staticScheduler 上，暂停期间 `StaticUpdate` 仍推进；普通任务在 Update 驱动的 scheduler 上 | 引擎在暂停时仍调用 StaticUpdate（注释注明此时只更新静态部分）。[DoStaticTaskInTime](../../../raw/current/scripts/entityscript.lua#L1533-L1543)、[静态调度](../../../raw/current/scripts/update.lua#L172-L185)、[调度器构造](../../../raw/current/scripts/scheduler.lua#L324-L325) |

## 典型接入

### 生成落点／父挂特效

- 在主模拟生成已加载的条目，立即设置落点或父级。父挂选项与落点式二选一，宿主应有效。
- 代理按自身任务回池。不要保留旧代理，在后续计时器里把它当作同一次播放来删除。
- 原版依据：落点例 [oceanfishingbobber](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L72-L74)；父挂例 [playerspawner](../../../raw/current/scripts/components/playerspawner.lua#L287-L291)。

```lua
local fx = SpawnPrefab("spawn_fx_small")
if fx ~= nil then
    fx.Transform:SetPosition(x, y, z)          -- 落点式，本地表现贴代理位置
-- 或在上面的判空分支中改用 fx.entity:SetParent(host.entity)
end
```

### 阅读原版条目，配对设置与清理

- 下面用独立局部表说明定义形状。它不注册 Prefab，也无需修改原版脚本。原版的注册发生在加载器展开定义表时，加载完成后只在表尾插入数据并不会补建注册名或查找表。[展开时机](../../../raw/current/scripts/prefabs/fx.lua#L239-L246)
- 模组若只需已有表现，优先使用已加载的注册名。新增独立特效请按 [[cookbook/mod-starter|模组入口]] 注册自己的 Prefab 并声明资源，手写 Prefab 的清理也由自身负责。[世界预载例](../../../raw/current/scripts/prefabs/world.lua#L199-L206)
- 原版 `sand_puff_large_front` 隐藏后层，回收时恢复。下例仅示意这对操作。[原版定义](../../../raw/current/scripts/fx.lua#L212-L232)、[循环定义例](../../../raw/current/scripts/fx.lua#L3678-L3686)

```lua
-- 结构示意，省略声音和缩放。
local example = {
    name = "my_fx",
    bank = "sand_puff",
    build = "sand_puff",
    anim = "forage_out",
    fn = function(inst, proxy)
        inst.AnimState:Hide("back")
    end,
    onrecyclefn = function(inst)
        inst.AnimState:Show("back")
    end,
}
```

- 调整与验证：`fn` 的 `inst` 是本地实体（各端各自创建），不要在其中写需要全服一致的状态；服务器权威逻辑应由生成者在自己的模拟里做。

## 常见陷阱与限制

- **额外状态必须成对处理。** 再取出已有表现时，工厂重置朝向、图层、排序、绘制偏移、亮度和海洋混合。它不会通用地清空所有符号覆盖、自建任务和监听。回收钩子中清理自有状态，直接移除路径另行处理。[取出顺序](../../../raw/current/scripts/util/pool.lua#L86-L101)、[复用默认值](../../../raw/current/scripts/prefabs/fx.lua#L34-L42)、[动画参数](../../../raw/current/scripts/prefabs/fx.lua#L140-L157)
- **跟随取决于父级。** 工厂只在启动时调用一次 `SetFromProxy`。表现与代理同挂宿主时可以跟随宿主，未父挂的落点不会仅因代理后来移动而持续更新。定义回调还可能主动脱离父级。[初始父级](../../../raw/current/scripts/prefabs/fx.lua#L105-L114)
- **区分调用侧。** 专服跳过本地启动，因此不能把影响全服的伤害、湿度等逻辑仅放在本地回调中。[专服分支](../../../raw/current/scripts/prefabs/fx.lua#L178-L187)
- **按用途选钩子。** `entity_spawned` 的创建通知无法替代旧的 `fx_spawned`。若只需记录自己的每次生成请求，可在生成者处处理。若需要取本地表现，则用自有定义回调传入的实体，勿把 GUID 当作一次播放的永久标识。[旧推送](../../../raw/archive/build-27075228/scripts/prefabs/fx.lua#L117)、[创建通知](../../../raw/current/scripts/mainfunctions.lua#L409-L417)、[本地回调](../../../raw/current/scripts/prefabs/fx.lua#L161-L173)
- **边界：`anim` 函数是客户端侧求值**：源码注释明确标注；各端可能得到不同动画名，不能当作服务器同步数据。[求值](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)
- **误区：本工厂管理玩法效果**：协议只建表现实体；伤害、照明、湿度等玩法作用一律由生成者或 fn 额外实现，不能从注册名推断。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。通用 FX 共 505 名。代理跨名称复用，原本地事件消失，需按实际路径区分生成钩子、延时和回池清理。仅静态核对，未实机测试。
- 源码审阅：2026-10-30，Steam buildid 26230496。加载器 prefabs/fx.lua 全文、fx.lua 表结构与顶部 helper、G01～G05 全部 36 个条目及代表生成者／消费者核验；静态任务链读到 entityscript／scheduler／update 的调度驱动。未逐条核验其余约 468 个注册条目；各条目动画时长与循环性、晚加入时序未核验。
- 游戏运行：未运行；上表流程为源码审阅结论，未实测暂停边界与多客户端表现。

返回 [[index/reference/mechanisms/index|机制索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
