# Meeting AI

Meeting AI 是面向软件研发团队的 macOS 会议记录工具。它在 Mac 上录音和转写，再由你选择的分析服务整理需求、变更和待办。评审时，点击一条需求，就能对照会议原话、回听相关录音，核实它究竟是建议还是已确认的决定。

**[查看 GitHub Releases](https://github.com/xiyang820/meeting-ai-release/releases)** · [安装指南](docs/installation.md) · [使用手册](docs/user-guide.md) · [更新日志](CHANGELOG.md)

当前测试版 **1.2.0-beta.1** 仅适用于 Apple Silicon Mac。请在发行页的 **Assets** 中下载 `MeetingAI-1.2.0-beta.1-arm64.dmg` 和 `SHA256SUMS.txt`。自动生成的 Source code 压缩包只包含本仓库的公开资料。

> 本测试版未经 Apple Developer ID 正式签名或 Apple 公证。安装前请核对来源、版本和 SHA-256。若系统明确报告恶意软件、应用已损坏或遭到篡改，请停止安装。详见[首次打开说明](docs/installation.md#首次打开)。

## 一场需求评审怎么记录

1. **准备会议**。选择麦克风、系统音频或两者，核实会议文本将发送给哪个服务。获得参会人员同意后检测音量，再开始录制。
2. **跟进讨论**。左侧分段显示转写，右侧汇集 AI 识别的需求。可按间隔分析、手动分析，或等到会议结束后分析。
3. **核对证据**。检查需求状态、原文、变更和录音片段。补充确认过的负责人和截止时间，导出 Markdown、Word 或 Excel。
4. **审核归档**。确认归档并完成证据校验后，应用清理本地完整录音和无关转写。保留的证据片段仍可播放和导出。

![Meeting AI 首页](screenshots/home.png)

## 首次使用需要什么

| 组件 | 准备方式 |
| --- | --- |
| 本地转写 | 安装包自带 Whisper.cpp 命令行工具。首次使用需另行下载约 1.62 GB 的 Large-v3-turbo 模型。 |
| 音频处理 | 通过 Homebrew 安装 FFmpeg，应用可检测缺失项并引导安装。 |
| 云端分析 | 默认使用自己的 Codex CLI 登录。也可配置 OpenAI、DeepSeek 或支持 OpenAI Chat Completions 的兼容服务。 |

软件可免费使用。账号、订阅和 API 费用由用户自行承担。**录音只在本机处理，分析所需的转写文本和需求上下文会发送给选定服务。** 仅会后分析也会发送文本。如会议内容不得外发，请勿使用本版本记录该场会议。

![Meeting AI 系统设置](screenshots/settings.png)

## 帮助与反馈

- [常见问题](docs/faq.md) · [故障排查](docs/troubleshooting.md)
- [隐私说明](docs/privacy.md) · [安全问题反馈](SECURITY.md) · [专有免费软件许可](LICENSE.md)

这里提供公开文档、更新记录和安装包下载。反馈时请使用虚构数据，保护参会人员隐私。
