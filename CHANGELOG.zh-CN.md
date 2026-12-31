# 更新日志

## v5.0.2（2026-12-30）
- **Windows 覆盖升级全链路根治**：安装程序覆盖升级时先通过 `/api/v1/system/shutdown` 自动停止旧版运行中的 `zotero-daemon.exe`，采用 Windows `.exe.old` / `.xpi.old` 原子替换规避文件占用报错，并校验重启后运行的新版本；桌面引擎自更新重启同步升级为基于环境变量的 PowerShell 进程等待拉起，彻底兼容含空格或 `&` 的用户目录。
- **Zotero 侧栏原生直开 OAuth 授权页**：Zotero 侧栏登录页、Pro 引导卡与设置页 3 处「一键登录」全部改为传入 `openBrowser: false` 并直接通过 `Zotero.launchURL` 拉起完整授权链接，同时为后台 `ShellExecuteW` 补齐 Win32 STA COM 初始化与独立线程执行。
- **Windows 插件内一键安装与自动升级引擎修复**：统一 `daemon-installer.js` 与 App Hub 的 Windows 平台标识（`windows` / `win32` 双向兼容），并在检测到已装旧版引擎时自动升级替换，修复仅装 `.xpi` 时 Windows 端提示未找到适配引擎的问题。

## v5.0.1（2026-12-30）
- **Windows 浏览器一键登录与 Obsidian 跳转根治修复**：将桌面引擎、Obsidian 深度链接与安装向导中的 Windows 浏览器/协议拉起全部升级为原生 Win32 `ShellExecuteW`（`shell32.dll`），彻底消除含 `&` 多参数链接在 Windows 10/11 下被 `cmd.exe` 截断导致登录失败的问题。
- **本地控制台直开登录页与等待态兜底**：本地控制台登录改为由当前浏览器直接打开授权页（`openBrowser: false`），并在控制台与 Zotero 侧栏等待登录态新增「打开登录链接 / 复制登录链接」兜底按钮，弹窗被拦截亦可顺畅完成授权。
- **出版台引文制式、下载分流与体验精修**：修复 `/publish` 工作台默认选择 `GB/T 7714-2025` 引文实时解析与导出触发 422 校验错误的问题（补齐 `gbt7714_2025` 与国标著者-出版年制全选项），修复全球镜像下载路径并优化 8 客户端 MCP 卡片单行排版。

## v5.0.0（2026-12-29）
- **旗舰大版本：装一个顶十个 · Zotero × Obsidian × Word 端到端科研生产力引擎**。
- **【Free 永久免费】纯 Rust 全能文献工具箱（一站替代 Jasminum / Zoplicate / Better BibTeX 基础 / Attanger / 撤稿体检）**：新增中文 CNKI/万方/硕博论文题录与多级 PDF 大纲识别、三层智能去重与白名单（DOI/PMID/arXiv/预印本转正/模糊去重）、100% 合法 OA 全文瀑布补全（Unpaywall / OpenAlex / arXiv / Europe PMC / Semantic Scholar）、撤稿/EoC/PubPeer 与中科院预警期刊诚信扫描、下载目录 PDF 智能匹配与安全废纸篓体检，以及 Live `.bib` / CSL-JSON 原子导出与 GB/T 7714-2025 快捷复制。
- **【Free 永久免费】期刊指标常亮列与阅读流体验全面升级**：中科院 Top / JCR / IF / CCF 常亮列支持 EasyScholar 自定义数据集、本地知识库 JSON 导入导出与设置页各列独立开关；Zotero PDF 阅读器新增悬停引文/图表卡、`Alt+1..5` 阅读流标签与 `Cmd/Ctrl+Shift+C` 快捷引文面板。
- **【Free + Pro】24 套 Obsidian 学科笔记模板商城**：永久免费开放 8 套学术笔记模板，Pro 解锁 16 套学科精品模板 + 自定义模板包 JSON 导入导出（覆盖临床 PICO/RCT、计算机顶会复现、社科实证、人文法学、基金评审与卡片盒知识图谱），坚持双区无损合并绝不覆盖手写想法。
- **【Pro 旗舰能力】Obsidian → 学术 Word (`.docx`) & LaTeX (`.tex + .bib`) 零 Pandoc 原生出版工作台**：纯 Rust 原生 OOXML 引擎直接将含 `[@citekey]` 的 Markdown 草稿渲染为中文学位论文规范（黑体/宋体/1.5倍行距/三线表/上标引文/GB/T 7714-2025）或英文顶刊排版（APA 7 / IEEE / Nature / Vancouver / MLA 9）。
- **【MCP 生态扩容】8 客户端一键 MCP 配置向导 + `<20ms` 中英混合本地检索 + 8 项新 MCP 工具**：一键接入 Claude Desktop/Code、Codex、Cursor、Windsurf、VS Code、Antigravity、WorkBuddy，内置 MCP 工具扩展至 19+ 项。

