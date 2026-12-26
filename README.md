# Butchery Knife Role Compat

适用于 Minecraft 1.21.1 / NeoForge 的数据包，用于在 [Butchery](https://modrinth.com/mod/butchery) 中精确区分 **农夫乐事系列刀具** 与 **森罗物语系列菜刀** 的职责。

- 农夫乐事系列刀具：只作为**剥皮刀**使用。
- 森罗物语系列菜刀：只作为**剁肉刀/切肉刀（cleaver）及 BOSS 处理工具**使用。

当前版本：`1.0.0`  
包 ID：`butchery_fd_knives_compat`  
数据包格式：`48`（Minecraft 1.21.1）

## 功能

### 农夫乐事系列：仅剥皮刀

共 21 把，包括农夫乐事本体 5 把刀具，以及末地乐事、暮色风味乐事、多趣乐事、千古乐事的刀具：

- 可对放血完成的普通动物尸体及悬挂尸体剥皮；
- 已从所有 cleaver 标签和 `butchery:boss_tool` 移出；
- 不再触发依赖 cleaver 标签的掉落，也不能处理 BOSS 尸体；
- 需要关闭 Butchery 原生配置 `Farmers Delight Knives Drop Carcasses`，否则该原生分支仍会让农夫乐事刀具击杀普通生物时掉落尸体。

### 森罗物语系列：仅剁肉刀 / 切肉刀

共 10 把：

- 铁菜刀、金菜刀、钻石菜刀、下界合金菜刀；
- 炽铁菜刀、铁木菜刀、骑士菜刀、钢叶菜刀；
- 龙之刃（森罗物语：末地）；
- 原始砍刀（森罗物语：下界）。

功能：

- 可击杀生物获得尸体、放血、切肉；
- 可处理末影龙、凋零、监守者、远古守卫者尸体；
- 已从所有剥皮刀标签移出，不能用于剥皮。

### 通用刀具标签

`#butchery:knives` 仍然同时包含上述两类刀具，因为 Butchery 原版的剁肉刀和剥皮刀本来都在该标签中，用于末影人之心切割等通用刀具交互。

## 适用版本

- Minecraft 1.21.1
- NeoForge 21.1.x
- Butchery 5.3.1-neoforge-1.21.1
- Farmer's Delight 1.21.1-1.3.4
- 森罗物语：厨房 1.7.0 及可选扩展（暮色 1.2.1、末地 1.1.4、下界 1.1.4）
- 可选：Global Packs（用于全局生效）

## 安装

### 全局安装（推荐，使用 Global Packs）

将本仓库或 Release 压缩包解开后，把包含 `pack.mcmeta` 的文件夹放入：

```text
global_packs/required_data/
```

数据包会自动应用到现有存档和以后新建的所有存档。

### 单存档安装

将压缩包放入对应存档的：

```text
saves/<存档名称>/datapacks/
```

### 必要配置

在 `config/Butchery.toml` 中设置：

```toml
[General]
"Only Cleavers Drop Carcasses" = true

["Farmers Delight Compatibility"]
"Farmers Delight" = true
"Farmers Delight Knives Drop Carcasses" = false
```

> 配置不包含在压缩包内，需要在每个实例中手动设置。修改配置后请重启游戏；仅 `/reload` 不足以重新加载配置。

## 仓库结构

```text
.
├── pack.mcmeta                 # 数据包元数据
├── data/
│   ├── butchery/tags/item/
│   │   ├── boss_tool.json      # BOSS 处理工具：剁肉刀 + 森罗物语菜刀
│   │   ├── cleaver.json        # 剁肉刀：剁肉刀 + 森罗物语菜刀
│   │   └── knives.json         # 通用刀具：两类刀具都保留
│   ├── c/tags/item/
│   │   ├── cleaver.json
│   │   └── skinning_knives.json
│   └── forge/tags/item/
│       ├── cleaver.json
│       └── skinning_knives.json
├── README.md
├── CHANGELOG.md
├── LICENSE
└── .gitignore
```

## 实现说明

- 所有覆盖的标签都使用 `"replace": true`，完整替换 Butchery 原标签，防止原标签里的 `#farmersdelight:tools/knives` 引用把农夫乐事系列刀具重新带入 cleaver 标签，或把森罗物语菜刀重新带入剥皮刀标签。
- `c:cleaver`、`forge:cleaver`、`butchery:cleaver`：Butchery 六把剁肉刀 + 森罗物语系列十把菜刀。
- `c:skinning_knives`、`forge:skinning_knives`：Butchery 六把剥皮刀 + 农夫乐事系列二十一把刀具。
- `butchery:boss_tool`：下界合金剁肉刀 + 森罗物语系列十把菜刀。
- `butchery:knives`：Butchery 原有刀具 + 上述两类刀具。

## 发布

发布新版本时，将 `pack.mcmeta` 和 `data/` 打包为数据包压缩包，并作为 GitHub Release 附件上传。压缩包内必须保证 `pack.mcmeta` 位于根目录。

## 贡献

- 新增刀具或兼容模组时，请同步更新对应的标签 JSON 与本 README 的刀具列表；
- 修改后请检查所有 JSON 文件是否有效；
- 本数据包只改变标签判定，不修改物品属性、耐久、配方或模型。

## 已知限制

- 刀具列表按当前已安装的模组版本显式列出；以后安装新的刀具扩展模组时，需要手动把新增物品加入对应标签；
- 本数据包有意禁止跨职责兼容：农夫乐事系列刀具不能作为剁肉刀或处理 BOSS，森罗物语系列菜刀不能剥皮；
- 配置项不随数据包分发，必须手动设置。

## 许可

本项目采用 [MIT License](LICENSE)。
