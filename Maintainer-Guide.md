# Maintainer Guide

本页面面向 GitHub Identity Switcher（ghis）的行为与安全边界维护，不替代贡献流程中的具体 build/test 命令。项目结构、当前工具链、质量门和 packaging 入口以仓库 `AGENTS.md`、CI 和 [README](https://github.com/Xe0rF/ghis/blob/develop/README.md) 为准。

## Preserve the architecture

- `src/config.rs` 拥有 XDG paths、Profile/rule schema、校验、锁与原子写入；不要把 repository-local identity 放回用户配置。
- `src/repo.rs` 用 Git CLI 发现普通仓库、bare repo 与 linked worktree；不要以 `.git` 目录假设替换它。
- `src/app.rs` 连接解析、binding、fragment、Git/`gh` 执行和安全策略；`src/credential.rs`、`src/github.rs`、`src/signing.rs`、`src/git.rs` 分别是安全敏感适配器。
- `src/shell.rs` 的 zsh glue 必须保持小而字面化：不要 eval 用户输入，保持 stdin/stdout/stderr/exit status，且安装/卸载只修改自己的 marker block。

语义改动先问：此改动是否让已选 Profile 能回退到另一账号？是否让 linked worktree 继承邻居配置？是否让 token/key/Authorization header 出现在参数、日志、JSON 或 TUI？任何一个答案为“可能”都需要重审设计与测试。

## Invariants to retain

1. **Fail closed after selection**：失效显式 Profile、失效 binding、无 token、已纳管 SSH 缺少 Agent/key，均不能改用默认/全局账号。
2. **Scope credentials exactly**：HTTPS helper 按 Profile host + login；清空继承 helper 链；`gh` token 只进单个子进程，且先验证目标 host。
3. **Keep repository state authoritative**：worktree-local `ghis.profile` 是真相；state index 仅用于 sync 发现与审计，不能反向创建 binding。
4. **Do not overtake user integrations**：named hooks 不覆盖传统 hooks 或 `core.hooksPath`；受限 SSH 与 `external` 的差异必须可见且可预测。
5. **No secret disclosure**：helper bodies、headers、SSH command 内容、private keys、tokens、inline public key material 必须持续脱敏；控制字符不能进入可渲染诊断。

## Test behavior rather than implementation

安全相关改动至少应覆盖与改动相同层级的验证：

- 规则优先级、歧义、host normalization/Enterprise ports、失效 binding 和 non-repository 行为；
- main/linked worktree 的完全隔离，bare repository 的 local config 路径，多个 `--config` 文件同名 Profile 的 fragment 隔离；
- HTTPS helper 链重置、错误 host/login/token 的 `quit` 行为，命令行 helper/header/URL credential 绕过拒绝；
- `gh` target validation 必须发生在 token 获取前，覆盖 `--repo`、`--hostname`、URL、`GH_REPO`、fetch remote 和 alias/extension fail-closed；
- managed SSH 清除继承 `GIT_SSH*`，限定 Agent/key，且 external mode 保持系统 SSH 行为；
- wrapper、`GHIS_BYPASS=1`、`command git`/`gh`、绝对路径与 named hook 的残余行为差异；
- doctor/text/JSON/TUI 输出的脱敏和 terminal-control sanitization。

测试必须使用临时 HOME/XDG、fake `gh`/SSH commands 和离线数据，绝不访问维护者真实 token、keyring、Agent socket 或 Git 全局配置。涉及 Rust 代码时运行项目规定的 format、Clippy、unit/integration tests、docs 与 dependency checks；CI 是最终来源。

## Documentation maintenance

Wiki 只保留概念、边界、复杂场景和排障策略。不要重新搬运逐命令教程、安装流程或 TUI 按键表；这些属于 README、CLI help 和 TUI。修改下列语义时，至少交叉检查对应页面：

| 改动 | Wiki 页面 |
| --- | --- |
| resolution、rules、worktree、XDG、fragment | [Architecture](Architecture)、[Advanced Scenarios](Advanced-Scenarios) |
| tokens、helper、host validation、SSH、signing、hook/bypass | [Security Boundaries](Security-Boundaries)、[Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding) |
| doctor 字段、故障策略、shell/agent 操作建议、forwarded socket | [Troubleshooting](Troubleshooting)、[Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding) |
| scope 或用户可见安全承诺 | [Home](Home) 与以上关联页 |
| fetch/push target、多个 remote、pushurl、URL rewrite | [Security Boundaries](Security-Boundaries)、[Advanced Scenarios](Advanced-Scenarios)、[Troubleshooting](Troubleshooting) |

GitHub Wiki internal links 使用 page slug：`[Architecture](Architecture)`、`[Security Boundaries](Security-Boundaries)`。避免相对 `.md` URL、仓库路径和锚点大小写猜测；外部仓库文件使用 GitHub UI 可解析的 `../README` 或明确的完整 URL。页面重命名时同时更新所有 inbound links。

## Agentic integration boundary

Claude Hook 与 Codex developer instructions 可以主动提醒 agent 在 Git/`gh` 敏感操作前查询 ghis，但它们不是身份授权系统。维护这些适配时：

- context 内容最小化，只提供本地状态和“先查询、后操作”的指引；不提示 token、私钥、helper/header、完整 SSH command 或其他 secret；
- 不引入 MCP server、skill 依赖或联网文档抓取作为运行前提；诊断应让 agent 使用 shell 实时查询；
- 明确 shim 可由 `GHIS_BYPASS=1` 绕过，并要求 agent 只有用户明确授权、替代认证已验证时才这么做；
- 不得借 developer instructions/Hook 自动登录、切换账号、上传 key、修改 remote 或绕过 ghis host validation。

任何使 agent 集成增加权限、持久化认证上下文或向外传输诊断的变更，都应作为独立安全设计评审，而非普通 prompt 文案改动。

## Release and packaging boundary

发布构建必须从锁定依赖和当前 source 生成，并核对 archive checksum；Arch 配方是本地 packaging 入口，不等同于已发布 AUR 包。构建 provenance（commit、tree state、tag、时间、target、profile）属于可见版本信息，应持续避免把本机路径或 secret 带入产物。创建 tag、GitHub Release、上传或 push 均是外部写操作，只能由维护者明确发起。
