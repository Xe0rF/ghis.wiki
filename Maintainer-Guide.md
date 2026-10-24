# 维护者指南

本页面向 ghis 的行为与安全边界维护。

具体 build/test 命令以仓库 `AGENTS.md`、CI 和 [README](https://github.com/Xe0rF/ghis/blob/develop/README.md) 为准。

## 保持架构

| 模块 | 职责 |
| --- | --- |
| `src/config.rs` | XDG 路径、Profile/rule schema、校验、锁和原子写入 |
| `src/repo.rs` | 通过 Git CLI 发现普通仓库、裸仓库和 linked worktree |
| `src/app.rs` | 连接解析、绑定、配置片段、Git/`gh` 执行和安全策略 |
| `src/credential.rs`、`src/github.rs`、`src/signing.rs`、`src/git.rs` | 安全敏感适配器 |
| `src/shell.rs` | Shell 集成入口和交互包装 |

不要把 repository-local identity 放回用户配置。

不要用 `.git` 目录猜测代替 `src/repo.rs` 的 Git 查询。

Shell glue 必须保持小而直接：

- 不 `eval` 用户输入；
- 保留 stdin、stdout、stderr 和退出码；
- 安装与卸载只修改自己的标记块。

语义改动前，先检查三个问题：

1. 已选 Profile 是否可能回退到另一个账号？
2. linked worktree 是否可能继承相邻 worktree 的配置？
3. token、key 或 Authorization header 是否可能出现在参数、日志、JSON 或 TUI？

任何答案为“可能”，都需要重新审查设计和测试。

## 需保留的不变量

1. **选择后 fail closed**
   - 失效的显式 Profile 或绑定不能回退。
   - 无 token、缺少 Agent/key 时不能改用默认或全局账号。

2. **精确限定凭据**
   - HTTPS 凭据助手按 Profile host + credential username 生效。
   - 所有 `credential_mode` 都写入同一助手的空值重置 + 助手字符串，继承的凭据助手链必须清空。
   - `gh` token 只进入单个子进程，并且先验证目标 host。
   - `command` 模式的取件命令以 argv 传递，不经过 shell。

3. **仓库状态具有权威性**
   - worktree-local `ghis.profile` 是事实来源。
   - 状态索引只用于 `sync` 发现和审计，不能反向创建绑定。

4. **不接管用户集成**
   - named 钩子不覆盖传统钩子或 `core.hooksPath`。
   - 受限 SSH 与 `external` 的差异必须清晰、可预测。

5. **不泄露 secret**
   - 凭据助手正文、header、SSH command、私钥、token 和 inline public key material 必须脱敏。
   - 控制字符不能进入可渲染诊断。

6. **`none` 是拒绝，不是放行**
   - `none` 写入与其他模式完全相同的空值重置和助手字符串；助手返回 `quit=true`。
   - 不得把它实现成“保留继承链”，也不得在帮助文本或路由逻辑中放宽命令行凭据助手覆盖检查。
   - 遇到解析或联网失败时，三种模式都不得回退到终端提示或另一个账号。

7. **只拥有自己的全局条目**
   - `gitconfig setup` 只增加一条指向 ghis 生成文件的 `include.path`；`uninstall` 用精确值只移除这一条。
   - 不删除、不改写、不迁移用户已有的全局或 system 条目；`doctor` 的修复项只输出手动命令。
   - Profile 片段同时固定 `user`、`author`、`committer`，避免局部 `user.*` 覆盖已绑定仓库。

## 测试行为，而非实现

安全相关改动至少覆盖同层级行为。

| 范围 | 需要验证 |
| --- | --- |
| 解析 | 规则优先级、歧义、host 规范化、Enterprise 端口、失效绑定、非仓库行为 |
| 仓库 | 主 worktree 与 linked worktree 隔离、裸仓库配置、多个 `--config` 的配置片段隔离 |
| HTTPS | 凭据助手链重置、错误 host/username/token 的 `quit`、header 和 URL credential 绕过拒绝；`none` 写入同一助手但返回 `quit=true`，`command` 取件成功与失败 |
| 基线 | `gitconfig setup/uninstall` 幂等、只增删自己的 include、保留用户其他内容；未绑定仓库在基线安装后不能提交 |
| 身份 | 全局/局部 `author.*` 与 `committer.*` 不能覆盖已绑定仓库的 Profile 身份 |
| `gh` | token 获取前校验 `--repo`、`--hostname`、URL、`GH_REPO`、fetch remote 和 alias/extension；位置参数只在仓库/条目操作数上参与目标推断，`project item-add --url` 与 `attestation --owner` 也参与校验；auth keyring 子命令不注入 token，`refresh` 前核对活动账号 |
| SSH | managed 模式清除 `GIT_SSH*`、限定 Agent/key；`external` 保持系统行为 |
| 绕过 | 包装器、`GHIS_BYPASS=1`、`command git`/`gh`、绝对路径和 named 钩子的差异；命令行凭据助手覆盖在三种模式下都拒绝 |
| 诊断 | doctor 的绝对归属判定与分层、text/JSON 脱敏、环境变量只报名字、SSH 差异只报键名和控制字符清理 |

测试必须使用：

- 临时 HOME/XDG；
- fake `gh` 和 SSH command；
- 离线数据。

绝不访问维护者真实 token、keyring、Agent socket 或 Git 全局配置。

涉及 Rust 代码时，运行项目规定的 format、Clippy、unit/integration tests、docs 和 dependency checks。CI 是最终依据。

## 文档维护

Wiki 只保留概念、边界、复杂场景和排障策略。

不要在 Wiki 重复逐命令教程、安装流程或 TUI 按键表。这些属于 README、CLI help 和 TUI。

| 改动 | 需要交叉检查的页面 |
| --- | --- |
| 解析、规则、worktree、XDG、配置片段 | [Architecture](Architecture)、[Advanced Scenarios](Advanced-Scenarios) |
| token、凭据助手、主机校验、SSH、signing、钩子和绕过 | [Security Boundaries](Security-Boundaries)、[Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding) |
| doctor 字段、故障策略、Shell/Agent 操作建议、forwarded socket | [Troubleshooting](Troubleshooting)、[Remote Development and Agent Forwarding](Remote-Development-and-Agent-Forwarding) |
| 用户可见安全承诺 | [Home](Home) 和相关边界页面 |
| fetch/push 目标、多个 remote、pushurl、URL rewrite | [Security Boundaries](Security-Boundaries)、[Advanced Scenarios](Advanced-Scenarios)、[Troubleshooting](Troubleshooting) |

GitHub Wiki 内链使用页面 slug，例如 `[Architecture](Architecture)`。

避免相对 `.md` URL、仓库路径和对锚点大小写的猜测。页面重命名时同步更新所有入站链接。

## Agentic 集成边界

Claude Hook 和 Codex developer instructions 可以提醒 Agent 在敏感 Git/`gh` 操作前查询 ghis。

它们不是身份授权系统。

维护这些适配时：

- context 只包含最小本地状态和“先查询、后操作”的指引；
- 不提示 token、私钥、凭据助手/header、完整 SSH command 或其他 secret；
- 不引入 MCP server、skill 或联网文档抓取作为运行前提；
- 诊断让 Agent 使用 Shell 实时查询；
- `GHIS_BYPASS=1` 只能在用户明确授权且替代认证已验证时使用；
- 不得自动登录、切换账号、上传 key、修改 remote 或绕过 host validation。

任何增加 Agent 权限、持久化认证上下文或向外传输诊断的改动，都应进行独立安全设计评审。

## 发布与打包边界

发布构建必须：

- 使用锁定依赖和当前 source；
- 核对 archive checksum；
- 记录 commit、tree state、tag、时间、target 和 profile；
- 避免把本机路径或 secret 带入制品。

创建 tag、GitHub Release、上传或 push 都是外部写操作，只能由维护者明确发起。
