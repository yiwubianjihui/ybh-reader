# YBH Reader（YBH 阅读器）

[![License](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Skeleton%20%2F%20Planning-lightgrey.svg)](#当前状态)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%2F%20macOS%20%2F%20Linux-informational.svg)](#目标平台)

> 轻量、好看的图片 / PDF / 电子书阅读器（Windows / macOS / Linux）。

## 当前状态

**仓库骨架 / 规划阶段（尚未开始功能开发）**。

本仓库目前只包含规划文档、许可、贡献指南与工程配置；不包含业务代码、构建产物或第三方二进制。下一步按 [`docs/PLAN.md`](docs/PLAN.md) 的 M0 任务推进（详见各阶段里程碑）。

## 目标平台

Windows / macOS / Linux

## 技术栈（拟定）

C++20 + Qt 6.8 Widgets + PDFium（拟定；备选 Rust + Slint；见 [docs/DECISIONS.md](docs/DECISIONS.md)）

## 功能规划摘要

- **图片模式**：对齐 qView 基础查看，并增加**鼠标点击换页**（左键下一页/右键上一页，可配置左右区域/侧键/关闭）；旋转/镜像、GIF/APNG 控制、多线程预加载、历史、幻灯片。
- **PDF 模式**：PDFium 渲染；翻页、缩放、旋转、单页/连续/双页、目录、搜索、文本选择复制、链接、密码、记忆位置、主题；界面比 SumatraPDF 更现代美观，不堆砌功能。
- **电子书模式**：EPUB 2/3（DRM-free）与 TXT 先行，后续 CBZ/CBR、FB2、MOBI/AZW3；书架、目录、字体/字号/行距/边距、主题、进度、书签、高亮/笔记、双栏/滚动、书内搜索、TTS 朗读、阅读统计、可选同步。
- **轻量**：快速启动、低内存、后台渲染可取消、LRU 缓存；Windows / macOS / Linux 三平台。

## 界面与体验要求

用户明确要求**界面美观**。本项目须遵循总纲 §1.10 与 [`docs/UI-DESIGN.md`](docs/UI-DESIGN.md)：

极简但不简陋：图片模式无干扰；PDF 界面要明显比 SumatraPDF 美观（现代排版、柔和配色、清晰侧栏/工具栏、护眼主题）；电子书排版精致；设置/书架整洁；明暗主题。

## 文档索引

- [项目规划 docs/PLAN.md](docs/PLAN.md)
- [界面设计 docs/UI-DESIGN.md](docs/UI-DESIGN.md)
- [决策记录 docs/DECISIONS.md](docs/DECISIONS.md)
- [验收清单 docs/ACCEPTANCE.md](docs/ACCEPTANCE.md)
- [贡献指南 CONTRIBUTING.md](CONTRIBUTING.md) · [更新日志 CHANGELOG.md](CHANGELOG.md) · [安全 SECURITY.md](SECURITY.md)
- [第三方组件与致谢 THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)

## 贡献与致谢

本项目的功能设计参考了以下项目/资料，在此致谢（仅功能与交互参考，未复制其代码，除非另有说明）：

- jurplel/qView — GPL-3.0，图片查看器交互与性能目标参考；不复制代码
- sumatrapdfreader/sumatrapdf — (A)GPLv3，PDF 功能清单、快捷键与性能标准参考；不复制代码
- Aquile Reader — 闭源（商业/免费应用），电子书功能集参考；无代码可用

第三方组件、字体与许可证详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## AI 开发说明

本项目由 YBH（义编会）发起与维护。开发过程使用 AI 编程助手参与（包括 Trae CN / DeepSeek 等，具体以提交记录与 CHANGELOG 为准），用于代码起草、文档整理、测试辅助与审查建议；所有提交均经人工审阅、实机测试与发布前检查。

AI 生成内容不替代第三方版权；参考项目与第三方组件的版权归各自作者所有，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## 许可证

本项目以 **MITNC-1.0（MIT + NO CLAUDE）** 开源，详见 [LICENSE](LICENSE)。
SPDX-License-Identifier: `LicenseRef-MITNC-1.0`。
