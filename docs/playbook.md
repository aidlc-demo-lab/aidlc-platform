# AI-DLC × GitHub 落地手册（Playbook）

> 适用对象：业务发起人、PO、架构师、开发负责人、发布负责人、平台管理员
> 基线：AI-DLC 方法论（Ideation → Inception → Construction → Operation），关键节点按 `awslabs/aidlc-workflows` v2.11.5
> 配置单一事实来源：`config/aidlc.config.json`（看板列、字段、视图、Gate 规则都由它定义）

---

## 1. 核心理念（一页看懂）

| 原则 | 落地方式 |
|---|---|
| 一张板，两种人 | 业务看「① 业务全景」「③ 我的待审批」；开发看「② AI-DLC 流程板」「④ Bolt 看板」 |
| AI 执行与人工 Gate 交替 | 看板列 🤖 = AI 在干活，👤 = 等某个角色拍板 |
| Gate 可审计、可强制 | 审批不靠拖卡片（看板拖动没有权限控制），而是靠 **评论指令 / PR Review / 环境审批**，并校验审批人所在 team |
| 产物即代码 | AI 生成的文档全部以 PR 形式进入 `aidlc-docs/intent-<N>/...`，天然留痕 |
| 看板由自动化驱动 | 卡片状态全部由 GitHub Actions 按配置流转；**请不要手工拖动卡片**，Project 内置 workflows 已全部关闭 |

---

## 2. 角色与团队

| 角色 | GitHub Team | 负责的 Gate | 怎么审批 | 沙箱成员 |
|---|---|---|---|---|
| 业务发起人 | `aidlc-business` | 👤 Go/No-Go、📈 运行反馈（验收） | Intent 上评论 `/approve` `/reject` `/changes`、`/done` | `epiphany97` |
| PO | `aidlc-po` | 👤 需求评审、👤 设计&Bolt评审（与架构师共同） | Intent 上评论 `/approve` `/changes` | `epiphany97` |
| 架构师 | `aidlc-architects` | 👤 设计&Bolt评审（与 PO 共同） | Intent 上评论 `/approve` `/changes` | `lwjepiphany-maker` |
| 开发负责人 | `aidlc-dev-leads` | 👤 代码评审 | 对 AI 代码 PR 做 **PR Review**（Approve / Request changes） | `lwjepiphany-maker` |
| 发布负责人 | `aidlc-release` | 👤 上线审批 | 在 Actions 里审批 `production` 环境部署 | `lwjepiphany-maker` |

**职责分离（沙箱即按此配置，见 `env/sandbox.json`）**：同一个人不同时承担业务侧（业务发起人/PO）和工程侧（架构师/开发负责人/发布负责人）的 Gate。因此「设计&Bolt评审」需要架构师和 PO **两个人分别** `/approve` 才会通过。

所有 AI-DLC teams 对项目仓库都是 **write（push）** 权限：CODEOWNERS 指定的 team 必须有写权限，其 Review 才会被识别为代码所有者审查（业务/PO 也会被自动请求审阅 `aidlc-docs/` 下的产物 PR）。

### 2.1 三类审批（这是有意的设计）

| Gate 类型 | 审批动作 | 谁来合并 | 为什么 |
|---|---|---|---|
| **文档 Gate**（Go/No-Go、需求评审、设计&Bolt评审） | 角色 team 成员在 **Intent issue** 上评论 `/approve` | GitHub App `aidlc-bot` 自动 squash merge 产物 PR | 业务人员不需要懂 PR；评论指令由 `gate-command.yml` 校验评论人是否属于对应 team，并留下审计评论 |
| **代码 Gate** | 开发负责人对代码 PR 做 **PR Review → Approve** | 开发负责人点 Merge | 分支规则要求所有 PR 至少 1 个批准（含 Code Owners）；AI 的 PR 由 App 署名，人可以批准 |
| **上线 Gate** | 发布负责人在 Actions 中 **Review deployments → Approve** | — | `production` 环境的 required reviewers = `aidlc-release` |

> 默认分支 ruleset（`aidlc-default-branch`）要求**所有 PR 至少 1 个批准**、禁止 force push 与删除。
> 由于文档 Gate 的审批发生在 Intent 评论里（而不是 PR Review），App `aidlc-bot` 被加为 ruleset 的 **bypass actor（仅限合并 PR 时）**，这样 `/approve` 后它才能合并产物 PR。App 不能直接 push 到默认分支。

---

## 3. 看板 13 列：谁在干活、怎么往下走

（列名来自 `config.statuses`；括号内为配置 key）

