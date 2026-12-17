# actions-tmate-debug

用于调试 DeepSeek 分享中的 **方案一**：在 GitHub Actions 托管运行器上通过 `mxschmitt/action-tmate` 打开交互式 Shell。

参考对话：https://chat.deepseek.com/share/r47fhoxdacbs54z2oa

## 用法

1. 打开本仓库 **Actions** → **Debug with tmate** → **Run workflow**
2. 保持 `Enable tmate session` 为 true，选择 runner（默认 `ubuntu-latest`）
3. 打开该次 run 的日志，找到 `Setup tmate session` 步骤中的 SSH / Web 连接信息
4. 用本地终端连接，例如：

```bash
ssh <user>@<host>
```

5. 调试结束后在会话里执行 `exit` 或等待超时，workflow 会继续结束

## 安全说明

- 已启用 `limit-access-to-actor: true`，仅触发者可连入
- 不要在来自 Fork 的 PR 中启用 tmate
- 公开仓库跑 Actions 不占用私有仓库免费额度

## 工作流文件

见 [`.github/workflows/debug-tmate.yml`](.github/workflows/debug-tmate.yml)
