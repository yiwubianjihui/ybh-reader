# YBH Reader（YBH 阅读器） · 项目规划

> 来源：《YBH 新项目规划（扩充版）》第 5 章（2026-12-27）。
> 本文件在本仓库内持续维护；总纲保留摘要。
> **当前阶段**：仓库骨架 / 规划阶段（尚未开始功能开发）。

---

## 5. 项目四：YBH Reader（YBH 阅读器）

### 5.1 需求原文与解读

> **平台范围（用户确认）**：**提供 Windows / macOS / Linux 多系统版本**（桌面三平台；Android 作为后续可选评估，不在本次承诺范围）。
>
> 「为图片、PDF、电子书格式提供阅读器，尽可能轻量化。图片提供基础查看功能，对齐 jurplel/qView，但也要增加一批功能，包括在用鼠标点击的换页功能（qView 只能左右按键）；PDF 也是基础功能优先，参考 sumatrapdfreader/sumatrapdf，但是那个不太好看，这方面你改一下即可，不需要增加太多功能；电子书阅读器，主要参考 Aquile-Reader，请实现相关功能。」

**拆解**：
- 一个应用覆盖三类文件：**图片 / PDF / 电子书**；尽可能轻量（启动快、内存低、体积小）。
- 图片：qView 的基础体验 + **鼠标点击换页**（左键下一页 / 右键上一页，可配置）+ 一批增强（点击区域、侧键、拖放、历史、旋转、GIF 控制、幻灯片等）。
- PDF：基础功能优先（打开、翻页、缩放、适应、目录、搜索、复制、主题），参考 SumatraPDF 的「快 + 键盘友好」，但界面更现代好看；**不要堆功能**。
- 电子书：主要参考 Aquile-Reader 的功能集（书架/进度/书签/高亮笔记/主题字体/双栏滚动/朗读/词典翻译/统计/同步），做 DRM-free 的轻量实现。

### 5.2 参考项目考察

| 项目 | 栈/许可 | 核心功能 | 可借鉴 | 边界 |
|---|---|---|---|---|
| qView | C++ / Qt5 Widgets，GPL-3.0 | 极简无工具栏界面、启动/切换快、低内存、GIF 动画控制、文件历史、旋转/镜像、多线程预加载、可配置快捷键、常见格式（bmp/gif/jpg/png/tiff/webp）、跨平台 | **图片模式的交互与性能目标**、快捷键/预加载/动画控制设计 | GPL-3.0 → 洁净室；qView 无鼠标点击换页（原文指出） |
| SumatraPDF | C/C++，(A)GPLv3，Windows | 多格式（PDF/EPUB/MOBI/CBZ/CBR/FB2/CHM/XPS/DjVu）、极快启动、键盘驱动、目录/搜索/复制、多标签/书签、便携 | PDF 的**功能清单与快捷键/性能标准**；EPUB/CBZ 作为电子书格式参考 | GPL 系 → 洁净室；界面朴素（原文要求改进） |
| Aquile Reader | 闭源（Windows + Android；反馈仓库 `OptimiliaStudios/AquileReader`） | EPUB/PDF/CBR/CBZ；书架 + 公版书库；Windows↔Android 同步进度/书签/笔记/高亮；朗读（速度/音色）；深色/护眼/纸张主题；字体/边距/行距/双栏/垂直滚动；词典/翻译/笔记/阅读统计；Premium 学习工具 | **电子书功能清单**（§5.3）与阅读体验 | 无代码可用，仅功能参考；不模仿其商业/账号体系 |

### 5.3 功能范围

#### 公共外壳
- 打开方式：菜单/文件对话框、拖放到窗口、命令行 `ybh-reader <file>`、系统「打开方式」/文件关联、最近文件。
- 单实例 + 多标签（P1）；全屏/专注模式；置顶（P1）；深色/浅色/护眼/纸张主题；界面语言 中/英；可配置快捷键；记住窗口位置/大小；便携配置（绿色版）与安装版。
- 默认不联网、无遥测；更新检查手动触发（可选）。

#### 图片模式（qView 对齐 + 鼠标点击换页）

