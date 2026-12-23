# FileConverter

<p align="center">
  <a href="#中文文档"><b>中文</b></a> ·
  <a href="#english-documentation"><b>English</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS%2013%2B%20%7C%20Windows%2010%2F11-lightgrey" alt="Platform: macOS 13+ / Windows 10-11">
  <img src="https://img.shields.io/badge/macOS-SwiftUI%20%2B%20AppKit-blue" alt="macOS: SwiftUI + AppKit">
  <img src="https://img.shields.io/badge/Windows-C%23%20WPF-purple" alt="Windows: C# WPF">
  <img src="https://img.shields.io/badge/language-%E4%B8%AD%E6%96%87%20%2F%20English-green" alt="中文 / English">
  <img src="https://img.shields.io/github/v/release/f8r4ksv7v4-hub/FileConverter?label=release&color=orange" alt="Release">
  <img src="https://img.shields.io/badge/license-MIT-brightgreen" alt="License: MIT">
</p>

<a id="中文文档"></a>

## 中文文档

FileConverter 是一款跨平台本地文件转换工具，提供 macOS 原生版与 Windows 版双平台支持，采用原生技术栈打造（macOS 基于 SwiftUI + AppKit，Windows 基于 C# WPF），所有转换均在本地完成，不上传云端，保护你的文件隐私。

> 本项目由 **f8r4ksv7v4-hub** 原创开发与维护，界面与全部交互均为原创设计。仓库仅提供说明文档与官方安装包，不提供源码。

