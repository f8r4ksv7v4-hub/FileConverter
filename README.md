# FileConverter

本地文件转换工具：把文件拖到桌面悬浮圆盘上，选一个目标格式就能转换。文档、图片、音视频、PDF、PPT 都在一个轮盘里搞定，所有转换在本机完成，文件不会上传到任何服务器。

macOS 原生版与 Windows 版都有，界面与操作逻辑一致。

---

## 中文文档

### 概览

FileConverter 常驻桌面：一个紫粉黄渐变的小圆点停在屏幕顶部中央，把文件拖上去就展开格式圆盘，松手即转换。结果保存在原文件旁边，不会覆盖已有文件。

支持的转换范围：

- **文档**：docx / doc / txt / md / html / rtf 等互转，Word 转 PDF 保真输出，PPTX 与 XLSX 可导出 Markdown
- **图片**：PNG / JPEG / HEIC / WEBP / TIFF / BMP / GIF 等互转，以及裁剪、压缩、去背景、加水印、涂黑遮挡、调色
- **音视频**：常见音频与视频格式互转、压缩体积
- **PDF**：合并、压缩、清除元数据、旋转、按页拆分；PDF 转图片 / 文本 / Markdown / Word
- **组合输出**：多张图片合并为一个 PDF 或 PPTX，多个 PPT 合并为一个，多个 PDF 合并为一个

隐私：纯本地转换，不联网上传、不收集文件内容。

### 界面预览

<p align="center">
  <img src="docs/screenshots/01-wheel-standby.png" alt="待机圆盘" width="480"><br>
  <sub><b>1. 待机圆盘</b> — 启动后桌面上只有一个小圆点，平时几乎感觉不到它的存在。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/02-wheel-formats.png" alt="格式圆盘" width="440"><br>
  <sub><b>2. 格式圆盘</b> — 拖入文件后按类型列出可转的目标格式，悬停高亮，松手即转换。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/03-wheel-image-formats.png" alt="图片格式圆盘" width="520"><br>
  <sub><b>3. 图片格式圆盘</b> — 中央显示图片缩略图，环形排列可选格式，右侧另设「单独编辑」入口。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/04-wheel-image-tools.png" alt="图片工具环" width="520"><br>
  <sub><b>4. 图片工具环</b> — 中央显示文件体积与格式，环绕压缩、元数据、编辑、标注、加背景、裁剪等工具。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/05-panel-image-list.png" alt="多图列表" width="560"><br>
  <sub><b>5. 多图列表与逐张输出</b> — 一次拖入多张图片时逐条列出，可分别设定参数逐张输出，也可一键合并。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/06-panel-markup.png" alt="标记涂黑" width="560"><br>
  <sub><b>6. 标记涂黑</b> — 选择遮挡颜色与深浅后在图上直接涂抹，用来遮住证件号、金额等敏感信息。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/07-panel-merge-sort.png" alt="排序合并" width="560"><br>
  <sub><b>7. 排序后合并为 PDF</b> — 合并前拖拽调整顺序，可随时追加文件，确认后按当前顺序输出。</sub>
</p>

### 功能一览

**文档互转**
- Word 转 PDF：保留封面、下划线、图片位置，输出可直接发送的 PDF。
- 文档格式互转：docx / doc / txt / md / html / rtf 之间互相转换。
- PPTX 转 PDF、XLSX 转 PDF：整份文件输出为 PDF。
- Markdown 导出：PPTX、XLSX、PDF 可转成 md 文本。

**图片工具与格式转换**
- 图片格式互转：PNG / JPEG / HEIC / WEBP / TIFF / BMP / GIF，可设置质量与尺寸。
- 压缩体积：在画质可接受的前提下把大图压小。
- 裁剪与缩放：手动裁剪，或一键缩放到 50%。
- 加背景：给透明图片配纯色或自定义底色，适合做证件照、商品图。
- 标注与涂黑：矩形遮挡、自由划线、橡皮擦、多个可拖动水印，用来遮盖或标记。
- 调色与去背景：调整色彩、去背景得到透明图。
- 清除元数据：去掉拍摄地点、设备等信息后再分享。

