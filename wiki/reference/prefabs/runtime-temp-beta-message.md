---
title: "测试版报告（temp_beta_msg）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查测试版报告的拾取与检查、裂隙测试文案的读档兼容、版本字段重存变化及已停用的常规投放线索。"
aliases: ["temp_beta_msg", "测试版报告", "Beta Report", "测试击杀计时", "rifts5", "rifts6", "rifts7", "rifts8"]
tags: [prefab, item, lifecycle, data, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/temp_beta_msg.lua", "prefabs/charlie_boss.lua", "prefabs/vault_markers.lua", "prefabs/vault_pillar_guard.lua", "prefabs/wagboss_robot.lua", "prefabs/alterguardian_phase4_lunarrift.lua", "prefabs/vaultroom_defs.lua", "stategraphs/SGcharlie_boss.lua", "components/inspectable.lua", "components/erasablepaper.lua", "standardcomponents.lua", "actions.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 测试版报告（temp_beta_msg）

## 快速判断

- 职责与适用：内部测试用的可拾取报告物品，简中游戏名「测试版报告」。现行工厂使用 `rifts8` 版文案，服务端读档能按旧版字段重建检查文本。[名字](../../../raw/current/scripts/languages/chinese_s.po#L353120-L353122) [物品工厂](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L58-L104) [读档分支](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L33-L55)
- 优先入口：查旧存档或测试物品，先看存取字段和 `SetKillTime`；查女王战斗现在如何结算，见[[reference/prefabs/charlie_boss#死亡掉落与暗影憎恶交接|藏影女王死亡掉落]]。本版源码中查到的女王计时报告和宝库布局字面生成点均在注释内。[女王测试分支](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L782-L855) [宝库布点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L661-L664)
- 重要副作用：从旧数据读出文本之后，实体的 `ver` 仍由当前工厂设为 `rifts8`。若再存再读该实体，读档按新的 `ver` 选文案；`rifts5` 的计时字段会被存回，`rifts6`、`rifts7` 的纯文本分支不还原计时字段。[写档](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L25-L31) [读取分支](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L33-L55) [版本默认值](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L95-L99)

## 注册与构造

| 注册名 | 公共初始化 | 主模拟专属初始化 |
|---|---|---|
| `temp_beta_msg` | `fn` 创建 `Transform`、`AnimState`、`Network`，应用库存物理与 `mapscroll` 的 bank、build、`idle` 动画。`SetPristine` 后非主模拟返回。 | `inventoryitem` 图标改成 `mapscroll`；`inspectable` 写测试文本；挂 `erasablepaper`、`fuel`，用 helper 安装可燃、传播和作祟。默认 `ver = "rifts8"`，配置 `SetKillTime`／`OnSave`／`OnLoad`。物品命名由 Prefab 名对应 `STRINGS.NAMES.TEMP_BETA_MSG`。[资源](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L1-L5) [构造与注册](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L58-L104) [名称规则](../../../raw/current/scripts/entityscript.lua#L840-L844) [名称键](../../../raw/current/scripts/strings.lua#L4501) |

## 创建与存档兼容

同版 Lua 快照有五处带 `--#TEMP_BETA` 标记的 `temp_beta_msg` 依赖声明。[charlie_boss.lua](../../../raw/current/scripts/prefabs/charlie_boss.lua#L21) [vault_markers.lua](../../../raw/current/scripts/prefabs/vault_markers.lua#L26) [vault_pillar_guard.lua](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L38) [wagboss_robot.lua](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L15) [alterguardian_phase4_lunarrift.lua](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L41)

用注册名和 `SetKillTime` 在同版 Lua 快照追查，发现的女王 `SpawnPrefab`／计时调用位于整段被注释的 `death_beta`，宝库房间的 `SpawnPrefab` 也是注释。现行 `death` 仍借用名为 `death_beta` 的动画。已保存在世界实体记录中的报告走 `PopulateWorld` → `SpawnSaveRecord` 按名重建，`SetPersistData` 调用主模拟 `OnLoad`。[女王测试状态](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L782-L855) [宝库投放](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L661-L664) [现行死亡状态](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L857-L869) [世界实体记录](../../../raw/current/scripts/gamelogic.lua#L613-L620) [按名创建](../../../raw/current/scripts/mainfunctions.lua#L464-L466) [恢复数据](../../../raw/current/scripts/mainfunctions.lua#L494-L503) [回调执行](../../../raw/current/scripts/entityscript.lua#L2019-L2021)

| 载入条件 | 主模拟写入检查文本和实例字段 | 证据 |
|---|---|---|
| `ver = "rifts8"` | 有 `killtime` 时取 `math.floor(killtime + 0.5)` 并保留 `boss`，把秒数及 Boss 名插入文案，缺 Boss 注册名时用 `charlie_boss`。无计时字段写 `RIFTS8_BASIC`。 | [计时写入](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L16-L23) [载入](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L35-L39) [时间单位](../../../raw/current/scripts/strings.lua#L19689-L19691) |
| `ver = "rifts7"`／`"rifts6"` | `rifts7` 用守卫名套 `RIFTS7_FMT`，`rifts6` 用 `RIFTS6_BASIC`。 | [旧文案选择](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L41-L44) |
| 有数据且其余版本，含 `rifts5` 或缺 `ver` | 有 `killtime` 时走 `rifts5_SetKillTime`，按有无 `boss` 选起始文案，缺 Boss 注册名时用 `wagboss_robot_possessed`。无计时字段写 `RIFTS5_BASIC_NEW`。 | [格式分支](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L7-L14) [旧版载入](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L33-L50) |
| `data` 缺失 | 检查文本使用 `RIFTS5_BASIC_NEW`。直接工厂初始化则先写 `RIFTS8_BASIC`，两种入口的文本不同。 | [无数据兼容](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L53-L55) [构造默认](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L82-L85) |

## 关联机制导航

| 对象 | 使用条件与消费者 | 证据 |
|---|---|---|
| [[reference/components/inventoryitem]]、[[reference/components/inspectable]] | 主模拟挂拾取物品并写图标名、检查文本。查看动作向 `inspectable:GetDescription` 取结果，环境可见性、幽灵和火情可走组件内的独立分支。报告的计时和版本字段留在主模拟及其存档回调。 | [写入与存取](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L79-L99) [检查实现](../../../raw/current/scripts/components/inspectable.lua#L53-L84) [动作读取](../../../raw/current/scripts/actions.lua#L1268-L1270) |
| [[reference/components/erasablepaper]] | 纸质物品使用默认擦除产物 `papyrus`。擦除先生成并验证产物可入栏，成功后移除报告。 | [挂载](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L85) [默认值与门禁](../../../raw/current/scripts/components/erasablepaper.lua#L12-L17) [生成与消费](../../../raw/current/scripts/components/erasablepaper.lua#L31-L53) |
| `fuel`、`burnable`、`propagator`、`hauntable` | 报告提供 `TUNING.SMALL_FUEL`；燃烧、传播与作祟抛动分别由小型可燃、传播及 `MakeHauntableLaunch` helper 安装。 | [工厂](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L87-L93) [小型可燃](../../../raw/current/scripts/standardcomponents.lua#L166-L172) [传播组件](../../../raw/current/scripts/standardcomponents.lua#L202-L209) [作祟组件](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) |

## 常见陷阱与限制

- `inst.SetKillTime` 安装的是 `rifts8_SetKillTime`。旧数据走 `OnLoad` 中的专用分支，调用当前 setter 会重新写 Boss 名与取整后的计时文本。`ver` 决定后续载入时走哪个文案分支。[当前 setter](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L95-L99) [旧数据回调](../../../raw/current/scripts/prefabs/temp_beta_msg.lua#L33-L55)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。核对注册与名字、主模拟与客户端分界、检查动作、测试版投放线索及存档重建。
- 未覆盖：存量测试地图是否实际含有报告、模组或引擎传入的通用生成调用及运行时显示差异。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