| # | 列 | 执行者 | 本列做什么 | 如何进入下一列 |
|---|---|---|---|---|
| 1 | 💡 意图池（intake） | 业务发起人 | 用 Issue 表单提交 Intent | 开发者运行 `python tools/aidlc.py run <N>` |
| 2 | 🤖 立项分析（ideation_ai） | AI | 意图捕获、范围定义、草图（1.1–1.6） | AI 提交产物 PR 后自动进入 3 |
| 3 | 👤 Go/No-Go（gate_go） | **业务发起人** | 阅读 initiative-brief 等产物 | `/approve` → 4；`/changes <原因>` → 2；`/reject` → 13 |
| 4 | 🤖 需求拆解（req_ai） | AI | 需求分析 + User Stories（2.3–2.4），可能提出澄清问题 | 产物 PR 就绪 → 5（有未答问题时 Waiting On = ❓ Answers） |
| 5 | 👤 需求评审（gate_req） | **PO** | 评审需求与故事 | `/approve` → 6；`/changes <原因>` → 4 |
| 6 | 🤖 设计与拆分（design_ai） | AI | 领域设计、Unit 拆分、Bolt 计划（2.6–2.9） | 产物 PR 就绪 → 7 |
| 7 | 👤 设计&Bolt评审（gate_design） | **架构师 + PO** | 评审设计与 Bolt 计划 | 两个角色都 `/approve` → 8，并**自动创建 Unit 子 issue、设置 Bolt** |
| 8 | 🤖 Bolt构建中（build_ai） | AI | 按 Unit 生成代码与测试（3.1–3.5） | AI 开代码 PR → 9 |
| 9 | 👤 代码评审（gate_code） | **开发负责人** | Review AI 生成的 PR | PR Approve + CI 绿 + Merge → 10；Request changes → 8（Revision +1） |
| 10 | 🧪 构建测试（test） | CI | 构建与测试（3.6–3.7） | 合并到 main 后进入 11 |
| 11 | 👤 上线审批（gate_release） | **发布负责人** | 审批 production 部署 | 环境审批通过并部署 → 12 |
| 12 | 📈 运行反馈（operate） | 业务 + 运维 | 运行、验收、反馈新需求 | 业务 `/done` → 13；问题提 Incident 形成新 Intent |
| 13 | ✅ 完成（done） | — | 结束 | — |

辅助字段：`Waiting On`（🤖 AI / 👤 Human / ❓ Answers / —）、`Approver Role`、`Gate Decision`、`Revision #`、`Artifact`（产物目录链接）、`Bolt`（3 天一个迭代）、`Unit ID`、`AI Agent`。

---

## 4. Gate 指令（在 Intent issue 下评论）

| 指令 | 何时可用 | 效果 |
|---|---|---|
| `/approve` | 当前列是 👤 文档 Gate，且你属于该 Gate 的 team | 给你所属的 team 打 `gate:approved:<team>` 标签；所有要求的 team 都批准后：合并产物 PR、Intent 进入下一列、Gate Decision = Approved、Revision 归零。设计 Gate 通过时自动创建 Unit |
| `/changes <原因>` | 同上 | 退回上一个 🤖 列，Revision +1，Gate Decision = Changes Requested；开发者重跑 runner，AI 会读取你写的原因 |
| `/accept-as-is` | Revision ≥ 3（`accept_as_is_after_revisions`） | 等同 `/approve`，Gate Decision = Accepted as-is（对齐 v2 规则：反复修改 3 次后可接受现状） |
| `/reject` | 仅 Go/No-Go | Intent → ✅ 完成，Gate Decision = Rejected，加 `aidlc:rejected`，关闭 PR 与 issue |
| `/done` | 📈 运行反馈 | Intent → ✅ 完成并关闭 |

非对应 team 成员的指令会被拒绝并回复说明；不在 Gate 列时会回复当前应做什么。

---

## 5. 新建一个项目（一条命令）

前提（平台管理员一次性完成，见第 8 节）：org 已初始化、GitHub App 已配置。

```bash
cd aidlc-platform
gh auth refresh -h github.com -s project,admin:org      # 首次需要

# 先演练，确认计划
python3 bootstrap/new_project.py --org <ORG> --repo loyalty-points --title "会员积分系统" --dry-run
# 真正执行
python3 bootstrap/new_project.py --org <ORG> --repo loyalty-points --title "会员积分系统"
```

脚本会：

1. 从模板仓库 `aidlc-project-template` 创建仓库（默认 public；GitHub Free 下 private 仓库不支持 rulesets/环境审批）
2. 复制模板 Project「AI-DLC 项目模板」（字段、视图一并带上；不含 draft issues），Bolt 迭代重置为从今天开始；模板不存在时按 config 直接创建
3. 删除已启用的 Project 内置 workflows（状态由 Actions 统一管理）
4. 关联 Project 与仓库；设置仓库变量 `AIDLC_PROJECT_OWNER` / `AIDLC_PROJECT_NUMBER` / `AIDLC_AI_AGENT`
5. 创建/更新标签；授予 5 个 AI-DLC teams push 权限，并设为 Project 协作者
6. 创建 `production` 环境（审批人 = `aidlc-release`）与默认分支 ruleset（App 作为 bypass）
7. 检查 org 级 `AIDLC_APP_ID` / `AIDLC_APP_PRIVATE_KEY` 与 App 安装范围
8. org 不是 `aidlc-demo-lab` 时，自动把 `.github/CODEOWNERS` 中的 org 名替换为实际 org

