# 物理实验室 · Physics Lab

在 Windows 上做大学物理实验、读讲义和试卷、记录测量结果。这里提供桌面版安装包和更新说明。

**[下载 4.7.0 预览版 · Windows x64（约 220 MiB）](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/v4.7.0-preview.1/PhysicsLab-4.7.0-win-x64.exe)**　·　[本次更新](https://github.com/jxr54321/PhysicsLab-Releases/releases/tag/v4.7.0-preview.1)　·　[SHA-256 校验文件](https://github.com/jxr54321/PhysicsLab-Releases/releases/download/v4.7.0-preview.1/SHA256SUMS.txt)

> 4.7.0 是预览版，需手动安装。安装程序尚未进行 Windows 代码签名，请先核对 SHA-256。

## 试试这三件事

看到启动页的波形展开后，点击「开始使用」或按回车进入。开启系统的「减少动态效果」后可直接点击。

| 从哪里开始 | 可以做什么 |
| --- | --- |
| 实验室 | 按大学物理 B 的 12 章探索 38 个交互实验。在重点实验里计时、测量，比较不同参数下的结果。 |
| 资料 | 打开讲义或试卷，逐页预览、查找和批注，配对查看试题与答案。 |
| 演武场 | 预览角色技能，带新角色进入对局。在战绩中查看胜负、奖励和连胜。 |

课程实验和内置资料可以离线使用。在线智能体需要自行配置模型服务。

## 安装与校验

1. 下载上方的 EXE 安装包。GitHub 自动生成的 Source code 压缩包仅包含下载说明和仓库配置。
2. 在下载目录打开 PowerShell，运行下方命令，将结果与校验文件中的 SHA-256 逐位比对。若不一致，请勿运行。
3. 双击安装包并选择安装位置，可选创建桌面快捷方式。已有安装版请先保存进度、退出应用并选择原安装目录。绿色版用户请另选空目录。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\PhysicsLab-4.7.0-win-x64.exe
```

本次预览包的 SHA-256 为 `95a4830aee5b43af919cb90e738c9af372b16ba6c8eeefeeca598f59e260148e`。

## 后续版本与反馈

从这个预览包开始，应用启动时会检查 GitHub 上的正式版，也可在 **设置 → 版本更新** 中手动检查。发现更高版本并验证更新清单后，你可以选择下载。安装前应用会再次核对文件并请求确认。检查更新无需提供模型 API Key。

启动检查只推送正式版。在首个正式版发布前，手动检查会显示暂无正式版更新清单。

所有版本均列在 [Releases](https://github.com/jxr54321/PhysicsLab-Releases/releases)。提交[问题反馈](https://github.com/jxr54321/PhysicsLab-Releases/issues/new)时，请提供 Windows 版本、软件版本和复现步骤。请勿在公开反馈或截图中包含 API Key、个人资料和私密对话。
