---
name: auditing-solution-process
description: 审查已有工作的求解过程并定位缺陷最早出现的环节。Use when inspecting how a paper actually solves the problem, not when listing weak results.
when-to-use: >
  用户要审求解过程、还原从原问题到解的步骤、找求解引入的缺陷；
  已有实现或拟定求解路径，需要对照「原问题」和「实际在处理的问题」；
  用户说「求解有什么问题」「哪一步开始偏了」。
---

# 审查求解过程

**REQUIRED BACKGROUND:** `using-investigate-research-innovation`（读其 `references/evidence-discipline.md`，不复述）

宣布：`Using auditing-solution-process to locate the first solver defect.`

若还没有要求审查的求解对象，先调用 `checking-prior-work`。

## 输入

声称要解决的原问题 + 从问题到解的求解过程（已有论文或拟定步骤）。

## 做

1. 还原到得到解为止。对每个关键环节写出：接收了什么、做了什么、为何这样处理、处理前后保留了什么、问题含义或成立条件是否变了。
2. 对照「原本要解决的问题」和「求解实际处理的问题」，找二者开始出现实质差异的最早环节。
3. 区分求解过程引入的缺陷与原模型已有的问题。
4. 用证据纪律中的机理链和反事实门闩核对候选缺陷。
5. 门闩通过之后，改进必须作用在产生缺陷的那一环，并说明它改变了求解中的什么、为何能回应该缺陷。

## 产出

- 求解链路
- 原问题 vs 实处理问题的分叉点（或未发现）
- 求解缺陷（事实 / 推断 / 尚待验证）
- 针对该环节的改进（或未提出）

## 下一步

有公式或目标函数：**REQUIRED SUB-SKILL:** `deriving-mathematical-structure`

无公式或目标函数：记录第 6、7 步不适用，调用 `completing-as-reviewer`。
