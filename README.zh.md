# 共享 Skill 库

[English](README.md) | 中文

面向 AI 编码助手的 Skill 包，覆盖从需求到计划、实现、审查、测试、诊断、发布的工程流程，
以及 Go、gRPC、HTTP、MySQL、Redis、Vue、Playwright、pytest、Docker、Jenkins、GitLab、LDAP、
云 API、容器镜像等专项方法。每个包是一份可发现、可执行、可验证的方法，而不是教程或命令清单。

适用于读取 `SKILL.md` frontmatter 的宿主，例如 Claude Code（项目 `.claude/skills/`）
与 Codex（项目 `.agents/skills/`）。两端使用同一份正本。

## 快速开始

```bash
git clone https://github.com/yuanJewel/skills.git
```

在消费项目里按需链接或复制单个包，不要链接仓库根：

```bash
ln -s /path/to/skills/plan-design  <project>/.claude/skills/plan-design
ln -s /path/to/skills/plan-design  <project>/.agents/skills/plan-design
```

复制单包到其他项目时，连同包根的 `LICENSE-*.txt` 与 `NOTICE.md`（如有）一起复制。
宿主是否真正发现与触发某个包，只能在宿主里实际观察，不能由格式检查代签。

## 包的结构

```text
<name>/
  SKILL.md              入口：触发与排除、输入、判断分支、步骤、失败恢复、输出、来源
  references/           条件复杂时才读的专题附页
  assets/               交付模板与合成示例
  scripts/              少数确定性只读辅助脚本
  LICENSE-<source>.txt  改编来源的许可全文，与上游固定版本逐字节一致
  NOTICE.md             Apache-2.0 来源的改编与修改记录（仅相关包）
```

`SKILL.md` 的 frontmatter 含 `name`（与目录同名）、`description`（做什么、何时用、相邻排除）
与 `metadata.version`。正文写方法与判断，附页按需读取，不要求一次把整包读进上下文。

## 设计原则

- **项目事实是输入，不是常量。** 包里不写项目路径、角色人数、模型 ID、配额数字、真实凭据；
  时区、权限模型、目录结构等由消费项目提供。
- **方法不增加权限。** 调用某个包不授予 Git、生产、外部服务或跨项目写入权限；
  来源文档里的命令不是执行授权。
- **结论绑定证据。** 输出区分事实、推断与未验证；退出码 0、格式通过、摘要“已完成”
  都不代替业务断言和实际结果。
- **只用合成数据。** 示例、夹具、目录、事件 payload 全为合成值，不包含任何真实账号或地址。
- **用完即收。** 开发、测试、诊断中产生的容器、镜像、进程、端口、临时文件和测试数据，
  收尾时回收，保持本机整洁；只回收本次登记的自有对象，不做全局清理。规则见 `task-implementation`。
- **单一正本。** 任务文档集、状态字段、保留方法、Skill 编写方法各只在一个包维护，其他包按名称引用。

## 包清单

### 角色与上下文

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [role-bootstrap](role-bootstrap/SKILL.md) | 0.1.1 | 在启用或切换职责时定位角色契约、任务范围和缺口；接替旧会话时只确定职责，实际接管交 context-handoff。普通问答、引用和网页角色描述不改变身份。 |
| [project-context](project-context/SKILL.md) | 0.1.1 | 进入项目、切换模块、恢复上下文或遇到资料缺失和规范冲突时，定位最小必要资料、核对来源与现行性，并给出可追溯的事实和缺口。普通概念问答不扫描项目；检查点持久化与交接由其他包负责。 |
| [context-handoff](context-handoff/SKILL.md) | 0.1.3 | 在阶段交付、上下文续接、接替或交接时，保存检查点并核实结果、执行终态与写权限，再续做批准工作；职责匹配交 role-bootstrap，历史保留交 archive-maintenance，普通问答不建状态文件。 |
| [context-budget](context-budget/SKILL.md) | 0.1.0 | 衡量会话上下文压力，按可配置比例提醒和触发交接，在阶段末主动收尾。检查点内容与恢复仍归 context-handoff；不装 hook、不改宿主配置。 |

