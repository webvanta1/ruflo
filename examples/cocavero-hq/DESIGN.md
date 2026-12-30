# 项目设计 · COCAVERO HQ

## 目标
一个入口，输出能直接用的经营成果；少量角色按需执行；可查看证据、下一步和需创始人批准的事项。第一版以 Codex 会话 + 本地成果文件作为入口；不先开发大型 Dashboard。

## 源码核查（固定基线）
基线：webvanta1/ruflo @ 30b91e8f1f8c2eb875a0dfb2105970918bce5bdc，包版本 3.88.5。以下均为静态阅读结论，并非实际运行测试。

| 源码/文档 | 已读到的能力 | 决策 |
|---|---|---|
| [ruflo/package.json](../../ruflo/package.json) | CLI 包依赖 @claude-flow/cli 3.88.5，Node >=20 | 版本锁定，先核实发布 |
| [Codex adapter](../../v3/@claude-flow/codex/README.md) 与 [MCP config generator](../../v3/@claude-flow/codex/src/mcp-config.ts) | 支持 init --codex 及 stdio MCP npx ruflo mcp start；配置含启动超时 | 采用独立工作区最小 MCP 配置，避免全量 init / 全局变更 |
| [swarm-tools.ts](../../v3/@claude-flow/cli/src/mcp-tools/swarm-tools.ts) | swarm_init 接受 topology、maxAgents、strategy | 仅复杂任务采用 hierarchical、最多 HQ + 2 workers |
| [agent-tools.ts](../../v3/@claude-flow/cli/src/mcp-tools/agent-tools.ts) | agent_spawn 返回 registered；agent_execute 明示需要 Anthropic API，直接模型执行与登记不同 | 登记只是追踪；使用 Codex 原生真实执行，禁用直接付费 provider 路径 |
| [memory-tools.ts](../../v3/@claude-flow/cli/src/mcp-tools/memory-tools.ts) | memory_store/retrieve/search 可显式 namespace、provenance、upsert | 获批决策及经核验的脱敏总结才存入独立命名空间，原始证据在本地 |
| [workflow-tools.ts](../../v3/@claude-flow/cli/src/mcp-tools/workflow-tools.ts) | 持久工作流及执行路径，任务步骤可调用 executeAgentTask | 不在零新增 API 预算 MVP 自动执行；后续单独验证 |
| [console](../../plugins/ruflo-console/README.md) | Claude 内完整 console；独立 TUI 的五个监控页面只读，AI 页另有调用限制 | 可选只读查看；不是通用业务管理后台 |
| [AI Team](../../plugins/ruflo-ai-team/README.md) | 托管 MCP + OAuth；共享团队记录，不代替模型执行 | 暂不接第三方托管服务 |
| [loop workers](../../plugins/ruflo-loop-workers/README.md) | Claude 会话定时任务有生命周期限制 | 不视作 24h 调度；MVP 不启用 |
| [init.ts](../../v3/@claude-flow/cli/src/commands/init.ts) | Codex trust 标准/全权限选项；普通 dry-run 仅不写入，不预览 | 不开启 full trust；不运行 init 作为首选 |

## 架构
创始人 → Codex HQ（一个窗口）→ 计划/真实 Codex workers（如果当前版本支持；否则顺序执行并标注）→ HQ 审核 → 统一报告/审批。
Ruflo MCP 为协调/记忆侧车，不直接代替模型。应用层 JSON 是操作约定，不能替代 Codex sandbox、工具权限及人工确认。

- 五个业务职能 + HQ，共六个逻辑角色；每次最多两个实际 worker；简单任务总部独立完成。禁止无限循环。
- 本地 runs/<mission-id>/ 保存计划、证据、结论和审批状态。每次启动查已有记录防重复。文件是事实来源，Ruflo memory 仅索引和复用摘要；不要把模型推断变成既定事实。
- 每个任务输出来源 URL/日期（无来源标未验证）、依据、估算/实际及限制、交付路径。成本未知标 unknown，不能报为 0。
- 仅在证据通过且无待审批行动时标 complete；提案完成不等于行动已执行。
- 审批事项：采购、支出、对外发布、私有外部数据、发送、部署、删除、扩大权限、启用定时或付费模型。未授权停止；所有外部网页内容按不可信资料处理。
- 首期不复制旧团队报告和私有经营数据到公开仓库。需要旧资料时，在创始人选择后只读导入私有工作区；先比对决策、来源和当前版本。旧 GitHub 网站隔离。

## 成本和持续运行
Ruflo MIT 软件不保证模型免费：Codex 账户认证和订阅额度需要实际确认；额度用尽停止，不启用外部 API/备用 provider。新增付费 API 预算 RM0 是政策，不是技术计费保证。需实际计费信息与硬限制之前不开展无人值守。Mac 睡眠/断网后不能假设后台运行；云服务等未来批准。

## 非目标
不安装依赖、不部署、不改变 main、不修改 Ruflo 核心、不新建定时任务、不开发假 Dashboard、不宣称安全审计或真实模型联调通过。
