# ghis Wiki

`ghis` 用 Profile 表示一套 Git 提交身份和 GitHub 账号，再根据当前仓库选择 Profile。仓库绑定、规则和默认值只负责“选谁”；Git 配置片段、HTTPS credential helper 与进程级 `gh` 凭据负责“怎样以这个身份执行”。

## 从这里开始

- [开始使用](Getting-Started)：安装依赖、发现 `gh` 账号、创建 Profile、绑定仓库和第一次提交。
- [配置与规则](Configuration-and-Rules)：完整配置结构、身份解析顺序、规则优先级、behavior、XDG 路径和 worktree 配置片段。
- [1Password 与 SSH 签名](1Password-and-SSH-Signing)：配置 1Password SSH Agent、选择公钥及启用 SSH commit signing。
- [安全与诊断](Security-and-Diagnostics)：token 如何流转、HTTPS/SSH 的保护边界、`doctor` 检查项和常见排障。
- [Shell 集成](Shell-Integration)：zsh wrapper、身份提示、临时绕过和卸载。
- [开发与打包](Development-and-Packaging)：本地开发、测试、发布归档和 Arch Linux 打包。

## 建议阅读顺序

第一次使用先看“开始使用”。需要让不同目录自动选择账号时再配置规则；需要 1Password 或提交签名时单独阅读对应页面。遇到身份不符合预期、HTTPS 凭据或 Agent 问题时，从 `ghis status` 和“安全与诊断”开始排查。

## 四个关键概念

- **Profile**：GitHub 主机和登录名、提交姓名和邮箱，以及可选的 SSH/签名设置。
- **仓库绑定**：保存在 Git 管理目录中的 `ghis.profile` 标记；每个 worktree 可以绑定不同 Profile。
- **规则**：在仓库没有显式绑定时，根据主机、owner、仓库名、remote 或 Git 目录确定 Profile。
- **behavior**：决定无法解析身份、规则自动绑定、未纳管 SSH 和身份提示应如何处理。

## 许可证

ghis 采用 GNU Affero General Public License v3.0 or later（`AGPL-3.0-or-later`）。分发修改版，或通过网络向用户提供受 AGPL 覆盖的修改版时，需要按许可证向相应用户提供对应源码；完整条款以仓库中的 `LICENSE` 为准。
