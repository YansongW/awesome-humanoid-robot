---
$id: ent_paper_liu_agenthoi_a_promptable_agentic_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction'
  zh: 'AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction'
  ko: 'AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction'
summary:
  en: Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring
    new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation
    that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse. The BFM
    exploits forward-backward ...
  zh: AgentHOI 是一个面向人形机器人移动操作（loco-manipulation）的智能体框架，由 Yufei Liu、Xieyuanli Chen 等研究者提出。该框架将交互行为基础模型（BFM）与负责技能获取与复用的智能体相结合，BFM
    借助前向-后向表示与无监督强化学习，把身体与物体状态嵌入共享潜空间，并仅凭本体感知与物体位姿响应奖励、目标与运动提示。在多阶段任务中，智能体将测得的潜行为与新生成的奖励提示组合成状态反馈程序，依据试验结果改进程序，并在通过预设完成标准后将其加入持久技能库。
  ko: Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring
    new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation
    that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse. The BFM
    exploits forward-backward ...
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
- humanoid_locomotion
- loco_manipulation
- behavior_foundation_model
- skill_acquisition
- unsupervised_reinforcement_learning
- agentic_framework
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.07435);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.07435 AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction'
  url: https://arxiv.org/abs/2612.07435
  date: '2026-12-04'
  accessed_at: '2026-12-07'
---

## 概述

AgentHOI 针对人形机器人在通用场景中需要处理预定义技能之外交互的问题，提出无需重新训练底层控制器即可获得新技能的思路。其核心是一个交互行为基础模型（BFM），利用前向-后向表示与无监督强化学习构建身体与物体状态的共享潜空间，使策略能够依据奖励、目标和运动提示行动，输入仅为本体感知与物体位姿。在此之上，一个智能体负责多阶段任务：它把测得的潜行为与新生成的奖励提示组合为状态反馈程序，根据试验结果迭代改进，并在满足设计好的完成标准后存入持久技能库。仿真中该方法在搬箱、搬运、推动和踢击任务上优于四个近期交互控制器；在四个没有预定义可调用技能的任务上取得 79.0% 的留出成功率，而分阶段奖励程序为 69.9%。真机演示进一步展示了货架放置、长程箱体运输、无物体舞蹈、目标变化适应以及从跌倒、抓取失败和人为干扰中恢复等能力。

## 核心内容

### 问题背景
通用用途的人形机器人必须应对超出其预定义技能的交互任务，而获取新技能不应以重新训练控制器为代价。AgentHOI 即围绕这一目标设计，将技能获取与复用交给上层智能体，底层控制器保持不变。

### 方法
- **交互行为基础模型（BFM）**：利用前向-后向表示与无监督强化学习，将身体状态与物体状态嵌入同一共享潜空间。
- **提示式策略**：策略仅依赖本体感知与物体位姿，即可响应奖励提示、目标提示与运动提示。
- **智能体层**：面向多阶段任务，智能体把测得的潜行为与新生成的奖励提示组合，构建状态反馈程序；根据试验结果改进这些程序，并在其通过设计好的完成标准后加入持久技能库，实现技能的复用。

### 实验设置
- **仿真**：在搬箱（box pickup）、搬运（carrying）、推动（pushing）和踢击（kicking）任务上与四个近期交互控制器进行比较。
- **无预定义技能任务**：在四个没有预定义可调用技能的任务上评估留出成功率。
- **真机**：在人形机器人上进行演示验证。

### 关键结果
- 仿真中，AgentHOI 在上述四类交互任务上优于四个近期交互控制器。
- 在四个无预定义可调用技能的任务上，AgentHOI 取得 79.0% 的留出成功率，分阶段奖励程序为 69.9%。
- 真机演示展示了：利用已获取技能完成货架放置、长程箱体运输、无物体舞蹈、对变化目标的适应，以及从跌倒、抓取失败和人为干扰中恢复。

### 结论
结果表明，AgentHOI 能够在不更新底层控制器的情况下支持新技能的获取与复用。

## Overview

Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse. The BFM exploits forward-backward representations and unsupervised reinforcement learning to embed body and object states in a shared latent space. Its policy follows reward, goal, and motion prompts using only proprioception and object pose. For multi-stage tasks, the agent combines measured latent behaviors with newly generated reward prompts to build state-feedback programs. It improves these programs based on trial outcomes and adds them to a persistent skill library when they pass designed completion criteria. In simulation, AgentHOI outperforms four recent interaction controllers on box pickup, carrying, pushing and kicking. Across four tasks without predefined callable skills, AgentHOI achieves 79.0% held-out success, against 69.9% for staged reward programs. Real-world demonstrations on a humanoid further show shelf placement with acquired skills, long-horizon box transport, object-free dancing, adaptation to changing goals, and recovery from falls, failed grasps, and human interference. These results indicate that AgentHOI can support the acquisition and reuse of new skills without updating the underlying controller. Project page: https://agenthoi.github.io/

## 参考
- https://arxiv.org/abs/2612.07435