## v4.6.0（2026-12-28）
- **Zotero 7–11 全面适配与面板外链根治**：实机通过 Zotero 10.0.11 验证并修复 Zotero 11 多主窗口划词路由；在插件侧边栏根层接入 `Zotero.launchURL` 统一外链拦截，仅装 `.xpi` 未装桌面引擎时点击「下载桌面引擎 / 购买授权」可 100% 稳定拉起系统浏览器并自动降级跳官网，消除死链。
- **Zotero Assistant → MindLoom 科研桥接 v1.0**：支持在 Zotero 文献条目右键或侧边栏一键将文献证据矩阵（`.table.md`）、PDF 批注与已核验证据链发送到 MindLoom（Obsidian 插件或桌面端）。
- **10 大纯 Rust 学术内核引擎与内置 MCP 扩容**：新增零 Token 毫秒级题录清洗 Linter、五大制式引文直出（GB/T 7714 / APA 7 / IEEE / BibTeX / RIS）、ISO-4 期刊缩写与自定义 Citekey、文末 References 解析、IMRaD 与 SCI 写作语步提取、图表题注与讨论索引、PDF 附件安全重命名归档、文库阅读统计看板与独立 `.bib`/`.ris` 导入。
- **本地控制台全新升级与 DeepSeek Harness 支持**：新增 Token / 费用消耗统计与热力图、实时模型发现、自定义多智能体团队编排预设及 DeepSeek Harness（`dsh`）接入。

## v4.5.6（2026-12-27）
- **随 Zotero 自动启停（零后台常驻）**：本地协同引擎默认采用 Zotero 托管模式——启动 Zotero 秒级自动唤醒，关闭 Zotero 后自动清理子进程并干净退出；插件离线栏、设置页与控制台均提供一键「重启服务」入口。
- **插件市场独立 `.xpi` 引导优化**：通过插件市场仅安装 `.xpi` 时，面板明确展示本地桌面引擎下载入口与重试连接按钮，避免无提示灰置。
- **稳定性与界面精修**：修复 macOS 从 Dock 启动 Zotero 时的扩展加载路径兼容性问题，以及控制台通用设置页左右卡片底部齐平与紧凑排版。

## v4.5.5（2026-12-26）
- **极简首屏授权与试用引导**：合并登录与 14 天试用为一键主按钮（登录后自动同步已购权益或自动开启试用，避免未登录点击报错）；兑换码 / 授权码输入框收纳至默认折叠的「高级」入口；右上角新增一键 `中文 / EN` 切换。
- **方案 A 双语 PDF 排版引擎按需下载**：主安装包保持轻巧秒装（默认不捆绑 ~380 MB 排版引擎与离线模型）；插件与控制台内提供「一键下载并启用排版引擎」与实时进度条，自动经 COS/R2 双云镜像与 SHA-256 校验安装，安装一次永久离线可用。
- 控制台新增 `?upgrade=1` 弹窗深链，并同步升级 `Pro` 商业化侧栏与套餐展示。

## v4.5.2（2026-12-25）
- 新增 macOS 原生图形化 **`.pkg` 安装包**（`Zotero-Assistant-Installer-macOS-arm64.pkg`）：安装至 `/Applications` 后自动清理隔离标记并拉起图形化配置向导，全程纯鼠标操作，无需任何终端命令。
- 官网下载页升级为面向新手的纯图形引导；同步接入 `hesperos-lab/zotero-assistant` 公开分发仓自动发布。

## v4.5.1（2026-12-25）
- 修复 macOS Apple Silicon 安装包（`Zotero Assistant Installer.app` 与 `Zotero Assistant.app`）未封签 `Info.plist` 导致的 Gatekeeper「已损坏，无法打开」问题：升级为完整 `codesign` 封签 + `AppIcon.icns` 图标 + Apple `ditto` 归档 + CI 严格验签门禁。
- 官网新增 macOS 一键免弹窗安装脚本（`https://za.hesperosai.com/install.sh`）与 `xattr -cr` 排错引导。

## v4.5.0（2026-12-25）
- 新增 **手稿引文真伪与本地 PDF 原文逐句核查**：自动识别夸大引述、否定结论漏读与虚构引文，导出净版 `.bib`。
- 新增 **PRISMA 2020 双盲文献初筛工作台**：双角色背靠背初筛、去重、冲突一键裁决、可选写回 Zotero 标签与 SVG 流程图导出。
- 新增 **MindLoom 原生文件导出**：支持一键输出 `.table.md` 多维表格与 `.flow.md` 可编辑流程图至 Obsidian Vault 或本地下载。
- 官网上线中英文双语与 3 个免登录在线科研工具。

## v4.4.1
- 强化客户端与插件安全防护，修复官网移动端顶栏与定价周期切换体验。

## v4.4.0
- 完善 Free 免费版 / 14 天全功能免费试用 / Pro 订阅权益体系与 7 天离线使用能力。
