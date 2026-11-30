# All-in-one restoration 评估项目现状与导师讨论稿

日期：2026-11-30  
当前集成分支：`integration/all-in-one-restoration-eval`  
证据快照提交：`13c5f7c6209c0f0c6a695c8f9e9030064e2339aa`  
当前进度：原规格的 12 个 ticket 已完成 10 个。Ticket 11 未启动，Ticket 12 未启动。

## 一页摘要

本项目正在评估多种 all-in-one restoration 方法在 Haze、Low-Light、Rain、Snow 和 mix 五类退化上的表现。评估对象包括 `R1`、`r2d`、`r3a`、`r4d`、`r5b`，以及作为参照的 `HarnessIR-NB2`。

项目初期发现，旧评价口径可能把大幅影调或颜色变化直接视为损伤。这个规则不适合去雾、低照度修复等任务，因为有效修复往往需要明显改变曝光、白平衡和对比度。旧口径还容易把 HarnessIR-NB2 当作质量上限，使与它具有不同修复风格的候选受到不公平惩罚。

为解决这些问题，本项目建立了任务自适应人工评价 rubric。新规则不要求候选锁定 LQ 或 HarnessIR-NB2 的影调和颜色。只有造成可见损害、使候选不可用或内容不可信的结果才记为 `severe=present`。HarnessIR-NB2 只是一种方法输出参照，不是绝对 GT。

目前已经完成以下工作：

- 48 个主评估样本的配对和 identity 几何检查，共 240 个主候选。
- 624 个全 seed 方法候选的 PSNR、SSIM、LPIPS、DISTS 诊断。
- 8 个 LQ 与 HarnessIR-NB2 图对的人工场景一致性确认，8/8 通过。
- 既有 NR 描述值的原值合并，未修改历史 metrics。
- 新 rubric 试评和 quick-24 人工盲评。
- quick-24 的 142 次完整人工判定及任务适配分析。
- 人工结果与客观相似度诊断的逐任务对照。

最重要的研究结论是：**与 HarnessIR-NB2 的相似程度不能替代人工质量判断。** Ticket 10 中，四类指标在五类任务上的方向检查均未形成稳定、充分的一致性。该项目因此坚持以人工评价为主、客观诊断为辅。

quick-24 的人工结果还表明，方法表现具有明显的任务差异：

- Haze 和 Low-Light 没有方法达到当前合格门。
- Rain 和 Snow 的点估计较好，但样本量不足，不能作适配决定。
- mix 中 `R1`、`r2d` 达到探索性点估计合格门，`r2d` 的点估计最好。
- 所有方法间配对检验均未达到 `p<0.05`，不能宣称统计显著的冠军。
- HarnessIR-NB2 anchor 的 S 为 23/24，severe 为 1/24。anchor 不参与方法竞争。

当前需要导师决策的是下一步人工评价范围，而不是是否可以用相似度自动判定质量。

## 背景

### AutoRef 与当前子项目的关系

仓库根项目 AutoRef 研究多参考图像生成。它通过优化生成器外部的 harness，改善多参考组合图像的指令遵循和参考保持。当前讨论的工作位于 `harnessir-h3-validation`，关注无绝对 GT 条件下的图像修复评价。两者共享代码仓库，但研究问题不同。

当前子项目不讨论多参考生成排行榜，也不复用 AutoRef 在 MultiBanana 上的人工或模型评分结论。当前任务是如何公平评价多种图像修复结果。

### 旧评价口径的问题

旧 Gate1 页面、ratings、tally 和 VLM 提示词包含 tone 保持和色亮变化口径。对于大雾、大雪和低照度输入，灰白、低对比、偏色或曝光异常本身就是退化的一部分。如果评价要求保留这些特征，有效修复可能被误判。

旧 VLM 与人工的一致率为 45%，校准失败。旧结果保留为历史证据，不与新 rubric 的分数作等值比较。

### HarnessIR-NB2 的角色

HarnessIR-NB2 在页面中有两种角色：

1. 显式参照列，展示一种可能的修复结果。
2. 匿名 anchor，用于观察参照臂表现和评审偏差。

HarnessIR-NB2 不参与 `best_arm`、`qualified_arms`、方法适配表或全局排名。与它更相似只表示风格或输出更接近，不表示质量更高。

## 数据与方法范围

主评估集包含 48 个样本：

