# GitHub Identity Switcher (`ghis`) Wiki

`ghis` 是 Linux/zsh 环境中的本地 GitHub 身份边界工具：它按 Git 仓库或 worktree 解析 Profile，让提交身份、Git HTTPS 凭据和 `gh` 子进程所用账号尽量一致。默认使用 HTTPS；它不切换 `gh` 的全局活动账号、不改写 remote，也不保存 token 或私钥。

本 Wiki 说明架构、边界和复杂场景。逐命令用法与安装请看项目 [README](https://github.com/Xe0rF/ghis/blob/develop/README.md) 和 CLI `--help`。

## 阅读地图

- [Architecture](Architecture)：Profile 解析、Git 持久化和 credential/SSH 执行路径。
- [Security Boundaries](Security-Boundaries)：token、SSH、签名、hook 与明确绕过的安全模型。
- [Advanced Scenarios](Advanced-Scenarios)：规则、worktree、XDG、自建 Enterprise、非 Git 目录和 AI coding agent 集成。
- [Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding)：远程开发、SSH Agent forwarding、1Password 边界和 forwarded signing。
- [Troubleshooting](Troubleshooting)：先观察、再修复的排障路径。
- [Maintainer Guide](Maintainer-Guide)：维护、测试、发布边界。

## 心智模型

一个 **Profile** 包含 GitHub 主机/login、Git 提交姓名/邮箱，以及可选 SSH 与 SSH commit signing 设置。选择顺序是：显式 Profile、仓库绑定、最高优先级规则、唯一的 remote owner/login 对应、默认 Profile、未解析。已失效的显式选择或仓库绑定会停止，而不是静默回退到另一个账号。

仓库绑定决定“选谁”；Git fragment、主机范围的 HTTPS credential helper 及（支持时）Git named hook 决定“怎样执行”。因此，绑定在不经 zsh wrapper 的直接 Git 调用中仍能提供 Git identity 和持久化保护；wrapper 则提供每次执行的解析、`gh` token 注入、敏感操作提示和目标主机校验。

## 范围与非目标

- 管理 GitHub 多账号对应的 Git identity 与认证边界，而非替代 Git、`gh`、OpenSSH、操作系统 keyring 或 1Password。
- Profile 的 `host` 可为 `github.com`、Enterprise Cloud 或 GitHub Enterprise Server（含非默认端口）；只有 GitHub.com 支持自动生成 ID-based noreply 邮箱。
- 普通非 Git 目录没有仓库绑定、规则上下文或 remote。`ghis status` 只会报告未处于 Git 仓库；直接 `git`/`gh` 仍按原生行为运行。
- 其他 Git 服务、跨主机 submodule 与用户自行指定的认证方式不自动纳入 Profile；它们保留各自的 Git/SSH 配置。

## 许可证

ghis 使用 [GNU Affero General Public License v3.0 or later](https://github.com/Xe0rF/ghis/blob/develop/LICENSE)（`AGPL-3.0-or-later`）。完整义务以仓库 `LICENSE` 为准。
