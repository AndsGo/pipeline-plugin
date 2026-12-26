# 变更日志

`plugin.json` 的主次版本跟随 `skills/_shared/handoff-spec.md` 的契约版本，补丁位留给不动契约的 skill 内容修订。括号里的「契约」是 handoff-spec 版本。每条尽量注明它来自哪张真实工单。

## [Unreleased]

## [0.16.3] — 2026-12-26（契约 0.12.0）

正式收口 `0.16.3` 系列（合入 `rc.1` 跨 CLI 阶段技能、`rc.2` 业务摘要与产品需求提炼、`rc.3` 只读 Bug 调查与修复交接），与 `pipeline-orchestrator` `v0.8.0` ～ `v0.10.x` 主干正式对齐：

- **只读 Bug 调查与修复交接**（`skills/pipeline-bug/SKILL.md`）：新增只读故障调查技能，提炼实际、预期、影响、复现步骤与分类建议输出结构化 `bug-card`，不擅自修改代码或自动定性确认。
- **产品需求池提炼与简洁／专业双档摘要**（`skills/pipeline-intake/SKILL.md`、`skills/_shared/handoff-spec.md`、`skills/pipeline-compound/SKILL.md`）：新增结构化需求收集提炼 skill；统一简洁业务结论与完整工程交接边界，风险、限制与下一步行动绝不丢失。
- **跨 Agent CLI 便携兼容**：各阶段技能统一优先读取 `AGENTS.md` 与 `docs/pipeline/PROJECT-KNOWLEDGE.md`，完整兼容 Claude Code、Codex CLI 与 OpenCode。

## [0.16.3-rc.2] — 2026-11-17（契约 0.12.0）

- 新增需求收集产品提炼 skill，输出结构化需求卡片并按补充更新，保留事实、假设与待澄清事项。
- 共享交接规范明确简洁／专业展示边界：业务摘要易读，风险、限制和待办不能隐藏，完整交接材料不减。
- compound 的卡片摘要改为业务交付结论，明确验证范围与遗留风险，复盘和改进建议仍保存在完整工件中。
- 配套编排器 `v0.8.0-rc.2`；Astra 联合验收通过。候选版，真实飞书卡片仍待上线抽验，契约字段不变。

## [0.16.3-rc.1] — 2026-10-14（契约 0.12.0）

- 阶段规则适配 Claude Code、Codex 与 OpenCode；优先读取 `AGENTS.md` 通用规则和 `docs/pipeline/PROJECT-KNOWLEDGE.md` 项目知识，保留旧规则兼容。
- implement 保留原生独立子代理与明确角色模型要求；compound 将通用规则和项目知识写入对应文件。
- handoff 明确跨 CLI 的交接与知识边界，既有契约及版本保持不变。
- 候选版：配套编排器 `v0.8.0-rc.1`，整体三引擎最终验收尚未完成。此前未发布的 0.16.2 澄清规则包含在本版本中。

## [0.16.2] — 2026-09-23（契约 0.12.0）
- **clarify**：认得需求池转来的单（「来自需求 REQ-xxx」）——梳理阶段已确认的澄清问答视为定论；调研结论逐条用代码核实再用；只做本单那一项拆分。编排器侧见 orchestrator `docs/design/2026-09-23-requirements-pool.md`。

## [0.16.1] — 2026-09-12（契约 0.12.0）

### 文档
- 开源化：新增 README、LICENSE（MIT，含 diagnosing-bugs 第三方声明）、CONTRIBUTING、CHANGELOG，`docs/writing-a-skill.md`、`docs/contract.md`、`evals/README.md`。

## [0.16.0] — 2026-09-09（契约 0.12.0）
- **handoff**：新增 `stale_hints`——阶段核实到 `05-knowledge-hints.md` 条目与现状矛盾时回报标题（逐字），编排器据此标「待复核」停注入、闭环发卡定夺。

