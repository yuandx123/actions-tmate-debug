# actions-tmate-debug

通过阿里云 `frps` + CI 上的 `frpc`，把 GitHub Actions runner 的 SSH 暴露出来做调试。

## 连接方式

Workflow 跑起来后，用本机已有密钥连接：

```bash
ssh -p 50090 root@112.74.45.223
```

sshd 以 root 运行，仅公钥登录 root。端口以 Variables 里的 `FRPC_REMOTE_PORT` 为准。

## GitHub 配置

| 类型 | 名称 | 用途 |
|------|------|------|
| Variable | `FRPS_ADDR` | frps 公网地址 |
| Variable | `FRPS_PORT` | frps 控制端口 |
| Variable | `FRPC_REMOTE_PORT` | SSH 对外映射端口 |
| Variable | `FRP_VERSION` | frp 版本（需与 frps 匹配） |
| Secret | `FRPS_TOKEN` | frps auth token |
| Secret | `CI_SSH_PUBLIC_KEY` | 写入 `/root/.ssh/authorized_keys` 的公钥 |

## 用法

1. Actions → **Debug with frpc SSH** → **Run workflow**
2. 等日志出现 `SSH ready`
3. 本机 `ssh -p <FRPC_REMOTE_PORT> root@<FRPS_ADDR>`
4. 调试结束后请 **Cancel workflow**（托管 runner 最长约 6 小时，无法真正无限）

## 工作流

见 [`.github/workflows/debug-frpc.yml`](.github/workflows/debug-frpc.yml)
