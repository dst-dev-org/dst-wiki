---
title: "singingshelltrigger"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "玩家身上的海螺接近触发器：逐帧扫描范围内的 singingshell，新进入即调其 _activatefn，用三态表防重复触发。"
aliases: ["海螺触发器", "接近触发", "singingshelltrigger"]
tags: [component, callback]
dst_build: "steam-buildid:27519578"
sources: ["components/singingshelltrigger.lua", "components/singingshellmanager.lua", "prefabs/player_common.lua", "prefabs/singingshell.lua", "tuning.lua", "prefabs/singingshell_wintersfeastbug.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# singingshelltrigger

## 快速判断

- 职责与适用：装在玩家身上，每帧找 `trigger_range` 内带 `singingshell` tag 且不在 INLIMBO 的实体，首次进入范围调 `v._activatefn(v, self.inst)`；原版由 player_common 安装（[安装](../../../raw/current/scripts/prefabs/player_common.lua#L2846-L2847)）。
- **接入前提。** 宿主带 `singingshell` 标签并在主模拟提供 `_activatefn`，玩家端的扫描组件须正在更新。贝壳钟和冬宴翅铃都用这条路径。[贝壳接线](../../../raw/current/scripts/prefabs/singingshell.lua#L158-L159)、[翅铃接线](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L124-L135)、[扫描启停](../../../raw/current/scripts/components/singingshellmanager.lua#L27-L39)
- **启停条件。** 构造时仅在世界已有管理器时自启。玩家死亡停更，`respawnfromghost` 会直接尝试重启，不复查管理器。移除组件会摘掉玩家的标签与监听。[事件入口](../../../raw/current/scripts/components/singingshelltrigger.lua#L9-L15)、[构造与清理](../../../raw/current/scripts/components/singingshelltrigger.lua#L23-L42)
- **触发与播放分开。** 扫描先登记重叠，再调目标的回调。回调即使立即返回，该目标仍被视为已进入范围。[重叠更新](../../../raw/current/scripts/components/singingshelltrigger.lua#L58-L75)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `trigger_range` | `number`，默认 4；player_common 覆盖为 `TUNING.SINGINGSHELL_TRIGGER_RANGE`（[默认 4](../../../raw/current/scripts/tuning.lua#L5539)） | 每帧 FindEntities 半径。[字段](../../../raw/current/scripts/components/singingshelltrigger.lua#L20) [覆盖](../../../raw/current/scripts/prefabs/player_common.lua#L2847) |
| `findentitiesfn` | `fn(inst, range) -> entity 列表`，可替换 | 默认按 `singingshell` must、`INLIMBO` cant 过滤。[默认实现](../../../raw/current/scripts/components/singingshelltrigger.lua#L2-L7) [字段](../../../raw/current/scripts/components/singingshelltrigger.lua#L21) |
| `StartUpdating()`／`StopUpdating()` | 幂等 | 切换组件更新并维护 `updating` 标记。[实现](../../../raw/current/scripts/components/singingshelltrigger.lua#L44-L56) |
| `OnUpdate()` | 每轮扫描 | 先把旧 `true` 降为 `false`，清除此前已为 `false` 的项。再遍历命中对象，首次命中先写 `true` 后回调，再次命中只更新标记。[实现](../../../raw/current/scripts/components/singingshelltrigger.lua#L58-L75) |
| `overlapping` | 以实体为键的表 | `true` 表示本轮在场，`false` 等待下轮清除或再次命中，`nil` 视为未登记。自 `27519578` 起贝壳钟已移除出生和离开 limbo 时的预登记。[旧写入](../../../raw/archive/build-27075228/scripts/prefabs/singingshell.lua#L118-L127)、[当前接线](../../../raw/current/scripts/prefabs/singingshell.lua#L158-L172)、[当前生命周期](../../../raw/current/scripts/prefabs/singingshell.lua#L196-L205) |

## 典型接入

### 新乐器／装饰物复用接近触发

- 以下是自定义宿主的主模拟初始化片段，假定实体已有 `SoundEmitter`、对应音效资源已加载，玩家的扫描正在运行。若自定义物件是唯一触发源，还需参照 [[reference/components/singingshellmanager]] 配对登记和注销，否则只加标签可能无人扫描。[翅铃登记](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L71-L83)、[生命周期](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L168-L171)
- 生效与撤销：进入范围首帧触发，持续在场不重复；走出范围后再次进入会再次触发；玩家死亡暂停、复活恢复。
- 原版依据：singingshell 的 PlaySound 挂进 `_activatefn`（[宿主](../../../raw/current/scripts/prefabs/singingshell.lua#L158-L159)）。

```lua
-- 可发声实体 master_postinit 内
inst:AddTag("singingshell")
inst._activatefn = function(shell, trigger)
    shell.SoundEmitter:PlaySound("my_mod/sound/chime")
end
```

- 可通过 `findentitiesfn` 换搜索逻辑。变更半径会改变候选集合和扫描成本，实际耗时需结合实体分布测量。

## 常见陷阱与限制

- `_activatefn` 是约定字段而非组件注册接口：目标实体没定义时 OnUpdate 里 `v._activatefn(v, self.inst)` 直接报错（[调用点](../../../raw/current/scripts/components/singingshelltrigger.lua#L70)），接入方必须保证带 tag 的实体都有该字段。
- **首次进入可能没有声音。** 贝壳钟在 `POPULATING`、已睡、待睡或存活时间为零时跳过播放。扫描已经登记过它，留在范围内通常不会补响。至少一轮未命中后再次进入，才会重新调用。翅铃也有同样的早退条件。[扫描顺序](../../../raw/current/scripts/components/singingshelltrigger.lua#L58-L75)、[贝壳条件](../../../raw/current/scripts/prefabs/singingshell.lua#L50-L64)、[翅铃条件](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L36-L53)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。移除旧落地预登记。扫描先记重叠再回调，首次被静默条件拦住后持续在场不补响。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，覆盖全部接口与 player_common／singingshellmanager／singingshell 消费链、tuning 取值；未运行游戏。
- 结构检查：validate_page.py、validate_source_links.py 与 Lua 语法探针通过。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
