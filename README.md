# Physics Paper Reproduction

面向物理论文计算结果复现的 Agent Skill：将控制方程、物理假设和论文中的目标结果，连接到可运行代码与可检查的数值验证。

适用于经典与量子物理、连续与离散模型、确定性与随机计算。按论文和任务选择语言、工具链与数值方法。

## 安装

使用 Skills CLI 安装：

```bash
npx skills add keindex/physics-paper-reproduction@physics-paper-reproduction -g -y
```

Windows PowerShell 若限制运行 `npx.ps1`，可将命令中的 `npx` 换成 `npx.cmd`。

## 使用

在支持 Agent Skills 的客户端中调用：

```text
$physics-paper-reproduction 帮我复现这篇物理论文的计算结果，先评估可行性并制定计划。
```

同时提供论文 PDF 或可访问的本地路径，并说明希望复现的方程、图表或基准结果。

## 工作流

1. 检查论文、补充材料、阅读工具、运行时与依赖。
2. 评估计算量和本地可行性，明确最小复现目标。
3. 固定符号来源、控制方程、参数映射、初边值条件和近似。
4. 制定分步计划，按步骤审阅推导或伪代码后执行。
5. 检查相关的网格、时间步、截断或容差收敛，以及守恒量和随机采样误差。
6. 记录运行方式、结果、偏差和局限，对照论文给出验证结论。

技能保留分步审批机制：每步计划需要确认，编程前需要审阅伪代码，推进下一步前需要当前步骤的决策记录。

## 仓库结构

```text
.agents/skills/physics-paper-reproduction/
├── SKILL.md
└── references/
    ├── feasibility-assessment-template.md
    ├── physics-plan-template.md
    ├── reproduction-step-plan-template.md
    ├── step-derivation-template.md
    ├── step-plan-template.md
    ├── step-pseudocode-template.md
    ├── step-report-template.md
    ├── tool-dependency-checklist.md
    ├── validation-checklist-template.md
    └── workspace-layout.md
```

入口：[SKILL.md](.agents/skills/physics-paper-reproduction/SKILL.md)。配套模板位于 [references/](.agents/skills/physics-paper-reproduction/references/)。

## 来源与修改

本技能改编自 [JohnWatson2333/condensed-matter-paper-reproduction-skill](https://github.com/JohnWatson2333/condensed-matter-paper-reproduction-skill)。

本版本将适用范围从凝聚态理论扩展到物理论文计算代码复现，推广了模型描述和语言依赖，并补充初值条件、复现精度、时间步与随机采样验证项。原有分步审阅流程和配套模板结构得以保留。

截至 2026-11-29，上游仓库未附带许可证文件；本仓库保留来源说明，未额外声明许可证。