| 任务 | 样本数 |
|---|---:|
| Haze | 6 |
| Low-Light | 6 |
| Rain | 6 |
| Snow | 6 |
| mix | 24 |
| 合计 | 48 |

每个主样本有五个方法候选，因此主评估共有 240 个方法图像。纳入其他既定 seed 后，共有 624 个方法图像。`R1`、`r2d`、`r3a`、`r4d` 各有 144 个候选，`r5b` 有 48 个候选。

`test_data_hq` 未纳入本轮评价，因为没有为其指定参照版本。本规格未授权新 H3 生成或 B2 训练。

## 新人工评价 rubric

每个匿名候选记录以下字段：

- `restoration=insufficient|adequate|strong`。
- `severe=none|present`。
- 多选 issue：有害色偏或曝光、不清晰或细节损失、假象或内容损伤、其他。

S 表示 `adequate+strong` 的比例。当前探索性合格门为 S≥60%、severe≤5%、单元格样本量 n≥5。统计报告同时给出 Wilson 95% 区间和同一样本内的配对检验。

颜色或曝光变化是否记为 severe，取决于实际可见损害，而不是变化幅度。中央遮挡等结果可以同时构成细节损失和内容损伤，issue 标签允许多选。

## 已完成的工作

### 阶段 A：配对、几何与 rubric

阶段 A 验证了 48 个样本、240 个主候选和 624 个全 seed 候选。所有输入保持 identity 几何对齐，不允许 resize 或 crop，自动检查未发现异常。

项目所有者通过 SSH 页面检查了 8 个 LQ 与 HarnessIR-NB2 图对。8 个样本覆盖五类任务，人工结果全部为同一场景、同一取景。该确认只解锁相似度诊断，没有自动解锁人工评分或 VLM。

新 rubric 已冻结。人工试评覆盖有益大幅色亮变化、有害大幅色亮变化和内容损伤。试评过程还澄清了遮挡既可以是内容损伤，也可以造成原场景细节不可恢复。

### 阶段 B：客观相似度诊断

Ticket 08 对 240 个主候选计算了 PSNR、SSIM、LPIPS、DISTS，共 960 个有限指标值。25 个任务/臂汇总没有缺失，32 个异常仅作为任务/臂内的描述性线索。

Ticket 09 将诊断扩展到 624 个全 seed 候选。所有候选均具有四项指标，identity 对齐检查通过。输出区分 240 个 primary 和 384 个 supplemental 候选，并保留 sid、arm 和 seed。

既有 NR 文件中的 480 条记录按 `(arm,seed,sid)` 原值合并。R1 的 144 条 NR 缺失保留为 `null` 和显式缺失元数据，没有填零，也没有重算历史 metrics。Ticket 09 的 72 个异常同样只用于复核。

### 阶段 C：quick-24 人工评价

quick-24 保留旧 quick manifest 的 16 个样本，并增加 8 个固定分层样本。最终任务分布为 Haze 6、Low-Light 6、Rain 4、Snow 3、mix 5。旧样本只支持相同样本的视觉复查，旧分数不与新分数作等值比较。

每个样本包含五个匿名方法候选和一个匿名 HarnessIR-NB2 anchor。计划工作量为 120 次方法判定和 24 次 anchor 判定，共 144 次。

实际导出有 144 条候选记录，但两条记录缺少 `severe`。项目按"缺失项明确排除"的规则处理，没有插补：

| SID | 匿名候选 | 方法臂 | 缺失字段 |
|---|---|---|---|
| `LQ/Haze/fog_0008_jarvisir-fog` | C6 | r2d | severe |
| `LQ/Low-Light/night_0033_jarvisir-night` | C5 | r5b | severe |

最终有效数据为 118 次方法判定和 24 次 anchor 判定，共 142 次。相关统计和配对分析均使用扣减后的分母。

## quick-24 人工结果

### 任务适配

| 任务 | 有效样本量 | 当前结果 | 可以作出的结论 |
|---|---|---|---|
| Haze | 每臂 5–6 | 无合格臂。r3a、r4d 的 severe 均为 6/6，r5b 为 5/6 | 当前候选在该小样本中均未达到合格门 |
| Low-Light | 每臂 5–6 | 无合格臂。R1、r2d 的 severe 均为 0/6，但 S 都只有 2/6 | 不能仅因 severe 低就判定修复充分 |
| Rain | 每臂 4 | R1、r2d 的 S=4/4、severe=0/4，r4d 的 S=3/4 | 点估计较好，但 n<5，不作适配决定 |
| Snow | 每臂 3 | R1、r2d 的 S=3/3、severe=0/3 | 点估计较好，但 n<5，不作适配决定 |
| mix | 每臂 5 | R1、r2d 合格，S 分别为 3/5、4/5，severe 均为 0/5 | r2d 为探索性点估计最佳，不是全局冠军 |

