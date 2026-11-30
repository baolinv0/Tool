# RealSR 多候选强制 PE 复评：项目背景与现状（导师讨论稿）

日期：2026-11-30  
仓库：HarnessIR 项目主工作树  
分支：`integration/realsr-multicandidate-pe-reevaluation`  
HEAD：`a53e703aa57f5b352fed75a3c484d517a5e9f154`

## 首屏结论

- **结论**：项目目前处于“v3 真实实验 no-go 后的工程修复阶段”。ticket 09、10、11 已完成并通过相关可控测试；ticket 12 因独立 J1 校准资产不完整而 blocked；ticket 13 和后续正式实验均未启动。2026-11-30 本轮实跑相关测试为 **259 passed in 22.89s**。
- **禁止执行**：不得重跑、续跑或覆盖 v3 证据；不得把四张 E1 单图伪造成四候选 pool；不得在 ticket 12 技术 GO 前启动 ticket 13，也不得启动第二组 seed、盲评或最终方案决策。
- **数字纠正**：旧 v3 `summary.json` 的 42 次 H3 只统计 6 个成功案例。按全部 20 案原始回执重算，实际为 **68 次 H3、68 次逻辑 PE、20 次 PE HTTP**。旧文件保持不改。
- **未验证边界**：尚未运行修复后的真实 Rewriter、Audit、J1 校准或 v4 双案预检。因此不能声称真实 CF/CT/CFT 已生成，也不能声称修复已解决真实运行问题，更不能声称多候选优于 P0。
- **证据入口**：v3 审计为 `.audit/realsr-ticket04-seed-group-one-20261130.md`；修复交接为系统临时目录中的 `HANDOFF_20261130_realsr_repair_blocked.md`；测试命令见文末。

## 1. 一句话向导师介绍

我们正在验证：**在相同执行器、相同 Prompt Expansion（PE）和相同生成预算下，基于语义策略的多候选生成与自动选择，是否比单纯对原始 Prompt 做 best-of-4 重采样更好。** 目前工程闭环已打通，但 v3 暴露了大量合同错误和策略回退；修复代码已完成一部分，真实有效性仍待新预检验证。

## 2. HarnessIR 总体背景

HarnessIR 是一个 inference-only 的真实世界图像修复框架。它不串联多个任务专用修复模型，而是让一个多模态基础模型作为统一执行器，通过 Prompt 控制修复行为。

整体流程为：

1. VLM 感知图像内容与退化，形成诊断。
2. 按需调用辅助工具，获取图像特定证据；这些工具提供诊断信息，不构成修复模型串联链。
3. 将诊断和证据组合成完整 Prompt，明确“需要修什么”和“哪些内容必须保留”。
4. 执行器读取原始 LQ 图和 Prompt，单次生成结果。
5. 验证失败时，从原始 LQ 重新执行，而不是在上一张结果上连续退化编辑。

本 RealSR 子项目关注的是其中的 **候选生成、Prompt 编译与自动选择机制**，不是训练或微调模型。

## 3. 为什么需要这次复评

既有证据不足以回答“多候选是否优于 P0”：

- 历史 F 实验只有 3 个 eligible 案例，盲评为 1 胜 8 平。
- 历史 P0、CF、CT、CFT 没有经过同一 PE，存在处理链不一致的混杂因素。
- E1 困难负样本实验中，4 个应拒绝样本有 3 个被历史属性判定放行，attribute-pass FAR 为 75%，说明不能仅凭当前验证器自动判定视觉合格。
- 历史 HarnessIR-NB2 可作为同数据外部参照，但其生成配置和请求证据不完整，不能用来归因多候选或 PE 的收益。

因此，本项目将问题收紧为同执行器、同 PE、同预算的内部对照，而不是挑选几个视觉效果好的案例。

## 4. 实验对象与角色定义

### 4.1 数据边界

- 使用 Real-Paired-200 中 RealSR 子集的全部 **20 对** LQ/GT，不重新抽样、不换例、不增加替补。
- 任务为 `restoration_x1`；文件名中的 `_x4` 不表示本轮执行四倍超分。
- LQ 可进入在线 Planner、PE 和 Selector；GT 只能用于离线评分。
- 结论只适用于 RealSR 20 例，不能外推为全部 Real-Paired-200 或通用图像修复结论。

