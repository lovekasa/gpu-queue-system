# 组内 GPU 使用名额排队与分配系统 — 项目说明文档（README）

> **BMAD 智能体协同交互全过程说明 ＆ 最终工程文件结构全景**
>
> **小组成员**：
> - `2601027159` 陈立鑫
> - `2601027157` 吴源桓
> - `2601027176` 邱哲晗

## 项目总览

本项目面向实验室约 30 名成员与算力管理员，围绕固定 10 张 RTX 4090 显卡解决传统纸质/口头登记不透明、高年级优先挤压低年级机会、到期与异常处理缺乏可追溯记录等痛点。系统严格聚焦于“GPU 使用权名额”的排队、分配、确认开始、归还、自动到期/异常/逾期识别、管理员受控干预及站内通知与审计，不接管 SSH、不自动启停训练进程，明确区分数据库名额记录与物理硬件实际运行状态。

| 维度 | 交付指标与技术选型 |
| --- | --- |
| **技术栈** | 后端：Java 21 + Spring Boot 3.3.13 + Spring Security + JDBC Client + Flyway 10.10.0 + H2 2.2.224 文件库；前端：Vue 3.5 + Vite + TypeScript |
| **方法论与智能体** | BMAD（Breakthrough Method for Agile AI-Driven Development）全生命周期规范驱动开发 + 多角色智能体接力与三层独立代码审查 |
| **需求与故事规模** | 18 项功能需求（FR-001–018）、46 条验收条款、3 项非功能需求（NFR-001–003）、8 项架构决策（AD-1–8）、3 个史诗（Epic 1–3）、20 个用户故事（Story 1.1–3.9，共 143 组 Given/When/Then） |
| **数据库演进** | Flyway 增量版本化迁移 V1 ～ V15（共 15 个不可回改 SQL 脚本，覆盖账号、显卡目录、申请、名额、生命周期、站内已读、紧急审核、AD-7 调序重放、续期与管理员干预） |
| **验证与完成状态** | 全部 20 个故事已合入 GitHub `main` 分支（PR #2、#5、#6、#7、#8、#9）；前端构建 0 错误，后端 15 个集成测试类共 51 项独立 H2 测试 100% 通过 |

---

## 一、与 BMAD 智能体交互的全过程

本项目并非采用“一句话让 AI 直接堆砌代码”的黑盒模式，而是严格遵循 BMAD 规范驱动（Spec-Driven）的人机协同范式。在整个生命周期中，人类团队掌握需求定义权、方案裁决权与验收把关权；BMAD 各角色智能体（Analyst、PM、Architect、Dev 及三层独立 Code Reviewer）通过受控技能工作流分阶段开展结构化提问、冲突对账、架构推演、事务编码与对抗审查。全过程产生的 48 项关键人机决策（`D001`–`D048`）均真实记录在根目录 [decision-log.md](decision-log.md) 中。

### 1.1 各阶段 BMAD 智能体协同脉络总表

