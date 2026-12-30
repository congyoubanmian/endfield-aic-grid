# 终末地工业 · Endfield AIC Grid

[English](README.md) · [下载 v4.2.0](https://github.com/congyoubanmian/endfield-aic-grid/releases/tag/v4.2.0) · [SCADA 插件](https://github.com/congyoubanmian/endfield-aic-scada) · [干员头像包](https://github.com/congyoubanmian/endfield-aic-avatars) · [遥测卡片](https://github.com/congyoubanmian/endfield-aic-telemetry)

这是一款受《明日方舟：终末地》启发的非官方 Kettu 主题。桌面端执行任务时，输入框上方会出现输电载具、水滴或轨道信号。等待授权时，传送带停下，闸门亮起。

![武陵城浅色预览](assets/preview.png)

## 安装与搭配

在发布页下载桌面完整版 ZIP，用 Kettu 的主题选择器导入。已配对的安卓手机可通过桌面端同步。手机单独导入请选安卓直装版 ZIP，该版本省去了桌面组件。

在「区域风景与整套预设」选择「整套 · 武陵城」，即可套用封面配色。切回普通风景后，信号色、圆角和运行指示器各自恢复为单项设置。「对话区蓝图底纹」选择纯净，可以隐藏对话底纹和输入框饰条，保留首页风景。

| 区域预设 | 信号色 | 圆角 | 桌面信号 |
| --- | --- | --- | --- |
| 四号谷地 | 终末地工程黄 | 工业切角 | 输电中继 |
| 武陵城 | 武陵息壤青 | 武陵柔和 | 息壤水流与稳定环 |
| 武陵工业三期 | 提纯息壤青 | 武陵柔和 | 多口暗管与提纯阵列 |
| 帝江号 | 帝江轨道蓝 | 帝江精密 | 轨道扫描 |

## 终末地工业 · Kettu 全家桶

搭配同系列实时电网监控插件与 5 态 Bot 头像包，解锁完整的塔卫二帝江号指挥台体验：

| 扩展 | 类型 | 核心亮点 |
| --- | --- | --- |
| **[Endfield AIC Grid](https://github.com/congyoubanmian/endfield-aic-grid)** | 主题（`v4.2.0`） | 适配 Kettu 0.2.0 的 73/73 全槽位原生组件、8 套 20fps 微动实景全景 + 对话区沉浸透景、48kHz 立体声效（本仓库） |
| **[Endfield AIC Grid SCADA](https://github.com/congyoubanmian/endfield-aic-scada)** | 插件（`v1.1.0`） | 实时 `kW` 电网调度中枢、可配功率与预算阈值、24h Token 潮汐与滞留巡检 |
| **[Endfield AIC Operators & Facilities](https://github.com/congyoubanmian/endfield-aic-avatars)** | 头像包（`v2.0.0`） | 20 款塔卫二 Bot 头像 × 60fps 原生 Rig 动态骨骼 × 5 态实时切换 |
| **[Endfield AIC Grid Telemetry](https://github.com/congyoubanmian/endfield-aic-telemetry)** | 回复卡片（`v1.1.0`） | 对话内可交互 AIC 晶格电表遥测面板，支持容量护栏、排序筛选与节点下钻 |

## v4.2.0 Kettu 0.2.0 73/73 全槽位满贯版

- **补齐 Kettu 0.2.0 新增的 3 个侧栏原生组件槽，重回 73/73（100%）全覆盖（`499 / 500` 文件）**：
  - `sidebar.bot`：侧栏帝江号干员 Bot 行，完整保留 60fps 头像包外环与徽章无裁切，配左侧信号选中条、等宽主机/多会话折叠胶囊与待处理告警按钮。
  - `sidebar.session`：侧栏调度会话行，支持左侧信号选中条、分屏青色轨标、等宽时间与目录/草稿/主机标牌。
  - `sidebar.task`：侧栏工业产线任务行，配进度环、等宽工序计数标牌（`at/total`）与工业快捷操作键。
- **0.2.0 现有组件增强**：`bots.profile` 干员档案右上角新增快捷设置键（`k-action="settings"`），`window.toast` 补齐动作按钮图标插槽（`<k-part name="{button.id}" />`）。

## v4.1.1 全屏实景修复 & 对话区沉浸透景版

- **彻底修复桌面端全景原画被裁切的问题**：将 1600×900 20fps 微动全景从 `.ui-as-app::before`（与 Kettu 内置 `width: var(--side-col); height: var(--title-row)` 拖拽条宽高冲突）迁移至原生全屏背景层 `.kettu-theme-bg[data-theme-bg-region="window"]::before`，新建会话首页完整呈现全屏动态实景，且不干扰窗口拖拽。
- **新增对话区底部沉浸透景**：在聊天对话区底部轻透一层 18%（暗色 22%）同区域微动实景并做顶部渐变羽化，保证阅读清晰度；切到「无底纹（纯净）」或系统「降低透明度」时自动关闭。

## v4.1.0 20fps 流体实景 & 14 套新组件深度精修版

- **8 套活态实景全景帧率翻倍（20fps × 60 帧无缝流体循环）**：四大区域日夜全景全部升级为 3.0 秒 60 帧流畅动画（双波纹武陵息壤水环、帝江号扫描光束、工业三期提纯萤光脉冲、四号谷地航标呼吸与峡谷飘雾），零新增文件（`493 / 500`）、原生 GPU 硬件解码零卡顿。
- **v4.0.0 新增 14 套原生组件全面深检修复**：
  - 修复 `ui.button` 中 `[aria-expanded="true"]` / `[aria-pressed="true"]` 误覆盖主按钮与危险按钮背景对比度的问题，并补充主按钮按下态高亮内框。
  - 修复 `menu.account` 主操作按钮悬停被洗成浅灰底的问题，补充不被切角裁切的内嵌焦点环。
  - 收紧 `composer.tools` 弹窗打开态选择器，并保持全权限危险标签悬停高对比度。
  - 优化 `ui.avatar` 的 Bot 头像边框圆角（去掉切角裁剪），确保配套 **终末地 5 态 Bot 头像包** 的旋转外环与右下角状态徽章 100% 完整无裁切。
  - 为 `ui.input` 补充错误态聚焦红框，为 `ui.input` 与 `settings.item` 补充 `prefers-reduced-motion` 与聚焦导轨保护。

## v4.0.0 活态塔卫二 · 70/70 全槽位 100% 满贯版

- **70 / 70 官方原生组件槽 100% 满贯覆盖**：补齐最后 14 套组件（`composer.tools`、`tasks.card`、`browser.bar`、`settings.frame/row/item`、`menu.account`、`sidebar.account/pages`、`ui.button/input/avatar`、`window.actions`、`panel.launcher`），全客户端不留一处系统默认控件，严格控制在市场 500 文件上限内（`493 / 500`）。
- **8 套无缝微动实景全景原画（1600×900 @ 10fps 帧间压缩动态 WebP）**：四大区域日夜全景全部“活起来”——四号谷地铁塔航标呼吸灯与峡谷漂移薄雾、武陵城荡漾扩散的青色息壤水纹波环、工业三期提纯反应槽萤光脉动、帝江号扫描轨道光束与全息环，8 套总计仅 1.49 MB，原生硬件解码零卡顿。
- **侧栏竖版电影级原画 + 4 套等轴测全息空状态插画**：原地替换侧栏左下角旧 1 KB 简笔 SVG 与 4 组空状态图，升级为定制瑞士工业等轴测硬件插画（协议核心、80m 轨道中继、AIC 遥测示波模块、帝江号前线终端），深浅双色无缝悬浮。

## v3.0.0 协议核心电影级旗舰版（56 套原生组件 + 8 张概念全景原画 + 48kHz 立体声效 + GPU 零卡顿）

- **8 张电影级塔卫二概念全景原画（桌面 1080p 羽化 WebP + 手机高清 PNG）**：为**四号谷地、武陵城、武陵工业三期、帝江号**量身定制日夜双版超精绘全景底景，顶部采用平滑 S 曲线透明羽化自然融入底色，正文区 100% 清晰无遮挡，底部地平线与新会话页直接拉满 3A 游戏终端质感。
- **48kHz 立体声物理合成音效 & 30fps 超采样全息动态 WebP 徽章**：5 套跨端通知音效升级为带立体声混响与机械继电器触感的高解析 WAV；5 套运行徽章（供电桩、暗管、息壤波环、源石核心、警示三角）升级为 128→64px 超采样发光动态 WebP，浏览器原生硬件解码，零额外文件占用。
- **一次补齐 32 套桌面原生组件（累计覆盖 56 / 70 官方槽位）**：
  - **全局原子仪表**：`ui.ring`（12 分度校准协议能量环）、`ui.bar`（AIC 晶格分段电表条）、`ui.spinner`（双层源石菱形共振核心）、`ui.switch`（I/O 刻度机械拨片断路器）、`ui.checkbox`（切角协议自锁键）、`ui.badge`（菱形状态点等宽铭牌）、`ui.segmented`（凹槽机械分段器）。
  - **输入终端与对话完全闭环**：`composer.queue`（仓储巴士编号货柜车厢）、`composer.model`（协议核心调度钮）、`composer.notice`（工业边条遥测横幅）、`thread.footer`（干员执行回执条）、`thread.latest`（塔卫二坐标归位切角信标）。
  - **帝江号指挥台、设置中心、右键菜单、产物、定时任务、市场与系统托盘**：`bots.profile`、`bots.task`、`board.card`、`tray.widget`、`sidebar.host`、`sidebar.project`、`menu.frame`、`menu.item`、`popover.frame`、`tooltip.frame`、`artifacts.card`、`artifacts.bar`、`market.card`、`routines.card`、`plugins.item`、`settings.header`、`settings.group`、`settings.nav`、`panel.tab`、`search.result`。
- **全链路 GPU 合成零卡顿重构 + 全球本地化**：全部动画迁移至纯 GPU `transform` + `opacity`（0 个主线程布局/重绘关键帧），背景图层 `contain: strict` 隔离，移除通用 `*` 滚动条选择器；同步新增日文（`ja`）与繁体中文（`zh-TW`）本地化。

## v2.8.3 新会话页标题宽度与字标对齐修复

- 修复自定义 `thread.empty` 节点缺少 `.ui-as-start__title` 且 `:scope` 启用 `container-type: inline-size` 导致宽度坍缩为 `0px`（`AIC / GRID` 右偏、问候语单字竖排）的问题，补齐 `align-self: stretch; width: 100%; max-width: 672px; margin: 0 auto;` 与下方输入框左对齐。
- 将 `AIC / GRID` 字标字号改为基于容器宽度的 `clamp(42px, 14cqi, 104px)` 以适配分屏窄栏，并同步扩展 `theme.css` 匹配 `[data-kc='thread.empty']`。

## v2.8.2 弹窗定位、拓扑节点与组件契约巡检修复

- 修复 `dialog.frame` 根节点误设 `position: relative; overflow: hidden;` 导致「连接拓扑 → 展开」等全屏/居中弹窗错位与滚动截断的问题。
- 移除运行期输入框 `.ui-ccc` 上的 `container-type: inline-size`（传送带载波改为 `left` 百分比行程），避免触发 `contain: layout` 导致运行期间内部 `position: fixed` 浮层定位异常。
- 重构 `.topo-node` 样式为无损的 `--topo-ring` 语义环，移除会破坏胶囊形状与原生悬停/聚焦/选中光环的 `!important` 边框、切角和内阴影。
- 补全 `usage.limits` 缺失的错误提示、帮助插槽与操作按钮（打开/重试/重置等），补全 `composer.foot` 的 `plugins` 插件插槽，为 45° 切角按钮增加不被裁剪的内嵌 `:focus-visible` 焦点环与急停断路器内框，去掉审批卡多余的 `overflow: hidden`，并为 `usage.totals` 补充 `min-width: 0`。

## v2.8.1 浅色按钮与全风格对比度巡检修复

- 修复权限审批卡主按钮（`.ui-prc__btn--primary`）被次按钮选择器误覆盖导致的浅色「允许一次」白字白底问题，并统一修复审批/机器人/提问决策卡主按钮、快捷键徽章与主按钮悬停反馈。
- 去除权限卡顶部警示斜纹中央的竖线断口，统一暗色纸墨模式直角变量，修复浅色「整套 · 武陵工业三期」主按钮渐变及托盘警示字对比度至 WCAG AA 以上，并让 `composer.send` 队列/续传态图标随 `--on-fill` 自适应深浅色。

## v2.8.0 满配进化版

- **Kettu 0.1.111 全量色板 100% 覆盖（270 Token）**：补齐 Mermaid / SVG 流程图（`diagram-*` 终末地蓝图配色）、Diff 差异区与终端查找高亮、Bot 头像底纸、8 色项目图标、Artifact 种类、Live Pane 与 Ultra 提示词等 85 项官方色板。
- **新增 4 套高出镜率原生组件（总计 24 套）**：新增 `composer.send`（工业推进 / 急停断路器键）、`thread.code`（源石三联灯固件代码顶栏）、`thread.user`（管理员指令气泡）与 `ui.steps`（AIC 工序晶格进度轨）。
- **深色倒角底板图标全量补齐（40 枚）**：补齐剩余 17 枚技术类底板图标（`cpu`、`chip`、`brain`、`robot`、`database`、`package`、`plug` 等）的深色专用 SVG。
- **大幅瘦身与无障碍修复**：合并清理 92 个被遮罩隐藏的冗余图标与 6 个孤立文件（总文件数从 478 降至 ~400 / 500）；6 张手机底景 PNG 无损压缩节省 827 KB（-66%）；新增单选「武陵工业三期 · 暗管提纯」可自由搭配纸墨直角；默认动效启用 `alert.webp` 警示脉冲；修复 Android 侵蚀红深色主按钮 WCAG AA 对比度，并补全 7 个按钮组件 `:focus-visible` 与动画组件 `prefers-reduced-motion` 保护。

## v2.7.1 发布一致性

统一市场与安装包的浅色、深色封面，版本标识更新为 `v2.7.1`；复核窄屏布局、焦点可见性和触控区域，保持 8 个顶层选项不变。补齐搜索、发送、添加、附件、复制、方向与播放控制等桌面图标映射；Android 仍使用客户端原生图标。

## v2.7 低频巡检

「节能低频」现在使用静态指示器、静态母线和 12 秒低亮慢速载波，停止连续母线流光；「静默停机」继续关闭全部主题动画。没有新增顶层选项。

## v2.6 纸墨变体

`v2.6.1` 修正新会话标题的宽度收缩，问候语保持正常横排，字标在窄窗口中保持左对齐。`v2.6.2` 同步 `composer-radius` 与各区域预设，纸墨模式下输入框、正文、写入区和排队卡片统一为直角。

- **纸墨直角**：在「机箱几何倒角」选择纸墨直角，关闭切角、材质渐变与金属高光。
- **纸面等高线**：在「对话区蓝图底纹」选择纸面等高线，使用原创测绘曲线；桌面端升级为 SVG，安卓使用 PNG 平铺。
- **AIC / GRID 字标**：新会话页使用实心 AIC 与空心 GRID，并保留客户端原有的问候语。
- **黄色使用规则**：浅色中黄色主要保留给按钮与选中填充，焦点和当前位置使用墨色。

视觉规则研究参考了 [mcode-endfield-skin](https://github.com/RoderickEzreal/mcode-endfield-skin) 与 [dsh-skin-endfield](https://github.com/Alooshy0827/dsh-skin-endfield)；本包的等高线、字标和组件实现均为本主题原创。

## v2.5 总控中枢与武陵工业三期

- **武陵工业三期**：新增多口暗管、提纯设备、环境监测终端与反应池的原创矢量场景，附手机位图和输入框饰条。
- **帝江号总控中枢**：请求面板使用待办票据，活动栏数量显示真实待办数；收件箱卡片沿用统一工业材质。
- **生产计划与运行阶段**：计划芯片使用真实进度和状态色，运行条区分思考、工具、写入、等待与静默状态。
- **环境监测读数**：输入框底部可显示真实 Token 速度、缓存倒计时、缓存命中、上下文占比、额度及账户状态。

新版组件在不支持它们的 Kettu 版本中由客户端原生界面兜底。安卓可导入新区域配色、位图风景和饰条。

## v2.4 材质与排版

- **瑞士网格排版**：栏目标题、技术标签和用量数字统一对齐，数字启用表格宽度。
- **工业材质**：卡片使用轻量搪瓷渐变，输入框与次按钮使用细金属高光，无新增位图资源。
- **机械控制件**：主按钮、开关、滑块、通知操作与焦点框使用一致的机械反馈。
- **双端降级**：桌面呈现完整材质；安卓继续使用原生颜色、圆角、风景和饰条。

## v2.3 生产调度

- **生产蓝图**：计划步骤、协议推演、工具工位与文件变更装箱单使用同一套轨道语言，运行、完成和失败均来自真实状态。
- **缓存仓储回流**：输入、缓存读取、缓存写入与输出围绕协议核心连接，线路强度使用真实 Token 构成占比；上下文压缩以蓝图归档表示。
- **多智能体并网**：子任务通过独立支路接入连续母线，区分运行、等待、完成、失败和停止状态。
- **区域运行语言**：四号谷地使用硬朗输电轨，武陵城使用圆形水网节点，帝江号使用断续遥测轨。

所有状态装饰均不显示虚拟进度、真实功率或 Token 流速。「电网动效强度」支持全功率、节能低频和静默停机，静止模式保留完整静态线路。

## 桌面与安卓

桌面端提供 20 个组件模板，覆盖推理强度、会话步骤、子任务、代码变更、用量、总览、弹窗和通知。文件树配有文件与文件夹图标。代码配色、信息密度和动效可分别调整。

安卓端使用原生控件，支持主题配色、首页风景和输入框饰条。子任务与会话状态沿用主题的语义色。自定义 HTML 组件和 CSS 动画仅在桌面端运行。封面为布局示意，推理档位的功率数字仅作装饰。

![武陵城深色预览](assets/preview-dark.png)

## 署名与许可

作者为 **Endfield AIC Community**。主题代码、自制插画、图标、运行指示动画及合成提示音按 MIT 许可分发，许可全文见 [英文说明](README.md)。Chakra Petch 字体版权归 The Chakra Petch Project Authors 所有，按 SIL OFL 1.1 分发，许可全文随附于 `theme.css`。

本主题为独立爱好者作品，与 Kettu 或[游戏发行方](https://endfield.hypergryph.com/)无官方关联。相关名称及商标归各自权利人所有。
