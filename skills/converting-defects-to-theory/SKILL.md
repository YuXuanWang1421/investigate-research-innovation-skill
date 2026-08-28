---
name: converting-defects-to-theory
description: 把已确认的假设缺陷写成与方法无关的理论需求，再跨领域找工具。Use when a defect is confirmed and the next job is a theory need, not a familiar method name.
when-to-use: >
  用户要把模型缺陷转成理论需求；要跨领域找能回应该需求的理论或工具；
  已有基本假设和机理链，下一步还不应锁定技术路线；
  用户说「需要补什么理论」「别的领域有没有对应工具」。
---

# 缺陷 → 理论需求 → 跨领域工具

**REQUIRED BACKGROUND:** `using-investigate-research-innovation`（读其 `references/evidence-discipline.md`，不复述）

宣布：`Using converting-defects-to-theory to state the theory need.`

若还没有通过门闩的假设缺陷，先调用 `tracing-model-assumptions`。

## 输入

已通过机理链和反事实门闩的假设缺陷。

## 做

1. 写出与具体方法无关的理论需求：为了回应该缺陷，理论上要补足什么。需求从问题、假设、机理推出，不从已想到的工具反推。
2. 需求明确后，在其他领域寻找与该需求有本质联系的理论或工具。按机理联系，不按名称或表面形式。
3. 对每个候选说明：它原本研究什么、靠什么成立、为何可能回应本需求、联系如何建立、还有什么未确定。
4. 每个候选必须能回到本步需求和第二步缺陷。建不上联系的，不作为结论。
5. 本步不做文献查重。查重交给下一步。

## 产出

- 方法无关的理论需求
- 候选工具/理论（含联系与未确定项）
- 准备查重的「模型 + 新理论」配对

## 下一步

**REQUIRED SUB-SKILL:** `checking-prior-work`
