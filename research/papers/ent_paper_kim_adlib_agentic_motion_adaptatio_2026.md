---
$id: ent_paper_kim_adlib_agentic_motion_adaptatio_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors'
  zh: 'ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors'
  ko: 'ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors'
summary:
  en: 'A humanoid working among people must adjust its motion as the scene changes and reconsider what to do only when adjustment
    fails. Language models reason slowly, so agentic robot policies either follow a program written in advance or consult
    the model at every step. Neither decides when to reason: whether a change requires a new decision or only an adjustment
    of the running motion. We present ...'
  zh: ADLIB 是一套面向人形机器人移动操作（loco-manipulation）的按需推理系统，由 Wontaek Kim、Daesol Cho、Jeongeun Park、Minjung Kim、Chan Lee、Jennifer
    G. Kim、Sehoon Ha 提出。系统将“做什么”与“怎么做、何时重新决策”分离：语言智能体（LA）从动作库中选择动作，快速决策模型（DM，一种非生成式视觉语言模型）负责编辑动作以适配场景，并仅在无法适配时才请求 LA 重新思考。在
    15 个含移动目标、多步策略与快速动态的仿真任务中，ADLIB 成功率达 80.7%，而两个近期智能体策略最高仅 36.7%。
  ko: 'A humanoid working among people must adjust its motion as the scene changes and reconsider what to do only when adjustment
    fails. Language models reason slowly, so agentic robot policies either follow a program written in advance or consult
    the model at every step. Neither decides when to reason: whether a change requires a new decision or only an adjustment
    of the running motion. We present ...'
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
- agentic_robot_policy
- on_demand_reasoning
- vision_language_model
- motion_adaptation
- rgb_d_perception
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.05833);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.05833 ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors'
  url: https://arxiv.org/abs/2612.05833
  date: '2026-12-03'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://dnjsxor999.github.io/Agentic-Motion-Adaptation/
  accessed_at: '2026-12-07'
---

## 概述

人形机器人在人群中工作时，需要随场景变化调整动作，并且只有在调整失败时才重新考虑该做什么。语言模型推理速度慢，因此现有智能体机器人策略要么预先写好程序，要么每一步都查询模型，二者都没有解决“何时需要推理”的问题。ADLIB 提出按需推理：语言智能体（LA）从动作库中决定“做什么”，非生成式视觉语言模型构成的快速决策模型（DM）决定“怎么做、何时做”，它编辑动作以适配场景、在场景变化时静默重编辑，并在无适配方案时请求 LA 重新思考。系统仅需机载 RGB-D 感知，无需任务特定训练。仿真中 15 个任务的成功率为 80.7%，消融显示静默重编辑贡献了大部分优势，而当真无编辑可行时重新思考仍然必要；在真实人形机器人上，ADLIB 完成了从摆动绳子上抓取香蕉、爬入桌下取玩具、以及将瓶子放到人手持有的盘子上等任务。

## 核心内容

### 问题背景
人形机器人在人类环境中作业时，场景会不断变化，机器人需要随之调整动作；只有当调整无法奏效时，才应重新考虑任务决策。语言模型推理较慢，已有智能体机器人策略因此走向两个极端：或遵循预先编写的程序，或在每一步都咨询模型。二者都未解决关键问题——判断一次场景变化究竟需要新的决策，还是仅需对正在执行的动作做调整。

### 方法
ADLIB 将决策拆分为两个层次：
- **语言智能体（LA）**：负责“做什么”，从动作库中选择一个动作。
- **快速决策模型（DM）**：一种非生成式视觉语言模型，负责“怎么做、何时做”。它对所选动作进行编辑以适配当前场景，在场景变化时静默地重新编辑，并且只有在不存在可行适配时，才请求 LA 重新思考。

系统仅依赖机载 RGB-D 感知，不需要任务特定的训练。

### 实验设置
在仿真中构建了 15 个任务，涵盖移动目标、多步策略与快速动态等情形，并与两个近期智能体策略进行对比。此外还进行了消融实验，并在真实人形机器人上开展验证。

### 关键结果
- 在 15 个仿真任务中，ADLIB 的成功率为 80.7%，两个近期智能体策略最高仅 36.7%。
- 消融实验表明，静默重编辑贡献了上述优势的大部分；当没有任何编辑可行时，重新思考仍然是必需的。
- 在真实人形机器人上，ADLIB 完成了三项任务：从摆动的绳子上抓取香蕉、爬入桌下取回玩具、将瓶子放到人伸出的盘子上。

### 结论
将“做什么”与“怎么做、何时重新决策”分离，并按需触发语言模型推理，可在不依赖任务特定训练、仅用机载 RGB-D 感知的条件下显著提升人形机器人移动操作在动态场景中的成功率。

## Overview

A humanoid working among people must adjust its motion as the scene changes and reconsider what to do only when adjustment fails. Language models reason slowly, so agentic robot policies either follow a program written in advance or consult the model at every step. Neither decides when to reason: whether a change requires a new decision or only an adjustment of the running motion. We present ADLIB, a humanoid loco-manipulation system with on-demand reasoning. A language agent (LA) decides what by choosing a motion from a library. A fast decision model (DM), a non-generative vision-language model, decides how and when: it edits the motion to fit the scene, silently re-edits it as the scene changes, and asks the LA to rethink only when no fit remains. ADLIB needs only onboard RGB-D perception and no task-specific training. On 15 simulated tasks with moving targets, multi-step strategies, and fast dynamics, ADLIB succeeds in 80.7% of the episodes, whereas two recent agentic policies reach at most 36.7%. Ablations show that silent re-editing accounts for most of this advantage and that rethinking is still required when no edit suffices. On a real humanoid, ADLIB snatches a banana off a swinging string, crawls under a table to fetch a toy, and sets a bottle on a plate that a person holds out.

## 参考
- https://arxiv.org/abs/2612.05833
- https://dnjsxor999.github.io/Agentic-Motion-Adaptation/