| 能力 | 级别 | 说明 |
|---|---|---|
| 基础查看 | MVP | 打开、上一张/下一张、适应窗口/适应宽度/1:1/自由缩放（滚轮、Ctrl+滚轮、触控板捏合）、拖动平移、全屏、无工具栏极简模式 |
| **鼠标点击换页** | MVP | **左键单击 = 下一张；右键单击 = 上一张**（可配置为「点击左右区域」：左 1/3 上一张、右 1/3 下一张、中间切换 UI；可关闭）；鼠标侧键 4/5；双击全屏/还原；不干扰拖动/双击 |
| 旋转/镜像 | MVP | 顺时针/逆时针 90°、水平/垂直镜像 |
| 动图控制 | MVP/P1 | GIF/APNG 播放/暂停、逐帧、速度；WebP 动图（支持则同） |
| 文件历史/预加载 | MVP | 最近文件、同目录上一张/下一张、后台预解码下一张（多线程，可关） |
| 幻灯片 | P1 | 间隔、循环、随机、全屏 |
| 复制/拖出/分享 | P1 | 复制图片到剪贴板、复制路径、在文件管理器显示 |
| 格式 | MVP | BMP、GIF、JPEG、PNG、TIFF、WebP；P1：ICO、AVIF、SVG（栅格化）；HEIC（平台解码器） |
| 其它 | P2 | 重命名/删除（危险操作，默认关）、像素取色/信息、打印 |

#### PDF 模式（基础优先、更美观）

| 能力 | 级别 | 说明 |
|---|---|---|
| 渲染与翻页 | MVP | PDFium 渲染；上一页/下一页/跳页；单页、连续滚动（P1）、双页（P1）；鼠标点击翻页可选 |
| 缩放/旋转 | MVP | 适应宽度/适应页面/实际大小/自定义；Ctrl+滚轮/捏合；旋转 |
| 目录/书签 | MVP | 侧栏 TOC（大纲）跳转；用户书签（P1） |
| 搜索 | MVP | 全文搜索、高亮、上一个/下一个、结果计数（后台线程，可取消） |
| 文本选择/复制 | MVP | 文本选择 + 复制（保持阅读顺序）；链接点击（外部打开） |
| 记忆阅读位置 | MVP | 每文档记住页码、缩放、模式；最近文件 |
| 主题 | MVP | 浅色/深色/护眼（背景+文字/纸张色），不改原文件 |
| 缩略图/侧栏 | P1 | 页面缩略图；文档属性（标题/页数/作者） |
| 多标签 | P1 | 同时打开多个文档 |
| 演示模式 | P1 | 全屏整页 + 点击/方向键翻页 |
| 密码/权限 | P1 | 加密 PDF 密码输入；禁止复制/打印的文档尊重权限标志 |
| 注释/高亮 | P2 | 仅基础高亮/便签（若做，存独立侧车文件，不改 PDF） |
| 打印 | P2 | 系统打印 |

#### 电子书模式（参考 Aquile Reader）

| 能力 | 级别 | 说明 |
|---|---|---|
| 格式 | MVP：EPUB 2/3（DRM-free）、TXT；P1：CBZ/CBR（图片漫画）；P2：FB2、MOBI/AZW3 | 只支持 DRM-free；MOBI/AZW3 需核对解析库许可；不支持 DRM 加密书 |
| 书架/书库 | MVP | 封面、标题、作者、进度、最近阅读、导入/移除（不删源文件除非确认）、文件夹监听（P1） |
| 阅读 | MVP | 翻页/滚动、目录（NCX/NAV）、书内搜索、字体/字号/行距/边距/对齐、主题（浅色/护眼/深色/纸张）、进度百分比/剩余时间 |
| 书签/高亮/笔记 | MVP（书签）/P1（高亮笔记） | 书签；文本选择后高亮（颜色）、写笔记、按书汇总；侧车 JSON/SQLite 存储 |
| 双栏/滚动模式 | P1 | 双栏分页、垂直滚动 |
| 图片/表格/脚注/Ruby | P1 | 图片自适应；表格基础；脚注跳转；日文振假名（EPUB3 ruby） |
| 朗读（TTS） | P1 | 系统语音（Windows SAPI/WinRT、macOS AVSpeech、Linux speech-dispatcher）；播放/暂停、语速、音色、当前句高亮（能取到边界时） |
| 词典/翻译 | P2 | 系统查词/剪贴板翻译/本地词典（可选）；不内置在线服务为默认 |
| 阅读统计 | P1/P2 | 阅读时长、页数/字数、连续天数；本地统计页 |
| 跨设备同步 | P2（可选） | 进度/书签/高亮/笔记；本地导出/导入 + WebDAV 或 YBH 账号（默认关闭）；**不做账号也可用** |
| 公版书库 | 非目标 | 不内置商店/书城；可提供导入指引 |

