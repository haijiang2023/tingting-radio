# 叮叮电台 · TingTing Radio

**Android 网络电台 / 网络收音机播放器** · 极简墨水屏风格 · MP3 / M3U8 直播流

[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md)

叮叮电台是一款极简风仿墨水屏电子书界面的 Android 网络电台/收音机播放器APP：MP3 / M3U8 直播流开箱即播，息屏不断流，免登录、无广告。

> 本仓库仅用于发布应用介绍、使用教程和正式版 APK，**不包含源代码**。

<p align="center">
  <img src="screenshots/skin-1.jpg" width="230" alt="皮肤 1">
  <img src="screenshots/skin-2.jpg" width="230" alt="皮肤 2">
  <img src="screenshots/skin-3.jpg" width="230" alt="皮肤 3">
</p>

## 下载

| 项目 | 说明 |
|---|---|
| 最新版本 | [v2026.12.15](https://github.com/haijiang2023/tingting-radio/releases/latest) |
| 安装包（推荐） | `01-ting-radio-android7-17_armeabi-v7a-v8a-2026.12.15.apk`（约 39.7 MB） |
| 安装包（老设备） | `02-ting-radio-android4-9_armeabi-v7a-2026.12.5.apk`（约 2.6 MB，仍在 v2026.12.5 发布页提供） |
| 系统要求 | **7.0（API 24）及以上**：armeabi-v7a / arm64-v8a；**4.x（API 17+）~ 9**：armeabi-v7a |
| 语言 | 跟随系统 + 14 种语言：中（简/繁）、英、西、德、法、俄、葡、意、希、荷、罗、波 |
| 价格 | 免费，无广告，无需登录 |

**[⬇ 下载最新版 APK（GitHub Releases）](https://github.com/haijiang2023/tingting-radio/releases/latest)**

SHA-256（v2026.12.15）：

```
armeabi-v7a / arm64-v8a / Android 7.0+ 主包：F03CB9CCB9D0534B7193591AF8EC2858C3DDAD4E6C21DB1C5BEE154A22108274
```

下载后可在系统里核对文件哈希，再安装。绝大多数设备下载 **主包** 即可；Android 4.x 老设备请到 [v2026.12.5 发布页](https://github.com/haijiang2023/tingting-radio/releases/tag/v2026.12.5) 下载老包。

## 更新说明（v2026.12.15）

1. 新增自动音量均衡，换台声音不再忽大忽小；
2. 新增多设备电台数据自动同步：同一 Wi-Fi 下配对新设备后，电台、分类与收藏自动合并；
3. 新增真实频谱动态效果，播放页频谱随实际声音起伏；
4. 其它多项改进与 Bug 修复。

## 功能

- **MP3 / M3U8 双格式**：格式按链接自动判断，不用手选协议。
- **M3U8 导入**：支持从网络地址或本地文件导入电台列表。
- **多套播放界面**：简洁、紧凑、唱片、收音机四种皮肤，收音机皮肤含可拖动的 FM 刻度盘。
- **自动分配频率**：电台数量超过 FM 频点数量时自动复用频点，不丢台。
- **蓝牙控制**：连接蓝牙设备后可切换电台。
- **多设备同步**：同一 Wi-Fi 下配对手机 / 平板，电台、分类与收藏自动合并同步。
- **自动音量均衡**：自动拉齐各电台响度，换台不再忽大忽小。
- **真实频谱**：播放页频谱由真实音频驱动，随声音起伏。
- **息屏不断流**：前台媒体服务 + 唤醒锁，锁屏、切后台继续播放。
- **通知栏 / 锁屏控制**：播放、暂停、上一台、下一台、停止。
- **自建电台库**：手动添加或从剪贴板批量导入 MP3 / M3U8 电台；支持编辑、移动、删除、分类、批量归类、批量删除。
- **收藏与续听**：收藏常用电台，冷启动回到上次收听。
- **睡眠定时**：15 / 30 / 60 分钟自动停止，可沿用上次设置的时间。
- **失败自动切台**：直播源失效时提示并自动尝试下一台。
- **音量双向对齐**：播放页音量条直接读写系统媒体音量。
- **多语言界面**：跟随系统或手动选择 14 种语言，切换立即生效。
- **纸墨界面**：纸感浅底 `#F2F2EC` + 墨黑 `#16160F`，选中反相，无彩色、渐变和阴影。

## 快速开始

1. 从 [Releases](https://github.com/haijiang2023/tingting-radio/releases/latest) 下载 APK。
2. 在手机上允许「安装未知来源应用」，点击安装。
3. 打开 App，点击首页右上角 `+`，手动填写电台名称与 MP3 / M3U8 地址，或从剪贴板批量导入。
4. 点电台立即播放；按下电源键后声音继续，通知栏可直接控制。

完整说明见 [使用教程](docs/使用教程.md)，常见问题见 [常见问题](docs/常见问题.md)。

## 添加电台的方式

| 方式 | 适合场景 |
|---|---|
| 手动添加 | 已知 MP3 直链或 M3U8 地址，逐个填写电台名称与链接 |
| 剪贴板批量导入 | 已复制多个台源链接，可一次性解析导入 |

添加时可顺手新建分类。分类可以为 0 个，首页会以「分类在上、未分类在下」的混合列表展示。

## 界面

<p align="center">
  <a href="screenshots/library.jpg"><img src="screenshots/library.jpg" width="200" alt="我的电台"></a>
  <a href="screenshots/home.jpg"><img src="screenshots/home.jpg" width="200" alt="播放记录"></a>
  <a href="screenshots/lang.jpg"><img src="screenshots/lang.jpg" width="200" alt="语言设置"></a>
  <a href="screenshots/player.jpg"><img src="screenshots/player.jpg" width="200" alt="正在播放"></a>
</p>

<p align="center">
  我的电台 · 播放记录 · 语言设置（14 种）· 正在播放
</p>

## 关于「网络电台 / 网络收音机」

叮叮电台（TingTing Radio）是一款免费的 Android **网络电台**播放器，也常被称作**网络收音机**、在线广播 App、互联网电台客户端。它支持 MP3 直链与 M3U8（HLS）直播流，适合收听音乐电台、城市电台、少儿电台等广播节目；免登录、无广告，电台与收藏数据只保存在本机。

## 说明

- 应用不内置电台目录或示例台，所有电台均需由你自行添加。
- 电台源由你自己录入，第三方转流地址可能失效或受地域限制。
- 电台、分类、收藏、音量等数据只保存在本机，不需要账号；多设备同步仅在局域网内直连完成，不经过服务器；卸载会一并清除。
- 同时发布 **armeabi-v7a / arm64-v8a（Android 7.0+）** 与 **armeabi-v7a（Android 4~9）** 两个版本。
- 本仓库不提供源码；应用与文案版权归作者所有，APK 可免费下载安装用于个人收听，请勿二次打包、修改后分发或用于商业用途。

官方网站：<https://www.caicaiapp.com/radio/>

## 反馈

遇到问题或有功能建议，请在本仓库的 [Issues](https://github.com/haijiang2023/tingting-radio/issues) 中反馈，并尽量附上：机型、系统版本、电台地址、复现步骤。

**关键词**：网络电台、网络收音机、网络收音机 App、电台 App、收音机 App、在线广播、互联网电台、直播流电台、MP3 电台、M3U8 电台、HLS 电台、Android 电台播放器、墨水屏风格电台、免费无广告电台。

English keywords: internet radio, online radio, radio player, streaming radio, HLS radio, M3U8 radio, MP3 radio, Android radio app, free radio app, no ads.