### 计划、执行与资源

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [plan-outline](plan-outline/SKILL.md) | 0.1.0 | 写整体方案、大纲与边界设计，明确问题、范围、方向结构、对外约定、口径、验收与待定项；维护需求文档格式。详细设计交 plan-design，方案复核交 plan-review，普通问答不触发。 |
| [plan-design](plan-design/SKILL.md) | 0.1.1 | 将已批准的整体方案展开为可实施的详细设计，覆盖文件、接口、依赖、失败恢复、验证和估算；整体方案交 plan-outline，实施交 task-implementation，不替作者重定需求。 |
| [plan-review](plan-review/SKILL.md) | 0.1.2 | 独立复核整体方案、大纲或详细设计，核对需求、决定、接口、已有事实、安全与可实测验收；输出有证据的阻断项和未知项，不改被审对象。 |
| [subtask-dispatch](subtask-dispatch/SKILL.md) | 0.1.1 | 在宿主允许且任务可独立闭环时派发子任务，保留原话、理解和事实的 brief，预留资源、隔离写范围、核收证据与执行终态；brief 不替写者设计，不为并发而强行拆分。 |
| [task-implementation](task-implementation/SKILL.md) | 0.1.1 | 作为代码、Skill 或文档写者，在批准的唯一写范围实施并自测、记录偏差和续做未完项；整体方案归 plan-outline，详细设计归 plan-design，独立核验归 change-review。 |
| [branch-lifecycle](branch-lifecycle/SKILL.md) | 0.1.1 | 按项目生命周期合同建立、集成和关闭任务分支及 worktree，核对候选、写者和 Git 状态；材料保留交 archive-maintenance，执行交接交 context-handoff，不强制固定分支模型。 |
| [estimation](estimation/SKILL.md) | 0.1.0 | 为计划或版本阶段估算工作量、经过时间和资源消耗，按依赖与并行容量校准预期，并在交付或接管时核对实际耗用。一次简短问答不建预算表；估算不代替方案批准、派工或自动超时终止。 |

### 审查与质量

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [change-review](change-review/SKILL.md) | 0.1.3 | 独立核验代码或复核指定实现候选（含交付复审、验收代码部分），绑定新增、修改、删除及生成源的内容身份；安审交 code-security-review，证据判定交 verification-gate。 |
| [code-security-review](code-security-review/SKILL.md) | 0.1.3 | 对代码候选做安全审查或验收安全部分，追踪身份、权限、不可信输入、命令/文件操作、敏感出口与依赖；只报证据支持的风险和缺口，不探测生产、不自动修复。 |
| [ai-trace-audit](ai-trace-audit/SKILL.md) | 0.1.2 | 审查指定变更里只服务 AI 会话的协作痕迹、失实注释和无效模板内容，按项目内容边界给出证据与合理例外。不检测作者身份，不自动删除或重写代码。 |
| [coding-conventions](coding-conventions/SKILL.md) | 0.1.2 | 在已定实现、重构或审查范围内选择并应用项目代码规范，区分格式、惯例、语义缺陷和设计取舍。不自动更换格式器、技术栈，也不做全库重构。 |

### 诊断、验证与发布

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [systematic-diagnosis](systematic-diagnosis/SKILL.md) | 0.1.3 | 排查缺陷、构建失败、跨组件错误和性能回退，合并本地只读取证、时间对齐、假设与实验闭环；用户在不可达环境取证交 guided-evidence-collection，修复仍需授权。 |
| [guided-evidence-collection](guided-evidence-collection/SKILL.md) | 0.1.2 | 在 agent 无法进入的环境中设计用户可执行的有界只读取证步骤并解读回贴；本地 agent 取证与诊断循环归 systematic-diagnosis，不连接生产、不索取凭据。 |
| [test-strategy](test-strategy/SKILL.md) | 0.1.2 | 作为测试者或验证策略作者，按变更行为和风险选择范围、断言、夹具与隔离，执行并说明未测项；专项用例用语言包，证据判定归 verification-gate，发布前验收排序归 release-readiness。 |
| [verification-gate](verification-gate/SKILL.md) | 0.1.2 | 独立核对完成证据、检查验收声明或声称完成前，将候选、标准、执行终态和证据范围绑定；复用有效证据并补相关缺口，不代签审批、不自动全量重跑。 |
| [release-readiness](release-readiness/SKILL.md) | 0.1.2 | 评估候选的发布前验收就绪程度，关联复核、测试、人工验收和遗留风险；明确准备上线时按约定排全量，普通阶段只核相关证据，不发布、不切流量、不替人决定。 |

