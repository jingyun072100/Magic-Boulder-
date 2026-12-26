# Magic Boulder

把 KSP 0.17 的彩蛋天体 **Magic Boulder** 以 Kopernicus 新天体的形式带回 KSP 1.12.5。

> An unofficial fan restoration of the KSP 0.17 Magic Boulder as a Kopernicus celestial body orbiting Ike. Requires Kopernicus. This version has **no comet tail and no emissive/glow shader**.

本项目是非官方粉丝复刻项目，与 Squad / Private Division / Take-Two Interactive 无关。

## 截图

游戏内近景：

![Magic Boulder 游戏内近景](magic-boulder-ingame.png)

在 Ike 周围的轨道：

![Magic Boulder 在 Ike 周围的轨道](magic-boulder-orbit.png)

## 这个 MOD 做了什么

- 在 **Ike** 周围注册一个新的可选中天体 `MagicBoulder`，不是零件，也不是原版 2.0.0 的临时飞船模型。
- 使用从 KSP 0.17.1 中提取的 Magic Boulder 模型和贴图，重建为近距 PQS 地形 + 远距 ScaledVersion：
  - 高度图：`magicboulder_height.png`
  - 颜色图：`magicboulder_baked_color.png`（绿色裂纹、黑色岩石）
  - 远距法线图：`magicboulder_normal.png`
  - 地图/轨道图标：`PluginData/MagicBoulder_Icon.png`
- 恢复 0.17 的轨道数据：绕 Ike、半长轴 145000 m、倾角 80°、圆轨道。
- 不包含彗尾、彗发、荧光或自发光着色器；`emissivity = 0`，没有 emission map 或 glow DLL。
- 3.x 保留 2.0.0 的旧零件和旧插件，仅用于让包含 2.0.0 临时“Magic Boulder”飞船的旧存档仍能加载；旧的自动生成逻辑已停用。
- 3.0.1 新增旧飞船清理：加载存档时，如果发现 2.0.0 留下的临时 `Magic Boulder` 飞船且它不是当前驾驶飞船，会将其移除，避免旧飞船和新天体在同一位置重叠、闪烁。

## 轨道与天体参数

| 项目 | 值 |
|---|---|
| 参考天体 | Ike |
| 半长轴 | 145000 m |
| 偏心率 | 0 |
| 倾角 | 80° |
| 升交点经度 | 0° |
| 近拱点幅角 | 0° |
| 历元平近点角 | 0° |
| 历元 | 0 |
| 天体半径 | 7 m |
| 质量 | 630000 kg（630 t） |
| 引力参数（GM） | 4.2046704E-05 |
| 影响球半径（SOI） | 500 m |
| 自转周期 | 41220 s（11.45 h） |
| 时间加速高度限制 | 0 / 100 / 200 / 500 / 1000 / 5000 / 10000 / 50000 m |
| 地图最大缩放 | 50 |

轨道数据来自 KSP 0.17.1 的 Magic Boulder `OrbitDriver`。7 m 天体的引力非常小；500 m 的 SOI 主要用于让 KSP 在近距离正确渲染和交互，不会对 Ike 或附近飞行器产生明显引力扰动。

## 依赖 MOD

### 必需

| MOD | 本版本验证/测试使用的版本 | 说明 |
|---|---|---|
| Kerbal Space Program | 1.12.5 | 目标版本；其他 1.12.x 版本未完整验证 |
| Kopernicus | 1.12.1.256 | **必需**。没有 Kopernicus 就不会创建 Magic Boulder 天体 |
| ModuleManager | 4.2.3 | Kopernicus 的依赖 |
| Harmony（0Harmony） | 2.2.1 | Kopernicus 的依赖 |
| ModularFlightIntegrator | 1.2.10 | Kopernicus 的依赖 |
| KSPTextureLoader | 1.0.44 | Kopernicus 的依赖 |

### 强烈推荐（地形性能）

| MOD | 本版本验证/测试使用的版本 | 说明 |
|---|---|---|
| KSPBurst | 1.7.4.11 | 为 BurstPQS 提供运行时依赖 |
| BurstPQS | 1.0.33 | 为 Kopernicus 的近距 PQS 地形提供批处理。缺失时天体仍可加载，但 7 m 小天体的地形会退回非批处理路径，靠近时帧数可能明显下降 |

