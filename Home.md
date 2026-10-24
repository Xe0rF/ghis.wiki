# GitHub Identity Switcher (`ghis`) Wiki

`ghis` 是本地 GitHub 身份边界工具。

它按 Git 仓库或 worktree 解析 Profile，让以下身份尽量一致：

- Git 提交身份；
- Git HTTPS 凭据；
- `gh` 子进程使用的账号。

当前 Shell 集成包括 zsh、bash、fish 和 PowerShell 7（`pwsh`）。默认使用 HTTPS。

`ghis` 不会：

- 切换 `gh` 的全局活动账号；
- 改写 remote；
- 保存 token 或私钥。

逐命令用法和安装步骤见 [README](https://github.com/Xe0rF/ghis/blob/develop/README.md) 与 CLI `--help`。

## 阅读地图

| 页面 | 适合阅读的内容 |
| --- | --- |
| [Architecture](Architecture) | Profile 解析、Git 持久化、配置片段、网络与进程路径 |
| [Security Boundaries](Security-Boundaries) | token、SSH、签名、钩子与显式绕过 |
| [Advanced Scenarios](Advanced-Scenarios) | 规则、worktree、XDG、Enterprise、非 Git 目录和 Agentic 集成 |
| [Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding) | 远程开发、SSH Agent forwarding、1Password 和 forwarded-agent |
| [Troubleshooting](Troubleshooting) | 先观察、再修改的排障流程 |
| [Maintainer Guide](Maintainer-Guide) | 维护、测试、发布和文档边界 |

## 核心概念

一个 **Profile** 可以包含：

- 主机和 login；
- Git 提交姓名和邮箱；
- SSH transport；
- SSH commit signing 设置；
- 凭据模式。

解析顺序是：

1. 显式 Profile；
2. 仓库绑定；
3. 最高优先级规则；
4. 唯一的 remote owner/login 对应；
5. 默认 Profile；
6. 未解析。

> 失效的显式选择或仓库绑定会停止操作，不会静默回退到另一个账号。

默认 Profile 只作用于主机与其一致或没有 remote host 的仓库。远端在其他主机的仓库不会回退到它，否则会把一个 forge 的身份套到另一个 forge 上。

仓库绑定决定“选谁”。

Git 配置片段、主机范围的 HTTPS 凭据助手，以及 Git named 钩子决定“怎样执行”。三种 `credential_mode` 都写入同一个助手，差别只在取件来源（`none` 直接拒绝），详见 [Security Boundaries](Security-Boundaries)。

因此，直接启动的 Git 仍能获得持久化身份保护；Shell 包装器则负责交互体验、`gh` token 注入、提示和目标主机校验。

`ghis gitconfig setup` 还会安装全局 Git 基线：只增加一条指向生成文件的 `include.path`，内容为 `user.useConfigOnly = true`。未绑定 Profile 的仓库因此不会用自动推断的身份提交。ghis 不修改或删除全局文件里的其他条目。

## 范围与非目标

`ghis` 管理 GitHub 多账号对应的 Git identity 与认证边界。

它不替代：

- Git、`gh` 或 OpenSSH；
- 操作系统 keyring；
- 1Password；
- 系统级进程隔离；
- 自动删除或改写用户已有的 Git 配置（`doctor` 只读，修复命令由用户手动执行）；
- GitHub 账户设置。

Profile 的 `host` 可以是 `github.com`、Enterprise Cloud 或 GitHub Enterprise Server。非默认端口也属于 host 的一部分。

ghis 也可以为其他 forge 管理提交身份。ghis 无法凭主机名区分 GitHub Enterprise 与 GitLab 或 Gitea，凭据由 `command` 模式或 SSH 提供；不需要 HTTPS 凭据时使用 `none`，见 [Advanced Scenarios](Advanced-Scenarios)。

普通非 Git 目录没有仓库绑定、规则上下文或 remote。其他 Git 服务、跨主机 submodule 和用户自行指定的认证方式，继续使用各自的 Git/SSH 配置。

## 支持边界与发布制品

源码和核心逻辑面向 Linux、macOS 和 Windows。

原生 Shell 集成分别使用 zsh、bash、fish 或 PowerShell 7。Windows PowerShell 5.1 不属于自动安装目标。Windows 上的 zsh、bash、fish 属于 MSYS2、Git Bash 或 WSL 兼容层边界。

当前 Release CI 已验证的预编译目标包括：

- Linux `x86_64-unknown-linux-gnu`；
- Linux `aarch64-unknown-linux-gnu`；
- macOS `aarch64-apple-darwin`；
- Windows `x86_64-pc-windows-msvc`。

其他平台应以实际 runtime CI 证据为准。没有真实运行时证据的平台保持 experimental 或 build-only。

`status --json`、`doctor --json` 和 `check --json` 都带有 `schema_version`。

输出可能包含仓库、配置来源和工具路径等元数据。token、私钥、SSH key material 和外部命令敏感输出会脱敏，但不要把完整 JSON 发送到公共日志。

## 许可证

ghis 使用 [GNU Affero General Public License v3.0 or later](https://github.com/Xe0rF/ghis/blob/develop/LICENSE)（`AGPL-3.0-or-later`）。完整义务以仓库 `LICENSE` 为准。