### 资料与维护

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [archive-maintenance](archive-maintenance/SKILL.md) | 0.1.2 | 归档文档、任务材料、规则、决定或证据，缩短当前入口或恢复历史；按保留合同验证引用和可恢复性。分支/worktree 处置交 branch-lifecycle，活动执行接管交 context-handoff，不自动清理旧文件。 |
| [skill-maintenance](skill-maintenance/SKILL.md) | 0.1.2 | 设计可复用 Skill、编写或升级获批包、复核与验收指定候选，维护能力边界、触发和行为评估、许可及跨项目兼容；设计、开发、独立复核分开，使用 Skill 做业务不触发维护。 |
| [ai-workspace-governance](ai-workspace-governance/SKILL.md) | 0.1.2 | 在项目选定的资料根下建立、维护或复核 AI 工作资料。固定治理、选择性政策调整记忆、知识、活动计划、用户工作台与保留配置的共同核心；允许项目扩展，已验收计划统一归入同一归档根。普通取材、实施和单批归档沿用各自既有方法。 |
| [documentation-authoring](documentation-authoring/SKILL.md) | 0.1.3 | 编写任务执行文档与常驻说明，按读者组织结构、验证事实和示例；需求格式与整体方案归 plan-outline，详细设计归 plan-design，状态归 context-handoff，Skill 维护归 skill-maintenance。 |

### 服务端

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [go-patterns](go-patterns/SKILL.md) | 0.1.1 | 处理 Go 实现或审查中的接口、错误、包边界、并发与资源生命周期，依据实际工具链和现有模式作取舍。纯文档或机械格式修改无需展开。 |
| [go-testing](go-testing/SKILL.md) | 0.1.1 | 编写、审查或诊断 Go 测试，依据公开行为选择表驱动、替身、httptest、并发、fuzz 与隔离集成验证。已有健康测试不因使用本技能而重写，覆盖率不代替检出力。 |
| [grpc-proto-contract](grpc-proto-contract/SKILL.md) | 0.1.1 | 设计、修改或审查 Protocol Buffers 与 gRPC 契约，评估 schema 演进、生成代码和混合版本运行行为。用于 proto 变更、客户端升级与兼容故障；不因普通业务代码调用 gRPC 就扩大为全协议改造。 |
| [http-api-design](http-api-design/SKILL.md) | 0.1.1 | 设计或审查 HTTP 端点的新增与演进，明确输入输出、权限、错误、幂等、分页和兼容窗口。已有确定合同的内部修复仅核受影响边界；不因 REST 偏好重建产品要求。 |
| [mysql-migration-safety](mysql-migration-safety/SKILL.md) | 0.1.1 | 设计或审查 MySQL 表、索引、约束、回填与启动迁移，核对实际版本、应用兼容、锁、可重入与失败恢复。普通只读查询不启动迁移流程，生产 SQL 绝不自动执行。 |
| [redis-patterns](redis-patterns/SKILL.md) | 0.1.1 | 设计、实现或审查 Redis 数据模型、TTL、缓存一致性、锁、幂等及客户端故障处理。用于缓存、会话、计数、限流和连接问题；纯 SQL 优化或无行为变化的配置格式修改不自动触发。 |

### 前端与测试

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [vue3-development](vue3-development/SKILL.md) | 0.1.1 | 实现或审查 Vue 3 组件、store、composable 的状态流、异步副作用和交互状态。用于明确的前端行为变更；不因出现 Vue 关键词重构整个前端，也不强制迁移既有 Options API 代码。 |
| [vue-testing](vue-testing/SKILL.md) | 0.1.1 | 为 Vue 组件、Pinia store 和 composable 编写、审查或诊断行为测试，选择真实或替身边界并控制异步。用于具体测试需求；真实布局、原生浏览器事件与端到端链路需要浏览器层证据。 |
| [playwright-e2e](playwright-e2e/SKILL.md) | 0.1.1 | 用 Playwright 验证关键用户旅程、浏览器专有行为或本地前后端链路，处理可靠等待、替身边界、并行隔离与失败证据。不把单函数测试扩成 E2E，也不把模拟接口视为真实后端验证。 |
| [pytest-patterns](pytest-patterns/SKILL.md) | 0.1.1 | 编写、审查和诊断 Python pytest 用例，处理 fixture 生命周期、参数化、mock、异步及并行隔离。用于明确的测试任务；不把所有 Python 脚本改为 pytest，也不自动安装插件。 |