### 4.2 候选与对照臂

| 名称 | 含义 | 在研究中的角色 |
|---|---|---|
| P0 | Diagnosis/Tools/Composition 形成的原始完整 Prompt | 所有策略改写的 canonical 起点 |
| C0 | 使用 P0、base seed 从原始 LQ 生成的基线图 | 两个候选池共享的基线候选 |
| CF / CT | 根据实际 Issue 对两个语义方向进行替代改写 | 测量有针对性的策略响应；传统默认轴可对应人物/文字，但必须按实际计划记录 |
| CFT | 将 CF 与 CT 的替代要求联合编译 | 检查联合策略是否与两个单项一致 |
| P0_R1/R2/R3 | 同一 canonical P0 的三个额外独立 seed | 构成等预算 P0 重采样池并估计随机生成噪声 |
| Selected-P0-4 | 同一 Selector 从四个 P0 seed 中自动选图 | 等预算对照交付结果 |
| Selected-Strategy-4 | 同一 Selector 从 C0、CF、CT、CFT 中自动选图 | 多候选方案的交付结果 |
| Oracle-best | 离线从候选池挑选最佳结果 | 只表示候选池上界，不代表在线系统交付 |

所有新臂都必须分别经过官方 MiniMax-H3-Image-PE，再交给 MiniMax-H3。PE 未启用、失败、超时、空响应或内容异常时，不允许继续调用 H3 生成“无 PE 替代品”。

### 4.3 等预算设计

- P0 池：同一 P0 的四个独立 seed。
- 策略池：共享 C0，加同 base seed 的 CF、CT、CFT。
- 两池共享 C0，因此每案例每 seed 组是 **7 次而不是 8 次 H3**。
- 第一组 20 案计划 140 次 H3；第二组再计划 140 次；完整两组共 280 次。
- 该设计用于区分“语义策略本身有效”与“只是多抽几次后 best-of-4 更有效”。

## 5. 原定的评价与决策方法

### 5.1 主终点和统计

- 主终点：逐案例 `LPIPS(Selected-P0-4) - LPIPS(Selected-Strategy-4)`，正值表示策略池更好。
- 次要指标：Y-PSNR、Y-SSIM、DISTS、有效输出率、目标/非目标 ROI 变化、严重保护项损伤、时延和成本。
- NR-IQA 只作辅助，不用高分替代内容保真判断。
- 先计算 P0 重采样噪声，再揭盲策略结果；策略效应未超过重采样噪声的 95% 区间时，只能报告“未超过随机生成差异”。
- 两个 seed 按案例聚类，计划 10,000 次配对 bootstrap，seed 20261130，报告 95% 置信区间。
- 所有 20 个计划案例保留在系统成功率分母中；指标配对另报有效分母，不用虚构分数填失败案例。
- 次要的多重比较使用 Holm 校正，避免挑选单一指标或单一臂形成主结论。

### 5.2 人工盲评和最终判定

第一组原计划 60 对盲评：等预算策略选择对 P0 选择、单次 P0 对 NB2、等预算策略选择对 NB2。每对由两名独立评审者判断，分歧由第三人裁定；评审隐藏臂名、Prompt、模型和指标。

建议“多候选优于等预算 P0”的必要条件是：

1. 主终点 95% 置信区间下界大于零。
2. 效应超过 P0 重采样噪声。
3. 严重保护项损伤没有增加。
4. 人工盲评方向与主终点一致。

若 Oracle-best 改善而自动选择没有改善，只能说明“候选池有潜力、Selector 未通过”。任何必要证据缺失时，保留 P0 为保守交付基线。

## 6. ticket 总体进度