**音视频格式**
- 常见音频与视频格式互转，按体积或画质需求压缩。

**PDF 工具**
- 合并多个 PDF，压缩体积，清除元数据，旋转 90°，按页拆分。
- PDF 转图片、纯文本、Markdown 或 Word。
- 多张图片合并成一个 PDF。

**PPT 与合并排序**
- 多个 PPT 一次性合并为一个文件，合并前可拖拽排序。
- 一次拖入多张图片时逐张输出（各自设定参数），或合并为单个 PDF / PPTX。

**其他**
- 中英双语界面，一键切换即时生效。
- 检查更新与自动更新，新版本直接替换旧版应用。

### 使用方法

macOS 与 Windows 的操作思路相同：**拖入文件 → 在圆盘上选格式或工具 → 结果保存在原文件旁边**。

#### 一、唤出圆盘

1. 启动 FileConverter.app，主窗口会自动打开，同时屏幕顶部中央出现一个悬浮小圆点。
2. 有两种唤出方式，任选其一：
   - **感应区**：把光标移到屏幕顶部中央（小圆点所在位置）附近，圆盘会自动展开。
   - **直接拖入**：在访达里拖起文件，拖到小圆点上，圆盘随即展开。
3. 关闭主窗口不影响使用，小圆点与拖拽响应一直有效；需要主窗口时点 Dock 图标，或用菜单栏「文件」→「新窗口」。

#### 二、一级圆盘：选目标格式

- 圆盘按拖入文件的类型列出所有可转目标格式，光标悬停即高亮。
- **松开鼠标即开始转换**；松手前把文件拖离圆盘，圆盘收起，什么都不会发生。
- 拖入图片时圆盘中央显示缩略图，另有「单独编辑」入口。

#### 三、二级工具环：选处理方式

- **图片工具**：拖入图片后，把光标停在某个格式按钮上约半秒，展开工具环 —— 压缩、清除元数据、调色、水印、加背景、裁剪、涂黑。
- **PDF 合并**：拖入多个 PDF，停在合并块上进入合并面板，可继续追加文件（少于 2 个文件时会提示）。
- **图片合并**：拖入多张图片并选择「合并为 PDF / PPTX」进入合并面板。
- 光标划过按钮有轻微震动反馈，是正常的交互提示，可在设置中关闭音效反馈。

#### 四、三级面板：参数与输出

- 面板里可设置质量、尺寸、遮挡颜色、水印位置等，面板随屏幕大小自适应缩放。
- 结果保存在**原文件所在文件夹**，文件名不变、只换扩展名（`报告.docx` → `报告.pdf`）。
- 同名文件已存在时自动加序号（`报告 (1).pdf`），**不会覆盖**任何已有文件。
- 转换完成后点小圆点，或在主窗口任务列表里点「在访达中显示」，即可定位输出文件。

#### 五、PPT 合并与逐张输出排序

- **多个 PPT 合并**：一次性拖入多个 PPTX，在合并面板中拖拽调整顺序，确认后输出一个文件。
- **图片逐张输出**：拖入多张图片，选「逐张输出」后可为每张单独设定格式与参数；选「合并」则按当前列表顺序合成一个 PDF 或 PPTX。
- 两种面板都支持随时「增加文件」追加，顺序即最终输出顺序。

#### 六、设置项说明

打开方式：主窗口 → 设置（齿轮）。