### 环境、集成与交付

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [docker-local-environment](docker-local-environment/SKILL.md) | 0.1.1 | 搭建、诊断或清理用于开发和测试的本机 Docker/Compose 环境，管理依赖就绪、资源与并行隔离。生产运维、远端 Docker endpoint 和发布决策不在本包范围内。 |
| [external-dependency-simulation](external-dependency-simulation/SKILL.md) | 0.1.1 | 为外部 HTTP、SDK 或消息调用设计和验证本地合成替身，覆盖契约、状态、失败与恢复。用于隔离的开发测试；不证明与真实云或外部服务的端到端兼容。 |
| [jenkins-pipeline-jjb](jenkins-pipeline-jjb/SKILL.md) | 0.1.1 | 编写或审查 JJB YAML、Pipeline、插件兼容与 Jenkins 作业状态闭环，分层验证渲染、CPS、队列、取消和回调；仅在获准的隔离本地环境执行测试作业，绝不自动发布到或修改真实 Jenkins。部署策略与切流见 deployment-patterns，GitLab webhook 接收见 gitlab-webhook-local-git，镜像构建与推送见 container-image-management，本机 Compose 环境见 docker-local-environment。 |
| [deployment-patterns](deployment-patterns/SKILL.md) | 0.1.1 | 设计或审查制品部署、蓝绿/滚动/金丝雀切换、健康门和回退状态，并在授权的本地合成环境中演练。用于明确的部署策略或脚本变更；不取得生产执行权，也不扩为无关集群建设。 |
| [gitlab-webhook-local-git](gitlab-webhook-local-git/SKILL.md) | 0.1.1 | 设计、审查和合成验证 GitLab webhook 的认证、事件选择、重试与乱序投递，以及获准的隔离本地 Git 协议测试。不注册真实 hook、不建外网隧道、不操作真实域名下的仓库，也不写业务仓库。 |
| [ldap-rbac](ldap-rbac/SKILL.md) | 0.1.1 | 设计、审查与合成验证 LDAP 登录、目录同步、组到角色映射、API 鉴权和撤权。用于 bind/search、身份唯一性与旧会话失效问题。不获取凭据、不查询真实目录，也不擅自更改既有权限类别。 |
| [cloud-api-integration](cloud-api-integration/SKILL.md) | 0.1.1 | 设计或测试云 provider 的 HTTP/SDK 客户端边界、分页、限流重试、异步操作状态和资源归一化。用于既定接口集的封装与本地合成验证；不执行真实云发现、测试或操作，也不自动把既有直调替换为 SDK。 |
| [container-image-management](container-image-management/SKILL.md) | 0.1.2 | 规划、执行或复核容器镜像构建、跨仓同步、Harbor 上传、多架构清单验证及镜像保留清理。用于制品身份与分发任务；不负责业务部署切流、本机 Compose 故障或同名 Harbor 基准评测工具。 |

## 随包脚本

三个只读脚本随对应包交付，不是独立 Skill，输入输出合同见各包附页。
退出码统一为 `0` 通过、`1` 发现不符合、`2` 输入或运行条件错误，细分状态写在 JSON 的 `status` 字段：

| 脚本 | 用途 |
| --- | --- |
| [change-review/scripts/candidate-manifest.py](change-review/scripts/candidate-manifest.py) | 固定审查候选：路径、类型、内容哈希、删除态；拒绝越根、软链与路径穿越，读取中内容变动时不给稳定结论，失败时给出具体原因 |
| [skill-maintenance/scripts/skill-lint.py](skill-maintenance/scripts/skill-lint.py) | Skill 包静态检查：frontmatter、目录名、编码、引用可达、占位符；需显式指定可信 Node 与 marked 解析器，没有解析器时退出 2 |
| [archive-maintenance/scripts/archive-verify.py](archive-maintenance/scripts/archive-verify.py) | 归档前后校验：缺件、大小/哈希、符号链接边界、目标冲突、文本引用、恢复抽检；只读，不复制不删除 |

检查本库任一包时，因为包内链接到库根文件，需要加 `--allow-reference-root <库根>`：

```bash
python3 skill-maintenance/scripts/skill-lint.py plan-design --allow-reference-root . --node "$(command -v node)" --marked-module /path/to/node_modules/marked/lib/marked.esm.js
```

## 维护

设计、复核、落地三种维护模式及作者方法见 [skill-maintenance](skill-maintenance/SKILL.md)。
共享正本升级会影响所有引用项目，已加载的会话不会自动刷新；升级前固定受影响消费者、恢复点和验证范围。
版本历史记录在 [CHANGELOG.md](CHANGELOG.md)。

## 许可

本库原创内容按 [MIT](LICENSE) 发布。改编自第三方 Skill 的包各自保留上游许可全文与修改记录；
来源、固定版本、许可和使用包的汇总见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
官方技术文档仅用于事实核对，未分发其正文。本库不代表任何上游项目或厂商的背书。
