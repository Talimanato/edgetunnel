# 上游同步记录（Upstream Sync Baseline）

本仓库已停止通过 GitHub Actions 自动同步上游（已移除 `.github/workflows/sync.yml`），转为独立维护。本文件用于记录每次对照/同步上游的时间与基线版本，方便后续查看上游新增功能并按需移植。

## 当前基线信息

| 项目 | 值 |
| :--- | :--- |
| **上游仓库** | `https://github.com/cmliu/edgetunnel` (`main`) |
| **上次同步时间** | `2026-12-17 20:56 (UTC+8)` / `2026-12-17T12:56:56Z` |
| **已同步上游 Commit** | `fc736822f42c8fe3ce400ae6c638471fdcf459c6` (`fc73682`) |
| **上游 Commit 提交时间** | `2026-12-15 22:43:21 +08:00` |
| **对应 `_worker.js` 版本号** | `2026-12-15 15:09:14` |
| **网页对比链接** | https://github.com/cmliu/edgetunnel/compare/fc736822f42c8fe3ce400ae6c638471fdcf459c6...main |

## 历史同步记录

| 同步日期 (UTC+8) | 上游 Commit | `_worker.js` 版本 | 说明 |
| :--- | :--- | :--- | :--- |
| `2026-12-17` | `fc73682` | `2026-12-15 15:09:14` | 同步至上游最新（含 HTTPS 代理握手修复、ALPN、expand、XHTTP xmux、伪装页修复、反 1101 特征）；内置 UI 改为自研精简版；外发 UA `Uid` 改为每次随机；停止自动同步。 |

## 如何检查上游后续更新

以后想查看上游在 `fc73682` 之后新增了哪些提交和改动，可以任选以下方式：

1. **直接在浏览器查看对比**：
   打开 https://github.com/cmliu/edgetunnel/compare/fc736822f42c8fe3ce400ae6c638471fdcf459c6...main

2. **通过 GitHub CLI 查看提交摘要**：
   ```bash
   gh api repos/cmliu/edgetunnel/compare/fc736822f42c8fe3ce400ae6c638471fdcf459c6...main \
     --jq '{ahead_by, commits: [.commits[] | {sha: .sha[0:7], date: .commit.committer.date, message: (.commit.message | split("\n")[0])}], files: [.files[] | {filename, additions, deletions}]}'
   ```

3. **通过本地 Git 拉取上游分支对比（不会自动修改当前分支）**：
   ```bash
   git remote get-url upstream >/dev/null 2>&1 || git remote add upstream https://github.com/cmliu/edgetunnel.git
   git fetch upstream main
   git log --oneline fc736822f42c8fe3ce400ae6c638471fdcf459c6..upstream/main
   git diff fc736822f42c8fe3ce400ae6c638471fdcf459c6..upstream/main -- CHANGELOG README.md
   ```

## 本仓库定制化清单（后续移植上游功能时注意保留）

1. **本地内置管理界面（`ui/`）**：
   - `ui/admin/index.html`、`ui/login/index.html`、`ui/noADMIN/index.html`、`ui/noKV/index.html` 托管在本仓库中，完全移除对远程 `https://edt-pages.github.io` 的依赖。
   - `_worker.js` 通过 `读取本地静态页面()` 使用 `env.ASSETS.fetch(...)` 提供页面，同时兼容 Cloudflare Pages 与 Cloudflare Workers（`wrangler.toml` 已配置 `[assets]` + `run_worker_first = true`）。
2. **外发请求 `User-Agent` 随机化**：
   - `_worker.js` 中的 `生成随机请求标识()` 会在每次请求 `SUBAPI`、优选 API 和优选订阅生成器时生成全新随机 6 位十六进制 `Uid/0x...`，不再暴露 `userID.slice(1, 7)`；XHTTP 自身协议头仍保留 `获取本机标识(userID)`。
3. **Telegram 代理入口前置鉴权**：
   - `_worker.js` 中 `api/v1/session`、`api/v1/ws`、`/?bridge=` 分支增加了 `管理员密码 && (...)` 判断，防止未配置 `ADMIN` 时使用可预测密钥。
4. **移除自动同步工作流**：
   - 已删除 `.github/workflows/sync.yml`，避免自动同步覆盖或冲突。以后手动移植上游功能完成后，请同步更新本文件的基线 Commit 与日期。
5. **后台节点列表与测速接口**：
   - `_worker.js` 在管理员 Cookie 鉴权保护下新增了 4 个接口：`/admin/nodes.json`（返回当前订阅下发的完整节点结构列表，不触发 `Get_SUB` 日志/TG 推送）、`/admin/speedtest`（本机 Worker 10 MB 随机字节下载测速流）、`/admin/resolve`（DoH 域名解析）与 `/admin/ping`（Worker 边缘 TCP 探活），供 `ui/admin/index.html` 的「节点与测速」分页调用。
