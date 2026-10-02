# 远程开发与 SSH Agent 转发

## `forwarded-agent` 是什么

`forwarded-agent` 用于远程主机上的 Git 工作会话。

私钥保留在本地 SSH Agent 中，例如 1Password。远端只获得 SSH Agent 协议 socket。

```text
远端 Git/OpenSSH
  -> 远端 SSH_AUTH_SOCK
  -> SSH Agent forwarding channel
  -> 本地 1Password SSH Agent
  -> 本地批准并执行私钥操作
```

远端不会收到私钥。

但在 SSH 会话存续期间，受信任的远端进程仍可以请求 Agent 进行认证或签名。因此，只能向可信主机和进程启用 forwarding。

`ghis` 不实现：

- 私钥中继；
- 私钥导出或同步；
- 自定义 RPC；
- 代替用户批准 1Password 请求。

## 前提条件

逐项确认以下条件：

- [ ] 本地 SSH client 请求 forwarding；
- [ ] 远端 SSH server 允许 forwarding；
- [ ] 本地 Agent 正在运行并已解锁；
- [ ] Agent 暴露当前 Profile 预期的公钥；
- [ ] VS Code Remote、容器、跳板机和多跳链路的每一层都能访问有效 socket。

临时启用：

```sh
ssh -A user@remote-host
```

也可以写入 `~/.ssh/config`：

```sshconfig
Host remote-dev
    HostName example.test
    User user
    ForwardAgent yes
```

远端 `sshd_config` 必须允许：

```text
AllowAgentForwarding yes
```

`ghis` 不修改本地 SSH client 配置，也不修改远端 `sshd_config`。

登录后，OpenSSH 通常会创建临时远端 socket，并设置 `SSH_AUTH_SOCK`。

只检查 socket 是否可用，不要公开其路径：

```sh
printf 'SSH_AUTH_SOCK=%s\n' "${SSH_AUTH_SOCK:+available}"
ssh-add -L
```

## ghis 行为

Profile 可以显式选择 transport：

```toml
[profiles.work.signing]
enabled = true
transport = "forwarded-agent"
signing_key = "/home/user/.ssh/work-signing.pub"
fingerprint = "SHA256:example"
```

| 行为 | `forwarded-agent` 的处理 |
| --- | --- |
| socket | 只读取当前进程非空的 `SSH_AUTH_SOCK` |
| key 选择 | 要求显式 public key 或 fingerprint |
| key 校验 | 精确比较，不自动选择唯一但未配置的 key |
| 本地 socket | 不搜索 Profile 配置的 authentication socket 或本地 1Password 路径 |
| 环境 | 不生成 `IdentityAgent`，不替换 `SSH_AUTH_SOCK` |
| signing program | 不发现或写入本地 `op-ssh-sign` 路径 |
| 显式 program | 只有远端可用时才使用 |
| 未配置 program | 使用远端 Git/OpenSSH 默认 SSH signing 实现 |

以下情况会停止 signing，不会回退到另一身份：

- socket 缺失；
- Agent 不可用或为空；
- selector 缺失；
- key 不匹配；
- 显式配置的 signer 不可用。

`local-agent` 仍是旧配置的默认值。它保留本地 socket 和 1Password 发现行为，不能与 `forwarded-agent` 混用。

## 认证与签名相互独立

连接 Git SSH remote 使用的 Authentication Key，可能不同于 commit 使用的 Signing Key。

因此，`git push` 成功并不能证明预期 Signing Key 可用。

请分别配置并验证 signing public material 或 fingerprint。

一个 forwarded Agent 可以同时用于认证和签名，但 ghis 仍会在签名 commit 前校验 signing selector。

它不会假定 Agent 中第一把或唯一一把 key 就是正确身份。

## 故障诊断

在远端使用只读检查：

```sh
ghis --profile work doctor --json
ssh-add -L
git config --show-origin --get user.signingKey
git config --show-origin --get gpg.ssh.program
```

不要把以下内容粘贴到 issue 或日志：

- 私钥；
- 超出必要 fingerprint 的 Agent 内容；
- token；
- 原始 remote URL；
- `SSH_AUTH_SOCK` 的实际路径。

如果 `SSH_AUTH_SOCK` 不可用：

1. 使用 forwarding 重新连接；
2. 请服务器管理员检查 `AllowAgentForwarding`；
3. 不要把远端 Profile 指向仅存在于本机的 1Password socket。

## 信任与生命周期

forwarding 随 SSH 会话结束。

新会话可能拥有不同的：

- 临时 socket；
- Agent 内容；
- 本地批准状态。

因此，ghis 在每次操作时检查当前环境，不持久化 socket 路径。

`credential_mode` 为 `command` 时，取件命令依赖的凭据存储同样受此约束。该命令每次凭据查询时运行一次，因此它看到的是当前会话的状态：远端未解锁、无头环境不可用时都会失败，而 ghis 会据此停止凭据查询。无人值守环境不应依赖个人 Agent 或个人 CLI 登录。

无人值守的 CI 和服务账号应使用独立 bot key 或 workload identity。

个人 1Password Agent forwarding 适合交互式、可信的远程开发会话，不是通用服务器 secret store。
