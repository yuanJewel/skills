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
| [role-bootstrap](role-bootstrap/SKILL.md) | 0.1.2 | 启用或切换职责时定位授权与产物，旧执行与写权移交由 session-takeover 处理。 |
| [project-context](project-context/SKILL.md) | 0.1.2 | 按任务定位少量项目事实，核版本、冲突与未知。概念问答无需扫描项目。 |
| [context-handoff](context-handoff/SKILL.md) | 0.1.4 | 暂停前保存并读回自己的检查点。接手续做交 session-takeover，用户看板交 user-workbench。 |
| [session-takeover](session-takeover/SKILL.md) | 0.1.0 | 恢复中断任务或接手旧会话，核实执行终态、写权和资源。仅保存进度交 context-handoff。 |
| [user-workbench](user-workbench/SKILL.md) | 0.1.0 | 更新用户看板或待决清单，呈现进度和交接定位。恢复执行交 session-takeover。 |
| [context-budget](context-budget/SKILL.md) | 0.1.1 | 上下文紧张时按宿主的实际窗口和占用选择续做方式，累计成本交 estimation。 |

### 计划、执行与资源

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [plan-outline](plan-outline/SKILL.md) | 0.1.1 | 编写整体方案或大纲时明确方向、边界与验收。详设交 plan-design，复核交 plan-review。 |
| [plan-design](plan-design/SKILL.md) | 0.1.2 | 按已批方案设计文件、接口、依赖、恢复和验收映射。独立详设复核交 design-review。 |
| [plan-review](plan-review/SKILL.md) | 0.1.3 | 按明确请求独立复核整体方案或大纲的范围、可行性和验收。详设交 design-review，实现交 change-review。 |
| [design-review](design-review/SKILL.md) | 0.1.0 | 明确要求独立复核详设时，按批准方案检查文件、接口、失败恢复及可执行验证。大纲交 plan-review，实现交 change-review。 |
| [subtask-dispatch](subtask-dispatch/SKILL.md) | 0.1.2 | 获准分派独立任务时划分写权，核实执行状态和完整收件。紧密耦合的改动一起处理。 |
| [task-implementation](task-implementation/SKILL.md) | 0.1.2 | 在授权的唯一写入范围实施变更，核对实际行为。接手交 session-takeover，独立复核交 change-review。 |
| [branch-lifecycle](branch-lifecycle/SKILL.md) | 0.1.2 | 按项目约定创建、集成或回收分支与工作树，核实身份和可恢复性。日常改动交 task-implementation。 |
| [estimation](estimation/SKILL.md) | 0.1.1 | 估算活动工时和历时时区分依赖、等待及未知用量。实时窗口交 context-budget。 |

### 审查与质量

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [change-review](change-review/SKILL.md) | 0.1.4 | 独立复核实现候选及受影响调用方。方案交 plan-review，详设交 design-review。 |
| [code-security-review](code-security-review/SKILL.md) | 0.1.4 | 复核变更中的信任边界、未信输入、授权和敏感副作用，普通正确性复核交 change-review。 |
| [ai-trace-audit](ai-trace-audit/SKILL.md) | 0.1.3 | 按项目范围检查无效协作痕迹和不实说明，保留合理例外，不推断作者。 |
| [coding-conventions](coding-conventions/SKILL.md) | 0.1.3 | 实现或复核代码时按项目现有约定判断正确性和取舍，避免无关格式改动。 |

### 诊断、验证与发布

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [systematic-diagnosis](systematic-diagnosis/SKILL.md) | 0.1.4 | 排查故障和回退时通过复现及区分性证据验证假设。不可达环境交 guided-evidence-collection。 |
| [guided-evidence-collection](guided-evidence-collection/SKILL.md) | 0.1.3 | 关键环境不可达时给有权操作者一组只读取证步骤，仅收脱敏结果。本地调查交 systematic-diagnosis。 |
| [test-strategy](test-strategy/SKILL.md) | 0.1.3 | 按风险选择实际行为、反例、隔离与最小验证，说明缺口。声明核验交 verification-gate。 |
| [verification-gate](verification-gate/SKILL.md) | 0.1.3 | 受请求时判断完成或验收声明的证据范围。测试设计交 test-strategy，实现复核交 change-review。 |
| [release-readiness](release-readiness/SKILL.md) | 0.1.3 | 按项目发布条件核对固定候选、适用证据、剩余风险和待决事项。切换方式交 deployment-patterns。 |

