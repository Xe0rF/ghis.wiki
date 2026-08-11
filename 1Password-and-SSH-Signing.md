# 1Password 与 SSH 签名

## 先区分三件事

`ghis` 中容易混淆的三项能力彼此独立：

- **HTTPS push 认证**：由 `gh` 保存的 GitHub token 完成，不需要 SSH key。
- **SSH remote 认证**：只有 remote 使用 `git@...` 或 `ssh://...` 时才需要 Authentication Key。
- **SSH commit signing**：给 Git commit 加签名，可以继续使用 HTTPS remote；对应公钥在 GitHub 应登记为 Signing Key。

如果日常 remote 是 HTTPS，而 1Password 中的 key 只用于签名，就不需要把它作为 GitHub Authentication Key 上传。将认证和签名拆成不同 key 也更容易撤销和审计。

## 1Password 提供了什么

ghis 使用两个 1Password 组件：

- 1Password SSH Agent：通过 socket 向程序公开可用的**公钥**，真正签名时由 1Password 授权私钥操作。
- `op-ssh-sign`：Git 的 SSH 签名程序。Linux 桌面版常见位置是 `/opt/1Password/op-ssh-sign`。

ghis 不依赖 `op` CLI，不读取或复制私钥。它只会读取 Agent 返回的公钥、`.pub` 文件、SHA-256 指纹和签名程序路径。

先在 1Password 设置中启用 SSH Agent，并确认目标 key 允许由 Agent 使用。随后可以只读检查：

```sh
SSH_AUTH_SOCK="$HOME/.1password/agent.sock" ssh-add -L
ssh-keygen -lf "$HOME/.ssh/work-signing.pub" -E sha256
```

第一条命令列出 Agent 暴露的公钥，第二条计算本地 `.pub` 文件的指纹。两边必须是同一把 key。

## 为 Profile 启用签名

下面的例子继续使用 HTTPS push，只把 1Password key 用于 commit signing：

```sh
ghis profile add work \
  --login alice-work \
  --name "Alice Work" \
  --email 12345678+alice-work@users.noreply.github.com \
  --ssh one-password \
  --public-key ~/.ssh/work-signing.pub \
  --fingerprint SHA256:REPLACE_ME \
  --agent-socket ~/.1password/agent.sock \
  --sign \
  --signing-key ~/.ssh/work-signing.pub \
  --signing-program /opt/1Password/op-ssh-sign
```

`REPLACE_ME` 必须替换为 `ssh-keygen` 输出的实际 SHA-256 指纹。编辑已有 Profile 时使用同样的参数：

```sh
ghis profile edit work \
  --ssh one-password \
  --public-key ~/.ssh/work-signing.pub \
  --fingerprint SHA256:REPLACE_ME \
  --agent-socket ~/.1password/agent.sock \
  --sign \
  --signing-key ~/.ssh/work-signing.pub \
  --signing-program /opt/1Password/op-ssh-sign
```

当前版本的 TUI 不能完整编辑这一组字段，因此这部分仍以 CLI 为准。保存后检查：

```sh
ghis --profile work doctor
ghis sync
```

启用后，Profile fragment 会设置 `gpg.format=ssh`、`user.signingKey`、`gpg.ssh.program` 和 `commit.gpgSign=true`。Agent、目标公钥或签名程序不可用时，绑定 Profile 的 commit 会停止，不会改用另一把 key。

## 在 GitHub 手动登记 Signing Key

ghis 不上传 key。请在对应 GitHub 账号的 **Settings > SSH and GPG keys > New SSH key** 中手动操作：

1. `Key type` 选择 **Signing Key**。
2. 粘贴 `.pub` 文件的完整公钥内容。
3. 提交前再次核对目标账号和 SHA-256 指纹。

不要因为界面同时提供 Authentication Key，就把同一把签名 key 再登记为认证 key。只有明确要用 SSH remote 登录 GitHub 时才需要 Authentication Key，且推荐另建一把用途独立的 key。

## 三种 SSH mode

- `external`：SSH remote 完全交给现有 OpenSSH 配置和 Agent。适合需要 `Host` alias、ProxyJump 或其他复杂 SSH 设置的情况。
- `one-password`：优先发现 1Password Agent，并将 SSH remote 限制到指定 socket 和公钥。
- `managed`：采用同样的受限方式，但不把 Agent 来源描述为 1Password。

`one-password` 和 `managed` 会忽略用户 SSH config、禁用已有连接复用，并设置 `IdentitiesOnly=yes`。这能避免其他 Agent key 被误用，但也意味着 `Host` alias 和 ProxyJump 不会生效。纯 HTTPS 用户不会通过这些设置进行 push 认证。

## OpenPGP 智能卡是否还能使用

可以。Profile 没有启用 `--sign` 时，ghis 不会为它写入 SSH signing 配置，Git 仍可继承原有 OpenPGP/GPG 设置。`--sign` 在当前版本中专指 SSH commit signing，不代表 OpenPGP 智能卡。

GitHub 的公开 key 地址用途也没有改变：

- `https://github.com/USERNAME.gpg` 继续提供账号登记的 OpenPGP 公钥。
- `https://github.com/USERNAME.keys` 提供 SSH Authentication Key，不包含 SSH Signing Key。
- SSH Signing Key 可从 GitHub 的公开 API `/users/USERNAME/ssh_signing_keys` 读取。

如果服务器依赖 `.keys` 获取登录公钥，应另建并登记专用 Authentication Key；不要为了这个便利复用 commit signing key。

## 常见失败

- **Agent 可用但找不到 key**：核对 `.pub` 内容、指纹和 `ssh-add -L`；不要只看容易重复的 key 名称。
- **`op-ssh-sign` 不可执行**：检查 Profile 中的绝对路径和文件权限。
- **HTTPS push 正常但 commit 失败**：这是预期边界；push token 可用不代表签名 Agent 已解锁。
- **SSH remote 需要 alias 或跳板机**：改用 `external`，由系统 SSH 配置负责认证；ghis 的受限模式不会加载这些配置。
