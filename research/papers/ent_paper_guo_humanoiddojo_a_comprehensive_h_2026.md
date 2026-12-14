---
$id: ent_paper_guo_humanoiddojo_a_comprehensive_h_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks'
  zh: 'HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks'
  ko: 'HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks'
summary:
  en: Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual
    skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity
    and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, we introduce
    HumanoidDojo, a ...
  zh: HumanoidDojo 是一个面向人形机器人全身协调与长时程任务的综合移动操作基准，由 Erxin Guo、Jiaxu Kang 等人提出。该基准包含四个评测设置：主基准含 40 个任务、覆盖三个难度等级与四个真实感仿真环境；另设灵巧操作、触觉反馈与真实世界任务三个扩展设置。作者还提供了分阶段的任务进度细粒度评测协议，并对代表性
    VLA、WAM 与智能体策略进行了系统基准测试。
  ko: Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual
    skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity
    and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, we introduce
    HumanoidDojo, a ...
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
- whole_body_coordination
- long_horizon_tasks
- dexterous_manipulation
- tactile_perception
- benchmark
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.11989);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.11989 HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination
    and Long-Horizon Tasks'
  url: https://arxiv.org/abs/2612.11989
  date: '2026-12-07'
  accessed_at: '2026-12-14'
---

## 概述

现有的人形机器人基准多聚焦于单项技能或其顺序组合，难以反映长时程全身协调的真实需求，手部灵巧性与触觉感知也长期缺乏覆盖。HumanoidDojo 针对这一空白，直接从实际工作流程出发设计任务，以保留任务间的固有依赖与物理约束。该基准由四个评测设置构成：HumanoidDojo-Main 在四个真实感仿真环境中提供 40 个任务，分为三个难度等级；HumanoidDojo-Dex 引入四个使用 20-DoF 手的全身灵巧操作任务；HumanoidDojo-Tac 在八个任务上考察触觉反馈的作用；HumanoidDojo-Real 则通过四个真实世界任务将评测延伸至仿真之外。除整体任务成功率外，作者还提出分阶段评估任务进度的细粒度评测协议，并对 VLA、WAM 与智能体策略建立基线，刻画现有方法的能力与局限。

## 核心内容

### 问题背景
人形机器人的移动与操作能力已有显著进展，但现有基准主要评估单项技能或技能的序列组合，忽略了长时程下的全身协调需求。与此同时，手部灵巧性与触觉感知作为人类操作的核心要素，在现有评测中代表性不足。

### 基准设计
HumanoidDojo 的任务直接依据实际工作流程设计，以保留其固有的依赖关系与物理约束。基准包含四个评测设置：

- **HumanoidDojo-Main**：包含 40 个任务，分为三个难度等级，分布在四个真实感仿真环境中，重点考察长时程执行与全身协调方面的多样化挑战。
- **HumanoidDojo-Dex**：引入四个全身灵巧操作任务，使用 20-DoF 手。
- **HumanoidDojo-Tac**：在八个任务上研究触觉反馈的作用。
- **HumanoidDojo-Real**：通过四个真实世界任务将评测扩展到仿真之外。

### 评测协议
除整体任务成功率外，作者提供了一套细粒度评测协议，对任务进度进行分阶段评估。

### 实验与结果
作者对代表性的 VLA、WAM 与智能体策略进行了系统基准测试，建立了基线，并刻画了现有方法的能力与局限。数据集与源代码已在项目网站公开。

## Overview

Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, we introduce HumanoidDojo, a comprehensive humanoid loco-manipulation benchmark with tasks designed directly from practical workflows to preserve their inherent dependencies and physical constraints. HumanoidDojo consists of four evaluation settings. HumanoidDojo-Main includes 40 tasks across three difficulty levels in four realistic simulated environments, with diverse challenges in long-horizon execution and whole-body coordination. To broaden the scope of evaluation, HumanoidDojo-Dex introduces four whole-body dexterous manipulation tasks using a 20-DoF hand, while HumanoidDojo-Tac investigates the role of tactile feedback across eight tasks. HumanoidDojo-Real further extends evaluation beyond simulation through four real-world tasks. Beyond overall task success, we provide a fine-grained evaluation protocol with stage-wise assessments of task progress. We systematically benchmark representative VLA, WAM and agentic policies, establishing baselines and characterizing the capabilities and limitations of existing approaches. The datasets and source code are publicly available on the project website.

## 参考
- https://arxiv.org/abs/2612.11989
