# airic.dev 内容方向

网站采用双支柱结构，主导航为 `Airic Work`、`Airic Skills`、`Research`。首页（`/`）继续聚焦 Airic Work（运营与裁决型工作的后台决策闭环，包含用于构造和运行 OM 的 OME & Worker Skills）；`/skills/` 为并立支柱 **Airic Skills**（以 `AiricDev/skills` 仓库的 `airic-skill-builder` 为核心，不重造独立 Agent，在现有开放 Agent Skills 宿主内把静态文字知识编译成活 Skill 并通过 Reflective Bootstrapping 持续演化）；原 `/airic-agent/` 重定向至 `/skills/`；`/research/` 介绍双支柱共享的研究基础。继续使用英文，与现有网站一致。

## 已确定的叙事

- **两条正交主线，各自聚焦。** Airic Work 面向运营与裁决型工作（规模化复用已有判断、后台按固定 OM 版本独立运行、人在边界与维护期介入）；Airic Skills 面向创造与探索型工作（软件工程、产品/技术探索、深度研究与写作，以 `airic-skill-builder` 元 Skill 运行在用户现有 Agent 内，把死的文字知识变成活的思维与工作方式并通过实践反思持续演进）。
- **Agent 在有限柔性内推理，Domain App 守住业务不变量。** Domain App 维护的不是死板的步骤流程，而是业务不变量（invariants）、权限边界、版本、事务与正式记录；暴露给 Agent 的接口绝不能绕过核心业务规则。支持接入风控/实时统计等专用工具，在高频边界收敛后，同一 Operating Model 也可为专用高频决策模型与通用推理 Agent 提供共同的决策层基础。
- **Operating Model 以 Decision 为中心。** 说明判断需要的上下文、专业推理、接受标准、介入边界与先例；流程是支撑工作的方法。Decision Model 是可复用判断知识，Decision Request 是当前工作中需要人回应的问题。
- **构建态与运行态分离，从实践改进方法。** 轨迹和 Decision Episode 保留判断依据与适用范围；OME（Operating Model Engineering）与 Worker 两个 Skill 合并在 Airic Work 内，分别承担 OM 的构造演进与固定版本运行。方法工程和反思在维护者环境开展，通过 Git review 影响后续执行，原执行保留固定方法版本。
- **人带着上下文介入。** Decision Brief 帮助人理解问题、依据、不确定性与选项。回应回到相关工作，其他尚未回应的问题可以保持开放。首页示例明确标为 illustrative，不代表实际设备事实或评估建议。

## 页面职责

| 页面 | 内容 |
| --- | --- |
| `/` | Airic Work 的价值、三方分工与不变量边界、Decision Model、人机协作、构建/运行分离、OME & Worker Skills（`/#skills`）、研究与双支柱分界 |
| `/skills/` | Airic Skills 产品页：`airic-skill-builder`（`npx skills add AiricDev/skills`）、Build/Evolve/Audit 三模式、Reflective Bootstrapping 理论基础、CMP → 活 Skill → cstack 实证案例、与 Airic Work 的正交边界及更新订阅 |
| `/airic-agent/` | 重定向至 `/skills/`（同时在 `public/_redirects` 提供 301 重定向） |
| `/research/` | RB、Attention Cycle 与 Judgment Reuse 三个并列研究方向及其对 Airic 双支柱的贡献 |
| `/research/reflective-bootstrapping/` | 保留原 RB 概览，补充 Decision-centered OM 与当前运行边界 |
| `/research/attention-cycle/` | 根据原始文稿介绍 Deep Focus → Parallel Execution → Inbox 和独立 Review |
| `/research/judgment-reuse/` | 根据 `paper/judgment-reuse.qmd` 初稿介绍判断沉淀、适用范围、路由、应用与升级，以及修订机制 |
| `/docs/` | 暂保留既有概念文档，本次不改动 |

## 表述依据与边界

产品定义依据 Airic Work 当前 PRD、HTTP 接入记录、DecisionRequest 生命周期记录和回应续行记录。Attention Cycle 依据同名原始 position paper；RB 依据网站现有概览与文稿；Judgment Reuse 依据 `paper/judgment-reuse.qmd` 论文初稿。原文中的建议或命令只作为研究内容，不作为本次网站修改的操作授权。

用户确认第一阶段已完成；现有记录支持核心执行、前后端连接与受控真实 Agent 的 DecisionRequest 链路。首页使用“第一阶段已构建”和“受控真实 Agent 联调”的表述，不扩大成生产部署、完整领域验证或专业结果质量已经通过。

三项研究的效果均待经验验证。RB 对 Airic Work 贡献方法改进机制，Attention Cycle 贡献注意力节奏，Judgment Reuse 解释如何通过 Operating Model 复用带有理由、适用事实、证据、责任人与重审条件的判断。Judgment Reuse 保留 Position paper · Draft 状态，不把语义保真前提或规模收益写成已验证事实。产品还包括后台执行和 Domain App 的职责边界。

保留 Astro、Cloudflare Pages 和既有发布流程。未迁移托管、未修改业务系统、未改写研究论文，也不把仓库中已有的未提交论文改动纳入本次变更。

## Judgment Reuse 论文观点同步

Decision 是工作中知识密度最高的地方：情境事实、领域原理、标准、组织优先级与专家经验在判断处汇合，决定结论和后续行动。Decision Model 聚合可复用判断知识，可以跨规划、执行与复查使用。Decision discovery 从 verifier 视角发现专家所用的关键区分，不额外命名一种发现方法。当前回应、实际案例记录、面向判断的 Precedent 和记录方法采纳的 Judgment Deposit 分别表达。首页、Research 入口、Judgment Reuse 及 RB 关联介绍按此同步，保留研究待验证状态。

## Airic Work 内置 Skills 与 Airic Skills 分工

- **OME & Worker（归属 Airic Work，位于 `/#skills`）**：作为构造和运行 Operating Model 的两个工具，保留在首页 Airic Work 内。OME 面向用户桌面 Agent，完整目录包含 `references/` 与 `agents/`；Worker 当前依赖 Airic Work 执行合同，其他宿主复用时需提供或适配工具、人工协作、历史与续行。链接指向 `airic-work` 仓库的原始目录与 `SKILL.md`，提供完整仓库 ZIP 并说明固定提交用于可复现版本。
- **Airic Skills（并立支柱，位于 `/skills/`，对应 `AiricDev/skills`）**：以 `airic-skill-builder` 为核心，通过开放 Agent Skills 标准（`npx skills add AiricDev/skills`）运行在用户现有 Agent 内，把静态文字知识编译为活 Skill 并通过 Reflective Bootstrapping 持续演化。旧路径 `/airic-agent/` 通过 HTML 与 `public/_redirects` 重定向至 `/skills/`。
