# Changelog / 更新日志

本文件记录本仓库的版本变更。版本号遵循语义化版本规范（Semantic Versioning）。

This file records version changes for this repository. Versioning follows Semantic Versioning.

## [0.1.0] - 2026-12-16（Asia/Shanghai）

### Added / 新增
- 初始版本：经济复杂度（Hidalgo–Hausmann，产品空间 Product Space 与经济复杂度指数 ECI）课题占位仓库。
- Initial release: placeholder repository for the economic complexity topic (Hidalgo and Hausmann, the Product Space and the Economic Complexity Index).
- 中英双语 README（README.md 中文摘要、README.en.md 英文摘要，章节逐条对齐）。
- Bilingual READMEs: README.md (Chinese) and README.en.md (English), section-by-section aligned.
- Lean 4 开放命题 stub（Topic.lean，namespace NobelDaily，candidateStatement 占位 True，theorem candidate 以 sorry 结束）。
- Lean 4 open proposition stub (Topic.lean, namespace NobelDaily, candidateStatement placeholder True, theorem candidate closed by sorry).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore、CHANGELOG.md。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore, CHANGELOG.md.

### Notes / 说明
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- Being viewed as a potential laureate reflects a selection judgment based on public visibility and influence; it is not a prize prediction and does not claim original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build is not guaranteed, and sorry does not mean a completed proof.
- 许可：Apache-2.0。
- License: Apache-2.0.
