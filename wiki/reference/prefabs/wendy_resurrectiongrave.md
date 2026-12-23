---
title: "多年生植物祭坛（wendy_resurrectiongrave）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "温蒂技能解锁建造，其他角色也可付生命调谐；已绑定的幽灵可远程复活，结算让祭坛下沉退场。"
aliases: ["wendy_resurrectiongrave", "wendy_resurrectiongraveplacer", "多年生植物祭坛", "温蒂复活祭坛", "温蒂墓碑", "祭坛扣血调谐", "其他角色能用温蒂祭坛吗", "多年生植物祭坛下沉"]
tags: [prefab, building, recipe, actions, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wendy_resurrectiongrave.lua", "languages/chinese_s.po", "recipes.lua", "tuning.lua", "prefabs/skilltree_wendy.lua", "components/builder.lua", "components/attunable.lua", "componentactions.lua", "actions.lua", "components/playercontroller.lua", "prefabs/player_common_extensions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilsonghost.lua", "constants.lua", "simutil.lua", "components/fader.lua", "components/named.lua", "components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 多年生植物祭坛（wendy_resurrectiongrave）

## 快速判断

- **温蒂技能限制建造，其他角色能调谐和复活。** 配方需要技能 `wendy_ghostflower_grave`、幽灵花 10、石砖 1 和生命 40。下地尝试自动绑定建造者，手动调谐则按当前生命门槛重新收费。调谐组件和动作不检查温蒂技能。[配方](../../../raw/current/scripts/recipes.lua#L166)、[调谐扣费](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L49-L63)、[完工绑定](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L93-L115)、[角色分流](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L375-L382)
- **与肉块雕像共用复活调谐槽。** 幽灵从复活按钮回到已绑定来源。温蒂在墓碑状态中播双方幽灵特效，其他角色走普通墓碑复活。实际结算开始时，祭坛立即无碰撞、标为装饰且不再存档，随后下沉消失。[等价映射](../../../raw/current/scripts/constants.lua#L2961-L2962)、[按钮处理](../../../raw/current/scripts/components/playercontroller.lua#L2441-L2449)、[祭坛退场](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L118-L130)

## 注册与构造

| 注册名 | 实际职责 | 同版证据 |
|---|---|---|
| `wendy_resurrectiongrave` | 多年生植物祭坛。全端共用 `wendy_resurrectiongrave` bank/build、小地图图标、`structure` 与 `resurrector`。连接回调按该玩家写共享显示名「{name}的多年生植物祭坛」，同时打开火符号并渐亮蓝光。 | [本体](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L132-L181)、[命名与淡入](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L65-L84)、[注册](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L251)、[两名键](../../../raw/current/scripts/languages/chinese_s.po#L354770-L354777) |
| `wendy_resurrectiongraveplacer` | 施工预览，`idle` 且隐藏 `FIRE`；精确注册名是连写的 `graveplacer`。 | [预览初始化](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L206-L209)、[注册](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L254) |
| `abigail_gravestone_rebirth_fx`、`wendy_gravestone_rebirth_fx` | 温蒂复活状态同时创建两层独立的动画实体。复用已有[[reference/prefabs/wendy_gravestone_rebirth_fx#注册与构造|墓碑复活特效]]，蓝光火符号由祭坛本体切换。 | [两注册](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L252-L253)、[创建点](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3647-L3652) |

## 建造、调谐与回档

- `builder_skill` 是建造资格，技能树中的 `wendy_ghostflower_grave` 定义了入口。正常建造用角色生命原料，预制时已扣则落地不再扣，设施收到 `onbuilt` 后临时移除费用和连接回调，免费尝试绑定建造者，再恢复三个回调。[技能](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L198-L206)、[配方](../../../raw/current/scripts/recipes.lua#L166)、[资格检查](../../../raw/current/scripts/components/builder.lua#L873-L880)、[配方扣款](../../../raw/current/scripts/components/builder.lua#L567-L600)、[预制](../../../raw/current/scripts/components/builder.lua#L1131-L1182)、[落地结算](../../../raw/current/scripts/components/builder.lua#L799-L825)、[完工回调](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L93-L115)
- 手动调谐、等价调谐的替换和按用户 ID 续绑沿用[[reference/prefabs/resurrectionstatue#调谐与远程复活|肉块雕像的公共调谐链]]。祭坛挂类别 `gravestoneresurrector`；它的回调比较向上取整的当前生命，普通角色严格大于 40，`health_as_oldage` 标签用 16 的门槛。成功调用 `DoDelta(-40)`，年龄伤害另走角色重定向。服务端要求非空 `userid`、有 `attuner`、且该设施未绑定当前玩家。可绑不同玩家；更换另一座等价复活建筑只解除该玩家的旧绑定。[费用与类别](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L49-L63)、[组件挂载](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L174-L178)、[费用值和系数](../../../raw/current/scripts/tuning.lua#L2183)、[年龄系数](../../../raw/current/scripts/tuning.lua#L2750)、[动作入口](../../../raw/current/scripts/actions.lua#L4102-L4107)、[组件门禁](../../../raw/current/scripts/components/attunable.lua#L86-L113)、[旧绑定](../../../raw/current/scripts/components/attunable.lua#L20-L30)
- 读档或晚加入的用户以 loading 模式续绑，跳过扣费和普通连接动画，仍执行名字和蓝光更新。祭坛共用一份名字和灯光。先调谐的玩家仍登记时，随后调谐的玩家会改写名字。后者若再绑其他等价复活建筑，旧祭坛的解绑回调会清名、藏 `FIRE` 并渐灭灯光，前者仍然保持调谐。玩家实体离开时走独立的 `onremove`，组件转存其用户 ID 且不触发表现解绑回调。可复活资格查各玩家的调谐记录。[连与解](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L65-L84)、[等价替换](../../../raw/current/scripts/components/attunable.lua#L20-L30)、[离开与续绑](../../../raw/current/scripts/components/attunable.lua#L33-L43)、[逐玩家与表现回调](../../../raw/current/scripts/components/attunable.lua#L105-L134)、[存读](../../../raw/current/scripts/components/attunable.lua#L137-L164)、[命名组件](../../../raw/current/scripts/components/named.lua#L1-L42)

## 复活、下沉与锤拆

1. 幽灵按钮依次尝试普通远程类、祭坛类，主模拟在完成淡出动作后取已调谐实体。实际结算前，目标失效或进入 limbo 会撤回；祭坛有效时移至坐标并触发 `activateresurrection`。温蒂播 `wendy_gravestone_rebirth` 和两层 FX，其他角色播 `gravestone_rebirth` 的出墓表演。两条状态均处理无敌、HUD 和输入恢复。[按钮判定](../../../raw/current/scripts/components/playercontroller.lua#L2441-L2449)、[鬼魂超时结算](../../../raw/current/scripts/stategraphs/SGwilsonghost.lua#L159-L204)、[服务端选源](../../../raw/current/scripts/actions.lua#L4118-L4130)、[失效撤回](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L482-L536)、[角色分流](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L366-L382)、[普通状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3588-L3634)、[温蒂状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3638-L3701)
2. 祭坛本体收到结算事件即移除碰撞、加 `DECOR`、设置 `persists=false`，约 67 帧后播放 `slide`；动画结束开始 4 秒侵蚀，最终移除。这个回调保留了调谐组件到实体移除阶段，退场中的多幽灵竞态未实测。[计时与退场](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L118-L130)、[清理 helper](../../../raw/current/scripts/simutil.lua#L575-L595)、[组件移除清理](../../../raw/current/scripts/components/attunable.lua#L48-L60)
3. 手动拆除的工作量为 4，完成时 `DropLoot` 走配方返料，生成石材显示的大塌陷并移除设施。没有单独的手工掉落表，复活下沉路径不调用锤拆返料。[工作量和监听](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L184-L201)、[锤拆完成](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L34-L47)、[默认配方返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)

## 关联机制导航

| 关系 | 实际接入 | 已有入口或源码 |
|---|---|---|
| `attunable` 与动作 | `gravestoneresurrector` 类、调谐扣费、命名、蓝光、离线续绑。 | [[reference/components/attunable#典型接入]]、[接线](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L174-L178)、[候选](../../../raw/current/scripts/componentactions.lua#L168-L173) |
| `fader`、`named` | `Fade` 以一段 0.75 秒过渡更新光半径和强度；`named` 提供名字覆盖并可恢复通用名。 | [命名和灯光](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L27-L32)、[绑定回调](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L65-L84)、[fader](../../../raw/current/scripts/components/fader.lua#L8-L49)、[named](../../../raw/current/scripts/components/named.lua#L1-L42) |
| `inspectable`、`lootdropper`、`workable` | 主模拟检查、返料及锤拆；锤拆石材大塌陷与温蒂复活两层 FX 各来自不同触发点。 | [组件和事件](../../../raw/current/scripts/prefabs/wendy_resurrectiongrave.lua#L180-L201)、[[reference/prefabs/wendy_gravestone_rebirth_fx]] |
| [[reference/prefabs/resurrectionstatue|肉块雕像]] | 共用远程复活机制，普通雕像结算立即移除，祭坛结算安排下沉。 | [类别映射](../../../raw/current/scripts/constants.lua#L2961-L2962) |

## 验证记录

- 按 Steam build 26474873 静态核对主体与预览、简中名及覆盖、建造/调谐门禁和费用、远程复活、两角色状态、退场与锤拆。未运行游戏，未测多人近同时复活、跨分片、角色皮肤或联机表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-rituals-index|复活、传送与月相]]。