> **DRM 明确不做**：不破解 Adobe ADEPT、Kindle、Apple FairPlay、京东/微信读书等加密内容；只支持 DRM-free 文件。

### 5.4 技术选型

| 方案 | 优点 | 缺点 | 结论 |
|---|---|---|---|
| **A. C++20 + Qt 6 Widgets + PDFium（推荐）** | 与 qView 同路线（Qt 已证明轻量图片查看器可行）；跨 Win/macOS/Linux；Qt 控件/文本/打印/无障碍成熟；PDFium BSD-3；QTextToSpeech 跨平台；性能可控 | 需安装 Qt（LGPLv3 动态链接合规）；C++ 开发成本；EPUB 需自研/组合渲染（Qt 原生 HTML/CSS 子集有限） | ✅ **推荐**（平衡轻量与功能） |
| B. Rust + Slint（或 iced/egui）+ `pdfium-render` + 自研 EPUB | 单二进制、内存最低（目标 RSS ≤ 40 MB）、跨平台 | EPUB 排版引擎（CSS/分页/字体）工作量大；富文本控件少；TTS/打印/无障碍需自己接 | 备选（若「轻量」压过一切，且愿投入 EPUB 引擎） |
| C. C# Avalonia（.NET 10）+ PDFium 封装 + Epub 库 | 开发快、跨平台、XAML 熟悉 | 内存通常 80–150 MB；本机缺 .NET 10 SDK；轻量目标弱 | 备选（团队 C# 熟且可放宽内存） |
| D. Tauri（Rust + 系统 WebView） | EPUB 直接用 HTML 渲染最省事 | 常驻 WebView 内存高（≥ 100 MB），与「尽可能轻量化」冲突 | ❌ 不推荐为主方案 |

**推荐 A 的关键组合**：
- 构建：CMake + Qt 6（Core/Gui/Widgets/Svg/Concurrent + 可选 TextToSpeech）；Windows 用 MSVC（或 MinGW kit），macOS 用 Xcode/CMake，Linux 用 GCC/Clang + 系统 Qt 或 AppImage 打包。
- PDF：**PDFium**（BSD-3），用 `pdfium` 预编译库或自行构建；封装 `FPDF_*`（加载、页数、渲染 bitmap、文本页、搜索、目录、链接、表单只读）。
- 图片：Qt `QImageReader`（支持格式取决于 Qt 插件：JPEG/PNG/GIF/WebP/TIFF/BMP；AVIF/HEIF 视平台/插件）；大图解码放线程池，QImage 缓存 LRU。
- EPUB：**两条路线在 M0 对比**：
  - A1：自研解析（ZIP/OPF/NCX/NAV/XHTML）+ 轻量 HTML/CSS 渲染引擎 **litehtml**（BSD-3）+ gumbo（Apache-2.0）+ FreeType/HarfBuzz + 自研分页/双栏/主题；可控、轻、CSS 支持比 QTextDocument 好，但工作量中等；
  - A2：Qt `QTextDocument`/`QTextBrowser` + 子集 CSS + 注册内嵌字体（`QFontDatabase::addApplicationFont`）；快，但 `@font-face`、复杂 CSS、ruby、分页控制弱；
  - 结论：M0 用真实 EPUB 样本（中文小说、日文 ruby、图文混排、带嵌入字体）各做原型，按保真度/工作量选 A1 或 A2；**不默认引入 Qt WebEngine**（体积/内存大，违背轻量）。