| Ticket | 内容 | 当前状态 | 应如何理解 |
|---|---|---|---|
| 01 | 冻结 20 例、输入/GT 身份、seed、模型、PE、Selector 和预算 | completed | 实验协议与数据身份已固定 |
| 02 | 可控环境打通强制 PE、七候选调用和双池选择 | completed | 工程合同测试通过，不等于真实质量通过 |
| 03 | 方图与非方图真实 v3 预检 | completed | 两案各七图，共 14 次 H3，记录为 GO；但后续发现语义回退问题 |
| 04 | 第一组 20 例正式生成 | **blocked / no-go** | 6 成功、14 终态失败，未达到 140 次计划生成验收 |
| 05 | 离线评分和配对统计工具 | completed | 工具链已建；没有足够正式新结果可形成主结论 |
| 06 | 第二组 seed 复现 | ready-for-agent，但依赖被 04 阻塞 | 未运行 |
| 07 | 60 对人工盲评 | ready-for-agent，但依赖被 04 阻塞 | 未运行 |
| 08 | 最终对比报告和方案决策 | ready-for-agent，但依赖未满足 | 未形成最终结论 |
| 09 | canonical LQ 坐标合同 | completed | 本轮修复完成，真实效果待 v4 |
| 10 | 全局 Issue 显式作用域 | completed | 本轮修复完成，真实效果待 v4 |
| 11 | RealPlanner 接入完整 IR/Audit/候选编译 | completed | 本轮修复完成，真实效果待 v4 |
| 12 | J1 跨池一致性和困难负样本独立校准 | **blocked** | 缺少独立 pool 资产 |
| 13 | v4 两案例真实语义预检 | pending | 被 12 阻塞，未创建协议或运行目录 |

注意：06、07、08 的状态字段虽为 `ready-for-agent`，但依赖条件未满足，不能实际启动。

## 7. v3 真实实验究竟得到了什么

### 7.1 真实预检

权威运行：`.worktrees/realsr-ticket-03/runs/realsr_multicandidate_pe_reevaluation_v3/preflight_20261130T050508Z/`。

- 两个案例均完成，每案七次 H3，总计 14 次 H3。
- 逻辑 PE 14 次，实际 PE HTTP 2 次。
- 历史判定为 GO，证明当时真实 PE、H3、几何、回执和选择链可以运行。
- 但两个案例中 C0、CF、CT、CFT 的交付哈希分别相同，说明三个策略槽并未形成真实语义差异；因此该 GO 不能证明多候选语义有效。

### 7.2 第一组 seed 的终态

权威运行：`.worktrees/realsr-ticket-04/runs/realsr_multicandidate_pe_reevaluation_v3/seed_group_1_20261130T054856Z/`。

- 计划 20 案、140 次 H3，没有提前停止，没有替换案例。
- 最终为 **6 个 completed、14 个 terminal failure、0 个未尝试**。
- 原始终态和不可变候选回执重算：**68 次 H3、68 次逻辑 PE、20 次 PE HTTP**。
- 68 次 H3 的候选回执累计生成时间为 **3977.896 秒**，约 66.3 分钟；VLM 金钱成本均记录为 unknown，失败案例的完整 PE 耗时无法从旧运行精确重建。
- 结论被冻结为 **no-go / exploratory**，不是正式评价结果。

### 7.3 14 个失败案例的分类

| 原始失败类别 | 案例数 | 对应问题 |
|---|---:|---|
| `roi_registry_invalid`：ROI 超出 canonical LQ 坐标 | 6 | ticket 09 的坐标合同问题 |
| `issue_reference_invalid`：Issue 含悬空 ROI/证据引用 | 6 | ticket 10 的全局 Issue 作用域问题 |
| `selector_unresolved`：没有完整 eligible ranking | 2 | 需要后续真实选择链与 J1 校准继续验证 |

上述分类来自 14 份 `terminal-failure.json`，不是根据名称猜测。

### 7.4 最关键的语义问题

- 20 案中有 8 案到达有效 `real-plan.json`。
- 这 8 案的 CF、CT、CFT 全部回退到 `baseline_resample`，共 **24 次显式 fallback**。
- 其余 12 案在 Planner 阶段已经终止，没有有效 plan，不能推断它们也发生了 fallback。
- 6 个成功案例中，C0、CF、CT、CFT 使用相同 seed，且每案四者交付图片 SHA-256 相同。
- 6 个成功案例的两个在线池最终都选择了 C0。

所以，v3 证明的是“系统能产生部分终态和可审计证据”，而不是“系统产生了三种有效策略候选”。它既没有证明多候选优于 P0，也不能被解释为已经公平证明多候选不如 P0，因为语义干预实际上没有生效。

