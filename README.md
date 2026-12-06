<p align="center"><img src="assets/brand-icon.svg" width="88" alt="映川"></p>

# 映川 · 客户端下载

映川（YingChuan）支持站源浏览、搜索、播放、追剧、历史与下载，也可由 Windows 客户端向局域网内的手机浏览器提供访问。当前统一采用映川 V2A 品牌；本页截图来自用户提供的历史客户端，版本以各自发布记录为准。

| 仓库 | 用途 |
| --- | --- |
| [站源订阅](https://github.com/yingchuan-media/yingchuan-sources) | 四类可选站源配置及检测结果 |
| 本仓库 | 安装包、功能说明、实际截图与公开反馈 |

## 下载

[当前发布](https://github.com/yingchuan-media/yingchuan-releases/releases)。0.1.4 的 Android 三架构、Windows x64、macOS ARM64 和 iOS 统一放在下方同一个发布页。macOS 使用 ad-hoc 签名且未经公证；iOS 提供未签名 IPA／应用 ZIP，需自行签名后安装。普通 Android 手机优先选择 arm64-v8a，32 位 ARM 选择 armeabi-v7a，x86_64 设备选择 x86_64。

<!-- release-stable:start -->

### 正式版 0.1.5

[版本与更新说明](https://github.com/yingchuan-media/yingchuan-releases/releases/tag/app-v0.1.5) · 提交 `86cd36e273be3dbe822017a86d7850d3a7d094b1` · 云端运行 #47470027636，尝试 1

| 文件 | 下载 |
| --- | --- |
| BUILD_METADATA.json | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/BUILD_METADATA.json) |
| SHA256SUMS.txt | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/SHA256SUMS.txt) |
| yingchuan-0.1.5-arm64-v8a.apk | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-arm64-v8a.apk) |
| yingchuan-0.1.5-armeabi-v7a.apk | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-armeabi-v7a.apk) |
| yingchuan-0.1.5-ios-unsigned-app.zip | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-ios-unsigned-app.zip) |
| yingchuan-0.1.5-ios-unsigned.ipa | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-ios-unsigned.ipa) |
| yingchuan-0.1.5-macos-arm64.dmg | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-macos-arm64.dmg) |
| yingchuan-0.1.5-macos-arm64.zip | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-macos-arm64.zip) |
| yingchuan-0.1.5-windows-x64.exe | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-windows-x64.exe) |
| yingchuan-0.1.5-windows-x64.zip | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-windows-x64.zip) |
| yingchuan-0.1.5-x86_64.apk | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/app-v0.1.5/yingchuan-0.1.5-x86_64.apk) |

#### 功能改动

- 新增电影、剧集、短剧、动漫、综艺五大发现站源（接入豆瓣推荐／热榜、Bangumi 每日放送与短剧聚合目录），支持多级筛选、分页加载及聚合跨站线路匹配起播。
- 新增豆瓣数据源、豆瓣图片代理、Bangumi 接口与图片代理配置入口，并接入夸克／UC／百度／阿里云盘与 WebDAV／AList／Emby／Jellyfin 个人媒体库浏览和播放。
- 采用 Apple 设计规范与液态玻璃视觉层次重构客户端主题、圆角、悬浮导航、菜单与排版体系，保留深色、浅色与跟随系统切换。
- 新增进度条缩略图预览、播放代理路由、播放线路批量测速、片头广告检测、便携用户数据、封面模糊、老板键、Windows 小窗吸附、色彩调节及合并联合搜索。

#### Bug 修复

- 修复五大发现站源默认未高亮首分类及点击一级分类误报「当前分类不可用」的问题，修复电影「全部」默认仅返回极少片源及单页不足 25 条时提前断页的问题。
- 修复豆瓣跨站聚合匹配因 `cacheTime` 配置指纹不一致导致已导入站源被全部误拒的问题，并提升百站级并发搜源调度、直链优先过滤与并发轻量探活速度。
- 修复点播起播阶段画面闪烁、加载文案长期停留在「正在匹配播放源」及多线路失效时连续自动切线闪屏的问题。
- 修复 HLS 关键帧偏移或切集打断旧跳转后，视频已正常播放但仍残留「正在跳转进度」提示的问题。
- 精简移除同看、本地语音识别与双语字幕、实验存储导出等不稳定模块，统一账号权限与配置边界。

