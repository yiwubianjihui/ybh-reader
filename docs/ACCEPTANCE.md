# 验收清单（ACCEPTANCE）· YBH Reader（YBH 阅读器）

> 状态标记：`[ ]` 未开始 / 进行中；`[x]` 本地通过；`[!]` 未测/待实机；`[~]` 不适用。
> 纪律：**本地通过 ≠ 上线/发布**；未测项必须保留并注明原因；证据（命令输出/截图/JSON）随任务记录。
> 当前阶段：仓库骨架，以下条目均未开始。

## 功能验收（按 docs/PLAN.md）
- [ ] M0 选型与构建链：Qt6/PDFium/EPUB 原型、基线测量、界面设计稿
- [ ] M1 图片模式（含鼠标点击换页）
- [ ] M2 PDF 模式（基础优先）
- [ ] M3 电子书 MVP（EPUB / TXT）
- [ ] M4 电子书增强（高亮/笔记、双栏/滚动、CBZ/CBR、TTS、统计、多标签）
- [ ] M5 三平台打包与发布（Windows / macOS / Linux）

## 格式与样本矩阵
- [ ] 图片：BMP/GIF/JPEG/PNG/TIFF/WebP（+AVIF/ICO/SVG 视实现）
- [ ] PDF：单页/连续/双页、中文、扫描件、加密、1000 页大文档
- [ ] 电子书：EPUB2/3（中文/英文/日文 ruby/图文/嵌入字体）、TXT（UTF-8/GBK/UTF-16）、CBZ/CBR
- [ ] 鼠标点击换页：左键下一页/右键上一页、左右区域、侧键、关闭；拖动/双击不误触

## 平台与性能（目标，待实测）
- [ ] Windows 10/11；macOS 13–15（Apple Silicon/Intel）；Ubuntu 24.04/Fedora/Arch（X11/Wayland）
- [ ] 启动、翻页、渲染、内存、安装包体积达到 docs/PLAN.md §5.7 目标

## 界面与无障碍
- [ ] 图片/PDF/电子书三模式明暗主题与 100%–200% DPI 走查
- [ ] 键盘可完成全部核心操作；对比度 AA；焦点可见
- [ ] PDF 界面美观走查（对比 SumatraPDF）

## 发布前检查
- [ ] README / CONTRIBUTING / CHANGELOG / SECURITY / THIRD-PARTY-NOTICES 更新
- [ ] 版本号、tag、CI 产物、`SHA256SUMS` 一致
- [ ] 无凭据、Cookie、学生名单、私信、部署包进入仓库或 Release
- [ ] 贡献致谢与 AI 开发披露已更新
- [ ] UI 走查通过并记录截图