- TXT：编码自动识别（UTF-8/UTF-16/GB18030/Big5 等，用 ICU/uchardet）+ 章节正则分章 + 分页。
- CBZ/CBR：ZIP（minizip-ng/libzip）+ RAR（libarchive 读取，核对许可）；按图片序列渲染。
- TTS：`QTextToSpeech`（Windows SAPI / macOS AVSpeech / Linux speech-dispatcher）。
- 存储：SQLite（`sqlite3`，公共领域）存书架/进度/书签/高亮/统计；配置 JSON/INI；便携模式写程序目录 `data/`。

**许可合规**：Qt LGPLv3 → 动态链接、随包附 LGPL 文本与 Qt 版权声明、允许用户替换 Qt 库（不静态链接、不闭源修改 Qt）；PDFium/FreeType(FTL)/HarfBuzz/litehtml/gumbo/libarchive/zlib/SQLite 逐个写入 `THIRD-PARTY-NOTICES.md`。**不复制** qView/SumatraPDF 的任何 GPL 代码。

### 5.5 架构与仓库结构

```text
ybh-reader/
├── CMakeLists.txt
├── src/
│   ├── app/            # main、命令行、单实例、文件关联、崩溃日志
│   ├── core/           # Document 抽象、DocumentSession、最近文件、设置、i18n、主题、快捷键
│   ├── image/          # ImageDocument、动画(GIF/APNG)、预加载线程、变换(旋转/镜像)
│   ├── pdf/            # PdfDocument(PDFium)：渲染、页缓存、文本选择、搜索、目录、链接、权限
│   ├── ebook/          # EpubParser、TxtParser、CbzParser、排版引擎(分页/双栏/滚动)、CSS 子集、字体、书签/高亮/笔记
│   ├── ui/             # MainWindow、TabBar、各模式视图、侧栏(目录/缩略图/搜索/书签/注释)、设置、统计
│   ├── tts/            # 平台 TTS 适配
│   └── sync/           # 可选：导出/导入/WebDAV/账号同步
├── tests/              # 单测 + 样本文件(fixtures) + 渲染 golden
├── third_party/        # 构建脚本/说明（不提交大二进制，用 CMake FetchContent/子模块）
├── docs/{PLAN.md, FORMATS.md, BENCHMARKS.md, ACCEPTANCE.md, DECISIONS.md}
└── .github/workflows/{ci.yml, release.yml}
```

**渲染线程模型**：
- UI 线程只做绘制与交互；解码/渲染/搜索在 worker 线程池（Qt `QThreadPool`/自建队列），结果带回 UI 线程；**可取消**（快速翻页/缩放时取消过期任务）。
- 页/图缓存：LRU，按内存上限（如 256 MB 可配）；预加载下一张/下一页/下一章；缩略图单独低分辨率缓存。
- 大文件：PDF 按页懒加载；EPUB 按章节解析（不一次性全文排版）；TXT 分块/分章索引。

### 5.6 关键实现要点

1. **鼠标点击换页（原文硬需求）**：图片模式默认「左键=下一张、右键=上一张」；提供设置项：关闭 / 左右键 / 左右区域（左 1/3 上一张、右 1/3 下一张、中间切换界面）/ 仅侧键；点击判定与拖动区分（移动阈值 ≤ 4 px 才算点击）；双击全屏不触发翻页；全屏/窗口一致；PDF/电子书可选同样支持点击翻页。
2. **PDFium 集成**：初始化/销毁线程安全；每线程独立 `FPDF_DOCUMENT` 或加锁；`FPDF_RenderPageBitmap` 输出 BGRA → QImage；处理旋转/裁剪；搜索 `FPDFText_*`；文本选择按字符框；加密文档 `FPDF_LoadCustomDocument` + 密码回调；PDFium 预编译库版本固定并记录。
3. **EPUB 引擎**：容器 `META-INF/container.xml` → OPF（metadata/manifest/spine/guide）→ NCX/NAV 目录；ZIP 解压防穿越/大小炸弹；XHTML 解析（gumbo/litehtml 或 Qt XML）；CSS 子集（字体、字号、行高、段距、首行缩进、对齐、颜色/背景、图片 `max-width`、分页、ruby、表格基础）；嵌入字体注册与 `@font-face` 映射；中文竖排/标点挤压不做（P2 之外）；脚注链接跳转与返回。
4. **主题**：浅色/护眼（米黄）/深色/纸张；PDF 用色彩变换或叠加；电子书用 CSS 注入；图片不强行改色（可选「夜间降亮」）。
5. **TTS**：`QTextToSpeech` 按段落/句子朗读；句子边界高亮（取决于引擎能力）；暂停/继续/语速；朗读时自动滚动/翻页；耳机/系统音量不变。
6. **书签/高亮/笔记**：以 CFI（EPUB Canonical Fragment Identifier）或「章节 + 字符偏移/文本锚点」存储；高亮渲染叠加层；导出 Markdown/JSON；PDF 高亮用页坐标 + 缩放归一化。
7. **同步（P2）**：本地导出/导入文件 + WebDAV（可选）+ YBH 账号（可选）；冲突按时间戳保留双方；默认关闭。
8. **文件关联/单实例**：Windows 注册表（HKCU，无需管理员）/ macOS `Info.plist`/ Linux `.desktop` + MIME；单实例通过本地 socket/QLocalServer 转发打开请求。
9. **安全**：不执行电子书内脚本/外部资源默认不加载（防跟踪）；压缩包防炸弹；PDF 沙盒（PDFium 本身较安全，但保持更新）；不自动打开外部链接（需确认）。

