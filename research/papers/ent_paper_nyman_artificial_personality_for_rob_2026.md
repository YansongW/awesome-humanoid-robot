---
$id: ent_paper_nyman_artificial_personality_for_rob_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Artificial Personality for robots and agents: Behaviora'
  zh: 'Artificial Personality for robots and agents: Behaviora'
  ko: 'Artificial Personality for robots and agents: Behaviora'
summary:
  en: Humanoid robots and agents have distinct characteristics that show in their behaviors. As they enter our workplaces,
    homes, and everyday environments, understanding and managing their personalities and behavioral styles becomes important.
    Implementing personality in artificial systems requires a systematic framework that connects such psychological characteristics
    with observable behavior. Here, ...
  zh: 本文提出 Behaviora，一种用于在人形机器人与智能体中实现人工人格的架构，其依据是既有心理学理论或其他行为风格规范。作者为 Gote Nyman。核心原则是人格并不直接决定行为，而是通过由任务情境与场景定义的中介变量（Mediating
    Variables, MVs）施加影响；该架构已在一个模拟艺术创作任务中实现，具备可配置人格特征的智能体据此绘制立体主义肖像。
  ko: Humanoid robots and agents have distinct characteristics that show in their behaviors. As they enter our workplaces,
    homes, and everyday environments, understanding and managing their personalities and behavioral styles becomes important.
    Implementing personality in artificial systems requires a systematic framework that connects such psychological characteristics
    with observable behavior. Here, ...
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
- artificial_personality
- human_agent_interaction
- mediating_variables
- behavior_architecture
- inner_speech
- artistic_task
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.01743);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.01743 Artificial Personality for robots and agents: Behaviora'
  url: https://arxiv.org/abs/2612.01743
  date: '2026-12-01'
  accessed_at: '2026-12-07'
---

## 概述

随着人形机器人与智能体进入工作场所、家庭与日常环境，理解并管理其人格与行为风格变得愈发重要，而要在人工系统中实现人格，需要一个将心理特征与可观察行为联系起来的系统化框架。为此，作者提出 Behaviora 架构，可基于既有心理学理论或其他行为风格规范来构建人工人格。该架构的核心原则是：人格并不直接决定行为，而是经由任务情境与场景所定义的中介变量（MVs）间接影响行为。作者在一个模拟艺术创作任务中对该架构进行了实现，智能体具有可配置的人格特征与一组情境化的 MV 变量，并据此绘制立体主义肖像。演示表明，不同的人格设定会影响绘画细节的选择与顺序，也会反映在智能体生成的内在言语中。

## 核心内容

### 问题背景
人形机器人与智能体具有各自鲜明的特征，这些特征体现在其行为之中。当它们进入工作场所、家庭和日常环境时，理解并管理其人格与行为风格就变得十分重要。在人工系统中实现人格，需要一个系统化的框架，把心理层面的特征与可观察的行为连接起来。

### 方法
作者提出名为 Behaviora 的架构，用于基于既有心理学理论或其他行为风格规范来实现人工人格。其核心原则是：人格并不直接决定行为，而是通过中介变量（Mediating Variables, MVs）对行为产生影响，而这些变量由任务情境与场景来定义。

### 实验设置
该架构在一个模拟艺术创作任务中实现：智能体具备可配置的人格特征，并拥有一组情境化的 MV 变量，其任务是绘制一幅立体主义肖像。

### 关键结果
演示表明，不同的人格设定会影响绘画细节的选择与顺序，同时这些人格设定也会反映在智能体所生成的内在言语中。

### 结论
该工作展示了以中介变量为桥梁、将人格特征与可观察行为相连接的人工人格实现路径，并通过模拟艺术创作任务验证了人格设定对行为选择、行为顺序及内在言语的影响。

## Overview

Humanoid robots and agents have distinct characteristics that show in their behaviors. As they enter our workplaces, homes, and everyday environments, understanding and managing their personalities and behavioral styles becomes important. Implementing personality in artificial systems requires a systematic framework that connects such psychological characteristics with observable behavior. Here, we demonstrate Behaviora, an architecture for implementing artificial personality based on established psychological theories or other specifications of behavioral style. A central principle is that personality does not directly determine behavior but influences it through Mediating Variables (MVs) defined by the task context and situation. We have implemented it in a simulated artistic task, where an agent with configurable personality characteristics and situational set of MV variables, paints a Cubist portrait. The demonstration illustrates how different personality settings influence the selection and sequence of painting details and how those settings are reflected in the agent's generated inner speech.

## 参考
- https://arxiv.org/abs/2612.01743