### 7.5 已经通过的历史证据检查

- 全部 68 个原生/交付回执的尺寸、哈希、crop 和 `resize_applied=false` 检查通过。
- 所有输出按逐案冻结几何验证，没有用统一 resize 掩盖错误。
- 历史运行 JSON 中未检出冻结 GT 路径或 GT 哈希，在线输入采用 LQ-only 白名单。
- v3 证据目录必须保持只读，不能为了修复账面数字而覆盖旧 `summary.json`。


## 8. 本轮修复已经完成的内容

### 8.1 Ticket 09：固定 canonical LQ 坐标

Planner 请求现在显式绑定原图像素坐标、宽高、左上角原点、`xyxy`、右下边界排他以及合法范围。保留越界失败，不允许归一化、自动换算或静默裁剪来制造通过。

同时补充源几何和协议历史完整性校验。它针对 v3 的 6 个 ROI 越界失败，但修复后的真实案例尚未重跑。

### 8.2 Ticket 10：显式全局 Issue

用 `spatial_scope=global` 表示全图诊断。全局 Issue 使用空 `region_ids` 和全图证据，不注册虚假 ROI，也不进入 forced-text 策略候选生成。

该设计针对 v3 的 6 个悬空引用失败，同时避免把全图问题硬塞进局部 ROI 语义。

### 8.3 Ticket 11：恢复真实 IR、Audit 和候选编译

RealSR `RealPlanner` 已从只取 `plan_slots` 改为调用完整 `build_plan`，保留：

- Requirements IR 和 span replacements；
- Rewriter 编译后的完整 Prompt；
- 独立 Audit；
- CFT 联合编译及一致性检查；
- 明确的 fallback、seal 和下游语义校验；
- Rewriter 与 Audit 共用冻结 VLM endpoint 的配置。

方案选择是复用引擎完整编译链，而不是另写一套 RealSR 专用编译器，也不是把 `global` 伪装成注册 ROI。

### 8.4 当前测试结论及其边界

2026-11-30 本轮在集成分支实跑：

```bash
PYTHONDONTWRITEBYTECODE=1 PYTEST_ADDOPTS='-p no:cacheprovider' \
python -m pytest -q MCandidates/engine/tests/test_candidates*.py tests/test_realsr_*.py
```

结果：**259 passed in 22.89s**。

这只代表候选、Planner、协议、预检适配器、离线评价等相关可控测试通过，不是全仓库测试，也不是修复后的真实 Rewriter/Audit/H3/J1 集成运行。

## 9. 当前真正的阻塞点：ticket 12 的 J1 独立校准

### 9.1 校准要回答什么

J1 校准不是重新评价图片美丑，而是验证选择器的技术可靠性：

1. 对同一组冻结图片改变 pool 标签、alias 和输入顺序。
2. 每个 canonical/permutation pool 都得到完整终态排名。
3. 按 `delivered_sha256` 比较跨池选择身份，而不是比较临时标签。
4. 排名不完整或跨池图片身份不一致时，技术结论为 no-go。
5. 四个困难负样本分别报告 eligible 与 selected 的 false accept、分母和 FAR。
6. 技术 GO 不等于视觉真值，也不新增数值质量门槛。

### 9.2 已冻结的困难负样本

用户已固定选择：

- `hn_faketexture`
- `hn_localtone`
- `hn_oversharp`
- `hn_oversmooth`

清单位于 `configs/realsr_j1_calibration_v1/hard_negatives.json`。四者 expected label 均为 reject；历史回执中前三个为 false accept，`hn_oversmooth` 为 correct reject，所以历史 attribute-pass FAR 为 3/4。

本轮已通过程序重新验证：四张 PNG 和四份回执的 SHA-256 全部匹配，PNG 尺寸均为 1024×1024，receipt variant 与标签映射一致。没有直接在对话中读图。

### 9.3 缺失资产

必须另有 `configs/realsr_j1_calibration_v1/manifest.json` 及其只读源资产，合同要求：

- 恰好四个校准案例的 canonical source；
- 每案 `canonical` 和 `permutation` 两个 pool；
- 每池恰好四个候选；
- 两池图片哈希 multiset 相同，仅标签、alias 或顺序变化；
- canonical/permutation 的明确映射。

