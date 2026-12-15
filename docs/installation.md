# 安装与升级

本指南适用于 **Meeting AI 1.2.0-beta.1**。请在苹果菜单的“关于本机”中确认芯片为 Apple M 系列。应用面向 macOS 13 或更高版本的 Apple Silicon Mac。Homebrew、FFmpeg 和分析工具可能要求更高版本的系统，请先核对[当前 Homebrew 支持范围](https://docs.brew.sh/Installation)。

## 下载安装包

打开[官方 GitHub Releases](https://github.com/xiyang820/meeting-ai-release/releases)，找到标记为 **Pre-release** 的 `v1.2.0-beta.1`。在同一版本的 **Assets** 下下载两个文件并保留原名。

- `MeetingAI-1.2.0-beta.1-arm64.dmg`
- `SHA256SUMS.txt`

请勿混用不同版本的校验清单。若两个文件都在“下载”目录，打开“终端”并执行以下命令。

```sh
cd "$HOME/Downloads" && shasum -a 256 -c SHA256SUMS.txt
```

确认输出中包含 `MeetingAI-1.2.0-beta.1-arm64.dmg: OK`。如果校验失败、清单没有列出该文件或文件名不一致，请停止安装，核对版本和来源，必要时重新下载。哈希比对可以发现文件与清单不一致，无法替代发行者签名或 Apple 公证。

## 首次打开

**本测试版没有 Apple Developer ID 正式签名，也没有经过 Apple 公证。** 请先确认来源可信、文件校验通过，并了解使用未经公证软件的风险。

1. 双击 DMG，将 **Meeting AI.app** 拖到 **Applications（应用程序）** 文件夹。复制结束后推出磁盘映像。
2. 从“应用程序”尝试打开 Meeting AI。
3. 如果仅提示无法验证开发者或 Apple 无法检查该应用，且你信任此安装包，请打开 **macOS 系统设置 → 隐私与安全性**，在安全性区域查找与 Meeting AI 对应的 **仍要打开（Open Anyway）**。不同系统版本的中文名称可能不同。
4. 按系统提示验证身份，再确认打开应用。若未显示该选项，请查阅 [Apple 的单个应用打开指引](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)。受管理设备请联系管理员。

**如果 macOS 明确提示含恶意软件、将损坏电脑、应用已损坏或已被修改，请停止操作。** 以上步骤不适用于此类警告。不要关闭 Gatekeeper 或移除文件的隔离属性。参见 [Apple 对不同安全警告的说明](https://support.apple.com/zh-cn/102445)。

## 准备本地转写

后续的“系统设置”指 Meeting AI 左侧的同名入口。

1. **下载模型**。安装包自带 Whisper.cpp 的 `whisper-cli`。在首页“准备会议环境”或“系统设置 → 运行环境”点击“下载模型”。[Large-v3-turbo 模型](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3-turbo.bin)约 1.62 GB。预留录音和导出空间。已有模型校验通过后可直接使用。
2. **安装 FFmpeg**。如果没有 Homebrew，请按 [Homebrew 官方说明](https://brew.sh/zh-cn/)安装。回到应用点击“重新检测”。可在选好分析服务后点“安装缺失项”，确认提示中的组件。也可单独在终端运行 `brew install ffmpeg`，参见 [FFmpeg 安装页](https://formulae.brew.sh/formula/ffmpeg)。
3. **确认状态**。等待下载和 SHA-256 校验结束。若中断，点击“继续下载”或“重试下载”。确认运行环境中模型和音频工具已就绪。

## 选择分析服务

- **Codex CLI（默认）**。按照 [Codex 官方安装说明](https://developers.openai.com/codex/cli/)安装。点击“通过终端登录”，用自己的 ChatGPT 账号完成登录，返回后点“重新检测”。使用此方式无需填写 API Key。
- **自备 API Key**。打开“系统设置 → 分析服务”，选择 OpenAI、DeepSeek 或 OpenAI 兼容服务，填写对应密钥和模型，点“保存并设为默认”。使用兼容服务时先填写可信的 HTTPS 基础地址。API 模式无需安装 Codex CLI。API 调用和测试连接可能单独计费。

检查麦克风和系统音频权限前，先阅读[使用手册](user-guide.md)和[隐私说明](privacy.md)。请用一段已获许可的非敏感内容试录，核对转写、录音和分析结果。

## 升级已有版本

1. 在“系统设置 → 应用更新”点“检查更新”。查看最新版本和更新日志，点击“打开 GitHub 发行页面”。应用只提供手动更新，不会覆盖正在运行的程序。
2. 结束录制并等待处理完成。备份重要资料，确认导出的文档和录音证据能打开。按 ⌘Q 完全退出旧版。
3. 下载新版 DMG 和同版清单，按本页方法校验、复制。旧版若名为 **AI Meeting**，两份应用可能同时存在，请避免同时运行。
4. 从“应用程序”打开 **Meeting AI**，检查历史会议、权限和服务登录。旧数据仍使用 `~/Library/Application Support/AI Meeting/`，请保留该目录。新版可能需要重新授予录音或钥匙串访问权限。

[返回首页](../README.md) · [常见问题](faq.md) · [故障排查](troubleshooting.md)
