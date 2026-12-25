<div align=center>
<img  src="https://raw.githubusercontent.com/chenfan0/fideo-live-record/main/src/renderer/src/assets/images/light/logo.png" />
</div>

> [!TIP]
> **需要持续维护的海外平台直播自动录制工具？**
>
> 欢迎使用全新重写的正式版 **[VodKeep](https://www.vodkeep.com/zh/)**（原生支持 **macOS / Windows**，已上架 **[微软应用商店 Microsoft Store](https://apps.microsoft.com/detail/9n94943b40qg)** ｜ **[官方 GitHub](https://github.com/vodkeep/vodkeep)**）：
> - **专注 15 个海外平台**：Twitch、YouTube Live、TikTok Live、Kick、Instagram Live、BIGO Live、ツイキャス（TwitCasting）、SHOWROOM、ニコ生（Niconico Live）、ミクチャ（MixChannel）、ふわっち（Whowatch）、17LIVE、CHZZK、SOOP、PandaLive。
> - **核心升级**：后台自动检测开播（屏幕变暗/锁屏时照常录制）、原画质本地 `.mp4` + 可自由开关的 `.ass` 实时弹幕字幕、Chrome/Edge 扩展一键同步登录态。
> - **清晰边界**：免费版支持 **1 个房间不限时、无水印**；纯本地运行（手动休眠或合上笔记本盖子会暂停，唤醒联网后自动续监），不支持补录已结束且无回放的直播。
> - *说明：VodKeep 不包含抖音、B站、虎牙、斗鱼等国内平台；国内平台需求请继续参考本开源旧仓库。*

## ✋🏻 简介
这是一个基于`React` `Ffmpeg` `Electron` `Shadcn`, `FRP` 的**直播录制软件**。支持监控直播，可以帮助用户简单便捷的对直播进行录制并保存为MP4格式的视频。

官方网站（已升级迁移至 VodKeep）：[https://www.vodkeep.com/zh/](https://www.vodkeep.com/zh/)

## 已支持平台
- [x] [YouTube](https://www.youtube.com/)
- [x] [Twitch](https://www.twitch.tv/)
- [x] [TikTok](https://www.tiktok.com/live/)
- [x] [抖音](https://live.douyin.com/)
- [x] [快手](https://live.kuaishou.com/)
- [x] [B站](https://live.bilibili.com/)
- [x] [网易 CC](https://cc.163.com/)
- [x] [花椒](https://www.huajiao.com/)
- [x] [微博](https://weibo.com/l/wblive/p/show/1022:2321325052506609680949)
- [x] [斗鱼](https://www.douyu.com/)
- [x] [淘宝](https://tbzb.taobao.com/)
- [x] [Bigo](https://www.bigo.tv/)
- [x] [YY](https://www.yy.com/)
- [x] [虎牙](https://www.huya.com/)
- [x] [京东](https://lives.jd.com/?gx=RnAomTM2bDTeycsRqY1xDB5XAqGk-_s&gxd=RnAowmELOTLbyMkU_td0X9meMe1XxD0&ad_od=share&utm_source=androidapp&utm_medium=appshare&utm_campaign=t_335139774&utm_term=Wxfriends#/26510406?origin=2&appid=jdzb&sharer=jd_69imfpj372dqx7&user=zO8hBVAu84FG84VVLu%2BpjzHlo69Mkg6%2B)
- [x] [时光](https://www.rengzu.com/)
- [x] [陌陌](https://web.immomo.com/player/liveBroadcast.html#/liveBroadcast?roomid=14799927435342&src=m71000-rcmdtype999-linkmode1-seat1-modeid0-mid96765286)
- [x] [17LIVE](https://17.live/en/live)
- [x] [小红书](https://www.xiaohongshu.com/)
- [x] [AcFun](https://live.acfun.cn/)
- [x] [畅聊](https://www.tlclw.com/)
- [x] [vv直播](https://h5webcdn-pro.vvxqiu.com/)
- [x] [克拉克拉](https://live.kilakila.cn/)


## 📚 使用说明
#### 🔧 安装
- 进入 [Release](https://github.com/chenfan0/fideo-live-record/releases) 下载对应操作系统版本并安装即可。
#### 🔨 Mac显示文件已损坏
- 在终端输入以下命令即可
```shell
sudo xattr -r -d com.apple.quarantine /Applications/Fideo.app
```
#### 💉 windows报病毒
- 直接忽略即可

#### 🔓 下载时被浏览器屏蔽
- 尝试更换浏览器下载

#### 🍪 如何获取cookie
- [获取cookie教程](https://www.bilibili.com/video/BV1G24y1o75g/?spm_id_from=333.337.search-card.all.click&vd_source=7175c3866fe9ca259066ef7898056268)

#### 🛰 如何微信推送
- 微信推送的功能使用的是 [息知](https://xz.qqoq.net/) 的API，需要自行注册账号并获取API Key。
- 在默认设置中填入 **息知** 的API Key即可。

#### 📱 网页操作
- 获取激活并输入激活码，然后启动该功能即可在手机访问网页进行软件操作。

## ❓ 如何在本地运行？
```shell
pnpm install
```
```shell
pnpm debug
```
## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=chenfan0/fideo-live-record&type=Date)](https://star-history.com/#chenfan0/fideo-live-record&Date)

## 免责申明
“fideo-live-record”软件仅供个人学习和研究使用。使用本软件时，用户必须遵守相关平台的服务条款和所在国家/地区的法律法规。用户对因使用本软件而产生的所有行为和后果负责，包括但不限于法律责任和财务责任。开发者不对因使用、修改或再发布本软件而导致的任何直接或间接损害承担任何责任。

**软件修改和再发布**

用户可以根据开源许可协议修改和再发布本软件，但需明确标注修改后的版本与原始版本的区别，并不得暗示修改后的版本与原开发者有任何关联。因他人修改和再发布本软件而导致的任何法律纠纷或责任，均由该行为人自行承担。开发者不对其他用户的修改、再发布或其他衍生行为承担任何责任。

**技术支持和维护**

本软件按“现状”提供，不附带任何形式的技术支持、维护或升级服务。开发者有权在任何时间终止对本软件的开发、支持和更新，用户应自行承担使用过期或停止支持的软件可能带来的风险。

**无保证条款**

本软件不保证适用于任何特定用途，用户在使用前应自行评估其适用性。开发者不对本软件的性能、可靠性、适用性或功能做任何明示或暗示的保证。用户对使用本软件的所有风险和后果承担全部责任。

**其他**

本免责声明适用于所有使用本软件的用户。开发者保留在不事先通知的情况下随时更新本免责声明的权利。使用本软件即表示您同意这些条款。如果您不同意任何条款，请立即停止使用本软件，并删除所有相关文件。如有任何疑问，请咨询法律顾问。

## Fideo隐私政策

### 简介

Fideo是一款开源软件，我们高度重视用户隐私。本隐私政策旨在说明我们如何（或更确切地说，如何不）处理您的个人信息。

### Fideo软件

#### 不收集个人信息

Fideo软件不收集、存储或处理任何用户个人信息。我们的软件在您的设备上本地运行，不会将任何数据传输到我们的服务器或第三方。

#### 开源软件

Fideo是一个开源项目。这意味着任何人都可以查看、审核和贡献我们的源代码。这进一步保证了我们软件的透明度和安全性。

#### 本地数据

所有由Fideo软件生成或处理的数据都保存在您的本地设备上。我们无法访问这些数据，也不会尝试访问。

### Fideo官网

#### 网站分析

Fideo官网可能使用第三方分析工具（如Google Analytics）来收集有关网站使用情况的匿名统计数据。这些数据用于改善我们的网站体验，不会用于识别个人用户。

### 政策变更

如果我们对隐私政策做出任何重大更改，我们将在此页面上更新内容。

### 联系我们

如果您对本隐私政策有任何疑问或建议，请通过我们的GitHub项目页面与我们联系。

通过使用Fideo软件或访问Fideo官网，您同意本隐私政策的条款。如果您不同意这些条款，请不要使用我们的软件或访问我们的网站。
