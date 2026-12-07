---
$id: ent_paper_fan_am_tec_action_relevant_multimo_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models'
  zh: 'AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models'
  ko: 'AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models'
summary:
  en: 'Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting
    them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform
    multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce
    performance. These results suggest ...'
  zh: AM-TEC 是一种面向视觉-语言-动作（VLA）模型的混合专家框架，由 Shichao Fan、Kun Wu 等人提出。该方法通过 Expert-Choice Token Router 为部分 token 分配额外专家处理，并引入
    Temporal Motion-Saliency Guidance 引导路由关注运动显著 token。在长程与视触觉仿真基准及人形机器人真实任务上，AM-TEC 优于基线方法，并在接触丰富操作中更有效地利用触觉感知。
  ko: 'Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting
    them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform
    multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce
    performance. These results suggest ...'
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
- vision_language_action
- mixture_of_experts
- token_routing
- tactile_sensing
- humanoid_manipulation
- multimodal_fusion
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.07450);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.07450 AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models'
  url: https://arxiv.org/abs/2612.07450
  date: '2026-12-04'
  accessed_at: '2026-12-07'
---

## 概述

VLA 模型具备通用机器人操作能力，但适配下游感知配置时并非输入越丰富越好：单视角观测有时优于多视角融合，引入预训练中稀缺或缺失的触觉模态反而可能降低性能。作者据此指出，对所有感知 token 统一处理可能并非最优，因为不同任务阶段 token 与动作生成的相关性不同。为此提出 AM-TEC，一种混合专家框架：常开的 Shared Expert 处理完整多模态序列，Expert-Choice Token Router 选取部分 token 交由额外专家处理，并用 Temporal Motion-Saliency Guidance 以时序运动信息引导路由。实验覆盖长程与视触觉仿真基准以及人形机器人真实任务，结果显示操作性能优于基线，且在接触丰富操作中更有效地利用了触觉感知。

## 核心内容

### 问题背景

VLA 模型为机器人操作提供通用能力，但将其适配到下游感知配置时，更丰富的输入并不必然带来收益。摘要指出两类现象：单视角观测可能优于多视角融合；引入预训练阶段稀缺或缺失的模态（如触觉感知）可能降低性能。作者由此推断，对所有感知 token 统一处理可能是次优的，因为各 token 与动作生成的相关性会随任务阶段变化。

### 方法

- **整体框架**：AM-TEC（Action-Relevant Multimodal Token Routing via Expert Choice），一种混合专家（mixture-of-experts）框架。
- **Shared Expert**：常开（always-on），处理完整的多模态序列。
- **Expert-Choice Token Router（ECTR）**：选取一部分 token 交由额外专家处理，而非让所有 token 均等地经过全部专家。
- **Temporal Motion-Saliency Guidance**：利用时序运动信息引导 ECTR 偏向运动显著的 token。

### 实验设置

摘要提及三类评测场景：长程仿真基准、视触觉（visuo-tactile）仿真基准，以及基于人形机器人的真实世界任务。

### 关键结果

- 在上述基准与真实任务上，AM-TEC 的操作性能优于基线方法。
- 在接触丰富（contact-rich）操作中，AM-TEC 对触觉感知的利用更为有效。

### 结论

针对多模态 token 与动作生成相关性随任务阶段变化的问题，AM-TEC 通过专家选择式 token 路由与时序运动显著性引导实现按需处理，在仿真与真实人形机器人任务上验证了操作性能提升与触觉感知的更有效利用。

## Overview

Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce performance. These results suggest that uniformly processing all sensory tokens may be suboptimal because their relevance to action generation varies across task stages. To address this issue, we propose \ourmethod (\textbf{A}ction-Relevant \textbf{M}ultimodal \textbf{T}oken Routing via \textbf{E}xpert \textbf{C}hoice), a mixture-of-experts framework in which an always-on Shared Expert processes the complete multimodal sequence and an \emph{Expert-Choice Token Router} selects a subset of tokens for additional expert processing. We further introduce \emph{Temporal Motion-Saliency Guidance}, which uses temporal motion information to guide ECTR toward motion-salient tokens. % experiments result Experiments on long-horizon and visuo-tactile simulation benchmarks, as well as real-world tasks with a humanoid robot, show that \ourmethod improves manipulation performance over baseline methods and makes more effective use of tactile sensing in contact-rich manipulation.

## 参考
- https://arxiv.org/abs/2612.07450
