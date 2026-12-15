# CI/CD 升级指南：环境变量契约与生产发布 SHA 守卫

本指南说明如何把 `fix/env-schema` 和 `fix/release-sha-guard` 中的 CI/CD 增强迁入 `main`。这两个功能分支仍需单独审查和合并；本文件只提供迁移步骤，不会自动应用其代码。

## 环境变量契约（R-09）

环境契约为运行时变量建立单一机器可读清单，并在 PR 和 `main` 推送时校验声明是否一致。分支中的实现由以下文件组成：

- `infra/env.schema.json`：变量元数据，包括是否为密钥、是否必需、适用平台、代码消费者和取值来源。文件中不得保存实际密钥值。
- `scripts/lib/env-schema.mjs`：纯校验逻辑。
- `scripts/check-env-schema.mjs`：读取 schema、`.env.example`、Vercel manifest 和 Render manifest，并提供本地校验入口。
- `.github/workflows/env-contract.yml`：对环境配置相关改动运行校验和负向自测。

### 迁移步骤

1. 将 `fix/env-schema` 中的上述文件迁入目标分支。若以 cherry-pick 迁移，先检查目标分支是否已有等效实现，避免重复添加。
2. 对照 `.env.example`、`infra/vercel-env-manifest.json` 和 `infra/render-env-manifest.json` 补齐 `infra/env.schema.json`。每个变量都应记录使用方和来源。只记录元数据，不记录值。
3. 在 Node.js 22 环境运行：

   ```bash
   node scripts/check-env-schema.mjs
   node scripts/check-env-schema.mjs --self-test
   ```

   第一条命令验证仓库当前声明。第二条命令验证五类违规输入确实会失败，包括未登记变量、重复 schema 键、缺少必需声明、公开变量被标为密钥，以及 manifest 中出现未登记变量。
4. 提交 PR，并确认 `Env Contract` 工作流在相关改动上通过。工作流会检查 `.env.example`、`infra/**`、校验器及其工作流文件；不相关改动不会触发它。
5. 若要把 `Env Contract` 设为分支保护必需检查，先调整触发方式。当前工作流使用路径过滤；GitHub 对被跳过的必需工作流可能保留待处理状态，进而阻塞 PR。可移除工作流级路径过滤，或使用始终运行的必需检查，再在 job 内按路径条件执行校验。

当前校验器会检查 schema 键重复、声明来源覆盖、`secret`/`required` 类型、`NEXT_PUBLIC_` 密钥标记及消费者元数据。`platforms` 和 `source` 目前是供维护者阅读的元数据，不由校验器完整验证；新增规则时应同步扩充校验器和负向自测。

## 生产发布 SHA 守卫（R-12）

`fix/release-sha-guard` 加强从 staging 晋级到 production 的手动发布流程。staging 工作流在 `main` 推送后部署并运行 smoke；production 工作流要求输入 `confirm_sha`，确认该 SHA 与本次工作流的 `github.sha` 相同，并查询成功的 `Deploy Staging` 记录。production 部署还绑定 GitHub `production` Environment，之后运行 smoke 并记录发布摘要。

### 迁移前准备

1. 将 staging 与 production 分别绑定到正确的 Vercel 项目。staging 使用 `VERCEL_PROJECT_ID_STAGING` 和 `VERCEL_TOKEN`；production 使用 `VERCEL_PROJECT_ID_PRODUCTION` 和 `VERCEL_TOKEN_PROD`。两枚部署 token 应为各自项目授权的 token。
2. 配置 `VERCEL_ORG_ID`。将 ID 放在变量中，将 token 放在 GitHub Secret 中。不要把凭据写入 workflow、日志或仓库文件。
3. 在 GitHub 创建或检查 `production` Environment，设置必需审查人和允许部署的分支。没有审查规则时，Environment 不会提供人工审批门槛。
4. 确认 `Release Production` 工作流具备 `actions: read` 权限，以便查询 staging 运行记录；不要授予不需要的写权限。
5. 确认 `Deploy Staging` 的 smoke 验证部署版本和 health 响应中的 SHA。发布守卫依赖该 staging 记录证明目标 SHA 已通过验证。

### 发布步骤

1. 合并代码到 `main`，记录该提交 SHA。
2. 等待该 SHA 对应的 `Deploy Staging` 工作流成功，并确认 smoke 通过。
3. 从 `main` 手动运行 `Release Production`，将 `confirm_sha` 填为 staging 成功运行对应的完整 SHA。
4. 审查人通过 `production` Environment 审批后，工作流再次检查 SHA 和 staging 成功记录，再部署并运行 post-release smoke。
5. 若部署或 smoke 失败，按仓库的回滚流程提交 revert PR；不要通过直接改写 production 来绕过发布审计。

守卫当前只查询最近 100 条成功的 staging 运行。很旧的 staging 记录可能无法命中；发布失败时先确认目标 SHA 的 staging 运行仍在查询范围内。手动触发时选择 `main`，不要从未审查的分支运行发布工作流。

## 合并前检查

- 环境 schema 与 `.env.example`、Vercel manifest、Render manifest 一致，且不含密钥值。
- 本地契约校验和五项负向自测均通过。
- `Env Contract` 是否作为必需状态检查，已与路径过滤行为一起验证。
- staging、production 的项目 ID 与 token 分离，`production` Environment 已配置审查人和分支限制。
- staging smoke 能证明准确的提交 SHA；production 输入同一 SHA 后才允许继续。
