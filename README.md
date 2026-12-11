![XingLan](https://socialify.git.ci/CTZZG/XingLan/image?custom_description=%F0%9F%93%A1%E6%95%B0%E6%8D%AE%E6%BA%90%EF%BC%9AEmby%E3%80%81Jellyfin%E3%80%81Navidrome%E3%80%81Audiobookshelf%E3%80%81Kavita%E3%80%81WebDAV%E3%80%81OpenList%E3%80%81MusicFree%0A%F0%9F%8E%AC%E5%85%A8%E6%A8%A1%E6%80%81%EF%BC%9A4K%E5%BD%B1%E8%A7%86%E3%80%81IPTV%E7%9B%B4%E6%92%AD%E3%80%81%E6%97%A0%E6%8D%9F%E9%9F%B3%E4%B9%90%E3%80%81%E7%94%B5%E5%8F%B0%E3%80%81%E6%9C%89%E5%A3%B0%E4%B9%A6%E3%80%81%E7%94%B5%E5%AD%90%E4%B9%A6%E6%BC%AB%E7%94%BB&description=1&font=Bitter&forks=1&issues=1&logo=https%3A%2F%2Fraw.githubusercontent.com%2FCTZZG%2FXingLan%2Frefs%2Fheads%2Fmain%2Fxinglan_logo.png&name=1&pattern=Signal&stargazers=1&theme=Auto)

<p align="center">
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/v/release/CTZZG/XingLan?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=00d2ff" alt="Latest Release"></a>
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/downloads/CTZZG/XingLan/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=7c3aed" alt="Total Downloads"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android%20arm64--v8a-10b981" alt="Platform">
  <img src="https://img.shields.io/badge/%E9%9A%90%E7%A7%81-%E7%BA%AF%E6%9C%AC%E5%9C%B0%E5%AE%A2%E6%88%B7%E7%AB%AF%20%C2%B7%20%E9%9B%B6%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86-f59e0b" alt="Local First">
</p>

**星澜（XingLan）** 是一款专为个人媒体爱好者打造的轻量级全模态媒体聚合客户端。应用本身不提供任何媒体资源，通过统一接入用户自建或挂载的媒体服务器（如 **Emby、Jellyfin、Navidrome、OpenSubsonic、Audiobookshelf、Kavita、WebDAV、OpenList / AList** 以及 **MusicFree** 兼容音源插件），在一套客户端内原生覆盖 **4K/HDR 影视点播、IPTV 电视直播、Hi-Res 无损音乐、网络广播电台、多章节有声书、EPUB/PDF 电子书与漫画**。

无需额外部署任何中间转码或扫库后端，支持多服务器自由挂载、按模态分流展示、自定义排序与跨源并发聚合搜索。纯本地直连架构，所有凭证加密存储于本机安全区，不会收集、上传或中转任何个人信息与服务器数据。

---

## 核心特性与支持协议

| 接入服务 / 插件协议 | 覆盖媒体模态 | 核心能力亮点 |
| :--- | :--- | :--- |
| **Emby / Jellyfin** | 影视 · 直播 · 音乐 · 电台 · 有声书 | 继续观看同步、海报墙与分类媒体库浏览、单实例按需开启视频/音乐/全模态、`.strm` 网盘直链透传、外挂字幕枚举、剧集上下集快捷切换与自动连播、IPTV 直播与广播电台低延迟缓冲优化 |
| **Navidrome / OpenSubsonic** | Hi-Res 无损音乐 | `MD5 + Salt` 免明文密码认证、专辑/歌单/排行榜浏览、FLAC / ALAC / DSD / WAV 等原盘直出、逐行双语同步滚动歌词与播放记录回写 |
| **Audiobookshelf** | 有声书 · 电子书 | 动态多分类书库加载、多音轨合集内嵌章节时间轴、章节检索与排序、听书倍速记忆、服务端毫秒级播放进度双向同步 |
| **Kavita** | EPUB / PDF 电子书 · CBZ / CBR 漫画 | 多书库系列自动折叠归档、EPUB `CFI` 精确阅读锚点同步、漫画前后分片滑窗预加载（支持条漫卷轴 / 日漫右翻 / 美漫左翻） |
| **WebDAV / OpenList (AList)** | 影视 · 音乐 · 有声书 · 电子书 · 漫画 | 自动识别 OpenList v3 REST 与标准 WebDAV `PROPFIND`、网盘 302 防盗链请求头透传、`.strm` 自动解包、同目录及 `Subs/` 外挂字幕/歌词匹配、纯客户端本地 TMDB 海报刮削 |
| **MusicFree 插件生态** | 在线/自建音源 · 双语歌词 | 兼容导入 MusicFree V1 / Baka V2 `.json` 订阅源与单文件 `.js` 插件，内置双语歌词自动匹配兜底 |

### 播放与使用体验

- **音视频硬解内核**：底层基于 `libmpv` 硬解渲染，支持 4K HEVC / AV1、HDR 色调映射、多音轨与双语字幕实时样式调节、高帧率多泳道弹幕舞台、左侧亮度 / 右侧音量 / 双击快进快退 / 长按倍速手势及自动横屏旋转控制。
- **沉浸阅读工作台**：内置 `foliate-js` EPUB 排版引擎与 `pdfrx` 高帧率 PDF 渲染器，支持目录跳转、主题配色、字号行距调节、书签批注与本地 TTS 朗读。
- **后台锁屏与离线缓存**：完整接入 Android 系统通知栏媒体会话控制、队列混排与渐隐睡眠定时器；支持断点续传离线下载、按源统计空间占用与仅 Wi-Fi 下载保护。
- **跨端配置同步**：支持通过用户自建 WebDAV 一键备份与合并恢复播放进度、书架阅读状态与脱敏挂载配置（密码与密钥仅留存本机加密保险箱，绝不明文外传）。

---

## 应用界面预览

| 影视与直播 | 音乐与电台 | 书架与听书 | 我的工作台 |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/01_video.png" width="200" alt="影视与直播"> | <img src="screenshots/02_music.png" width="200" alt="音乐与电台"> | <img src="screenshots/03_bookshelf.png" width="200" alt="书架与听书"> | <img src="screenshots/04_me.png" width="200" alt="我的工作台"> |

---

## 下载与安装

- **GitHub Releases 正式发布页**：[前往下载最新版本](https://github.com/CTZZG/XingLan/releases)

| 平台 | 架构 / 格式 | 当前状态 | 说明 |
| :--- | :--- | :--- | :--- |
| **Android** | `arm64-v8a` (`.apk`) | 已发布 (`v0.9.2`) | 应用包名 `com.xinglan.media`，支持 Android 8.0 – Android 16（含 16KB 页大小对齐适配） |
| **Windows / macOS / Linux / TV / iOS** | 桌面端与大屏安装包 | 规划适配中 | 后续版本陆续打包发布 |

> 每个 Release 均附带 `SHA256SUMS.txt` 摘要校验文件，下载后可核对文件 SHA-256 指纹确保安装包完整无篡改；也可在应用内「我的 → 应用设置 → 版本检查」配置更新源检测新版本。

### 近期更新亮点（`v0.9.2`）

- 新增 Android 原生播放内核生命周期守护与主界面退后台热保留机制，彻底修复退后台及跨模态快速切换有声书/电台/直播时的偶发闪退。
- 优化 Emby / IPTV 直播流与网络广播电台起播缓冲策略、慢速线路自动切换及 Android 零拷贝硬解输出。
- 优化多章节有声书长列表加载、时长校准、章节搜索与正倒序切换体验，纯净展示实时电台播放界面。
- 新增剧集播放器上一集 / 下一集快捷切换、播完 5 秒自动连播下一集提示、末集播完自动退出及设置项开关。

---

## Star 趋势

[![Stargazers over time](https://starchart.cc/CTZZG/XingLan.svg?variant=adaptive)](https://starchart.cc/CTZZG/XingLan)

---

## 声明

- **星澜（XingLan）** 是一款免费的纯本地客户端工具，旨在帮助用户便捷地连接与管理自行配置的 Emby、Jellyfin、Navidrome、OpenSubsonic、Audiobookshelf、Kavita、WebDAV、OpenList、AList、IPTV 及自定义插件服务。本应用本身不托管、不存储、不制作也不分发任何音视频、图书或链接资源。
- 本应用严格遵循本地优先与隐私保护原则，**不设任何中心化业务后端，不会收集、存储或上传用户的任何个人信息、账号凭证或观看/收听记录**。所有网络通信均由您的设备直接与您自行配置的目标服务器交互。
- 本应用仅为通用技术播放与阅读工具，您通过本应用访问或播放的一切内容均来源于您自行配置的第三方或私有服务。请确保所连接服务及其内容符合您所在国家或地区的法律法规，因使用不当或违规内容引发的任何法律责任概由用户自行承担，与本应用无关。
