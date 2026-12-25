<div align="center">

# BLMeow TV

**面向 Android TV 与电视盒子的第三方哔哩哔哩客户端**

[![Latest Release](https://img.shields.io/github/v/release/l96616/BLMeow-TV-Releases?label=Release&color=fb7299)](https://github.com/l96616/BLMeow-TV-Releases/releases/latest)
![Platform](https://img.shields.io/badge/Android-5.0%2B-3ddc84)
![Repo](https://img.shields.io/badge/Repo-Releases%20Only-1f2937)

[下载最新版](https://github.com/l96616/BLMeow-TV-Releases/releases/latest) · [问题反馈](https://github.com/l96616/BLMeow-TV-Releases/issues) · [应用截图](#应用截图-screenshots) · [常见问题](#常见问题-qa)

</div>

> 第三方哔哩哔哩 TV 客户端，仅用于个人学习与交流，无破解及收费内容，所有数据均来自 B 站官方接口，开发者不对内容负责。应用仅进行匿名应用活跃统计，不收集 B 站 UID、Cookie 或观看记录等一切个人隐私信息。
>
> *A third-party Bilibili client for Android TV, for personal learning and communication only. No cracking or paid features — all data comes directly from official Bilibili APIs. Only anonymous active-use statistics are collected; no Bilibili UID, cookies, or watch history are ever gathered.*

> 本仓库仅用于发布 **BLMeow TV** 安装包（APK）与在线更新清单（`update.json`），不包含源代码。

## 主要功能

- **多频道浏览**：推荐、热门、番剧、影视、全站分类与直播频道一站式切换，支持 Web / App 推荐来源切换与番剧新番时间表。
- **杂志风详情页**：整合季数切换、选集预览、评分数据、精选影评与相关推荐，大屏信息层次清晰。
- **遥控器友好播放器**：基于 AndroidX Media3（ExoPlayer）硬件解码，支持弹幕、高能进度条曲线、预览缩略图与异常恢复面板。
- **搜索与手机扫码输入**：内置全键盘、T9 九宫格与局域网手机扫码输入三种方式，并支持热搜榜与固定搜索词。
- **应用内在线更新**：直连失败时自动按多路 HTTPS 代理回退，安装前严格校验包名、版本号、SHA-256 与签名一致性。

## 常见问题 Q&A

#### 软件收费吗？
完全免费，不存在任何收费或破解内容。涉及大会员的画质与番剧权益遵循 B 站官方账号权限，在手机或网页端开通大会员即可正常使用。

#### 如何安装与升级？
前往 [Releases](https://github.com/l96616/BLMeow-TV-Releases/releases/latest) 下载最新的 APK 安装到电视或盒子，也可以直接在应用内 **设置 → 通用设置 → 检查更新** 完成在线更新。升级时请**直接覆盖安装，不要先卸载旧版本**，以免丢失登录状态与本地设置。

#### 遥控器怎么快进、快退与呼出菜单？
- 播放控制栏隐藏时，按 **← / →** 直接快进或快退（长按可连续加速）。
- 按 **OK** 播放 / 暂停，按 **↓** 呼出播放控制栏，按遥控器 **菜单键（Menu）** 打开播放设置。
- 在直播间中，**← / →** 也会直接呼出控制栏。

#### 无法播放、黑屏或卡顿怎么办？
播放器当前基于系统硬件解码（Media3 / ExoPlayer），不同电视与盒子的芯片解码能力存在差异。若遇到播放失败或卡顿，可在错误恢复面板或播放设置中尝试切换**清晰度、视频编码或线路**；也可以在 **通用设置 → 播放接口策略 / App 播放通道** 中切换接口来源。

#### 支持哪些设备与系统版本？
支持 **Android 5.0 及以上（`minSdk 21`）** 的 Android TV、智能电视与机顶盒设备。

#### 会收集个人信息吗？
不会。应用仅进行匿名应用活跃统计，不收集 B 站 UID、Cookie 或观看记录等一切个人隐私信息。

#### 遇到问题怎么反馈？
请前往 [Issues](https://github.com/l96616/BLMeow-TV-Releases/issues) 提交反馈，建议附上设备型号、Android 版本、应用版本号以及复现步骤或截图。

## 应用截图 Screenshots

### 首页推荐
![首页推荐](./screenshots/01-home.jpg)

### 番剧频道
![番剧频道](./screenshots/02-bangumi.jpg)

### 番剧详情
![番剧详情](./screenshots/03-bangumi-detail.jpg)

### 全站分类
![全站分类](./screenshots/04-category.jpg)

### 直播频道
![直播频道](./screenshots/05-live.jpg)

### 搜索与热搜
![搜索与热搜](./screenshots/06-search.jpg)

### 播放器与高能进度条
![播放器与高能进度条](./screenshots/07-player.jpg)

### 通用设置
![通用设置](./screenshots/08-settings-general.jpg)

### 关于应用
![关于应用](./screenshots/09-settings-about.jpg)
