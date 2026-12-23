---
title: "大树干（watertree_pillar）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "海上布局中的大树干提供树冠范围。符合冲撞强度且冷却到期的船撞会摇落小件、按库存落树果并尝试补藤；树果库存、冲撞时间与蜘蛛茧待补数量会入档。"
aliases: ["watertree_pillar", "oceantree_pillar", "大树干", "大树干撞树", "大树干掉果", "大树干补藤", "大树干避雷"]
tags: [prefab, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/watertree_pillar.lua", "prefabs/oceantree.lua", "prefabs/oceantree_pillar.lua", "prefabs/player_common.lua", "prefabs/oceanvine_cocoon.lua", "components/boatphysics.lua", "components/lightningblocker.lua", "components/timer.lua", "map/layouts.lua", "map/static_layouts/waterlogged1.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 大树干（watertree_pillar）

## 快速判断

- 大树干是海上布局的水面障碍，邻近玩家会进入树冠范围。船撞力度达到门槛且产物冷却已到才安排掉落与补藤。树果库存有独立恢复计时，树冠拦雷另走小件掉落。[障碍](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L406-L425) [玩家范围](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L467-L472) [碰撞](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L238-L264) [雷击流程](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L287-L320)

## 注册与构造

`watertree_pillar` 的简中名为「大树干」。例如 `Waterlogged1` 静态布局放置三株该注册。种植疙瘩树的成长链另生成 `oceantree_pillar`，其简中名为「高出平均值的树干」，形态与催长链见 [[reference/prefabs/coastal-trees-and-roots#注册与构造|海岸树木与树根]]，被摧毁的茧与补茧见 [[reference/prefabs/oceanvine-cocoon#活巢掉落与补巢|海黾巢穴]]。大树干在主模拟构造时父挂水面涟漪与水下根影，移除本体时清理二者，表现注册详见 [[reference/prefabs/oceantree_ripples_short#注册与构造|海树涟漪与根影]]。[大树干注册](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L580-L582) [译名](../../../raw/current/scripts/languages/chinese_s.po#L354665-L354667) [布局映射](../../../raw/current/scripts/map/layouts.lua#L1288) [布局对象](../../../raw/current/scripts/map/static_layouts/waterlogged1.lua#L91-L113) [疙瘩树生成](../../../raw/current/scripts/prefabs/oceantree.lua#L437-L450) [另一树干注册](../../../raw/current/scripts/prefabs/oceantree_pillar.lua#L726-L729) [另一译名](../../../raw/current/scripts/languages/chinese_s.po#L349365-L349367) [父挂](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L509-L518) [清理](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L353-L370)

## 船撞与树果

- **船撞门槛。** 取船速在碰撞法线上的分量绝对值，除以该船 `max_velocity`，加 0.5 后向下取整，再查结果是否大于 0.8。按该公式，归一化比值至少 0.5 即过门槛。合格碰撞会安排船上视角晃动。撞击进入掉落检查时，先向半径 25 内带 `webbed` 的实体发 `activated`，事件不带调查目标。茧未冻结且有 `childspawner` 时，播放受击表现，并按巢内数量安排至多两只调查蜘蛛。随后才检查掉落冷却，第一次触发或距上一次排程至少 1.5 天，才更新冲撞时间并排程掉落及补藤。[船事件载荷](../../../raw/current/scripts/components/boatphysics.lua#L70-L107) [门槛与冷却](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L238-L264) [茧范围](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L51) [激活事件](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L187-L195) [茧监听](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L393) [调查排程](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L112-L129) [冷却常量](../../../raw/current/scripts/tuning.lua#L6357)
- **掉落与回补。** 撞击安排 10–14 次小件抽取，四个等权槽为树枝、草及两份落叶效果。树果库存大于 0 时加一颗 [[reference/prefabs/heavy-items#疙瘩树果撞落沉水计时与长成|疙瘩树果]]。0.5 秒后开始逐件掉落，其后每隔 0.1 秒生成一件，直到队列清空。库存初始为 1，实际掉果时扣 1 并在无现有回补计时的情况下开始计时。每隔 480 秒加 0 到不足 240 秒补 1 颗，库存满 2 时停止续排。[小件表与上限](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L21-L49) [物件生成及扣库存](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L125-L185) [掉落排程](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L252-L260) [库存初始化](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L453-L458) [回补](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L266-L276) [日长](../../../raw/current/scripts/tuning.lua#L19-L20) [回补常量](../../../raw/current/scripts/tuning.lua#L6358-L6359)
- **补藤。** 0.65 秒后在半径 29 内数带 `oceanvine` 标签的实体，每次随机选 4 或 5 作为阈值。数量少于阈值便生成 1–2 条 [[reference/prefabs/oceanvine|苔藓藤条]] 并调用坠落函数。阈值用于决定是否补，单次补入后可超过阈值。[范围定义](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L37-L38) [计数与生成](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L217-L236) [排程](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L252-L259) [范围与藤数常量](../../../raw/current/scripts/tuning.lua#L6353-L6355) [阈值基础](../../../raw/current/scripts/tuning.lua#L6377)

## 树冠、栖息与读档

- **近远与雷击。** `playerprox` 逐玩家登记，范围以内外阈值 28／29 区分。进入加一棵覆盖，离开或移除宿主时扣回，玩家实体收到 `onchangecanopyzone` 后设置树冠标记。拦雷范围 28，命中其回调时独立安排 10–14 次小件抽取，序列存在期间跳过重复雷击。此序列没有树果与补藤步骤。[近远计数](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L37-L72) [近远接线](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L467-L472) [拦雷接线](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L492-L502) [移除清理](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L353-L370) [玩家监听](../../../raw/current/scripts/prefabs/player_common.lua#L2956-L2959) [玩家标记](../../../raw/current/scripts/prefabs/player_common.lua#L2318-L2320) [雷击组件](../../../raw/current/scripts/components/lightningblocker.lua#L25-L37) [雷击掉落](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L287-L320)
- **栖息与补茧。** 主模拟为[[reference/prefabs/grassgator#注册与生成|草鳄鱼]]接 `childspawner`，默认上限 1，按世界设置的开关和周期管理；刷出时从树干周围高处落下。附近茧被摧毁时会向搜索返回的首个 `cocoon_home` 发送事件，收到事件的大树干累计待补数。每次计时到点生成一只新茧并扣一个待补数，尚有待补才续排。白天相位变化另可在萤火虫不足 10 时尝试生成一只。[草鳄鱼参数](../../../raw/current/scripts/tuning.lua#L6347-L6350) [生成位置与下落](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L79-L99) [栖息接线](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L477-L506) [茧摧毁通知](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L219-L237) [待补数与计时](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L197-L214) [累计待补](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L266-L285) [萤火虫条件](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L372-L404)
- **读档。** 本体记录树果库存、上次冲撞结算时间和待补茧数，`timer` 另保存并按剩余时间恢复树果、补茧计时。已排却尚未生成的冲撞与雷击产物没有对应存档字段，拨出的树果直到实际生成才扣库存。[本体存读档](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L322-L351) [计时器存读档](../../../raw/current/scripts/components/timer.lua#L122-L145) [碰撞掉落与扣库存](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L125-L171) [雷击队列](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L287-L320)

## 验证记录

- Steam buildid 26474873 源码核对本体注册和简中名、布局实例、碰撞力度和产物计时、树冠接线，以及树果和茧的存读档。
- 未穷举世界生成和旧档补丁，也未核验不可见的引擎碰撞参数或多人画面效果。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
