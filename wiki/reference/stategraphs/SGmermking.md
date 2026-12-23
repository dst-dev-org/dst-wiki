---
title: 鱼人之王状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查鱼人之王由哪些事件进入即位、交易与召卫状态，以及奖励、守卫和贡品外观在哪些帧执行。
aliases: [SGmermking, 鱼人王状态图, 鱼人王交易帧, 鱼人王召卫帧]
tags: [state-machine, lifecycle, event]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mermking.lua, prefabs/corpses_defs.lua, components/mermkingmanager.lua, stategraphs/SGmermking.lua, stategraphs/commonstates.lua, stategraph.lua, entityscript.lua, components/trader.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼人之王状态图

## 快速判断

- 职责与适用：活体鱼人王在主模拟工厂安装 `SGmermking`，图名 `mermking`，入口 `init`。独立 `mermkingcorpse` 数据也使用该图。[工厂](../../../raw/current/scripts/prefabs/mermking.lua#L619-L631)、[初始化](../../../raw/current/scripts/stategraphs/SGmermking.lua#L216-L219)、[尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L885-L888)
- 优先使用：查受礼与守卫额度的门禁见 [[reference/prefabs/mermking|鱼人之王]]；查执行帧看下表。同一次受礼可能先运行宿主回调，图只安排余下动画或延迟逻辑。
- 重要副作用：`trade` 第 22 帧才结算奖励和处理接收的交易品，`call_guards` 第 30 帧才生成守卫。状态事件的时间以进该状态为起点。[交易](../../../raw/current/scripts/stategraphs/SGmermking.lua#L104-L122)、[奖励清理](../../../raw/current/scripts/prefabs/mermking.lua#L194-L197)、[召卫](../../../raw/current/scripts/stategraphs/SGmermking.lua#L125-L148)、[状态时钟](../../../raw/current/scripts/stategraph.lua#L579-L599)
- 修改边界：王的工厂由世界管理器、交易与组件事件驱动，无 Brain 安装。共用 helper 生成 `attack` 状态，但王的动作／事件表未接 `doattack`，也未给 helper 配攻击时间轴。改变王如何回应攻击应查 `attacked` 和 `healthdelta` 及其守卫链。[图事件与动作](../../../raw/current/scripts/stategraphs/SGmermking.lua#L3-L25)、[helper 调用](../../../raw/current/scripts/stategraphs/SGmermking.lua#L179-L195)、[通用攻击态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444)、[宿主接线](../../../raw/current/scripts/prefabs/mermking.lua#L626-L701)

## 关键流程

| 入口／条件 | 状态与执行 | 结果与证据 |
|---|---|---|
| 世界管理器完成候选替换 | 管理器给新王发 `oncreated`，实体监听器先设置饥饿及召卫额度。SG 从缓冲事件进 `oncreated`，进场播放变身后段并生成 `merm_king_splash`。 | 动画完成转 `idle`。实体事件回调和状态图消费各负责一段初始化。[替换及事件](../../../raw/current/scripts/components/mermkingmanager.lua#L123-L132)、[实体初始化](../../../raw/current/scripts/prefabs/mermking.lua#L342-L356)、[事件路由](../../../raw/current/scripts/entityscript.lua#L1312-L1340)、[图入口](../../../raw/current/scripts/stategraphs/SGmermking.lua#L16-L22)、[状态](../../../raw/current/scripts/stategraphs/SGmermking.lua#L85-L101) |
| 接收普通非鱼类食物 | 接收回调进 `eat`，按食物的饥饿收益给 0、1 或 2 段咀嚼循环，再在当前回调直接调用 `eater:Eat(item)`。 | `EAT` 动作表虽然指向 `eat`，图的时间轴只播声音，进食结算来自宿主回调。动画队列完成回 idle。[宿主接入](../../../raw/current/scripts/prefabs/mermking.lua#L228-L248)、[动作表](../../../raw/current/scripts/stategraphs/SGmermking.lua#L3-L5)、[eat 状态](../../../raw/current/scripts/stategraphs/SGmermking.lua#L52-L82) |
| 可交易的鱼或有效节日物品 | trader 先从提供者拆出或转移物品，再调王的 `onaccept`。回调跳 `trade` 并保存物品和赠送者；第 22 帧执行 `TradeItem`。 | 该调用生成奖励，最后清交易字段并移除物品。状态定义没有退出补偿回调，提前切状态的路径不能继续依赖原状态时点发奖。[移交](../../../raw/current/scripts/components/trader.lua#L134-L155)、[状态跳转](../../../raw/current/scripts/prefabs/mermking.lua#L233-L252)、[交易状态定义](../../../raw/current/scripts/stategraphs/SGmermking.lua#L104-L122)、[结算与清理](../../../raw/current/scripts/prefabs/mermking.lua#L107-L197) |
| `healthdelta` 检查通过 | 宿主调用 `inst.sg:PushEvent("call_guards")`，事件先进缓冲，图处理后才进入带 `busy`、`calling_guards` 的 `call_guards`。 | 第 30 帧读当前额度与目标，生成守卫后清额度。宿主的血量、目标与在册守卫门禁是在排队前检查；第 30 帧调用不再执行 `HealthDelta` 的门禁。[宿主门禁](../../../raw/current/scripts/prefabs/mermking.lua#L320-L339)、[入队](../../../raw/current/scripts/stategraph.lua#L392-L399)、[消费](../../../raw/current/scripts/stategraph.lua#L463-L487)、[事件](../../../raw/current/scripts/stategraphs/SGmermking.lua#L20-L22)、[召卫态](../../../raw/current/scripts/stategraphs/SGmermking.lua#L125-L148)、[生成](../../../raw/current/scripts/prefabs/mermking.lua#L406-L438) |
| 接收三叉戟、铥矿皇冠或大理石甲 | 回调先进入 `get_trident`、`get_crown` 或 `get_pauldron`，随即发各自贡品 added 世界事件；外观符号在对应状态第 23 帧覆盖。 | 读档直接按库存重建符号和 added 信号；掉落回调清覆盖并发 removed。定制外观时区分贡品事件和动画表现。[接收](../../../raw/current/scripts/prefabs/mermking.lua#L254-L263)、[外观帧](../../../raw/current/scripts/stategraphs/SGmermking.lua#L197-L214)、[恢复](../../../raw/current/scripts/prefabs/mermking.lua#L517-L531)、[掉落](../../../raw/current/scripts/prefabs/mermking.lua#L457-L471) |
| 交易拒收、受击与死亡 | 拒收由回调直入 `refuse`，第 8 帧播说话声。受击走通用攻击反馈，死亡事件查通用 death 和尸体链。 | 通用死亡状态进场放掉落，实际采用尸体模式时暂存战利品，等死亡动画完成后采用尸体状态。世界管理器仍在王实体移除时清王位。[拒收回调](../../../raw/current/scripts/prefabs/mermking.lua#L266-L277)、[拒收状态](../../../raw/current/scripts/stategraphs/SGmermking.lua#L151-L175)、[事件接线](../../../raw/current/scripts/stategraphs/SGmermking.lua#L10-L25)、[公共死亡态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1466)、[尸体转态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898)、[掉落暂存](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[移除清王位](../../../raw/current/scripts/components/mermkingmanager.lua#L47-L65) |

## 常见陷阱与限制

- 为鱼人王添加自定义交易或召卫强制跳转时，应把入场与发奖／生成分开。状态图换态重设状态计时与时间轴索引，旧状态第 22 或第 30 帧不再继续计到原回调。吞食与贡品 added 已在宿主回调执行，它们各自独立于随后的咀嚼和贡品外观帧。[换态时钟](../../../raw/current/scripts/stategraph.lua#L579-L599)、[宿主接收顺序](../../../raw/current/scripts/prefabs/mermking.lua#L228-L263)、[交易／召卫时间轴](../../../raw/current/scripts/stategraphs/SGmermking.lua#L104-L148)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验图的安装、事件与直接跳转、主要动作时点、普通死亡与尸体交接。
- 未覆盖：动作实机中断顺序、全部尸体后续行为与资源实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
