![XingLan](https://socialify.git.ci/CTZZG/XingLan/image?custom_description=%F0%9F%93%A1%E6%95%B0%E6%8D%AE%E6%BA%90%EF%BC%9AEmby%E3%80%81Jellyfin%E3%80%81Navidrome%E3%80%81Audiobookshelf%E3%80%81Kavita%E3%80%81WebDAV%E3%80%81OpenList%E3%80%81MusicFree%0A%F0%9F%8E%AC%E5%85%A8%E6%A8%A1%E6%80%81%EF%BC%9A4K%E5%BD%B1%E8%A7%86%E3%80%81IPTV%E7%9B%B4%E6%92%AD%E3%80%81%E6%97%A0%E6%8D%9F%E9%9F%B3%E4%B9%90%E3%80%81%E7%94%B5%E5%8F%B0%E3%80%81%E6%9C%89%E5%A3%B0%E4%B9%A6%E3%80%81%E7%94%B5%E5%AD%90%E4%B9%A6%E6%BC%AB%E7%94%BB&description=1&font=Bitter&forks=1&issues=1&logo=https%3A%2F%2Fraw.githubusercontent.com%2FCTZZG%2FXingLan%2Frefs%2Fheads%2Fmain%2Fxinglan_logo.png&name=1&pattern=Signal&stargazers=1&theme=Auto)

<p align="center">
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/v/release/CTZZG/XingLan?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=00d2ff" alt="Latest Release"></a>
  <a href="https://github.com/CTZZG/XingLan/releases"><img src="https://img.shields.io/github/downloads/CTZZG/XingLan/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&color=7c3aed" alt="Total Downloads"></a>
  <a href="https://github.com/CTZZG/xinglan-plugin-dev"><img src="https://img.shields.io/badge/%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%8C%87%E5%8D%97-xinglan--plugin--dev-ec4899" alt="Plugin Dev Guide"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Android%20arm64--v8a-10b981" alt="Platform">
  <img src="https://img.shields.io/badge/%E9%9A%90%E7%A7%81-%E7%BA%AF%E6%9C%AC%E5%9C%B0%E5%AE%A2%E6%88%B7%E7%AB%AF%20%C2%B7%20%E6%97%A0%E8%87%AA%E8%90%A5%E9%81%A5%E6%B5%8B-f59e0b" alt="Local First">
</p>

**星澜（XingLan）** 是一款专为个人媒体爱好者打造的轻量级全模态媒体聚合客户端。应用本身不提供任何媒体资源，通过统一接入用户自建或挂载的媒体服务器（如 **Emby、Jellyfin、Navidrome、OpenSubsonic、Audiobookshelf、Kavita、WebDAV、OpenList / AList** 以及 **MusicFree** 兼容音源插件），在一套客户端内原生覆盖 **4K/HDR 影视点播、IPTV 电视直播、Hi-Res 无损音乐、网络广播电台、多章节有声书、EPUB/PDF 电子书与漫画**。

无需额外部署中间转码或扫库后端，支持挂载多个服务器、按内容类型分区、自定义排序和跨源搜索。星澜不设自营媒体转发或遥测后端；凭据保存在本机加密存储。播放、同步及元数据等功能仅按需连接你配置或手动启用的服务。

---

## 核心特性与支持协议

| 接入服务 / 插件协议 | 覆盖媒体模态 | 核心能力亮点 |
| :--- | :--- | :--- |
| **Emby / Jellyfin** | 影视 · 直播 · 音乐 · 电台 · 有声书 | 适配 **Jellyfin 12.4 默认认证**（使用标准授权头，无需开启旧版认证，同时保留旧 Emby 兼容）；继续观看精准透传片源/季集/续播点、同源 HTTPS 证书校验连接重试、`.strm` 直链与外挂文本字幕读取、剧集上下集切换与自动连播、IPTV 直播与电台缓冲优化 |
| **Navidrome / OpenSubsonic** | Hi-Res 无损音乐 | `MD5 + Salt` 免明文密码认证、专辑/歌单/排行榜浏览、FLAC / ALAC / DSD / WAV 等原盘直出、逐行双语同步滚动歌词；支持向已挂载的 Navidrome 上报听歌事件（可在 Navidrome 网页端绑定 Last.fm / ListenBrainz） |
| **Audiobookshelf** | 有声书 · 电子书 | 动态多分类书库加载、多音轨合集内嵌章节时间轴、章节检索与排序、听书倍速记忆、服务端毫秒级播放进度双向同步（含防零进度误覆盖保护） |
| **Kavita** | EPUB / PDF 电子书 · CBZ / CBR 漫画 | 多书库系列自动折叠归档、EPUB `CFI` 精确阅读锚点同步、漫画前后分片滑窗预加载（支持条漫卷轴 / 日漫右翻 / 美漫左翻） |
| **WebDAV / OpenList (AList)** | 影视 · 音乐 · 有声书 · 电子书 · 漫画 | 自动识别 OpenList v3 REST 与标准 WebDAV `PROPFIND`、首次浏览遵循配置的起始目录、网盘 302 防盗链请求头透传、`.strm` 自动解包、同目录及 `Subs/` 外挂字幕/歌词匹配，可选启用本地 TMDB 海报匹配 |
| **MusicFree 插件生态** | 在线/自建音源 · 双语歌词 | 兼容导入 MusicFree V1 / Baka V2 `.json` 订阅源与单文件 `.js` 插件，内置双语歌词自动匹配兜底 |
| **自定义全模态插件 (`omnimedia_v1`)** | 影视 · 直播 · 音乐 · 电台 · 有声书 · 电子书 · 漫画 | 任何非 Emby 私有或自研服务均可通过单文件 `.js` 插件开箱接入全部工作台，详见 **[星澜插件开发指南](https://github.com/CTZZG/xinglan-plugin-dev)** |

### 插件生态与自定义源开发

想要将自己的私有媒体服、非标影视/直播源、自建有声书/电子书站或聚合服务接入星澜？请访问官方独立插件开发文档与离线校验工具仓库：

- **星澜插件开发指南与 AI Skill 工具包**：**[https://github.com/CTZZG/xinglan-plugin-dev](https://github.com/CTZZG/xinglan-plugin-dev)**
  - 内含完整中文开发教程（含**非 Emby 全模态服务同时接入影视、直播、音乐、电台与有声书**的端到端实战指南）、`omnimedia_v1` 字段级数据契约与沙箱 SDK 手册；
  - 提供开箱即用的 TypeScript 类型声明（`types.d.ts`）、3 套标准起步模板与零外部依赖的 Node 离线契约探测 CLI（`check_plugin.js --probe`），并可直接克隆为本地 AI 编程代理 Skill。

### 播放、扩展服务与数据安全边界

- **音视频播放与信息面板**：底层基于 `libmpv`，将音轨、字幕选择、样式与同步集中于同一面板；播放信息明确区分服务端给出的线路信息与播放器实测的解码/画面数据（未测到即显示「未确认」，不把「硬解优先」当成已硬解）；连接超时或流提前结束时明确提示失败，不误判完播、不自动跳下一集、不用临时 `0` 覆盖续播点；切线失败可重试，单线路不展示无效换线入口。
- **沉浸阅读工作台**：内置 `foliate-js` EPUB 排版引擎与 `pdfrx` 高帧率 PDF 渲染器，支持目录跳转、主题配色、字号行距调节、书签批注与本地 TTS 朗读。
- **按需开启的第三方集成（默认不自动联网）**：
  - **TMDB 刮削**：设置内提供跳转官网申请/查看凭据入口，支持填写 v3 API Key 或 v4 Read Token 并测试连接（应用不会代为自动申请）；自动联网匹配默认关闭，可按媒体源单独启用。
  - **弹幕匹配**：优先读取视频目录内的同名 XML；使用弹弹play 官方接口时可填入开发者 `AppId` 与 `AppSecret`（附申请入口），也可填写兼容接口的自建地址；在线匹配默认关闭，需用户主动开启。
  - **Last.fm / ListenBrainz**：星澜仅将听歌事件上报给已挂载的 Navidrome，由用户在 Navidrome 网页端绑定第三方账号；界面显示的是**最近一次向该媒体服务器上报的回执**，不代表 Last.fm 已绑定，也不代表第三方一定收到了记录。
- **后台续播与离线策略**：支持 Android 通知栏媒体控制、睡眠定时器及音乐原队列/断点恢复（冷启动恢复状态时不自动出声）；音乐、有声书、电子书和漫画仍按来源能力支持离线；**v0.9.4 起移除在线影视下载入口（旧待下载任务也不继续拉取视频），不影响在线播放时的正常临时缓冲**。
- **媒体源引导、歌单保护与 WebDAV 备份**：新挂载可按「我要看／听／读」快速找入口，将「保存配置」「账号验证成功」「已读取媒体库」分开展示并支持空库/读取失败单独重试；换服或换账号不沿用旧源进度（单纯改名不受影响）；普通目录、音乐分类和合集在未确认是实际歌单时不会被删除；WebDAV 恢复遇到账号或来源冲突时先隔离或由用户确认，不直接把历史进度套到另一账号上（密码与密钥仅留存本机加密存储，绝不导出）。

---

## 应用界面预览

| 影视与直播 | 音乐与电台 | 书架与听书 | 我的工作台 |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/01_video.png" width="200" alt="影视与直播"> | <img src="screenshots/02_music.png" width="200" alt="音乐与电台"> | <img src="screenshots/03_bookshelf.png" width="200" alt="书架与听书"> | <img src="screenshots/04_me.png" width="200" alt="我的工作台"> |

---

## 下载与安装

本仓库只提供下载安装包和版本公告，不包含客户端源码。请从 Releases 的资产列表下载 APK，不需要下载 GitHub 自动生成的源码压缩包。

- **[下载最新版](https://github.com/CTZZG/XingLan/releases/latest)** · [查看全部版本](https://github.com/CTZZG/XingLan/releases)

| 平台 | 架构 / 格式 | 当前状态 | 说明 |
| :--- | :--- | :--- | :--- |
| **Android** | `arm64-v8a` (`.apk`) | 已发布 (`v0.9.4`) | 应用包名 `com.xinglan.media`，APK 已做 16 KB 对齐；从本仓库的 `v0.9.3` 可直接覆盖升级 |
| **Windows / macOS / Linux / TV / iOS** | — | 暂无正式安装包 | 以 Releases 实际提供的资产为准 |

> 每个 Release 均附带 `SHA256SUMS.txt` 摘要校验文件，可核对下载文件是否与发布时一致；应用内「我的 → 功能设置 → 版本检查」默认对接本仓库 `CTZZG/XingLan` 检测更新。

### 近期更新亮点（`v0.9.4`）

- **Emby 播放与 Jellyfin 12.4**：不再把底层提前发出的「播放中」当成已起播，超时或流提前结束时明确报错，不误判完播、不误跳集、不用临时 `0` 覆盖续播点，并在符合条件的同源 HTTPS 线路上改进校验连接与重试；适配 Jellyfin 12.4 默认认证与标准授权头（无需开启旧版认证），修复部分音乐直连与外挂文本字幕读取。
- **播放器面板与续播/续听体验**：音轨、字幕选择、样式和同步集中至同一面板；播放信息区分服务端线路信息与播放器实测解码/画面数据（未测到显示「未确认」）；切线失败支持重试且单线路隐藏无效换线入口；修复首页/详情续播透传、「下一集」假进度与换季回跳，音乐冷启动恢复队列与断点时不自动出声。
- **媒体源管理、离线边界与备份安全**：新增「我要看／听／读」挂载引导并拆分「保存配置 / 账号验证成功 / 已读取媒体库」状态与重试；修复部分音乐/书架翻页筛选与 WebDAV 首次起始目录，换服/换账号隔离旧进度；移除在线影视下载（不影响在线播放临时缓冲，音乐/有声书/电子书/漫画离线照常）；保护普通目录/分类/合集不被当作歌单误删，WebDAV 恢复遇冲突先隔离确认。
- **TMDB、弹幕与 Navidrome 上报透明化**：TMDB（支持 v3 Key / v4 Token 测试，不代申请）与弹幕在线匹配（本地同名 XML 优先，支持弹弹play 开发者凭据或自建兼容地址）均默认关闭、按需开启；Navidrome 听歌上报仅展示该媒体服务器的最近回执，不代表第三方 Last.fm / ListenBrainz 已绑定或收录。

[查看 v0.9.4 完整分模块更新与安装说明](https://github.com/CTZZG/XingLan/releases/tag/v0.9.4)

---

## Star 趋势

[![Stargazers over time](https://starchart.cc/CTZZG/XingLan.svg?variant=adaptive)](https://starchart.cc/CTZZG/XingLan)

---

## 声明

- **星澜（XingLan）** 是一款免费的纯本地客户端工具，旨在帮助用户便捷地连接与管理自行配置的 Emby、Jellyfin、Navidrome、OpenSubsonic、Audiobookshelf、Kavita、WebDAV、OpenList、AList、IPTV 及自定义插件服务。星澜不提供、托管或分发媒体资源。按媒体源能力，用户可以在自己的设备上保存支持离线使用的媒体。
- 本应用不设星澜自营的媒体转发或遥测后端。播放、登录、进度同步、元数据匹配与版本检查等请求按使用场景由设备发往对应服务。启用第三方服务前，请查看该服务的数据处理规则。
- 本应用仅为通用技术播放与阅读工具，您通过本应用访问或播放的一切内容均来源于您自行配置的第三方或私有服务。请确保所连接服务及其内容符合您所在国家或地区的法律法规，因使用不当或违规内容引发的任何法律责任概由用户自行承担，与本应用无关。
