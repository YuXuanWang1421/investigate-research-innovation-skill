# 创新点调查

一套可组合的科研创新点调查 skill。调度 skill 负责路由；八个步骤 skill 各自带触发条件，可全流程串联，也可单步调用。

## 和 Superpowers 的对应关系

| Superpowers | 本仓库 |
|---|---|
| `using-superpowers` 调度 | `using-investigate-research-innovation` |
| 每个流程一个 skill | 每个调查步骤一个 skill |
| `description: Use when ...` | `description` + Grok 的 `when-to-use` |
| `REQUIRED SUB-SKILL` 交接 | 同上 |
| SessionStart 把调度注入每个会话 | **不使用**。本包只应在创新点调查时触发，不应接管普通编程会话 |

## 触发如何工作

Grok 用 skill 的 `description` 和 `when-to-use` 决定是否自动调用。步骤 skill 写的是**何时调用**，不在 frontmatter 里摘要流程（避免只读 description 就开做）。

用户也可以 slash 直接调用，例如 `/finding-research-problem`。

全流程入口：

```
/investigate-research-innovation
/using-investigate-research-innovation
```

意图与 skill 的对应表只写在 `skills/using-investigate-research-innovation/SKILL.md`。证据规则只写在 `skills/using-investigate-research-innovation/references/evidence-discipline.md`。

## 结构

```
SKILL.md                                          # Codex / 单入口，指向调度 skill
skills/
  using-investigate-research-innovation/          # 调度与触发表
    references/evidence-discipline.md             # 全套唯一证据规则
  finding-research-problem/                       # 1 真实问题
  tracing-model-assumptions/                      # 2 基本假设
  converting-defects-to-theory/                   # 3 理论需求与跨领域工具
  checking-prior-work/                            # 4 模型+新理论查重
  auditing-solution-process/                      # 5 求解审查
  deriving-mathematical-structure/                # 6 重推与结构（无公式则跳过）
  extending-from-structure/                       # 7 第二创新
  completing-as-reviewer/                         # 8 审稿人补全
```

无公式或目标函数时，调度跳过第 6、7 步。

## 在 Grok 中加载

把本仓库装成 plugin（会扫描 `skills/`）：

```bash
grok plugin install H:\github\investigate-research-innovation-skill --trust
```

或只把 skill 目录加入用户配置，不装 plugin：

```toml
# ~/.grok/config.toml
[skills]
paths = ["H:/github/investigate-research-innovation-skill/skills"]
```

本仓库作为工作区打开时，`.grok/skills` 是指向 `skills/` 的 junction，Grok 会按项目 skill 发现它们。
