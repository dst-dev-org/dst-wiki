---
title: "世界、会话与运行代理"
created: "2026-11-29"
updated: "2026-12-03"
type: index
tags: [overview]
---

# 世界、会话与运行代理

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/runtime-worlds|运行时世界（world、forest、cave）]] | 3 注册。地表与洞穴按地图存档选择世界工厂，说明本地 `TheWorld`、主模拟装配和退出清理 | world、forest、cave、地表世界、洞穴世界、TheWorld、MakeWorld、worldprefab / active |
| [[reference/prefabs/runtime-world-networks|地表与洞穴世界网络（forest_network、cave_network）]] | 2 注册。当前世界的 `TheWorld.net` 承载时钟、季节和会话同步，说明主模拟装配与非主模拟后置初始化门禁 | forest_network、cave_network、世界网络实体、TheWorld.net、AddShardClient、世界状态同步 / active |
| [[reference/prefabs/runtime-shard-network|分片网络实体（shard_network）]] | 1 注册。主、次分片服务器各有本地 `TheWorld.shard`，由同步组件把时钟、季节与保存信号交给次分片世界 | shard_network、TheWorld.shard、AddShardNetwork、主次分片、跨分片同步、分片时钟同步 / active |
| [[reference/prefabs/runtime-session-shells|会话资源壳与地图渲染实体]] | 查全局、菜单和 HUD 资源装载，以及世界创建、界面读取和移除本地地图渲染实体 | global、frontend、hud、minimap / active |
| [[reference/prefabs/runtime-spawnpoints|世界出生点]] | 查非联网出生点布点、读档登记、固定与分散出场，以及资源再生和流浪商人如何读取点位 | spawnpoint_master、spawnpoint_multiplayer、ms_registerspawnpoint / active |
| [[reference/prefabs/runtime-temp-beta-message|测试版报告]] | 查测试报告的检查文本、裂隙旧存档兼容及已停用的字面投放入口 | temp_beta_msg、Beta Report、测试击杀计时、rifts5–rifts8 / active |
| [[reference/prefabs/player_hosted|被附身的尸体]] | 查暗影寄生死亡分支创建的敌对生物替身如何继承玩家身份和外观，以及存读档与死亡遗骸交接 | player_hosted、亡者分身、SpawnHostedPlayer、hosted_userid / active |
| [[reference/prefabs/runtime-container-proxies|容器槽位、打开标记与收物通知]] | 查槽位 target、逐玩家 opener，以及外层容器转入物品和库存尝试打开专用容器两条通知路径 | `container_classified`、`container_opener`、`container_closed_receiveitem_classified`、多人开箱 / active |
| [[reference/prefabs/runtime-inventory-proxies|玩家物品栏与单件物品网络代理]] | 查活动物品、主槽、装备槽与库存可见位，以及物品随持有者变化的网络目标和物品格进度 | `inventory_classified`、`inventoryitem_classified`、装备槽同步、物品格耐久同步 / active |
| [[reference/prefabs/runtime-global-map-icons|联网地图图标与目标坐标代理]] | 五种基础地图图标与 WX 成对工厂，区分坐标、网络定向与远侧揭示配置 | globalmapicon、globalmapiconnamed、globalmapiconnoproxy、globalmapiconseeable、globalmapiconunderfog、迷雾图标、MakeGlobalTrackingIcons / active |
| [[reference/prefabs/runtime-entity-proxy-and-focalpoint|实体身份代理与本地相机焦点]] | 非联网实体壳存原实体标识。世界创建的本地焦点随玩家挂接，供相机和 UI 音效使用 | entityproxy、focalpoint、TheFocalPoint、回放代理实体、本地相机焦点 / active |
| [[reference/prefabs/runtime-interaction-classifieds|绑定、施工与书写的交互代理]] | 绑定、施工与书写各有定向代理，区分父实体、网络接收者、客户端读取和服务端写入 | attunable_classified、constructionsite_classified、writeable_classified、施工材料槽同步、书写权限 / active |
| [[reference/prefabs/runtime-grid-placement-previews|地块放置预览与轮廓]] | 查地块吸附、农田图层、轴对齐与成组轮廓，以及各自的宿主和清理入口 | axisalignedplacement_outline、gridplacer、gridplacer_farmablesoil、gridplacer_group_outline、gridplacer_turfhat、tile_outline / active |
| [[reference/prefabs/runtime-buffered-map-action|地图选点动作代理]] | 查运输无人机与传送宝珠碎片的地图选点代理、动作码定向同步、取消和执行入口 | bufferedmapaction / active |
| [[reference/prefabs/runtime-dummy-targets|受击测试假人]] | 查普通、月亮与暗影假人的位面受击差异、实体扣血标签、回血及熔炉登记 | dummytarget、dummytarget_lunar、dummytarget_shadow、位面伤害测试、假人扣血读数 / active |
| [[reference/prefabs/runtime-group-controllers|环形编队与战斗队长]] | 查球状光虫编队和蝙蝠、企鸥战斗队的非联网队长创建、阵位、派令和解散 | formationleader、teamleader、环形编队队长、团队首领、生物围攻轮次 / active |
| [[reference/prefabs/runtime-mind-controller|远古织影者的心控减益]] | 查心控目标筛选、同名续期、主模拟事件与目标 HUD 进度 | mindcontroller、远古织影者心控、心控覆层 / active |
| [[reference/prefabs/runtime-burn-locator-and-damage-number|船体燃点与熔炉伤害数字]] | 查可燃船的燃点挂载、火伤和拆除，以及熔炉伤害数字代理的客户端读侧 | burnable_locator_medium、damagenumber、船体燃点定位器、伤害跳字 / active |

返回 [[index/reference/prefabs/runtime-index|运行实体、网络代理与角色附属]]。
