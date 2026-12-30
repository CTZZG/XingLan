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

- **顺手的音视频播放**：基于 `libmpv` 内核，支持 4K HDR、四边毛玻璃播控栏、实时网速与编码信息展示、一键视频截图、双模字幕（简洁文本 / ASS 原生特效切换）及带高能热力图的弹幕舞台；音轨、字幕样式与时间轴同步集中在一个面板，手机平放退出视频后也能自动平稳回到竖屏。
- **沉浸阅读与后台续听**：内置 `foliate-js` EPUB 与 `pdfrx` PDF 渲染引擎，支持目录跳转、主题字号调节、书签批注与本地 TTS 朗读；支持通知栏播控与睡眠定时器。
- **按需开启的扩展服务**：TMDB 海报刮削、在线弹幕（支持多源顺延容灾、四模式独立鉴权与远程订阅，公开示例模板见 [`docs/danmaku_sources.json`](docs/danmaku_sources.json)）与 AI 双语字幕实时翻译均默认关闭，不主动连接第三方服务；需要时填入自己的密钥或兼容服务地址即可启用。
- **离线缓存与加密跨机备份**：支持将音乐、有声书、电子书和漫画缓存到本地离线使用（支持批量暂停、继续、失败筛选与一键重试，视媒体源支持情况，不提供在线影视下载）；支持导出使用自己密码加密的 `.xlbak` 本地备份包（含账号凭据，换机导入后可一键批量验证重连），也支持通过自建 WebDAV 同步播放阅读进度与媒体源配置（WebDAV 备份不含密码与密钥）。

---

## 应用界面预览

| 影视与直播 | 音乐与电台 | 书架与听书 | 我的工作台 |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/01_video.png" width="200" alt="影视与直播"> | <img src="screenshots/02_music.png" width="200" alt="音乐与电台"> | <img src="screenshots/03_bookshelf.png" width="200" alt="书架与听书"> | <img src="screenshots/04_me.png" width="200" alt="我的工作台"> |

---

## 下载与安装

本仓库用于发布安装包与版本公告，不包含客户端源码。安装时请从 Releases 的 `Assets` 列表下载 `.apk` 文件，无需下载源码压缩包。

- **[下载最新版](https://github.com/CTZZG/XingLan/releases/latest)** · [查看全部版本](https://github.com/CTZZG/XingLan/releases) · [v1.1.2 推荐下载 (`arm64-v8a`)](https://github.com/CTZZG/XingLan/releases/download/v1.1.2/XingLan-v1.1.2-arm64-v8a-release.apk)

| 平台 | 架构 / 格式 | 当前版本 | 说明 |
| :--- | :--- | :--- | :--- |
| **Android** | `arm64-v8a` / `armeabi-v7a` / `x86_64` / `universal` | `v1.1.2` | 包名 `com.xinglan.media`（常规手机推荐 `arm64-v8a`，`27.9 MB`）；已装 `v0.9.4` ～ `v1.1.1` 下载同架构包可直接覆盖升级 |
| **Windows / macOS / Linux / TV / iOS** | — | 暂无正式安装包 | 以 Releases 实际提供的安装包为准 |

> **正式签名与完整性校验**（应用内「我的 → 关于与更新」默认对接本仓库检测更新；各版本 `Assets` 均附带 `SHA256SUMS.txt`）：
> - 正式签名证书 SHA-256：`B3:BD:CD:2F:B3:C5:C0:2B:7F:15:C1:88:11:E0:C5:09:72:18:96:4C:3C:7B:75:66:AE:F6:A8:33:24:2C:F1:25`
> - `XingLan-v1.1.2-arm64-v8a-release.apk`（`27.9 MB`）：`488759c55f20ef14b5e143e0d49bdd88c3e501457c44e717b4fe70c2f5110af2`
> - `XingLan-v1.1.2-armeabi-v7a-release.apk`（`27.0 MB`）：`1faedbb68b9c3bb1876fe61507eb88f650f5709deb49e83a83213d4cb70d6e4f`
> - `XingLan-v1.1.2-x86_64-release.apk`（`29.1 MB`）：`4696531cd5d77f02b30ca67810b405f34db0b902ef52ba883fe7b5bb81f0101e`
> - `XingLan-v1.1.2-universal-release.apk`（`72.9 MB`）：`1126564e32f51552059aa349373cb269ca6af556d7d2293a1e971d9cd1beb17f`

### 近期更新（`v1.1.2`）

- **冷启动首帧零阻塞再提速**：新增 `FirstFrameSettledGate` 将 WebView 预热、续播刷新与后台水合延后至首帧真实上屏静默期后，多源实测冷启中位耗时压降至 `503ms`（`p99` 中位 `65ms`），同步优化多源聚合搜索资源竞争与按源过滤体验。
- **IPTV 直播、VOD 快开与 MPEG-DASH 桥接**：新增本地 MPEG-DASH → HLS v7 无损桥接，强化播放租约代理持久复用、DNS 缓存、伪装/Gzip `#EXTM3U` 嗅探、兼容 UA `403` 自动重试与跨域凭据剥离，并提升剧集连播与直播切台首帧守护稳定性。
- **弹幕字幕联动与界面打磨**：修复切集与双模字幕切换下的弹幕竞态与重复加载问题，完善播控 HUD、音乐歌词联动及短横屏高字号自适应布局。
- **书架工作台与 `foliate-js` 阅读器升级**：新增书架视图持久化、6 种排序、格式角标、续读快捷条与 Kavita 多卷专属选卷抽屉；全后端阅读器统一底栏「界面」面板并支持防自锁 3×3 热区定制；修补 `foliate-js` 的 `GB18030/GBK` ZIP 编码、伪 `.cbr` 识别、缺失 Manifest 插图直读与外链/脚本沙盒净化。

[查看 v1.1.2 完整更新日志与升级说明](https://github.com/CTZZG/XingLan/releases/tag/v1.1.2)
---

## Star 趋势

[![Stargazers over time](https://starchart.cc/CTZZG/XingLan.svg?variant=adaptive)](https://starchart.cc/CTZZG/XingLan)

---

## 声明

- **纯客户端工具**：星澜（XingLan）是免费的本地播放与阅读客户端，用于连接你自行配置的媒体服务器或插件源；应用本身不提供、托管或分发任何媒体内容。
- **数据与网络连接**：星澜不设自营中转或遥测服务器。登录凭据加密保存在本机，播放、同步、刮削与更新检查均由设备直连你配置或主动开启的服务（启用第三方服务前请留意其隐私政策）。
- **合规使用**：应用内访问的一切内容均来自用户自行接入的服务，请确保所连接的服务与内容符合当地法律法规，相关责任由使用者自行承担。
