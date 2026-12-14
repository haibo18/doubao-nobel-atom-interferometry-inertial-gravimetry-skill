# Changelog / 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 与语义化版本号。
This project follows [Keep a Changelog](https://keepachangelog.com/en/) and Semantic Versioning.

## [0.1.0] - 2026-12-14 (Asia/Shanghai)

### 新增 / Added
- 初始仓库骨架：中文 README.md、英文 README.en.md 逐条对齐。
- Initial repository skeleton: Chinese README.md and English README.en.md aligned section by section.
- Lean 4 开放命题占位（Topic.lean，`candidateStatement : Prop := True`，`theorem candidate := by sorry`）。
- Lean 4 open-question stub (Topic.lean; `candidateStatement : Prop := True`; `theorem candidate := by sorry`).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### 说明 / Notes
- 本仓为「本年度有望获得诺贝尔奖」候选课题的调研与形式化占位档案，「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- This repository is a research and formalization-placeholder archive of a candidate topic that may be considered for a Nobel Prize in the current year. The 'candidate' label is a selection judgment based on public visibility and influence; it is not a prediction of a prize and does not represent original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass, and `sorry` does not mean the proof is complete.
- 许可证：Apache-2.0。 / License: Apache-2.0.