| 阶段 | 调用的 BMAD 智能体 / 技能 | 核心人机交互动作 | 关键决策编号与落盘产物 |
| --- | --- | --- | --- |
| **阶段一：需求探索与产品简报** | `bmad-help` / `bmad-agent-analyst` / `bmad-product-brief` | 智能体先提问澄清边界而不直接编码；人机多轮确认“只管使用权不管物理进程”、取消年级优先、`>72h` 等待提升、多卡部分分配及 24h 未开始/逾期保留规则。 | `D001`–`D009`；产出 `brief.md`、`addendum.md`、`closeout.md` |
| **阶段二：PRD 精化与一致性对账** | `bmad-agent-pm` / `bmad-prd` | 针对同毫秒接收序号、重复同卡申请、公开队列字段最小化、调序单次有效性等边缘问题逐轮问答，并执行简报/决策日志双向对账与编辑/量表审阅。 | `D010`–`D016`；产出 `prd.md`（18 FR / 46 AC / 3 NFR）及 `reconcile-*`、`review-*` 记录 |
| **阶段三：架构设计、ADR 与路线纠偏** | `bmad-agent-architect` / `bmad-architecture` / `bmad-correct-course` | 确立模块化单体、`AllocationService` 唯一事务入口、同卡行锁与 `current_allocations` 唯一映射、独立 `allocation_id` 及 AD-7 移动重放算法；经用户发起轻量化纠偏，由外置 MySQL 切换为内嵌 H2 文件库。 | `D017`–`D024`、`D047`–`D048`；产出 `ARCHITECTURE-SPINE.md`、`ADR.md`、`SPEC.md` 及轻量演示变更提案 |
| **阶段四：史诗故事拆解与就绪门禁** | `bmad-create-epics-and-stories` / `bmad-check-implementation-readiness` / `bmad-sprint-planning` | 将需求拆解为 3 个史诗、20 个故事，用户逐条审阅故事卡并拍板 `D039`（续期后 24h 短时跨度计算边界）等细则；生成冲刺状态文件并通过脚本校验。 | `D025`–`D046`；产出 `epics.md`、`story-proposals/*`、`implementation-readiness.md`、`sprint-status.yaml` |
| **阶段五：逐故事构建、三层审查与 PR 接力** | `bmad-agent-dev` / `bmad-build` / `bmad-code-review` | 按故事编译上下文与微规格 `spec-*.md` → 增量编写 `V1`–`V15` 迁移与前后端代码 → 跑通构建与独立 H2 测试 → 启动盲审/边界/验证缺口三层子智能体审查收敛 → 留存证据并合入 GitHub PR。 | 产出 `AGENTS.md`、`HANDOFF.md`、`spec-*.md`、`evidence/story-1.1～3.9.md`、`experiment-a-and-trial-plan.md` |

### 1.2 关键人机交互细节与典型协同案例

- **先澄清后动手的受控门禁（`D001`–`D009`）**：项目启动时通过 `bmad-help` 路由至产品简报工作流。Analyst 智能体严格遵循“不虚构访谈、不预设未确认规则”的约束（`D003`），围绕资源规模（30 人 / 10 张 4090）、多卡申请是否阻塞后续单卡、未点击“开始使用”是否等于物理空闲等核心矛盾向用户发问。例如在 `D006` 中，智能体指出“成员忘记点击开始不代表显卡上没有正在跑的训练任务”，协助用户确立了“`<24h` 短时未开始到期自动释放、`>=24h` 满 24h 未开始标异常保留、已开始到期标逾期保留并由管理员线下核实后释放”的安全边界。
- **架构推演与四维对抗审查（`D017`–`D024`）**：Architect 智能体在生成 `ARCHITECTURE-SPINE.md` 与 `ADR.md` 时，不仅给出选定方案，还完整记录被否决方案（如引入 Redis 分布式锁、微服务拆分、物理双锚点链表调序等）。随后通过 `review-adversary`（对抗性并发与崩溃挑刺）、`review-technology`、`review-rubric` 与 `review-editorial` 四轮审查，落地了 `current_allocations(gpu_id)` 主键硬约束、复合同卡外键、独立 `allocation_id` 隔离迟到请求，以及无环可重放的 AD-7 人工调序移动重放算法。
- **使用 `bmad-correct-course` 完成技术栈轻量化纠偏（`D047`–`D048`）**：初版架构曾选用本地 MySQL 8.4（`D018`）。在进入 Story 1.1 实施前，用户考虑到课程演示与跨机器（Windows / macOS）三人接力的复现成本，主动触发课程纠偏技能。智能体评估影响范围后生成 `sprint-change-proposal-2026-11-18-lightweight-demo.md`，经用户确认改用内嵌 H2 2.2.224 文件数据库（开启 PostgreSQL 模式）配合 Flyway 迁移，在不牺牲任何事务锁、外键唯一约束与离线备份恢复能力的前提下，实现了零外部依赖一键启动。
- **逐故事审阅确认精细业务边界（`D025`–`D046`）**：在 `bmad-create-epics-and-stories` 阶段，20 个故事并非一次性批量放行，而是由用户逐卡审阅确认。典型如 Story 3.3 续期审核中（`D039`），人机共同明确了“未开始名额续期后的短时判断按‘当前批准到期时间 − 原分配时间’总跨度是否不足 24 小时计算（6h→12h 到期释放，6h→24h/30h 满 24h 标异常保留）”，并反向同步至上游 PRD 与架构契约，消除了实现阶段的歧义。
- **开发期的三层独立审查与多人无状态接力**：进入 Epic 1～Epic 3 编码实现后，每次接手均以 [AGENTS.md](AGENTS.md)（沉淀了 13 条可执行实现硬规则）和 [HANDOFF.md](HANDOFF.md) 为上下文锚点。在关键故事（如 Story 2.1、2.2）实现后，主智能体并发拉起 Blind Hunter（不看规格纯挑代码漏洞）、Edge Case Hunter（专挑并发/时区/边界条件）与 Verification Gap（专查测试覆盖缺口）三个独立审查子智能体，完成列表加载竞态、503 数据库异常映射、未读站内消息 JSON 兼容性等数十项细节加固。每次里程碑均通过内置浏览器自动化创建并合入 GitHub PR，实时更新 `sprint-status.yaml` 与 `HANDOFF.md`。

