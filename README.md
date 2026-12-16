![XingLan](https://socialify.git.ci/CTZZG/XingLan/image?custom_description=%F0%9F%93%A1%E6%95%B0%E6%8D%AE%E6%BA%90%EF%BC%9AEmby%E3%80%81Jellyfin%E3%80%81Navidrome%E3%80%81Audiobookshelf%E3%80%81Kavita%E3%80%81WebDAV%E3%80%81OpenList%E3%80%81MusicFree%0A%F0%9F%8E%AC%E5%85%A8%E6%A8%A1%E6%80%81%EF%BC%9A4K%E5%BD%B1%E8%A7%86%E3%80%81IPTV%E7%9B%B4%E6%92%AD%E3%80%81%E6%97%A0%E6%8D%9F%E9%9F%B3%E4%B9%90%E3%80%81%E7%94%B5%E5%8F%B0%E3%80%81%E6%9C%89%E5%A3%B0%E4%B9%A6%E3%80%81%E7%94%B5%E5%AD%90%E4%B9%A6%E6%BC%AB%E7%94%BB&description=1&font=Bitter&forks=1&issues=1&logo=https%3A%2F%2Fraw.githubusercontent.com%2FCTZZG%2FXingLan%2Frefs%2Fheads%2Fmain%2Fxinglan_logo.png&name=1&pattern=Signal&stargazers=1&theme=Auto)

<p align="center">
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/v/release/CTZZG/XingLan?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=00d2ff" alt="Latest Release"></a>
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/downloads/CTZZG/XingLan/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=7c3aed" alt="Total Downloads"></a>
  <a href="https://github.com/CTZZG/xinglan-plugin-dev"><img src="https://img.shields.io/badge/%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97-xinglan--plugin--dev-ec4899" alt="Plugin Dev Guide"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android%20%E5%85%A8%E6%9E%B6%E6%9E%84-10b981" alt="Platform">
  <img src="https://img.shields.io/badge/%E9%9A%90%E7%A7%81-%E7%BA%AF%E6%9C%AC%E5%9C%B0%E5%AE%A2%E6%88%B7%E7%AB%AF%20%C2%B7%20%E6%97%A0%E8%87%AA%E8%90%A5%E9%81%A5%E6%B5%8B-f59e0b" alt="Local First">
</p>

**星澜（XingLan）** 是一款面向个人媒体玩家的全模态本地客户端。应用本身不提供任何媒体资源，连接你自建或挂载的 **Emby、Jellyfin、Navidrome、OpenSubsonic、Audiobookshelf、Kavita、WebDAV、OpenList / AList** 服务器或 **MusicFree** 音源插件后，就能在一个应用里观看 **4K/HDR 影视与 IPTV 直播**、收听 **Hi-Res 无损音乐、网络电台与有声书**、阅读 **EPUB/PDF 电子书与漫画**。

无需额外部署转码或扫库后端，支持多服务器同时挂载、按内容分区浏览与跨源搜索。账号密码与密钥仅加密保存在本机，无自营中转或遥测后台，仅在播放、同步或主动开启扩展功能时直连对应服务。

---

## 支持协议与核心特性

| 接入服务 / 协议 | 覆盖内容 | 主要能力 |
| :--- | :--- | :--- |
| **Emby / Jellyfin** | 影视 · 直播 · 音乐 · 电台 · 有声书 · 电子书 | 原生支持 Jellyfin 12.4 默认认证与老版 Emby、海报墙与继续观看同步、`.strm` 直链、外挂文本字幕、剧集连播、IPTV 直播与电台 |
| **Navidrome / OpenSubsonic** | Hi-Res 无损音乐 | `MD5 + Salt` 免明文密码登录、专辑/歌单/排行浏览、FLAC / ALAC / DSD / WAV 原盘直出、双语同步歌词、听歌记录上报 |
| **Audiobookshelf** | 有声书 · 电子书 | 多分类书库加载、多音轨合集内嵌章节时间轴、章节检索与排序、听书倍速记忆、服务端播放进度双向同步 |
| **Kavita** | EPUB / PDF · CBZ / CBR 漫画 | 多书库系列自动折叠、EPUB `CFI` 阅读位置同步、漫画分片滑窗预加载（支持条漫卷轴 / 日漫右翻 / 美漫左翻） |
| **WebDAV / OpenList (AList)** | 影视 · 音乐 · 有声书 · 电子书 · 漫画 | 自动识别 OpenList v3 与标准 WebDAV、自定义起始目录、302 直链请求头透传、`.strm` 解析、同目录及 `Subs/` 字幕歌词匹配 |
| **MusicFree 插件** | 在线/自建音源 · 双语歌词 | 兼容导入 MusicFree V1 / Baka V2 `.json` 订阅源与单文件 `.js` 插件，内置双语歌词匹配兜底 |
| **自定义插件 (`omnimedia_v1`)** | 影视 · 直播 · 音乐 · 电台 · 有声书 · 电子书 · 漫画 | 非标私有服务可通过单文件 `.js` 插件接入全部工作台，详见 **[星澜插件开发指南](https://github.com/CTZZG/xinglan-plugin-dev)** |

### 插件生态与自定义源

想把自己的私有媒体服、非标影视/直播源或自建书库接入星澜？可参考官方插件开发文档与离线校验工具：

- **[星澜插件开发指南](https://github.com/CTZZG/xinglan-plugin-dev)**：内含中文实战教程、`omnimedia_v1` 接口规范、`types.d.ts` 类型声明、起步模板与离线探测工具 `check_plugin.js --probe`。

### 日常体验与扩展支持

- **顺手的音视频播放**：基于 `libmpv` 内核，支持 4K HDR、亮度/音量/倍速手势与高帧率多泳道弹幕；音轨、字幕样式与时间轴同步集中在一个面板，支持记住单部影片的字幕选择。
- **沉浸阅读与后台续听**：内置 `foliate-js` EPUB 与 `pdfrx` PDF 渲染引擎，支持目录跳转、主题字号调节、书签批注与本地 TTS 朗读；支持通知栏播控与睡眠定时器。
- **按需开启的扩展服务**：TMDB 海报刮削、在线弹幕与 AI 字幕翻译均默认关闭，不主动连接第三方服务；需要时填入自己的密钥或兼容服务地址即可启用。
- **离线缓存与加密跨机备份**：支持将音乐、有声书、电子书和漫画缓存到本地离线使用（支持批量暂停、继续、失败筛选与一键重试，视媒体源支持情况，不提供在线影视下载）；支持导出使用自己密码加密的 `.xlbak` 本地备份包（含账号凭据，换机导入后可一键批量验证重连），也支持通过自建 WebDAV 同步播放阅读进度与媒体源配置（WebDAV 备份不含密码与密钥）。

---

## 应用界面预览

| 影视与直播 | 音乐与电台 | 书架与听书 | 我的工作台 |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/01_video.png" width="200" alt="影视与直播"> | <img src="screenshots/02_music.png" width="200" alt="音乐与电台"> | <img src="screenshots/03_bookshelf.png" width="200" alt="书架与听书"> | <img src="screenshots/04_me.png" width="200" alt="我的工作台"> |

---

## 下载与安装

本仓库用于发布安装包与版本公告，不包含客户端源码。安装时请从 Releases 的 `Assets` 列表下载 `.apk` 文件，无需下载源码压缩包。

- **[下载最新版](https://github.com/CTZZG/XingLan/releases/latest)** · [查看全部版本](https://github.com/CTZZG/XingLan/releases)

| 平台 | 架构 / 格式 | 当前版本 | 说明 |
| :--- | :--- | :--- | :--- |
| **Android** | `arm64-v8a` / `armeabi-v7a` / `x86_64` / `universal` | `v0.9.6` | 包名 `com.xinglan.media`（常规手机推荐 `arm64-v8a`，`24.6 MB`）；已装 `v0.9.4` / `v0.9.5` 下载同架构包可直接覆盖升级 |
| **Windows / macOS / Linux / TV / iOS** | — | 暂无正式安装包 | 以 Releases 实际提供的安装包为准 |

> **正式签名与完整性校验**（应用内「我的 → 关于与更新」默认对接本仓库检测更新；各版本 `Assets` 均附带 `SHA256SUMS.txt`）：
> - 正式签名证书 SHA-256：`B3:BD:CD:2F:B3:C5:C0:2B:7F:15:C1:88:11:E0:C5:09:72:18:96:4C:3C:7B:75:66:AE:F6:A8:33:24:2C:F1:25`
> - `XingLan-v0.9.6-arm64-v8a-release.apk`（`24.6 MB`）：`4aa6f872a462ccee9cf9cb6d97c5b6938f301fce8a69b92dd503957c0437f4c2`
> - `XingLan-v0.9.6-armeabi-v7a-release.apk`（`23.7 MB`）：`0aa5b3e5dcd728144b7b2b3e8a00f926617ede8407a59c32a084740793f6b0f3`
> - `XingLan-v0.9.6-x86_64-release.apk`（`25.8 MB`）：`1f855f4a0c18b6dceb2fee0fb43b4128e2688758ddd7653c4bc6ecd2afbfcc3f`
> - `XingLan-v0.9.6-universal-release.apk`（`63.2 MB`）：`cbef527de4ac886d1bb2c964d364562496a5c1c80449fcd61f0d0196d1205618`

### 近期更新（`v0.9.6`）

- **本地 `.xlbak` 加密跨机备份与一键批量验证**：在「我的 → 备份与恢复」设置自己的备份密码即可导出 `.xlbak` 本地加密备份包，完整打包媒体源配置、加密账号凭据与播放阅读进度；换手机导入后无需几十个服务逐一点开登录，直接一键批量验证连接（自动识别原账号保留进度，需要确认账号或检查证书的服务会单独列出，同一主机自动排队防限流，中途可随时取消）。
- **多源批量管理与离线缓存批控**：媒体源超过 8 个时自动显示搜索框与按协议分组列表；支持进入多选模式一键批量删除多个媒体源、批量切换同类型服务的内容展示模式；离线缓存页面新增全部暂停、全部继续、「失败」状态筛选与一键重试。
- **清爽的三级设置分层与返回导航**：重新梳理「我的」与设置菜单结构——「我的」首页不再堆放长串服务器列表，清晰划分为「媒体源与插件、离线缓存、备份与恢复、功能设置、关于与更新」五大入口；「备份与恢复」专注本地加密备份与 WebDAV 同步，字幕与 AI 翻译、弹幕与屏蔽、TMDB 刮削、HTTP 代理各归独立子页面，从三级设置点返回严格回到上一级菜单，不再直接跳回首页；修复播放器内开关弹幕与设置页配置不同步的问题。
- **下拉菜单交互与剧集连播打磨**：重写影视、音乐、书架顶部的媒体源切换及页内下拉菜单——点击或轻滑菜单外任意空白处即可立即收起，同时彻底拦截点击和滚动穿透，支持握持边缘多指触控、屏幕旋转自动收起与键盘/遥控器闭环选择；修复部分 Emby 大合集跨条目分片导致选集列表不全的问题，优化影片完播标记、最后一集自动退出与触控操作栏显隐细节。

[查看 v0.9.6 完整更新日志与升级说明](https://github.com/CTZZG/XingLan/releases/tag/v0.9.6)

---

## Star 趋势

[![Stargazers over time](https://starchart.cc/CTZZG/XingLan.svg?variant=adaptive)](https://starchart.cc/CTZZG/XingLan)

---

## 声明

- **纯客户端工具**：星澜（XingLan）是免费的本地播放与阅读客户端，用于连接你自行配置的媒体服务器或插件源；应用本身不提供、托管或分发任何媒体内容。
- **数据与网络连接**：星澜不设自营中转或遥测服务器。登录凭据加密保存在本机，播放、同步、刮削与更新检查均由设备直连你配置或主动开启的服务（启用第三方服务前请留意其隐私政策）。
- **合规使用**：应用内访问的一切内容均来自用户自行接入的服务，请确保所连接的服务与内容符合当地法律法规，相关责任由使用者自行承担。
