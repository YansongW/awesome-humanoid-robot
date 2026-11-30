---
$id: ent_paper_zhu_riding_the_wave_sim_to_real_hu_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain'
  zh: 'Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain'
  ko: 'Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain'
summary:
  en: 'Humanoid robots on deformable elastic terrains face a surface whose position and motion are coupled in space and time:
    deflection and rebound persist between contacts, and load at one foothold alters the support at others, so training must
    capture how each contact changes the support that follows. We present RIPPLE (Robust Interaction via Proprioceptive Policies
    on Large-deformation Elastic ...'
  zh: RIPPLE 是一个面向人形机器人在大形变弹性地形上控制的仿真到真实学习框架，由 Yinglei Zhu、Qin Li 等人提出。该框架将预张紧质量-弹簧网格 ElasticMembrane 与可形变接触集成进 MJLab，用于 GPU
    并行策略学习，并通过分阶段训练把刚性地面技能迁移到弹性地面上的平衡与跳跃任务。策略仅依赖本体感知，零样本部署于 MagicBot Z1 人形机器人，实现平衡、连续跳跃以及从刚性平台跳上蹦床。
  ko: 'Humanoid robots on deformable elastic terrains face a surface whose position and motion are coupled in space and time:
    deflection and rebound persist between contacts, and load at one foothold alters the support at others, so training must
    capture how each contact changes the support that follows. We present RIPPLE (Robust Interaction via Proprioceptive Policies
    on Large-deformation Elastic ...'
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
- sim_to_real
- humanoid_control
- elastic_terrain
- proprioceptive_policy
- deformable_contact
- loco_manipulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.34569);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.34569 Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain'
  url: https://arxiv.org/abs/2611.34569
  date: '2026-11-25'
  accessed_at: '2026-11-30'
---

## 概述

该工作关注人形机器人在可形变弹性地面上控制时面临的空间与时间耦合难题：形变与回弹在两次接触之间持续存在，且某一落脚点的负载会改变其他支撑点的状态，因此训练必须刻画每次接触如何影响后续支撑。为此作者提出 RIPPLE 仿真到真实学习框架，核心是 ElasticMembrane——一种预张紧的质量-弹簧网格，用于建模空间耦合的形变、能量存储与回弹，并与可形变接触一同集成到 MJLab 中以支持 GPU 并行策略学习。训练采用分阶段方式，将刚性地面技能迁移至弹性地形上的平衡与跳跃，且仅使用本体感知，不依赖视觉或力传感。策略以零样本方式部署在 MagicBot Z1 上，完成平衡、连续跳跃和从刚性平台进入蹦床等动作。仿真中该方法在多种弹性支撑与扰动条件下保持较高站立成功率，并展现出对刚度、床面尺寸等参数的容忍度。

## 核心内容

### 问题背景
人形机器人在可形变弹性地形上行走时，地表的位置与运动在空间和时间上相互耦合：形变与回弹会在接触间隙持续存在，一个落脚点的负载还会改变其他落脚点的支撑状态。因此训练过程必须捕捉“每次接触如何改变随后的支撑”这一动态关系，而刚性地面或单纯接触柔顺性训练难以有效迁移到此类地形。

### 方法
- **RIPPLE 框架**：全称 Robust Interaction via Proprioceptive Policies on Large-deformation Elastic terrain，是一个面向大形变弹性地形的人形机器人仿真到真实学习框架。
- **ElasticMembrane**：预张紧的质量-弹簧网格模型，用于刻画空间耦合的形变、能量存储与回弹。
- **仿真集成**：将 ElasticMembrane 与可形变接触集成进 MJLab，以支持 GPU 并行策略学习。
- **分阶段训练**：先把刚性地面技能迁移到弹性地形上的平衡与跳跃任务；策略仅使用本体感知，不使用视觉或力传感。

### 实验设置
- 仿真中在 ElasticMembrane、IndependentSprings 与 BouncyPlate 三种支撑条件下评估，扰动速度为 0.3 m/s，结果取三个随机种子的均值。
- 对比基线包括刚性地面训练与接触柔顺性训练。
- 真实部署平台为 MagicBot Z1 人形机器人，采用零样本部署。

### 关键结果
- 在 0.3 m/s 扰动下，ElasticMembrane 训练在三种支撑条件上的站立成功率至少为 98.7%（三个种子均值）；而刚性地面或接触柔顺性训练迁移到前两种支撑时表现较差。
- 单一固定策略可容忍训练值 0.35 至 2.8 倍的刚度、最宽 7 m 的床面，以及另外七种仿真支撑场景，说明迁移无需针对蹦床刚度进行标定。
- 零样本部署使 MagicBot Z1 能够平衡、连续跳跃，并从刚性平台进入蹦床。

### 结论
RIPPLE 通过显式建模弹性地形的空间耦合形变与回弹，并结合分阶段训练与纯本体感知策略，实现了人形机器人在大形变弹性地形上的零样本仿真到真实迁移，且对刚度与支撑尺寸具有较强鲁棒性。作者计划近期开源代码，项目页面提供交互式浏览器演示、视频与场景配置。

## Overview

Humanoid robots on deformable elastic terrains face a surface whose position and motion are coupled in space and time: deflection and rebound persist between contacts, and load at one foothold alters the support at others, so training must capture how each contact changes the support that follows. We present RIPPLE (Robust Interaction via Proprioceptive Policies on Large-deformation Elastic terrain), a simulation-to-real learning framework for humanoid control on such terrains. RIPPLE integrates ElasticMembrane, a pretensioned mass-spring mesh that models spatially coupled deflection, energy storage, and rebound, together with deformable contact into MJLab for GPU-parallel policy learning. Staged training then transfers rigid-ground skills to balance and jumping on these terrains using only proprioception, without vision or force sensing. Deployed zero-shot, the policies enable a MagicBot Z1 humanoid to balance, jump consecutively, and enter a trampoline from a rigid platform. In simulation, ElasticMembrane training holds standing success of at least 98.7% (mean over three seeds) on ElasticMembrane, IndependentSprings, and BouncyPlate under 0.3 m/s perturbations, whereas rigid-ground or contact-compliance training transfers poorly to the first two. A fixed policy tolerates stiffness from 0.35 to 2.8 times the training value, beds up to 7 m wide, and seven further simulated support scenarios, so transfer needs no calibration to the trampoline's stiffness. We plan to release the code soon. The interactive browser demo, videos, and scene configurations are available on the project page: https://fly-pigTH.github.io/wave_rider/

## 参考
- https://arxiv.org/abs/2611.34569
