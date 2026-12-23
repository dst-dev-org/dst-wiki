---
title: "羽毛笔与小木牌（featherpencil／minisign）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "书写链主章节：羽毛笔（drawingtool）把附近物品的库存图样画到小木牌（drawable）上并消耗一支；小木牌三注册（种下体／未画牌／已画牌）经部署与挖掘流转、按图样存读档。写字招牌（writeable）是另一条链，不属于本页注册。"
aliases: ["featherpencil", "minisign", "minisign_item", "minisign_drawn", "minisign_item_placer", "minisign_drawn_placer", "羽毛笔", "小木牌", "迷你标牌", "画牌", "已画木牌", "标牌", "书写", "绘制", "minisign_advent", "minisign_advent_drawn", "minisign_advent_item", "节庆小木牌", "minisign_cawnival", "minisign_cawnival_drawn", "minisign_cawnival_item", "minisign_fantasy", "minisign_fantasy_drawn", "minisign_fantasy_item", "minisign_ornate", "minisign_ornate_drawn", "minisign_ornate_item", "minisign_picketbrown", "minisign_picketbrown_drawn", "minisign_picketbrown_item", "minisign_pickettan", "minisign_pickettan_drawn", "minisign_pickettan_item", "minisign_picketwhite", "minisign_picketwhite_drawn", "minisign_picketwhite_item"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/featherpencil.lua", "prefabs/minisign.lua", "components/drawingtool.lua", "components/drawable.lua", "components/snowmandecor.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "standardcomponents.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/inventoryitem_replica.lua", "components/playercontroller.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 羽毛笔与小木牌（featherpencil／minisign）

## 快速判断

- 职责与适用：羽毛笔（`featherpencil`）是画图工具，把半径内物品的库存图样画到小木牌（`minisign` 族）等 `drawable` 目标上；小木牌可在"物品 ↔ 种下体"间流转并保留图样。组件协议细节见 [[reference/components/drawingtool]]、[[reference/components/drawable]]；文字招牌（homesign 等）走 `writeable`，与本页是两条链。
- 优先使用：自定义可画目标挂 `drawable`＋`SetOnDrawnFn`（见[典型接入](#自定义可绘制目标)）；换消耗规则改羽毛笔 `OnDrawFn`。
- 重要副作用：画一笔从堆叠消耗一支羽毛笔；种下体画上图样后锁定（不可重画）；点燃中不可画；羽毛笔可装饰雪人、是猫科动物玩具。[锁定](../../../raw/current/scripts/prefabs/minisign.lua#L76-L82)
- 修改边界：图样四字段（image／atlas／bgimage／bgatlas）服务端存读、名字经 `net_string` 同步；`drawable`／`drawingtool` 不在引擎同步白名单，客户端靠 `drawable`／`sign` 标签出动作。本页未覆盖 [[reference/prefabs/decor-art-objects|空画框（decor_pictureframe）]] 的相框差异与雪人装饰细节。

## 注册与构造

`minisign.lua` 返回 5 个注册名（[L265-L269](../../../raw/current/scripts/prefabs/minisign.lua#L265-L269)）：

| 注册名 | 中文名 | 构造要点 | 差异与证据 |
|---|---|---|---|
| `featherpencil` | 羽毛笔 | `inventoryitem`＋`stackable` 20＋`drawingtool`（`OnDrawFn` 消耗一支）＋`snowmandecor`＋`fuel`（15）；`cattoy` 标签 | 作祟只弹飞、不点燃；浮水。[fn](../../../raw/current/scripts/prefabs/featherpencil.lua#L10-L56) |
| `minisign` | 小木牌（种下体） | `inspectable`（`getstatus` 未画态）＋`lootdropper`＋`workable`（DIG，1 下）＋`drawable`＋燃烧器；`sign`／`drawable` pristine 标签；`net_string _imagename`＋`displaynamefn`＋`CanMouseThrough` | 作祟为 `MakeHauntableWork`，回调返回 false，不推进挖掘；点燃锁画、熄灭且无图样恢复可画。[fn](../../../raw/current/scripts/prefabs/minisign.lua#L144-L198) |
| `minisign_item` | 小木牌（未画物品） | `stackable` 10＋`deployable`（`DEPLOYSPACING.NONE` 可紧贴）＋`fuel`（45）；部署回调 `ondeploy` | 无 drawable；作祟只弹飞、不点燃。[MakeItem](../../../raw/current/scripts/prefabs/minisign.lua#L200-L263) |
| `minisign_drawn` | {item}木牌（已画物品） | 同 item 但无 `stackable`；`drawable` 出生即 `SetCanDraw(false)`；`OnSave`／`OnLoad`；`displaynamefn`＋`SetPrefabNameOverride("minisign")` | 图样与名字可随物品转移（部署／掉落链见下）。[MakeItem drawn 分支](../../../raw/current/scripts/prefabs/minisign.lua#L214-L238) |
| `minisign_item_placer`／`minisign_drawn_placer` | — | `MakePlacer`（sign_mini／idle） | 部署预览，无额外逻辑。[注册](../../../raw/current/scripts/prefabs/minisign.lua#L268-L269) |

名称核验：羽毛笔 [po:345415-345417](../../../raw/current/scripts/languages/chinese_s.po#L345415-L345417)、小木牌 [po:348250-348252](../../../raw/current/scripts/languages/chinese_s.po#L348250-L348252)（`minisign_item` 同键 [348260-348262](../../../raw/current/scripts/languages/chinese_s.po#L348260-L348262)）、已画牌名 `{item}木牌` 模板 [348255-348257](../../../raw/current/scripts/languages/chinese_s.po#L348255-L348257)。

配方与来源：羽毛笔＝树枝 1＋木炭 1＋黑羽毛 1（科学 1 档，[recipes.lua L409](../../../raw/current/scripts/recipes.lua#L409-L409)）；未画小木牌＝木板 1 → 4 块（科学 1 档，[L669](../../../raw/current/scripts/recipes.lua#L669-L669)）；种下小木牌可拆解返木板 1（[L1663](../../../raw/current/scripts/recipes.lua#L1663)）。已画牌在主世界只由种下体挖掘、已画牌部署转换产出（见下节；Gorge 活动图 `quagmire_kitchen` 另有 minisign／minisign_drawn 布点，[L2234-L2299](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L2234-L2299)、经 [layouts.lua Quagmire_Kitchen](../../../raw/current/scripts/map/layouts.lua#L992-L992) 挂入）。羽毛笔的其他消费：地图卷（featherpencil 1＋莎纸 1，[L817](../../../raw/current/scripts/recipes.lua#L817-L817)）与战歌册等多条配方把它当材料；本页只认领本体。

## 绘制链（主章节）

1. **动作候选**：手持羽毛笔对 `drawable` 目标出 `DRAW`（[componentactions L1143-L1146](../../../raw/current/scripts/componentactions.lua#L1143-L1146)）；动作层要求目标 `drawable:CanDraw()` 为真（[DRAW.fn](../../../raw/current/scripts/actions.lua#L4283-L4296)）。
2. **取图**：`GetImageToDraw` 以目标为中心 1.5 半径搜 `_inventoryitem` 实体（排除 `INLIMBO`／`notdrawable` 与不可见实体、目标自身与工具），返回**遍历到的第一个**合格实体（非按距离排序）；图样名＝`drawimageoverride` 或该实体库存图 `imagename` 或其 prefab 名，背景取 `inv_image_bg`；取不到图样时 `DRAW` 返回 `false, "NOIMAGE"`——不触发写入、不扣笔（[DRAW.fn](../../../raw/current/scripts/actions.lua#L4283-L4296)）。[取图](../../../raw/current/scripts/components/drawingtool.lua#L25-L41)
3. **写入与锁定**：`drawable:OnDrawn` → 小木牌 `OnDrawnFn` 用图样覆盖 `SWAP_SIGN` 符号；目标是种下体（`sign` 标签）时 `SetCanDraw(false)` 锁定、`_imagename` 记来源名（来源带 `drawnameoverride` 用之，否则 `GetBasicDisplayName()`）并播绘制声。注意 `src=nil` **不是清图**——只缺来源名（`_imagename` 置空、不播声），图样照写照锁；只有 `image=nil` 才清图（未燃烧时解锁）。[OnDrawnFn](../../../raw/current/scripts/prefabs/minisign.lua#L67-L93)
4. **消耗**：绘制成功后 `OnDrawFn` 统一调 `stackable:Get():Remove()` 扣一支——羽毛笔恒有 `stackable` 组件，单支时 `Get()` 返回自身移除，没有"未堆叠"替代分支。[OnDrawFn](../../../raw/current/scripts/prefabs/featherpencil.lua#L6-L8)
5. **名字同步**：种下体与已画牌的 `_imagename` 是 `net_string`，客户端 `displaynamefn` 用 `MINISIGN_DRAWN` 模板拼"{item}木牌"，空值回落"小木牌"。[displaynamefn](../../../raw/current/scripts/prefabs/minisign.lua#L117-L121)

原版可画目标只有两族：小木牌与艺术相框（`decor_pictureframe`，[[reference/components/drawable|drawable]] 页）；未画牌物品不能直接画（无 drawable 组件），已画牌物品出生即锁定。

## 部署、挖掘与流转

- **部署**（[ondeploy L28-L41](../../../raw/current/scripts/prefabs/minisign.lua#L28-L41)）：未画牌（有堆叠）→ 生成种下体并从堆叠扣一张，不转图样；已画牌（无堆叠分支）→ 生成种下体并转移 `drawable` 图样与 `_imagename`，然后移除手中牌。
- **挖掘**（[dig_up L43-L53](../../../raw/current/scripts/prefabs/minisign.lua#L43-L53)）：种下体有图样 → 掉出已画牌并写入同一份图样与名字；无图样 → 掉出未画牌；随后移除种下体。挖起与重部署只转移同一份图样（图样继续锁定），不是改图手段——换图样只能另立未画牌重画；这是把图样"收回来"的唯一原版流转（已画牌不可重画、不可擦除）。
- **燃烧**：种下体点燃即 `SetCanDraw(false)`，熄灭且无图样恢复；烧毁走默认 `DefaultBurntFn`——**非海洋落点**原地落灰烬并移除（图样丢失；水上烧毁不保证灰烬，实体仍移除）。已画／未画物品烧毁同走该回调。[onignite／onextinguish](../../../raw/current/scripts/prefabs/minisign.lua#L55-L65)、[DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L27-L44)
- **存读档**：种下体与已画牌的 `drawable.OnSave` 存 image／atlas／bgimage／bgatlas 四字段；`OnSave` 另存 `_imagename`（仅当与图样默认名不同）；读档时 `drawable.OnLoad` 以 `src=nil` 重放，名字缺省回落到 `STRINGS.NAMES[图样大写名]`（B08-#5 读档顺序：组件先回放图样，宿主 `OnLoad` 再补名字）。[OnSave／OnLoad](../../../raw/current/scripts/prefabs/minisign.lua#L123-L142)、[drawable 存读](../../../raw/current/scripts/components/drawable.lua#L83-L96)

### 小木牌皮肤

七套各有三个注册。下表每个前缀本身是 `minisign` 种下体的皮肤，末尾加 `_drawn` 是 `minisign_drawn` 已画物品的皮肤，末尾加 `_item` 是 `minisign_item` 未画物品的皮肤。后两者以该前缀为 `build_name_override`，与种下体共用 build。[宿主列表](../../../raw/current/scripts/prefabskins.lua#L1304-L1333) [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L404635-L404737)

| 种下体皮肤名 | 同套简中名 | 三态的动画 bank |
|---|---|---|
| `minisign_advent` | 节庆小木牌 | 三态均传 `sign_mini_advent`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8457-L8487) |
| `minisign_cawnival`、`minisign_fantasy`、`minisign_ornate` | 鸦年华路牌、魔幻路牌、图书馆标牌 | 分别传 `sign_mini_cawnival`、`sign_mini_fantasy`、`sign_mini_ornate`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8489-L8592) |
| `minisign_picketbrown`、`minisign_pickettan`、`minisign_picketwhite` | 胡桃路牌、灰白路牌、白色路牌 | 转发 `skin_custom`，有值才换 bank。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8594-L8697) |

- 两个物品的换肤回调都把共用 build 写入 `linked_skinname`，`ondeploy` 用它和 `skin_id` 生成种下体。种下体只在主模拟或预览中初始化皮肤链接。挖掘时以有没有图样选择 `linked_skinname_drawn` 或 `linked_skinname`，对应同款已画或未画物品。清肤复原 `sign_mini` 的 build 与 bank，清除对应链接字段。[三态回调](../../../raw/current/scripts/prefabskin.lua#L2585-L2629) [部署与挖掘](../../../raw/current/scripts/prefabs/minisign.lua#L28-L53)
- 手持部署预览按基础物品名选择 `minisign_item_placer` 或 `minisign_drawn_placer`，另取物品的 `AnimState:GetSkinBuild()` 作为皮肤参数。[预览注册](../../../raw/current/scripts/prefabs/minisign.lua#L265-L269) [预览命名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369) [控制器](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2917)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`drawingtool` | 羽毛笔取图与写入调用 | 仅羽毛笔；服务端 | [[reference/components/drawingtool]] |
| 组件：`drawable` | 目标侧图样存储、锁定与回调 | minisign 族（item 未画除外）；服务端存读 | [[reference/components/drawable]] |
| 组件：`deployable` | 未画／已画牌落地成种下体 | `DEPLOYSPACING.NONE`；服务端回调 | [ondeploy](../../../raw/current/scripts/prefabs/minisign.lua#L28-L41) |
| 组件：`workable`／`lootdropper` | DIG 1 下收牌并按图样择掉落 | 仅种下体 | [dig_up](../../../raw/current/scripts/prefabs/minisign.lua#L43-L53) |
| 组件：`snowmandecor` | 手持羽毛笔可装饰雪人／大雪球（`DECORATESNOWMAN`，目标须 heavy 且非蜡封） | 仅羽毛笔；两端组件配合 | [候选](../../../raw/current/scripts/componentactions.lua#L1754-L1765)、[动作](../../../raw/current/scripts/actions.lua#L6114-L6118) |
| Replica／同步：`net_string` | `_imagename` 名字广播给客户端取名 | 种下体与已画牌；两端 | [net_string](../../../raw/current/scripts/prefabs/minisign.lua#L166-L166) |
| 对比：`writeable` | 文字招牌（homesign／箭头牌等）写字链；小木牌不挂 writeable | 两端（writeable 在引擎白名单） | [[reference/components/writeable]]；[homesign 挂载](../../../raw/current/scripts/prefabs/homesign.lua#L85-L85) |
| 关联 Prefab：`decor_pictureframe` | drawable 另一原版宿主（相框） | 相框差异见 [[reference/prefabs/decor-art-objects|空画框与展示摆件]] | [宿主清单](../../../raw/current/scripts/prefabs/decor_pictureframe.lua) |
| 关联 Prefab：猫科（`catcoonbrain`） | 羽毛笔 `cattoy` 标签进入玩耍目标表 | 猫脑决策侧 | [PLAY_TAGS](../../../raw/current/scripts/brains/catcoonbrain.lua#L24-L24) |
| 关联 Prefab：`ash` | 牌与笔烧毁产物（非海洋落点才落灰） | DefaultBurntFn | [实现](../../../raw/current/scripts/standardcomponents.lua#L27-L44) |
| 资源：`sign_mini.zip`／`feather_pencil.zip` | 各自独立 build；种下体 `ATLAS_BUILD` 预载库存图集供画图 | 已画牌图样来自目标物品图集 | [minisign assets](../../../raw/current/scripts/prefabs/minisign.lua#L3-L10) |

## 典型接入

### 自定义可绘制目标

- 前提与选择：给自定义实体挂 `drawable` 并在 pristine 声明 `drawable` 标签（省一次运行时加标签）；羽毛笔侧无需改动，`DRAW` 候选即命中。
- 生效与撤销：`OnDrawnFn` 收到 (image, src, atlas, bgimage, bgatlas)；image 为 nil 表示清图，回调要能处理两分支。示例按 minisign 的"画后锁定"行为保留 `sign` 标签分支——目标须前置声明 `sign` 标签（或自行实现目标状态），否则该分支默认落空。

```lua
-- 自定义种下体（服务端分支）：接收羽毛笔画图
inst:AddTag("drawable") -- 放在 SetPristine 之前
inst:AddTag("sign") -- 前置声明：下方"画后锁定"分支依赖此标签
inst._imagename = net_string(inst.GUID, "mything._imagename") -- 名字同步，参照 minisign
-- ismastersim 分支内：
inst:AddComponent("drawable")
inst.components.drawable:SetOnDrawnFn(function(inst, image, src, atlas, bgimage, bgatlas)
    if image ~= nil then
        inst.AnimState:OverrideSymbol("SWAP_IMG", atlas or GetInventoryItemAtlas(image..".tex"), image..".tex")
        if inst:HasTag("sign") then -- 照抄小木牌：画后锁定并记来源名
            inst.components.drawable:SetCanDraw(false)
            inst._imagename:set(src ~= nil and (src.drawnameoverride or src:GetBasicDisplayName()) or "")
        end
    else
        inst.AnimState:ClearOverrideSymbol("SWAP_IMG")
        inst.components.drawable:SetCanDraw(true)
        inst._imagename:set("")
    end
end)
```

- 调整与验证：`GetInventoryItemAtlas` 为原版全局（[OnDrawnFn 原型](../../../raw/current/scripts/prefabs/minisign.lua#L67-L93)）；存读档沿用 `drawable` 自带 OnSave／OnLoad，名字字段仿 [L123-L142](../../../raw/current/scripts/prefabs/minisign.lua#L123-L142)。本示例按源码模式编写、未实际运行验证。

## 常见陷阱与限制

- **误区：小木牌是 writeable 写字牌**：小木牌全族挂 `drawable`（画库存图样），不挂 `writeable`；写文字的是 homesign／箭头牌等招牌（[[reference/components/writeable]]）；写＝文字招牌、画＝小木牌，两条链按源码区分。[组件清单](../../../raw/current/scripts/prefabs/minisign.lua#L174-L185)
- **误区：羽毛笔能画任意纹理**：图样只来自半径 1.5 内某个物品实体的库存图（imagename／prefab 名）＋其图集，且取遍历序第一个而非最近者；不能指定任意贴图。[取图](../../../raw/current/scripts/components/drawingtool.lua#L25-L41)
- **边界：已画不可改**：种下体画后锁定，熄灭仅在"无图样"时恢复可画；已画牌物品出生即锁。原图样改不了、擦不掉，挖起再部署原样保留同一图样，要换图样只能用未画牌另画。[onextinguish](../../../raw/current/scripts/prefabs/minisign.lua#L60-L65)
- **边界：作祟不挖起小木牌**：`MakeHauntableWork` 的空回调返回 false；羽毛笔和未种下的小木牌的回调则弹飞物品并返回 true。[MakeHauntableWork](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[MakeHauntableLaunchAndIgnite](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)
- **边界：烧毁丢图样**：三种实体烧毁都走默认烧毁回调——非海洋落点才落灰烬（水上烧毁不保证灰烬），实体一律移除，图样与名字不保留；要保留只有挖掘流转。[DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L27-L44)
- **边界：未画牌不能先画后放**：`minisign_item` 无 drawable 组件，画图只发生在种下体上；"画好再部署"是通过种下体→挖掘→已画牌→部署的闭环实现。[转换](../../../raw/current/scripts/prefabs/minisign.lua#L28-L53)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。羽毛笔和未种下的小木牌抛飞且回调返回真。种下后改用空回调，作祟不推进挖掘。仅静态核对，未实机测试。
- 整页基线 26474873。Steam build 27075228 定向核对七套木牌的三态注册、译名、链接与挖掘部署。
- 整页基线 Steam build 26474873。2026-11-29 在 Steam build 26797476 定向核对 18 个皮肤的注册、三态宿主、简中键、应用与清理回调，以及挖掘、部署和预览传参。

- 源码审阅：2026-11-12／2026-11-15 复核，Steam buildid 26474873。featherpencil.lua／minisign.lua 全文（minisign.lua 5 注册＋featherpencil 1＝全页 6 注册、MakeItem 双分支、ondeploy／dig_up／燃烧／存读）、drawingtool.lua／drawable.lua／snowmandecor.lua 全文、DRAW／DECORATESNOWMAN 动作与候选、writeable 宿主反查（homesign 等 6 处，排除小木牌）、cattoy 标签消费端、配方 3 行、po 3 键、皮肤对一处；map／scenarios 反查：featherpencil／minisign_item 无布点，minisign／minisign_drawn 在 Gorge 活动图 quagmire_kitchen 布点（主世界无）；src=nil 与 image=nil 分流、图样四字段存读、DefaultBurntFn 落灰门禁（2026-11-15 复核）。未覆盖：decor_pictureframe 相框差异、雪人装饰完整流程、鸦年华皮肤（cawnival）实际显示、`minisign_drawn` 在活动代码中的其他生成点全量反查（快照内仅本文件两处转换）。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[reference/components/drawingtool]]、[[reference/components/drawable]]、[[index/reference/prefabs/index|Prefab 索引]]。
