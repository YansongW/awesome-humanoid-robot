---
$id: ent_paper_xue_a_cross_embodiment_agent_for_h_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: A Cross-Embodiment Agent for Humanoid Loco-Manipulation
  zh: A Cross-Embodiment Agent for Humanoid Loco-Manipulation
  ko: A Cross-Embodiment Agent for Humanoid Loco-Manipulation
summary:
  en: We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots.
    Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across
    10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action
    policy. We used benchmark task ...
  zh: 该研究由 Jun Xue 与 Wei Zhang 完成，探讨单一智能体如何在仿真双足人形机器人与轮式机器人上协调移动与操作。智能体基于机载观测，由 GPT-6.3 Astra 直接下达指令或编写响应传感器反馈的程序。在 10 个仿真基准上，该智能体在
    145 项任务中通过 72 项（49.66%），每项任务仅用一个随机种子，且未使用视觉-语言-动作策略。
  ko: We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots.
    Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across
    10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action
    policy. We used benchmark task ...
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
- cross_embodiment
- agent
- simulation_benchmark
- tool_calling
- whole_body_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.35138);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.35138 A Cross-Embodiment Agent for Humanoid Loco-Manipulation
  url: https://arxiv.org/abs/2612.35138
  date: '2026-12-21'
  accessed_at: '2026-12-28'
---

## 概述

本文关注跨具身形态下的移动-操作协调问题，研究对象包括仿真双足人形机器人和轮式机器人。方法上，智能体接收机载观测后，由 GPT-6.3 Astra 直接发出命令，或生成能够根据传感器反馈作出响应的程序。评测覆盖 10 个仿真基准，共 145 项任务，每项任务使用单个随机种子，且不依赖视觉-语言-动作策略，最终通过 72 项，通过率为 49.66%。作者还分析了工具调用构成与执行记录，发现程序占工具调用的 96.0%，并在 5,315 条动作回执中观察到成功与失败回合均存在与预期效果相矛盾的证据。此外，在不使用程序和任务技能的独立 LocoMan 研究中，模型配合平衡控制器在 6 次试验中通过 3 次。

## 核心内容

### 问题背景
研究目标是让单一智能体在仿真双足人形机器人和轮式机器人上同时协调移动与操作。智能体仅依据机载观测工作，由 GPT-6.3 Astra 直接下达命令，或编写能够响应传感器反馈的程序。

### 方法
- 智能体接收机载观测，输出直接命令或可执行程序。
- 程序用于响应传感器反馈，而非依赖视觉-语言-动作策略。
- 评测使用基准自带的任务谓词，但采用本地预算与终止规则，这些规则与已发表协议不同。

### 实验设置
- 覆盖 10 个仿真基准，共 145 项任务。
- 每项任务仅使用一个随机种子。
- 未使用视觉-语言-动作策略。
- 另设独立的 LocoMan 研究，不使用程序和任务技能，配合平衡控制器进行 6 次试验。

### 关键结果
- 在 145 项任务中通过 72 项，通过率为 49.66%。
- 程序占工具调用的 96.0%。
- 在 5,315 条动作回执中，30 个成功回合存在与至少一项预期效果相矛盾的证据；另有 52 个失败回合包含已验证的效果。
- 在独立的 LocoMan 研究中，模型在 6 次试验中通过 3 次。

### 结论
作者通过对比成功搬运与失败抓取，考察接触时机、视觉反馈与全身支撑在何时起作用。结果表明，单一智能体可在跨具身形态的移动-操作任务中取得一定成功率，但成功与失败回合中均存在与预期效果不一致的执行证据，说明执行层面的效果验证仍需关注。

## Overview

We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. We used benchmark task predicates under local budgets and termination rules that differ from published protocols. Programs accounted for 96.0% of tool calls. In 5,315 action receipts, we found evidence contradicting at least one expected effect in 30 successful episodes. Conversely, 52 unsuccessful episodes included a verified effect. In a separate LocoMan study without programs or task skills, the model passed 3 of 6 trials with a balance controller. We compare successful transport with failed grasps to examine when contact timing, visual feedback and whole-body support matter.

## 参考
- https://arxiv.org/abs/2612.35138