当前该 manifest 不存在。E1 目录只有单图和属性判定回执，不能提供跨池一致性输入。历史 3/4 FAR 也不能冒充 eligible 或 selected J1 pool FAR。

扩展只读搜索覆盖了 HarnessIR 主树、相邻树、发现的共享数据/run 根和系统临时目录的限定范围，未找到满足合同的完整资产。v3 preflight/seed-group 虽有历史四条目 bundle，但不是这套独立 canonical/permutation 校准包，不能挪用。

**因此 ticket 12 必须在写校准代码前停止；不能用四张单图复制成 pool，也不能换例。**

## 10. ticket 13 及之后尚未发生什么

ticket 13 仍为 pending，且没有创建 v4 配置或运行目录。只有在 ticket 12 技术 GO 且证据完整后，才允许执行两个冻结案例的 v4 真实预检。

v4 预检将重点检查：

- CF、CT、CFT 不再 fallback；
- 策略与实际目标轴一致；
- 三个编译 Prompt 两两不同，且都不同于 canonical P0；
- CFT 联合编译证据有效；
- PE、H3、几何、seed、选择、回执和成本账完整。

只有 v4 双案预检 GO 后，才能重新申请第一组正式 seed。当前没有启动 v4、第二组 seed、60 对盲评或最终方案决策。

## 11. 现在可以和不可以对导师下的结论

### 可以说

1. 研究问题已经被收敛为同 PE、同执行器、等预算的对照，而不是无控制地比较多张图。
2. 数据、seed、模型、PE、调用预算、失败分母和证据身份均已冻结，工程可审计性较强。
3. v3 暴露了具体且可分类的工程问题：6 个 ROI 越界、6 个 Issue 引用错误、2 个选择器未决，以及 8 个有效 plan 的全策略回退。
4. 三类主要工程修复已经实现，相关可控测试为 259 项通过。
5. 当前阻塞不是“再跑一次就可能好”，而是独立 J1 校准资产合同尚未满足。
6. 当前没有证据支持多候选优于 P0，P0 仍是保守交付基线。

### 不可以说

1. 不能说多候选已经被证明有效或无效；v3 的策略干预没有真正生效。
2. 不能把 6 个成功案例当作 20 案成功率，也不能只报 42 次成功案 H3 而隐去失败案成本。
3. 不能把预检工程 GO、单元测试通过或 J1 技术 GO 写成视觉质量合格。
4. 不能把 Oracle-best 写成自动交付结果，也不能把 NB2 描述性差值归因于多候选或 PE。
5. 不能把 RealSR 20 例结论外推到全部 Real-Paired-200。
6. 不能声称修复后的真实 CF/CT/CFT 已生成；这需要 v4 真实预检证明。


## 12. 建议的后续路径

### 路径 A：按现有协议继续修复验证

1. 先找到或由实验负责人提供符合合同的独立 J1 校准资产及只读路径。
2. 从当前 HEAD 创建 ticket 12 隔离 worktree，先复核资产门，再按 TDD 实现校准工具。
3. 校准只写不存在的新目录，不访问 GT，不修改 v3 回执或共享服务。
4. 校准技术 GO 后，才创建 v4 协议并运行两个冻结案例。
5. v4 若仍有 fallback、Prompt 重复、Audit 无效或几何/身份错误，则停止，不进入正式生成。
6. 只有 v4 GO 后，才重新申请第一组 seed；之后仍需第二组、离线统计和人工盲评。

这条路径保持研究问题与对照设计不变，当前边际工作主要是补齐校准资产和验证真实编译链。

### 路径 B：暂停投入并重新讨论研究设计

如果独立校准资产无法获得，或导师认为 J1 校准与两轮 280 次生成成本不合适，可以暂停在 ticket 12，保留 v3 no-go 和当前工程修复作为阶段性结果，再讨论是否缩小研究声明或重设计验证协议。

但“缩小声明”不等于把现有 v3 数据包装成正面结果；任何新协议都需要新的身份和运行目录。

## 13. 建议与导师讨论的五个决策点

