# 影视窗（Android TV 端）

影视窗是一款 Android TV 影视聚合客户端，基于 [FongMi](https://github.com/FongMi/TV) / CatVod 二次开发，
在原有播放内核之上重做了首页、分类、设置、播放控制与主题皮肤。

> 本项目以 **GPLv3** 发布，详见 [LICENSE.md](LICENSE.md)。二次开发请保留本文件与上游署名。

## 重要说明

- **软件不携带任何影视数据、影视源或直播源。** 首次安装后是空的，需要在「设置 → 影视源 / 直播源」里
  自行添加订阅配置或采集接口，也可以直接填苹果 CMS 的 `api.php/provide/vod` 采集接口。
- 代码中涉及的内容服务地址均为占位符 `https://api.example.com`，更新源为 `https://example.com/tv/version.json`。
  自行部署后端后，替换 `HotFetcher` / `BackdropFetcher` 里的常量，或构建时传入
  `-PupdateManifestUrl=https://你的域名/tv/version.json`。
- 本仓库不含：本地直播源清单（`elder_live.txt`）、内置影视源备份（`elder_vod.json`）、
  签名文件（`*.jks` / `*.keystore`）、打包产物（`dist/`、`*.apk`）、`local.properties`，
  这些都在 `.gitignore` 中排除。

## 构建

环境：JDK 21、Android SDK（compileSdk 见 `app/build.gradle`）、Gradle Wrapper 自带。

```bash
# 电视端 arm64-v8a 调试包（本工程只保留 leanback 这一条产品线）
./gradlew assembleLeanbackArm64_v8aDebug

# 电视端 armeabi-v7a
./gradlew assembleLeanbackArmeabi_v7aDebug
```

签名：`app/build.gradle` 从 `local.properties` 读取 `storeFile / keyAlias / storePassword / keyPassword`，
四项不全时回退到 debug 签名。**签名文件与口令不要提交到仓库。**

## 目录

- `app/src/main`：通用逻辑、播放器、服务端（局域网管理页）、数据层
- `app/src/leanback`：TV 端界面（首页、分类、设置、播放页、主题皮肤）
- `catvod`：采集/解析核心
- `quickjs`、`chaquo`、`third_party`：脚本引擎与 native 依赖

## 第三方组件

播放内核（ExoPlayer/Media3、mpv、IJK、FFmpeg）、Python（Chaquopy）、QuickJS 等均遵循其各自许可证，
分发时请一并保留对应的 LICENSE 与版权声明。

## 免责声明

本项目仅供学习与技术交流，不提供、不托管、不分发任何影视内容；所有内容均来自用户自行配置的第三方接口。
请遵守当地法律法规，支持正版。