所有 50 个方法配对比较均使用同一样本内的 pairwise-complete 数据。最小 exact McNemar p 值为 0.125，没有方法对达到 `p<0.05`。p 值未做多重校正，小 discordant 数和宽区间限制了结论强度。

### HarnessIR-NB2 anchor

anchor 的总体 S 为 23/24，severe 为 1/24。分任务 S 为 Haze 6/6、Low-Light 6/6、Rain 4/4、Snow 3/3、mix 4/5。

Haze 中，anchor 对 r3a、r5b 的 S 对照均为 6/6 discordant，未校正 p=0.03125。该结果只描述参照臂与匿名候选之间的差异，不能证明 anchor 是质量上限，也不能单独识别评审偏差真值。

### 人工结果与客观指标的关系

人工与诊断连接使用实际的 `(sid,arm,seed)`，而不是只按 sid。120 个被评审候选中，88 个是 primary，32 个是实际被评审的 supplemental。两个不完整判定被排除后，共有 118 个完整人工/诊断配对。

| 任务 | 完整候选数 | 方向检查 | 结论 |
|---|---:|---|---|
| Haze | 29 | 4 consistent、4 contrary | 不一致，证据不足 |
| Low-Light | 29 | 7 consistent、1 contrary | 不一致，证据不足 |
| Rain | 20 | 4 consistent、4 contrary | 不一致，证据不足 |
| Snow | 15 | 6 contrary、2 no-association | 不一致，证据不足 |
| mix | 25 | 7 consistent、1 contrary | 不一致，证据不足 |

报告保留了 candidate-level Spearman、结果组中位数和每任务五臂的 arm-level Spearman。候选在同一样本和任务内聚类，并非独立观测。arm-level 只有五个点，因此这些相关值只作描述。

**当前没有任何 PSNR、SSIM、LPIPS 或 DISTS 指标通过人工代理验证。**


## 原规格的 ticket 状态

| Ticket | 内容 | 当前状态 |
|---|---|---|
| 01 | 冻结任务自适应 rubric | 已完成 |
| 02 | 8 例场景一致性确认 | 已完成，8/8 人工通过 |
| 03 | 两样本盲评最小闭环 | 已完成 |
| 04 | 有益与有害色亮变化评分行为 | 已完成 |
| 05 | quick-24 页面与导出能力 | 已完成 |
| 06 | full-48 页面与分轮恢复能力 | 已完成，但未执行完整人工评价 |
| 07 | 任务适配统计 | 已完成 |
| 08 | 48×5 主评估相似度诊断 | 已完成，240 对 |
| 09 | 全 seed 与 NR 合并 | 已完成，624 个候选 |
| 10 | quick-24 人工评价与分析 | 已完成，142 次有效判定 |
| 11 | 可选完整档人工评价 | 未启动，等待所有者选择 |
| 12 | 新 rubric 下的 VLM 重新校准 | 未启动 |

因此，"全部 ticket 已完成"并不成立。当前完成的是 quick-24 评价闭环，不是完整档评价和 VLM 校准。

## 下一步方案与取舍

### 方案 A：执行原 Ticket 11 完整档

原方案评价全部 48 个样本，共 240 次方法判定和 48 次 anchor 判定，总计 288 次。它可以检验 quick-24 的小样本结论是否稳定，并直接补充 Rain、Snow 的人工证据。

优点是评价范围完整，不会按 HarnessIR-NB2 相似度预先排除不同修复风格。代价是人工工作量最大。每个非 mix 任务仍只有 6 个样本，统计功效依然有限。

### 方案 B：HarnessIR-NB2 近似子集提案

当前书面提案先在任务/臂内对全部 624 条诊断计算 1.5-IQR 阈值：

- PSNR 或 SSIM 低于下界，表示与 HarnessIR-NB2 差异较大。
- LPIPS 或 DISTS 高于上界，表示与 HarnessIR-NB2 差异较大。
- 任一指标触发即从新人工评价范围排除。

该规则在 624 条中标记 55 条，在原 240 个主候选中排除 18 条。新人工量为 222 次方法判定和 48 次 anchor 判定，共 270 次。