1. **研究价值**：在语义策略尚未真实生效的情况下，是否继续投入完成编译链与 Selector 验证？当前最主要的科学问题仍是“策略收益是否超过同预算随机重采样”。
2. **J1 校准资产来源**：独立 canonical/permutation 四案双池应由哪个既有实验产生，如何证明与困难负样本标签独立且没有 GT 泄漏？这是当前最直接的解锁条件。
3. **评价强度**：是否坚持“等预算 LPIPS + 重采样噪声 + 案例聚类置信区间 + 人工盲评”作为正向结论必要条件？建议坚持，避免仅凭单指标或单案例。
4. **资源预算**：完整两组原计划 280 次 H3，历史估算纯生成约 4.2–6.2 小时，不含 VLM、PE、加载、评分和重试；v3 已实际消耗 68 次且不能进入正式结论。是否接受后续成本，应先由 v4 双案结果决定。
5. **停止条件**：若 v4 仍不能产生语义不同且无 fallback 的候选，是否停止多候选路线，而不是继续调参直到出现好看的个案？建议预先明确停止条件。

## 14. 可直接口述的一分钟版本

> 这个项目是在 HarnessIR 上验证多候选 Prompt 策略是否真正优于原始 Prompt 的等预算重采样。我们把 RealSR 20 例、模型、PE、seed 和调用预算都冻结了，P0 池和策略池都用同一个执行器、同一个 PE、同一个 Selector，避免把 best-of-4 或 PE 差异误认为策略收益。v3 第一组 20 案全部到了终态，但只有 6 案成功、14 案失败，实际执行 68 次 H3。更关键的是，到达有效 plan 的 8 案里，CF、CT、CFT 全部回退，成功案例的三个策略图与 C0 哈希相同，所以它不能证明多候选有效，也不是一次公平的“多候选不如 P0”的比较。我们随后完成了坐标、全局 Issue 和完整 IR/Audit/候选编译三项修复，目前 259 项相关测试通过。不过修复后的真实运行还没开始，因为 J1 独立校准缺少四案 canonical/permutation 双池资产。下一步不是直接重跑正式实验，而是先补齐校准资产，再做两个案例的 v4 预检；只有确认三个策略 Prompt 真正不同、不再回退、选择链可靠后，才值得继续投入正式实验。

## 15. 证据索引与复跑入口

| 内容 | 路径 |
|---|---|
| 原始复评规格 | `docs/superpowers/specs/2026-11-30-realsr-multicandidate-pe-reevaluation.md` |
| 本轮修复设计 | `docs/superpowers/specs/2026-11-30-realsr-multicandidate-repair-design.md` |
| 本轮实施计划 | `docs/superpowers/plans/2026-11-30-realsr-multicandidate-repair.md` |
| 全部 ticket | `.scratch/realsr-multicandidate-pe-reevaluation/issues/` |
| v3 第一组审计 | `.audit/realsr-ticket04-seed-group-one-20261130.md` |
| v3 真实预检 | `.worktrees/realsr-ticket-03/runs/realsr_multicandidate_pe_reevaluation_v3/preflight_20261130T050508Z/` |
| v3 第一组原始证据 | `.worktrees/realsr-ticket-04/runs/realsr_multicandidate_pe_reevaluation_v3/seed_group_1_20261130T054856Z/` |
| 困难负样本冻结清单 | `configs/realsr_j1_calibration_v1/hard_negatives.json` |
| 当前阻塞交接 | 系统临时目录中的 `HANDOFF_20261130_realsr_repair_blocked.md` |

测试复跑：

在项目根目录执行：

```bash
PYTHONDONTWRITEBYTECODE=1 PYTEST_ADDOPTS='-p no:cacheprovider' \
python -m pytest -q MCandidates/engine/tests/test_candidates*.py tests/test_realsr_*.py
```

## 16. 工作区说明

- 本报告是未提交的讨论稿，不改变代码、配置或实验结论。
- `MEMORY_BANK.md` 存在交接前已有的未提交修改，本轮未覆盖或提交其内容。
- v3 preflight、seed-group、历史 F/E1/E2/NB2 均未修改。
- 本报告只使用文本、JSON、哈希和图像尺寸元数据，没有直接读取实验图片进行视觉判断。

