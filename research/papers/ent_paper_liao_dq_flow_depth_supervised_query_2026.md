---
$id: ent_paper_liao_dq_flow_depth_supervised_query_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation'
  zh: 'DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation'
  ko: 'DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation'
summary:
  en: Humanoid loco-manipulation requires a robot to coordinate object manipulation with whole-body motions, which continuously
    change the viewpoint and body configuration, making it challenging for visuomotor policies to maintain reliable execution.
    To address these challenges, we present an integrated framework that couples a hybrid whole-body execution interface with
    \textbf{DQ-Flow}, a ...
  zh: DQ-Flow 是一个面向人形机器人全身移动操作（loco-manipulation）的深度监督视觉运动策略，由 Xinyi Liao、Yibo Wang、Hongyi Chen 等作者提出。该方法将可学习的深度查询与动作查询在共享的
    RGB-本体感受时空表征上交互，并借助辅助深度监督让查询特征捕获几何信息，再通过残差适配器为 flow-matching U-Net 提供条件。系统与混合全身执行接口耦合，在 27-DoF 人形机器人上于四个真实任务中取得 61/80（76.25%）严格成功率，高于基线
    FM U-Net（Base）的 36/80（45.00%）。
  ko: Humanoid loco-manipulation requires a robot to coordinate object manipulation with whole-body motions, which continuously
    change the viewpoint and body configuration, making it challenging for visuomotor policies to maintain reliable execution.
    To address these challenges, we present an integrated framework that couples a hybrid whole-body execution interface with
    \textbf{DQ-Flow}, a ...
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
- visuomotor_policy
- flow_matching
- depth_supervision
- whole_body_control
- query_conditioning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.01427);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.01427 DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation'
  url: https://arxiv.org/abs/2612.01427
  date: '2026-12-01'
  accessed_at: '2026-12-07'
---

## 概述

人形机器人执行移动操作时，操作动作与全身运动相互耦合，视角与身体构型不断变化，使视觉运动策略难以稳定执行。为此作者提出一套集成框架，将混合全身执行接口与 DQ-Flow 参考生成策略相结合：执行接口用 RL 跟踪根节点与膝/踝参考，并直接下发腰部-手臂与夹爪指令，在异步重规划过程中同步各控制通路。DQ-Flow 从 RGB 观测与本体感受预测该接口所需的参考，训练时让可学习的深度查询与动作查询在共享时空表征上交互，并以辅助深度监督促使查询特征携带几何信息，最终经残差适配器为 flow-matching U-Net 提供条件。部署阶段仅需单个头戴 RGB 流与本体感受，深度仅用于训练。在 27-DoF 人形机器人的四个真实移动操作任务上，每任务用 100 条示范训练专用策略，DQ-Flow 取得 61/80 严格成功，优于同控制与执行设置下 FM U-Net（Base）的 36/80，匹配的 2×2 消融显示深度监督与查询条件化具有互补收益。

## 核心内容

### 问题背景
人形机器人移动操作要求把物体操作与全身运动协调起来，而全身运动会持续改变相机视角与身体构型，给视觉运动策略的可靠执行带来困难。作者据此提出一个集成框架，把混合全身执行接口与用于参考生成的视觉运动策略 DQ-Flow 耦合在一起。

### 方法
- **混合全身执行接口**：结合基于 RL 的根节点与膝/踝参考跟踪，以及直接的腰部-手臂与夹爪指令；在异步重规划过程中同步这些控制通路。
- **DQ-Flow 策略**：从 RGB 观测与本体感受预测上述接口所需的参考。
- **训练机制**：可学习的深度查询与动作查询在共享的 RGB-本体感受时空表征上交互；辅助深度监督促使查询特征捕获对动作生成有用的几何信息；所得查询表征通过残差适配器为 flow-matching U-Net 提供条件。
- **部署**：深度仅在训练阶段使用，部署时只需单个头戴 RGB 流与本体感受。

### 实验设置
在 27-DoF 人形机器人上评估完整系统，覆盖四个真实世界移动操作任务，每个任务用 100 条示范训练任务专用策略。

### 关键结果
- DQ-Flow 取得 61/80 严格成功（76.25%）。
- 在相同控制与执行设置下，FM U-Net（Base）为 36/80（45.00%）。
- 匹配的 2×2 消融显示深度监督与查询条件化带来互补收益，二者组合整体表现最佳。

### 结论
实验表明，在所评估的真实人形机器人移动操作任务中，系统能够在异步重规划下实现可靠的全身执行。

## Overview

Humanoid loco-manipulation requires a robot to coordinate object manipulation with whole-body motions, which continuously change the viewpoint and body configuration, making it challenging for visuomotor policies to maintain reliable execution. To address these challenges, we present an integrated framework that couples a hybrid whole-body execution interface with \textbf{DQ-Flow}, a depth-supervised visuomotor policy for reference generation. The execution interface combines RL-based tracking of root and knee/ankle references with direct waist-arm and gripper commands, and synchronizes these control paths during asynchronous replanning. DQ-Flow predicts references for this interface from RGB observations and proprioception. During training, learnable depth and action queries interact over a shared RGB-proprioceptive spatiotemporal representation, while auxiliary depth supervision encourages query features to capture geometric information useful for action generation. The resulting query representation conditions a flow-matching U-Net through a residual adapter. Depth is only used for training, and we just need a single head-mounted RGB stream and proprioception at deployment. We evaluate the full system on four real-world loco-manipulation tasks using a 27-DoF humanoid, with task-specific policies trained from 100 demonstrations per task. DQ-Flow achieves 61/80 strict successes (76.25\%), compared to 36/80 (45.00\%) for FM U-Net (Base) under the same control and execution settings. A matched $2\times2$ ablation shows complementary benefits from depth supervision and query conditioning, with their combination achieving the best overall performance. Experiments demonstrate reliable whole-body execution under asynchronous replanning across the evaluated real-world humanoid loco-manipulation tasks.

## 参考
- https://arxiv.org/abs/2612.01427
