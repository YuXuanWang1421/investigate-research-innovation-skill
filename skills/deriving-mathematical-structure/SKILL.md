---
name: deriving-mathematical-structure
description: 从定义重推公式，看目标函数是否露出数学结构。Use when the object has formulas or an objective; skip when it does not.
when-to-use: >
  研究对象有定义、公式或目标函数，需要重新推导而不是复述原文；
  用户要识别目标函数的特殊数学结构、等价表述或与已知数学对象的实质相似；
  求解审查之后，下一步是数学结构而不是直接写第二创新。
---

# 重推并识别数学结构

**REQUIRED BACKGROUND:** `using-investigate-research-innovation`（读其 `references/evidence-discipline.md`，不复述）

宣布：`Using deriving-mathematical-structure to re-derive the objective.`

无公式或目标函数：不要使用本 skill。回到调度，跳到 `completing-as-reviewer`。

## 输入

研究对象的定义、前提、基本关系；上一步保留的求解缺陷（若有）。

## 做

1. 从定义、前提和基本关系重推，保持符号与条件一致。区分原问题直接得到的关系与推导中额外引入的条件。
2. 得到目标函数后，在不改变原问题含义的前提下比较等价表述，看各部分关系，以及与已知数学对象是否实质相似。
3. 结构必须从公式和成立条件中出现。识别后说明：由哪些关系露出、在什么条件下成立、属于问题本身还是仅属于某种写法。
4. 在等价表述、条件变化或回到原问题后复核。不够确认则标为待验证。多种有依据的理解一并保留。

## 产出

- 推导（含额外引入的条件）
- 候选结构及其成立条件，或「未识别 / 待验证」
- 是否属于问题本身

## 下一步

有已确认或可继续推导的结构：**REQUIRED SUB-SKILL:** `extending-from-structure`

否则：不编造第二创新，调用 `completing-as-reviewer`。
