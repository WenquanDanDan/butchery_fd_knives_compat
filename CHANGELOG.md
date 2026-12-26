# Changelog

## 1.0.0 - 2026-12-27

### Added

- 农夫乐事系列 21 把刀具加入 `c:skinning_knives`、`forge:skinning_knives`，仅作为剥皮刀使用。
- 森罗物语系列 10 把菜刀加入 `c:cleaver`、`forge:cleaver`、`butchery:cleaver`，仅作为剁肉刀/切肉刀使用。
- 森罗物语系列 10 把菜刀加入 `butchery:boss_tool`，可处理末影龙、凋零、监守者、远古守卫者尸体。
- `butchery:knives` 通用刀具标签同时保留两类刀具。

### Changed

- 所有覆盖标签使用 `"replace": true`，防止 Butchery 原标签中的农夫乐事标签引用重新引入错误职责。
- 需要将 `config/Butchery.toml` 中的 `"Farmers Delight Knives Drop Carcasses"` 设置为 `false`，避免农夫乐事系列刀具通过原生兼容分支触发尸体掉落。
