# Changelog / 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 与语义化版本。
This project adheres to [Keep a Changelog](https://keepachangelog.com/) and Semantic Versioning.

## [0.1.0] - 2026-12-13 (Asia/Shanghai)

### Added / 新增
- 建立「tafamidis 转甲状腺素蛋白四聚体动力学稳定化与 ATTR 淀粉样变治疗」开放命题课题仓
  （Jeffery W. Kelly，2026 Canada Gairdner International Award）。
- 中英双语 README（README.md / README.en.md）逐条对齐。
- Lean 4 开放命题 stub：Topic.lean（namespace NobelDaily，candidateStatement 占位 True，sorry 未证）。
- 工具链配置：lakefile.toml（lean_lib/defaultTargets = NobelDaily）、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。

### Added / EN
- Open-topic repository for "Tafamidis kinetic stabilization of the transthyretin (TTR)
  tetramer and ATTR amyloidosis treatment" (Jeffery W. Kelly, 2026 Canada Gairdner
  International Award).
- Bilingual README (README.md / README.en.md) aligned section by section.
- Lean 4 open-proposition stub: Topic.lean (namespace NobelDaily, candidateStatement
  placeholder True, sorry unproved).
- Tooling: lakefile.toml (lean_lib/defaultTargets = NobelDaily), lean-toolchain
  (leanprover/lean4:v4.37.0-rc1), .gitignore.

### Notes / 说明
- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
- "Expected to win" is a topic-selection judgment based on public visibility and impact;
  it is NOT a prize prediction and NOT original research. The cloud has no Lean
  toolchain or Mathlib cache, so `lake build` is not guaranteed; `sorry` does not
  mean the statement has been proved.
