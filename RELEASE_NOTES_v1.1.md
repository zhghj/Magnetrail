# Magnetrail v1.1 发布说明

发布日期：2026-12-14

首个公开版本（品牌与包名已统一为 **Magnetrail / 磁轨**）。

## 安装包信息

| 项 | 值 |
|---|---|
| 包名 | `app.magnetrail` |
| versionCode / versionName | `2` / `1.1` |
| 最低 / 目标 SDK | 26 / 35 |
| ABI | `arm64-v8a`、`armeabi-v7a` |
| 大小 | 110,581,238 字节（约 105.5 MB） |
| SHA-256 | `999AB6C586669CF53B85570370AA07F98E9A9885A44B95CCE4E7910DE8A253EB` |
| 签名证书 SHA-256 | `aa84992c99caf0c623346761fb5af8269c6332c35c9f312292e07e3b05542c96` |

APK 不提交进 Git 仓库，请从本页的 Releases 资产下载。

## 安装注意

- 这是**全新包名**，与旧 `com.local.magnetbox` 并存；旧包的任务、设置、收藏和下载路径不会自动迁移。确认不再需要旧数据后，可以卸载旧包。
- HyperOS / MIUI 可能拦截「未知来源」或「纯净模式」安装：按系统提示给文件管理器授权，或在安全中心关闭纯净模式。
- 在部分 MIUI 设备上 `adb install` 非 debuggable 的 release 包会报 `INSTALL_FAILED_USER_RESTRICTED`，这是系统策略，与安装包无关；请用手机上的文件管理器安装。
- 首次启动会请求通知权限（前台下载服务需要）。

## 主要功能

- **磁力下载**：`magnet:?xt=urn:btih:…`（hex / base32），libtorrent 2.0.15.3，DHT + LSD + PEX，不依赖 tracker
- **任务管理**：进度、速度、连接/种子数、暂停/继续/移除；拿到元数据后默认只下视频，可逐个文件开关
- **后台下载**：前台服务 + 通知进度 + WakeLock，退后台/锁屏继续；断点续传
- **边下边看**：本地 `127.0.0.1` Range 服务按 piece 供给，可拖动到已下载区域；关播放器自动恢复并行下载
- **缓冲观看**：只拉目标视频进缓存，关闭播放器立即删除
- **播放器**：Media3/ExoPlayer，PiP、横屏沉浸、缓冲进度拖动、清晰度档位锁定、出错自动续播
- **内置浏览器**：多标签（最多 5 个，切换不重载）、地址栏、广告拦截三层、网页视频嗅探、长按链接、收藏/历史
- **字幕**：内置字幕轨、本地 `.srt`（UTF-8/GBK）、双语合并；离线 AI 字幕（SenseVoice，中/英/日/韩/粤）、ML Kit 翻译、实时字幕、批量生成
- **安全**：历史/收藏/任务用 Android Keystore AES-GCM 加密；本地流服务一次性令牌；备份关闭；WebView 无 JS 桥、文件访问关闭；播放器可选防截屏

## 已知限制

- 不支持任何 DRM（Widevine / PlayReady / ClearKey）；HLS `SAMPLE-AES` 明确拒绝
- 桌面目标只有 stub，iOS 目标未添加
- AI 字幕模型（约 228 MB）首次使用时从 hf-mirror 下载，不入 APK；翻译依赖 Google Play 服务
- 网页视频只识别有扩展名的直链（mp4/m3u8/mpd），`blob:` + MSE 流不支持
- 本地字幕只解析 `.srt`，`.ass/.ssa` 暂不支持；PGS/VobSub 图形字幕轨不解码
- 浏览器标签在进程被杀后不恢复；最多 5 个标签

## 许可

源码采用 Apache License 2.0，见 [`LICENSE`](LICENSE)；第三方组件与模型许可见 [`NOTICE.md`](NOTICE.md)。

本项目是通用 `magnet:` 下载工具，不提供、不索引、不推荐任何资源或站点。请仅下载你拥有版权或已获授权的内容。
