---
layout: "post"
title: "What Makes a VLA Reactive?｜缩短动作前缀为什么有时反而走不动"
date: "2026-12-03 00:00:00 +0800"
published: true
categories: ["论文笔记"]
tags: ["VLA", "Action-Chunking"]
description: "同一 π₀.₅ 架构在不同 checkpoint 上偏好的执行长度会翻转。后期 checkpoint 的动作块前几步位移很小，频繁重启会让机器人重复起步。论文同时对照了同步等待、轨迹连续性和任务适配。"
math: true
toc: true
paper:
  title: "What Makes a VLA Reactive? A Study of Execution Strategies for Dynamic Manipulation"
  authors: "Zhuoyue Li, Zhendong Han, Pankhuri Vanjani, Wenting Li, Rudolf Lioutikov"
  venue: "CoRL 2026 Workshop · Efficient Foundation Models for Real-Time Embodied AI · 2611.15491v1"
  url: "https://arxiv.org/abs/2611.15491v1"
  pdf: "https://arxiv.org/pdf/2611.15491v1"
  code: ""
  project: ""
  subjects: ["cs.RO", "cs.CV", "cs.LG"]
  takeaway: "同一 π₀.₅ 架构在不同 checkpoint 上偏好的执行长度会翻转。后期 checkpoint 的动作块前几步位移很小，频繁重启会让机器人重复起步。论文同时对照了同步等待、轨迹连续性和任务适配。"
  abstract: "Vision-language-action (VLA) models predict chunks of future actions, and when objects move, those chunks go stale before they are executed. We study what makes a pretrained VLA reactive, using \\pihalf{} on two dynamic simulation benchmarks and three real-robot tasks. We vary the prediction and execution horizons, compare synchronous and asynchronous inference, test methods that deliver actions sooner or keep successive chunks continuous, and adapt the policy with motion cues and latent-space reinforcement learning. The best prediction horizon is about one second, and the best execution horizon depends on the checkpoint. Short horizons help more with asynchronous execution, and methods that keep the trajectory continuous outperform those that only reduce latency. Adapting the policy repairs targeted failures, but on the conveyor task changing the execution horizon gained as much. Reactivity depends on the execution pipeline as much as on the policy, so both should be evaluated together."
---

{% include paper_note_style.html %}
{% include pdf_embed.html file=page.paper.pdf %}

<div class="paper-note-container" markdown="1">

{% include paper_note_header.html %}

## 1. 问题与背景
{: #problem }

输送带上的目标持续移动。策略晚看到新位置会抓空，但在旧动作尚未带来进展前就重新查询，也会看到近乎相同的场景。论文分别操作训练时预测多长、部署时承诺执行多长、模型推理期间机器人是否继续动。

## 2. 核心贡献
{: #contributions }

这是一项执行策略实证研究。作者把影响反应性的因素分成模型、推理与执行，比较缩短前缀、异步调度、RTC、FASTER、连续动作方法、运动信息和潜变量 RL。共同主干让不同执行方案的代价更容易定位。

## 3. 方法
{: #method }

H 是策略一次预测的动作数，s 是实际执行多少个动作后更新。对给定控制率 f，H/f 才对应预测覆盖的物理时间。同步重规划可能让机器人在块间等待，异步调度允许当前动作在下一块计算时继续执行。前缀条件或重叠处理决定两块接缝的速度、方向是否连续。

论文在 DOM、DOMINO 两个动态仿真基准和三项真机任务上比较。传送带调速度与目标初始位置；检查多个训练 checkpoint。表 5 还分别测推理调用、首动作等待与任务时间，因此“推理快了多少”有可独立检验的读数。

## 4. 实验与证据
{: #evidence }

| 证据 | 论文观察 | 含义 |
|---|---|---|
| 表 2、图 2a | DOM 的最佳 H=25、DOMINO 的最佳 H=30，控制率分别为 25 和 30 Hz | 这两个仿真任务都约覆盖 1 秒。 |
| 表 2、图 2b | 输送带 1k checkpoint 最好 s=5，5k 最好 s=15 | 后者的块前几步几乎不动，提前重启会反复执行这段前缀。 |
| 表 3、图 3 | s=10 的同步 π₀.₅、PUMA 为 20%，所比较的异步方法为 60–75% | 这组结果同时提醒读者核对执行方式与方法差别。 |
| 表 4、附录 | 针对性 DSRL 将一个难传送条件从 0% 提到 60% | 该条件适配前 5 次、适配后 15 次；这不是所有带速及初始位置的平均。 |

动作更快下发也不总能补上轨迹接缝。作者报告 RTC 在延迟较高时仍可匹敌 FASTER；提高带速条件下的控制频率则会改变整块执行覆盖的物理时间。

## 5. 相关工作
{: #related-work }

REACT 从结构上维护未执行后缀；本文说明哪些观察会支持这种结构，哪些情况单靠选择合适的固定 s 就能改善。二者的实验任务、控制率和 checkpoint 不同，适合对读现象与机制。

## 6. Insights · 思考与启示
{: #takeaways }

**一个可在已有日志上计算的量。** 对 H50 的每个块，分别算前 10 步和接下来 10 步沿任务轴的净位移，再按接近、触碰、推进分层。若前 10 步普遍小而同向，短执行可能反复丢掉后面真正推进的部分；若离线前缀已足够大，闭环 H10 才停滞，重点转到观测更新、块间接缝和实际控制跟踪。输送带的约一秒最优值只对论文给定的动态任务和控制率成立。

## 参考与补充
{: #references }

核读位置：表 2–5，图 2–4，附录真机评估。

[论文版本](https://arxiv.org/abs/2611.15491v1) · [原文与图表](https://arxiv.org/html/2611.15491v1)

</div>
