---
title: "singingshellmanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界按活动贝壳钟和冬宴翅铃的登记集合启停玩家接近扫描，最后一个对象注销时移除管理器。"
aliases: ["海螺管理器", "海螺扫描开关", "singingshellmanager"]
tags: [component, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/singingshellmanager.lua", "prefabs/singingshell.lua", "components/singingshelltrigger.lua", "prefabs/singingshell_wintersfeastbug.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# singingshellmanager

## 快速判断

- 职责与适用：服务器（构造断言 mastersim，[断言](../../../raw/current/scripts/components/singingshellmanager.lua#L11)）侧开关：任一海螺进入可触发状态时由海螺 prefab `TheWorld:AddComponent` 挂上（[注册](../../../raw/current/scripts/prefabs/singingshell.lua#L83-L89)），全部失活时自移除（[自移除](../../../raw/current/scripts/components/singingshellmanager.lua#L49-L54)）。
- **判断范围。** 从 `27519578` 起，冬宴翅铃本体 `singingshell_wintersfeastbug` 也会安装并使用这个管理器。管理器存在只能说明扫描管理已启用。要统计海边贝壳钟请按实体的实际注册名筛选，能否发声还要看各自的播放条件。[翅铃登记](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L71-L83)、[播放条件](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L36-L53)、[三种贝壳钟](../../../raw/current/scripts/prefabs/singingshell.lua#L309-L311)
- 重要副作用：挂上即对 `AllPlayers` 调 `singingshelltrigger:StartUpdating()`，并监听 `ms_playerjoined` 补开新玩家扫描（[开启](../../../raw/current/scripts/components/singingshellmanager.lua#L27-L39)、[补开](../../../raw/current/scripts/components/singingshellmanager.lua#L56-L58)）。
- 修改边界：无存档无网络变量，纯会话内开关；`OnRemoveFromEntity` 统一 `StopUpdatingPlayers()`（[清理](../../../raw/current/scripts/components/singingshellmanager.lua#L73-L75)）。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `active_shells` | 表，以实体为键 | 包含已登记的贝壳钟和翅铃。处理注销后若为空，移除管理器。[增减集合](../../../raw/current/scripts/components/singingshellmanager.lua#L45-L54) |
| `players_should_run_update` | `boolean`，恒为 `false` | 字段存在但从未置真（[声明](../../../raw/current/scripts/components/singingshellmanager.lua#L25)），扫描开关实际由 trigger 组件的 updating 状态承担。 |
| `RememberActiveShell(shell)` | 参数实体 | 贝壳钟落地或唤醒时登记，翅铃本体在唤醒时登记。[贝壳钟](../../../raw/current/scripts/prefabs/singingshell.lua#L170-L202)、[翅铃](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L168-L171) |
| `ForgetActiveShell(shell)` | 参数实体 | 注销实体，最后一个注销时直接调用 `RemoveComponent("singingshellmanager")`。[直接入口](../../../raw/current/scripts/components/singingshellmanager.lua#L77-L83)、[移除条件](../../../raw/current/scripts/components/singingshellmanager.lua#L49-L54) |

## 典型接入

### 查询已登记的发声物件

- 世界就绪后在主模拟的回调中读取。以下片段统计已登记物件，包含翅铃。只读查询无需手工添加或删除组件。
- 生效与撤销：海螺入包（`SetOnPutInInventoryFn`）、`onremove`、`OnEntitySleep` 都会注销。翅铃在休眠或 `OnRemoveEntity` 注销（[翅铃](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L168-L171)、[钩子](../../../raw/current/scripts/prefabs/singingshell.lua#L170-L202)）。
- 原版依据：每玩家 `singingshelltrigger` 构造时也检查本组件决定是否立即开扫（[消费](../../../raw/current/scripts/components/singingshelltrigger.lua#L26-L28)）。

```lua
-- 主模拟，只统计当前登记对象
if TheWorld.components.singingshellmanager ~= nil then
    local count = 0
    for _ in pairs(TheWorld.components.singingshellmanager.active_shells) do
        count = count + 1
    end
end
```

- `active_shells` 只保存在服务端。客户端能看到的 `singingshell` 标签同时用于两种宿主，不能独自证明某个实体当前已登记。[贝壳钟标签](../../../raw/current/scripts/prefabs/singingshell.lua#L141)、[翅铃标签](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L124)

## 常见陷阱与限制

- 管理器监听 `singingshell_wake` 和 `singingshell_sleep`。本版 Lua 中精确搜索这两个事件名只命中监听处。两类原版物件都直接调用登记与注销方法，只监听这两个事件会漏掉它们。[事件与直接入口](../../../raw/current/scripts/components/singingshellmanager.lua#L65-L83)、[贝壳](../../../raw/current/scripts/prefabs/singingshell.lua#L83-L95)、[翅铃](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L71-L83)
- 自移除发生在事件/直调路径内，若在遍历 `active_shells` 过程中注销最后一个海螺会立即失效，读侧注意判空。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。登记集合也包含冬宴翅铃。两类原版宿主均走直接登记，集合存在不保证有贝壳钟可响。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，覆盖组件全文、singingshell 注册/注销钩子与 singingshelltrigger 消费点；未运行游戏。
- 结构检查：validate_page.py、validate_source_links.py 与 Lua 语法探针通过。

相关：[singingshelltrigger](singingshelltrigger.md)
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
