# 物理实验室 · Physics Lab

手机上读大学物理讲义、拍题提问，电脑上做实验、记录测量结果。本仓库提供 Windows 和 Android 安装包、更新说明与校验值。

[安卓](#android-413)　·　[Windows](#windows-473-预览版)　·　[厦大资料包](#厦大资料包)　·　[全部版本](https://github.com/jxr54321/PhysicsLab-Releases/releases)

> **离线复习前请先下载资料。** 两个平台的新版安装包都只附厦大资料目录。升级后，在「厦大资料」中下载所需课程，或导入下方对应的原始 ZIP。下方四个基础包可继续使用。若应用内显示其他资料有新版本，只需下载该包。

## Android 4.1.3

**[下载 Android 安装包（4.6 MiB）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/android-v4.1.3/PhysicsLab-4.1.3-android.apk)**　·　[更新说明](https://github.com/jxr54321/PhysicsLab-Releases/releases/tag/android-v4.1.3)　·　[SHA-256 校验文件](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/android-v4.1.3/SHA256SUMS.txt)

适用于 Android 8.0 及以上，建议使用新版 Android System WebView。已安装同签名的 4.0.0、4.1.0、4.1.1 或 4.1.2，可从「设置 → 版本更新」检查，或直接打开 APK 覆盖安装。请勿先卸载。

| 在手机上 | 可以试试 |
| --- | --- |
| 对话 | 拍题、插入公式。拨动首页卫星，轻点查看圆轨道。单摆、折射和圆轨道均可离线调节，连接模型后也可按问题生成演示。 |
| 资料 | 横滑书架选分册，点开资料后按需下载，离线阅读、缩放或记笔记。也可查阅 195 条来源指引。 |
| 带着资料提问 | 点「引用此页问 AI」或「附整份」，检查附件后再发送。复杂公式和扫描题可另附本页图片。 |
| 历史与设置 | 从主界面向右滑，搜索、置顶或切换对话，在侧栏的「设置」中预览主题、字号和动效。 |

APK 的 SHA-256 为 `3ee6fcbf3dba90715af3c8167e0310231e3dc57cad0a409d0eb2aff36cae28fc`。

## Windows 4.7.3 预览版

**[下载 Windows x64 安装包 · 预览版（114.8 MiB）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/v4.7.3-preview.1/PhysicsLab-4.7.3-win-x64.exe)**　·　[更新说明](https://github.com/jxr54321/PhysicsLab-Releases/releases/tag/v4.7.3-preview.1)　·　[SHA-256 校验文件](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/v4.7.3-preview.1/SHA256SUMS.txt)

> 此预览版需手动下载安装，尚未进行 Windows 代码签名。请先核对 SHA-256。Windows 自动更新只接收正式版，旧版检查时可能暂时提示无法连接。

| 在电脑上 | 可以试试 |
| --- | --- |
| 实验室 | 按大学物理 B 的 12 章探索 38 个交互实验。在重点实验里计时、测量，比较不同参数下的结果。 |
| 资料 | 在「厦大资料包」中按需下载，点击「查看」进入对应分类。支持逐页阅读、正文查找和批注。 |
| 演武场 | 预览角色技能，带新角色进入对局。在战绩中查看胜负、奖励和连胜。 |

下载 EXE 安装包。GitHub 自动生成的 Source code 压缩包只含下载说明和仓库配置。在下载目录打开 PowerShell，运行下面的命令。若结果与下方的 SHA-256 不一致，请勿运行安装包。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\PhysicsLab-4.7.3-win-x64.exe
```

EXE 的 SHA-256 为 `29d25a528bb4bcfd6ea5135e663c5c9a54711ca6bd44ae6e71b963d5aa3eb0c2`。

保存进度并退出应用，双击安装包并选择安装位置。已有安装版请选择原安装目录，绿色版用户请另选空目录。看到启动页后，点击「开始使用」或按回车进入。

## 厦大资料包

[查看基础资料包与校验值](https://github.com/jxr54321/PhysicsLab-Releases/releases/tag/xmu-data-51438779c107)　·　以下四个基础包共 227 份、1,457 页。Windows 和 Android 的精简版共用同一套 ZIP。

| 下载 | 主要内容 | 份数 | 大小 |
| --- | --- | ---: | ---: |
| [大学物理 B（上）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-b1-a362c7616a7d.zip) | 力学、热学与相对论 | 76 | 31.7 MiB |
| [大学物理 B（下）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-b2-811b00aa550e.zip) | 电磁学、振动与波动光学 | 76 | 40.8 MiB |
| [复习资料](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-review-59f0df4560bf.zip) | 期中、期末复习与历年试题 | 22 | 29.9 MiB |
| [厦大物理专题](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-topics-8e2190db5507.zip) | 专题课件、实验与进阶习题 | 53 | 27.7 MiB |

Windows 打开「资料」，安卓打开「资料库」，进入「厦大资料 → 厦大资料包」。可以只下载一组，也可以先将上表中的 ZIP 保存到本地，再在应用中直接导入，无需解压。下载后可以离线阅读和搜索正文。移除资料包时会保留阅读进度、收藏和笔记。

## 版本更新与反馈

两个平台独立检查版本，下载和安装分别由用户确认。检查更新、下载资料无需模型密钥。在线提问时，应用会把问题、相关上下文和所选附件发送至你配置的模型服务。

[提交问题反馈](https://github.com/jxr54321/PhysicsLab-Releases/issues/new)时，请说明系统版本、应用版本和复现步骤，隐去密钥、私人资料和对话内容。
