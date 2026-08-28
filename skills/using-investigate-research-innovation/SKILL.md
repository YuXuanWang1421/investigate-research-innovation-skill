---
name: using-investigate-research-innovation
description: 调度科研创新点调查。Use when the user wants 创新点调查, a research-gap investigation, or runs /using-investigate-research-innovation or /investigate-research-innovation.
when-to-use: >
  用户要做创新点调查、找研究缺口，或说「创新点调查」「找创新点」「这个方法新不新」；
  或运行 /investigate-research-innovation、/using-investigate-research-innovation。
  单步意图由对应步骤 skill 的 when-to-use 触发，不在本 skill 执行八步正文。
---

# 创新点调查（调度）

先读本 skill 的 `references/evidence-discipline.md`，再按触发表调用**一个**步骤 skill。不要在调度层展开八步正文。

宣布：`Using using-investigate-research-innovation to route the investigation.`

## 触发表

| 用户意图或当前缺口 | 调用 |
|---|---|
| 全流程、不知道从哪一步开始 | 本 skill 路由后从 `finding-research-problem` 起 |
| 尚未确认真实问题；方法在前、问题在后 | `finding-research-problem` |
| 已有问题，要追模型为何这样构造、基本假设是什么 | `tracing-model-assumptions` |
| 已有确认的假设缺陷，要写成与方法无关的理论需求并跨领域找工具 | `converting-defects-to-theory` |
| 已有「模型 + 新理论」候选，要查是否已有实质相近工作 | `checking-prior-work` |
| 已有实现，要审求解过程、定位缺陷最早出现的环节 | `auditing-solution-process` |
| 有公式或目标函数，要重推并看是否露出数学结构 | `deriving-mathematical-structure` |
| 已有确认的数学结构，要由此推出第一个创新之外的内容 | `extending-from-structure` |
| 已有候选方法，要从审稿人质疑把方法补完整 | `completing-as-reviewer` |

有对应步骤 skill 时必须调用它，不要凭记忆执行该步。

## 全流程顺序

缺上一步产出时，先调用上一步，不要跳步编造。

1. `finding-research-problem`
2. `tracing-model-assumptions`
3. `converting-defects-to-theory`
4. `checking-prior-work`
5. `auditing-solution-process`
6. `deriving-mathematical-structure` — **无公式或目标函数则跳过 6 和 7**，记录「不适用」
7. `extending-from-structure`
8. `completing-as-reviewer`

某步产出为未确定：保留该状态，仍可进入下一步能做的部分；不能为了走完流程而补造。