---

## 二、最终完成的项目文件结构

项目采用前后端分离源码组织、Maven 构建期自动归集静态资源打包为单一可执行 JAR（`backend/target/gpu-queue.jar`）的工程结构。以下展示当前 GitHub 主线（`main` 分支）完整、真实的文件结构与各模块职责。

### 2.1 顶层目录职责一览

| 顶层路径 | 目录/文件性质 | 核心职责说明 |
| --- | --- | --- |
| `AGENTS.md` | AI 上下文契约 | 沉淀 13 条强制实现规则（唯一写入口、同卡唯一、旧事件隔离、原子交接、D039 边界、AD-7 重放等），供智能体每次会话必读 |
| `HANDOFF.md` | 团队接力入口 | 记录最新完成状态（Epic 1–3 共 20 个故事全部 `done`）、构建演示指令与完整按日交接历史 |
| `decision-log.md` | 人机决策账本 | 按时间顺序完整记录 `D001`–`D048` 的触发背景、AI 提问/建议、用户最终裁决及事后核验状态 |
| `README.md` / `README.docx` | 项目说明文档 | Markdown 与 Word 版完整说明文档（小组成员、BMAD 交互全过程与项目文件结构） |
| `.agents/skills/` | BMAD 技能定义 | 包含 Analyst、PM、UX、Architect、Dev 角色技能及 `build`、`code-review`、`sprint-planning` 等自动化工作流脚本 |
| `_bmad/` | BMAD 框架核心 | BMAD 核心配置（`config.toml`）、模块帮助索引与技能模板渲染工具脚本 |
| `_bmad-output/` | 全套工程产物 | 版本化保存产品简报、PRD、架构与 ADR、专题规格契约、史诗故事、实现微规格、冲刺状态、实验 A 方案及 20 份验收证据 |
| `backend/` | Spring Boot 后端 | Java 21 模块化单体源码（21 个主类）、Flyway 迁移脚本（`V1`–`V15`）与 15 个独立 H2 集成测试类（51 项测试） |
| `frontend/` | Vue 3 前端 | 基于 Vite + TypeScript 的单页应用源码，包含成员端申请/名额/消息面板、公开队列及管理员端 6 大管控追溯面板 |
| `docs/` & `scripts/` | 运维手册与脚本 | 跨平台构建运行与验收手册（`docs/development/runbook.md`）及一键迁移与启动脚本（`scripts/start.ps1`） |
| `.local-data/` | 本地运行隔离区 | 已配置 `.gitignore` 严禁入库；存放开发库（`dev/`）、演示库（`demo/`）及离线验证配置，确保仓库零脏数据与凭据泄露 |

### 2.2 项目完整目录树结构

