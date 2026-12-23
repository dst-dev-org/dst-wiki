---
title: "天体祭坛、天体圣殿与天体贡品（moon_altar 家族）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "三种天体设施各用指定部件从天体裂缝组装，完成后都提供天体三级科技。三异种坛成阵会在质心生成神秘能量，请求开启月暴，并开放月亮虹吸器的建造点。"
aliases: ["moon_altar", "moon_altar_astral", "moon_altar_cosmic", "天体祭坛", "天体圣殿", "天体贡品", "组装一半的祭坛", "组装一半的圣殿", "月坛组装", "月坛连线", "三座月坛摆放", "开月暴", "moon_altar_link", "神秘能量", "moon_altar_astral_marker_1", "moon_altar_astral_marker_2"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moon_altar.lua", "prefabs/moon_altar_pieces.lua", "prefabs/moon_fissure.lua", "prefabs/moon_altar_link.lua", "prefabs/moon_device.lua", "prefabs/archive_resonator.lua", "prefabs/alterguardian_phase3dead.lua", "prefabs/forest.lua", "map/maptags.lua", "actions.lua", "components/repairable.lua", "components/workable.lua", "components/builder.lua", "components/moonaltarlinktarget.lua", "components/moonaltarlink.lua", "components/moonstormmanager.lua", "components/moonstorms.lua", "components/worldmeteorshower.lua", "components/clock.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体祭坛、天体圣殿与天体贡品（moon_altar 家族）

## 快速判断

- 职责与适用：这三种可组装设施在天体裂缝起步，组完任何一座即可作天体三级原型机。要启动月暴，另须让三种完成形态通过连线门禁。[原型机挂载](../../../raw/current/scripts/prefabs/moon_altar.lua#L156-L162) · [科技树](../../../raw/current/scripts/tuning.lua#L1306-L1308) · [连线检索](../../../raw/current/scripts/components/moonaltarlinktarget.lua#L32-L65)
- 优先使用：先查[组装与运行](#组装与运行)选择入槽件和补件顺序，再按[三坛连线与月暴](#三坛连线与月暴)检查为什么没有神秘能量或建造点。
- 重要副作用：成功连线后，坛进入锁定外观与锤击回弹。神秘能量清理中心附近部分可工作实体，并在脉冲后请求地表管理器启动月暴、开放月亮虹吸器入口。[回弹](../../../raw/current/scripts/prefabs/moon_altar.lua#L296-L305) · [启动流程](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L27-L92)
- 修改边界：设施是联网实体，组装、科技、掉落及连线由主模拟结算。裂缝会随月相更新自身光层与光环，三种祭坛使用各自工厂的灯光和阶段逻辑。[裂缝月相](../../../raw/current/scripts/prefabs/moon_fissure.lua#L85-L117) · [裂缝监听](../../../raw/current/scripts/prefabs/moon_fissure.lua#L189-L214) · [祭坛工厂](../../../raw/current/scripts/prefabs/moon_altar.lua#L557-L623)

## 注册与构造

公共工厂先建 Transform、AnimState、Light、小地图、SoundEmitter、Network，设 .4 障碍半径、动画库及 `structure` 和 `celestial_station`。主模拟挂检查、掉落、可锤、连线目标和作祟组件，再走各形态初始化。[公共壳体](../../../raw/current/scripts/prefabs/moon_altar.lua#L557-L595) · [主模拟装配](../../../raw/current/scripts/prefabs/moon_altar.lua#L598-L642)

| 注册名／形态 | 构造与接入 | 证据 |
|---|---|---|
| `moon_altar` 天体祭坛 | `moon_altar` 动画库，从第 1 阶段开始，初始锤击工作量 1，完整工作量 3，挂普通补件回调。组完才显示天体祭坛，前两段显示组装一半的祭坛。 | [注册](../../../raw/current/scripts/prefabs/moon_altar.lua#L721-L732) · [初始化](../../../raw/current/scripts/prefabs/moon_altar.lua#L477-L492) · [实显逻辑](../../../raw/current/scripts/prefabs/moon_altar.lua#L329-L344) |
| `moon_altar_astral` 天体圣殿 | `moon_altar_claw` 动画库，从第 1 阶段开始，初始工作量 1，完整工作量 2，挂圣殿补件回调。组完才显示天体圣殿，未完显示组装一半的圣殿。 | [注册](../../../raw/current/scripts/prefabs/moon_altar.lua#L744-L754) · [初始化](../../../raw/current/scripts/prefabs/moon_altar.lua#L512-L530) · [实显逻辑](../../../raw/current/scripts/prefabs/moon_altar.lua#L329-L344) |
| `moon_altar_cosmic` 天体贡品 | `moon_altar_crown` 动画库，完整工作量 3，构造时即装原型机。正常入槽定位后主动检测连线。 | [注册](../../../raw/current/scripts/prefabs/moon_altar.lua#L733-L743) · [初始化](../../../raw/current/scripts/prefabs/moon_altar.lua#L494-L510) · [入槽通知](../../../raw/current/scripts/prefabs/moon_altar.lua#L358-L360) |
| `moon_altar_astral_marker_1`、`moon_altar_astral_marker_2` | 同厂辅助登记，联网且带 `FX`、`NOCLICK` 和星象标记。世界生成的 `Astral_1/2` 分别选择它们，产物为圣殿象征与卫戍。探测仪只有在距匹配标记严格小于 4 单位时才钻探，钻探动画结束才生成对应部件并移除标记。 | [标记构造](../../../raw/current/scripts/prefabs/moon_altar.lua#L650-L671) · [注册](../../../raw/current/scripts/prefabs/moon_altar.lua#L756-L757) · [地图标签](../../../raw/current/scripts/map/maptags.lua#L182-L195) · [钻探结算](../../../raw/current/scripts/prefabs/archive_resonator.lua#L164-L193) |
| `moon_altar_link` 神秘能量 | 跨厂关联登记。由达标的三坛生成的中心实体，有可检查交互及主模拟连线组件。质心、清场、月暴、建造就绪各由对应回调处理。 | [注册](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L236) · [构造](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L138-L187) · [建立链接](../../../raw/current/scripts/components/moonaltarlink.lua#L9-L28) |

三坛和神秘能量的简中键见 [MOON_ALTAR／ASTRAL／ASTRAL_WIP／COSMIC](../../../raw/current/scripts/languages/chinese_s.po#L348535-L348552)、[MOON_ALTAR_WIP](../../../raw/current/scripts/languages/chinese_s.po#L348605-L348607)、[MOON_ALTAR_LINK](../../../raw/current/scripts/languages/chinese_s.po#L348575-L348577)。

## 组装与运行

### 天体祭坛

在天体裂缝嵌入天体祭坛底座（`moon_altar_glass`）生成第 1 阶段，再依次补天体祭坛宝球（`moon_altar_seed`）与天体祭坛雕像（`moon_altar_idol`）。每个成功补件加 1 工作量，消耗该件，再更新阶段和拆解掉落。第 3 阶段才加原型机、移除修理组件并尝试连线。裂缝侧条件与产物见 [[reference/prefabs/moon-island-landmarks#天体裂缝的月相与入槽|天体裂缝的月相与入槽]]。[入槽产品](../../../raw/current/scripts/prefabs/moon_altar_pieces.lua#L226-L236) · [普通祭坛补件](../../../raw/current/scripts/prefabs/moon_altar.lua#L189-L241) · [修理结算](../../../raw/current/scripts/components/repairable.lua#L117-L124) · [消耗到回调](../../../raw/current/scripts/components/repairable.lua#L148-L182)

### 天体圣殿

先在裂缝嵌入天体圣殿象征（`moon_altar_icon`），再补天体圣殿卫戍（`moon_altar_ward`）。第二阶段加原型机、清除用于检查文本的临时名称覆盖，移除补件组件并尝试连线。部件的取得和重物装备入口分别见 [[reference/prefabs/archive-resonator|星象探测仪]]、[[reference/prefabs/moon-altar-pieces|天体祭坛部件]]。[象征绑定](../../../raw/current/scripts/prefabs/moon_altar_pieces.lua#L233-L236) · [阶段与门禁](../../../raw/current/scripts/prefabs/moon_altar.lua#L164-L188) · [卫戍检查](../../../raw/current/scripts/prefabs/moon_altar.lua#L243-L269)

### 天体贡品

未激活天体贡品（`moon_altar_crown`）一次入槽即生成完整贡品。裂缝接受带 `_socket_product` 的相配部件，消耗完成后在裂缝原坐标生成设施、删裂缝并发送 `on_fissure_socket`。贡品利用该事件在落位后查找两种其他已完工坛。[贡品入槽产品](../../../raw/current/scripts/prefabs/moon_altar_pieces.lua#L233-L236) · [裂缝检查与回调](../../../raw/current/scripts/prefabs/moon_fissure.lua#L69-L83) · [贡品的事件注册](../../../raw/current/scripts/prefabs/moon_altar.lua#L494-L509)

### 原型、锤拆与存档

- **入槽与科技。** `REPAIR` 在玩家徒步搬重物时取 BODY 装备，其余路径取动作携带物，实际交由宿主 `repairable` 判件。三座完整设施均挂 `MOON_ALTAR_FULL`。通常由启用的玩家建造器从 4 单位内找到并选用原型机，复制该台的科技树，再由配方判定实际制作资格。[动作取材](../../../raw/current/scripts/actions.lua#L975-L999) · [建造器选台](../../../raw/current/scripts/components/builder.lua#L240-L274) · [半径](../../../raw/current/scripts/tuning.lua#L344) · [学习或制作](../../../raw/current/scripts/components/builder.lua#L1019-L1036)
- **锤拆。** 未锁定的坛耗完工作量会生成普通倒塌表现和天体裂缝，在原地附近分散掉出已经安装的部件。锁定来自 `_force_on` 或已有 link，`onhit` 在末锤结算前加回工作量（按本次工作量向上取整，上限为满值），并出电击表现。击打者有战斗组件且无绝缘时尝试承受电属性攻击。[回调次序](../../../raw/current/scripts/components/workable.lua#L130-L166) · [拆解与回弹](../../../raw/current/scripts/prefabs/moon_altar.lua#L272-L305) · [各阶段掉落](../../../raw/current/scripts/prefabs/moon_altar.lua#L164-L221)
- **流星修正。** 三坛各自在完成时向存在的世界流星雨组件登记 `MOONROCKSHELL_CHANCE`（0.35）额外权重。组件把来源修正加进可疑的岩石（`rock_moon_shell`）抽签，这条条件独立于三坛连线。[祭坛／圣殿登记](../../../raw/current/scripts/prefabs/moon_altar.lua#L176-L205) · [贡品登记](../../../raw/current/scripts/prefabs/moon_altar.lua#L494-L504) · [流星选择](../../../raw/current/scripts/components/worldmeteorshower.lua#L12-L36) · [常量](../../../raw/current/scripts/tuning.lua#L3166)
- **存读。** 祭坛和圣殿保存组装阶段，三形态都存强制点亮标记。读档后仍强制点亮但 25 单位内没有带 `moon_altar_link` 或 `moon_device` 标签的对象时，会清该标记，恢复重新组阵所需的可锤状态。已有连线实体另按追踪的三个存档实体和中心位置校验，失败则清能找到的祭坛标记并移除连线，通过时走[读档恢复分支](#三坛连线与月暴)。[祭坛存读](../../../raw/current/scripts/prefabs/moon_altar.lua#L425-L467) · [读档后检查](../../../raw/current/scripts/prefabs/moon_altar.lua#L532-L546) · [连线重建](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L114-L135)

## 三坛连线与月暴

1. **完成任一种最后入组的坛。** 祭坛到第 3 段、圣殿到第 2 段会在非世界填充时尝试连线，贡品从裂缝入槽事件尝试。连线目标要求各被找到的实体有对应完成阶段且没有现存 link，贡品直接检查 link。检索以发起者为中心 20 单位，各取另外两种，通过首组选中者的组合校验后才创建中心实体。[阶段入口](../../../raw/current/scripts/prefabs/moon_altar.lua#L164-L209) · [贡品入口与资格](../../../raw/current/scripts/prefabs/moon_altar.lua#L358-L360) · [资格函数](../../../raw/current/scripts/prefabs/moon_altar.lua#L400-L410) · [搜索顺序](../../../raw/current/scripts/components/moonaltarlinktarget.lua#L32-L65) · [半径配置](../../../raw/current/scripts/prefabs/moon_altar.lua#L619-L623) · [半径值](../../../raw/current/scripts/tuning.lua#L4083-L4086)
2. **校验间距、角度与中心地块。** 三边均至少 2.5，世界管理器检查两个顶点夹角余弦绝对值不超过 0.975；中心（新建用三点质心，重读用保存位置）需可通行、在地面且不触发防占位标签的 2.5 半径或各对象额外部署间距。各坛收到连接回调用于强制点亮，再把中心实体放到质心。[几何校验](../../../raw/current/scripts/components/moonstormmanager.lua#L891-L942) · [角度函数](../../../raw/current/scripts/components/moonstormmanager.lua#L155-L166) · [间距配置](../../../raw/current/scripts/tuning.lua#L6263-L6265) · [挂回链](../../../raw/current/scripts/components/moonaltarlink.lua#L9-L28) · [祭坛回调](../../../raw/current/scripts/prefabs/moon_altar.lua#L362-L380)
3. **等待新建阵的神秘能量就绪。** 新成阵先清中心 6 单位内通过筛选的可工作实体，起始动画结束后生成 `moonpulse_spawner`，播放 [[reference/prefabs/alterguardian_spintrail_fx#关联机制导航|月脉冲演出]]，再过 5.04 秒推世界的 `ms_startthemoonstorms` 并给中心加 `can_build_moon_device`。地表管理器把昼／昏／夜时段设为 0／0／16，切到满月并锁定月相，同时尝试选择和扩展风暴节点。找不到起始节点会提前退出，建造标签仍由中心回调添加。天体英雄第三阶段遗骸进入后段演出时请求停止，管理器停止风暴、切新月与解锁月相。[清场、脉冲与就绪](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L27-L92) · [装配](../../../raw/current/scripts/prefabs/forest.lua#L704) · [监听](../../../raw/current/scripts/components/moonstormmanager.lua#L265-L271) · [起止回调](../../../raw/current/scripts/components/moonstormmanager.lua#L190-L213) · [节点选择及返回](../../../raw/current/scripts/components/moonstormmanager.lua#L356-L381) · [时钟监听](../../../raw/current/scripts/components/clock.lua#L296-L302) · [停止事件来源](../../../raw/current/scripts/prefabs/alterguardian_phase3dead.lua#L83-L94)
4. **读档恢复已有阵。** 三坛与中心位置通过复验时，填充阶段重连至高位持续动画，跳过新阵清场和起始动画。此时已有活跃风暴则补就绪标签。若检查时尚无风暴，读档生成的中心还会等待世界的 `ms_moonstormwindowover`：事件到来时已有风暴便补标签，仍无风暴则从月脉冲序列重试。世界管理器的默认窗口事件在零延迟任务发出。有风暴档案时，该任务取消，由延迟加载的节点成功加入后发布窗口事件。中心的风暴存在性检查另尝试读 `startmoonstormtask`，管理器恢复任务则写 `startstormtask`，单凭有恢复任务排队不能断定就绪。[读档重连](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L114-L135) · [高位恢复与存在性](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L47-L60)、[填充时建链](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L72-L92) · [读档窗口处理](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L170-L187) · [默认窗口](../../../raw/current/scripts/components/moonstormmanager.lua#L270-L272) · [管理器恢复](../../../raw/current/scripts/components/moonstormmanager.lua#L999-L1012) · [加节点后通知](../../../raw/current/scripts/components/moonstorms.lua#L109-L127)

## 关联机制导航

| 对象 | 本页接入点和相关入口 |
|---|---|
| 连线和世界调度 | [[reference/components/moonaltarlinktarget]]、[[reference/components/moonaltarlink]]、[[reference/components/moonstormmanager]] 说明组件分工；当前形态门禁以本页所引同版宿主和世界代码为准。 |
| 连线表现 | `moon_altar_link_fx_spawner` 由发现其他候选坛的回调生成，继续由 [[reference/prefabs/moon_altar_link_fx|月坛连接光效]] 持有该同厂注册。尝试时的光点先于三角形通过判断。[发现回调](../../../raw/current/scripts/prefabs/moon_altar.lua#L392-L398) · [搜索调用顺序](../../../raw/current/scripts/components/moonaltarlinktarget.lua#L43-L60) · [同厂注册](../../../raw/current/scripts/prefabs/moon_altar.lua#L758) |
| 月脉冲演出 | 开启月暴序列时，连线中心在自身坐标生成 `moonpulse_spawner`，再按延时启动月暴。联网投放体、非专用端的 `moonpulse` 和实际波纹见 [[reference/prefabs/alterguardian_spintrail_fx#关联机制导航|月脉冲演出]]。[序列接线](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L55-L61) |
| 月亮虹吸器 | [[reference/prefabs/moon_device|月亮虹吸器]] 在就绪中心施工并替换 `moon_altar_link`，竣工后的清场把命中的三种坛换回天体裂缝及各自破碎 FX。[替换](../../../raw/current/scripts/prefabs/moon_device.lua#L343-L359) · [受影响坛分支](../../../raw/current/scripts/prefabs/moon_device.lua#L239-L267) · [[reference/prefabs/moon_altar_break|月坛破碎演出]] |
| 零件和探测 | [[reference/prefabs/moon-altar-pieces|祭坛部件]] 持有六种搬运件；星象探测仪把已注册的贡品实体用作抑制螃蟹之王兜底的信号。[祭坛事件登记](../../../raw/current/scripts/prefabs/moon_altar.lua#L633-L638) · [探测选择](../../../raw/current/scripts/prefabs/archive_resonator.lua#L123-L156) |

## 验证记录

- 2026-11-21，Steam build 26474873。复核底座入槽接线，补天体裂缝主体导航。

- 源码审阅：2026-11-21，Steam build `26474873`。核三形态和关联注册、简中实显、裂缝组装、科技与锤拆、读档恢复、星象标记、连线和月暴消费者。
- 未覆盖：地图生成投放穷举、客户端晚加入表现、不同玩家同时补件、战斗抗性倍率及 Mod 重写世界组件后的行为。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-rituals-index|复活、传送与月相]]。