脚本可重复执行：已存在的资源会跳过或按 config 补齐，适合修复“半途失败”的情况。

常用参数：`--ai-agent Copilot`、`--visibility private`（GHEC）、`--prevent-self-review`（生产环境禁止自批）、`--app-id <N>`、`--start-date 2026-12-08`。

日常使用：
```bash
# 业务提交 Intent：仓库 → Issues → New issue → 「Intent」表单
# 开发者在本地触发 AI 执行当前阶段：
python tools/aidlc.py run <Intent 编号>
python tools/aidlc.py status <Intent 编号>
```

---

## 6. 切换 AI：Kiro → Copilot

看板与流程与 AI 工具无关，切换只改“谁来生成产物/代码”。

| 步骤 | 命令 / 操作 |
|---|---|
| 1. 新项目直接用 Copilot | `python3 bootstrap/new_project.py ... --ai-agent Copilot` |
| 2. 已有项目切换 | `gh variable set AIDLC_AI_AGENT --repo <ORG>/<REPO> --body Copilot`（新建卡片的 `AI Agent` 字段随之变为 Copilot） |
| 3. 生成产物 | `python tools/aidlc.py run <N> --agent copilot`（把任务交给 Copilot cloud agent）；Copilot 开好 PR 后运行 `python tools/aidlc.py finalize <N>` 补标记并推进到 Gate |
| 4. 代码 Unit | 把 Unit issue 指派给 Copilot（issue 侧栏 Assignees 或看板里打开 issue 指派） |
| 5. AI 规则 | 沙箱用 `.kiro/steering/`；Copilot 读取 `.github/copilot-instructions.md` 与 `AGENTS.md`（同源生成） |

前提：GHEC + Copilot Business/Enterprise，org 策略“Copilot in the cloud”已对相关成员开启。注意：Copilot 打开的 PR 触发的 Actions 默认需要有写权限的人点 “Approve and run workflows”。

---

## 7. 修改流程（改配置 → 同步）

所有列、字段、选项、视图、Gate 规则都在 `config/aidlc.config.json`。

```bash
# 1. 编辑配置（例如给 Approver Role 加一个“安全官”选项、给 gate 加一个 required team）
vim config/aidlc.config.json

# 2. 校验并同步到模板仓库（.github/aidlc/aidlc.config.json）
python3 bootstrap/sync_config.py                 # 校验失败会列出原因，不会写入
cd ../aidlc-project-template && git add -A && git commit -m "chore: 更新 AI-DLC 配置" && git push

# 3. 让看板对齐配置
python3 bootstrap/setup_org.py --org <ORG>                 # 更新模板 Project（新建的项目会继承）
python3 bootstrap/new_project.py --org <ORG> --repo <已有仓库> --title "<已有 Project 标题>"   # 对齐已有项目

# 4. 已有项目仓库的配置副本：用 --target 指向该仓库的本地克隆，然后开 PR
python3 bootstrap/sync_config.py --target ~/src/<已有仓库>
```

规则：
- 脚本只“补齐”，默认**不删除**线上多出的选项（删除会清空卡片上的值）；确需删除加 `--prune-options`。
- **改名 = 新增一个选项**：旧名会被保留，卡片仍停在旧选项上，需要手工迁移后再 `--prune-options`。
- 视图已存在时不会被修改（API 不支持修改分组/看板列）：在 UI 调整，或删除该视图后重跑脚本。
- 在 UI 里改了看板？用导出脚本把改动抓回来：
  `python3 bootstrap/export_project.py --org <ORG> --number <N> --compare`

---

## 8. 平台管理员：一次性初始化与 UI 手工步骤

```bash
gh auth refresh -h github.com -s project,admin:org
python3 bootstrap/setup_org.py --org <ORG> --members-file env/<你的成员文件>.json --dry-run
python3 bootstrap/setup_org.py --org <ORG> --members-file env/<你的成员文件>.json
# 创建 GitHub App 后：
python3 bootstrap/setup_app_secrets.py --org <ORG> --app-id <APP_ID> --key-file <私钥.pem>
```

成员文件格式：`{"teams": {"business": ["user1"], "po": [...], "architects": [...], "dev_leads": [...], "release": [...]}}`。
注意：GitHub 创建 team 时会把执行者自动加为 maintainer；提供成员文件时，脚本会把**未列出的执行者移出**（保证职责分离，`--keep-creator-in-teams` 可保留）。