```text
gpu-queue-system/
├── AGENTS.md                                      # 智能体必读上下文与 13 条核心实现规则
├── HANDOFF.md                                     # 多人顺序接力总览与交接历史（20/20 故事已完成）
├── decision-log.md                                # D001～D048 真实人机交互与决策日志
├── README.md / README.docx                        # Markdown 与 Word 版项目说明文档
├── docs/
│   └── development/runbook.md                     # 本地构建、迁移、初始化管理员、启动与备份恢复运行手册
├── scripts/
│   └── start.ps1                                  # PowerShell 受控迁移与单实例启动脚本
├── .agents/skills/                                # BMAD 角色与工作流技能集（26 个技能包）
│   ├── bmad-agent-{analyst,pm,architect,dev,ux-designer}/
│   ├── bmad-{product-brief,prd,architecture,create-epics-and-stories}/
│   └── bmad-{sprint-planning,build,build-auto,code-review,correct-course}/
├── _bmad/                                         # BMAD 框架配置与脚本（config.toml, bmm/, core/, scripts/）
├── _bmad-output/                                  # 全生命周期规划与实施受控产物
│   ├── planning-artifacts/                        # 规划期产物
│   │   ├── briefs/brief-gpu-queue-system-2026-11-11/      # 产品简报（brief.md, addendum.md, closeout.md）
│   │   ├── prds/prd-gpu-queue-system-2026-11-18/          # 正式 PRD 与对账审阅报告（prd.md 等 9 份文件）
│   │   ├── architecture/architecture-gpu-queue-system-2026-11-18/ # 架构主干、ADR 与四维评审（8 份文件）
│   │   ├── story-proposals/story-1.1.md ～ story-3.9.md   # 20 份故事审阅提案卡
│   │   ├── sprint-change-proposal-2026-11-18-lightweight-demo.md # MySQL 转 H2 轻量化变更提案
│   │   ├── implementation-readiness.md            # 实施就绪检查报告
│   │   └── epics.md                               # 正式 3 大史诗与 20 个用户故事验收标准清单
│   ├── specs/spec-gpu-queue-system/               # 开发直接遵循的系统规格契约
│   │   ├── SPEC.md                                # 总规格入口（8 项核心能力映射）
│   │   ├── account-provisioning.md                # 受控管理员初始化与成员建号契约
│   │   ├── lifecycle-commands.md                  # 申请、分配、开始、归还、到期与续期命令契约
│   │   ├── priority-commands.md                   # >72h 提升、紧急审批与 AD-7 调序重放契约
│   │   └── inbox-behavior.md                      # 站内消息与单条显式已读契约
│   └── implementation-artifacts/                  # 实施期产物与验证证据
│       ├── sprint-status.yaml                     # 冲刺状态跟踪表（Epic 1～3 全部 done，通过脚本校验）
│       ├── epic-1-context.md, epic-2-context.md   # 史诗级编译上下文
│       ├── spec-1-1-*.md ～ spec-2-8-*.md         # 单故事级技术实现规格
│       ├── experiment-a-and-trial-plan.md         # Story 3.9 实验 A 对照方案与 Q09 试用评价口径
│       └── evidence/story-1.1.md ～ story-3.9.md  # 全部 20 个故事的构建与运行验收证据
├── backend/                                       # Spring Boot 3.3.13 + Java 21 后端工程
│   ├── pom.xml                                    # Maven 构建配置（含前端静态资源拷贝与可执行 JAR 打包）
│   └── src/
│       ├── main/java/org/lab/gpuqueue/
│       │   ├── GpuQueueApplication.java           # 应用主入口（支持 migrate / init-admin / serve 受控模式）
│       │   ├── DatabaseConfiguration.java         # H2 文件库数据源与 Flyway 受控迁移配置
│       │   ├── TimeConfiguration.java             # 全局可注入 UTC Clock 配置
│       │   ├── account/                           # 账号领域（Account, AccountRepository, InitialAdministrator, MemberAccountController）
│       │   ├── gpu/                               # 显卡目录（GpuCatalogController：固定 10 张 RTX 4090 与使用约定）
│       │   ├── security/                          # 安全与会话（SecurityConfiguration, SessionController, AccountPrincipal, PasswordConfiguration）
│       │   └── allocation/                        # 核心排队与名额分配领域
│       │       ├── AllocationService.java         # 唯一名额与队列事务写入口（普通/紧急/开始/归还/到期/续期/干预）
│       │       ├── QueueOrderingPolicy.java       # 三层优先级排序（>72h > 已批准紧急 > 普通）与 AD-7 移动重放算法
│       │       ├── AllocationScanner.java         # 60 秒后台定时扫描与 ApplicationReady 启动补查
│       │       ├── SchedulingConfiguration.java   # 扫描调度器受控开关配置
│       │       ├── RequestController.java         # 成员提交普通/紧急申请与本人申请查询 API
│       │       ├── AllocationController.java      # 本人名额、开始/归还、续期申请、站内消息已读与公开队列 API
│       │       ├── AdminAllocationController.java # 管理员紧急审批、队列调序、续期审批、直接延期、代归还、撤销、核实释放与审计追溯 API
│       │       ├── RequestRepository.java         # 申请表与紧急状态 JDBC 仓储
│       │       └── AllocationRepository.java      # 名额、当前映射、调序规则、续期、审计日志与站内消息 JDBC 仓储
│       ├── main/resources/
│       │   ├── application.properties             # 服务端口、H2 参数、Session 与扫描周期配置
│       │   └── db/migration/V1__*.sql ～ V15__*.sql # 15 个 Flyway 版本化数据库迁移脚本
│       └── test/java/org/lab/gpuqueue/allocation/ # 15 个集成测试类（共 51 项独立 H2 文件库集成测试）
└── frontend/                                      # Vue 3.5 + Vite + TypeScript 前端工程
    ├── package.json, vite.config.ts, tsconfig*.json, index.html
    └── src/
        ├── main.ts, assets/main.css               # 前端入口与全局样式
        ├── api.ts                                 # 统一同源 Fetch + CSRF 自动注入与全量强类型 API 客户端
        ├── App.vue                                # 登录态管理、角色导航与成员/管理员工作台组装根组件
        ├── GpuCatalog.vue                         # 10 张指定 RTX 4090 目录与实验室使用约定组件
        ├── PublicQueues.vue                       # 各 GPU 公开等待队列视图（严格仅展示位置与成员姓名）
        ├── OrdinaryRequests.vue                   # 成员工作台（普通/紧急申请、我的名额开始/归还、我的申请、站内消息显式已读）
        ├── MemberAccountForm.vue                  # 管理员创建成员账号面板
        ├── AdminEmergencyReview.vue               # 管理员紧急申请审核面板（Story 3.1）
        ├── AdminQueueReorder.vue                  # 管理员等待队列人工调序面板（Story 3.2）
        ├── AdminRenewalReview.vue                 # 管理员续期申请审核面板（Story 3.3）
        ├── AdminDirectExtend.vue                  # 管理员有效名额直接延期 / 核实代归还 / 主动撤销面板（Story 3.4～3.6）
        ├── AdminVerifiedRelease.vue               # 管理员未开始异常与已开始逾期核实释放面板（Story 2.6）
        └── AdminAuditHistory.vue                  # 管理员按申请/名额追溯历次干预审计历史面板（Story 3.7）
```

