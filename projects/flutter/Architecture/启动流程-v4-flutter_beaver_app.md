# 启动流程：v4/flutter_beaver_app

> 最后更新：2026-05-20

## 入口
- `v4/flutter_beaver_app/lib/main.dart`

## 已验证启动序列（高层）
1. 使用 `runZonedGuarded` 包裹启动，捕获顶层异常。
2. 注册键盘组件并初始化 Flutter 绑定。
3. 初始化 `Ricent` 配置（API、身份、企业、开关等）。
4. 初始化 `SystemModuleConfig`。
5. 尝试读取本地系统配置（`RcSystemUtil.localConfigs`）。
6. 创建 i18n 委托（`saas.LocalizationDelegate.create`）。
7. 注册并初始化 SaaS 模块（`saas.RicentModules`）。
8. 注册并初始化 App 模块（`RicentModules`）。
9. 配置 `DashboardConfig`。
10. 配置 Flutter 全局错误处理。
11. 调用 `runApp` 启动应用。

## 已验证挂载链
- `runApp(saas.LocalizedApp(languageDelegate, Application(...)))`
- 使用 `runZonedGuarded` + `FlutterError.onError` + `ZoneSpecification.print` 统一处理日志与崩溃。

## 路由组装顺序（已验证）
在 `v4/flutter_beaver_app/lib/application.dart` 中：
1. `RicentModules.routes(routes)`
2. `ComponentPageRoutes.build(routes)`
3. `saas.RicentModules.routes()` 后 `routes.addAll(saas.RicentModules.route)`
4. 默认路由 `"/" -> IndexPage()`

## 下一步学习目标
- 梳理从启动到首屏的 auth/session 路径。
- 梳理模块注册到页面路由的完整链路。
