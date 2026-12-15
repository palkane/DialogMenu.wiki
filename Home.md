# DialogMenu 使用指南

用 YAML 排版菜单，为文字、图片和模型绑定点击动作。

画面和交互使用 Minecraft 原版 Dialog。玩家不需要安装 Mod，但必须接收与服务端匹配的资源包。

[第一份菜单](https://github.com/palkane/DialogMenu/wiki/第一份菜单) · [命令与配置](https://github.com/palkane/DialogMenu/wiki/命令与配置) · [Java API](https://github.com/palkane/DialogMenu/wiki/Java-API)

**[v0.3.3 下载](https://github.com/palkane/DialogMenu/releases/tag/v0.3.3)** · `DialogMenu-0.3.3.jar` · Paper 系 1.21.7–26.3 · Java 21 起（以服务端要求为下限）。

## 什么是 RGBA 版

DialogMenu 当前统一使用 RGBA 着色器渲染。它复用整字字库，在颜色数据中编码文字偏移和图片尺寸，再由核心文字着色器解码，减少按不同纵向位置重复准备字体的开销。

## 第一次打开菜单

1. 正常停服，把一份插件 JAR 放在 `plugins/`，启动后检查 `plugins/DialogMenu/config.yml`。`resource-version` 默认是 `'26.3'`，全服共用，按目标版本选择。
2. 管理员执行 `/dialogmenu reload all`。首次准备需要下载并校验资源，等到成功再继续；用 `/dialogmenu status` 看状态。
3. 有 CraftEngine 时检查它是否完成合包和分发；没有时执行 `/dialogmenu resources`，自行发布导出目录。合包保留 `pack.mcmeta` 的 overlays 与 `dialogmenu_*` 目录。
4. 玩家接受新包，执行 `/dialogmenu open layout-demo`。确认能进入详情、返回，再用 `/dialogmenu scale` 校准。只有方框或乱码时先核对资源包，不要反复重载 YAML。

基础权限 `dialogmenu.use` 默认开放；重载、导出和状态检查需要 `dialogmenu.admin`，默认仅 OP。

## 先读哪一篇

- 首次安装：[运行环境](https://github.com/palkane/DialogMenu/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E7%89%88%E6%9C%AC%E5%88%87%E6%8D%A2) → [可下载的完整示例](https://github.com/palkane/DialogMenu/wiki/%E7%AC%AC%E4%B8%80%E4%BB%BD%E8%8F%9C%E5%8D%95)。
- 调整外观：[字库与颜色](https://github.com/palkane/DialogMenu/wiki/文字、字库与换行) → [图片和模型](https://github.com/palkane/DialogMenu/wiki/图片与宽高拉伸) → [什么时候需要发新包](https://github.com/palkane/DialogMenu/wiki/资源包与重载)。
- 接入自己的业务：[外部变量](https://github.com/palkane/DialogMenu/wiki/%E5%A4%9A%E9%A1%B5%E3%80%81%E5%8F%98%E9%87%8F%E4%B8%8E%E6%9D%A1%E4%BB%B6) → [集合与表单](https://github.com/palkane/DialogMenu/wiki/%E9%9B%86%E5%90%88%E4%B8%8E%E5%8E%9F%E7%94%9F%E8%A1%A8%E5%8D%95) → [完整 Java 示例](https://github.com/palkane/DialogMenu/wiki/Java-API)。

## 从旧版升级

先保存原 JAR、布局、配置和已发布的资源包。不要同时装两个版本。移除旧 `open` 的尺寸参数，把 `scale: {x, y}` 改成单个等比数值；新配置默认允许 Esc。换核心或资源目标后执行 `reload all` 并重新发包。旧版布局要先确认坐标系，不能只改版本号。

## 当前功能

- 整字源字形共享、等比缩放，以及粗体、斜体、下划线、删除线和混淆样式。
- 递归准备本地 PNG；统一注册表管理平面纹理和真实立体模型。注册图片默认保持原色，显式开启后才能染色。
- 内置传统 16 色，已准备的字符、图片 ID、颜色和受支持几何之间切换可只重载 YAML。
- 多页模板、变量、动态集合、原生表单及 Java API；可配置命令、游戏动作组合和物品打开入口。
- 增量资源构建、分阶段并行、磁盘编译缓存、单文件 YAML 重载、强制全量重建与外部发布提交。
- 可选独立网页编辑器，普通玩家显示菜单不需要客户端 Mod。

## 许可证

v0.3.3 使用 [MIT 许可证](https://github.com/palkane/DialogMenu/blob/v0.3.3/LICENSE)。允许商用、修改和分发；在软件的副本或实质性部分中保留版权声明和许可声明。

第三方组件、字体与美术资源遵守各自许可；使用历史版本时请查对应标签的许可文件。

## 不包含什么

随包只有 `layout-demo`、`layout-detail` 两个公开示例，没有经济系统或整套业务菜单。`image` 是平面资源，`model` 是已准备的物品栏模型，不会自动显示任意 ItemStack 的实时 NBT 外观。菜单内没有右键、Shift、中键或滚轮回调；全局打开入口的游戏动作组合是另一套功能。

---

下一篇：[安装与版本切换](https://github.com/palkane/DialogMenu/wiki/%E5%AE%89%E8%A3%85%E4%B8%8E%E7%89%88%E6%9C%AC%E5%88%87%E6%8D%A2)