该方案只减少 18/288 次判定，即 6.25%。它同时引入选择偏差：可能优于 HarnessIR-NB2 但风格不同的候选会被排除。结果只能描述"HarnessIR-NB2 近似子集"，不能描述全部方法质量或整体任务适配。

该提案当前为 `status=proposed`，尚未实现，也没有替代原 Ticket 11。导师需要判断，有限的工作量下降是否值得额外的解释限制。

### 方案 C：暂不新增人工评价

项目可以直接使用现有 624 候选诊断和 quick-24 人工报告，保持 Ticket 11 未选择。该方案成本最低，但不会增加 Rain、Snow 或其他未评审样本的人工证据。

### 方案 D：讨论相似度两端的分层抽样

如果目标是减少人工量，同时保留不同修复风格，可以讨论在每个任务/臂中同时抽取高相似和低相似候选。该方法仍需要明确样本量、抽样规则和统计边界，当前尚未形成批准设计。

## Ticket 12 的 VLM 校准边界

Ticket 12 的前置人工数据已经存在，但 VLM 工作尚未启动。若后续选择执行，需要满足以下条件：

- 至少 20 个与人工评价相同的候选。
- 同时包含有益巨变和有害巨变案例。
- restoration 一致率至少为 70%。
- severe 方向一致，两个巨变子集均不能暴露按变化幅度误判。
- 使用新的提示词和输出身份，不能通过 resume 复用旧 rubric 的 per_call。
- 未通过任一门时弃用新 VLM 结果，不输出 VLM 排名或质量结论。

即使通过校准，人工结论仍是主判定。旧 VLM 的 `tone_kept` 不进入新报告。

## 建议与导师讨论的问题

1. 当前首要研究问题是"哪种方法在什么退化任务上有效"，还是"哪些候选接近 HarnessIR-NB2 风格"？这两个问题需要不同的评价设计。
2. 是否执行原 288 次完整档？如果不执行，是否有足够证据支持方法适配结论？
3. 近似子集只减少 6.25% 的人工量，是否值得引入选择偏差？
4. 如果减少人工量，是否应优先考虑相似度两端的分层抽样，而不是单向过滤？
5. 当前 S≥60%、severe≤5%、n≥5 的合格门是否适合探索性研究？是否需要预注册更严格的确认标准？
6. Rain 和 Snow 是否应优先补充人工样本，以解决 quick-24 的 n<5 限制？
7. Haze 中 r3a、r4d 的内容损伤和 r5b 的细节损失是否对应可复现的方法缺陷？
8. Low-Light 中 R1、r2d 虽然 severe=0，但 S 较低且色亮 issue 较多，下一阶段应优先改进修复充分性还是颜色自然性？
9. mix 中 r2d 的点估计优势是否值得通过完整档或额外独立评审验证？
10. 是否值得投入新 VLM 校准？在旧一致率只有 45% 且新人工样本有限的情况下，70% 门槛是否足够？

## 可向导师直接陈述的项目总结

我们没有把 HarnessIR-NB2 当作 GT，而是把它作为一种方法参照。项目已经建立任务自适应人工评价标准，并完成 624 个候选的相似度诊断和 quick-24 人工评价。人工结果显示，不同任务的方法表现差异明显。mix 中 r2d 有探索性优势，但 Haze、Low-Light 尚无合格臂，Rain、Snow 仍缺样本人工证据。四类客观相似度指标均未通过人工代理验证，因此不能根据与 HarnessIR-NB2 的差异直接判定质量。下一步需要决定是做完整人工评价、限定研究问题后的子集评价，还是采用保留不同修复风格的分层抽样。


## 证据入口

以下路径均相对于仓库根目录。

### 需求与 rubric

- 原评估规格：`docs/superpowers/specs/2026-11-30-all-in-one-restoration-eval-spec.md`
- 冻结 rubric：`docs/no_gt_validation/ALL_IN_ONE_RESTORATION_TASK_ADAPTIVE_RUBRIC_20261130.md`
- quick-24 设计：`docs/no_gt_validation/ALL_IN_ONE_RESTORATION_QUICK24_20261130.md`
- 当前交接：`docs/no_gt_validation/HANDOFF_20261130.md`
- 近似子集提案：`docs/superpowers/specs/2026-11-30-nb2-similar-subset-eval-design.md`

### 人工记录

