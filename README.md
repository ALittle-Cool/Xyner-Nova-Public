<p align="center"><img src="assets/nova-logo.svg" width="96" alt="Xyner Nova Logo"></p>

<h1 align="center">Xyner Nova</h1>

<p align="center">Android 多应用增强模块 · 界面定制 · 功能设置 · 云备份与共享</p>

<p align="center">
  <a href="https://github.com/ALittle-Cool/Xyner-Nova-Public/releases">下载与更新</a> ·
  <a href="https://github.com/ALittle-Cool/Xyner-Nova-Public/issues/new/choose">问题反馈</a> ·
  <a href="https://github.com/ALittle-Cool/Xyner-Nova-Public/discussions">交流问答</a> ·
  <a href="SUPPORT.md">使用帮助</a>
</p>

Xyner Nova 通过 Xposed 框架为已接入的 Android 应用提供界面与交互定制、实用功能和配置管理。各应用的功能独立设置，实际可用项目会随宿主版本、适配情况和账号权益变化。

本仓库是 Xyner Nova 的公开介绍、反馈交流与发行入口。下载 APK 后仍需符合应用内的账号与功能资格要求。

## 下载与版本

| 项目 | 信息 |
| --- | --- |
| 当前发行 | **1.0.30（81） · 正式版** |
| 发布页 | [Xyner Nova 1.0.30](https://github.com/ALittle-Cool/Xyner-Nova-Public/releases/tag/v1.0.30) |
| APK 下载 | [Xyner-Nova-1.0.30.apk](https://github.com/ALittle-Cool/Xyner-Nova-Public/releases/download/v1.0.30/Xyner-Nova-1.0.30.apk) |
| 文件大小 | 30,469,827 字节（约 29.06 MiB） |
| 应用包名 | `cn.xyner.nova` |
| 最低系统 | Android 9（API 28） |
| 框架要求 | 兼容 Xposed 的运行环境；模块声明最低 Xposed API 93 |
| APK 架构 | arm64-v8a、armeabi-v7a、x86、x86_64 |
| 界面语言 | 中文 / English，跟随系统语言 |

SHA-256：

```text
69621d33dd106f2364494c1f6220ee1f9e8721968a386908679d7a3cba52d9e4
```

可以使用发布附件中的 [SHA256SUMS.txt](https://github.com/ALittle-Cool/Xyner-Nova-Public/releases/download/v1.0.30/SHA256SUMS.txt) 核对 APK。请在 **Assets** 中下载 APK；GitHub 自动提供的 Source code 压缩包是本介绍仓库的文件。

## 主要功能

| 场景 | 功能举例 |
| --- | --- |
| 陌陌 | 防撤回与系统提示、媒体保存、定位、自动化发送、聊天气泡和底栏外观、主动 AI 工具 |
| 微信 | 视频号媒体保存、朋友圈原图上传、好友 wxid 徽章（可单独关闭）与联系人列表、步数倍增、主页顶栏与浮动底栏、会话分组及切换动效、自定义折叠、微信主题作品创建及本地导入导出、字体与图标调整、头像外观、头像工作室及主页“＋”入口显示开关、密友隐藏、独立提示音和振动、标题快捷操作与旧版名单同步、朋友圈关键词及好友选择、自动任务管理；伴侣人设、独立记忆、社区角色与回复白黑名单，支持本地试聊及逐条点选发送的手动建议、语音转写、原声转发、收藏录音转发与聊天语音保存为 MP3；朋友圈防撤回、评论防撤回及本机缓存可见性提供独立开关，主页及好友个人页支持查看已缓存动态并继续翻页；微信 8.0.80 的 Flutter 好友相册支持缓存显示和防撤回（arm64-v8a） |
| 抖音与抖音极速版 | 作品发布地点（支持显示城市）、IP 属地和发布时间，支持字段、位置及样式定制并兼容隐藏原生组件；顶部 Tab 与分享提示、Live 图集保存、快捷悬浮条、独立设置 Nova 自动翻页和启动时开启原生连播、当前视频临时恢复 1×、两侧长按倍速、可选的点赞和关注确认、播放手势、私聊井号文本转语音、私聊／评论语音替换及社区语音来源、收藏语音分享到素材社区；评论样式选择；极速版支持赚钱入口及红包挂件隐藏和透明度，长按加速后保持隐藏；续火花选人支持最近会话、关注与粉丝；两个应用分别适配。普通版支持密友来信提醒和菜单手势；开启去除更新弹窗后同时屏蔽强制更新提示 |
| Soul | 虚拟定位与账号独立坐标、动态筛选、聊天列表“＋”菜单隐藏人员管理、清除未读快捷入口与最近互动栏隐藏、聊天隐私与消息工具、原生文字复制限制解除、语音收藏与替换、统一管理聊天／评论／瞬间的文字转语音、每日免费福利与当日状态、气泡外观；聊天视频保存与 HTML 记录导出、AI 建议逐条点选发送及单条编辑、翻译／总结；伴侣人设、每对象独立记忆、社区角色、本地试聊及普通语音转写建议；关键词与 AI 自动回复支持对象选择、回复延迟及白黑名单，关键词可限制每对象累计次数；接收消息类型过滤、可搜索记录与类型隐藏恢复、截图录屏解限、闪照转普通图片、自定义主页计数、主页访客与资料性别展示；官方 6.38.0、6.43.0 与 6.46.0 适配，菜单提供 SO 状态及版本不匹配提醒；环境检测优化仅支持 arm64-v8a |
| TikTok | 地区与匹配运营商、无水印保存与下载限制解除、自动倍速与翻页、内容筛选、双击与长按控制、沉浸式全屏、顶部频道及拍摄入口隐藏、原生预留间距移除、本人主页本地计数、广告／升级／插入拦截 |
| 小红书 | Live 照片去水印保存并保留动态播放 |
| 百度贴吧 | 自动签到与新关注补签，支持账号和日期隔离 |
| 红果短剧 | 右侧控件、上下控件与全屏按钮分别隐藏，底部商城及赚钱／福利入口分别隐藏，播放手势、暂停控制与自动最高画质选项，7.4.5.32 新设置页支持 Nova 菜单 |
| 快手与快手极速版 | 无水印图片／视频保存、解除普通视频下载限制、首页／发现与精选推荐筛选 |
| 功能准备 | 宿主菜单单行进度、按状态分组的准备详情、固定的重新检查和复制报告入口（可复制进度、未就绪项目和处理建议）、未就绪原因与徽章、内容自适应详情、宿主与 Nova 的版本及版本码、重新检查、离线就绪状态、重开指引和可独立关闭的准备轻提示；局部安装未完成不等于整个功能不可用；检测到旧版 Xyner 同时加载时提醒 |
| 系统公告 | 每次正常打开 Nova 首页展示最新 HTML 公告，授权入口跳过 |
| Nova 更新 | 新版提醒、手动检查先显示检查结果，点击立即更新后打开下载窗口、跨宿主提醒同步、后台下载与断点续传、另存安装包及小米、红米和 POCO 安装兼容与失败重试 |
| 首页与 App 列表 | 标题右侧的适配下载入口、蓝青底栏图标与轮流形变动效；液态玻璃底栏（Android 13 及以上硬件加速设备）；紧凑反馈／更新／开通会员入口；已安装的 App 优先显示；优先显示已有缓存，后台更新列表并保留滚动位置，结合当前 Nova 版本，推荐同包变体中兼容的已验证版本 |
| 账号 | 登录、二级密码与授权管理、靓号查看及绑定管理、宿主内每日签到入口、连签与积分兑换 |
| 多邻国 | Max 显示与答题功能，支持故事课连续继续及电台听力判断题无视错题 |
| 云备份 | 创建和管理宿主设置、业务记录及关联资源备份，支持合并或覆盖恢复；需要云备份资格。加密本地备份可由同一 Nova 账号恢复，独立于云备份额度 |
| 共享社区 | 发布、搜索、预览、导入和撤回可共享的配置、规则及任务模板 |
| 素材社区 | 图片／表情／语音／人设分类、搜索、预览、评论、点赞与收藏；支持宿主选用、收藏语音分享及 Soul／微信聊天助手直接选择角色，发布／下载／完整预览／试听需云备份资格 |

新云备份排除音频和视频资源。每个资源压缩封装后最多 10 MiB，整份上传包最多 64 MiB。自动备份、Soul／微信伴侣自动回复和红果自动最高画质默认关闭；社区导入的自动任务默认停用。

## 宿主接入范围

下面列出当前版本已注册的宿主范围。**接入范围不等于所有功能均可用，也不保证任意版本或分身环境都兼容**；请以应用内的功能列表、授权提示和适配结果为准。

| 应用 | 包名 |
| --- | --- |
| 微信 | `com.tencent.mm` |
| 陌陌 | `com.immomo.momo` |
| 抖音 | `com.ss.android.ugc.aweme` |
| 抖音极速版 | `com.ss.android.ugc.aweme.lite` |
| 红果短剧 | `com.phoenix.read` |
| 快手 | `com.smile.gifmaker` |
| 快手极速版 | `com.kuaishou.nebula` |
| 小红书 | `com.xingin.xhs` |
| 番茄小说 | `com.dragon.read` |
| 番茄畅听 | `com.xs.fm` |
| 百度贴吧 | `com.baidu.tieba` |
| 七猫免费小说 | `com.kmxs.reader` |
| 盐言故事 | `com.zhihu.vip.android` |
| 多邻国 | `com.duolingo` |
| ES 文件浏览器 | `com.estrongs.android.pop` |
| 皮皮虾 | `com.sup.android.superb` |
| 皮皮搞笑 | `cn.xiaochuankeji.zuiyouLite` |
| 最右 | `cn.xiaochuankeji.tieba` |
| 西瓜视频 | `com.ss.android.article.video` |
| Soul | `cn.soulapp.android` |
| TikTok | `com.zhiliaoapp.musically` |

## 安装与使用

1. 从 [Releases](https://github.com/ALittle-Cool/Xyner-Nova-Public/releases) 下载 APK，并安装或覆盖更新 Xyner Nova。
2. 在已正确安装的 Xposed / LSPosed 环境中启用模块，为需要使用的宿主勾选作用域。设备是否需要 Root、框架如何安装，以所用框架的官方说明为准。
3. 打开 Nova，按应用内提示登录并完成资格确认。自动授权遇到问题时，可复制宿主显示的六位配对码，登录 Nova 后，从账号列表进入“配对码授权”并输入或粘贴，再核对应用和设备。旧账号申请开放时，符合条件的旧账号可从登录页提交申请并查询结果；申请条件与开放状态以页面提示为准。
4. 彻底结束需要使用的宿主应用，再重新打开；进入该宿主的 Nova 设置入口，按需启用功能。
5. 更新模块后如提示仍加载旧版本，确认框架启用了当前 Nova，再彻底结束并重开宿主。更多排查步骤见 [使用帮助](SUPPORT.md)。

## 最新更新

1.0.30

- [适配] 适配抖音 41.6.0，更新清爽界面、密友分享和热启动广告处理。
- [适配] 适配抖音极速版 41.6.0，更新图集转视频保存。
- [适配] 适配番茄免费小说 7.4.9.32。
- [适配] 适配番茄畅听 6.8.6.32。
- [适配] 适配百度贴吧 23.0.1.0。
- [适配] 适配红果免费短剧 7.4.9.32。
- [适配] 适配快手 14.11.20.51705。
- [适配] 适配快手极速版 14.11.20.12170。
- [适配] 适配小红书 9.59.0。
- [适配] 适配皮皮虾 6.7.0。
- [适配] 适配西瓜视频 10.9.0。
- [适配] 适配皮皮搞笑 2.99.413。
- [适配] 适配最右 7.5.10。
- [适配] 适配七猫免费小说 8.13.5。
- [适配] 适配 Soul 6.46.0，更新语音动态发布。
- [适配] 适配陌陌 9.23.8，更新去开屏广告。
- [新增] 新增 HTML 系统公告，每次正常打开 Nova 时展示，授权入口跳过。
- [修复] 修复部分应用适配进度显示 0/0 的问题。
- [修复] 修复抖音及极速版图集图片格式错误、保存失败却提示成功，以及下载提示显示资源编号的问题。
- [修复] 修复抖音退出密友聊天后未自动隐藏的问题。
- [修复] 修复微信密友冷启动隐藏状态失效、误恢复手动隐藏的聊天，以及显示命令遗漏密码验证的问题。
- [修复] 修复微信下载重定向的文件名与扩展名，同名文件自动编号保存。
- [优化] 优化微信自动查看原图时的连续翻页响应。

## English

- [Compatibility] Updated Douyin 41.6.0 support for the clean interface, close-friend sharing, and warm-start ad handling.
- [Compatibility] Updated Douyin Lite 41.6.0 support for saving photo collections as videos.
- [Compatibility] Updated support for Fanqie Novel 7.4.9.32.
- [Compatibility] Updated support for Fanqie Changting 6.8.6.32.
- [Compatibility] Updated support for Baidu Tieba 23.0.1.0.
- [Compatibility] Updated support for Hongguo Short Drama 7.4.9.32.
- [Compatibility] Updated support for Kuaishou 14.11.20.51705.
- [Compatibility] Updated support for Kuaishou Lite 14.11.20.12170.
- [Compatibility] Updated support for Xiaohongshu 9.59.0.
- [Compatibility] Updated support for Pipixia 6.7.0.
- [Compatibility] Updated support for Xigua Video 10.9.0.
- [Compatibility] Updated support for Pipigaoxiao 2.99.413.
- [Compatibility] Updated support for Zuiyou 7.5.10.
- [Compatibility] Updated support for Qimao Novel 8.13.5.
- [Compatibility] Updated voice-post publishing support for Soul 6.46.0.
- [Compatibility] Updated splash-ad removal support for MOMO 9.23.8.
- [Added] Added HTML announcements when Nova opens normally; authorization entry points skip them.
- [Fixed] Fixed adaptation progress showing 0/0 in some apps.
- [Fixed] Fixed incorrect gallery image formats, false save-success messages, and resource numbers appearing in download messages in Douyin and Douyin Lite.
- [Fixed] Fixed close-friend chats remaining visible after exiting in Douyin.
- [Fixed] Fixed WeChat close-friend visibility after a cold start, unintended restoration of manually hidden chats, and missing password verification for the reveal command.
- [Fixed] Fixed filenames and extensions for redirected WeChat downloads; duplicate filenames now receive numbered suffixes.
- [Improved] Improved consecutive image-swiping responsiveness when automatically viewing original images in WeChat.

素材社区规则：所有用户可浏览素材列表；发布、下载、完整预览和语音试听需要云备份权限。普通用户每份素材不超过 1MiB，默认每天可分享 10 份；无云备份权限用户可点赞、收藏，评论默认关闭，以当前规则为准。发布违法违规内容将直接封禁整个 Nova 账号。

完整版本说明与下载文件见 [全部 Releases](https://github.com/ALittle-Cool/Xyner-Nova-Public/releases)。

## 反馈与交流

功能建议和使用问答可以不提供日志。反馈崩溃或宿主适配问题时建议附上复现后的 LSPosed 日志；需要进一步定位时可能请你补充日志。上传前请移除私人信息。

- **故障反馈**：[提交 Bug](https://github.com/ALittle-Cool/Xyner-Nova-Public/issues/new?template=bug_report.yml)，提供版本、复现步骤与实际表现。
- **版本兼容**：[提交宿主适配反馈](https://github.com/ALittle-Cool/Xyner-Nova-Public/issues/new?template=compatibility_report.yml)，注明宿主包名、版本和设备环境。
- **功能建议**：[提交建议](https://github.com/ALittle-Cool/Xyner-Nova-Public/issues/new?template=feature_request.yml)，描述使用场景与期望效果。
- **使用问答**：[Q&A](https://github.com/ALittle-Cool/Xyner-Nova-Public/discussions/categories/q-a)；**设置经验与分享**：[Discussions](https://github.com/ALittle-Cool/Xyner-Nova-Public/discussions)。
- **交流导航**：[欢迎交流与反馈指引](https://github.com/ALittle-Cool/Xyner-Nova-Public/discussions/2)；**本版本交流**：[1.0.30 讨论](https://github.com/ALittle-Cool/Xyner-Nova-Public/discussions/241)。

反馈前请搜索已有话题；截图和报告请先移除账号凭据、联系方式与聊天内容。查看 [反馈说明](SUPPORT.md) 和 [安全问题报告方式](SECURITY.md)。

维护者：[ALittle-Cool](https://github.com/ALittle-Cool)。可以在仓库的 **Watch → Custom** 中订阅 Releases，接收版本发布通知。
