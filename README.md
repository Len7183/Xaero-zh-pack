# Xaero地图系列汉化包

Xaero's Minimap 与 Xaero's World Map 的简体中文 / 繁体中文材质包，覆盖该模组全部版本，Minecraft **1.7.10 ~ 26.4.1**，共 47 个资源包。一个 MC 版本一个 zip，下载即用。

## 下载

- [Releases](../../releases) —— 47 个 `Xaero-zh-<MC版本>.zip` 全在这里，点开即下
- 也可以直接取仓库里的 [`dist/`](dist)

## 安装

1. 按你的 MC 版本拿对应的 `Xaero-zh-<版本>.zip`
2. 丢进 `.minecraft/resourcepacks/`，不用解压
3. 游戏内：选项 → 资源包 → 启用
4. 语言设成简体中文或繁体中文

## 包内容

- 命名空间：`xaerominimap`、`xaeroworldmap`、`xaerobetterpvp`、`xaerolib`（内嵌依赖一并汉化）
- 语言：`zh_cn` 简体、`zh_tw` 繁台、`zh_hk` 繁港
- 封面 `pack.png` 128×128：底图由小地图与地图封面左右各半拼合，中央叠「Xaero 汉化」MC风格立体字

## 语言文件格式

| MC 版本 | 格式 | 文件名 |
|---|---|---|
| 1.7.10、1.8.9 | `pack_format` 1、2 | `zh_CN.lang`、`zh_TW.lang` |
| 1.12.2 | `pack_format` 3 | `zh_cn.lang`、`zh_tw.lang` |
| 1.14.4、1.15.2 | `pack_format` 4、5 | `zh_cn.json`、`zh_tw.json`、`zh_hk.json` |
| 1.16 ~ 1.21.8 | `pack_format` 5 ~ 64 | `zh_cn.json`、`zh_tw.json`、`zh_hk.json` |
| 1.21.9 ~ 26.4.1 | `min_format`/`max_format` | `zh_cn.json`、`zh_tw.json`、`zh_hk.json` |

1.21.9 起不再写 `pack_format`，改用 `min_format`/`max_format`。

## 译文说明

- 以官方中文为底，缺的、旧错的条目重译，术语统一：路径点、区块认领、洞穴模式、队伍/盟友、传送石
- 长说明按口语化重写，顺口好懂
- 各版本按英文原文逐版本核对换行数与占位符；老版本专属文案单独适配：
  `gui.xaero_box_controls`、`gui.xaero_box_controls_minimap`、`gui.xaero_map_selection_box`、`gui.xaero_box_zoom_in`、`gui.xaero_box_zoom_out`、`gui.xaero_wm_ceiling`
- 英文原文的 `§x` 颜色包裹在译文里保持一致
- 专名保留：Xaero's Minimap / Xaero's World Map / Better PvP / Open Parties and Claims / Waystones / Wraith Waystones / Minecraft / Patreon / TNT / Java / OpenGL / 目录名 `XaeroWorldMap`、`cm$converted`；命令示例 `minecraft:creeper` 等保持原文
- 技术缩写已中文化：制表键（原 TAB）、视野（FOV）、界面（UI）、首领（Boss）、毫秒/秒、二维/三维、标识符（ID）、高度（Y）

## 全部版本（47 个）

1.7.10、1.8.9、1.12.2、1.14.4、1.15.2、1.16、1.16.1、1.16.2、1.16.3、1.16.4、1.16.5、1.17、1.17.1、1.18、1.18.1、1.18.2、1.19、1.19.1、1.19.2、1.19.3、1.19.4、1.20、1.20.1、1.20.2、1.20.3、1.20.4、1.20.5、1.20.6、1.21、1.21.1、1.21.2、1.21.3、1.21.4、1.21.5、1.21.6、1.21.7、1.21.8、1.21.9、1.21.10、1.21.11、26.1、26.1.1、26.1.2、26.2、26.3、26.4、26.4.1

## 许可

[MIT](LICENSE)。原模组 Xaero's Minimap / Xaero's World Map 版权归原作者 Xaero96 所有，本仓库只包含汉化文本与资源包封装。
