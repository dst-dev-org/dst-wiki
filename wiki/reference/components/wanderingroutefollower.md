---
title: "wanderingroutefollower"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "未完成的世界级漫游路线跟随组件：登记并插值路线点、周期选取路线，供巡游类实体规划期望位置；原版无任何挂载或读取者。"
aliases: ["漫游路线跟随", "路线插值巡游", "wanderingroutefollower"]
tags: [component, mechanism, lifecycle]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: ["components/wanderingroutefollower.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# wanderingroutefollower

## 快速判断

- 职责与适用：预期职责是让宿主沿登记的闭合路线巡游：`DefineRoute` 登记路线点并按每段间距不超过 8 单位插值（components/wanderingroutefollower.lua:11-12、37-68），`Tick` 在更新累计超过 10 秒时经 `routepickerfn` 选路（lines 11、119-135）。
- 优先使用：无。全库 grep `wanderingroutefollower` 仅命中组件自身文件，无 `AddComponent`、无任何读取者；本页按源码实际状态记录，不是可用接入入口。
- 重要副作用：`InterpolateRoute` 会生成 `purplemooneye` 调试实体标记插值点（lines 64-66）；`Tick` 内含 `print` 调试输出（lines 120、124）。
- 修改边界：仅 mastersim（断言 line 7）；`OnUpdate` 不会被自动启动——构造器没有 `StartUpdatingComponent`，必须由宿主显式驱动（lines 4-25、128-138）；有存读钩子（lines 141-165）。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `DefineRoute(routename, xzpositions)` | `(string, {x,z} 数组)` | 保存路线并立即插值（lines 70-80） |
| `ForgetRoute(routename)` | `(string)` | 删除路线与插值缓存（lines 82-85） |
| `SetCurrentRoute(routename)` | `(string或nil)` | 切换路线并找最近插值点为起点；首次调用时 `routename` 字段为 nil（lines 87-105，字段仅注释声明 line 24） |
| `SetRoutePickerFn(fn)` | `(fn(inst)->routename)` | Tick 时自动选路（lines 107-109、121-123） |
| `GetDesiredPosition()` | `-> x, y, z` | 未完成：无路线时返回当前位置，有路线时硬编码返回 `0, 0, 0` 占位（lines 111-117） |
| `STATES` | `{IDLE=0, FOLLOWING=1}` | 存档时枚举转字符串、载入还原（lines 14-17、147-152、162） |
| `IsValidPointFn` | 内建点过滤函数 | 排除隐形地皮与洞口附近（lines 29-35），当前仅定义未被调用 |
| `OnSave`／`OnLoad` | 存 routes／routename／routeindex／routestate | routes 表整体序列化（lines 141-165） |

## 常见陷阱与限制

- **闭合插值有生成副作用：** `InterpolateRoute` 在末段取 `xzpositions[1]` 回到首点。每段按 `ceil(距离 / 8)` 等分，每个插入点都生成 `purplemooneye`。传入有效路线名和坐标数组，传 nil 会在取数组长度时出错，删除请用 `ForgetRoute`（lines 37-85）。
- **期望位置是占位实现：** `GetDesiredPosition` 在有路线时返回 `0, 0, 0`（lines 111-117），`Tick` 只选路并打印；跟随移动逻辑未实装，接入方拿不到可用航点。
- **不会自行更新：** 无 `StartUpdatingComponent`，`accumulator`（lines 20、128-135）只有在宿主主动调用 `OnUpdate`／`LongUpdate` 时才累计。
- 结论：闭合插值可用，但仍缺少实际航点计算和自动更新。完整巡游需另接 AI／移动逻辑。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。末段已取当前路线首点闭合，插值仍生成标记实体，期望位置和自动更新未补齐。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496。通读 components/wanderingroutefollower.lua 全文（171 行）；全库 grep 确认无挂载者与读取者。未运行游戏。
- 结构检查：validate_page.py / validate_source_links.py 通过（见批级自验）。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