### 资料与维护

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [archive-maintenance](archive-maintenance/SKILL.md) | 0.1.3 | 归档或恢复资料时核清单、受保护项、引用和恢复证据。在途移交由 session-takeover 处理。 |
| [skill-maintenance](skill-maintenance/SKILL.md) | 0.1.3 | 设计、改写或复核共享包时核触发、行为、来源许可与兼容性。普通指南交 documentation-authoring。 |
| [ai-workspace-governance](ai-workspace-governance/SKILL.md) | 0.1.3 | 组织项目工作资料，明确归属、索引和有效版本。看板交 user-workbench。 |
| [documentation-authoring](documentation-authoring/SKILL.md) | 0.1.4 | 面向读者编写指南、任务文档和变更记录，核实事实、示例和链接。进展看板交 user-workbench。 |

### 服务端

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [go-patterns](go-patterns/SKILL.md) | 0.1.2 | 修改 Go 代码时确定包界、接口与并发资源归属。用例交 go-testing。 |
| [go-testing](go-testing/SKILL.md) | 0.1.2 | 编写或诊断 Go 测试时选择表驱动、HTTP 替身和竞态验证。实现设计交 go-patterns。 |
| [grpc-proto-contract](grpc-proto-contract/SKILL.md) | 0.1.2 | 演进 Protobuf 或 gRPC 接口时检查线格式、生成 API 和混合版本。HTTP 端点交 http-api-design。 |
| [http-api-design](http-api-design/SKILL.md) | 0.1.2 | 设计或演进 HTTP 端点时明确权限、请求响应、错误和重试。RPC 模式交 grpc-proto-contract。 |
| [mysql-migration-safety](mysql-migration-safety/SKILL.md) | 0.1.2 | 设计 MySQL 迁移或回填时检查锁、应用兼容与恢复，普通查询无需迁移方案。 |
| [redis-patterns](redis-patterns/SKILL.md) | 0.1.2 | 设计 Redis 键、缓存、租约和消息处理时检查过期与重复副作用。SQL 迁移交 mysql-migration-safety。 |

### 前端与测试

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [vue3-development](vue3-development/SKILL.md) | 0.1.2 | 实现 Vue 3 组件或组合函数时核实响应数据流和副作用生命周期。行为测试交 vue-testing。 |
| [vue-testing](vue-testing/SKILL.md) | 0.1.2 | 测试 Vue 组件、Pinia 和组合函数时断言响应式行为。浏览器特有证据交 playwright-e2e。 |
| [playwright-e2e](playwright-e2e/SKILL.md) | 0.1.2 | 用 Playwright 验证用户旅程、浏览器行为和可靠等待。组件测试交 vue-testing。 |
| [pytest-patterns](pytest-patterns/SKILL.md) | 0.1.2 | 编写或排查 pytest 用例时控制 fixture 生命周期、参数化与异步隔离。范围选择交 test-strategy。 |

### 环境、集成与交付

| 包 | 版本 | 用途 |
| --- | --- | --- |
| [docker-local-environment](docker-local-environment/SKILL.md) | 0.1.2 | 运行或排查本地 Compose 环境时隔离依赖与资源。通用诊断交 systematic-diagnosis。 |
| [external-dependency-simulation](external-dependency-simulation/SKILL.md) | 0.1.2 | 为本地测试构建外部服务替身，模拟契约、状态和失败。真实集成另取证。 |
| [jenkins-pipeline-jjb](jenkins-pipeline-jjb/SKILL.md) | 0.1.2 | 编写或排查 Jenkins 与 JJB 作业时区分渲染、CPS、队列及回调。部署策略交 deployment-patterns。 |
| [deployment-patterns](deployment-patterns/SKILL.md) | 0.1.2 | 按风险设计切换、健康观测与回退。镜像分发交 container-image-management。 |
| [gitlab-webhook-local-git](gitlab-webhook-local-git/SKILL.md) | 0.1.2 | 用隔离样例验证 GitLab webhook 身份、重发和乱序，不注册真实回调。 |
| [ldap-rbac](ldap-rbac/SKILL.md) | 0.1.2 | 用合成目录验证 LDAP 身份唯一性、角色授权与撤销，不访问真实目录。 |
| [cloud-api-integration](cloud-api-integration/SKILL.md) | 0.1.2 | 实现云 API 客户端时处理分页、限流和异步终态。通用替身交 external-dependency-simulation。 |
| [container-image-management](container-image-management/SKILL.md) | 0.1.3 | 构建、分发或回收镜像时核摘要和跨架构规格。切流交 deployment-patterns。 |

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