这些依赖都可以通过 CKAN 安装，或从各自的官方发布页下载：

- Kopernicus：<https://github.com/Kopernicus/Kopernicus/releases>
- ModuleManager：<https://github.com/sarbian/ModuleManager>
- HarmonyKSP：<https://github.com/KSPModdingLibs/HarmonyKSP/releases>
- KSPTextureLoader：<https://github.com/Phantomical/KSPTextureLoader/releases>
- KSPBurst：<https://github.com/KSPModdingLibs/KSPBurst/releases>
- BurstPQS：<https://github.com/Phantomical/BurstPQS/releases>
- ModularFlightIntegrator：使用 Kopernicus 发布页/ CKAN 提供的兼容版本

本 MOD **不依赖 Sol / SolSystem**。不要把本版本和早期基于 Sol 的 MagicBoulder 版本同时安装，否则可能出现同名天体或重复定义。

## 安装

1. 安装上表中的 Kopernicus 及其依赖，并确认它们位于 `GameData` 下。
2. 如果之前安装过 MagicBoulder，先**删除整个旧目录** `GameData/MagicBoulder`，再复制新文件，不要直接覆盖合并。
3. 解压发布包，把压缩包中的 `GameData/MagicBoulder` 复制到 KSP 的 `GameData` 目录，使路径看起来像：

   ```
   Kerbal Space Program/
   └─ GameData/
      └─ MagicBoulder/
         ├─ Config/
         ├─ Parts/
         ├─ Plugins/
         ├─ PluginData/
         ├─ Textures/
         ├─ MagicBoulder.version
         └─ README.txt
   ```

4. 启动游戏，在**跟踪站**中查找 `Magic Boulder`，它应该在 Ike 附近。也可以直接把它设为目标或切换到它附近观察。
5. 如果从 2.0.0 升级：重启后旧的临时飞船会自动清理。若旧飞船正好是你当前驾驶的飞船，请先切换到其他飞船或返回跟踪站；也可以在跟踪站手动终止旧的 `Magic Boulder` 飞船。

## 已知问题和注意事项

### 1. 必须有 Kopernicus

这是 Kopernicus 天体，不是纯原版实现。**没有 Kopernicus 时本 MOD 不起作用**，也不会出现在跟踪站。

### 2. 旧 2.0.0 存档可能残留重复飞船

2.0.0 曾在存档里创建一个名为 `Magic Boulder` 的临时 `SpaceObject` 飞船。升级到 3.x 后：

- 旧存档可以继续加载，因为包内保留了旧零件和旧插件。
- 旧飞船如果和新天体位置重合，会出现两层表面重叠和闪烁。
- 3.0.1 会自动移除非当前驾驶的旧临时飞船。
- 旧飞船是当前驾驶飞船时不会强制删除；切换到其他飞船或回到跟踪站后再次加载即可。
- 如果仍然看到两个 Magic Boulder，请在跟踪站把旧的那个 `Magic Boulder` 飞船终止；新天体不会被终止。

### 3. 靠近时帧数可能下降

如果缺少 **KSPBurst + BurstPQS**，Kopernicus 的批处理地形渲染不会启用。在 7 m 半径、500 m SOI 的小天体附近，这可能表现为明显的帧数下降或卡顿。建议同时安装这两个 MOD，并确保版本匹配 KSP 1.12.5。

即使装好依赖，帧数仍会受分辨率、画面设置、其他 Kopernicus 天体包和电脑性能影响；本项目没有在所有硬件配置上做性能保证。

### 4. 目标很小，轨道和着陆不显眼

- 半径只有 7 m，轨道绕 Ike 约 145 km（距 Ike 表面约 15 km），倾角 80°。
- SOI 只有 500 m，因此轨道上的交会/捕获窗口很窄；在默认地图缩放下可能只看到一个很小的点或图标，建议使用跟踪站图标、目标选择和近距离视角。
- 引力可忽略，SOI 很小；靠近时要注意碰撞。飞行器如果进入其 500 m SOI，可能会被计入该天体附近的物理/轨道状态。
- 时间加速在低高度受到 `timewarpAltitudeLimits` 限制。

