# U音助手

当前版本 **1.2.0**，内部版本码 27。同步上游 U 音 1.13 的宿主适配与功能改动，新增评论区广告屏蔽、搜索快捷入口与热词开关，以及播放页分享引导、音乐宠物、直播引导和更多页小红点开关。以 [TanCan1998/umusic](https://github.com/TanCan1998/umusic) 为骨架完成独立发行，并融合 [xiangfa-test/QMHelper](https://github.com/xiangfa-test/QMHelper) 的稳定功能。

QQ 音乐净化模块，使用现代 libxposed API 102。入口为「我的」→ 右上角更多 →「U音助手设置」。

源码与构建说明见 [U音助手源码仓库](https://github.com/Daqinshihuang/UMusic)。

## 宿主适配与验证

下表为上游在 QQ 音乐上的实测记录；本仓库的独立包名与融合功能仍需在对应版本上复测。

| 宿主 | 包名 | 验证范围 |
| --- | --- | --- |
| QQ 音乐 21.0.6.8 / versionCode 7808 | `com.tencent.qqmusic` | 对商店 APK 的 27 个 DEX 静态提取出 15 条映射；搜索热词广告存在歧义，未写入。不是逐项真机验证 |
| QQ 音乐 21.0.5.8 / versionCode 7758 | `com.tencent.qqmusic` | 2026-12-04 在小爱音箱上实测后台自然切歌、播放中拖动和暂停续播；真机确认设置五组。另已核对本版本播放页底部推广钩子 |
| QQ 音乐 21.0.5.5 / versionCode 7755 | `com.tencent.qqmusic` | 2026-12-04 真机冷启动加载内置记录，播放器广告钩子 10/10 已挂载。12-01 验证远程记录拉取与冷启动开屏跳过，11-30 验证设置入口及搜索、元宝、会员和金币入口挂载 |
| QQ 音乐 21.0.0.8 / versionCode 7708 | `com.tencent.qqmusic` | 2026-11-19 本机验证原生设置、启动 toast、下拉金币入口、本地会员与领现金入口的开关效果，以及切歌后的迷你播放器推广拦截 |
| QQ 音乐 20.9.8.8 / versionCode 7608 | `com.tencent.qqmusic` | 2026-12-09 ARM64 真机验证：开启元宝隐藏后，输入「晴天」、显示联想并提交，结果页返回周杰伦《晴天》。另有会员成长值、金币中心和抽奖页签到的早期实测版本 |

模块按当前 QQ 音乐版本读取随包记录或发布数据库。底部推广钩子的映射由入队日志、方法签名和事件调用关系生成，加载时校验类与签名，并通过枚举值识别底部位置。旧缓存缺少该映射时会在后台查询发布数据库。设置入口另有本机扫描回退。诊断分别显示挂载、调用和拦截次数。

## 安装与使用

1. 从本仓库 Releases 或 Xposed 模块商店（`io.github.daqinshihuang.umusic`）下载 APK。
2. 在 LSPosed、LSPatch、NPatch、FPA 等框架中启用 **U音助手**，作用域设为 QQ 音乐（`com.tencent.qqmusic`），然后重启宿主。APK 同时携带 libxposed API 102 与传统 Xposed API 82～93 入口，框架会按自身支持的方式加载，无需选择版本。
3. 打开宿主「我的」→ 右上角更多 → 原设置下一行「U音助手设置」，按需开启功能。
4. 需要排查问题时，从桌面打开「U音助手」，在首页查看运行记录、异常记录与抓包记录；关于页提供版本号与最新版本下载入口。

包名为 `io.github.daqinshihuang.umusic`，与上游 `io.github.tancan1998.umusic` 不同，可与上游安装在同一设备，但**不要同时对 QQ 音乐启用两个模块**。本版本不自动读取或迁移上游配置，首次使用按默认值开始。

设置复用 QQ 音乐原生分组样式，功能分为通用、播放与设备、广告与推广、界面与入口、会员与签到。「播放与设备 → 同步设备投放播放状态」从当前音箱回读歌曲编号、进度和播放状态；仅在 QQ 音乐将设备作为独立播放器时生效，不切换投放协议，也不猜测缺少编号的曲目。

本地会员显示不提供服务端会员权益，不保证付费歌曲完整播放或下载授权。自动日签在宿主运行且已登录时触发，不提供脱离宿主的后台定时服务。连续签到天数依据本地成功记录，不等同服务器历史。

## 隐私与源码范围

公开 Git 历史已压缩，仅保留关键源码与发布配置提交，作者邮箱使用 GitHub noreply。仓库排除真实抓包数据库、请求回执、账户和位置示例、截图、宿主反编译代码、会话、令牌、签名私钥、本地研究记录及构建产物。模块运行所需的账户状态来自本机宿主，不在源码中预置真实账户。

配置与运行状态写入 QQ 音乐进程的数据目录（如 `/data/data/com.tencent.qqmusic/files/umusic/` 与宿主进程的 SharedPreferences），仅在设备本地保存，通常需要 Root 才能读取。模块 APK 自身未声明 `INTERNET` 权限；注入后仅通过宿主网络权限拉取本仓库 `hostdb/` 中的版本适配记录，不向作者控制的服务器发送账号或播放数据。

## 开源协议与致谢

本项目以 **GNU GPL v3.0（GPL-3.0-only）** 发布，完整条款见 [LICENSE](LICENSE)。复制、修改与分发须遵守 GPL，包括分发修改版时提供相应源码及保留版权/许可证声明。

第三方组件及其许可证原文收录于 [licenses/](licenses/) 目录：

| 组件 / 项目 | 许可证 | 文件 |
| --- | --- | --- |
| 本项目自身 | GPL-3.0-only | [LICENSE](LICENSE) |
| [QMHelper](https://github.com/xiangfa-test/QMHelper) | GPL-3.0 | [LICENSE-qmhelper.txt](licenses/LICENSE-qmhelper.txt) |
| [LSPosed/LSPosed](https://github.com/LSPosed/LSPosed) | GPL-3.0 | [LICENSE-lsposed.txt](licenses/LICENSE-lsposed.txt) |
| [libxposed/api](https://github.com/libxposed/api) | Apache-2.0 | [LICENSE-libxposed-api.txt](licenses/LICENSE-libxposed-api.txt) |

GPL 不授予宿主商标、账号或服务端内容的权利。本项目不包含官方宿主 APK 或反编译源码。Robolectric Android API jar、R8、Kotlin 编译器、Pillow 与 uber-apk-signer 仅为构建工具，仓库不重新分发它们的二进制；来源和校验记录见 `tools/dependencies.json`。

感谢 [TanCan1998](https://github.com/TanCan1998) 的 U 音骨架，感谢 [zjns](https://github.com/zjns) 与 [xiangfa-test](https://github.com/xiangfa-test) 的 QMHelper，以及 [libxposed](https://github.com/libxposed/api)、[LSPosed](https://github.com/LSPosed/LSPosed) 和相关开源工具贡献者。完整的来源与第三方声明见 [NOTICE](NOTICE.md)。
