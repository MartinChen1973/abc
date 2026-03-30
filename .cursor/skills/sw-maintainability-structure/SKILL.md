---
name: sw-maintainability-structure
description: Structural maintainability and extensibility review for software—magic literals, long methods, bloated classes/files, deep branching, duplicated logic. Enforces a discover-then-fix workflow with capped findings and no scope creep. Use when the user asks for maintainability, extensibility, structural smells, or specifies “仅发现/仅修复” style review for given paths.
---

# Software maintainability and extensibility (structural smells)

Under AI-assisted development, **naming** and routine **lint** are often already adequate. Prioritize **structural warning signs**: they raise **change cost**, **defect risk**, and **context load** for the model in long files.

## Mandatory workflow

1. **Discover first** — List issues only, respect per-category **caps**, **do not modify code**, and **do not broaden** to other smell types than the user requested for that turn.
2. **Fix second** — Only after the user confirms (by pasting the list or item numbers). **Minimal scope**: address **only** confirmed items; **preserve behavior**; **no** drive-by refactors, renames, formatting sweeps, or “optimizations” outside the list.

If the user asks for both in one message without a prior list, default to **discover-only** unless they explicitly authorize fixes on findings you are about to list.

## Category A — Magic numbers / magic strings

Unexplained literals in executable logic (thresholds, states, `timeout`, opaque strings, etc.). Prefer **named constants** or **configuration**, with meaning and units documented.

### Discover-only prompt template

请**只阅读**我指定的文件或目录「……」，查找「魔法数字 / 魔法字符串」（未解释字面量、反复出现同一魔串等）。逐条给出：**位置**（文件与符号名）、**为何可疑**、**建议命名或配置化方向**。**禁止修改代码**；**禁止**扩展到其他类型的结构问题；**最多列出 10 条**；若无则明确写「未发现」。

### Fix-only prompt template

以下魔法常量问题已由我确认（粘贴上一步清单或编号）。请**仅在必要范围内**将它们改为具名常量或配置项，**保持运行行为不变**。**不要**重构无关逻辑、**不要**顺便「优化」未列出的其它问题。

## Category B — Overlong methods

Single stretches of logic spanning many screens or too many steps. Prefer smaller steps that are **readable, testable, reusable**; long methods increase blast radius for AI edits.

### Discover-only prompt template

请**只分析**「……」范围内各函数/方法：**行数**、**职责是否混杂**、是否含多段可独立语义块。列出**偏长**或**职责过多**的候选，给出**拆分思路草案**（命名级即可）。**禁止改码**；**不要**讨论类级别或分支结构；**最多 8 条**。

### Fix-only prompt template

请**仅针对**我确认的方法清单（……），在**不改变对外行为**的前提下做**提取函数/方法**式拆分；每次拆分保持**小步**、**易审查**。**不要**修改清单外方法；**不要**顺带全文件格式化或重命名全局。

## Category C — Overlong classes / single-file pile-up

One type or one file carrying too many responsibilities; large files inflate context cost. Prefer splitting by domain or layer.

### Discover-only prompt template

请**只检视**「……」中的类型与文件：哪些**文件/类**明显承担多类职责（UI、数据访问、业务规则混同等），或行数/成员数**异常集中**。输出：**候选拆分边界**（按职责口头描述即可）。**禁止改码**；**最多 6 条**。

### Fix-only prompt template

已确认需拆分的类/文件为（……）。请将职责迁移至**新文件/新类型**，**更新引用**并保持行为一致；**优先**与现目录结构一致。**不要**重构未点名的类；**不要**引入新框架。

## Category D — Many deep branches

Heavy nesting or long `if`/`else` chains create maze-like reading paths. Prefer **guard clauses**, **early returns**, **strategy extraction**, or small **lookup tables** where equivalent.

### Discover-only prompt template

请**只在**「……」中标记：**嵌套层级**高、`switch`/`if` 链过长的位置，并说明**认知负担**来自何处（缺少早退、缺少表驱动等）。**禁止改码**；**最多 8 条**。

### Fix-only prompt template

请**仅对我确认的分支重构点**（……）做**等价**简化：提前返回、抽取函数或必要时的**小型策略表**；**禁止**改变业务条件与结果。**不要**动未列出的控制流。

## Category E — Duplicated code

Same or near-identical logic in multiple places; **single-point fixes** are easy to miss. Prefer shared functions or modules (may combine with a separate deduplication workflow if the user names it).

### Discover-only prompt template

请**仅在**「……」中找出**重复或高度相似**的代码片段（结构相似、仅字面量不同）。每组给出：**出现位置**、**合并为单一实现**的建议接口形状。**禁止改码**；**最多 6 组**。

### Fix-only prompt template

请**仅消除**我确认的重复组（……）：抽取公共函数/类，替换调用方，**保持行为一致**。**不要**顺带做性能或风格大改。

## Agent behavior checklist

- Replace「……」in templates with the user’s concrete path, symbol, or list when executing.
- Honor **caps**: 10 / 8 / 6 / 8 / 6 as above per category.
- **Discover** turns: zero code edits; **Fix** turns: only confirmed items, behavior-preserving, small diffs.
- If the user mixes categories in one discover request, still **separate** findings by category and respect each cap **per category** unless they specify a single combined cap.
