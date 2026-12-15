# 安全问题反馈

如果发现会议内容意外外发、密钥泄露、越权访问、更新来源异常或安装包疑似被篡改，请停止相关操作，避免继续使用真实会议数据复现。

## 私下报告

1. 登录 GitHub，访问[本项目的安全页面](https://github.com/xiyang820/meeting-ai-release/security)。
2. 如页面提供 **Report a vulnerability**，使用该入口[私下提交安全报告](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately)。
3. 如果没有这个入口，请勿公开漏洞细节。可在仓库 Issues 可用时仅请求维护者提供私密联系渠道，等确认渠道后再提交详情。

请说明应用版本、macOS 版本、处理器架构、异常影响、发生条件及使用虚构数据的最小复现步骤。涉及安装包时可附发行页链接、文件名和 SHA-256 结果。

**请勿发送**真实录音、转写、会议数据库、可识别参会人的截图、登录凭证、API Key 或完整诊断日志。发现密钥外泄时，请先在对应服务商处撤销密钥，再更新本地配置。仅删除应用内保存的密钥不会撤销服务商端的授权。

## 安装包安全

仅从[官方发行页](https://github.com/xiyang820/meeting-ai-release/releases)获取安装包。当前测试版没有 Apple Developer ID 正式签名或 Apple 公证。SHA-256 用于比对文件内容，不能独立证明发布者身份。如果校验失败，或 macOS 明确报告恶意软件、文件被修改或损坏，请停止安装，勿绕过系统警告。

普通的音频、模型和账号问题可先参考[故障排查](docs/troubleshooting.md)。