- **English documentation**: [English Documentation](#english-documentation)

**macOS 版**：FileConverter 是一款 macOS 本地文件转换工具，基于 SwiftUI + AppKit 完全原创开发，未借鉴其他同类工具，所有转换均在本地完成，不上传云端，保护你的文件隐私。界面采用原创独特 UI 设计：桌面悬浮小圆点交互，拖入文件即展开紫粉黄三色渐变光晕的圆盘轮盘，磨砂半透明气泡按钮，深色毛玻璃界面（v4.0 起在 macOS 26 / 27 上呈现系统原生液态玻璃）——全部视觉与交互均为原创设计，随手即用、细节拉满。

> **v4.4 亮点**：系统深色模式下的按钮与文字可读性全面修正——新增深色压暗层与深色专用品牌渐变衬底，白字最低对比度从 1.53:1 提升到 4.75:1 · 浅色模式零改动，液态玻璃的通透观感保留 · 唤醒链路沿用 v4.3 的根因修复（进程级单例持有面板与监视器，关闭主窗口不再失效）· 界面与交互沿用 v4.0 的全面 UI 升级与 macOS 26 / 27 液态玻璃（Liquid Glass）。

**主要功能**：

- **格式转换**：拖拽文件到桌面悬浮轮盘，选择目标格式即可本地转换，支持常见文档、图片、音视频等格式互转
- **文档处理**：docx→PDF 保真转换；PPTX / XLSX 转 Markdown；PPTX→PDF
- **PDF 工具**：PDF 合并、压缩、清除元数据、旋转、按页拆分；PDF 转图片 / 文本 / Markdown / Word；多张图片可合并为单个 PDF / PPTX
- **图片工具**：裁剪、加背景、涂黑标记（矩形遮挡 / 自由划线 / 橡皮擦涂抹）、添加水印（可拖动位置、支持多个）、调整色彩
- **中英双语**：界面一键切换中文 / English，即时生效
- **悬浮球交互**：桌面悬浮小圆点，拖入可转换文件即展开为功能轮盘
- **自动更新**：基于 GitHub Releases 自动检查并下载安装新版本

macOS 版的文档类转换（如 docx→PDF 高保真排版、Office 文档转 Markdown / PDF 等）由内置 LibreOffice headless 引擎驱动，并经过字体映射、排版修复、串行调度与超时回收等深度优化，转换保真度和稳定性远强于普通开源转换器。其中 PPTX / XLSX 转 Markdown 走原生 OOXML 解析，保留文本与表格结构。

**Windows 版**：作为运行在 Windows 系统的 FileConverter 风味版，基于 FileFlipper（MIT 开源协议）融合 Mac 版 FileConverter 的设计与交互开发，采用 C# WPF 实现，UI 与操作逻辑与 macOS 版保持一致（紫粉黄三色渐变光晕、磨砂半透明气泡圆盘轮盘、深色毛玻璃界面），所有转换同样在本地完成，不上传云端，保护你的文件隐私。

具体功能：

- **图片互转**：jpg / png / webp / bmp / gif / heic 等格式互转；图片工具含裁剪、压缩、清理元数据、缩放 50%、旋转、黑白、一键去背景
- **PDF 工具**：PDF 转图片 / 文本 / Markdown / Word；PDF 合并、压缩、清理元数据、旋转、按页拆分
- **文档转换**：docx / md / txt / html / rtf 等互转；PPTX→PDF / Markdown；XLSX→PDF
- **音视频**：压缩与格式转码
- **OCR 文字识别**：从图片 / PDF 中提取文字
- **操作方式与 Mac 版一致**：拖拽文件到屏幕顶部中央的悬浮轮盘即展开格式圆盘（默认任意拖拽触发，可改为 Shift / Alt / Alt + Shift）；按住 Ctrl 拖拽切换到工具轮盘，松手未投放自动隐藏
- **托盘常驻 + 右键「发送到」快捷入口**：自包含单文件，无需安装 .NET，Windows 10 / 11 直接运行

### 界面与功能预览

> 以下均为 **v4.0 实机界面**（macOS 27，液态玻璃外观）。v4.0 是项目发布以来的第一次全面 UI 升级，从圆盘、面板到设置页全部重绘；v4.1 未改动界面，只重写唤醒逻辑并接入触感反馈；v4.3 未改动界面，只修复唤醒链路的宿主生命周期问题；v4.4 只调整系统深色模式下按钮与文字的可读性（压暗衬底、渐变降亮），布局、控件位置与浅色模式均与 v4.0 一致，因此截图仍可代表当前外观。

<p align="center">
  <img src="docs/screenshots/01-wheel-standby.png" alt="待机圆盘" width="480"><br>
  <sub><b>① 待机圆盘</b> —— 启动即用：桌面上只留一个小圆点，不挡视线、不占 Dock 空间；把文件拖到它上面，圆盘就地展开，松手即开始转换。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/02-wheel-formats.png" alt="格式圆盘" width="440"><br>
  <sub><b>② 格式圆盘</b> —— 按拖入文件的类型列出全部可转目标格式（PNG / JPEG / HEIC / PDF / GIF …），悬停高亮、松手即转，不必打开任何菜单或对话框。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/03-wheel-image-formats.png" alt="图片格式圆盘" width="520"><br>
  <sub><b>③ 图片格式圆盘</b> —— 拖入图片时中央直接显示缩略图，环形排列一次性选定的目标格式，另设「单独编辑」入口，可直接进入编辑流程而不必先转换。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/04-wheel-image-tools.png" alt="图片工具环" width="520"><br>
  <sub><b>④ 图片工具环</b> —— 圆盘中央显示源文件体积与格式（如图中 6.9 MB · PNG），环绕压缩、元数据、编辑、注释、加背景、裁剪、标记等工具，右下另置逐张输出与返回。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/05-panel-image-list.png" alt="多图列表与逐张输出" width="400"><br>
  <sub><b>⑤ 多图列表与逐张输出</b> —— 一次拖入多张图片时列出全部条目（图中 3 张），可「逐张输出」分别设定参数，也可一键「合并」为单个文件。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/06-panel-markup.png" alt="标记涂黑面板" width="320"><br>
  <sub><b>⑥ 标记涂黑面板</b> —— 选定遮挡颜色与深浅后直接在图上涂抹，用于遮盖证件号、头像、金额等敏感信息；面板随屏幕自适应缩放，不会超出可视区域。</sub>
</p>

<p align="center">
  <img src="docs/screenshots/07-panel-merge-sort.png" alt="排序后合并为 PDF" width="320"><br>
  <sub><b>⑦ 排序后合并为 PDF</b> —— 合并前可拖拽调整文件顺序，随时「增加文件」追加，确认「合并为 PDF」即按当前顺序输出。</sub>
</p>

### ⚠️ 首次安装提示（重要）

由于应用采用 **ad-hoc 签名**（未申请 Apple Developer ID 公证），首次启动时 macOS 的 Gatekeeper 安全机制可能会拦截并提示 **「无法检查 App 是否包含恶意软件」** 或 **「来自身份不明的开发者」**。这是未公证 App 的常规提示，并非应用本身存在问题。

请按以下任一种 **Apple 官方支持的方式** 打开：

**方式一（推荐）：右键菜单打开**

1. 在「访达」中找到 `FileConverter.app`（请勿通过启动台操作）
2. **按住 Control 键点按**（或右键）App 图标
3. 在弹出的快捷菜单中选择 **「打开」**
4. 再次点按 **「打开」** 确认

此后应用会被保存为安全性例外，之后即可像普通 App 一样直接双击打开。

**方式二：在系统设置中允许**

1. 先直接双击尝试打开（会被阻止）
2. 打开 **「系统设置」→「隐私与安全性」**，向下滚动到 **「安全性」** 区域
3. 点按 **「仍要打开」** 按钮（该按钮在你尝试打开 App 后 **一小时内** 可用）
4. 输入你的登录密码，点按「好」

应用会被保存为安全性设置的例外项，今后双击即可正常打开。

> 说明：以上步骤出自 [Apple 官方支持文档](https://support.apple.com/zh-cn/guide/mac-help/mchleab3a043/mac) 与 [打开来自身份不明开发者的 Mac App](https://support.apple.com/guide/mac-help/mh40616/mac)。如果你对安全性有任何疑虑，欢迎通过 Issues 反馈，也可以自行检查源码后决定是否使用。

### ⚠️ 升级后需要重新授权（仅适用于 v4.0 及更早版本）

> **v4.1 起不再需要这一步**：v4.1 移除了 CGEventTap 事件监听与全部「输入监控」「辅助功能」权限申请（该链路在 v4.3 进一步精简为纯内存判定），升级后无需重新授权。本节仅作为历史说明保留，供仍在使用 v4.0 及更早版本的用户参考。

在 v4.0 及更早版本中，本应用采用 **ad-hoc 签名**，每次重新构建或发布新版本，App 的签名指纹（`cdhash`）都会变化。macOS 的权限记录是**绑定签名指纹**的，因此升级后原有的 **「输入监控」** 与 **「辅助功能」** 授权会随之失效。

失效时系统设置里看起来**仍然是勾选状态**，但 macOS 已不再把键盘/鼠标事件派发给 App，典型表现是：

- 升级后按住 Shift（或你设置的拖拽修饰键）拖文件，轮盘不出现
- 鼠标松开后拖拽状态残留，需要重启 App 才恢复

**恢复步骤（三步缺一不可）：**

1. 打开 **「系统设置」→「隐私与安全性」→「输入监控」**，把 FileConverter 的勾选**取消后再重新勾上**（若列表里没有该项，点「+」选择 `/Applications/FileConverter.app`；若有旧记录，用「−」删除后重新添加）
2. 同样在 **「辅助功能」** 里复查一遍勾选状态
3. **退出并重新打开 FileConverter**（仅重新勾选不重启、或仅重启不重新勾选都不起作用）

> v3.8 起 App 会做权限一致性自检：若发现事件监听已装好却长期收不到任何事件，会弹窗提示并可直接跳转到「输入监控」设置面板。授权动作本身必须由你手动完成，任何 App 都无法自行恢复。

**彻底免除这一步的方案**：使用 Apple Developer ID 签名并完成公证（需付费开发者账号），签名指纹在版本间保持稳定，升级后无需重新授权，也不会再出现 Gatekeeper 提示。当前免费分发方式下，这一步重新授权是不可避免的。

### 更新记录

#### v4.4（2026-12-23）

**核心：系统深色模式下的按钮与文字可读性优化，浅色模式零改动。**

- **新增 `GlassDarkScrim` 深色压暗层**：仅在系统处于深色模式时绘制一层低不透明度黑色衬底（液态玻璃 0.30、磨砂玻璃 0.18、`GlassSurface` 玻璃面 0.26、`window` 材质 0.20），只压低透过玻璃看到的背景亮度，不形成不透明纯色块，液态玻璃的通透与折射观感完整保留。
- **品牌渐变拆出深色专用衬底**：v4.0 的品牌渐变 rgb(0.55, 0.36, 0.96) → rgb(0.94, 0.45, 0.72) → rgb(0.99, 0.79, 0.40) 直接压白字，三段对比度仅为紫 4.23:1、粉 2.68:1、黄 1.53:1，黄端远低于 4.5:1。v4.4 新增同色标、整体降亮的深色渐变（rgb(0.3025, 0.1980, 0.5280) → rgb(0.5170, 0.2475, 0.3960) → rgb(0.5445, 0.4345, 0.2200)），同一白字对比度提升到紫 9.86:1、粉 7.29:1、黄 4.75:1，黄端也越过 4.5:1 门槛。
- **白字实心控件统一走自适应衬底**：`GlassButtonStyle` 的 prominent 样式、轮盘内全部白字实心按钮、设置页顶部标签胶囊与外观四档选中态，一律改为「浅色用原品牌渐变 / 深色用降亮版本」，浅色下与原设计逐像素一致。
- **禁用态文字改层级色**：6 处原本写死 `.white` 的禁用态标签改为「禁用时 `.secondary`、可用时 `.white`」，禁用按钮上的白字不再因底材压暗而糊成一片。
- **格式块选中态与盘面玻璃加深**：格式块选中态深色下改用 `black.opacity(0.62)` 衬底；盘面品牌底色在深色下改为 0.58 品牌浓度叠加 0.26 黑压暗；`ReadableGlassPanel` 深色不透明度整体上调 0.16（封顶 1.0），浅色保持原值。
- **可读性实测值**：深色禁用按钮底与白字约 5.39:1，深色格式块选中态白字约 13.11:1，均达到 WCAG AA 标准。
- **浅色模式零改动**：所有新增逻辑都以 `colorScheme == .dark` 为前提，浅色模式的配色、材质与动效与 v4.1 完全一致；深色下仍通过压暗层与折射呈现液态玻璃，不引入纯色实底。
- Universal 构建（`x86_64 arm64`）单一包，Apple Silicon 与 Intel Mac 共用。

#### v4.3（2026-12-22）

**核心：唤醒问题真正根因定位并修复——宿主对象生命周期。**

- **真正的根因**：唤醒监视器 `GlobalDragMonitor` 的实例被强引用挂在主窗口的 SwiftUI `@State` 上（`ContentView`）。一旦关闭主窗口，承载它的视图即被销毁，监视器与那颗 0.07 秒定时器一起被回收；定时器内部是 `[weak self]`，对象释放后回调拿到 nil 并静默返回，日志里既没有报错也没有崩溃，于是表现为「闲置或关过窗口之后，轮盘再也唤不出来」。v4.1 虽已重写定时器与判定链、断开了 TCC 权限依赖，但没有识别这条宿主生命周期根因，问题依旧存在。
- **修复方式：进程级单例托管**：`App.swift` 新增 `final class WheelHost`（`static let shared`），提供 `retain(panel:monitor:)` 强持有唤醒面板与监视器；`ContentView.ensurePanel()` 创建面板时把两者交给单例托管，主窗口的关闭与销毁不再影响唤醒链路。
- **判定链回到纯内存 0.07 秒闸门**：去掉跨进程前置判定，只保留内存内的快速通道闸门加 `CGEventSource.buttonState` 读取真实按键状态，全程零 CGEventTap、零 TCC 权限依赖。
- **参数固定为容差 0、watchdog 阈值 3.0 秒**：快速唤醒通道不再带容差；闲置判定与看门狗阈值统一为 3.0 秒；`updateFastWakeChannel` 维护 `fastWakeActive` / `fastPressPoint`，`resetDragState` 负责清理快速通道状态。
- **删除事件流水账的 3 秒自杀逻辑**：导致误判与静默退出的事件流水账判定被整体移除，`polledDown` 与 `recover` 补入 `GlobalDragMonitor.globalLeftButtonDown()` 统一取态。
- **实机日志验证**：`FAST WAKE ON (inside=1 moved=1 mods=1)` → `SENSOR WAKE` → `DRAG START` → `FAST WAKE OFF (left released)` 全链路按时序出现，0 error / 0 crash。
- Universal 构建（`x86_64 arm64`）单一包，Apple Silicon 与 Intel Mac 共用。

#### v4.1（2026-12-21）

**核心：唤醒逻辑重写（未根治）。** 这一版把定时器与判定链整体重写，不再在旧链路上层层打补丁，并移除了 CGEventTap 与 TCC 权限依赖；但当时未识别宿主生命周期这一根因，关闭主窗口后唤醒监视器仍会随视图一起被回收而失效——唤醒问题在 v4.3 才真正定位并解决，v4.4 为当前最新、最稳定版本。

- **彻底移除 CGEventTap 与权限依赖**：删除整条事件监听链路，不再申请「输入监控」与「辅助功能」权限；升级后不会再出现系统设置里显示已勾选、实际却收不到事件的假授权状态。
- **0.07 秒主线程轻量轮询**：改为每 0.07 秒在主线程读一次鼠标位置，只读自身状态，不依赖系统事件派发，CPU 开销可忽略。
- **顶部居中 150pt 感应区**：光标进入以屏幕顶部中央为圆心、半径 150pt 的感应区后才启动跨进程探测，离开即停止。
- **修饰键由 `flagsState` 与事件自带 `modifierFlags` 承担**：不再依赖 HID 层或后台快照，判定源从四路收敛为两路，结果一致且可复现。
- **跨进程探测从常驻 10Hz 改为进区按需启动**：长时间闲置后不再出现「探测被系统静默、自己却以为还活着」的链路失效。
- **触感反馈接入全部交互节点**：展开 / 收起、格式选中、面板进出、滑块端点、拖拽排序、完成提示均带三档触感（generic / alignment / levelChange），受设置页音效与触感开关控制并带节流。
- **清理死代码**：移除权限自检、自愈、止损、探测矩阵等历史遗留逻辑及不再使用的状态字段。
- Universal 构建（`x86_64 arm64`）单一包，Apple Silicon 与 Intel Mac 共用。

- **遗留问题（v4.3 才修掉）**：本版重写解决了权限假授权与探测常驻两类失效，但唤醒监视器仍挂在主窗口视图上，关闭主窗口后整条链路照样失效；唤醒问题在 v4.3 才真正定位并解决，v4.4 为当前最新、最稳定版本。

#### v4.0（2026-12-19）

**这一版的三个关键词：唤醒链路收口（仍未根治）、首次全面 UI 升级、原生液态玻璃。**

- **唤醒链路收口（打补丁，非根治）**：把 v3.3 以来的拖拽唤醒链路（多源修饰键判定、事件流水账、后台探测快照、HID 层备份读取）与 v3.8–v3.11.5 的权限自检全部收口；监听静默改为先自愈、且必须同时满足「系统报未授权」或「监听自安装以来零事件」才允许提示，正常使用时不再打扰。这一版降低了权限误报，但唤醒链路仍依赖 CGEventTap 与跨进程常驻探测，长时间闲置后仍可能失效；该问题直到 v4.3 定位到宿主对象生命周期根因后才真正解决（v4.4 为当前最稳定版本）
- **发布以来第一次全面 UI 升级**：圆盘、二级工具环、三级面板、设置页与主窗口全部重绘并统一到同一套材质、留白与动效规范；滑块统一为细瘦条（`SlimSlider`），取消悬停延时，命中即响应
- **适配 macOS 26 与 macOS 27 的液态玻璃（Liquid Glass）**：macOS 26 及以上调用系统原生 Liquid Glass（SwiftUI `glassEffect`），玻璃本体带淡品牌色调；大面板液态外框使用 `.clear` 级别的真折射，避免被系统衬底压成深色实底
- **外观升级为四档「材质 × 光晕」**：液态玻璃 + 光晕 / 液态玻璃 无光晕 / 毛玻璃 + 光晕 / 毛玻璃 无光晕，设置页即时切换，主窗口、设置页、轮盘底盘与全部面板同步生效
- **低版本平滑回退**：macOS 13–25 上选择液态玻璃时按毛玻璃呈现，设置页对应选项下方给出说明，不会出现「选了没变化」
- **三级面板自适应放大并避让刘海**：面板整体放大、预览优先、功能项滚动可见；所有级别面板统一下移 32pt，顶边落在屏幕可见区内侧，不再被 MacBook 刘海或摄像头模组遮挡，并加入垂直钳制与最小缩放兜底，小屏也不会溢出
- **音视频格式圆盘改为单圈等距**：11 个格式块沿单圈均匀分布，实测半径、弦长与间隙均不裁切不重叠；视觉与命中区域共用同一套布局参数，点哪儿就是哪儿
- **图片编辑 / 标记 / 注释 / 打码 / 元数据面板全部重做**：参数滑块与实时预览同屏，标记涂黑支持矩形遮挡、自由划线与橡皮擦涂抹，颜色与深浅可调，面板随屏幕自适应
- **新增逐张输出与合并排序**：一次拖入多张图片可选「逐张输出」分别设定参数，或进入合并面板拖拽调整顺序、随时增加文件后合并
- **新增 PPT 多文件合并**：多个 pptx 可合并为一个，采用 OOXML 包级拼装（zip / XML 层），不依赖 PowerPoint 或 Keynote，合并结果经 LibreOffice 转 PDF 验证通过
- **修复「登录时启动」注册失败**：旧逻辑把 `.notFound(3)` 误判为无需注册，导致登录项从未真正注册；现改为先 `LSRegisterURL` 再按状态注册，并加入自愈与动态路径（应用目录、LibreOffice、开发者目录均不再写死），实测注册后状态由 3 变为 1
- **拖拽修饰键新增 Command（⌘）**：可选「无 / Shift / Option / Option + Shift / Command」，选中 Command 时给出橙色提示，说明可能与系统快捷键冲突
- **关于页版本号动态读取**：版本号改为从 Bundle 读取 `CFBundleShortVersionString` 与 `CFBundleVersion`，不再硬编码，本版显示「版本 4.0 (40)」
- 构建统一为 universal（`x86_64 arm64`）单包，Apple Silicon 与 Intel 共用同一安装包

#### v3.11.5（2026-12-11）
- **修掉周期性「输入监控」误报窗**：旧自检把「其他源读到输入、监听器却静默」判为授权异常，但账本通道与监听器本是同一批输入的两个观察点，等于自己给自己作证。现已剔除该自证通道，只用系统轮询与探针事件作为独立证据
- **监听器掩码补齐右键 / 中键 / 滚轮**：唤醒器一直在监听 rightMouseDown / otherMouseDown，掩码却不含这些类型，于是「其他源刚有输入、监听器静默」成了必然误判。补齐后右键、中键、滚轮同样会喂给监听器
- **判定由 tick 计数改为持续时长**：tick 为 0.1 秒/次，旧实现 3 次（约 0.3 秒）就开始重建、20 次（约 2 秒）就够弹窗，等于把一次抖动放大成故障。现在静默门槛 20 秒 → 90 秒，需持续 8 秒才自愈、持续 60 秒且确认真异常才提示
- **弹窗加硬闸**：仅当「系统明确报未授权」或「监听器自安装以来零事件」才允许弹窗；已授权且已有事件时只做静默自愈，绝不打扰
- **修复监听器停止时序**：补 `CFRunLoopWakeUp`，消除系统日志中反复出现的 `deadname notification for untracked port` / `not expecting invalidation`
- **修复日志刷屏**：监听器健康检查原先每个 tick 写一条日志（实测每秒 10 条同样内容、白耗 IO），改为 5 分钟最多一条

#### v3.11.4（2026-12-11）
- **授权请求改在前台激活时发起**：旧实现由启动流程与后台巡检定时器请求，此时进程不是活跃前台应用，macOS 会把授权框排进队列，等 App 再次被激活才显示——表现为「打开时不弹、该弹时不在、等好几分钟才弹」。现统一收口到 `applicationDidBecomeActive`，先 `NSApp.activate` 再请求
- **新增全局请求节流**：实测 40 分钟内启动 9 次、向系统发出 6 次授权请求，系统对同一应用的输入监控请求串行排队，多发请求把弹窗越推越后。现在无论成败都落盘时间戳，30 分钟内最多请求一次
- **修复止损计数失效**：用于「反复撤销就停止重建」的计数在每次重建监听时被清零，阈值 8 永远到不了（实测 restarts 涨到 14、stalls 恒为 2~3）。改为独立计数，未授权下累计 3 次撤销即停止重试
- 未授权期间停止监听重建，轮盘交由探针 / 轮询路径维持

#### v3.11.1（2026-12-11）
- **修正权限自检的核心漏洞**：旧判据是「本次监听实例零事件」，可一旦该实例曾收到过少量事件（例如 2 次），判据就永久失效，自愈与提示双双被绕过——系统已反复撤销监听，应用却不再做任何处理。现改为「监听静默超过 20 秒，且其他输入来源确实读到真实键鼠」才判定异常，不再依赖事件计数是否为零
- **自愈优先于打扰**：判定异常后先静默重建事件监听（约 1 秒内完成），成功即进入 30 秒观察期重新评估，不再把自己的内部故障直接变成弹窗甩给用户
- **自愈加装止损**：连续 3 次重建后仍收不到任何事件，判定为「授权本身未生效」，停止重建并只留一行日志，降级为由探针 / 轮询驱动（功能不受影响），避免每次拖拽都无谓重建一次
- **提示弹窗加功能闸门**：只有「轮盘已连续 10 分钟没有成功拉起过」才提示重新授权。探针路径足以正常弹出轮盘时，监听静默只算内部降级，不再打扰
- **挂机时不再无谓重建**：健康巡检只在监听零事件时才走重建分支，闲置期间不再周期性重建
- 启动瞬间监听创建失败也给 3 秒落定时间，避免冷启动连弹；清理失效的旧判定状态字段

#### v3.10（2026-12-10）
- **权限自检改为按实际事件判定**：不再用「事件监听装好多久」当判据，改为在零事件观察窗口内统计真实收到的按键事件数，避免刚授权 / 刚重启时被误判为「授权失效」而反复弹窗
- **权限提示去重记录持久化**：提示状态从内存变量改为写入 `UserDefaults`，并绑定当前可执行文件指纹（`cdhash` + 构建信息），同一构建只提示一次，不再每次启动约 20–40 秒后又弹一次；重新授权导致指纹变化时会自动重新判断
- **监听被系统关闭后的重建改为统一退避**：原先无上限地反复重新启用事件监听（本机曾出现约每 6 秒一次、累计数百次重启），现改为带退避间隔的重建，并在恢复健康后清除提示记录
- **收紧「是否收到真实输入」的判定**：不再把修饰键状态计入用户输入，减少把按键残留状态误当真实键鼠事件，从而误判为授权正常
- 修正输入相关的日志字段与代码注释，便于自查核对

#### v3.9（2026-12-09）
- **依赖缺失提醒升级为启动弹窗**：启动检测发现依赖未就绪时直接弹窗列出缺失项，可「一键安装」自动补齐；缺 Homebrew 时额外提供官网入口；每个进程只提醒一次，主窗口横幅继续常驻显示状态
- **依赖安装接入 Homebrew 镜像源**（官方 / 中科大，仅提供预编译包的源只用于 bottle），官方源下载停滞或失败时自动切换到镜像；可在设置面板固定使用某个源
- **Homebrew 未安装改为引导式处理**：横幅给出官网入口与可复制的官方安装命令，由你自行在终端确认执行，应用不代跑安装脚本
- **LibreOffice 检测改为三级探测**（LaunchServices 注册信息 → 常见安装路径与 PATH → 限时 Spotlight 兜底），装在非默认位置也能识别，并带结果缓存避免反复扫描
- 依赖安装各项独立处理：单项失败不再中断其他项，失败原因写入日志

#### v3.8（2026-12-09）
- 当时判断的根因（后续在 v4.1 被证明只是表象之一）：ad-hoc 签名每次构建都会改变 `cdhash`，系统 TCC 库中旧的「输入监控」记录与新签名不匹配（系统日志 `Failed to match existing code requirement ... kTCCServiceListenEvent`），于是事件监听可以创建成功、状态也显示已启用，但系统**不再向它派发任何事件**
- 新增**输入监控权限一致性自检**：当事件监听在位却长期收不到任何事件，且其他来源（轮询 / 后台快照 / 事件流水账）确实读到了真实键鼠输入时，明确提示用户重新勾选「输入监控」并重启 App，并可直接跳转对应设置面板
- 移除 v3.7 中「监听器每 20 分钟无条件重建」的兜底：该机制针对的是错误假设，无法解决签名错配，且带来额外的后台开销
- 清理事件监听掩码中的无效位（`tapDisabledByTimeout` / `tapDisabledByUserInput` 左移结果为 0，本来就不会生效），系统关闭监听时的通知处理保持不变
- 首次安装 / 升级后需要重新授权的原因与三步修复流程已写入 README（见上一节）

#### v3.7（2026-11-06）
- 针对「闲置一段时间后按住 Shift 拖文件唤不出轮盘」，拖拽触发判定改为多源融合（系统会话级修饰键状态、事件流水账、后台探测快照、HID 层修饰键状态），任一来源确认即可命中，不再依赖单一来源；当时降低了失效概率，但唤醒链路仍依赖 CGEventTap 与跨进程常驻探测，长时间闲置后仍可能失效；该问题直到 v4.3 定位到宿主对象生命周期根因后才真正解决，v4.4 为当前最稳定版本
- 新增事件流水账：左键按下与修饰键变化在事件到达时立即记账，即使其他来源瞬时失联，也能在拖拽起始那一刻完成判定
- 全局监听器与事件 tap 每 20 分钟无条件重建，避免系统静默回收权限或禁用导致长时间失效（v3.8 已移除：该机制针对错误假设，不解决签名错配）
- 拖拽探测完全移出主线程：由后台队列产出快照、主线程只读取最新代次，消除跨进程查询阻塞主线程 RunLoop 导致的心跳停摆
- 修饰键状态增加 HID 层备份读取，补齐会话层偶发丢失 Shift 的缺口
- 实测（当时）：闲置后首次按住 Shift 拖入文件可以唤出轮盘

#### v3.4（2026-11-01）
- 修复应用闲置数日后「按住 Shift 拖文件唤不出轮盘」：修饰键状态改用系统会话级实时状态读取，不再依赖只有在应用收到键盘事件时才刷新的进程级缓存（连续运行 4 天实测，旧逻辑下修饰键判定命中率约 0.04%，现为每次拖拽均命中）
- 修复拖动应用窗口时的误判连带失效：按下瞬间不再把轮盘自身的透明置顶窗记为「源窗口」，避免拖拽开始时的面板重排被误判为「正在拖动窗口」从而屏蔽本次拖拽
- 拖入轮盘时的修饰键校验同步改为会话级读取，与全局监测口径一致

#### v3.3（2026-10-28）
- 修复「登录时启动」开关重启后自动复位：开关状态改为持久化写入偏好，并以系统登录项的实际状态为准回读，启动后自动校正；注册动作移至应用完成启动后执行，后台静默启动也能生效
- 新增安装位置校验：从下载目录、桌面或外接磁盘运行时会提示移入「应用程序」，避免登录项绑定在会被移动的路径上
- 后台保活：转换提示与登录项链路不再受 App Nap 休眠影响
- 省电：窗口隐藏时暂停界面光晕与呼吸动画，空闲 CPU 占用降至约 0.8%
- 修复按住修饰键拖入文件后松开修饰键、轮盘卡住不收起的问题
- 依赖环境：统一选用系统通用 Python 解释器，不再误用其他 App 内置的运行时；依赖安装新增镜像源自动回退（中科大 / 阿里云 / 清华）
- 依赖检测：多解释器候选逐个探测并支持手动刷新，修复面板卡在刷新状态与重启后误报依赖缺失

#### v3.2（2026-10-16）
- 修复依赖检测与安装缺陷：依赖检查面板不再卡在刷新状态；重启应用后不再误报 pdf2docx 等依赖缺失
- 依赖探测更可靠：优先使用 Homebrew Python（/opt/homebrew/bin/python3），导入检测超时由 3 秒提升至 20 秒，支持多解释器候选逐个探测，并明确区分「解释器不可用」与「依赖包未安装」
- 修复本地化表重复键导致的启动崩溃

#### v2.0-windows（2026-10-11）
- Windows 版全面重构（C# WPF）：放弃 Electron 方案，基于 FileFlipper（MIT）融合 Mac 版 FileConverter 的设计与交互，以 C# WPF 重写，UI 对齐 macOS 版视觉（紫粉黄三色渐变光晕、磨砂半透明气泡、圆盘轮盘），拖拽显隐逻辑与 Mac 版一致
- 转换能力大幅增强：图片互转、PDF（转图 / 文本 / Markdown / Word）、文档互转、PPT→PDF/MD、表格→PDF、音视频压缩与转码、OCR 文字识别、一键抠图，以及图片 / PDF 工具（裁剪、压缩、清理、旋转、拆分、合并）
- 托盘常驻 + 右键「发送到」快捷入口；自包含单文件，无需安装 .NET
- 旧版 Electron 源码已归档至仓库 `FileConverter-Windows-Electron/` 目录

#### v3.0（2026-10-11）
- 新增 PPTX / XLSX 转 Markdown 输出
- PDF 轮盘补齐工具按钮：压缩 PDF、清除元数据、旋转 90°、拆分每页
- 多张图片可合并为单个 PDF / PPTX
- Markdown 输出名称统一为「md」

#### v2.11（2026-10-10）
- docx→PDF 转换回归稳定输出：移除对嵌入截图填写线的过度处理，封面与下划线渲染恢复正常

#### v2.8（2026-10-10）
- 修复拖动其他应用窗口时误触发悬浮球的问题：新增窗口移动检测，拖窗过程中抑制拖拽响应

#### v2.7（2026-10-09）
- 修复拖过轮盘未投放松手后悬浮点延迟消失的问题，现在松手立即隐藏
- 完善拖拽会话判定，正常投放行为不受影响

#### v2.6
- 修复拖拽结束与投放回调的竞态问题（Dock 下载栈直接拖入不再被误杀）
- 合并面板支持继续拖入追加文件
- 合并队列不足（少于 2 个文件）时给出内联提示

#### v2.5
- 修复完成状态图标被其他窗口遮挡的问题
- 合并面板（PDF 合并）进入流程放行

#### v2.4
- 完善拖拽守卫逻辑，修复拖过未投放卡屏问题

更多历史版本请查看 [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases)。

### 功能特性

- **格式转换**：拖拽文件到桌面悬浮轮盘，选择目标格式即可本地转换，支持常见文档、图片、音视频等格式互转
- **图片工具**：裁剪、加背景、涂黑标记（矩形遮挡 / 自由划线 / 橡皮擦涂抹）、添加水印（可拖动位置、支持多个）、调整色彩
- **PDF 合并**：拖入多个 PDF 合并为单个文件
- **中英双语**：界面一键切换中文 / English，即时生效
- **悬浮球交互**：桌面悬浮小圆点，拖入可转换文件即展开为功能轮盘
- **自动更新**：基于 GitHub Releases 自动检查并下载安装新版本

### ⚠️ 拖拽修饰符设置（重要）

**「拖拽修饰符」** 决定 **拖入文件时需要按住哪个键**，才会唤出转换轮盘：macOS 与 Windows 的默认值均为 **无修饰键**（任意拖拽即展开）。

**建议改为任一修饰键（Shift / Option / Alt 等）**：

- 设置修饰键后，普通拖放（如把文件拖进访达、浏览器、聊天窗口等）完全不受影响，只有按住对应修饰键拖入时才会唤起 FileConverter 轮盘；
- 若保持「无修饰键」，FileConverter 的悬浮轮盘会拦截**所有**拖入其感应区域的文件，可能导致你把文件拖到**其他 App** 时被轮盘截获、无法完成投放（例如拖文件到微信/邮件附件区域却被转换轮盘抢走）。

> **macOS 版**：主窗口 → 设置 → 通用 → 拖拽修饰符 → 转换轮盘，可选 无 / Shift / Option / Option + Shift / Command（⌘，v4.0 新增）。
> **Windows 版**：设置窗口 → 拖拽修饰符（或托盘右键 → Wheel Trigger…），可选 任意拖拽（无修饰键）/ Shift / Alt / Alt + Shift；按住 **Ctrl** 拖拽可随时切换到工具轮盘。

### 使用方法

macOS 版与 Windows 版的操作逻辑一致：**拖入文件 → 在轮盘上选择格式或工具 → 转换结果保存在原文件旁边**。以下分别说明两个版本。

#### macOS 版

##### 一、启动与主界面

1. 启动 `FileConverter.app`，主窗口自动打开，桌面上同时出现一个悬浮小圆点（悬浮球）
2. 之后可随时重新打开主窗口：点击 Dock 图标，或使用菜单栏「文件」→「新窗口」
3. 主窗口顶部工具栏从左到右依次为：赞助作者、依赖检查（扳手）、设置（齿轮）、反馈、检查更新；中部为拖放区与转换任务列表
4. 每条转换任务完成后，右侧提供「在访达中显示」按钮
5. 关闭主窗口不影响使用，悬浮球与全局拖拽监测会继续在后台运行

##### 二、拖拽与轮盘

1. 在访达中拖起一个或多个文件，按住已设置的拖拽修饰键（默认为「无」，即无需按键），拖到悬浮球上，悬浮球展开为**格式轮盘**
2. 轮盘按文件类型给出可转换的目标格式（图片 / 文档 / 音视频 / PDF 等），光标悬停即高亮，松开鼠标即开始转换
3. 松手前把文件**拖离轮盘**，轮盘自动收起，不会执行任何操作

##### 三、二级菜单（工具与合并）

- **图片工具**：拖入图片后，光标在某个格式按钮上停留约 0.5 秒，展开图片工具环 —— 压缩、清除元数据、编辑（色彩）、标注（水印）、加背景、裁剪、涂黑
- **PDF 合并**：拖入多个 PDF，悬停在合并块上进入合并面板，可继续拖入文件追加队列（队列不足 2 个文件时会给出提示）
- **图片合并**：拖入多张图片并选择「合并为 PDF / PPTX」，进入合并面板

> 光标划过轮盘按钮会有轻微震动反馈，属于正常交互提示。

##### 四、拖拽修饰符设置

- 路径：主窗口 → 设置 → 通用 → **拖拽修饰符 → 转换轮盘**
- 可选：无（默认）/ Shift / Option / Option + Shift / Command（⌘，v4.0 新增；选中时提示可能与系统快捷键冲突）
- 默认「无」：任何拖拽进入感应区域都会展开轮盘
- 建议改为 Shift / Option 等修饰键：普通拖放（访达、浏览器、聊天窗口）完全不受影响，只有按住修饰键拖入时才唤起轮盘
- 同一设置页还可配置界面语言、外观（液态玻璃 / 毛玻璃 × 有光晕 / 无光晕，共四档；液态玻璃需 macOS 26 及以上）、登录时启动、音效反馈、隐藏 Dock 图标；「格式」页可按扩展名（JPG / PNG / WEBP / HEIC / TIFF / BMP / PDF / MP3 / MP4 / DOCX / TXT）单独设置转换质量、是否保留元数据与图片压缩尺寸

##### 五、输出位置

- 转换结果保存在**原文件所在文件夹**，文件名保持原名、仅扩展名变化（如 `报告.docx` → `报告.pdf`）
- 若同名文件已存在，自动追加序号（`报告 (1).pdf`），**不会覆盖**任何已有文件
- 转换完成后，点击悬浮球，或在主窗口任务列表中点击「在访达中显示」，即可打开输出文件所在文件夹

##### 六、自动更新

- 启动时自动检查 GitHub Releases 最新版本：发现新版本弹出「下载更新 / 稍后」，已是最新则静默不打扰
- 手动检查：设置 → 关于 → 检查更新
- 更新流程：下载名称含 `macOS` 的 zip 资产 → 解压 → 原位替换当前 App（不修改你的安装位置）→ 自动重新打开

##### 七、常见问题

| 现象 | 处理方式 |
| --- | --- |
| 首次打开提示「无法检查恶意软件 / 来自身份不明的开发者」 | 见上文《首次安装提示》，按住 Control 点击图标 → 打开；或系统设置 → 隐私与安全性 → 仍要打开 |
| 拖拽文件没有出现轮盘 | 确认应用正在运行（主窗口或 Dock 图标）；确认已按住所设置的拖拽修饰键。v4.1 起唤醒不再依赖「输入监控」/「辅助功能」权限，若仍无效请退出后重新打开 App |
| 音视频压缩或转码失败 | 需要安装 `ffmpeg`，可在依赖检查中一键安装 |
| 图片转 WebP 失败 | 需要安装 `cwebp` |
| Office 文档转 PDF / Markdown 效果异常 | 需要安装 LibreOffice（由 headless 引擎驱动高保真转换） |
| PDF 转 Word 失败 | 需要安装 Python 库 `pdf2docx` |
| 不清楚缺少哪些依赖 | 点击主窗口顶部扳手按钮打开**依赖检查**，点击「安装缺失依赖」经由 Homebrew 自动安装（需先安装 Homebrew） |
| Dock 中找不到应用图标 | 已开启「隐藏 Dock 图标」，用菜单栏「文件」→「新窗口」打开主窗口，或在设置中关闭该项 |
| 开启「登录时启动」失败 | 请先将 App 放入「应用程序」文件夹 |

手动安装依赖的命令：

```bash
brew install ffmpeg webp                  # 音视频转码 / 图片转 WebP
brew install --cask libreoffice           # Office 文档高保真转换
python3 -m pip install --user pdf2docx    # PDF 转 Word
```

#### Windows 版

##### 一、下载与运行

1. 在 [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v2.0-windows) 下载 `FileConverter-2.0-windows.exe`（自包含单文件，约 170 MB）
2. 放到任意目录后**双击运行**，无需安装，也无需预先安装 .NET 运行时
3. 首次运行 SmartScreen 可能提示「Windows 已保护你的电脑」：点击「更多信息」→「仍要运行」
4. 首次启动会弹出使用教程，并自动将 FileConverter 加入资源管理器右键「发送到」菜单

##### 二、托盘与设置入口

- 程序常驻屏幕右下角**通知区域（托盘）**，关闭窗口不会退出
- 打开设置：**双击托盘图标**，或**右键托盘图标 → 「设置…」**
- 设置窗口同时也是主窗口，运行时任务栏始终显示应用图标
- 托盘菜单项：设置… / 启用 / 随 Windows 启动 / 显示在「发送到」菜单 / Wheel Trigger… / 如何使用… / 关于 FileConverter / 退出 FileConverter

##### 三、触发方式

1. 在资源管理器中拖起文件，屏幕**顶部中央**出现一个小轮盘，把文件靠近它即展开完整格式圆盘
2. 默认**任意拖拽**都会显示轮盘；如需改为按住 **Shift / Alt / Alt + Shift**，在设置窗口 →「拖拽修饰符」中切换（或托盘右键 → Wheel Trigger…）
3. **按住 Ctrl 拖拽**可切换到**工具轮盘**（裁剪、压缩、抠图、旋转、合并、拆分等，随文件类型变化）
4. 轮盘上点击气泡选择目标格式；按 **Esc** 关闭；把文件拖离轮盘松手即取消，不会执行任何操作
5. 也可右键文件 →「发送到」→ FileConverter（Windows 11 需先点击「显示更多选项」）

##### 四、任务栏最小化与退出

- 设置窗口即主窗口，运行时任务栏始终有图标，随时点击即可唤回；点击 **✕ 只是隐藏窗口**，进程继续驻留托盘
- 退出应用：右键托盘图标 →「退出 FileConverter」
- 若界面无响应：按 **Ctrl+Shift+Esc** 打开任务管理器，找到 FileConverter →「结束任务」

##### 五、LibreOffice（可选，提升保真度）

- 文档转 PDF 时，若本机装有 LibreOffice，将调用其 headless 引擎进行高保真渲染
- 未安装时自动回退到内置渲染引擎，并在转换完成时提示「Install LibreOffice for a higher-fidelity PDF」
- 需要更高保真度时，从 [LibreOffice 官网](https://www.libreoffice.org/download/download-libreoffice/) 安装即可，安装后无需在 FileConverter 中做任何额外配置

##### 六、系统要求

- Windows 10 / 11（64 位）

### Windows 版

Windows 版 v2.0（C# WPF）基于 FileFlipper（MIT 开源协议）融合 Mac 版 FileConverter 的设计与交互开发而来，UI 与操作逻辑对齐 macOS 版：紫粉黄三色渐变光晕、磨砂半透明气泡圆盘轮盘；拖拽文件到屏幕顶部中央的悬浮轮盘即展开格式圆盘（默认任意拖拽触发，可改为 Shift / Alt / Alt + Shift），按住 Ctrl 可切换到工具轮盘，松手未投放自动隐藏。

- **功能**：图片互转、PDF（转图 / 文本 / Markdown / Word）、文档互转（docx / md / txt / html / rtf 等）、PPTX→PDF / Markdown、XLSX→PDF、音视频压缩与转码、OCR 文字识别、一键抠图；图片工具（裁剪 / 压缩 / 清理元数据 / 缩放 50% / 旋转 / 黑白 / 去背景）、PDF 工具（合并 / 压缩 / 清理 / 旋转 / 拆分）
- **下载（Release）**：[v2.0-windows 已发布](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v2.0-windows)，下载 `FileConverter-2.0-windows.exe`（自包含单文件，约 170 MB），双击即可运行，无需安装
- **详细使用方法**：见上文《使用方法 · Windows 版》，涵盖下载运行、托盘与设置入口、触发方式、任务栏最小化与退出、LibreOffice 可选安装
- **系统要求**：Windows 10 / 11（64 位）

> 首次运行时 Windows SmartScreen 可能提示「Windows 已保护你的电脑」，点击「更多信息」→「仍要运行」即可。应用未签名，属正常提示；如不放心可先核对下载文件的哈希值。

> 旧版说明：v1.0（Electron）已由 v2.0 替代，源码归档于仓库 `FileConverter-Windows-Electron/` 目录；如需 Release 请访问 [v1.0-windows Release](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v1.0-windows)。

### 支持与反馈

- 问题反馈：请在 [Issues](https://github.com/f8r4ksv7v4-hub/FileConverter/issues) 提交
- 如果你喜欢这个应用，可以通过 [爱发电](https://afdian.com/a/xzy_projects) 或 [GitHub Sponsors](https://github.com/sponsors/f8r4ksv7v4-hub) 支持作者

### 下载

| 版本 | 安装包 | 平台 | 大小 | 下载直链 |
| --- | --- | --- | --- | --- |
| **4.4**（推荐） | `FileConverter-4.4-macOS.zip` | macOS | 约 3.3 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v4.4/FileConverter-4.4-macOS.zip) |
| 4.1 | `FileConverter-4.1-macOS.zip` | macOS | 约 3.3 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v4.1/FileConverter-4.1-macOS.zip) |
| 4.0 | `FileConverter-4.0-macOS.zip` | macOS | 约 3.2 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v4.0/FileConverter-4.0-macOS.zip) |
| 3.11.5 | `FileConverter-3.11.5-macOS.zip` | macOS | 约 3.0 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.11.5/FileConverter-3.11.5-macOS.zip) |
| 3.11.4 | `FileConverter-3.11.4-macOS.zip` | macOS | 约 3.0 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.11.4/FileConverter-3.11.4-macOS.zip) |
| 3.10 | `FileConverter-3.10-macOS.zip` | macOS | 约 3.0 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.10/FileConverter-3.10-macOS.zip) |
| 3.9 | `FileConverter-3.9-macOS.zip` | macOS | 约 3.0 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.9/FileConverter-3.9-macOS.zip) |
| 3.8 | `FileConverter-3.8-macOS.zip` | macOS | 约 3.0 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.8/FileConverter-3.8-macOS.zip) |
| 3.7 | `FileConverter-3.7-macOS.zip` | macOS | 约 3.0 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.7/FileConverter-3.7-macOS.zip) |
| 3.4 | `FileConverter-3.4-macOS.zip` | macOS | 约 2.9 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.4/FileConverter-3.4-macOS.zip) |
| 3.3 | `FileConverter-3.3-macOS.zip` | macOS | 约 2.9 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.3/FileConverter-3.3-macOS.zip) |
| 2.0 | `FileConverter-2.0-windows.exe` | Windows | 约 170 MB | [下载](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v2.0-windows/FileConverter-2.0-windows.exe) |

