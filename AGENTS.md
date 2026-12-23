# Vrakulo Review Agent Home

本仓库是 Vrakulo 项目的 Review Agent Home Repo，用于集中存放跨仓库共享的审查 skills、导航指针与跨项目文档。请在本仓库启动会话，再根据下方指针按需访问或克隆各子仓库。

## Other Repos

工作仓库的基础目录从环境变量 `REPOS_DIR` 解析为绝对路径；若 `REPOS_DIR` 不存在，则回退到本仓库根目录下的 `repos`。下文以 `$REPOS_DIR` 表示该基础目录，仓库路径格式为 `$REPOS_DIR/<owner>/<repo>`。

- **iac** (AWS & Box2 基础设施即代码，使用 Terraform / Terramate 管理 `global/`、`modules/`、`live/`): `$REPOS_DIR/ZenAI-International-Corp/iac`. Clone from `git@github.com:ZenAI-International-Corp/iac.git` if missing. 修改前必须先阅读其 `AGENTS.md`（常规变更严禁本地执行 `terraform apply`/`destroy`，必须通过 PR 由 CI/CD 执行）。
- **qianshou** (千手 Monorepo：包含运营端 Web 控制台 `apps/web`、控制面 `apps/console`、AI Agent `apps/brain`、运行时网关 `apps/gateway`、桌面客户端 `apps/runtime`、千手输入法 `apps/ime` 与环境检测 `EnvScanApp`): `$REPOS_DIR/ZenAI-International-Corp/qianshou`. Clone from `git@github.com:ZenAI-International-Corp/qianshou.git` if missing. 访问或修改前请先阅读其 `AGENTS.md`、`docs/GLOSSARY-MAP.md` 与 `docs/adr/`（Multica workspace `zrd`，project `千手` / `dd31f648-0d57-44b3-84b2-e995897a3d36`）。
- **miaobi** (妙笔内容引擎 Monorepo：Go `apps/server`、Next.js `apps/web`、Node/TypeScript `apps/agent`，工作流注册表 `workflows/`): `$REPOS_DIR/ZenAI-International-Corp/miaobi`. Clone from `git@github.com:ZenAI-International-Corp/miaobi.git` if missing. 修改前先阅读其 `AGENTS.md`（合并前 rebase 到 `main`；含数据库迁移的 PR 必须 rebase 后跑 `make migrate-check`；Multica workspace `zrd`，project `妙手` / `8e268b36-a44e-4094-9ed5-dc1ef13707fe`）。
- **kaiwu** (开悟：FastAPI Python 后端 `app/` + React 用户端 `frontend-web/`、运营端 `frontend-admin/`、Flutter 移动端 `frontend-mobile/`): `$REPOS_DIR/ZenAI-International-Corp/kaiwu`. Clone from `git@github.com:ZenAI-International-Corp/kaiwu.git` if missing. 修改前先阅读其 `AGENTS.md`（Multica 工作区 `zrd`，project 开悟 / `d45d6301`，issue 前缀 `ZRD`）。
- **protobufs** (跨服务共享的 Protobuf 契约仓库：buf 管理的 .proto 合约集，覆盖 auth_service / carbuki_service / cs / elevenlabs / yogg 等服务): `$REPOS_DIR/ZenAI-International-Corp/protobufs`. Clone from `git@github.com:ZenAI-International-Corp/protobufs.git` if missing. PR 需通过 Buf CI（buf lint + buf breaking against main）；本地 pre-commit 自动执行 buf format/lint/breaking（要求 buf ≥ 1.54.0）。
- **zhuangyuan** (状元：统一 Web 运营控制台，Next.js App Router + connect-es / connect-query + TanStack Query v5 + next-intl): `$REPOS_DIR/ZenAI-International-Corp/zhuangyuan`. Clone from `git@github.com:ZenAI-International-Corp/zhuangyuan.git` if missing. 修改前先阅读其 `AGENTS.md`（Multica workspace `zrd`）。

## Git Worktree

为仓库 checkout worktree 时，以该仓库下的 `.agents/worktrees/` 作为基础目录（即 `<repo>/.agents/worktrees/<worktree-name>`）。

`.agents/worktrees/` 目录下需有内容为 `*` 的 `.gitignore` 文件，使目录内的 worktree 保持未跟踪。checkout worktree 前确认其存在，缺失则补上。

## Docs

- **The Home Repo Pattern**（The Home Repo Pattern 一文的英文原文存档：单个仓库集中存放 skills、AGENTS.md 与共享文档，并用导航指针指向其他仓库，含可复制的 setup prompt）: `docs/the-home-repo-pattern.md`。来源 <https://www.aihero.dev/the-home-repo-pattern>。

## 审查约定

- 审查默认只读：报告发现与建议，不直接重写代码，除非用户明确要求。
- 审查范围以用户给出的 fixed point（commit / branch / tag / merge-base）为准；未给出时先询问。
- 审查流程、五轴检查、严重级别与输出模板以 `code-review-and-quality` skill 为准；本文件不重复其内容。
- 按任务选用：安全深查用 `security-audit`，保持行为不变的精简用 `code-simplification`，废弃与迁移用 `deprecation-and-migration`。
- 开工前先读被审查仓库的 `AGENTS.md`，以及与该改动相关的 `docs/adr/` 与 GLOSSARY。
- 发布审查意见时必须说明来源：人类提出的意见标注为 `@<user.name>`（如 `@xezzon`）；AGENT 提出的意见标注为 `Powered by <Harness> with <Model>`（如 `Powered by OpenCode with deepseek-flash`）。
