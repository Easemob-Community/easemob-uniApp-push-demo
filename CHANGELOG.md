# Changelog

本项目所有重要变更都会记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### Added
- 引入环信推送插件（Easemob Push Plugin），用于接收离线推送消息。
- 在 `manifest.json` 中添加 `EMPushUniPlugin` 原生插件配置（各厂商推送参数）。
- 添加 Android 签名证书（keystore）及原生插件本地资源文件（nativeplugins）。

### 验证中
- 验证 Android 13 及以上设备调用系统相册时，是否会出现无图片展示的问题。
- **已确认**：仅在 HBuilderX 中选择引入原生插件（未修改任何代码），发行正式包后即出现相册无法打开的问题。说明该原生插件的引入本身可能会影响系统相册权限或相关功能。

### Changed
- 升级 `EMPushUniPlugin` 插件版本至 `1.1.2`。
- 更新 Android 推送插件 AAR（`uniplugin_ease_push-release.aar`）。
- 移除以下 Android 权限声明，验证与 Android 13 相册展示问题的关联：
  - `android.permission.READ_EXTERNAL_STORAGE`
  - `android.permission.WRITE_EXTERNAL_STORAGE`
  - `android.permission.READ_MEDIA_VISUAL_USER_SELECTED`

### Security
- 将华为推送配置文件 `agconnect-services.json` 中的真实密钥替换为占位提示，避免敏感信息泄露。

## [1.0.0] - 2026-07-02

### Added
- 初始化 uni-app 项目。
- 新增图片选择按钮，支持调用 `uni.chooseImage` 选择相册或相机图片。