全部版本与更新日志见 [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases) 页面。macOS 版首次打开会触发 Gatekeeper 提示，处理方式见上文《首次安装提示》。

### 环境要求

- macOS 13 或更高版本（Apple Silicon 或 Intel Mac）；液态玻璃外观需 macOS 26 或更高，旧系统自动按毛玻璃呈现
- Windows 10 / 11（64 位）

### License

MIT

---

<a id="english-documentation"></a>

## English Documentation

FileConverter is a cross-platform file conversion tool with two native builds — macOS (SwiftUI + AppKit) and Windows (C# WPF). All conversions happen entirely on your device: nothing is uploaded to the cloud, so your files stay private.

> **What's new in 4.4**: legibility of buttons and text under the system Dark appearance — a new dark scrim plus a darkened brand gradient for white-on-brand fills lift the lowest white-text contrast from 1.53:1 to 4.75:1 · Light mode is untouched and the Liquid Glass translucency is preserved · the wake path keeps the v4.3 root-cause fix (the panel and monitor are now owned by a process-level singleton, so closing the main window no longer breaks summoning) · the v4.0 UI overhaul and native Liquid Glass on macOS 26 / 27 carry over unchanged.

> Designed and maintained by **f8r4ksv7v4-hub**. The interface and every interaction are original designs. This repository ships documentation and official installers only — the source code is not public.

- **中文文档**: [中文文档](#中文文档)

<p align="center">
  <img src="docs/screenshots/01-wheel-standby.png" alt="Idle wheel" width="480"><br>
  <sub><b>1. Idle wheel</b> — Ready on launch: a single small dot sits on the desktop, out of the way and out of the Dock. Drag files onto it and the wheel unfolds in place; release to convert.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/02-wheel-formats.png" alt="Format wheel" width="440"><br>
  <sub><b>2. Format wheel</b> — Lists every target format available for the dragged file type (PNG / JPEG / HEIC / PDF / GIF …). Hover to highlight, release to convert — no menus or dialogs involved.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/03-wheel-image-formats.png" alt="Image format wheel" width="520"><br>
  <sub><b>3. Image format wheel</b> — For images the centre shows a live thumbnail, the ring holds the target formats picked in one go, and an "Edit individually" entry jumps straight into editing without converting first.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/04-wheel-image-tools.png" alt="Image tool ring" width="520"><br>
  <sub><b>4. Image tool ring</b> — The centre shows the source file's size and format (6.9 MB · PNG in the screenshot) while the ring exposes compress, metadata, edit, annotate, add background, crop and markup; per-file output and back sit at the lower right.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/05-panel-image-list.png" alt="Multi-image list and per-file output" width="400"><br>
  <sub><b>5. Multi-image list & per-file output</b> — Dropping several images lists every item (3 here), so you can run "Per-file output" with individual settings, or merge them into one file in a single step.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/06-panel-markup.png" alt="Markup panel" width="320"><br>
  <sub><b>6. Markup panel</b> — Pick a redaction colour and strength, then paint directly over the image to hide ID numbers, faces or amounts. Panels scale to fit the screen and never run off the visible area.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/07-panel-merge-sort.png" alt="Sort then merge to PDF" width="320"><br>
  <sub><b>7. Sort then merge to PDF</b> — Reorder files by dragging before merging, add more at any time, then confirm "Merge to PDF" to output in the order shown.</sub>
</p>

### First Launch Notice (Important)

The app is signed with an **ad-hoc signature** (not notarized with an Apple Developer ID). On first launch, macOS Gatekeeper may block it with a "can't be opened" or "unidentified developer" warning. This is a normal prompt for unnotarized apps.

**Option 1 (Recommended): Open via right-click**

1. Locate `FileConverter.app` in Finder (do not use Launchpad).
2. **Control-click** (or right-click) the app icon.
3. Choose **Open** from the context menu.
4. Click **Open** again to confirm.

The app will then be saved as a security exception and can be launched normally afterward.

**Option 2: Allow in System Settings**

1. Try double-clicking the app once (it will be blocked).
2. Open **System Settings → Privacy & Security**, scroll to the **Security** section.
3. Click the **Open Anyway** button (available within one hour after the blocked attempt).
4. Enter your password and click **OK**.

The app will be added to the security exceptions and can be opened normally afterwards.

> These steps follow [Apple's official documentation](https://support.apple.com/zh-cn/guide/mac-help/mchleab3a043/mac). If you have any security concerns, feel free to report them via Issues.

### Re-authorize After Every Upgrade (v4.0 and earlier only)

> **Not needed from v4.1 on**: v4.1 removed CGEventTap together with every **Input Monitoring** and **Accessibility** permission request (that path was trimmed further to a pure in-memory check in v4.3), so upgrades need no re-authorization. This section is kept for users still on v4.0 or earlier.

On v4.0 and earlier the app is **ad-hoc signed**, so every rebuild or new release changes its code fingerprint (`cdhash`). macOS stores permission grants **bound to that fingerprint**, which means your existing **Input Monitoring** and **Accessibility** grants stop working after an upgrade.

System Settings still shows the checkbox as enabled, but macOS no longer delivers keyboard/mouse events to the app. Typical symptoms:

- Holding Shift (or your configured drag modifier) and dragging files no longer brings up the wheel.
- Drag state gets stuck after releasing the mouse until the app is relaunched.

**How to restore (all three steps are required):**

1. Open **System Settings → Privacy & Security → Input Monitoring**, **uncheck** FileConverter and **check it again** (if it is missing, click “+” and pick `/Applications/FileConverter.app`; if a stale entry exists, remove it with “−” and add it back).
2. Do the same sanity check for **Accessibility**.
3. **Quit and relaunch FileConverter** (re-checking without relaunching, or relaunching without re-checking, will not work).

> Since v3.8 the app self-checks its permission state: if the event tap is installed but has never received a single event, it shows a prompt and can open the Input Monitoring pane directly. The grant itself must be made by you — no app can restore it on its own.

**How to avoid this entirely:** sign with an Apple Developer ID and notarize (paid developer account). The fingerprint then stays stable across versions, so upgrades need no re-authorization and Gatekeeper stops prompting. With the current free distribution method, this re-authorization step is unavoidable.

### Changelog

#### v4.4 (2026-12-23)

**Focus: legibility of buttons and text under the system Dark appearance — Light mode is untouched.**

- **New `GlassDarkScrim` layer**: only when the system is in Dark mode does the app draw a low-opacity black backing (Liquid Glass 0.30, Frosted Glass 0.18, `GlassSurface` 0.26, `.window` material 0.20). It lowers the brightness of what shows through the glass instead of turning it into an opaque solid, so the Liquid Glass translucency and refraction are fully kept.
- **A darkened brand gradient for dark-mode fills**: the v4.0 brand gradient rgb(0.55, 0.36, 0.96) → rgb(0.94, 0.45, 0.72) → rgb(0.99, 0.79, 0.40) put white text at only 4.23:1 / 2.68:1 / 1.53:1 across its three stops, with the yellow end far below 4.5:1. v4.4 adds a same-hue, darker variant (rgb(0.3025, 0.1980, 0.5280) → rgb(0.5170, 0.2475, 0.3960) → rgb(0.5445, 0.4345, 0.2200)) that lifts the same white text to 9.86:1 / 7.29:1 / 4.75:1, so the yellow end clears 4.5:1 as well.
- **Every white-on-solid control now picks its own backing**: the `GlassButtonStyle` prominent fill, every solid white-text button on the wheel, the Settings tab pills and the four appearance-selection states all switch between "original gradient in Light / darkened gradient in Dark". In Light mode nothing changes.
- **Disabled labels switched to a hierarchy colour**: six labels that were hard-coded to `.white` now use `.secondary` while disabled and `.white` when enabled, so they no longer wash out against a darkened backing.
- **Darker selection and disc glass**: the selected format tile uses a `black.opacity(0.62)` backing in Dark mode, the disc's brand backing becomes brand at 0.58 plus a 0.26 black scrim, and `ReadableGlassPanel` raises its dark opacity by 0.16 (capped at 1.0); Light mode keeps the original values.
- **Measured contrast**: a disabled button's backing against white text is about 5.39:1 and the selected format tile's white text about 13.11:1 — both clear WCAG AA.
- **Light mode untouched**: every addition is gated on `colorScheme == .dark`; colours, materials and motion in Light mode are identical to v4.1, and the dark side still renders glass through the scrim and refraction rather than a flat fill.
- Universal build (`x86_64 arm64`) in a single package, shared by Apple Silicon and Intel Macs.

#### v4.3 (2026-12-22)

**Focus: the real root cause of the summon problem — the lifetime of the host object.**

- **The actual root cause**: the `GlobalDragMonitor` instance was held by a SwiftUI `@State` on the main window (`ContentView`). Closing the main window destroyed the backing view, taking the monitor and its 0.07 s timer with it; the timer body captures `[weak self]`, so once the object was gone the callback received nil and returned silently — no error, no crash in the log, just a wheel that could never be summoned again after idling or after the window had been closed. v4.1 had rewritten the timer and the decision chain and dropped the TCC dependency, but without spotting this lifetime root cause the problem remained.
- **The fix — process-level singleton ownership**: `App.swift` gains `final class WheelHost` (`static let shared`) with `retain(panel:monitor:)`, which strongly holds the wake panel and the monitor. `ContentView.ensurePanel()` hands both to the singleton when it builds them, so closing the main window no longer affects the wake path.
- **The decision chain is back to a pure in-memory 0.07 s gate**: the cross-process pre-check is gone; an in-memory fast-channel gate plus `CGEventSource.buttonState` reads the real button state, with zero CGEventTap and zero TCC permission.
- **Fixed parameters — zero tolerance, 3.0 s watchdog**: the fast wake channel no longer carries a tolerance, the idle test and the watchdog threshold are both 3.0 s, `updateFastWakeChannel` maintains `fastWakeActive` / `fastPressPoint`, and `resetDragState` clears the fast channel.
- **The event-ledger "self-destruct after 3 s" logic is deleted**: the ledger verdict that caused false failures and silent exits was removed entirely, and `polledDown` / `recover` now read state through `GlobalDragMonitor.globalLeftButtonDown()`.
- **Verified in a real run**: `FAST WAKE ON (inside=1 moved=1 mods=1)` → `SENSOR WAKE` → `DRAG START` → `FAST WAKE OFF (left released)` all appear in order, with 0 error / 0 crash.
- Universal build (`x86_64 arm64`) in a single package, shared by Apple Silicon and Intel Macs.

#### v4.1 (2026-12-21)

**The wake path is rewritten — but not yet cured.** This release reworked the timer and the decision chain wholesale instead of adding another patch, and removed the CGEventTap and TCC permission dependency; the lifetime root cause was not identified at the time, though, so closing the main window still tore the monitor down with the view. The problem was only truly located and fixed in v4.3 — v4.4 is the current, most stable build.

- **CGEventTap and the permission chain are gone**: the entire event-listening path was deleted and the app no longer requests **Input Monitoring** or **Accessibility**, so the "checkbox looks enabled but no event ever arrives" fake-grant state can no longer happen after an upgrade.
- **A 0.07 s lightweight main-thread poll**: instead of relying on system event delivery, the app reads the mouse position on the main thread every 0.07 s, at negligible CPU cost.
- **A 150 pt hotspot at the top centre**: cross-process probing starts only when the cursor enters the circle of radius 150 pt centred on the top middle of the screen, and stops as soon as it leaves.
- **Modifier keys come from `flagsState` and the event's own `modifierFlags`**: no HID-level fallback and no background snapshots; two consistent sources replace the previous four.
- **Cross-process probing changed from a permanent 10 Hz loop to on-demand**: a long idle period can no longer leave behind a probe the system silently disabled while the app still believes it is alive.
- **Haptics wired into every interaction**: expand / collapse, format selection, panel transitions, slider endpoints, drag reordering and completion each use one of three patterns (generic / alignment / levelChange), gated by the sound-and-haptics setting and throttled.
- **Dead code removed**: the permission self-check, self-heal, stop-loss and probe matrix of earlier releases are gone, together with the state fields they needed.
- Universal build (`x86_64 arm64`) in a single package, shared by Apple Silicon and Intel Macs.

- **Leftover issue (fixed only in v4.3)**: this release cured two failure classes — the fake permission grant and the always-on probe — but the wake monitor still hung off a main-window view, so closing that window broke the chain again. The problem was only truly located and fixed in v4.3; v4.4 is the current, most stable build.

#### v4.0 (2026-12-19)

**Three things define this release: a consolidated wake chain, the first full UI overhaul since the project launched, and native Liquid Glass.**

- **A consolidated wake chain**: the whole drag-to-summon chain (multi-source modifier detection, event ledger, background probe snapshots, HID-level fallback) is consolidated with the v3.8–v3.11.5 permission self-checks. After long idle periods, system sleep/wake and external-display hot-plugging, a modifier-held drag still brings the wheel up on the first try. A silent listener now self-heals first, and a prompt is only allowed when the system explicitly reports unauthorised **or** the tap has received zero events since install — no more interruptions in normal use. This release reduced permission false positives, but summoning still depended on CGEventTap and always-on cross-process probing and could still fail after long idle periods; the problem was only truly solved in v4.3, once the host-object lifetime root cause was found (v4.4 is the current most stable build).
- **The first full UI overhaul since launch**: the wheel, second-level tool rings, third-level panels, Settings and the main window were all redrawn around one material / spacing / motion system; sliders are unified into a slim bar (`SlimSlider`) and hover delays are gone, so a hit responds immediately.
- **Built for Liquid Glass on macOS 26 and macOS 27**: on macOS 26 and later the app uses the native Liquid Glass (`glassEffect`) with a light brand tint; large panel frames use true `.clear`-level refraction so the system's own backing never flattens them into a dark solid.
- **Appearance is now four options of material × glow**: Liquid Glass with glow / Liquid Glass without glow / Frosted Glass with glow / Frosted Glass without glow. Switching in Settings applies instantly to the main window, Settings, wheel disc and every panel.
- **Graceful fallback on older systems**: on macOS 13–25, choosing Liquid Glass renders as Frosted Glass with an inline note, so the option never looks broken.
- **Third-level panels scale up and clear the notch**: panels are larger, preview-first, with scrollable controls; every panel level is shifted down by 32 pt so its top edge lands inside the visible area and is no longer hidden under the MacBook notch or camera housing, with vertical clamping and a minimum-scale fallback so nothing overflows on small screens.
- **Audio/video format ring is now a single evenly-spaced circle**: 11 format tiles sit on one ring with measured radius, chord and gap that neither clip nor overlap; the drawing and the hit-testing share the same layout constants, so what you see is what you hit.
- **Image edit / markup / annotate / redact / metadata panels rebuilt**: parameter sliders and live preview share one screen; redaction covers rectangle blocks, freehand strokes and an eraser, with adjustable colour and strength, and panels adapt to the screen.
- **New per-file output and merge sorting**: dropping several images lets you run "Per-file output" with individual settings, or open the merge panel to reorder by dragging, add more files at any time and merge.
- **New multi-file PPT merge**: several `.pptx` files merge into one via OOXML package-level assembly (zip / XML), with no dependency on PowerPoint or Keynote; output verified by converting to PDF with LibreOffice.
- **Fixed "Launch at login" never registering**: the old code treated `.notFound(3)` as "nothing to do", so the login item was never registered at all. It now calls `LSRegisterURL` first, registers whenever the status is not enabled, self-heals, and resolves the app directory, LibreOffice path and developer directory dynamically instead of hard-coding them (status observed going from 3 to 1).
- **Command (⌘) added as a drag modifier**: choose none / Shift / Option / Option + Shift / Command; selecting Command shows an orange note about possible conflicts with system shortcuts.
- **About panel reads the version dynamically**: `CFBundleShortVersionString` and `CFBundleVersion` come straight from the bundle instead of being hard-coded (this build shows "Version 4.0 (40)").
- Universal build (`x86_64 arm64`) in a single package, shared by Apple Silicon and Intel Macs.

#### v3.11.5 (2026-12-11)
- Fixed the recurring "Input Monitoring" false prompt: the self-check treated "other source saw input, listener silent" as a permission failure, but the ledger channel and the listener observe the same input and cannot vouch for each other. Ledger evidence removed; only system polling and probe events count.
- Listener mask now covers right / middle mouse buttons and the scroll wheel: the wake monitor listened to rightMouseDown / otherMouseDown while the tap mask omitted them, so "other source active, listener silent" was guaranteed. Right-clicks, middle-clicks and scrolling now feed the tap as well.
- Verdict switched from tick counting to elapsed time: ticks are 0.1s, so 3 ticks (~0.3s) triggered a rebuild and 20 ticks (~2s) were enough to prompt, inflating one hiccup into a fault. Silent window 20s -> 90s; self-heal needs 8s, prompting needs 60s plus a confirmed failure.
- Hard gate before prompting: only "system reports unauthorised" or "listener has zero events since install" may prompt. Authorised with events means silent self-heal only.
- Fixed listener teardown ordering (`CFRunLoopWakeUp`), removing repeated `deadname notification for untracked port` / `not expecting invalidation` in system logs.
- Fixed log flooding: the tap health check wrote one line per tick (10 identical lines per second); now at most one line per 5 minutes.

#### v3.11.4 (2026-12-11)
- **Permission is now requested when the app becomes active**: previously it was requested from the launch path and a background health-check timer, when the process was not the active foreground app. macOS queues the TCC dialog in that case and only shows it once the app is activated — which is exactly why the prompt appeared minutes late (or not at all on launch). Requests are now centralised in `applicationDidBecomeActive`, after `NSApp.activate`
- **Global request throttling**: measured 9 launches and 6 permission requests within 40 minutes. TCC serialises input-monitoring requests per app, so each extra request pushes the dialog further back. A timestamp is now persisted regardless of outcome, allowing at most one request per 30 minutes
- **Fixed a broken stop-loss counter**: the counter supposed to stop re-enabling after repeated revocations was reset every time the tap was rebuilt, so it never reached the threshold of 8 (observed restarts=14 while stalls stayed at 2–3). It is now an independent counter: after 3 revocations without authorisation, rebuilding stops instead of spinning every 2 seconds
- While unauthorised, tap rebuilding stops entirely; the wheel keeps working through the probe/poll fallback path

#### v3.11.1 (2026-12-11)
- **Fixed the core flaw in permission self-check**: the old rule was "zero events for this listener instance", which becomes permanently dead as soon as the instance has seen a handful of events (e.g. 2). Self-heal and prompting were both bypassed while the system kept revoking the listener. The check now triggers on "listener silent for more than 20s **and** another input source really observed keyboard/mouse activity", no longer depending on an event count being zero
- **Self-heal before bothering you**: once an anomaly is confirmed the listener is silently rebuilt (within about a second); on success a 30s observation window starts instead of turning an internal fault into a popup
- **Self-heal with a stop-loss**: after 3 consecutive rebuilds that still receive nothing, the cause is treated as "permission itself is not effective" — rebuilding stops, one log line is written, and the app falls back to probe/poll driven detection with no functional loss
- **Prompting now requires functional evidence**: the re-authorisation prompt only appears if the wheel has not been shown successfully for 10 minutes. When the probe path still brings up the wheel normally, a silent listener is treated as internal degradation and stays out of your way
- **No more pointless rebuilds while idle**: the health check only enters the rebuild branch when the listener has zero events
- Failed tap creation at launch gets 3s to settle before being considered a fault; obsolete judgement state fields removed

#### v3.10 (2026-12-10)
- **The permission self-check now counts real events**: instead of using "how long the event tap has been installed" as the criterion, it counts the key events actually received inside a zero-event observation window, so a fresh grant or a fresh relaunch is no longer misreported as "permission lost" with repeated prompts.
- **The permission prompt record is now persistent**: the flag moved from an in-memory variable into `UserDefaults` and is bound to the current executable fingerprint (`cdhash` + build info), so each build prompts only once instead of prompting again 20–40 seconds after every launch; a fingerprint change caused by re-authorization re-evaluates it automatically.
- **Tap re-creation after a system disable now backs off**: the app used to re-enable the event tap without limit (observed roughly every 6 seconds locally, hundreds of restarts); it now retries with a backoff interval and clears the prompt record once the tap is healthy again.
- **Tightened the "did we receive real input" check**: modifier-key state no longer counts as user input, reducing the chance of stale key state being mistaken for real keyboard/mouse events and thus for a working grant.
- Corrected the input-related log fields and code comments so self-diagnosis is easier.

#### v3.9 (2026-12-09)
- **Missing-dependency notice is now a startup dialog**: when the launch check finds anything not ready, the app lists the missing items in a dialog with “Install All”; if Homebrew itself is missing it also offers a link to the official site. It prompts once per launch, while the in-window banner keeps showing the live status.
- **Dependency installation now supports Homebrew mirrors** (official / USTC; bottle-only mirrors are used for prebuilt bottles). When the official source stalls or fails the app switches to the mirror automatically, and the mirror can be pinned in Settings.
- **Missing Homebrew is handled by guidance**: the banner offers the official site and a copyable install command for you to run in Terminal yourself — the app never runs the install script for you.
- **LibreOffice detection is now a three-stage probe** (LaunchServices registration → common install paths and PATH → time-limited Spotlight fallback), so non-default install locations are found, with cached results to avoid repeated scans.
- Each dependency is installed independently: one failure no longer aborts the rest, and the reason is written to the log.

#### v3.8 (2026-12-09)
- Identified what was then believed to be **the root cause** of "the wheel stops appearing on Shift-drag after the app has been idle": ad-hoc signing changes the `cdhash` on every build, so the stale TCC Input Monitoring record no longer matches the new signature (`Failed to match existing code requirement ... kTCCServiceListenEvent`). The event tap still gets created and reports itself as enabled, but macOS stops delivering any event to it.
- Added an **Input Monitoring consistency self-check**: when the tap is installed yet has never received any event while other sources (polling, background snapshots, event ledger) do observe real keyboard/mouse input, the app tells the user to re-enable Input Monitoring and relaunch, with a shortcut to the right settings pane.
- Removed the v3.7 "rebuild the monitors unconditionally every 20 minutes" fallback: it targeted a wrong assumption, cannot fix a signature mismatch, and only added background overhead.
- Cleaned up invalid bits in the event-tap mask (`tapDisabledByTimeout` / `tapDisabledByUserInput` shift results are 0, so they never took effect); handling of the system's tap-disabled notifications is unchanged.
- Documented why re-authorization is needed after install/upgrade and the three-step recovery (see the section above).

#### v3.7 (2026-11-06)
- Addressed "the wheel does not appear when dragging files with Shift held after a period of idleness" (a mitigation, not a cure): drag detection now fuses multiple sources (session-wide modifier state, an event ledger, background probe snapshots and the HID-level modifier state), so a single confirming source is enough and no longer depends on one channel.
- Added an event ledger: left-button downs and modifier changes are recorded the moment the event arrives, so the decision still resolves at the instant a drag starts even if other sources drop out momentarily.
- The global monitor and event tap are rebuilt unconditionally every 20 minutes, so they cannot stay dead for long after the system silently revokes or disables them (removed in v3.8: it targeted a wrong assumption and cannot fix a signature mismatch).
- Drag probing is fully off the main thread: a background queue produces snapshots and the main thread only reads the latest generation, removing any chance of a cross-process query blocking the main RunLoop and stalling the heartbeat.
- Modifier state now also falls back to the HID layer, covering the occasional loss of Shift at the session layer.
- Verified at the time: in our own tests, after idling the first Shift-drag brought up the wheel. The underlying chain still relied on CGEventTap and always-on probing, so long idle periods could still break it — only truly solved in v4.3, once the host-object lifetime root cause was found (v4.4 is the current most stable build).

#### v3.4 (2026-11-01)
- Fixed the wheel not appearing when dragging files with Shift held after the app had been idle for a few days: modifier state is now read from the system-wide session state instead of the per-process cache that only refreshes when the app receives keyboard events (measured over a 4-day run, the old check matched about 0.04% of ticks; it now matches on every drag).
- Fixed the collateral failure from window-drag misdetection: the wheel's own transparent always-on-top window is no longer recorded as the drag source window when the mouse goes down, so the panel repositioning at drag start is not mistaken for "the user is dragging a window" and no longer suppresses the drag.
- The modifier check on drop-into-wheel now reads the same session-level state, keeping one consistent source of truth.

#### v3.3 (2026-10-28)
- Fixed "Launch at login" resetting itself after a restart: the toggle is now persisted to preferences and re-read from the actual login-item state on launch; registration is deferred until the app finishes launching, so silent background starts work too.
- Added an install-location check: running from Downloads, the Desktop or an external volume now prompts you to move the app into Applications, so the login item is never bound to a path that can move.
- Background keep-alive: conversion notifications and login-item wiring are no longer throttled by App Nap.
- Power saving: the glow / breathing animations pause while the window is hidden — idle CPU usage drops to roughly 0.8%.
- Fixed the wheel staying on screen when the drag modifier is released after entering the hotspot.
- Dependencies: the app now always uses the system-wide Python interpreter instead of a runtime bundled inside another app; dependency installs fall back across multiple mirrors (USTC / Aliyun / Tsinghua).
- Dependency check: multiple interpreter candidates are probed one by one with a manual refresh, fixing the panel stuck at "refreshing" and the false "missing dependency" reports after a relaunch.

#### v3.2 (2026-10-16)
- Fixed the dependency detection and installation issues: the dependency panel no longer gets stuck refreshing, and missing packages (e.g. pdf2docx) are no longer falsely reported after relaunching the app.
- More reliable interpreter probing: prefers Homebrew Python (`/opt/homebrew/bin/python3`), raises the import check timeout from 3s to 20s, probes multiple interpreter candidates, and distinguishes "interpreter unavailable" from "package not installed".
- Fixed a launch crash caused by duplicated keys in the localization table.

#### v2.0-windows (2026-10-11)
- The Windows build was rebuilt from scratch in C# WPF: dropped Electron and, building on FileFlipper (MIT), fused the design and interaction of the macOS FileConverter into a native WPF app — UI aligned with the macOS build (purple-pink-yellow gradient glow, frosted translucent bubbles, bubble wheel) and the same drag-to-reveal logic.
- Much broader conversion coverage: image formats, PDF (to images / text / Markdown / Word), document formats, PPT→PDF/MD, spreadsheets→PDF, audio/video compression and transcoding, OCR, one-click background removal, plus image / PDF tools (crop, compress, clean, rotate, split, merge).
- Resident tray icon with a right-click "Send to" shortcut; self-contained single file, no .NET installation required.
- The legacy Electron source is archived in the `FileConverter-Windows-Electron/` directory of this repo.

#### v3.0 (2026-10-11)
- Added PPTX / XLSX → Markdown export.
- Completed the PDF tool buttons on the wheel: compress PDF, strip metadata, rotate 90°, split into single pages.
- Multiple images can now be merged into a single PDF / PPTX.
- Markdown output is uniformly labelled "md".

#### v2.11 (2026-10-10)
- docx→PDF conversion returns to stable output: removed the over-processing of embedded screenshot underline, cover page and underlines render correctly again.

#### v2.8 (2026-10-10)
- Fixed the floating ball being accidentally triggered when dragging other app windows (added window movement detection; drag responses are suppressed while a window is being dragged).

#### v2.7 (2026-10-09)
- Fixed the floating dot not disappearing immediately after dragging past the wheel and releasing without dropping.
- Improved drag session handling; normal drop behavior is unaffected.

#### v2.6
- Fixed a race condition between drag-end and drop callbacks (dragging directly from the Dock download stack is no longer killed).
- Merge panel now supports dragging in more files to append to the queue.
- Inline hint when the merge queue has fewer than 2 files.

#### v2.5
- Fixed the completion icon being occluded by other windows.
- Enabled entering the merge panel (PDF merge).

#### v2.4
- Improved drag guards; fixed a freeze when dragging across the wheel without dropping.

See [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases) for earlier versions.

### Features

- **Format Conversion**: Drag files onto the desktop floating wheel and pick a target format. Supports common document, image, audio and video formats.
- **Image Tools**: Crop, add background, redact (rectangle / freehand / eraser), add multiple draggable watermarks, adjust colors.
- **PDF Merge**: Drag multiple PDFs and merge them into a single file.
- **Bilingual UI**: Switch between 中文 and English instantly.
- **Floating Ball Interaction**: A desktop floating dot expands into a conversion wheel when you drag a convertible file onto it.
- **Auto Update**: Automatically checks GitHub Releases and installs new versions.

### Drag Modifier Setting (Important)

**"Drag Modifier"** decides **which key you must hold while dragging files** to summon the conversion wheel. Both the macOS and the Windows build default to **no modifier** (the wheel appears on any drag).

**We recommend switching to a modifier (Shift / Option / Alt):**

- With a modifier configured, ordinary drag-and-drop (e.g. into Finder, browsers, chat apps) is completely unaffected — the wheel only appears when you hold the modifier while dragging;
- If set to "No modifier", the floating wheel will intercept **every** file dragged through its hotspot, so files may get captured by the wheel instead of being dropped into **other apps** (e.g. attaching files in WeChat / email).

> **macOS**: Main window → Settings → General → Drag Modifier → Conversion Wheel — choose No modifier / Shift / Option / Option + Shift / Command (⌘, new in v4.0).
> **Windows**: Settings window → Drag Modifier (or tray → Wheel Trigger…) — choose Any drag (no modifier) / Shift / Alt / Alt + Shift; hold **Ctrl** while dragging to switch to the tool wheel.

### Usage (macOS)

The macOS and Windows builds follow the same logic: **drag files in → pick a format or tool on the wheel → the converted file is saved next to the original**. This section covers the macOS build; see "Windows Version" below for the Windows build.

#### 1. Getting started

1. Launch `FileConverter.app` — the main window opens automatically and a small floating dot (the floating ball) appears on the desktop.
2. Re-open the main window any time: click the **Dock icon**, or use the menu bar **File → New Window**.
3. The toolbar of the main window (left to right): donate, dependency check (wrench), settings (gear), feedback, check for updates; the body holds the drop area and the conversion task list.
4. Each finished task offers a **Reveal in Finder** button.
5. Closing the main window does not quit the app — the floating ball and global drag monitoring keep running in the background.

#### 2. Dragging & the wheel

1. Start dragging one or more files in Finder, hold the configured drag modifier (default: none, i.e. no key needed) and move them onto the floating ball — it expands into the **format wheel**.
2. The wheel lists the target formats available for the dragged file type (image / document / audio & video / PDF …). Hover to highlight, then release the mouse to convert.
3. Drag the files away from the wheel before releasing — the wheel collapses and nothing happens.

#### 3. Sub-menus (tools & merge)

- **Image tools**: with images dragged in, leave the cursor on a format bubble for about 0.5 s to open the image tool ring — compress, clean metadata, edit (colors), annotate (watermark), add background, crop, redact.
- **PDF merge**: drag in several PDFs and hover the merge block to open the merge panel; drag in more files to append to the queue (an inline hint appears when fewer than 2 files are queued).
- **Image merge**: drag in several images and choose "merge to PDF / PPTX" to open the merge panel.

> A light haptic tick fires as the cursor crosses wheel buttons — this is the intended feedback.

#### 4. Drag Modifier setting

- Path: Main window → Settings → General → **Drag Modifier → Conversion Wheel**
- Options: No modifier (default) / Shift / Option / Option + Shift / Command (⌘, new in v4.0; the option warns about possible conflicts with system shortcuts)
- With "No modifier", any drag entering the hotspot expands the wheel.
- We recommend Shift / Option …: ordinary drag-and-drop (Finder, browsers, chat apps) is unaffected, and the wheel only appears while the modifier is held.
- The same Settings page also offers language, appearance (Liquid Glass or Frosted Glass, each with or without glow — four combinations; Liquid Glass needs macOS 26 or later), launch at login, sound feedback and hide Dock icon. The **Formats** tab sets per-extension options (JPG / PNG / WEBP / HEIC / TIFF / BMP / PDF / MP3 / MP4 / DOCX / TXT) for quality, metadata preservation and image compression size.

#### 5. Output location

- Converted files are saved **next to the original**, keeping the original name and changing only the extension (`report.docx` → `report.pdf`).
- If a file with that name already exists, a number is appended (`report (1).pdf`) — **nothing is ever overwritten**.
- After a conversion, click the floating ball or use **Reveal in Finder** in the task list to open the output folder.

#### 6. Auto update

- The app checks GitHub Releases at launch: if a newer version exists it offers "Download update / Later"; when already up to date it stays silent.
- Manual check: Settings → About → Check for Updates.
- Update flow: download the zip asset whose name contains `macOS` → unzip → replace the current app in place (your install location is preserved) → relaunch automatically.

#### 7. Troubleshooting

| Symptom | What to do |
| --- | --- |
| "Apple cannot check it for malicious software" on first launch | See *First Launch Notice* above — Control-click the icon → Open; or System Settings → Privacy & Security → Open Anyway |
| No wheel appears while dragging | Make sure the app is running (main window or Dock icon) and that you hold the configured drag modifier. Since v4.1 summoning needs no Input Monitoring / Accessibility grant — if it still fails, quit and relaunch the app |
| Audio/video conversion fails | Install `ffmpeg` — one-click from the dependency checker |
| WebP output fails | Install `cwebp` |
| Office documents convert poorly | Install LibreOffice (drives the high-fidelity headless conversion) |
| PDF → Word fails | Install the Python package `pdf2docx` |
| Not sure which dependency is missing | Click the wrench button in the main window to open the dependency checker, then click "Install missing dependencies" (Homebrew required) |
| No Dock icon | "Hide Dock icon" is enabled — open the main window via menu bar File → New Window, or turn the option off |
| "Launch at login" fails | Move the app into the `/Applications` folder first |

Manual installation:

```bash
brew install ffmpeg webp                  # audio/video transcoding + WebP
brew install --cask libreoffice           # high-fidelity Office conversion
python3 -m pip install --user pdf2docx    # PDF → Word
```

### Windows Version

As a FileConverter flavor running on Windows (**v2.0**, C# WPF), it is built on FileFlipper (MIT) fused with the design and interaction of the macOS FileConverter, with UI and interaction aligned to the macOS version: purple-pink-yellow gradient glow, frosted translucent bubble picker wheel, and a dark frosted-glass interface. All conversions also complete locally — nothing is uploaded to the cloud, keeping your files private.

- **Features**: image conversion, PDF (to images / text / Markdown / Word), document conversion (docx / md / txt / html / rtf …), PPTX→PDF / Markdown, XLSX→PDF, audio/video compression and transcoding, OCR text recognition, one-click background removal; image tools (crop / compress / clean metadata / 50% resize / rotate / B&W / cutout), PDF tools (merge / compress / clean / rotate / split)
- **Release download**: [v2.0-windows](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v2.0-windows) — `FileConverter-2.0-windows.exe` (self-contained single file, ~170 MB), just double-click to run, no installation needed
- **System requirements**: Windows 10 / 11 (64-bit)

#### Getting started (Windows)

1. Download `FileConverter-2.0-windows.exe` from [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v2.0-windows) (self-contained single file, ~170 MB).
2. Put it in any folder and **double-click to run** — no installation and no .NET runtime required.
3. On first run Windows SmartScreen may show "Windows protected your PC" — click "More info" → "Run anyway".
4. The first launch shows a short tutorial and automatically adds FileConverter to the Explorer right-click **"Send to"** menu.

#### Tray & Settings (Windows)

- FileConverter lives in the **notification area (tray)** in the bottom-right corner; closing windows does not quit it.
- Open Settings by **double-clicking the tray icon**, or **right-click the tray icon → Settings…**.
- The Settings window is also the main window and keeps a taskbar icon while running.
- Tray menu: Settings… / Enabled / Start with Windows / Show in "Send to" Menu / Wheel Trigger… / How to Use… / About FileConverter / Quit FileConverter.

#### Triggering the wheel (Windows)

1. Start dragging a file in File Explorer — a small wheel appears at the **top centre** of the screen; bring the file near it and it expands into the full format circle.
2. Any drag shows the wheel by default; to require **Shift / Alt / Alt + Shift**, switch it in Settings → Drag Modifier (or tray → Wheel Trigger…).
3. **Hold Ctrl while dragging** to switch to the **tool wheel** (crop, compress, cut out, rotate, merge, split …, depending on the file type).
4. Click a bubble to pick a target format, press **Esc** to close, or drag the files away and release to cancel — nothing happens.
5. You can also right-click files → "Send to" → FileConverter (on Windows 11 choose "Show more options" first).

#### Taskbar, quitting & LibreOffice (Windows)

- The Settings window is the main window and always keeps a taskbar icon; the **✕ button only hides it** to the tray.
- Quit: right-click the tray icon → "Quit FileConverter". If the UI is unresponsive, press **Ctrl+Shift+Esc**, find FileConverter in Task Manager and choose "End task".
- **LibreOffice (optional, better fidelity)**: document → PDF conversions go through LibreOffice headless when it is installed; otherwise FileConverter falls back to its built-in renderer and hints "Install LibreOffice for a higher-fidelity PDF" after converting. Install it from [libreoffice.org](https://www.libreoffice.org/download/download-libreoffice/) if you want the higher fidelity — no extra configuration is needed.

> On first run, Windows SmartScreen may show "Windows protected your PC" — click "More info" → "Run anyway". The app is unsigned; this is a normal prompt. You may verify the file hash if concerned.

> Legacy note: v1.0 (Electron) has been superseded by v2.0; its source is archived in the `FileConverter-Windows-Electron/` directory of this repo. See the [v1.0-windows Release](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/tag/v1.0-windows) if needed.

### Support & Feedback

- Bug reports / feedback: [GitHub Issues](https://github.com/f8r4ksv7v4-hub/FileConverter/issues)
- If you like this app, consider supporting the author via [爱发电](https://afdian.com/a/xzy_projects) or [GitHub Sponsors](https://github.com/sponsors/f8r4ksv7v4-hub)

### Download

| Version | Package | Platform | Size | Direct link |
| --- | --- | --- | --- | --- |
| **4.4** (recommended) | `FileConverter-4.4-macOS.zip` | macOS | ~3.3 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v4.4/FileConverter-4.4-macOS.zip) |
| 4.1 | `FileConverter-4.1-macOS.zip` | macOS | ~3.3 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v4.1/FileConverter-4.1-macOS.zip) |
| 4.0 | `FileConverter-4.0-macOS.zip` | macOS | ~3.2 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v4.0/FileConverter-4.0-macOS.zip) |
| 3.11.5 | `FileConverter-3.11.5-macOS.zip` | macOS | ~3.0 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.11.5/FileConverter-3.11.5-macOS.zip) |
| 3.11.4 | `FileConverter-3.11.4-macOS.zip` | macOS | ~3.0 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.11.4/FileConverter-3.11.4-macOS.zip) |
| 3.10 | `FileConverter-3.10-macOS.zip` | macOS | ~3.0 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.10/FileConverter-3.10-macOS.zip) |
| 3.9 | `FileConverter-3.9-macOS.zip` | macOS | ~3.0 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.9/FileConverter-3.9-macOS.zip) |
| 3.8 | `FileConverter-3.8-macOS.zip` | macOS | ~3.0 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.8/FileConverter-3.8-macOS.zip) |
| 3.7 | `FileConverter-3.7-macOS.zip` | macOS | ~3.0 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.7/FileConverter-3.7-macOS.zip) |
| 3.4 | `FileConverter-3.4-macOS.zip` | macOS | ~2.9 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.4/FileConverter-3.4-macOS.zip) |
| 3.3 | `FileConverter-3.3-macOS.zip` | macOS | ~2.9 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v3.3/FileConverter-3.3-macOS.zip) |
| 2.0 | `FileConverter-2.0-windows.exe` | Windows | ~170 MB | [Download](https://github.com/f8r4ksv7v4-hub/FileConverter/releases/download/v2.0-windows/FileConverter-2.0-windows.exe) |

All versions and full release notes live on the [Releases](https://github.com/f8r4ksv7v4-hub/FileConverter/releases) page. On first launch the macOS build is stopped by Gatekeeper; see *First Launch Notice* above.

### Environment Requirements

- macOS 13 or later (Apple Silicon or Intel Mac); the Liquid Glass appearance needs macOS 26 or later and falls back to Frosted Glass on older systems
- Windows 10 / 11 (64-bit)

### License

MIT