<!-- release-stable:end -->

<!-- release-android5-stable:start -->

### Android 5.1 兼容版 0.1.5

[版本与更新说明](https://github.com/yingchuan-media/yingchuan-releases/releases/tag/android5-v0.1.5) · 提交 `4e8cc291f2bed82afbc14650614b77cbe7d93f04` · 云端运行 #47613653802，尝试 1

| 文件 | 下载 |
| --- | --- |
| BUILD_METADATA.json | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/android5-v0.1.5/BUILD_METADATA.json) |
| SHA256SUMS.txt | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/android5-v0.1.5/SHA256SUMS.txt) |
| yingchuan-0.1.5-arm64-v8a.apk | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/android5-v0.1.5/yingchuan-0.1.5-arm64-v8a.apk) |
| yingchuan-0.1.5-armeabi-v7a.apk | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/android5-v0.1.5/yingchuan-0.1.5-armeabi-v7a.apk) |
| yingchuan-0.1.5-x86_64.apk | [下载](https://github.com/yingchuan-media/yingchuan-releases/releases/download/android5-v0.1.5/yingchuan-0.1.5-x86_64.apk) |

#### 功能改动

- 新增电影、剧集、短剧、动漫、综艺五大发现站源（接入豆瓣推荐／热榜、Bangumi 每日放送与短剧聚合目录），支持多级筛选、分页加载及聚合跨站线路匹配起播。
- 新增豆瓣数据源、豆瓣图片代理、Bangumi 接口与图片代理配置入口，并接入夸克／UC／百度／阿里云盘与 WebDAV／AList／Emby／Jellyfin 个人媒体库浏览和播放。
- 采用 Apple 设计规范与液态玻璃视觉层次重构客户端主题、圆角、悬浮导航、菜单与排版体系，保留深色、浅色与跟随系统切换。
- 新增进度条缩略图预览、播放代理路由、播放线路批量测速、片头广告检测、便携用户数据、封面模糊、老板键、Windows 小窗吸附、色彩调节及合并联合搜索。

#### Bug 修复

- 修复五大发现站源默认未高亮首分类及点击一级分类误报「当前分类不可用」的问题，修复电影「全部」默认仅返回极少片源及单页不足 25 条时提前断页的问题。
- 修复豆瓣跨站聚合匹配因 `cacheTime` 配置指纹不一致导致已导入站源被全部误拒的问题，并提升百站级并发搜源调度、直链优先过滤与并发轻量探活速度。
- 修复点播起播阶段画面闪烁、加载文案长期停留在「正在匹配播放源」及多线路失效时连续自动切线闪屏的问题。
- 修复 HLS 关键帧偏移或切集打断旧跳转后，视频已正常播放但仍残留「正在跳转进度」提示的问题。
- 精简移除同看、本地语音识别与双语字幕、实验存储导出等不稳定模块，统一账号权限与配置边界。

<!-- release-android5-stable:end -->

<!-- release-preview:start -->

### 预览版

当前没有单独的预览发布。

<!-- release-preview:end -->

## 功能

| 功能 | 使用说明 |
| --- | --- |
| 浏览与搜索 | 按站源及实际分类浏览内容，使用关键词搜索、联合搜索、筛选和排序；内置 B站、红果、影视、影视2、奈飞入口 |
| 应用内播放 | 查看详情、选集播放、切换实际可用的画质和线路，支持进度定位、倍速、音量、画面比例、全屏及 Windows 小窗 |
| 追剧与历史 | 管理想看、在看、已看等追剧状态，通过观看历史继续播放，支持搜索和批量管理 |
| 下载与离线 | 选择剧集和实际可下载画质，管理下载队列、暂停、继续、取消和重试，查看下载记录及本地媒体 |
| 字幕与弹幕 | 选择媒体提供的字幕或导入本地字幕；支持已适配站源的弹幕及显示、字号、密度等设置，具体能力随来源而异 |
| 局域网浏览器 | 在客户端开启网页访问，其他设备使用浏览器完成配对后访问；站源请求与媒体处理由主机客户端承担 |
| 主题与布局 | 浅色、深色主题及横竖布局；宽屏使用侧边导航，竖屏提供发现、追剧、历史、设置四个入口，下载位于设置中 |
| 播放诊断 | 查看媒体信息、缓冲和读取状态，并在更多诊断中查看当前播放请求地址；可获得的指标取决于平台和后端 |

可用内容与画质取决于来源实际返回结果，以及账号、会员、地区和媒体权限。客户端不提供内容授权，不绕过登录、付费或加密保护。

## 实际截图

以下为用户提供的实际客户端截图，依次展示宽屏首页、播放器、下载管理、深色竖屏、浅色竖屏与设置。保留原图，未作界面重绘、裁剪或效果合成；尺寸和文件摘要见[截图信息](screenshots/metadata.json)。

### 宽屏浏览

![深色宽屏首页](screenshots/desktop-home.png)

### 播放器

![实际客户端播放器](screenshots/desktop-player.png)

### 下载管理

![下载管理实际页面](screenshots/downloads.png)

### 竖屏与主题

<table>
  <tr>
    <th>深色竖屏</th>
    <th>浅色竖屏</th>
    <th>设置</th>
  </tr>
  <tr>
    <td><img src="screenshots/portrait-dark.png" width="260" alt="竖屏深色主题"></td>
    <td><img src="screenshots/portrait-home.png" width="260" alt="竖屏浅色主题"></td>
    <td><img src="screenshots/portrait-settings.png" width="260" alt="竖屏设置及下载入口"></td>
  </tr>
</table>

## 开始使用

1. Windows 下载 EXE，或将 ZIP 完整解压后启动；Android 下载对应架构的 APK，按系统提示安装后打开。
2. 在发现页选择站源，浏览分类或搜索内容；选择视频后查看详情、选集并播放。
3. 需要离线观看时，从内容菜单选择下载；竖屏可从设置进入下载管理。
4. 需要用其他设备的浏览器访问时，在设置的数据同步分类开启局域网页面，按客户端显示的地址与配对流程连接。主机客户端需保持运行。

从本仓库发布页或客户端检查更新下载安装包，按实际签名与发布身份选择安装方式。ZIP 中的 `data`、DLL 和其他资源属于运行所需文件，不要只复制其中的 EXE。

## 发布与更新说明

云端构建先在源码仓库发布完整安装包，验证源码标签并逐附件下载校验成功后，再同步本仓库；两边附件字节、版本、签名和说明保持一致。每次说明记录该版本的功能改动与 Bug 修复，公开附件再次下载验证后更新上方对应渠道，保留实际截图；同版本全部平台使用同一发布页和共用清单。

同步失败时保留已成功的源码 Release 和可能的目标草稿，不删除旧发布，不自动覆盖同名标签。提交、PR 或合并不会自动触发构建。历史本地发布按元数据明确标记来源，不能据此推断新的云端流程已经验收。

## 版本与验证

0.1.4 的安装包来自源码提交 `f1969f8bc7bfbf943e2444dfc18108a9b883d811`、GitHub Actions #43205737464，尝试 1。本次将原同批文件汇总至一个 Release，没有重新编译；两仓全部十一附件均逐项下载并核对文件大小和 SHA-256，原始两份构建元数据及摘要保存在聚合元数据中。Android 使用既定固定证书，Windows 提供便携 EXE 和完整运行目录 ZIP。

原构建运行在跨仓同步阶段因 HTTP 401 失败，后续已手动完成发布并更新发布凭据；原运行失败状态保留。本次请手动下载、安装；聚合不改变已有自动安装的校验条件。macOS 未经公证，iOS 需自行签名。

构建、包身份及摘要校验不代表全功能或物理设备验收；全量 Flutter 预检有断言失败及超时，Android／TV、macOS 和 iOS 的物理设备、本版 Windows 安装包运行验收尚未完成。本地验证使用合成资料并禁用站源图片；本页保留的历史截图不能作为本次设备验收证明。

## 问题反馈

可在 [Issues](https://github.com/yingchuan-media/yingchuan-releases/issues) 反馈问题。请提供客户端版本、设备与系统版本、操作步骤、预期结果和实际表现；涉及画面问题时可附截图。

提交前请移除账号、令牌、配对码、个人文件路径和带授权参数的播放地址。第三方组件的许可证随运行包提供。
