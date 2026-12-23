---
title: "slipperyfeet"
created: "2026-10-23"
updated: "2026-12-20"
type: component
summary: "角色跑动或旋转时，按来源、状态和装备标签及防滑砂决定是否累计滑度。达到阈值后发出 feetslipped，由状态机决定是否跌倒。"
aliases: ["slipperyfeet", "角色冰面打滑", "跑步滑倒", "打滑累计", "feetslipped"]
tags: [component, lifecycle, state-machine, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["components/slipperyfeet.lua", "components/slipperyfeettarget.lua", "components/areaaware.lua", "util/sourcemodifierlist.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "prefabs/wx78_possessedbody.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwx78_common.lua", "stategraphs/SGwx78_possessedbody.lua", "entityscript.lua", "components/inventory.lua", "prefabs/hats.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# slipperyfeet

## 快速判断

- 职责与适用：挂在会打滑的角色上；组合海冰瓦片与 [[reference/components/slipperyfeettarget]] 冰面实体来源，在 `running`／`spinning` 且状态和已穿装备都无 `noslip` 时才开启滑度累计。[来源接口](../../../raw/current/scripts/components/slipperyfeet.lua#L92-L101) [状态门禁](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L130)
- 优先使用：造滑面配置 `slipperyfeettarget`；临时打滑效果才对已有宿主配对调用 `StartSlipperySource(src, key)`／`StopSlipperySource(src, key)`。随身防滑复用 [[reference/components/nonslipgritsource]]，不把滑度当移动倍率。[来源实现](../../../raw/current/scripts/components/slipperyfeet.lua#L92-L101) [防滑分支](../../../raw/current/scripts/components/slipperyfeet.lua#L238-L259)
- 重要副作用：`SetCurrent(val)` 在 `val >= threshold` 时立即给宿主发 `feetslipped`，组件本身不切状态、不播放动画；`SGwilson` 的全局事件处理要求 `running` 且状态无 `noslip` 才进入 `slip`，入场停止移动并清零滑度。[阈值事件](../../../raw/current/scripts/components/slipperyfeet.lua#L153-L162) [事件消费者](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2080-L2082) [slip 入场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L24399-L24416)
- 修改边界：原版玩家在服务端构造添加；海冰进出还依赖 `areaaware` 的瓦片事件，自定义生物必须自行提供有效 SG、Transform、Physics 与事件处理，单加组件不产生完整跌倒效果。[玩家端界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2615) [添加](../../../raw/current/scripts/prefabs/player_common.lua#L2828) [瓦片订阅](../../../raw/current/scripts/prefabs/player_common.lua#L2665-L2667)

## 关键接口

| 接口／字段 | 参数或初值 | 条件、作用与证据 |
|---|---|---|
| `StartSlipperySource(src, key?)` | 来源对象或非空名称；可选 key | 布尔来源表登记并启动 `newstate` 监听；多来源为 OR，不叠加强度。[slipperyfeet.lua:92-94](../../../raw/current/scripts/components/slipperyfeet.lua#L92-L94) [布尔合并](../../../raw/current/scripts/util/sourcemodifierlist.lua#L33-L34) |
| `StopSlipperySource(src, key?)` | 原来源与 key；省 key 删除该来源全部键 | 最后一个来源移除才停止状态监听／累计；已有滑度继续衰减，不立即归零。[slipperyfeet.lua:97-101](../../../raw/current/scripts/components/slipperyfeet.lua#L97-L101) [停止累计](../../../raw/current/scripts/components/slipperyfeet.lua#L133-L149) [键语义](../../../raw/current/scripts/util/sourcemodifierlist.lua#L103-L120) |
| `SetCurrent(val)` | 数值；不钳制负数 | 直接写 `slippiness`；正值启动 decay 更新，达阈值立刻发事件；非正值停止 decay。[slipperyfeet.lua:153-162](../../../raw/current/scripts/components/slipperyfeet.lua#L153-L162) |
| `DoDelta(delta)` | 正数增加／非正数减少 | 增加会重置衰减速度；减少会钳制到 0；都经过 `SetCurrent` 的事件判定。[slipperyfeet.lua:166-171](../../../raw/current/scripts/components/slipperyfeet.lua#L166-L171) |
| `threshold`／`decay_accel` | `WILSON_RUN_SPEED * 4`／`WILSON_RUN_SPEED * 2` | 构造初值；阈值单位是累计滑度，不是秒数或速度倍率；衰减加速度使停止跑动后逐渐清零。[初值](../../../raw/current/scripts/components/slipperyfeet.lua#L53-L62) [衰减](../../../raw/current/scripts/components/slipperyfeet.lua#L205-L209) |
| `CalcAccumulatingSpeed()` | 读取宿主 Physics、SG | 普通为 `motor_speed² / WILSON_RUN_SPEED`；旋转有 WX 专用修正，再由更新乘秒数 `dt`、冰面倍率和 `0.7～1.0` 随机系数。[速度曲线](../../../raw/current/scripts/components/slipperyfeet.lua#L175-L180) [实际累计](../../../raw/current/scripts/components/slipperyfeet.lua#L258) |
| `GetSlipperyAndNearbyEnts()` | 返回命中冰面、任意近邻 | 半径 12 查 `slipperyfeettarget` 标签，逐一调用几何判定；首个命中的目标提供倍率，多个冰面不相乘。[查询](../../../raw/current/scripts/components/slipperyfeet.lua#L104-L114) [倍率](../../../raw/current/scripts/components/slipperyfeet.lua#L223-L234) |

### 来源累计与防滑顺序

1. 构造安排零延时初始化；读档若任务未执行就取消并立即初始化，保证在恢复位置后检查海冰。初始化订阅宿主 `on_OCEAN_ICE_tile`；已在海冰上直接启用 `ocean_ice`，否则安排 1 秒近邻慢查。[初始化](../../../raw/current/scripts/components/slipperyfeet.lua#L24-L32) [构造与读档](../../../raw/current/scripts/components/slipperyfeet.lua#L64-L74)
2. 慢查发现冰面或附近候选后切每帧精查 `checkiceentity`；进入实际几何范围才启用 `ice_entity`，离开范围撤销来源，附近无候选才退出精查。任意更新原因启动时会取消慢查，全部原因停止后重新安排慢查。[慢查](../../../raw/current/scripts/components/slipperyfeet.lua#L35-L50) [调度](../../../raw/current/scripts/components/slipperyfeet.lua#L183-L200) [范围撤销](../../../raw/current/scripts/components/slipperyfeet.lua#L223-L234)
3. `ocean_ice` 收到离开瓦片事件后不立即失效：先每帧检查海洋瓦片与视觉陆地重叠，保留冰沿悬伸区域，直到不满足该条件才撤销。[海冰事件](../../../raw/current/scripts/components/slipperyfeet.lua#L7-L20) [冰沿检查](../../../raw/current/scripts/components/slipperyfeet.lua#L213-L219)
4. 首次启动及随后收到 `newstate` 时重判。角色须处于跑动或旋转状态，状态无 `noslip`，且没有带 `noslip` 的已穿装备。`EquipHasTag` 只查装备槽，背包里未穿的物品不算。判定关闭累计时已有滑度继续衰减。[初检与监听](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L151) [装备检查](../../../raw/current/scripts/components/inventory.lua#L384-L390)
5. 已开启累计时先查地面防滑池，再查 `nonslipgrituser`。有池或 user 都跳过新增滑度并衰减旧值；只有 user 且不在池上才把 `dt` 转交砂物品消耗。实现与消耗限制见 [[reference/components/nonslipgrituser]]。[slipperyfeet.lua:238-263](../../../raw/current/scripts/components/slipperyfeet.lua#L238-L263)

## 典型接入

### 给已有玩家增加一种临时打滑来源

- 在目标模组的服务端效果开始／结束回调中取得玩家当前的 `components.slipperyfeet`，使用独有来源名和效果 key 配对增删；来源只允许累计，实际累计仍受跑动／旋转、状态和装备的 `noslip` 门禁，不能保证一启用就跌倒。[来源接口](../../../raw/current/scripts/components/slipperyfeet.lua#L92-L101) [状态判定](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L130)
- 原版玩家已经有组件，通常不重装；死亡变幽灵移除、复活重新添加，所以不要跨此过程缓存旧组件或假定临时来源保存。组件没有 `OnSave`，复活／读档后的模组效果要由自己的持久状态重新接线。[玩家注册](../../../raw/current/scripts/prefabs/player_common.lua#L2828) [幽灵移除](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L642) [复活添加](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L298) [组件读档](../../../raw/current/scripts/components/slipperyfeet.lua#L71-L74)
- 事件响应边界：现成 `SGwilson` 仍只在 `running` 且无 `noslip` 时消费全局事件；该处不再查装备。直接 `SetCurrent(threshold)` 可绕开累计门禁发事件，站立时仍不会因此进入 `slip`。WX 旋转另由状态内事件处理转入 `slip`。[玩家门禁](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2080-L2082) [WX 旋转分支](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L808-L814)

### 原版非普通玩家宿主：WX 附身躯体

`wx78_possessedbody` 服务端构造设置专用 SG，添加 `areaaware` 并订阅海冰瓦片，再添加 `slipperyfeet`。其 SG 消费 `feetslipped`，`slip` 入场同样停移动、清滑度。这是自定义生物接入时的协作参照，不能仅复制 `AddComponent` 一行。[服务端界](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L567-L570) [SG](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L634) [瓦片观察](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L646-L647) [组件](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L661) [事件](../../../raw/current/scripts/stategraphs/SGwx78_possessedbody.lua#L635-L637) [入场](../../../raw/current/scripts/stategraphs/SGwx78_possessedbody.lua#L3405-L3413)

## 常见陷阱与限制

- **区分宿主、装备和状态标签。** 给宿主 `AddTag("noslip")` 不命中本组件检查。`iceskaterhat` 和 `iceskater_wfhat` 在装备槽时均可阻止新累计。组件未直接监听换装，不保证穿上就重判或清零。[判定时点](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L130) [普通款](../../../raw/current/scripts/prefabs/hats.lua#L6928-L6933) [冬季盛宴款](../../../raw/current/scripts/prefabs/hats.lua#L7000-L7004)
- **扫帚不再靠防滑砂来源。** 主模拟 `ConfigureRunState` 的骑乘、搬重物、变身分支仍会加状态标签 `noslip`。轮到滑冰、装备 `flyingbroom`、谨慎行走时，按此顺序选择，三者都会加 `noslip`。`ConfigureWitchBroomFlying` 仍切换地面倍率和谨慎行走，已不再增删 `nonslipgrituser` 来源。[骑乘／重物／变身](../../../raw/current/scripts/stategraphs/SGwilson.lua#L450-L480) [滑冰／扫帚／谨慎](../../../raw/current/scripts/stategraphs/SGwilson.lua#L505-L513) [扫帚切换](../../../raw/current/scripts/stategraphs/SGwilson.lua#L901-L916)
- **实体来源自动清理不等于停止累计：** `SourceModifierList` 在来源实体移除时只重算布尔值，本组件构造没有 dirty callback；这条路径不会调用 `StopSlipperySource`／`Stop_Internal`。临时效果结束须显式配对撤销，不能仅靠来源实体销毁，避免剩余 `started`／accumulate 状态（源码推导，未运行）。[来源表创建](../../../raw/current/scripts/components/slipperyfeet.lua#L53-L56) [自动移除](../../../raw/current/scripts/util/sourcemodifierlist.lua#L84-L91) [显式停止](../../../raw/current/scripts/components/slipperyfeet.lua#L97-L101)
- **阈值不是一次性开关：** 每次 `SetCurrent` 写入达到阈值的正数都会发事件，无独立冷却；原版 SG 入场负责清零。自定义消费者若不清零，后续累计可反复触发。[事件](../../../raw/current/scripts/components/slipperyfeet.lua#L153-L159) [清零](../../../raw/current/scripts/stategraphs/SGwilson.lua#L24407-L24408)
- **没有瓦片观察只检测初始海冰：** 组件自己监听事件但不添加 `areaaware`／订阅 tile；`areaaware:UpdatePosition` 只对已观察瓦片发事件。自定义宿主需仿照上面的 WX 接线，不依赖自身每帧重新读全部瓦片。[事件订阅](../../../raw/current/scripts/components/slipperyfeet.lua#L24-L31) [事件生产](../../../raw/current/scripts/components/areaaware.lua#L62-L67) [观察接口](../../../raw/current/scripts/components/areaaware.lua#L113-L117)
- **移除边界：** 移除组件取消初始化／慢查任务、瓦片与状态监听；框架先停止组件更新。本组件不清理 `nonslipgrituser`，也没有保存滑度或临时来源的 `OnSave`。[组件清理](../../../raw/current/scripts/components/slipperyfeet.lua#L78-L89) [框架停止更新](../../../raw/current/scripts/entityscript.lua#L670-L679)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。启动和 newstate 都检查状态与装备的 noslip，未新增换装监听。滑冰、扫帚、谨慎依次选中并加状态标签。直接写滑度和 SG 接收事件另判。仅静态核对，未实机测试。
### 版本增量复核 26148036（2026-10-25）

- 处理范围：锚点重定位 10 处（SGwilson／player_common／SGwx78_possessedbody 行号迁移，区间文本逐段比对一致）；结论修订：无，仅锚点迁移。
- 依据：全局枢纽 hunk 地图（R-08）＋变更清单命中 stategraphs/SGwilson.lua、prefabs/player_common.lua、prefabs/player_common_extensions.lua、stategraphs/SGwx78_possessedbody.lua、entityscript.lua。

- 源码审阅：2026-10-23，Steam buildid 25643519；完整核验 `slipperyfeet`，定向核验来源表、滑面契约、areaaware 事件生产、玩家幽灵／复活、WX 附身宿主与三个 SG 的事件／清零链；相关证据见上文。未把防滑页的全部历史结论作为本页新核验范围。
- 结构检查：本页 `validate_page.py` 字段、大小与本地链接检查通过；`validate_source_links.py --strict` 源码锚点检查通过。本页无完整 Lua 示例，无语法检查项。
- 游戏运行：未运行；临时来源实体销毁后的残留累计、冰沿边界、不同网络延迟与 WX 旋转效果待实测；不代表全组件或所有宿主已覆盖。

- 2026-10-28 build 26230496：SGwilson ConfigureRunState 加 flyingbroom 判定与 inventory 局部变量，noslip 分支区间微移；判定逻辑未变。
相关：[[reference/components/slipperyfeettarget]]；[[reference/components/nonslipgritsource]]；[[reference/components/nonslipgrituser]]；[[reference/components/locomotor]]。
- 2026-11-01 build 26335394：SGwilson ConfigureRunState 的 careful 分支加 flyingbroom 豁免（组件本体未变）；本页锚点按新版核对（L500-L502 行号不变、内容同位更新）。见 updates/build-26335394 SB-8。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-02）。