### 8.1 以下步骤 API 不支持，需在 UI 完成（setup_org.py 结束时也会打印）

**A. Project 内置 workflows（模板 Project → … → Workflows）**
- [ ] 确认内置 workflows 已全部关闭（由 Actions 统一管理状态）。脚本已删除已启用的 workflow（API 只提供删除，不能关闭/配置）；如脚本提示删除失败，请手工关闭：Item closed、Pull request merged、Item reopened、Item added to project、Auto-add to project、Code changes requested、Code review approved、Auto-close issue、Auto-archive items。
- 原因：例如 “Item closed → Done” 会在 Unit 因 `Closes #M` 关闭时把卡片直接改成 ✅ 完成，跳过 🧪 构建测试 与 👤 上线审批。

**B. 视图细节（API 没有 slice by / field sum / column limit / roadmap 日期）**
- [ ] ② AI-DLC 流程板：Slice by = AI-DLC Phase；可给 👤 列设 Column limit（仅提示，不强制）
- [ ] ③ 我的待审批：Slice by = Status
- [ ] ④ Bolt 看板：需要只看当前 Bolt 时，过滤器追加 `bolt:@current`
- [ ] ① 业务全景（Roadmap）：Date fields 选 Target Date；Zoom = Quarter
- [ ] 每个视图修改后点 “Save changes”；如脚本提示无法删除默认 “View 1”，手工删除

**C. 组织设置**
- [ ] Settings → Projects → Templates：把「AI-DLC 项目模板」设为推荐模板（最多 6 个）
- [ ] Settings → Planning → Issue types：确认 Intent / Unit / Task / Bug / Incident 已启用
- [ ] 被邀请成员接受 org 邀请（pending 状态下 `/approve` 会被拒绝）

**D. GitHub App `aidlc-bot`**
1. Org Settings → Developer settings → GitHub Apps → New GitHub App（Webhook 可关闭）
2. 权限：Organization → Projects: Read & write、Members: Read；Repository → Contents / Issues / Pull requests: Read & write、Metadata: Read
3. 生成私钥（.pem），记下 App ID；Install App → 选择 org → **All repositories**
4. 运行 `setup_app_secrets.py`（设置 org 变量 `AIDLC_APP_ID`、密钥 `AIDLC_APP_PRIVATE_KEY`，visibility = all）
5. 若项目仓库在 App 配置之前创建：重跑 `new_project.py`，以便把 App 加入 ruleset bypass

---

## 9. 已知限制（GitHub 平台层面）

| 限制 | 影响 / 对策 |
|---|---|
| 看板拖动没有权限控制 | 任何有写权限的人都能拖卡片；真正的审批靠评论指令 + team 校验、PR Review、环境审批。请勿手工拖动 |
| 内置 workflows 不能用 API 创建/配置（只能删除） | 本方案关闭全部内置 workflows，状态由 Actions 管理 |
| View API 不全：无 slice by / field sum / column limit；已存在视图的分组/列不能用 API 修改 | 在模板 Project 里用 UI 调好，新项目通过复制继承 |
| 复制 Project 不带 items、协作者、仓库链接；auto-add 不复制 | 脚本重新关联仓库、设置协作者；卡片由 intake.yml 加入 |
| 单选选项“整体覆盖”：不带原 id 会清空卡片上的值 | 脚本更新时总是带上原选项 id；默认不删除旧选项 |
| `GITHUB_TOKEN` 不能访问 org Project | Actions 使用 GitHub App 令牌（`actions/create-github-app-token`） |
| Actions 不能被看板卡片移动触发（`projects_v2_item` 不是 Actions 事件） | 状态变化统一由 issue/PR/评论事件驱动 |
| Free 计划 private 仓库不支持 rulesets / 环境 required reviewers | 沙箱用 public 仓库；客户 GHEC 可用 private |
| 环境 required reviewers 任意 1 人批准即可；最多 6 个用户/team | 发布审批由 `aidlc-release` 任一成员完成 |
| 限额：每个 Project 50 个字段（含内置）、单选 50 个选项、50,000 个 item（含归档）；org Issue Types 最多 25 个；每个父 issue 最多 100 个子 issue | `sync_config.py` 会校验字段/选项数量 |
| Copilot 指派 / agent tasks API、Issue forms 等仍为 public preview；Copilot 审批默认不计入必需批准 | 人工审批作为 Gate；客户演示时说明 |
| GitHub Models 已于 2026-07-30 退役 | 不使用 `models: read`；AI 由本地 Kiro CLI 或 Copilot 提供 |
| GHEC 为海外 SaaS（Copilot 沙箱、GitHub 托管 runner 均在海外） | 需部署到中国区 AWS 时评估网络与合规，可用自托管 runner |