- 8 例场景确认：`harnessir-h3-validation/runs/no_gt/NB2_REF_EVAL_20261130/scene_review_20261130/human_confirmation.json`
- 通过的 rubric 试评：`harnessir-h3-validation/runs/no_gt/ALL_IN_ONE_RUBRIC_TRIAL_20261130/trial_result_002.json`
- quick-24 不可变 ratings：`harnessir-h3-validation/runs/no_gt/TASK_ADAPTIVE_QUICK24_HUMAN_ANALYSIS_20261130/ratings_immutable.json`
- quick-24 完整报告：`harnessir-h3-validation/runs/no_gt/TASK_ADAPTIVE_QUICK24_HUMAN_ANALYSIS_20261130/report.md`
- quick-24 结构化分析：`harnessir-h3-validation/runs/no_gt/TASK_ADAPTIVE_QUICK24_HUMAN_ANALYSIS_20261130/analysis.json`

原始 quick-24 ratings 的 SHA-256 为 `f94fcc71762f00081ea1281610b705f93f5197a860cb7be527a8037b88855685`。正式 `analysis.json` 的 SHA-256 为 `8ab0dfc244f840bb988474ccfa6fda5f53614c5cf774a20361760129a2ae329a`。

### 客观诊断

- 240 主候选：`harnessir-h3-validation/runs/no_gt/NB2_SIMILARITY_DIAGNOSTIC_20261130/harnessir_nb2_similarity.json`
- 624 全 seed 候选：`harnessir-h3-validation/runs/no_gt/NB2_ALL_SEED_SIMILARITY_NR_DIAGNOSTIC_20261130/harnessir_nb2_all_seed_diagnostic.json`
- 人工与诊断连接：`harnessir-h3-validation/runs/no_gt/TASK_ADAPTIVE_QUICK24_HUMAN_ANALYSIS_20261130/diagnostic_join.json`

Ticket 08 输出的 SHA-256 为 `efd9d15b1c330603a64f94ba475a68a498ad4808a8e9db1ff518c524bff38938`。Ticket 09 输出的 SHA-256 为 `9d018b5f0de6d2c22da720852445ed00fec3b50d4c62829dfc67d428a9dbdce3`。

## 工程验证与当前限制

- 当前 tracked 回归测试为 **95 passed**。
- 旧 Gate1 重放保持一致，历史 tally SHA-256 为 `6cac8834df9012dc0c482dc3f6cc6ef369f1a8a4cc482417ece8e3923d2a8d1d`。
- 根测试仍有两个既有 sandbox 权限失败，原因是 `sandbox/claude` 为不可执行的 `100644` 模式。该问题与本评估规格无关。
- 不限制测试文件范围时，嵌套目录中未被 Git 跟踪的历史测试可能产生导入或收集错误。当前验证使用明确的 tracked 测试集合。
- 本轮用于试评和 quick-24 的 SSH 服务已经停止，正式 ratings 和报告已归档。
- 根目录保留用户提供的三份原始 JSON 下载文件，它们未被修改。正式分析使用独立目录中的不可变副本。
- 当前没有启动完整档、VLM、新 H3 或 B2 训练。

## 复跑入口

运行当前 tracked 回归测试：

```bash
# 在仓库根目录执行
files=$(git ls-files 'harnessir-h3-validation/tests/test_*.py')
python -m pytest -q -p no:cacheprovider tests/test_task_adaptive_rubric.py $files
```

重新生成 quick-24 分析时，必须使用新的输出目录，不能覆盖正式证据：

```bash
python harnessir-h3-validation/tools/analyze_task_adaptive_quick24.py \
  --ratings all_in_one_restoration_task_adaptive_quick24_ratings.json \
  --key harnessir-h3-validation/runs/no_gt/TASK_ADAPTIVE_QUICK24_KEY_20261130.json \
  --similarity harnessir-h3-validation/runs/no_gt/NB2_SIMILARITY_DIAGNOSTIC_20261130/harnessir_nb2_similarity.json \
  --all-seed harnessir-h3-validation/runs/no_gt/NB2_ALL_SEED_SIMILARITY_NR_DIAGNOSTIC_20261130/harnessir_nb2_all_seed_diagnostic.json \
  --out-dir harnessir-h3-validation/runs/no_gt/TASK_ADAPTIVE_QUICK24_HUMAN_ANALYSIS_REPLAY_20261130 \
  --expected-ratings-sha256 f94fcc71762f00081ea1281610b705f93f5197a860cb7be527a8037b88855685
```

