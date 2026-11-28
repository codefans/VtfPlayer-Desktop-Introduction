# VtfPlayer —— 给视频做一份目录

[English](INTRODUCTION.en.md) · [官网](https://vtfplayer.back-home.loan/) · [下载](https://github.com/codefans/VtfPlayer-Desktop-Introduction/releases)

看到值得记住的一帧，右键收藏。VtfPlayer 存下的是**那一帧的画面本身**，不只是一个时间点。
收藏夹就是这部视频的目录 —— 点一下，立刻跳回那一刻。

[![VtfPlayer 帧收藏演示视频（中文解说，20 秒，点击播放）](media/vtfplayer-intro-poster-zh.jpg)](media/vtfplayer-intro-zh.mp4)

▶ [播放介绍视频（20 秒，2.6 MB）](media/vtfplayer-intro-zh.mp4) · [English version](media/vtfplayer-intro-en.mp4)

## 为什么存画面，而不是时间点

只记时间点的做法，回头再 seek 过去，在变帧率和长 GOP 的片子上常常差出几帧 ——
你记住的那个画面不一定还在那儿。收藏当前帧时，那一帧的图就被写进本地库，
看到什么就是什么。

收藏夹按时间排好，每条都是真实的缩略图，可以自己起名字，右键改名或删除。
教程的每个步骤、课件里的那张图、比赛里的那个球、台词出现的那一秒，都可以收进来。

## 下载

Windows 10 / 11（64 位）· 免费 · 无需运行库、无需解码包、无需管理员权限

| | 百度网盘（国内） | GitHub |
| --- | --- | --- |
| 安装包 `setup.exe` · 5.6 MB | [下载](https://pan.baidu.com/s/1AAiOeSwWdAWzp65d6hpQ2w?pwd=tgxh) | [下载](https://github.com/codefans/VtfPlayer-Desktop-Introduction/releases/download/VtfPlayer-1.0.1-x64/VtfPlayer-1.0.1-x64-setup.exe) |
| 免安装 `portable.zip` · 7.4 MB | [下载](https://pan.baidu.com/s/1bYp5PIoXRyZ1ZEnot6xt7Q?pwd=xynr) | [下载](https://github.com/codefans/VtfPlayer-Desktop-Introduction/releases/download/VtfPlayer-1.0.1-x64/VtfPlayer-1.0.1-x64-portable.zip) |

> **首次运行会有安全提示**：安装包还没有代码签名（证书申请中），Windows 会弹出
> 「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」即可。
> 介意的话可以用免安装版，或核对 [Releases](https://github.com/codefans/VtfPlayer-Desktop-Introduction/releases) 页上的 SHA256。

## 还有什么

- **什么都能播**：MP4 / MKV / AVI / WMV / FLV / MOV / WebM / RMVB / RM / M4V / MPG / MPEG / M2TS / VOB，以及 MP3 等音频。基于 FFmpeg，支持硬件加速。
- **媒体库**：文件夹扫描、缩略图、续播、收藏、按名字搜索。
- **字幕**：内封与外挂、基于 libass 的完整 ASS/SSA 样式、PGS 图形字幕。
- **播放控制**：倍速、逐帧步进、画中画、可拖动排序的临时队列、可保存的播放列表。
- **很小**：整个播放器不到 18 MB。界面是 C++ 写的 D3D11 + Direct2D，不是网页套壳。
- **中英文界面**，深色与浅色主题。

## 它不联网

随包的 FFmpeg 在编译时就以 `--disable-network` 关掉了网络支持，程序本身也没有任何
联网代码。没有账号、没有广告、没有统计、不上报崩溃。媒体库、观看进度和收藏的画面
全部在 `%APPDATA%\VtfPlayer\native\` 这一个文件夹里，不会离开你的电脑。

详见 [隐私说明](PRIVACY.md) —— 程序里「设置 → 关于 → 隐私说明」显示的就是这一份，
一字不差（由回归测试守着）。

## 更多

- [完整产品介绍（中文）](INTRODUCTION.zh-CN.md) · [Full introduction (English)](INTRODUCTION.en.md)
- 开源组件及其许可证在程序目录的 `licenses` 文件夹里（FFmpeg / libass / FreeType /
  FriBidi / HarfBuzz / zlib / SQLite）。LGPL 组件均为动态链接，可用自己编译的同版本替换。
- 程序本身闭源，免费，无内购。
- 反馈：<vtfplayer@gmail.com>
