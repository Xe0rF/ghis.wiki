# Remote Development and SSH Agent Forwarding

## What `forwarded-agent` means

`forwarded-agent` is for a Git working session on a remote host. The private key remains in the local SSH Agent (for example, 1Password); the remote host receives only an SSH Agent protocol socket.

The connection flow is:

```text
remote Git/OpenSSH
  -> remote SSH_AUTH_SOCK
  -> SSH Agent forwarding channel
  -> local 1Password SSH Agent
  -> local approval and private-key operation
```

The remote host does not receive the private key. It can still ask the forwarded Agent to authenticate or sign while the SSH session is active, so forwarding must only be enabled for hosts and processes you trust.

`ghis` does not implement a private-key relay, export, synchronization service, or custom RPC. It also does not approve 1Password requests on the user's behalf.

## Prerequisites

The local SSH client must request forwarding, either temporarily:

```sh
ssh -A user@remote-host
```

or in `~/.ssh/config`:

```sshconfig
Host remote-dev
    HostName example.test
    User user
    ForwardAgent yes
```

The remote SSH server must permit forwarding with `AllowAgentForwarding yes`. `ghis` does not modify the local SSH client configuration or the remote `sshd_config`.

The local Agent must be running, unlocked, and expose the Profile's expected public key. 1Password approval still happens locally. For VS Code Remote, containers, jump hosts, or multiple SSH hops, verify forwarding at every boundary; the first SSH connection does not guarantee that a later container or hop has a usable socket.

After login, OpenSSH normally creates a temporary remote socket and sets `SSH_AUTH_SOCK`. Check only whether it works; do not publish the socket path:

```sh
printf 'SSH_AUTH_SOCK=%s\n' "${SSH_AUTH_SOCK:+available}"
ssh-add -L
```

## ghis behavior

A Profile can select the transport explicitly:

```toml
[profiles.work.signing]
enabled = true
transport = "forwarded-agent"
signing_key = "/home/user/.ssh/work-signing.pub"
fingerprint = "SHA256:example"
```

For this transport, ghis:

- reads only the current process's non-empty `SSH_AUTH_SOCK`;
- requires an explicit public-key or fingerprint selector;
- compares the Agent's public key/fingerprint exactly and never selects an unconfigured single key;
- does not search Profile-configured authentication sockets or local 1Password socket paths;
- does not generate `IdentityAgent` or replace `SSH_AUTH_SOCK`;
- does not discover or write a local `op-ssh-sign` path;
- uses an explicitly configured remote signing program only when that program is available;
- when `program` is omitted, lets the remote Git/OpenSSH installation provide its default SSH signing implementation.

Missing socket, unavailable Agent, empty Agent, missing selector, key mismatch, or an explicitly configured but unavailable signer stops a signing operation rather than falling back to another identity.

`local-agent` remains the default for old configurations. It keeps the existing local socket and 1Password discovery behavior and is not interchangeable with `forwarded-agent`.

## Authentication and signing are separate

The key used to authenticate a Git SSH connection and the key used to sign a commit may be different. A successful `git push` therefore does not prove that the expected commit-signing key is available. Configure and verify the signing public material or fingerprint separately.

A forwarded Agent can be used for both activities, but ghis still validates the signing selector before a signed commit. It never assumes that the first or only Agent key is correct.

## Failure diagnosis

Use read-only checks on the remote:

```sh
ghis --profile work doctor --json
ssh-add -L
git config --show-origin --get user.signingKey
git config --show-origin --get gpg.ssh.program
```

Do not paste private keys, Agent contents beyond the necessary public fingerprint, tokens, or raw remote URLs into tickets or logs. If `SSH_AUTH_SOCK` is unavailable, reconnect with forwarding enabled or ask the server administrator to check `AllowAgentForwarding`; do not point a remote Profile at a local-only 1Password socket.

## Trust and lifecycle

Forwarding ends with the SSH session. A new session can have a different temporary socket, Agent contents, or local approval state. ghis therefore evaluates the current environment at operation time and does not persist the socket path.

Disconnect forwarding, use a separate bot key, or use a workload identity for unattended CI and service accounts. A personal 1Password Agent with forwarding is intended for an interactive, trusted remote-development session, not a general-purpose server secret store.