### 5.7 性能预算（初稿）

- 启动（冷启动到可操作）：图片 ≤ 300 ms、PDF ≤ 500 ms、电子书 ≤ 600 ms（目标；本机实测）。
- 图片：切换 ≤ 50 ms（已预解码）/ ≤ 150 ms（解码）；100 MB TIFF 不卡死（后台解码 + 进度）。
- PDF：1000 页文档打开 ≤ 1 s；翻页渲染 ≤ 200 ms（1080p 视口）；搜索 1000 页 ≤ 3 s 且可取消。
- 电子书：打开 5 MB EPUB ≤ 800 ms；翻章 ≤ 100 ms；双栏重排 ≤ 150 ms。
- 内存：图片/PDF 空闲 ≤ 80 MB；EPUB ≤ 150 MB；缓存上限可配（默认 256 MB）；关闭文档后释放。
- 体积：Windows 安装包 ≤ 40 MB（Qt 动态库 + PDFium + 图标/字体子集）；macOS .app ≤ 45 MB；Linux AppImage ≤ 50 MB（目标，M0 后校准）。

### 5.8 里程碑

| 阶段 | 目标 | 产出 | 退出条件 |
|---|---|---|---|
| **M0 选型与构建链** | 确认 Qt6 方案（本机已装 Qt 6.8.3 MinGW + qtimageformats/qtspeech）或 Rust 方案；PDFium 跑通；EPUB 两种渲染原型对比；测参考基线（qView/Sumatra 内存启动）；出关键界面风格板/设计稿 | `docs/BENCHMARKS.md`、`docs/DECISIONS.md`、`docs/UI-DESIGN.md`、原型 | 能在 Win 构建并渲染 PDF/图片/EPUB 样本；确定 EPUB 路线与最终技术栈；界面设计稿确认 |
| **M1 图片模式** | qView 基础 + 鼠标点击换页 + 旋转/镜像/动图/预加载/历史/幻灯片 | 可运行图片阅读器 | 点击换页/拖动/双击互不误触；大图/多图切换性能达标 |
| **M2 PDF 模式** | 渲染/翻页/缩放/连续/目录/搜索/复制/主题/记忆位置/密码/链接 | PDF 阅读器 | 1000 页样本、中文 PDF、加密 PDF、扫描件测试通过 |
| **M3 电子书 MVP** | EPUB/TXT 解析、书架、目录、字体主题、进度、书签、书内搜索 | 电子书阅读器 | 中文/日文/图文 EPUB 样本保真可接受；性能达标 |
| **M4 电子书增强** | 高亮/笔记、双栏/滚动、CBZ/CBR、TTS、统计、缩略图/多标签 | 功能版 | 高亮定位稳定；TTS 三平台可用；漫画包可读 |
| **M5 打磨与发布** | 三平台打包与 CI（windows-latest / macos-latest / ubuntu-latest：Windows 安装器/便携 zip、macOS dmg+公证或说明、Linux AppImage/deb/Flatpak 可选）、文件关联、i18n、UI 走查、文档、Release | v1.0.0 | 三平台验收矩阵全绿或未测项明示；第三方许可清单齐全；PDF 界面美观走查通过 |

