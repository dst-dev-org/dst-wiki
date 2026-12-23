---
title: "变身与出生烟（small_puff）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "通用烟团表现：作祟变身抽中后在尝试替换前生成的开场烟，以及猎犬月变、蘑菇树移除、宠物出生等十余处直接落点；条目带 deathpoof 音效。"
aliases: ["small_puff", "变身烟", "出生烟", "小烟团", "扑扑烟"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "standardcomponents.lua", "prefabs/hound.lua", "prefabs/mushtree.lua", "prefabs/lavae_tooth.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 变身与出生烟（small_puff）

## 快速判断

- 职责与适用：通用小烟团表现，单注册；可用于实体变身／更换 prefab 时的开场烟（DoChangePrefab helper），另有月变、移除、出生等十余处直接落点。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L205-L210)
- 优先使用：查"变身烟／出生烟／小烟团"选本页；与变身 prefab 替换的联动实现在 standardcomponents 内部（未导出，见典型接入的实现参照）。
- 重要副作用：本地表现启动时直接播 `dontstarve/common/deathpoof`，回池时停声。[声音](../../../raw/current/scripts/prefabs/fx.lua#L116-L126)、[回收](../../../raw/current/scripts/prefabs/fx.lua#L24-L31)、[条目](../../../raw/current/scripts/fx.lua#L209)
- 修改边界：一次性落点（不父挂）；动画是否重复未核验。[落点](../../../raw/current/scripts/standardcomponents.lua#L1136)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `small_puff` | 通用表代理，非专服端启动本地表现，无 fn | bank=`small_puff`、build=`smoke_puff_small`、anim=`puff`。[条目](../../../raw/current/scripts/fx.lua#L205-L210) |

注册名在简中 .po 无 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 通用表条目，无附加字段 | 单注册 | [[reference/mechanisms/generic-fx-factory]]；[条目](../../../raw/current/scripts/fx.lua#L205-L210) |
| 生成者：作祟变身 | `MakeHauntableChangePrefab(inst, newprefab)` 抽中后调用局部 `DoChangePrefab`，先落烟，再尝试生成新实体。旧的 `chance`、`haunt_value`、`nofx` 参数不再读取 | 主模拟。普通、火焰、寒冰猎犬传候选表，字符串候选按名共享回调 | [替换](../../../raw/current/scripts/standardcomponents.lua#L1133-L1140)、[入口](../../../raw/current/scripts/standardcomponents.lua#L1169-L1201)、[猎犬](../../../raw/current/scripts/prefabs/hound.lua#L588-L591) |
| 生成者：直接落点（代表例） | 猎犬月变在 `data.old.prefab ~= "hound"` 时取当前实体位置。蘑菇树到期且未休眠时出烟。熔岩虫宠物出生时若未禁用，则用零延迟任务取宠物位置 | 主模拟，宠物主动收回在宠物处出烟。宠物丢失转灰烬时，物品无持有容器才在物品处出烟 | [月变](../../../raw/current/scripts/prefabs/hound.lua#L728-L733)、[蘑菇树](../../../raw/current/scripts/prefabs/mushtree.lua#L212-L232)、[宠物](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L14-L47) |
| 资源 | bank=`small_puff`、build=`smoke_puff_small` | 动画时长与循环性未核验 | [条目](../../../raw/current/scripts/fx.lua#L205-L210) |

## 典型接入

### 变身开场烟（实现参照）

- 前提与选择：`DoChangePrefab` 是局部函数。使用作祟入口需传有效名称或非空候选表。下例只演示主模拟同点生成，`x, y, z` 为已有坐标，`newprefab` 要换成已加载的注册名。旧实体移除与状态继承不在示例内。
- 生效与撤销：主模拟约 1 秒后回收烟团代理，本地动画按 `animover` 回池。[代理](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)、[动画](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)
- 原版依据：[DoChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1133-L1140)。

```lua
-- 实现参照（standardcomponents 内部行为）：烟与新实体同点
SpawnPrefab("small_puff").Transform:SetPosition(x, y, z)
local new = SpawnPrefab("newprefab")
if new ~= nil then new.Transform:SetPosition(x, y, z) end
```

- 调整与验证：`DoChangePrefab` 仍能从表中随机选名，仍检查 `nofx`。独立入口已不传该参数，保留透传的是组合入口 `MakeHauntableLaunchOrChangePrefab` 的替换分支。[组合入口](../../../raw/current/scripts/standardcomponents.lua#L1203-L1215)

## 常见陷阱与限制

- **边界：与 dirt_puff 同 build 不同注册**：`smoke_puff_small` 资源同时用于 [[reference/prefabs/dirt_puff|dirt_puff]]（有 FinalOffset 1、无声）；资源相同不代表表现或语义一致，选名按消费者语义走。
- **已出烟不保证替换成功。** 烟团和新实体的生成请求在同一回调中发起。新实体返回 nil 时不转移状态、不隐藏或移除旧实体，作祟回调仍可返回 true。[替换门禁](../../../raw/current/scripts/standardcomponents.lua#L1133-L1166)、[回调返回](../../../raw/current/scripts/standardcomponents.lua#L1174-L1181)
- **边界：动画是否重复未核验**：工厂以 `SetBankAndPlayAnimation` 启动 `puff`，未显式传循环参数。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496。单注册配置、加载器协议、DoChangePrefab helper、hound／mushtree／lavae_tooth 三个代表例核验；全库约 24 文件引用仅列代表例。未覆盖：`smoke_puff_small` 动画资源内容、其余 20+ 调用点逐条审阅、晚加入时序。
- 游戏运行：未运行；烟团视觉未实测。

返回 [[index/reference/prefabs/fx-transition-index|变身、召唤、传送与退场]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

- 2026-12-20 按 Steam buildid 27519578 核对。独立作祟变身入口不再透传 nofx，抽中后先出烟，替换失败也可返回 true。组合入口仍能关烟。月变、蘑菇树和宠物另按各自条件生成。仅静态核对，未实机测试。
