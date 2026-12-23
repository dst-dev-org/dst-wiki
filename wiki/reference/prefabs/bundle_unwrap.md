---
title: "开包特效（bundle_unwrap）"
created: "2026-10-31"
updated: "2026-12-20"
type: prefab
summary: "十七个通用表注册承载包裹类物品的展开烟：名字由 bundle.lua 工厂按 inventoryimage 动态拼接（(inventoryimage or name)..\"_unwrap\"），普通包裹在战利品落点（y 压平为 0）生成，有发声器的打开者播声；龙舟赛对红包年袋另有直落点复用，quagmire 两名快照内仅依赖声明。"
aliases: ["bundle_unwrap", "gift_unwrap", "redpouch_unwrap", "redpouch_yotp_unwrap", "redpouch_yotc_unwrap", "redpouch_yotb_unwrap", "redpouch_yot_catcoon_unwrap", "redpouch_yotr_unwrap", "redpouch_yotd_unwrap", "redpouch_yoth_unwrap", "yotc_seedpacket_unwrap", "yotc_seedpacket_rare_unwrap", "carnival_seedpacket_unwrap", "wetpouch_unwrap", "hermit_bundle_unwrap", "quagmire_seedpacket_unwrap", "quagmire_crate_unwrap", "开包特效", "礼物开包", "红包特效", "捆绑物资"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/bundle.lua", "components/unwrappable.lua", "actions.lua", "prefabs/boatrace_start.lua", "prefabs/boatrace_seastack.lua", "prefabs/quagmire_crates.lua", "prefabs/quagmire_seedpackets.lua", "prefabs/lavaarena_abigail_flower.lua", "languages/chinese_s.po", "prefabs/wintersfeaststocking.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 开包特效（bundle_unwrap）

## 快速判断

- 职责与适用：十七个通用表注册承载包裹类物品（捆绑物资／礼物／红包系列／种子包／湿布袋／隐士包裹等）打开时的展开烟，全部 anim=`unwrap`、无 fn 无声。工厂协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目组](../../../raw/current/scripts/fx.lua#L1193-L1292)
- 优先使用：查"开包特效／礼物开包／红包特效"到本页；打包动作读 [[reference/components/bundler|bundler]]，可开包物品读 [[reference/components/unwrappable|unwrappable]]。
- 重要副作用：普通包裹生成开包烟后，由有发声器的打开者播放 packaged／皮肤包裹声，包裹本体随后 Remove。[收尾](../../../raw/current/scripts/prefabs/bundle.lua#L297-L302)
- 修改边界：十五名由 bundle.lua 工厂动态拼名（17 个物品变体产出 15 个烟名，按 inventoryimage 或 name）；quagmire 两名在快照内仅查到依赖声明。[拼名](../../../raw/current/scripts/prefabs/bundle.lua#L217-L221)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bundle_unwrap`／`gift_unwrap`／`redpouch_unwrap` | 通用表条目，无 fn | bank／build 分别为 `bundle`／`gift`／`redpouch`（即注册名去掉 `_unwrap` 后缀）；对应捆绑物资／礼物／红包。[条目](../../../raw/current/scripts/fx.lua#L1193-L1208) |
| `redpouch_yotp_unwrap`／`_yotc_unwrap`／`_yotb_unwrap`／`_yot_catcoon_unwrap`／`_yotd_unwrap`／`_yoth_unwrap` | 同上协议 | 红包活动六名 **bank／build 复用 `redpouch`**。[条目](../../../raw/current/scripts/fx.lua#L1211-L1251) |
| `redpouch_yotr_unwrap` | 同上协议 | 红包活动 yotr 一名用 `redpouch_yotr` 自有资源。[条目](../../../raw/current/scripts/fx.lua#L1235-L1238) |
| `yotc_seedpacket_unwrap`／`_rare_unwrap`／`carnival_seedpacket_unwrap` | 同上协议 | 三名种子包烟 **bank／build 复用 `bundle`**。[条目](../../../raw/current/scripts/fx.lua#L1253-L1268) |
| `wetpouch_unwrap`／`hermit_bundle_unwrap` | 同上协议 | bank／build 分别为 `wetpouch`／`hermit_bundle`。[条目](../../../raw/current/scripts/fx.lua#L1271-L1280) |
| `quagmire_seedpacket_unwrap`／`quagmire_crate_unwrap` | 同上协议 | 暴食（Gorge）活动两名，bank／build 分别为 `quagmire_seedpacket`／`quagmire_crate`；快照内仅依赖声明。[条目](../../../raw/current/scripts/fx.lua#L1283-L1292) |

十七名在简中 .po 均无 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。来源物品官方名为 [捆绑物资](../../../raw/current/scripts/languages/chinese_s.po#L342720-L342722)、[礼物](../../../raw/current/scripts/languages/chinese_s.po#L346005-L346007)、[红包](../../../raw/current/scripts/languages/chinese_s.po#L351335-L351337)。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 主模拟代理约 1 秒后回池，非专服端另取本地表现 | 烟团在指定位置播放，收到 `animover` 后回池 | [[reference/mechanisms/generic-fx-factory]] |
| 选名与生成（bundle.lua） | `MakeBundle` 工厂 17 个物品变体（bundle／gift／redpouch＋红包七名＋种子包三名＋wetpouch／hermit_bundle＋两个复用图小变体）产出 15 个不同烟名：`(inventoryimage or name).."_unwrap"` 放进 prefabs 依赖；`OnUnwrapped` 在战利品落点生成该烟、打开者播 `packaged` 或皮肤包裹声、Remove 包裹；烧毁时回调只补灰烬，不掉预置战利品，也不出烟。组件已先释放 `itemdata` | 服务端；`redpouch_yoth_small`／`hermit_bundle_shells` 两变体显式传 inventoryimage，分别复用 yoth／hermit 的烟 | [依赖拼名](../../../raw/current/scripts/prefabs/bundle.lua#L217-L221)、[OnUnwrapped](../../../raw/current/scripts/prefabs/bundle.lua#L271-L302)、[接线](../../../raw/current/scripts/prefabs/bundle.lua#L374-L374)、[变体表](../../../raw/current/scripts/prefabs/bundle.lua#L678-L698) |
| 动作链 | `ACTIONS.UNWRAP` 取 `target or invobject`，有组件且 `canbeunwrapped` 才调 `Unwrap(doer)`。默认用包裹位置，y 压为 0。有 `itemdata` 才处理持有者、延时及内容物。打开者持有时在身前半径 1 试找落点，失败用脚下位置。最终推 `unwrapped` 再调 `onunwrappedfn` | 服务端。`winter_stocking` 也用此动作，正常拆开只恢复空袜并按条件播声，不生成本族烟 | [UNWRAP](../../../raw/current/scripts/actions.lua#L4382-L4390)、[Unwrap 流程](../../../raw/current/scripts/components/unwrappable.lua#L72-L134)、[长袜收尾](../../../raw/current/scripts/prefabs/wintersfeaststocking.lua#L110-L120)、[接线](../../../raw/current/scripts/prefabs/wintersfeaststocking.lua#L177-L180) |
| 直落点复用（龙舟赛） | `redpouch_yotd_unwrap` 三处直落点：AI 奖袋被击碎、猴子投掷工具落地消失与部署失败 | 服务端；不经 UNWRAP 动作 | [奖袋](../../../raw/current/scripts/prefabs/boatrace_start.lua#L550-L554)、[工具消失](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L273-L294) |
| 仅依赖声明 | `quagmire_crate_unwrap`／`quagmire_seedpacket_unwrap` 与熔炉 `redpouch_unwrap`：只在 prefabs 依赖列表出现 | 限这三个活动脚本，服务端后续交给活动数据包。普通红包仍可经拼名生成 `redpouch_unwrap` | [quagmire_crates](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L52-L56)、[quagmire_seedpackets](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L13-L17)、[熔炉花](../../../raw/current/scripts/prefabs/lavaarena_abigail_flower.lua#L6-L10) |
| 资源 | 独立 build：bundle／gift／redpouch／redpouch_yotr／wetpouch／hermit_bundle／quagmire_*；复用：六名红包变体→`redpouch`、三名种子包→`bundle`；anim 统一 `unwrap` | 动画时长未核验 | [条目组](../../../raw/current/scripts/fx.lua#L1193-L1292) |
| 关联 Prefab：bundle | 注册名来源：bundle.lua 按 (inventoryimage or name).."_unwrap" 拼名，UNWRAP 动作落点生成 | — | [[reference/prefabs/bundle]] |

## 典型接入

### 自定义包裹接同款开包烟

- 前提与选择：宿主挂 unwrappable 组件并实现 onunwrappedfn；想在战利品落点复用原版视觉，直接落 `bundle_unwrap`（anim 统一 unwrap，无声）。
- 生效与撤销：示例只生成一次开包烟，动画结束回池。组件不会代替回调移除包裹或播声，完整收尾还要按宿主需求另行处理。
- 原版依据：[OnUnwrapped 收尾](../../../raw/current/scripts/prefabs/bundle.lua#L297-L302)。

```lua
-- 服务端：自定义包裹工厂里接线（OnUnwrapped 由 Unwrap 以 (inst, pos, doer) 调用）
inst.components.unwrappable:SetOnUnwrappedFn(function(inst, pos, doer)
    SpawnPrefab("bundle_unwrap").Transform:SetPosition(pos:Get())
end)
```

- 调整与验证：多款红包与种子包复用相同贴图，换名未必改变外观；要带原版打开声需自播 `dontstarve/common/together/packaged`。

## 常见陷阱与限制

- **误区：按"物品注册名＋_unwrap"猜烟名对变体失效**：拼名来源是 `inventoryimage or name`——`redpouch_yoth_small`／`hermit_bundle_shells` 两变体显式传 inventoryimage，实际生成 `redpouch_yoth_unwrap`／`hermit_bundle_unwrap`（两变体本身没有专属烟注册）。[拼名](../../../raw/current/scripts/prefabs/bundle.lua#L217-L221)
- **边界：声不在 fx**：十七名条目全部无 sound 字段；打开声由打开者在 OnUnwrapped 收尾播放（皮肤可换 `skin_wrap_sound`）。[收尾](../../../raw/current/scripts/prefabs/bundle.lua#L299-L301)
- **边界：落点 y 压平为 0**：Unwrap 把落点 y 置 0 后才生成战利品与烟——表现贴地，不继承包裹原高度。[落点](../../../raw/current/scripts/components/unwrappable.lua#L78-L79)
- **边界：活动数据包未核验**。按注册名检索，仅查到暴食两名的定义和依赖声明。暴食与熔炉的下列脚本转交 `event_server_data`，无法从声明推断实际生成条件。[暴食](../../../raw/current/scripts/languages/chinese_s.po#L434845-L434847)、[木箱](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L89)、[种子包](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L61)、[熔炉花](../../../raw/current/scripts/prefabs/lavaarena_abigail_flower.lua#L34)
- **边界：烧毁时没有开包烟或打开声**。原版 `onburnt` 调 `Unwrap(nil, true)`，组件先释放保存的内容物。`OnUnwrapped` 只补 `ash`，跳过预置掉落和开包烟。虽然播声判断在分支外，原版烧毁路径没有 `doer`。[烧毁入口](../../../raw/current/scripts/prefabs/bundle.lua#L108-L111)、[内容与回调](../../../raw/current/scripts/components/unwrappable.lua#L112-L134)、[收尾](../../../raw/current/scripts/prefabs/bundle.lua#L271-L302)
- **边界：两条战利品路径共用同一收尾烟**：玩家打包的物品走组件 itemdata 分支，红包／湿布袋等预置战利品走 OnUnwrapped 的 loottable 分支；未烧毁时两者都在收尾统一生成同一枚烟。[流程](../../../raw/current/scripts/components/unwrappable.lua#L114-L134)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。十七名均无声。普通包裹由回调生成烟，长袜复用 UNWRAP 动作却不出烟。烧毁时先释放记录内容，原版传空 doer，不播打开声。仅静态核对，未实机测试。
- 源码审阅：2026-10-31，Steam buildid 26230496。十七注册配置（含红包资源复用与 yotr 自有资源）、bundle.lua 工厂 17 变体产出 15 烟名、OnUnwrapped 烧焦分支与三步收尾、UNWRAP 动作与 Unwrap 落点流程、龙舟赛三处直落点、暴食／熔炉依赖声明、po 四处核验。未覆盖：动画资源内容、事件数据包内部、皮肤 wrap 声清单、晚加入时序。
- 游戏运行：未运行；开包视觉未实测。

返回 [[index/reference/prefabs/fx-material-index|采集、制作、碎裂与生成烟]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