### 2.3 数据库迁移脚本（V1～V15）演进对照表

| 迁移脚本文件名 | 引入故事 | 主要结构与约束演进内容 |
| --- | --- | --- |
| `V1__accounts.sql` | Story 1.1 / 1.2 | 建立 `accounts` 账号表（UUID 主键、登录名唯一、BCrypt 哈希、`ADMIN`/`MEMBER` 角色约束） |
| `V2__gpu_catalog.sql` | Story 1.3 | 建立 `gpus` 表并预置编号 1～10 的 10 张固定 NVIDIA GeForce RTX 4090 记录 |
| `V3__requests.sql` | Story 2.1 | 建立 `requests` 申请表（`receive_seq` 自增接收序号、1–72h 约束）与 `queue_items` 按卡等待项表 |
| `V4__allocations.sql` | Story 2.2 | 建立 `allocations` 名额表、`current_allocations` 同卡唯一有效映射表、`audit_logs` 审计表与 `inbox_messages` 站内消息表及同卡复合外键 |
| `V5__allocation_start.sql` | Story 2.3 | 为 `allocations` 增加 `started_at` 时间戳，扩展 `STARTED` 审计动作 |
| `V6__allocation_return.sql` | Story 2.4 | 为 `allocations` 增加 `ended_at` 与 `end_reason`（`RETURNED` / `REVOKED` / `UNSTARTED_EXPIRED` / `VERIFIED_RELEASED`） |
| `V7__allocation_expiry.sql` | Story 2.5 | 增加 `not_started_anomaly_at` 与 `overdue_notified_expires_at`，支持三分支自动到期/异常/逾期扫描 |
| `V8__admin_verified_release.sql` | Story 2.6 | 扩展 `VERIFIED_RELEASED` 管理员核实释放审计与站内通知类型 |
| `V9__inbox_read_at.sql` | Story 2.8 | 为 `inbox_messages` 增加可空 `read_at` 字段，支撑单条显式幂等已读 |
| `V10__emergency_requests.sql` | Story 3.1 | 为 `requests` 增加紧急类型与审批字段，支持申请级 `EMERGENCY_APPROVED` / `EMERGENCY_REJECTED` 审计与消息 |
| `V11__queue_reorders.sql` | Story 3.2 | 建立 `queue_reorders` 移动重放规则表（防自锚定、同卡复合外键），支持同次调序多收件人通知 |
| `V12__renewal_requests.sql` | Story 3.3 | 建立 `renewal_requests` 按名额续期申请表，支持突破 72h 上限与续期后新一轮逾期通知 |
| `V13__admin_direct_extend.sql` | Story 3.4 | 扩展 `ADMIN_EXTENDED` 管理员直接延长名额期限审计与通知类型 |
| `V14__admin_proxy_return.sql` | Story 3.5 | 扩展 `ADMIN_PROXY_RETURNED` 管理员线下核实代归还审计与通知类型 |
| `V15__admin_revoke.sql` | Story 3.6 | 扩展 `ADMIN_REVOKED` 管理员主动撤销名额审计与线下交接通知类型 |