- **外观**：液态玻璃 / 毛玻璃 × 有光晕 / 无光晕，共四档，切换立即生效；液态玻璃需 macOS 26 及以上，旧系统自动按毛玻璃呈现。
- **拖拽修饰符**：决定拖入文件时要按住哪个键才唤出圆盘，可选 无 / Shift / Option / Option + Shift / Command。默认「无」表示任意拖拽都会唤出；建议改成 Shift 或 Option，这样把文件拖到访达、浏览器、聊天窗口时不会被圆盘截获。
- **登录时启动**：开机自动在后台待命（需先把 App 放进「应用程序」文件夹）。
- **自动检查更新**：启动时自动检查，有新版提示，已是最新则静默；也可在「关于」里手动检查。
- **音效反馈 / 隐藏 Dock 图标**：按习惯开关。
- **格式**：按扩展名单独设置转换质量、是否保留元数据、图片压缩尺寸。

### 安装与首次打开

**macOS**
1. 从 [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/latest) 下载 `FileConverter-4.9-macOS.zip`，解压后把 `FileConverter.app` 拖进「应用程序」。
2. 首次打开若提示「无法验证开发者 / 无法检查是否含恶意软件」，这是未做 Apple 付费公证的正常提示，任选一种方式打开：
   - 在「访达」中找到 App，按住 Control 点按（或右键）→「打开」→ 再次点按「打开」。之后系统会记住，可以直接双击。
   - 或打开「系统设置」→「隐私与安全性」，在「安全性」区域点「仍要打开」，输入登录密码确认（该按钮在尝试打开后一小时内可用）。
3. **从旧版本升级不需要重新授权**（v4.1 起已移除所有输入监控与辅助功能权限申请）。只有当你在用 v4.0 及更早版本时，升级后才需要到系统设置里重新勾选一次权限。

**Windows**
1. 从 [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v2.0-windows) 下载 `FileConverter-2.0-windows.exe`（自包含单文件），双击即可运行，无需安装。
2. 首次运行若提示「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」。程序常驻托盘，双击托盘图标可打开设置。

### 系统要求与可选依赖

- **macOS 13 或更高版本**，Intel 与 Apple Silicon 通用（universal）；液态玻璃外观需 macOS 26 及以上。
- **Windows 10 / 11（64 位）**。
- 基础转换开箱可用。以下格式需要额外组件，缺失时转换会提示，也可点主窗口顶部的扳手按钮（依赖检查）一键安装：
  - 音视频转换与压缩：需要 `ffmpeg`
  - 图片转 WEBP：需要 `cwebp`
  - Office 文档转 PDF / Markdown 的高保真输出：需要 LibreOffice（未安装时用内置引擎，效果略简）
  - PDF 转 Word：需要 Python 库 `pdf2docx`
- 一键安装依赖需要本机已装 Homebrew；也可以手动安装：

```bash
brew install ffmpeg webp
brew install --cask libreoffice
python3 -m pip install --user pdf2docx
```

### 常见问题

- **拖文件唤不出圆盘**：确认 App 正在运行；确认是否设了拖拽修饰符（设了 Shift 就要按住 Shift 拖）；仍无效时退出 App 重新打开。
- **转换失败或提示缺少组件**：点主窗口顶部扳手按钮运行依赖检查，按提示安装对应组件。
- **Office 文档转 PDF 排版走样**：安装 LibreOffice 后重试，保真度会明显提升。
- **大文件转换很慢**：视频转码与大体积 PDF 处理本身耗时，转换期间可以继续用电脑，任务完成后会提示；建议先压缩再转换。
- **Dock 里找不到图标**：开启了「隐藏 Dock 图标」，用菜单栏「文件」→「新窗口」打开主窗口，或到设置里关掉该项。
- **「登录时启动」开启失败**：先把 App 放进「应用程序」文件夹再开启。
- **想彻底避免 Gatekeeper 提示**：需要 Apple 付费开发者账号签名并公证，当前免费分发方式下无法规避，按上面「首次打开」的方式处理一次即可。

### 更新记录

近期用户可感知的变化，完整历史见 [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases)。

**v4.9**
- 拖文件唤出圆盘的判定重做：久置不用之后，按住修饰键拖文件依然能唤出圆盘。
- 松开文件或没按修饰键时不会再误弹，鼠标靠近屏幕顶部也不会反复弹出。
- 这一版为当前稳定版本，把文件拖到圆盘上即可开始转换。

