# ChatGPT Plus Refresh

这个项目通过 GitHub Actions 运行一次 Codex CLI 登录检查。工作流发送一条简短提示词，检查回复中是否有一行 `OK`。如果 Codex 更新了登录缓存，工作流会尝试把新的 `auth.json` 写回 GitHub Actions Secret，供后续运行使用。

工作流位于 [`.github/workflows/codex-ping.yml`](.github/workflows/codex-ping.yml)，通过 `workflow_dispatch` 接收手动触发或外部定时服务的请求。

## 配置 GitHub Actions

1. 在可信的本机为 CI 创建独立的 `CODEX_HOME`。在这个目录的 `config.toml` 中设置 `cli_auth_credentials_store = "file"`，然后在该环境下运行 `codex login`，用 ChatGPT 账号完成浏览器登录。生成的 `auth.json` 只供这个 CI 工作流使用。此登录方案适用于可信的私有仓库和运行环境。[Codex CI 登录文档](https://learn.chatgpt.com/docs/auth/ci-cd-auth)
2. 在仓库的 **Settings → Secrets and variables → Actions → Repository secrets** 中添加以下两项。

   | Secret | 用途 |
   | --- | --- |
   | `CODEX_AUTH_JSON` | CI 专用 `auth.json` 的完整内容，登录类型为 `chatgpt`。 |
   | `CODEX_SECRET_WRITER` | 用于回写 `CODEX_AUTH_JSON` 的 GitHub 细粒度个人访问令牌。仓库范围只选当前仓库，将仓库权限 **Secrets** 设为 **Read and write**。 |

3. 把工作流放在仓库的默认分支（本仓库为 `main`），然后打开 **Actions → Codex Plus ping → Run workflow**，先手动跑一次。运行成功后再配置外部定时触发。

认证文件和令牌请保存在对应的 Secret 或调度服务配置中。[GitHub 仓库 Secret 权限](https://docs.github.com/en/rest/actions/secrets#create-or-update-a-repository-secret)

## 配置外部定时触发

在外部服务（例如 cron-job.org）创建并启用 HTTP 定时任务。时区选 `Asia/Shanghai`，cron 填 `0 4,10 * * *`，即每天北京时间 **04:00 和 10:00**。如果使用图形化设置，小时选 `4` 和 `10`，分钟选 `0`，其余日期字段选全部。[cron-job.org 调度文档](https://docs.cron-job.org/rest-api.html#jobschedule)

为调度服务单独创建一个只授权给目标仓库的细粒度 GitHub PAT，将仓库权限 **Actions** 设为 **Read and write**。把它作为以下请求的 Bearer 令牌。[GitHub workflow dispatch API](https://docs.github.com/en/rest/actions/workflows?apiVersion=2026-03-10#create-a-workflow-dispatch-event)

```http
POST https://api.github.com/repos/OWNER/REPO/actions/workflows/codex-ping.yml/dispatches
Authorization: Bearer <DISPATCH_PAT>
Accept: application/vnd.github+json
Content-Type: application/json
X-GitHub-Api-Version: 2026-03-10

{"ref":"main"}
```

将 `OWNER/REPO` 替换为目标仓库，例如 `Zzzcy-tx/chatgpt-plus-refresh`。若默认分支名不同，同时调整请求体中的 `ref`。在调度服务试跑后，到 GitHub Actions 确认出现新的 **Codex Plus ping** 运行记录，并检查工作流是否通过。

## 常见问题

- **调度服务返回 `401 Unauthorized`**。检查 `Authorization` 请求头的 `Bearer` 格式和触发专用 PAT 的有效期。
- **Actions 日志显示 `refresh token was already used`**。用 CI 专用的独立目录重新运行 `codex login`，更新 `CODEX_AUTH_JSON` 后再发起一次新运行。尽量避免让多次运行同时读取并刷新同一份凭据。
- **`Save login if Codex refreshed it` 写回失败**。检查 `CODEX_SECRET_WRITER` 的有效期、仓库授权和 **Secrets: Read and write** 权限。

## 许可证

本项目以 GNU General Public License v3.0（`GPL-3.0-only`）发布。完整英文原文见 [`LICENSE`](LICENSE)。