### 5. 外观不是 0.17 的逐像素复刻

近距地形由 0.17 魔石形状转换出的周期高度图、颜色图和法线图重建；远距使用同一套颜色图 + 法线图。它能还原 0.17 魔石的轮廓、岩石质感和绿色裂纹，但：

- 近看时的表面细节和原始 0.17 网格不会完全一致。
- 没有荧光、自发光或彗尾效果（这是本版本有意移除的）。
- 贴图分辨率有限；极端近距离下可能看到纹理细节不足。
- 高度图和颜色图按经度做了窄边接缝混合，以消除明显接缝，但极端视角下仍可能看到轻微纹理接缝。

### 6. 卸载或删除 MOD 可能影响旧存档

KSP 对“从存档中移除天体”没有干净的自动处理。只要存档里有飞行器在 Magic Boulder 附近、以它为参考天体，或使用了 2.0.0 的旧零件，请不要在游戏中途卸载 Kopernicus 或 Magic Boulder，否则该存档可能无法正常加载。升级前建议备份整个 `saves` 目录。

`GameData/MagicBoulder/Cache/MagicBoulder.bin` 是 Kopernicus 运行时生成的缓存，不包含在发布包中。删除缓存后游戏会在下次启动时重建。

### 7. 兼容性

- 目标环境：KSP 1.12.5 + Kopernicus 1.12.1.256。
- 尚未完整测试所有其他 Kopernicus 版本、其他行星包或大规模 MOD 组合。
- 如果其他 MOD 也定义了名为 `MagicBoulder` 的天体，或者你同时保留了早期基于 Sol 的版本，可能发生名称冲突；请只保留一个 Magic Boulder。
- 由于包含 2.0.0 的旧零件兼容文件，包里会保留 `Parts/MagicBoulder`、`Textures/magicboulder_color.png` 和 `Plugins/MagicBoulder.dll`。新存档不需要它们，但删除它们会导致包含 2.0.0 旧飞船的存档缺零件。

### 8. 美术资源和许可证

本 MOD 的 0.17 魔石模型/贴图派生自 KSP 0.17.1 的游戏资源，相关原始素材版权归 Squad / Take-Two Interactive 及其关联方所有。本项目是非官方粉丝复刻，不声称拥有 KSP 原始素材的版权。

仓库目前未声明开源许可证。如果计划公开分发，请在上传前确认原始 0.17 美术资源的分发许可，并补充合适的 `LICENSE` 文件。

## 仓库文件结构

```
README.md                           本说明
magic-boulder-ingame.png            游戏内近景截图
magic-boulder-orbit.png             在 Ike 周围的轨道截图
GameData/MagicBoulder/
├─ Config/MagicBoulder-Kopernicus.cfg   Kopernicus 天体定义
├─ PluginData/MagicBoulder_Icon.png     地图/轨道图标
├─ Textures/                            近距与远距贴图
├─ Parts/MagicBoulder/                  2.0.0 旧零件（兼容旧存档）
├─ Plugins/MagicBoulder.dll             2.0.0 旧视觉插件 + 3.0.1 旧飞船清理
├─ MagicBoulder.version                 KSP 版本信息
└─ README.txt                           包内安装说明
```

发布包不包含 `Cache/`。它会在首次加载时由 Kopernicus 自动生成。

## 版本说明

- **3.0.1**：增加旧 2.0.0 临时飞船自动清理，修复重复表面导致的重叠/闪烁；补充 KSPBurst + BurstPQS 性能依赖说明。
- **3.0.0**：改为 Kopernicus 天体，使用 0.17 轨道数据（绕 Ike），移除彗尾和发光效果；添加旧存档兼容文件。
- **2.0.0**：使用原版 `SpaceObject` 临时飞船的尝试版本；已由 3.x 天体版本取代。

## 致谢

- Squad / Take-Two Interactive：KSP 以及 KSP 0.17 的 Magic Boulder 原始内容。
- Kopernicus、ModuleManager、Harmony、ModularFlightIntegrator、KSPTextureLoader、KSPBurst、BurstPQS 的作者和维护者。
- 所有参与测试和反馈的玩家。
