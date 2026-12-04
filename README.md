# aidlc-platform

AI-DLC（AI-Driven Development Lifecycle）在 GitHub Projects v2 上的平台仓库：**配置单一事实来源 + 一键 bootstrap 脚本 + 落地手册**。
每个新倡议（initiative）用一条命令得到一套完整配置的仓库 + 看板。

## 文档

| 文档 | 给谁 | 内容 |
|---|---|---|
| [`docs/playbook.md`](docs/playbook.md) | 所有角色、平台管理员 | 落地手册：角色与职责分离、13 列、Gate 指令、澄清问题与答案台账、日常操作（含手动推送模式）、切换 AI、改流程、平台变更走 PR、实跑中修复的问题、已知限制 |
| [`docs/demo-runbook.md`](docs/demo-runbook.md) | 演示人 | 20–25 分钟客户演示剧本：演示前检查、分幕操作与讲解要点、AI 生成慢时的兜底、常见问题 |
| [`docs/ui-checklist.md`](docs/ui-checklist.md) | 平台管理员 | API 不支持的 UI 手工步骤（约 5 分钟）与内置 workflows 关闭检查 |
| [`docs/ghec-migration.md`](docs/ghec-migration.md) | 平台管理员、客户 IT | 迁移到客户 GitHub Enterprise Cloud + Copilot：前置条件、GitHub App 权限、部署命令、Copilot 端到端流程、试点验证项、回滚、沙箱与客户环境差异 |

- 配置：[`config/aidlc.config.json`](config/aidlc.config.json) —— 看板列、字段、视图、标签、teams、Gate 规则
- 项目模板仓库：`aidlc-project-template`（Issue 表单、CODEOWNERS、Actions、AI runner）

## 目录

```
config/aidlc.config.json      单一事实来源（脚本、Actions、本地 runner 都读它）
bootstrap/
  setup_org.py                一次性 org 初始化：Issue Types、Teams+成员、模板 Project（字段/视图/关闭内置 workflows/标记模板）
  new_project.py              新建项目：仓库(模板) + Project(复制模板) + 关联 + 变量 + 标签 + 权限 + 环境 + ruleset
  setup_app_secrets.py        设置 org 变量 AIDLC_APP_ID 与密钥 AIDLC_APP_PRIVATE_KEY（visibility=all）
  sync_config.py              校验配置并复制到模板仓库 .github/aidlc/aidlc.config.json
  export_project.py           导出线上 Project 的字段/选项/视图/workflows（--compare 与 config 比对）
  gh.py                       gh CLI 封装（只读请求重试、写操作不自动重试、清晰报错、dry-run/offline）
  aidlc_config.py             配置加载与校验
  payloads.py                 纯函数：API 请求体与变更计划
  project_ops.py              Project 相关的幂等操作（GraphQL + REST views）
  checklist.py                无法自动化的 UI 步骤清单
env/sandbox.json              沙箱 org 的角色成员（职责分离）
docs/                         落地手册、演示剧本、UI 清单、GHEC 迁移指南（见上表）
tests/                        单元测试（python3 -m unittest）
```

## 前置条件

- Python 3.11+（只用标准库）
- `gh` CLI ≥ 2.48（建议最新），已登录：`gh auth refresh -h github.com -s project,admin:org`
- 执行人为 org owner（创建 teams、Issue Types、rulesets、环境、org 变量/密钥）

## 快速开始

```bash
# 0. 校验配置并同步到模板仓库
python3 bootstrap/sync_config.py

# 1. 一次性初始化 org（先 --dry-run 看计划）
python3 bootstrap/setup_org.py --org aidlc-demo-lab --members-file env/sandbox.json --dry-run
python3 bootstrap/setup_org.py --org aidlc-demo-lab --members-file env/sandbox.json
#    按脚本最后打印的清单（或 docs/ui-checklist.md）完成 UI 步骤（推荐模板、视图 slice by 等）

# 2. 创建 GitHub App（如 aidlc-bot-<org>，权限见 docs/playbook.md 第 9.2 节）后，写入 org 凭据
python3 bootstrap/setup_app_secrets.py --org aidlc-demo-lab --app-id <APP_ID> --key-file <私钥.pem>

# 3. 每个新项目一条命令
python3 bootstrap/new_project.py --org aidlc-demo-lab --repo loyalty-points --title "会员积分系统" [--ai-agent Kiro]
```

所有写 GitHub 的脚本都：
- **幂等**：先读现状，已存在则跳过，不一致则按 config 补齐（默认不删除线上多出的选项）
- 支持 `--dry-run`（执行只读查询，写操作只打印 `[计划]`）与 `--offline`（完全不联网的演练）
- 中文输出，结尾汇总所有警告

## 关键设计决定

| 决定 | 原因 |
|---|---|
| 视图用 REST `POST /orgs/{org}/projectsV2/{n}/views` 创建 | GraphQL `createProjectV2View` 不能设置 `group_by` / `vertical_group_by`（看板列）；REST 失败时回退 GraphQL 并提示在 UI 补设 |
| Team 的 name 用 slug（如 `aidlc-po`），中文名放 description | GitHub 按 name 生成 slug，中文会被丢弃；Actions 按 config 里的 slug 校验成员 |
| 删除已启用的 Project 内置 workflows | 状态由 Actions 统一管理；“Item closed → Done” 会与 code-pr/deploy 流转冲突。API 只有 `deleteProjectV2Workflow` |
| 所有 AI-DLC teams 对仓库 push 权限 | CODEOWNERS 要求代码所有者有写权限 |
| ruleset：所有 PR 1 个批准（含 Code Owners）+ App bypass（`pull_request` 模式） | 文档 Gate 的审批是 Intent 上的 `/approve`，由 App 合并产物 PR；代码 Gate 的审批是 PR Review |
| 单选选项更新总是带原 option id | `updateProjectV2Field` 是整体覆盖语义，不带 id 会清空卡片上的值 |
| org 密钥用 `gh secret set` 写入 | 需要 libsodium sealed box 加密，标准库无法实现；私钥经 stdin 传入 |

## 测试

```bash
python3 -m unittest discover -s tests -v
# 可选：联网用 GraphQL introspection 校验所有 mutation 的 input 结构（只读）
AIDLC_LIVE_SCHEMA=1 python3 -m unittest discover -s tests -p 'test_schema_live.py' -v
```
