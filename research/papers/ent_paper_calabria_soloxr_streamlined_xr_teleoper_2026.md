---
$id: ent_paper_calabria_soloxr_streamlined_xr_teleoper_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SoloXR: Streamlined XR Teleoperation for Humanoid Data Collection'
  zh: 'SoloXR: Streamlined XR Teleoperation for Humanoid Data Collection'
  ko: 'SoloXR: Streamlined XR Teleoperation for Humanoid Data Collection'
summary:
  en: Extended reality (XR) headsets offer a reusable interface for teleoperating high-DoF bimanual and humanoid robots, yet
    turning live teleoperation into scalable real-world data collection remains a workflow bottleneck. Existing XR setups
    often need a second operator at a keyboard to start and save episodes and to reset the scene, while the operator wearing
    the headset must teleoperate the arms ...
  zh: SoloXR 是 Matteo Calabria、Marvin Lichtsteiner、Hao Zhu 与 Jorge Peña Queralta 提出的开源机载 XR 数据采集流水线，面向高自由度双臂与人形机器人的遥操作数据收集。它把头显原生的回合指令（手柄与头部手势）、直接视角下的相对手腕控制以及碰撞感知的复位到固定就绪姿态整合为模块化组件，设计上与机器人和框架无关。在
    Unitree G1 的双臂夹爪任务上，相比 Unitree 自有的开源遥操作系统，单次成功回合的会话时间从 45.7 s 降至 21.5 s，且只需一名操作员而非两名（人时减少 4.3 倍），机载存储从 295 MB 降至 90 MB。
  ko: Extended reality (XR) headsets offer a reusable interface for teleoperating high-DoF bimanual and humanoid robots, yet
    turning live teleoperation into scalable real-world data collection remains a workflow bottleneck. Existing XR setups
    often need a second operator at a keyboard to start and save episodes and to reset the scene, while the operator wearing
    the headset must teleoperate the arms ...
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
- xr_teleoperation
- humanoid_data_collection
- collision_aware_reset
- bimanual_manipulation
- dexterous_hands
- imitation_learning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.21978);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.21978 SoloXR: Streamlined XR Teleoperation for Humanoid Data Collection'
  url: https://arxiv.org/abs/2612.21978
  date: '2026-12-14'
  accessed_at: '2026-12-21'
---

## 概述

XR 头显为遥操作高自由度双臂与人形机器人提供了可复用的接口，但把实时遥操作转化为可扩展的真实世界数据采集仍是流程瓶颈：现有方案常需第二名操作员在键盘前启动、保存回合并重置场景，而佩戴头显的操作员每回合都要把手臂遥操作回工作空间内，既拉长回合时长又带来碰撞风险。SoloXR 针对这一痛点，将头显原生的回合控制命令、直接视角下的相对手腕控制以及碰撞感知的复位机制组合成模块化、与机器人和框架无关的机载流水线。在 Unitree G1 的双臂夹爪任务上，该流水线在仅一名操作员的情况下把每次成功回合的会话时间从 45.7 s 缩短到 21.5 s，人时消耗降低 4.3 倍，机载存储从 295 MB 降到 90 MB。碰撞感知复位在全部 900 个回合中都避开了桌面，而未加检查的移动则可能撞上桌面。仅更换底层遥操作与重定向模块后，同一流水线可迁移到带手部追踪的五指灵巧手（每个保存回合约 37 s），并能在不到 3 小时内完成从首次示教到训练出策略并部署到硬件的全流程。

## 核心内容

### 问题背景
XR 头显可作为遥操作高自由度双臂与人形机器人的通用接口，但将实时遥操作扩展为规模化真实数据采集仍存在工作流瓶颈。现有 XR 方案通常需要第二名操作员在键盘前负责启动与保存回合、重置场景；佩戴头显的操作员则必须在每个回合内把手臂遥操作回工作空间，导致回合变长并增加与工作空间碰撞的风险。

### 方法
SoloXR 是一条开源、机载的 XR 数据采集流水线，包含三类核心组件：
- **头显原生回合指令**：通过手柄与头部手势直接触发回合的开始、保存等命令，无需外部键盘操作员。
- **直接视角相对手腕控制**：以直接视角进行相对手腕的遥操作。
- **碰撞感知复位**：将机器人复位到固定就绪姿态，并在复位过程中考虑碰撞规避。

所有组件均以模块化方式构建，设计上与具体机器人和框架无关。

### 实验设置
在 Unitree G1 上执行双臂夹爪任务，与 Unitree 自有的开源遥操作系统进行对比。此外，仅更换底层遥操作与重定向模块，将同一流水线迁移到带手部追踪的五指灵巧手；并测试了从首次示教到训练策略并部署到硬件的完整流程耗时。

### 关键结果
- 单次成功回合的会话时间从 45.7 s 降至 21.5 s，且只需一名活跃操作员而非两名，人时消耗减少 4.3 倍。
- 单次成功回合的机载存储从 295 MB 降至 90 MB。
- 碰撞感知复位在全部 900 个回合中均避开桌面，而未加检查的移动可能撞上桌面。
- 迁移到五指灵巧手（手部追踪）后，每个保存回合约 37 s。
- 新夹爪任务从首次示教到训练出策略并部署到硬件，耗时不到 3 小时。

### 结论
SoloXR 通过头显原生回合控制、相对手腕遥操作与碰撞感知复位，将 XR 遥操作数据采集从需要两人协作的流程简化为单人可完成的机载流水线，在会话时间、人时消耗与存储占用上均有明显改善，并具备跨末端执行器与跨任务的迁移能力。

## Overview

Extended reality (XR) headsets offer a reusable interface for teleoperating high-DoF bimanual and humanoid robots, yet turning live teleoperation into scalable real-world data collection remains a workflow bottleneck. Existing XR setups often need a second operator at a keyboard to start and save episodes and to reset the scene, while the operator wearing the headset must teleoperate the arms back inside every episode, which lengthens episodes and risks collisions with the workspace. We present SoloXR, an open-source, onboard XR data-collection pipeline that combines headset-native episode commands (controllers and head gestures), direct-view relative wrists, and collision-aware resets to a fixed ready pose, all built as modular components that are robot- and framework-agnostic by design. Compared against Unitree's own open-source teleoperation system on a bimanual gripper task with the Unitree G1, our pipeline cuts session time per successful episode from 45.7 to 21.5 s with one active operator instead of two (4.3x less person-time) and reduces onboard storage per successful episode from 295 to 90 MB. The collision-aware resets avoid the table in all 900 episodes, whereas unchecked moves could hit it. With only low-level teleoperation and retargeting changed, the same pipeline transfers to five-finger dexterous hands with hand tracking (about 37 s per saved episode), and takes a new gripper task from first demonstration to a trained policy deployed on hardware in less than 3 hours.

## 参考
- https://arxiv.org/abs/2612.21978