## [0.15.0] — 2026-09-09
- **acceptance**：识别「点了按钮没打字」的非回答，当场点破而非采信。

## [0.14.0] — 2026-09-09
- **acceptance**：人工 AC 追问设硬上限——两轮无新输入即收敛为「无法验证 + 上线后补验」，不再无限循环。

## [0.13.0] — 2026-09-05
- **acceptance**：浏览器实测一步——项目开了 `e2e: playwright` 时，页面类人工 AC 先用 Playwright MCP 实测，判不了的再留给人。

## [0.12.1] — 2026-09-04
- **implement**：子代理未收工不得返回结构化结果——LS-014 控制会话在子代理仍在后台跑时提前返回 BLOCKED，与子代理的真实提交矛盾。返回前用 `git log` / `git status` 核对每个子代理都已结束且已提交。

## [0.12.0] — 2026-09-03（契约 0.12.0）
- **skills**：各阶段先读 `07-project-profile.md`——目标仓库 `PIPELINE.md` 的项目流程约定节选，项目事实优先于通用流程。六个阶段 skill 同步。

## [0.11.1] — 2026-09-01
- **prototype**：新增 `pipeline-prototype`——定稿 PRD → 一页业务人员看得懂的结果预览（HTML），PRD 确认卡带预览链接。

## [0.11.0] — 2026-08-22 ～ 08-25（契约 0.11.0）
- **review**：固化 LS-012 三条评审教训——不得被上一轮分析锚定但必须核验上一轮阻断了什么；横切改动全入口核查；既往 BLOCK 未经修复轮不得放行。
- **system-map**：新增 `pipeline-system-map`——目标仓库能力地图，给 agent 和业务人员共用的系统入口；compound 负责增量维护。
- **plan**：重入判据——已有完整 `20-plan.md` 时校验后补返回，不重写。

## [0.10.3] — 2026-08-24
- **implement**：子代理模型分层由建议升为硬约束；版本位回到补丁位。

## [0.10.1] — 2026-08-19
- **skills**：钉版本引入 `diagnosing-bugs`（mattpocock/skills，MIT），修复轮可自主够到的诊断纪律层；`PROVENANCE.md` 记上游 commit 与本地修改。

## [0.10.0] — 2026-08-18（契约 0.10.0）
- **contract**：review 的 `axes` 双轴清点（Spec / Quality，永不合并）成为完成态必填。
- **evals**：评估集与 `expect.json` 断言格式，首批两个场景（`review-blocks-missed-ac`、`acceptance-blocks-failing-auto-ac`）。
- **CLAUDE.md**：词汇约定（驳回 ≠ 打回、工件 ≠ 产物、AC 清单 ≠ 检查单）。

## [0.9.1] — 2026-08-18
- **skills**：A 批——每个动作步骤带完成判据；七个阶段 skill 关闭模型自主触发（`disable-model-invocation: true`）；新增维护元规范 `CLAUDE.md`。

## [0.9.0] — 2026-08-18（契约 0.9.0）
- **spec**：规则 4「流程主权」——本契约与阶段 skill 优先于仓库 CLAUDE.md 的工作流规则与其他插件的元技能；「问人」的唯一合规形式是 `NEEDS_CONTEXT`。

## [0.8.1] — 2026-08-18
- **skills**：采纳 LS-009 两条流程改进建议。

## [0.8.0] — 2026-08-17（契约 0.8.0）
- **clarify**：PM 主动访谈升级 + 术语采集（`93-terms.json`）+ 项目简报。

## [0.7.0] — 2026-08-15（契约 0.7.0）
- 插件入库：clarify / plan / implement / review / acceptance / compound 六个阶段 skill、`handoff-spec.md`、`stage-result.schema.json`。

[Unreleased]: https://github.com/AndsGo/pipeline-plugin/compare/v0.16.1...HEAD
[0.16.1]: https://github.com/AndsGo/pipeline-plugin/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/AndsGo/pipeline-plugin/releases/tag/v0.16.0
