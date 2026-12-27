# 决策记录（ADR 简版）

> 记录日期：2026-12-27。状态：已确认 / 拟定 / 待确认。变更时追加新条目，不删除历史。

| 编号 | 决策 | 状态 | 说明 |
|---|---|---|---|
| D-001 | 仓库归属：`yiwubianjihui/ybh-reader`，默认分支 `main` | 已确认 | 用户要求全部新项目建在组织 `yiwubianjihui` 下 |
| D-002 | 许可证：MITNC-1.0（MIT + NO CLAUDE），SPDX `LicenseRef-MITNC-1.0` | 已确认 | MITNC-1.0（MIT + NO CLAUDE）。参考项目 `qView`（GPL-3.0）、`SumatraPDF`（(A)GPLv3）仅作功能对照、不复制代码；`Aquile Reader` 闭源、仅功能参考。Qt 6 按 LGPLv3 动态链接合规使用；PDFium 为 BSD-3-Clause。 |
| D-003 | 目标平台：Windows / macOS / Linux | 已确认 | 2026-12-27 用户确认平台范围 |
| D-004 | 界面美观为硬要求，遵循总纲 §1.10 与 `docs/UI-DESIGN.md` | 已确认 | 2026-12-27 用户补充要求 |
| D-005 | 技术栈（拟定）：C++20 + Qt 6.8 Widgets + PDFium（拟定；备选 Rust + Slint） | 拟定（见 docs/DECISIONS.md） | 待 M0 验证后定稿；备选方案见 `docs/PLAN.md` |
| D-006 | 当前阶段仅仓库骨架与规划文档，不包含业务代码 | 已确认 | 用户要求「不要直接进行开发」 |

## 待确认事项

见 `docs/PLAN.md` 对应章节的「待确认问题」与总纲 §8 待决策表（D1–D16）。