**v4.4**
- 系统深色模式下按钮与文字清晰可读，浅色模式完全不变。
- 关闭主窗口或久置之后，按住修饰键拖文件依然能唤出圆盘。

**v4.1**
- 升级后不必再去系统设置重新勾选权限。
- 鼠标移到屏幕顶部中央即可唤出圆盘；展开、选中与拖拽排序都有触感反馈。

**v4.0**
- 界面全面重做，圆盘、工具环、面板与设置页风格统一。
- 外观四档可选，面板自动放大并避开刘海，新增 PPT 多文件合并与 Command 作为拖拽修饰键。

### 反馈与许可

- 问题反馈：[Issues](https://github.com/f8r4ksv7v4-hub/FileConverter/issues)
- 支持作者：[爱发电](https://afdian.com/a/xzy_projects) · [GitHub Sponsors](https://github.com/sponsors/f8r4ksv7v4-hub)
- 作者：Xzy
- 许可：MIT

---

<a id="english-documentation"></a>

## English Documentation

### Overview

FileConverter sits on your desktop: a small dot at the top centre of the screen. Drop files on it and a format wheel opens — pick a target format, release, done. Output lands next to the original file and never overwrites anything.

Everything runs on your Mac or PC. No uploads, no accounts, no file contents collected.

What it converts:

- **Documents**: docx / doc / txt / md / html / rtf both ways, Word to PDF with layout intact, PPTX and XLSX to Markdown
- **Images**: PNG / JPEG / HEIC / WEBP / TIFF / BMP / GIF conversion, plus crop, compress, remove background, watermark, black-out marks and colour adjustment
- **Audio and video**: common formats both ways, with size compression
- **PDF**: merge, compress, strip metadata, rotate, split by page; PDF to images / text / Markdown / Word
- **Combined output**: several images into one PDF or PPTX, several PPT decks into one, several PDFs into one

### Screenshots

<p align="center">
  <img src="docs/screenshots/01-wheel-standby.png" alt="Idle wheel" width="480"><br>
  <sub><b>1. Idle wheel</b> — On launch there is just one small dot on the desktop, barely noticeable until you need it.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/02-wheel-formats.png" alt="Format wheel" width="440"><br>
  <sub><b>2. Format wheel</b> — Lists every target format for the file you dragged in. Hover to highlight, release to convert.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/03-wheel-image-formats.png" alt="Image format wheel" width="520"><br>
  <sub><b>3. Image format wheel</b> — Shows a thumbnail in the centre, formats around it, and an "edit separately" entry on the right.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/04-wheel-image-tools.png" alt="Image tool ring" width="520"><br>
  <sub><b>4. Image tool ring</b> — File size and format in the centre, with compress, metadata, edit, annotate, background and crop around it.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/05-panel-image-list.png" alt="Image list panel" width="560"><br>
  <sub><b>5. Multiple images</b> — Drop several images at once, tune each one for separate output, or merge them in a single click.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/06-panel-markup.png" alt="Black-out markup" width="560"><br>
  <sub><b>6. Black-out markup</b> — Pick a colour and opacity, then paint over ID numbers or amounts before sharing.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/07-panel-merge-sort.png" alt="Merge and sort" width="560"><br>
  <sub><b>7. Sort then merge to PDF</b> — Reorder by dragging, add more files at any time, then confirm to export in that order.</sub>
</p>

### Features

**Document conversion**
- Word to PDF keeps the cover, underlines and image placement, so the result is ready to send.
- Converts between docx / doc / txt / md / html / rtf.
- PPTX to PDF and XLSX to PDF: the whole file becomes one PDF.
- Markdown export: PPTX, XLSX and PDF can be turned into md text.

**Image tools and formats**
- Image conversion across PNG / JPEG / HEIC / WEBP / TIFF / BMP / GIF with adjustable quality and size.
- Compress large images while keeping acceptable visual quality.
- Crop by hand, or scale down to 50% in one click.
- Add a solid or custom background behind transparent images — handy for ID photos and product shots.
- Annotate and black out: rectangles, freehand lines, eraser, and multiple draggable watermarks.
- Adjust colour, or remove the background for a transparent result.
- Strip metadata before sharing: no shooting location or device details left inside.

**Audio and video**
- Convert between common audio and video formats, compressed to the size or quality you need.

**PDF tools**
- Merge, compress, strip metadata, rotate 90° and split by page.
- PDF to images, plain text, Markdown or Word.
- Merge several images into a single PDF.

**PPT and merge ordering**
- Merge multiple PPT decks into one file, reordering before you commit.
- Drop several images to export them one by one with their own settings, or merge them into one PDF / PPTX.

**Other**
- Bilingual interface, Chinese and English, switched instantly.
- Update checks with automatic updates that replace the old app for you.

### Usage

macOS and Windows work the same way: **drag a file in → pick a format or tool on the wheel → the result is saved next to the original file**.

#### 1. Summoning the wheel

1. Launch FileConverter.app. The main window opens and a small floating dot appears at the top centre of the screen.
2. Bring the wheel up in either way:
   - **Sensor area**: move the pointer near the dot at the top centre and the wheel unfolds.
   - **Drop in**: drag files from Finder onto the dot and the wheel opens around them.
3. Closing the main window changes nothing — the dot and drag response stay active. Reopen the window from the Dock icon or menu bar → File → New Window.

#### 2. First level: pick a format

- The wheel lists every target format available for the dragged file type; hovering highlights it.
- **Releasing the mouse starts the conversion.** Drag the file away before releasing and the wheel closes with nothing changed.
- For images, the wheel shows a thumbnail in the centre plus an "edit separately" entry.

#### 3. Second level: pick a tool

- **Image tools**: rest the cursor on a format button for about half a second and the tool ring opens — compress, strip metadata, colour, watermark, background, crop, black out.
- **PDF merge**: drop several PDFs, hover the merge tile to open the merge panel and keep adding files (you are prompted if there are fewer than two).
- **Image merge**: drop several images and choose "merge to PDF / PPTX" to open the merge panel.
- A light haptic tick when the cursor crosses a button is normal feedback; the sound effect can be turned off in Settings.

#### 4. Third level: parameters and output

- Set quality, size, black-out colour, watermark position and so on; panels scale with your screen.
- Output is saved in **the folder of the original file**, same name with a new extension (`report.docx` → `report.pdf`).
- If a file with that name exists, a number is appended (`report (1).pdf`) — **nothing is ever overwritten**.
- When it finishes, click the dot, or use "Show in Finder" in the main window task list, to reveal the result.

#### 5. PPT merge and per-file output ordering

- **Merging decks**: drop several PPTX files at once, drag to reorder in the merge panel, confirm to produce one file.
- **Per-file image output**: drop several images and choose per-file output to set format and parameters for each; choose merge to combine them into one PDF or PPTX in list order.
- Both panels accept "add files" at any time, and the order you see is the order you get.

#### 6. Settings

Open with the gear button in the main window.

- **Appearance**: Liquid Glass or Frosted Glass, each with glow on or off — four options, applied instantly. Liquid Glass needs macOS 26 or later; older systems show frosted glass.
- **Drag modifier**: which key you must hold while dragging for the wheel to appear — None / Shift / Option / Option + Shift / Command. "None" means any drag summons it. Setting Shift or Option is recommended so drops into Finder, browsers and chat windows are never intercepted.
- **Launch at login**: keeps the app ready in the background (put it in Applications first).
- **Check for updates**: checked at launch, a prompt appears when there is a new version, silent when you are up to date; also available under About.
- **Sound feedback / hide Dock icon**: toggle as you prefer.
- **Formats**: per-extension quality, metadata retention and image compression size.

### Installation and first launch

**macOS**
1. Download `FileConverter-4.9-macOS.zip` from [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/latest), unzip it and drag `FileConverter.app` into Applications.
2. If macOS says the developer cannot be verified, that is expected for an app without paid notarisation. Either:
   - In Finder, Control-click (or right-click) the app → Open → Open again. macOS remembers the exception and later launches are a normal double-click.
   - Or open System Settings → Privacy & Security, find the Security section and click "Open Anyway", then confirm with your password (available for an hour after a blocked launch).
3. **Upgrading from an older version needs no re-authorisation** — since v4.1 the app requests no Input Monitoring or Accessibility permissions at all. Only if you are still on v4.0 or earlier do you need to re-tick the permission once after upgrading.

**Windows**
1. Download `FileConverter-2.0-windows.exe` from [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v2.0-windows) — a self-contained single file — and double-click it. No installation needed.
2. If SmartScreen says "Windows protected your PC", choose More info → Run anyway. The app lives in the tray; double-click the tray icon for Settings.

### Requirements and optional components

- **macOS 13 or later**, universal build for Intel and Apple Silicon; Liquid Glass appearance needs macOS 26 or later.
- **Windows 10 / 11 (64-bit)**.
- Basic conversions work out of the box. These formats need extra components; the app tells you when one is missing, and the wrench button (dependency check) in the main window installs them in one click:
  - Audio and video conversion: `ffmpeg`
  - Image to WEBP: `cwebp`
  - High-fidelity Office to PDF / Markdown: LibreOffice (a built-in engine is used otherwise, with slightly simpler output)
  - PDF to Word: the Python package `pdf2docx`
- One-click installation needs Homebrew; you can also install manually:

```bash
brew install ffmpeg webp
brew install --cask libreoffice
python3 -m pip install --user pdf2docx
```

### Troubleshooting

- **The wheel does not appear when dragging**: make sure the app is running, check whether a drag modifier is set (Shift means you must hold Shift), and relaunch the app if it still fails.
- **Conversion fails or a component is missing**: run the dependency check from the wrench button and install what it lists.
- **Office to PDF looks off**: install LibreOffice and retry — fidelity improves noticeably.
- **Large files are slow**: video transcoding and heavy PDFs take time by nature. You can keep using the machine; the app tells you when the task is done. Compressing first usually helps.
- **No Dock icon**: "Hide Dock icon" is on. Use menu bar → File → New Window, or turn the option off in Settings.
- **"Launch at login" fails to enable**: move the app into Applications first.
- **Avoiding the Gatekeeper prompt entirely**: that requires a paid Apple Developer certificate and notarisation; with the current free distribution, handle it once as described above.

### Release notes

User-visible changes recently; see [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases) for the full history.

**v4.9**
- The drag-to-summon check is rebuilt: after the app sits idle, a modifier-drag still brings the wheel up.
- Releasing the file or dragging without the modifier no longer triggers it, and the pointer near the top edge no longer pops it up repeatedly.
- This is the current stable release; drop a file on the wheel to convert.

**v4.4**
- Buttons and text are readable in system Dark mode; Light mode is unchanged.
- The wheel still appears on a modifier-drag after closing the main window or leaving the app idle for hours.

**v4.1**
- No need to re-check permissions in System Settings after upgrading.
- Move the pointer to the top centre to summon the wheel; haptic feedback on expanding, selecting and drag-to-sorting.

**v4.0**
- Redrawn interface: wheel, tool rings, panels and Settings share one style.
- Four appearance options, panels scale up and clear the notch, plus multi-file PPT merge and Command as a drag modifier.

### Feedback and licence

- Report a problem: [Issues](https://github.com/f8r4ksv7v4-hub/FileConverter/issues)
- Support the author: [Afdian](https://afdian.com/a/xzy_projects) · [GitHub Sponsors](https://github.com/sponsors/f8r4ksv7v4-hub)
- Author: Xzy
- Licence: MIT
