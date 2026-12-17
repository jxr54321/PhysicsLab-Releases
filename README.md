# 物理实验室 · Physics Lab

在手机上读大学物理讲义、拍题提问，在电脑上做实验、记录测量结果。本仓库提供安装包、更新说明和文件校验值。

[Android](#android-410)　·　[Windows](#windows-470-预览版)　·　[厦大资料包](#厦大资料包)

## Android 4.1.0

**[下载 Android 安装包（约 138 MiB）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/android-v4.1.0/PhysicsLab-4.1.0-android.apk)**　·　[本次更新](https://github.com/jxr54321/PhysicsLab-Releases/releases/tag/android-v4.1.0)　·　[SHA-256 校验文件](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/android-v4.1.0/SHA256SUMS.txt)

适用于 Android 8.0 及以上，建议使用新版 Android System WebView。已有同签名 4.0.0 的用户可在「设置 → 版本更新」检查，或直接打开 APK 覆盖安装。无需先卸载。

| 在手机上 | 可以试试 |
| --- | --- |
| 对话 | 拍题、插入公式。点「单摆运动」离线调节摆长，或在配置模型后生成可操作的演示。 |
| 资料 | 从 230 份离线原件和 195 条来源指引中检索。打开原件，双指缩放，轻点收起工具栏。 |
| 带着资料提问 | 点「引用此页问 AI」或「附整份」，检查附件后再发送。复杂公式和扫描题可另附本页图片。 |
| 历史与设置 | 从主界面向右滑，搜索、置顶或切换对话，在侧栏下方设置主题、字号和动效。 |

安装包的 SHA-256 为 `8a6b415d78c024c12b0f41ad595f08eaa6e5154810fa09242aaeb07bf9c771e5`。

## Windows 4.7.0 预览版

**[下载 4.7.0 预览版 · Windows x64（约 220 MiB）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/v4.7.0-preview.1/PhysicsLab-4.7.0-win-x64.exe)**　·　[本次更新](https://github.com/jxr54321/PhysicsLab-Releases/releases/tag/v4.7.0-preview.1)　·　[SHA-256 校验文件](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/v4.7.0-preview.1/SHA256SUMS.txt)

> 4.7.0 是预览版，需手动安装。安装程序尚未进行 Windows 代码签名，请先核对 SHA-256。

Windows 目前还没有正式版更新。若 4.7.0 预览版在「设置 → 版本更新」中显示「暂时无法检查更新」，可先在本页核对 Windows 版号。当前发布的 4.1.0 仅适用于 Android，无需重装 Windows 版。

### Windows 快速上手

看到启动页的波形展开后，点击「开始使用」或按回车进入。开启系统的「减少动态效果」后可直接点击。

| 从哪里开始 | 可以做什么 |
| --- | --- |
| 实验室 | 按大学物理 B 的 12 章探索 38 个交互实验。在重点实验里计时、测量，比较不同参数下的结果。 |
| 资料 | 打开讲义或试卷，逐页预览、查找和批注，配对查看试题与答案。 |
| 演武场 | 预览角色技能，带新角色进入对局。在战绩中查看胜负、奖励和连胜。 |

课程实验和内置资料可以离线使用。在线智能体需要自行配置模型服务。

### Windows 安装与校验

1. 下载上方的 EXE 安装包。GitHub 自动生成的 Source code 压缩包仅包含下载说明和仓库配置。
2. 在下载目录打开 PowerShell，运行下方命令，将结果与校验文件中的 SHA-256 逐位比对。若不一致，请勿运行。
3. 双击安装包并选择安装位置，可选创建桌面快捷方式。已有安装版请先保存进度、退出应用并选择原安装目录。绿色版用户请另选空目录。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\PhysicsLab-4.7.0-win-x64.exe
```

本次预览包的 SHA-256 为 `95a4830aee5b43af919cb90e738c9af372b16ba6c8eeefeeca598f59e260148e`。

## 厦大资料包

[查看资料包与校验值](https://github.com/jxr54321/PhysicsLab-Releases/releases/tag/xmu-data-51438779c107)　·　共 227 份、1,457 页。Windows 和 Android 共用同一套 ZIP。

| 下载 | 主要内容 | 份数 | 大小 |
| --- | --- | ---: | ---: |
| [大学物理 B（上）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-b1-a362c7616a7d.zip) | 力学、热学与相对论 | 76 | 31.7 MiB |
| [大学物理 B（下）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-b2-811b00aa550e.zip) | 电磁学、振动与波动光学 | 76 | 40.8 MiB |
| [复习资料](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-review-59f0df4560bf.zip) | 期中、期末复习与历年试题 | 22 | 29.9 MiB |
| [厦大物理专题](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/xmu-data-51438779c107/PhysicsLab-XMU-topics-8e2190db5507.zip) | 专题课件、实验与进阶习题 | 53 | 27.7 MiB |

上方公开的两个安装包已内置资料，无需重复下载。单独使用时，可解压 ZIP 后阅读「原件」和「版式预览」。在带有「厦大资料包」入口的精简版中，进入「资料 → 厦大资料」按需下载，也可以直接导入原始 ZIP，无需解压。移除资料包会保留阅读进度、收藏和笔记。

## 版本更新与反馈

两个平台独立检查更新。Android 只识别更高版本的正式 APK，下载和安装分别由用户确认。Windows 只接受验证通过的桌面版更新清单，当前的 4.7.0 预览版需手动安装。

检查更新无需模型 API Key。在线提问时，应用会把问题、相关上下文和所选附件发送至你配置的模型服务。提交[问题反馈](https://github.com/jxr54321/PhysicsLab-Releases/issues/new)时，请说明系统版本、应用版本和复现步骤，隐去密钥、私人资料和对话内容。

[查看所有版本](https://github.com/jxr54321/PhysicsLab-Releases/releases)
