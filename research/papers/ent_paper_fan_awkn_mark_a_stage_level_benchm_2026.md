---
$id: ent_paper_fan_awkn_mark_a_stage_level_benchm_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation'
  zh: 'AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation'
  ko: 'AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation'
summary:
  en: Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy
    improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates
    obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark
    for whole-body loco-manipulation on the ...
  zh: AWKN-Mark 是首个面向 EngineAI T800 Pro 全身移动操作（loco-manipulation）的诊断式仿真基准，由 Haoyin Fan、Yifan Zhang 等人提出。该基准包含 18 个任务、62 个评分阶段和
    1,800 条遥操作演示，可在不中断任务执行的情况下按物理完成标准自动推进指令，实现细粒度评估。作者在 4,320 次仿真试验中评测了六种方法，并通过真实世界测量校准仿真器，对 Awaken-HI 与 GR00T N1.7 进行了零样本
    real-to-sim 验证。
  ko: Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy
    improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates
    obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark
    for whole-body loco-manipulation on the ...
domains:
- 07_ai_models_algorithms
layers:
- intelligence
functional_roles:
- knowledge
- intelligence
theoretical_depth:
- system
tags:
- humanoid_loco_manipulation
- benchmark
- stage_level_evaluation
- real_to_sim
- teleoperation
- whole_body_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.41209);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.41209 AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation'
  url: https://arxiv.org/abs/2612.41209
  date: '2026-12-24'
  accessed_at: '2026-12-28'
- id: src_002
  type: website
  title: Project page
  url: https://engineai-robotics.github.io/Awaken/
  accessed_at: '2026-12-28'
---

## 概述

人形机器人在长时程任务中需要协同移动、平衡与物体操作，而仅看整任务成功率往往掩盖了策略之间的能力差异。AWKN-Mark 针对 EngineAI T800 Pro 构建了阶段级诊断仿真基准，覆盖 18 个任务、62 个评分阶段与 1,800 条遥操作演示，其评估器在机器人满足阶段完成的物理判据时自动切换到下一条指令，从而在不打断任务流程的前提下获得细粒度评分。作者用六种方法完成了 4,320 次仿真试验，发现在 61 组整任务成功率相同的两两比较中有 48 组可通过平均阶段得分区分出方法推进程度的差异；在初始条件偏移下，六种方法在抓取调整与物体放置上的完成率下降幅度均大于接近与对齐阶段。此外，作者用真实世界测量校准仿真器，并对 Awaken-HI 和 GR00T N1.7 开展零样本 real-to-sim 评估，仿真在全部四个任务上保持了二者的真实世界排序，Awaken-HI 的仿真得分与真实得分在每个任务上的差距均在 10 个百分点以内。

## 核心内容

### 问题背景
人形机器人需要在长时程任务中持续协调移动、平衡与物体操作。现有仿真基准多以整任务成功率作为主要指标，难以揭示策略在任务推进过程中的能力差异，也难以反映策略在真实机器人上的相对表现。作者因此提出一个阶段级（stage-level）的诊断式仿真基准，用于指导策略改进与筛选。

### 基准构成
- 平台：EngineAI T800 Pro
- 规模：18 个任务、62 个评分阶段、1,800 条遥操作演示
- 评估机制：当机器人满足阶段完成的物理判据时，评估器自动推进到下一条指令，从而在不中断任务执行的情况下实现细粒度评估

### 实验设置与关键结果
- 作者在 4,320 次仿真试验中评测了六种方法。
- 在 61 组整任务成功率相同的两两比较中，有 48 组的平均阶段得分揭示出方法在任务推进程度上的差异。
- 在初始条件偏移的情况下，六种方法在抓取调整（grasp adjustment）与物体放置（object placement）上的完成率下降幅度均大于接近（approach）与对齐（alignment）阶段。

### Real-to-Sim 验证
- 作者使用真实世界测量对仿真器进行校准。
- 对 Awaken-HI 与 GR00T N1.7 开展零样本 real-to-sim 评估，仿真在全部四个任务上保持了二者在真实世界中的排序。
- 对 Awaken-HI 而言，每个任务上的仿真得分与真实世界得分的差距均在 10 个百分点以内。

### 结论
AWKN-Mark 支持大规模评估人形机器人移动操作能力，可定位需要改进的具体技能，并用于真实部署前的策略筛选。

## Overview

Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark for whole-body loco-manipulation on the EngineAI T800 Pro. It comprises 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations. The evaluator automatically advances to the next instruction when the robot meets the physical criteria for stage completion, enabling fine-grained evaluation without interrupting task execution. We evaluated six methods in 4,320 simulation trials. In 48 of 61 pairwise comparisons with identical whole-task success rates, mean stage scores revealed differences in how far the methods progressed. Under shifted initial conditions, all six methods showed larger drops in completion rates for grasp adjustment and object placement than for approach and alignment. We calibrated the simulator against real-world measurements and conducted a zero-shot real-to-sim evaluation of Awaken-HI and GR00T N1.7. Simulation preserved their real-world ranking on all four tasks. For Awaken-HI, simulated scores were within 10 percentage points of real-world scores on every task. AWKN-Mark enables researchers to evaluate humanoid loco-manipulation at scale, identify which skills need improvement, and screen policies for real-world deployment.

## 参考
- https://arxiv.org/abs/2612.41209
- https://engineai-robotics.github.io/Awaken/
