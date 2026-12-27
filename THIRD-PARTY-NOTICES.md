# 第三方组件与致谢（THIRD-PARTY-NOTICES）

> 当前仓库仅含文档与骨架，**尚未打包任何第三方代码或二进制**。以下为规划中的参考项目与拟用依赖；实际引入时更新本文件并附许可证全文（必要时放 `licenses/` 目录）。

## 一、参考项目与致谢（仅功能/设计参考，除非注明）

| 项目/来源 | 许可证 | 关系与边界 |
|---|---|---|
| jurplel/qView | GPL-3.0 | 图片查看器交互与性能目标参考；不复制代码 |
| sumatrapdfreader/sumatrapdf | (A)GPLv3 | PDF 功能清单、快捷键与性能标准参考；不复制代码 |
| Aquile Reader | 闭源（商业/免费应用） | 电子书功能集参考；无代码可用 |

## 二、拟使用的第三方组件（尚未引入）

| 组件 | 许可证 | 用途 |
|---|---|---|
| Qt 6.8（Widgets / Svg / TextToSpeech） | LGPL-3.0（动态链接合规） | 跨平台 UI 与 TTS |
| PDFium | BSD-3-Clause | PDF 渲染、文本、搜索、目录 |
| litehtml / gumbo（候选） | BSD-3-Clause / Apache-2.0 | EPUB XHTML/CSS 子集渲染 |
| FreeType / HarfBuzz | FTL / MIT | 字体与排版 |
| libarchive / zlib / SQLite | BSD-2 / zlib / 公共领域 | 解压、压缩、书架/进度存储 |

## 三、字体与图标

- 优先使用各平台系统字体；如内置字体或图标，必须确认许可允许再分发并在此登记。
- 当前未内置任何字体、图标或图片素材。

## 四、许可证合规说明

- 本项目以 **MITNC-1.0** 发布，详见 [LICENSE](LICENSE)。
- 若引入 GPL 代码/库导致许可冲突，将按总纲 §1.2 的规则处理（整项目改用 GPL-3.0，或替换为宽松/LGPL 依赖），并在 `docs/DECISIONS.md` 记录。
