# PigJoy 小助手 · 劈里啪啦空降版

个人维护的哔哩哔哩修改版，提供 **HarmonyOS HAP** 和 **Android APK**。两个版本都支持空降助手，并提供各自的内容过滤和播放设置。

[查看最新发布](https://github.com/PigJoyJoy/-Bili_pigjoy-/releases/latest)

## 下载与安装

| 平台 | 版本 | 安装要求 | 下载 |
| --- | --- | --- | --- |
| HarmonyOS | 8.27.3 | 未签名并存包，需签名后侧载 | [下载新版 HAP](https://github.com/PigJoyJoy/-Bili_pigjoy-/releases/download/build-2026-12-09/_8.27.3_Pigjoy.hap) |
| Android | 9.22.0 | 已签名，适用于 `arm64-v8a` 设备 | [下载 APK](https://github.com/PigJoyJoy/-Bili_pigjoy-/releases/download/build-2026-12-09/iBiliPlayer_9.22.0_PigJoy.apk) |

### HarmonyOS 8.27.3

1. 下载新版 HAP，使用支持 HAP 签名的侧载工具，配置与包名 `roam.danmaku.bili` 匹配的证书和 Profile，再安装。覆盖之前的并存版时，请沿用原来的签名。
2. 安装后，打开应用，进入 **我的 → 设置 → Pigjoy小助手**。并存版与原应用可以同时安装，桌面上可能显示两个同名图标，可以通过设置里是否有这个入口来辨认。
3. 按分类调整首页推荐、热门、动态、搜索、评论和视频相关推荐的过滤选项。设置中也提供倍速、连播、部分字幕显示、分享链接清理和设置备份。

### Android 9.22.0

1. 下载并打开 APK 安装。同签名的 PigJoy 版可覆盖更新。如果系统提示签名冲突，请先备份需要保留的数据，再卸载冲突的版本并安装。
2. 打开应用，进入 **我的 → 设置 → PigJoy小助手**。设置面板可上下滚动。
3. 按需调整开屏广告、首页广告与游戏推广、竖屏推荐广告、视频详情页广告及商品推荐，也可以隐藏首页右上角游戏入口和青少年模式提醒。

Android 版的屏蔽开关默认开启，自动跳过和首页时长筛选默认关闭。比如，把 **首页推荐最短时长（分钟）** 设为 `5` 后下拉刷新，首页会过滤已知时长少于 5 分钟的视频。填 `0` 或留空可关闭筛选。切换首页右上角游戏入口的开关后，重新打开应用即可生效。

## 使用空降助手

- **HarmonyOS**：进入 **Pigjoy小助手 → 空降助手**，开启 **自动跳过赞助片段**。
- **Android**：在 **PigJoy小助手** 面板里开启自动跳过，再选择赞助、自我推广、互动提醒、片头或片尾等分类。普通视频详情页和竖屏播放都支持空降。

空降依赖联网查询社区标注。想测试赞助片段跳过，可以开启对应开关，从 `20:30` 左右播放测试视频，观察是否自动跳过片尾赞助段。 [测试视频 BV1g31hzKE31](https://www.bilibili.com/video/BV1g31hzKE31/)

## 问题反馈

反馈时请附上 **平台、安装包版本、机型、系统版本和复现步骤**。如果问题出在某个视频，也请附上 BV 号和播放时间点。 [GitHub Issues](https://github.com/PigJoyJoy/-Bili_pigjoy-/issues)

本仓库用于归档个人使用的第三方修改版。感谢 BiliSponsorBlock 提供的实现参考和社区片段数据。如有权利相关问题，请联系仓库维护者。 [BiliSponsorBlock](https://github.com/BitStandByYou/BiliSponsorBlock) · [仓库维护者](https://github.com/PigJoyJoy)
