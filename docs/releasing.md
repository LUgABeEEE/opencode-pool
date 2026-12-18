# 发版（GitHub Actions → npm）

一条命令发布：打 tag 推上去，剩下交给 `.github/workflows/release.yml`。
同一个 tag 会发**两个包**：`opencode-pool`（本体，仓库根）与
`dsh-plugin-opencode-pool`（DSH 插件，`dsh-plugin/`）。
不需要在本机 `npm login`（npm 的 web 登录会回落到交互式用户名 / 密码 / OTP，
无人值守时走不通）。

## 一次性准备：Trusted Publishing（推荐，OIDC）

workflow 走 npm 的 **Trusted Publishing**（OIDC），不再依赖长期 token：
`npm publish` 在 GitHub Actions 里自动换一张短命证书（`id-token: write` 已在
`release.yml` 顶层）。两个包**各配一次**：

1. 打开 <https://www.npmjs.com/package/opencode-pool/access> →
   Settings → **Trusted publishing** / Trusted Publisher → 选 **GitHub Actions**
2. 填：Organization or user = `LUgABeEEE`，Repository = `opencode-pool`，
   Workflow filename = `release.yml`；**勾上允许 `npm publish`**（默认只允许
   `npm stage publish`，不勾会 404）
3. 对 <https://www.npmjs.com/package/dsh-plugin-opencode-pool/access> 重复一遍
4. 配好后 **2 天内**完成一次成功发布，否则这条 trusted publisher 会过期

要求：publish job 的 Node 版本 ≥ 22.14（workflow 已用 24，自带 npm ≥ 11.5.1）。
配好之后 `NPM_TOKEN` secret 可以删掉。

### 回退：NPM_TOKEN（不再推荐）

仍然支持用 repository secret `NPM_TOKEN` 兜底：npmjs.com → Access Tokens →
**Generate New Token**（Granular，Read and write）→ 勾 **Bypass 2FA**；
然后
```bash
gh secret set NPM_TOKEN --repo LUgABeEEE/opencode-pool   # 交互式粘贴，输入不回显
```
⚠️ 2026 年起新增的 write 型 granular token **默认 7 天过期**（最长 90 天）。
过期后 `npm publish` 会在 PUT 阶段报 `E404 ... is not in this registry`，
很容易被误判成「包不存在」——实际是认证失效。所以别把它当长期方案。

## 每次发版

1. 改版本号（**四处**必须一致，workflow 会逐个校验）：

   | 文件 | 字段 |
   | --- | --- |
   | `package.json`（仓库根，`opencode-pool`） | `version` |
   | `dsh-plugin/package.json`（`dsh-plugin-opencode-pool`） | `version` |
   | `pyproject.toml` | `version` |
   | `opencode_pool/__init__.py` | `__version__`（不强制，但别落下） |

2. 更新 `CHANGELOG.md`，走 PR 合进 `main`（`main` 有分支保护：5 个必需检查 + PR）
3. 打 tag 并推送：

   ```bash
   git checkout main && git pull
   git tag v0.2.3
   git push origin v0.2.3
   ```

4. Actions 里等 `release` 跑完：version 校验 → 回归 → `npm pack --dry-run` →
   `npm publish --provenance` → 建 GitHub Release。

## 暂存发布（staged）

granular token 的发布会进 npm 的「暂存发布」：registry 里先出现包元数据和一个
`0.0.0-stage` 占位版本，**包体 tarball 返回 404**，要在网页上批准后才可下载。
判据：

```bash
curl -sI https://registry.npmjs.org/<包名>/-/<包名>-<版本>.tgz | head -1   # 404 = 未批准
```

根治办法是 **Trusted Publishing**（OIDC）：npm 包设置 → Trusted Publisher →
GitHub Actions（仓库 `LUgABeEEE/opencode-pool`、workflow `release.yml`）。
之后 Actions 用 OIDC 直接发、不再进暂存，也不需要 `NPM_TOKEN`；
要求发布环境 npm ≥ 11.5（把发布 job 的 node 版本升到 24 即可）。
两个包要**分别**配一次。

## 预演与重跑

- 预演：Actions → "release" → **Run workflow** → 勾 `dry_run`（只打包，不发布）
- 重跑安全：同版本已存在时 `npm view` 会命中，workflow 记一条 notice 并跳过，
  不会红；Release 已存在也跳过

## 失败怎么判

| 报错 | 原因 |
| --- | --- |
| `缺少 NPM_TOKEN secret` | 没配或名字拼错（必须是 `NPM_TOKEN`） |
| `tag x 与 dsh-plugin/package.json y 不一致` | 版本号没同步就打了 tag |
| `EOTP` / `one-time password` | 用了 Publish token 而不是 Automation token |
| `403 Forbidden — you do not have permission` | token 属于别的账号，或该包名已被别人占用 |
| `provenance` 相关报错 | 仓库必须 public，且 workflow 要 `id-token: write`（本文件已给） |

## 撤销

- 发布后 72 小时内：`npm unpublish dsh-plugin-opencode-pool@x.y.z --force`（需要 token 与权限）
- 超过 72 小时：只能发新版本修（`0.0.0` 之类占位也可以 `npm deprecate` 标记）
