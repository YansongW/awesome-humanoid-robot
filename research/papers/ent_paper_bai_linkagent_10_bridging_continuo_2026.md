---
$id: ent_paper_bai_linkagent_10_bridging_continuo_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution'
  zh: 'LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution'
  ko: 'LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution'
summary:
  en: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across
    interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions
    often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking
    step dependencies, adapting ...
  zh: LinkAgent 1.0 是一个具身多智能体框架，旨在打通连续人机交互与长时程具身任务执行之间的闭环。该框架由 Omni Agent 负责跨用户、话题与任务的关联追踪，Task Agent 则以分层任务图组织长时程执行。在 FDB
    v3 语音交互基准上取得 79.12% 的成绩，并在 TARSphere-Bench 长时程具身任务中超越 Codex、OpenClaw 与 PhyAgentOS 等基线，同时在 AgiBot A3 Ultra 人形机器人上完成了酒店接待与导览场景的实机部署。
  ko: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across
    interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions
    often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking
    step dependencies, adapting ...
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
- embodied_multi_agent
- human_robot_interaction
- long_horizon_task
- hierarchical_task_graph
- voice_interaction
- humanoid_robot
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.22771);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.22771 LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution'
  url: https://arxiv.org/abs/2612.22771
  date: '2026-12-14'
  accessed_at: '2026-12-21'
---

## 概述

随着机器人在真实服务场景中规模化部署，系统需要同时应对多用户交错话题带来的需求归属问题，以及依赖环境反馈的长时程任务执行问题。说话人切换与打断容易导致需求被错误归属、未完成话题丢失，而长时程执行则要求追踪步骤依赖、适应任务中途变化并验证目标是否达成。LinkAgent 1.0 通过 Omni Agent 与 Task Agent 的分工协作来弥合这一鸿沟：前者追踪用户、话题与任务之间的关联，完成多用户需求归属、中断话题恢复与后续输入路由；后者将长时程执行组织为分层任务图，依据视觉观测、任务记忆与目标验证动态重规划，并将执行反馈回传以引导后续对话。该框架在语音交互、语音服务任务与长时程具身任务三类评测中均取得领先结果，并在 AgiBot A3 Ultra 人形机器人上验证了实际可行性。

## 核心内容

### 问题背景

机器人在真实世界服务中规模化部署时面临两类耦合挑战。其一是连续交互层面：多用户的需求在交错话题中不断演化，说话人切换与打断常使需求被错误归属，未完成的话题也容易丢失。其二是长时程执行层面：任务执行需要追踪步骤之间的依赖关系、适应任务中途的变化，并对目标完成情况进行验证。现有方法难以将用户交互与物理执行闭合成环。

### 方法

LinkAgent 1.0 是一个具身多智能体框架，核心由两个智能体构成：

- **Omni Agent**：追踪跨用户、话题与任务的关联，用于归属多用户需求、恢复被中断的话题，并将后续输入路由到当前活跃任务。
- **Task Agent**：将长时程执行组织为分层任务图，基于视觉观测、任务记忆与目标验证动态重规划动作，同时把执行反馈返回以指导后续对话。

两者协同实现用户交互与物理执行之间的闭环。

### 实验设置与关键结果

**语音交互评测**

- FDB v3：LinkAgent 得分 79.12%，对比 Gemini Live 的 74.02%。
- RealTalk-CN：时序召回率 85.00%，对比 Qwen3.8 Omni Flash Realtime 的 51.80%。

**语音服务任务评测**

- 在 $τ^2$-Bench Voice 与 VitaBench 上平均成功率为 58.11%，对比最强集成基线 Qwen-Audio-Agent 的 52.14%。

**长时程具身任务评测（TARSphere-Bench）**

- Navigate-and-Report：成功率 31.67%。
- Fetch-and-Deliver：成功率 36.11%。
- 上述结果优于 Codex 与 OpenClaw，并超过最强具身基线 PhyAgentOS 的 28.89% 与 28.33%。

**实机部署**

在 AgiBot A3 Ultra 人形机器人上，于酒店接待与导览场景完成部署，验证了连续交互与长时程执行协同的实践可行性。

### 结论

LinkAgent 1.0 通过 Omni Agent 与 Task Agent 的分工，将多用户连续交互中的需求归属、话题恢复与输入路由，同长时程具身执行中的分层规划、动态重规划与目标验证连接起来，在语音交互、语音服务任务与长时程具身任务评测中均取得领先表现，并在人形机器人实机场景中展示了可行性。

## Overview

As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Within LinkAgent, an Omni Agent tracks associations across users, topics, and tasks to attribute multi-user requirements, resume interrupted topics, and route follow-up inputs to active tasks. In parallel, a Task Agent organizes long-horizon execution as a hierarchical task graph, dynamically replanning actions from visual observations, task memory, and goal verification while returning execution feedback to guide subsequent dialogue. Regarding voice interaction, LinkAgent scores 79.12% on FDB v3 versus 74.02% for Gemini Live and achieves 85.00% timing recall on RealTalk-CN versus 51.80% for Qwen3.8 Omni Flash Realtime. On voice-based service tasks, LinkAgent averages 58.11% success across $τ^2$-Bench Voice and VitaBench versus 52.14% for the strongest integrated baseline, Qwen-Audio-Agent. On long-horizon embodied tasks in TARSphere-Bench, LinkAgent achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver, outperforming Codex and OpenClaw and exceeding the 28.89% and 28.33% from PhyAgentOS, the strongest embodied baseline. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice.

## 参考
- https://arxiv.org/abs/2612.22771
