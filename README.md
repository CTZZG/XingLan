![XingLan](https://socialify.git.ci/CTZZG/XingLan/image?custom_description=%F0%9F%93%A1%E6%95%B0%E6%8D%AE%E6%BA%90%EF%BC%9AEmby%E3%80%81Jellyfin%E3%80%81Navidrome%E3%80%81Audiobookshelf%E3%80%81Kavita%E3%80%81WebDAV%E3%80%81OpenList%E3%80%81MusicFree%0A%F0%9F%8E%AC%E5%85%A8%E6%A8%A1%E6%80%81%EF%BC%9A4K%E5%BD%B1%E8%A7%86%E3%80%81IPTV%E7%9B%B4%E6%92%AD%E3%80%81%E6%97%A0%E6%8D%9F%E9%9F%B3%E4%B9%90%E3%80%81%E7%94%B5%E5%8F%B0%E3%80%81%E6%9C%89%E5%A3%B0%E4%B9%A6%E3%80%81%E7%94%B5%E5%AD%90%E4%B9%A6%E6%BC%AB%E7%94%BB&description=1&font=Bitter&forks=1&issues=1&logo=https%3A%2F%2Fraw.githubusercontent.com%2FCTZZG%2FXingLan%2Frefs%2Fheads%2Fmain%2Fxinglan_logo.png&name=1&pattern=Signal&stargazers=1&theme=Auto)

<p align="center">
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/v/release/CTZZG/XingLan?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=00d2ff" alt="Latest Release"></a>
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/downloads/CTZZG/XingLan/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=7c3aed" alt="Total Downloads"></a>
  <a href="https://github.com/CTZZG/xinglan-plugin-dev"><img src="https://img.shields.io/badge/%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97-xinglan--plugin--dev-ec4899" alt="Plugin Dev Guide"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android%20arm64--v8a-10b981" alt="Platform">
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

- **顺手的音视频播放**：基于 `libmpv` 内核，支持 4K HDR、亮度/音量/倍速手势与高帧率多泳道弹幕；音轨、字幕样式与时间轴同步集中在一个面板，随手可调。
- **沉浸阅读与后台续听**：内置 `foliate-js` EPUB 与 `pdfrx` PDF 渲染引擎，支持目录跳转、主题字号调节、书签批注与本地 TTS 朗读；支持通知栏播控与睡眠定时器。
- **按需开启的扩展服务**：TMDB 海报刮削与在线弹幕默认关闭，不主动连接第三方服务；需要时填入自己的密钥或自建服务地址即可启用。
- **离线缓存与 WebDAV 备份**：支持将音乐、有声书、电子书和漫画缓存到本地离线使用（视媒体源支持情况，不提供在线影视下载）；支持通过自建 WebDAV 备份播放阅读进度与媒体源配置（不含密码与密钥）。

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
| **Android** | `arm64-v8a` / `armeabi-v7a` / `x86_64` / `universal` | `v0.9.4` | 包名 `com.xinglan.media`（常规手机推荐 `arm64-v8a`，24.0 MB）；已装 `v0.9.3` 可直接覆盖升级 |
| **Windows / macOS / Linux / TV / iOS** | — | 暂无正式安装包 | 以 Releases 实际提供的安装包为准 |

> `v0.9.4` APK SHA-256：`85c21750b697e206dfd550bfd2bbb192fa95a928965cd2b760d6aefca0c48f9a`（每个版本均附带 `SHA256SUMS.txt` 供校验；应用内「我的 → 功能设置 → 版本检查」默认对接本仓库检测更新）。

### 近期更新（`v0.9.4`）

- **Emby 播放稳定性**：修复视频还没真正播出来就误判「已播完」的问题；超时或中途断流直接提示失败，不乱跳下一集、不清零原进度；优化同源 HTTPS 连接与重试（保持正常证书校验）。
- **Jellyfin 12.4 适配**：直接支持 Jellyfin 12.4 默认认证，不用再去服务端开旧版兼容开关（保留老版 Emby 兼容）；修复部分音乐直连路径和外挂文本字幕加载。
- **播放器面板与实测信息**：音轨、字幕、样式与时间轴同步整合到同一面板；播放信息区分服务端流信息与实测解码/画面参数（没测到标「未确认」，不把「硬解优先」直接显示成已硬解）；切线失败可重试，单线路隐藏多余换线按钮。
- **继续观看与安静续听**：从首页或详情页点续播准确带上原片源、季集和进度，「下一集」不再显示假进度条，手动切季后不会跳回旧季；音乐冷启动恢复上次队列和断点，不会突然自动出声。
- **添加媒体源引导**：新增按「看影视 / 听音乐 / 读书听书」分类引导；配置保存、登录验证、媒体库读取三步状态分开提示，遇到空库或拉取失败可单独重试。
- **片库浏览与进度隔离**：WebDAV 首次进入直达设好的起始目录；修复音乐与书架的部分翻页、筛选和重复目录问题；换服务器或换账号不再沿用旧进度（仅改名不受影响）。
- **TMDB 海报刮削**：设置里支持填写自己申请的 TMDB v3 API Key 或 v4 Read Token 并测试连通性（需自行申请，内附官网跳转入口）；自动联网刮削默认关闭，可按媒体源单独开启。
- **本地与在线弹幕**：优先加载同目录同名 XML 弹幕；在线弹幕默认关闭，手动开启后可填自己申请的弹弹play `AppId`/`AppSecret`（附申请入口）或自建兼容地址。
- **Navidrome 听歌记录**：支持向已挂载的 Navidrome 上报听歌记录，并在界面查看最近一次上报到 Navidrome 的状态；如需同步到 Last.fm 或 ListenBrainz，在 Navidrome 网页端绑定即可。
- **离线缓存调整**：下线在线影视下载功能（旧视频下载任务也不再继续拉取），不影响正常在线播放缓冲；音乐、有声书、电子书和漫画仍可按媒体源支持情况正常离线缓存。
- **歌单与备份保护**：修复普通文件夹、音乐分类和合集可能被当成歌单误删的问题；WebDAV 恢复备份遇到不同账号或媒体源冲突时会先隔离并提示确认，避免历史进度串号。

[查看 v0.9.4 完整更新日志与升级说明](https://github.com/CTZZG/XingLan/releases/tag/v0.9.4)

---

## Star 趋势

[![Stargazers over time](https://starchart.cc/CTZZG/XingLan.svg?variant=adaptive)](https://starchart.cc/CTZZG/XingLan)

---

## 声明

- **纯客户端工具**：星澜（XingLan）是免费的本地播放与阅读客户端，用于连接你自行配置的媒体服务器或插件源；应用本身不提供、托管或分发任何媒体内容。
- **数据与网络连接**：星澜不设自营中转或遥测服务器。登录凭据加密保存在本机，播放、同步、刮削与更新检查均由设备直连你配置或主动开启的服务（启用第三方服务前请留意其隐私政策）。
- **合规使用**：应用内访问的一切内容均来自用户自行接入的服务，请确保所连接的服务与内容符合当地法律法规，相关责任由使用者自行承担。
