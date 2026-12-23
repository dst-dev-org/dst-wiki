---
title: 三维距离、平面碰撞与随机选择
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分三维采样和平面命中，核对加权列表的取值区间及木牌随机文本的生成和提交条件。
aliases: [Vec3Util_DistSq, HitBox, weighted_list, getChoice, signgenerator]
tags: [mechanism, data, ui]
dst_build: "steam-buildid:27519578"
sources:
  - vec3util.lua
  - main.lua
  - components/positionalwarp.lua
  - util/hitbox.lua
  - constants.lua
  - math2d.lua
  - stategraphs/SGrocky.lua
  - util/weighted_list.lua
  - prefabswaps.lua
  - signgenerator.lua
  - strings.lua
  - util.lua
  - entityscript.lua
  - writeables.lua
  - widgets/writeablewidget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 三维距离、平面碰撞与随机选择

## 快速判断

- **职责与适用**　需要高度差时看 `Vec3Util_DistSq`，检查朝向相关的地面覆盖时看 `HitBox`，后者用 XZ 平面。[三维公式](../../../../raw/current/scripts/vec3util.lua#L23-L28) · [平面变换](../../../../raw/current/scripts/util/hitbox.lua#L64-L80)
- **优先使用**　候选有不同权重时查 `weighted_list` 的累计区间。木牌词库则用 `GetRandomItem` 按表项抽取。[权重查找](../../../../raw/current/scripts/util/weighted_list.lua#L41-L49) · [词库选择](../../../../raw/current/scripts/signgenerator.lua#L3-L21) · [按项抽取](../../../../raw/current/scripts/util.lua#L259-L277)
- **重要副作用**　`removeChoice` 和 `removeHighest` 移除成功后会改变列表长度与总权重，连续选取时别复用旧总量。[移除路径](../../../../raw/current/scripts/util/weighted_list.lua#L52-L74)
- **修改边界**　形状相交后还要看宿主的目标检查，随机生成题字后还要走界面的确认流程。[状态图门禁](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L134-L150) · [题字确认](../../../../raw/current/scripts/widgets/writeablewidget.lua#L13-L36)

## 关键接口

### 位置采样与局部形状

| 入口 | 参数和结果 | 应用条件 |
|---|---|---|
| `Vec3Util_DistSq` | 两组连续的 `x, y, z` 数值，返回三个轴差值的平方和。`Vec3Util_Dist` 再开方。 | 主脚本加载这些全局函数。[[reference/components/positionalwarp|位置历史采样]] 在有状态图且非 jumping 时，比较新位置和最近缓存的距离平方。严格大于 `update_dist_sq` 还须通过传送许可检查，才推进环形历史并写入坐标。[加载](../../../../raw/current/scripts/main.lua#L210) · [实现](../../../../raw/current/scripts/vec3util.lua#L23-L28) · [采样](../../../../raw/current/scripts/components/positionalwarp.lua#L99-L121) |
| `Vec3Util_Lerp`、`Normalize`、`NormalAndLength`（均有 `Vec3Util_` 前缀） | 插值返回三个分量，公式为各轴 `a + (b-a) × percent`，允许外推。后两者按三维长度相除，最后一个还返回第四值长度。 | 归一化前由调用者排除零向量。两个函数都直接除以长度。[分量与长度平方](../../../../raw/current/scripts/vec3util.lua#L11-L20) · [插值和归一化](../../../../raw/current/scripts/vec3util.lua#L35-L46) |
| `HitBox(owner)` | 局部正 X 向前，正 Z 向左。`AddCircle` 传中心和半径，`AddRectangle` 用两个对角点拆成两个三角形。 | 空盒 `bounds_r` 为负，`Reset` 清形状和缓存，保留 owner 与变换。[构造](../../../../raw/current/scripts/util/hitbox.lua#L1-L17) · [形状和复位](../../../../raw/current/scripts/util/hitbox.lua#L24-L45) |

`SetWorldRot` 接受角度，内部乘 `PI/180`。局部点 `(x,z)` 旋转后的偏移为 `(x cosθ + z sinθ, z cosθ − x sinθ)`，再加盒原点的世界坐标。按图形对象缓存的世界坐标会在位置或朝向改变时失效。非空盒执行 `CollidesWithCircle` 时若有 owner，就先从 owner 的 Transform 刷新位置和朝向。要固定在某个世界位置，可像冲刺段那样创建无 owner 的盒并手动设定位置和角度。[常量](../../../../raw/current/scripts/constants.lua#L14) · [更新与变换](../../../../raw/current/scripts/util/hitbox.lua#L48-L80) · [坐标缓存](../../../../raw/current/scripts/util/hitbox.lua#L83-L110) · [检测分发](../../../../raw/current/scripts/util/hitbox.lua#L113-L138) · [手动放置](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L1190-L1199)

### 加权列表怎样解释传入的数值

构造参数可为 `{候选 → 权重}` 映射，或首项为表且长度大于零的 `{候选, 权重}` 对的数组。前者用 `pairs`，后者用 `ipairs`。需要可复现的区间顺序时选数组。`addChoice(item, weight)` 断言权重大于零，把权重和候选依次追加，总量逐次累加。[构造和累加](../../../../raw/current/scripts/util/weighted_list.lua#L1-L31)

| 方法 | 实际读取与返回 |
|---|---|
| `getChoice(w)` | 从头逐项扣减权重，首次余量小于等于零时返回候选及其**权重所在的奇数下标**。例如依次为 A 权重 3、B 权重 1，传 0 或 3 命中 A，传大于 3 且不超过 4 的值命中 B，超出总量返回 `nil`。[循环和返回值](../../../../raw/current/scripts/util/weighted_list.lua#L41-L49) |
| `removeChoice(w)` | 按同样方法查找，命中的 item 为真值才扣总量、移除二元组。返回候选和被移除的权重。用 `false` 当候选会跳过移除。[真值门](../../../../raw/current/scripts/util/weighted_list.lua#L52-L61) |
| `removeHighest()` | 比较采用严格大于，并列最高时移除当前顺序中第一个，返回候选与权重。[最大值分支](../../../../raw/current/scripts/util/weighted_list.lua#L64-L74) |

## 典型接入

### 判断候选是否通过空间筛选

[[reference/stategraphs/SGrocky|石虾与岩石大师状态图]] 的普通剪击用 `HitBox(inst)` 缓存两圆和两三角形。`DoAOEAttack` 先按搜索范围与标签找候选，排除无效或处于 limbo 的实体、已死者与同盟。把候选位置与物理半径交给 `CollidesWithCircle`，逐圆再逐三角形测试，有一项通过即返回真。圆对圆把相切算入相交。随后还需 `CanTarget` 通过才调用 `DoAttack`。[引入](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L2) · [创建与复用](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L1049-L1063) · [形状遍历](../../../../raw/current/scripts/util/hitbox.lua#L113-L138) · [圆测试接线](../../../../raw/current/scripts/util/hitbox.lua#L153-L156) · [几何判断](../../../../raw/current/scripts/math2d.lua#L202-L214) · [宿主筛选](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L134-L154)

只有传入 `targets` 表时，筛选才会跳过表内已标记的候选，并在通过检测后、调用 `DoAttack` 前把目标写入该表。普通剪击在这个参数位传 `nil`，另传的 `flashtargets` 用于闪光效果，不参与查重。冲刺段及其后续剪击则都传入 `inst.sg.statemem.targets`。[查重与写入顺序](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L134-L150) · [普通剪击](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L1062-L1064) · [闪光与清除](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L77-L95) · [冲刺建表](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L1266-L1271) · [冲刺传参](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L1199) · [后续剪击](../../../../raw/current/scripts/stategraphs/SGrocky.lua#L1348-L1350)

### 在筛选之后抽取候选

`PrefabSwaps.SelectPrefabSwaps` 的加权分支按组建表，只将地点允许的集合下标和权重加入。调用方生成 `math.random() × 当前总权重`，用返回的候选下标取集合并激活。指定覆盖表、classic 或 highly random 走前面的独立分支。排查权重不生效时先查选择分支和地点。[模块绑定](../../../../raw/current/scripts/prefabswaps.lua#L6) · [地点与覆盖表](../../../../raw/current/scripts/prefabswaps.lua#L157-L180) · [选项与抽取](../../../../raw/current/scripts/prefabswaps.lua#L190-L219)

### 木牌题字如何随书写位置变化

1. `homesign`、`arrowsign_post` 和 `arrowsign_panel` 共用编辑配置。打开的编辑界面按中间按钮，调用 `SignGenerator(inst, doer)`，代码里默认文本赋值已注释。[配置与回调](../../../../raw/current/scripts/writeables.lua#L1-L22) · [按 prefab 取配置](../../../../raw/current/scripts/writeables.lua#L76-L80) · [按钮绑定](../../../../raw/current/scripts/widgets/writeablewidget.lua#L142-L143) · [打开检查](../../../../raw/current/scripts/widgets/writeablewidget.lua#L39-L45)
2. 名词取决于书写者 `doer:GetCurrentTileType()`，该查询根据实体位置估算地皮。对应词表不存在时退到 `DEFAULT_NOUNS`。形容词直接抽取，数量修饰和附加语分别在各自随机数小于 0.4 和 0.2 时抽取，按两项有无选取四种格式之一。[地皮入口](../../../../raw/current/scripts/entityscript.lua#L1875-L1883) · [抽词与拼接](../../../../raw/current/scripts/signgenerator.lua#L3-L35) · [格式表](../../../../raw/current/scripts/strings.lua#L17090-L17093)
3. `OverrideText` 设置输入内容并聚焦。确认时去除首尾空白，空文本留在编辑状态，非空且有 `writeable` 副本才调用 `Write`。后续写入者校验见 [[reference/components/writeable|文本提交与保存]]。[替换文本](../../../../raw/current/scripts/widgets/writeablewidget.lua#L255-L257) · [确认分支](../../../../raw/current/scripts/widgets/writeablewidget.lua#L13-L36)

## 常见陷阱与限制

`CollidesWithTriangle` 用点号调用 `self.CollidesWithTestFns`，没有显式传入盒对象。按当前定义，第一个测试函数会占据 `self` 的位置，与函数体访问 `self.bounds_r` 的要求不符。检索本版 scripts 下全部 Lua 的 `CollidesWithTriangle` 只命中定义，不能凭与圆检测相似的方法名推定可用。上述状态图走的是冒号调用的圆检测。[调用差异](../../../../raw/current/scripts/util/hitbox.lua#L153-L162) · [首参用途](../../../../raw/current/scripts/util/hitbox.lua#L113-L119)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的距离采样、形状变换与圆检测、加权区间、替换选择入口和木牌文本编辑。
- 未覆盖所有几何退化情形、随机数实际分布、引擎搜索结果和题字网络往返。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
