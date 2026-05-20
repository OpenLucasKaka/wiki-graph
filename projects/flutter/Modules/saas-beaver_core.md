# 模块：saas/beaver_core

> 最后更新：2026-05-20

## 角色
跨模块复用的共享核心库。

## 关键文件（已验证）
- `saas/beaver_core/pubspec.yaml`
- `saas/beaver_core/lib/beaver_core.dart`

## 对外导出面（来自 `beaver_core.dart`）
包含：
- 核心运行时（`ricent`、store、task、delegate、local、http）
- 模块/类型系统
- 错误与事件能力
- Kuzzle 集成相关能力

## 影响面
该模块被大量依赖，改动可能产生较大连锁影响。