### 5.9 验收矩阵

- **图片**：BMP/GIF/JPEG/PNG/TIFF/WebP（+AVIF/ICO/SVG）；动图控制；超大图（≥ 50 MP）；损坏文件；透明通道/ICC 色彩；鼠标左/右键/区域/侧键换页；拖动/双击不冲突；旋转/镜像；幻灯片；最近文件；命令行/拖放/文件关联。
- **PDF**：单页/连续/双页；缩放/旋转；目录；搜索（中文/英文/正则? 至少关键词）；文本选择复制；链接；加密；大文件；扫描件（大图）；主题；记忆位置；多标签；窗口缩放重排。
- **电子书**：EPUB2/EPUB3；中文/英文/日文（ruby）；带图/表格/脚注/嵌入字体；TXT 编码（UTF-8/GBK/UTF-16）；CBZ/CBR；损坏/缺章文件；书签/高亮/笔记持久化；主题/字体/边距/行距/双栏/滚动；TTS；统计；导入/移除。
- **平台**：Windows 10/11；macOS 13–15（Apple Silicon/Intel，公证或说明）；Ubuntu 24.04/Fedora/Arch（X11/Wayland）；100%–200% DPI；多显示器；触控板/鼠标；键盘快捷键全操作。
- **性能**：§5.7 全项；内存泄漏（反复开关文档 100 次 RSS 不持续增长）。

### 5.10 风险与对策

| 风险 | 影响 | 对策 |
|---|---|---|
| EPUB 排版保真度不足（CSS/字体/ruby/分页） | 电子书体验差 | M0 用真实样本对比 litehtml 自研 vs QTextDocument；明确支持子集；不支持项降级提示；后续迭代 |
| 「轻量化」与功能量矛盾 | 内存/体积超标 | 明确预算；避免 WebEngine/Electron；懒加载/缓存上限；M0 基准对比 qView/Sumatra；必要时转 Rust 方案 |
| Qt LGPLv3 合规 | 许可风险 | 动态链接、附声明、不静态链接、允许替换；发布检查清单 |
| PDFium 构建/分发 | 跨平台构建难 | 使用官方预编译/自建脚本固定版本；CI 缓存；记录版本与许可 |
| 大文件/损坏文件崩溃 | 体验/安全 | 后台解码、异常捕获、大小上限、模糊测试样本 |
| macOS 公证/签名无证书 | 用户打不开 | 文档说明右键打开；后续申请证书 |
| 字体/词典/漫画解压库许可 | 合规 | 逐项核对写入 THIRD-PARTY-NOTICES；只用宽松许可组件 |
| 范围膨胀（做成 Aquile 全功能） | 延期 | 按 MVP/P1/P2 表分阶段；同步/词典/注释放后面 |

### 5.11 待确认问题

1. 平台范围（已确认）：Windows / macOS / Linux 多系统版本；发布节奏是 Windows 先行还是三端同步？（macOS/Linux 需 CI 或对应机器）
2. 技术栈是否接受 C++ + Qt6（LGPL 动态链接）？还是坚持纯 MIT/无 Qt（Rust+Slint）？（本机已装 Qt 6.8.3 MinGW 套件）
3. 三种模式是一个应用（按文件类型自动切换）还是三个独立小程序？建议一个应用 + 多标签。
4. 图片模式「鼠标点击换页」的默认布局：左右键（推荐）还是左右区域？是否允许用户关闭？
5. PDF 是否需要注释/高亮/打印/表单？默认按「基础优先」：v1 不做注释，打印 P2。
6. 电子书格式优先级：EPUB + TXT 先行，CBZ/CBR 其次，MOBI/AZW3/FB2 是否必须？
7. 是否需要 TTS 朗读、词典翻译、阅读统计、跨设备同步？哪些进 v1？
8. 是否要支持 macOS 公证/Windows 签名（需要证书）？