### 2.4 后端集成测试覆盖矩阵（15 个测试类 / 51 项测试）

| 测试类名 | 对应故事 | 核心验证重点 |
| --- | --- | --- |
| `RequestIntegrationTest` | Story 1.1–2.1 | 登录会话、CSRF、成员建号回归、10 张 4090 目录、单卡/多卡申请、1–72h 边界、重复入队与事务回滚 |
| `AllocationIntegrationTest` | Story 2.2 | 按卡自动分配、`>72h` 严格等待提升边界、同卡复合外键与唯一映射硬约束、启动补查 |
| `AllocationStartIntegrationTest` | Story 2.3 | 逐卡确认开始、幂等保留首次 `started_at`、不重置 `expires_at`、旧名额隔离与 V4 升级兼容 |
| `AllocationReturnIntegrationTest` | Story 2.4 | 逐卡确认归还、同事务按序交接给合法队首、多卡互不干扰与重复归还幂等 |
| `AllocationExpiryIntegrationTest` | Story 2.5 | `<24h` 未开始到期自动释放、`>=24h` 满 24h 标异常保留、已开始到期标逾期保留 |
| `AdminVerifiedReleaseIntegrationTest` | Story 2.6 | 管理员核实释放异常/逾期名额、非空理由、`seenStatus` `409` 冲突保护与同事务后继交接 |
| `PublicQueueAndInboxReadIntegrationTest` | Story 2.7–2.8 | 公开队列严格仅含 `position` 与 `memberName` 两字段；站内消息读取不自动已读、显式已读保留首次时间 |
| `EmergencyRequestIntegrationTest` | Story 3.1 | 紧急待审按普通排队、批准/拒绝、72h 严格边界、部分获配不回退、同结论幂等与反向 `409`、防自批伪造 |
| `QueueReorderIntegrationTest` | Story 3.2 | 跨组调序、AD-7 移动重放、原位置无操作、过期快照 `409`、受影响成员通知与离队后新申请不继承 |
| `RenewalIntegrationTest` | Story 3.3 | 突破 72h 续期、逾期恢复 `IN_USE` 与二次逾期通知、D039（6→12h 释放 / 6→24h 异常）及释放竞态 |
| `AdminDirectExtendIntegrationTest` | Story 3.4 | 无需成员申请直接跨 72h 延期、幂等、`seenExpiresAt` `409` 冲突、禁止缩短期限与角色隔离 |
| `AdminProxyReturnIntegrationTest` | Story 3.5 | 强制线下核实勾选与理由、正常 `IN_USE` 代归还、同人再次获配新 ID 隔离与重放幂等 |
| `AdminRevokeIntegrationTest` | Story 3.6 | 运行中名额主动即时撤销、`REVOKED` 审计与交接通知、合法队首立即接续与重复撤销幂等 |
| `AdminAuditHistoryIntegrationTest` | Story 3.7 | 按申请/名额严格按序追溯历次干预、同人后继名额隔离、查询严格只读与管理员权限控制 |
| `BackupAndRestoreIntegrationTest` | Story 3.8 | 独立目录 `V1`–`V15` 迁移启动、重启扫描补查零重复、停服离线复制 `gpu-queue.mv.db` 至独立目录完整恢复 |
