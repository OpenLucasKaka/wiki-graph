# 模块：v4/flutter_beaver_app

> 最后更新：2026-05-20

## 角色
v4 体系的主应用壳。

## 关键文件（已验证）
- `v4/flutter_beaver_app/pubspec.yaml`
- `v4/flutter_beaver_app/lib/main.dart`
- `v4/flutter_beaver_app/lib/application.dart`
- `v4/flutter_beaver_app/lib/env_config.dart`

## 依赖模式
`pubspec.yaml` 大量使用本地 `path` 依赖：
- v4 模块/包（`../modules/*`, `../packages/*`）
- saas 模块/插件（`../../saas/*`）

这说明它是工作区组合式 app，而非孤立单体 app。

## 运行时配置点
- `lib/env_config.dart` 通过 `String.fromEnvironment` 读取 `APP_CHANNEL`。
- 未传 `--dart-define=APP_CHANNEL=...` 时默认值为 `devloper-default`。

## 风险备注
- 启动文件里有较多运行时开关常量，改动可能影响环境行为。
- 多处插件占位锚点用于客户化集成，改动需谨慎。
