# Zotero Assistant

**Zotero 7–11 全能本地科研与 AI 文献精读工作台（期刊分区 · 划词与公式双语 PDF · 引文核查 · PRISMA 初筛 · Obsidian / MindLoom 同步）**

- **官网与下载**：https://za.hesperosai.com/download/
- **中文文档**：https://za.hesperosai.com/docs/
- **6 款免费在线科研工具箱**：https://za.hesperosai.com/tools/ （AI 假文献核验 / DOI 转 GB/T 7714 & BibTeX / SCI 期刊分区与 CCF 速查 / 文献综述对比矩阵 / PRISMA 2020 流程图 / Karpathy 知识库蓝图，免登录即开即用）
- **English Homepage & Free Tools**：https://za.hesperosai.com/en/ · https://za.hesperosai.com/en/tools/
- **适配版本**：**Zotero 7.0 – Zotero 11**（已支持 Zotero 10 / 11 多主窗口与新版架构）；本地桌面协同服务支持 **Windows 10/11（x64）** 与 **macOS（Apple Silicon M1–M4）**
- **最新公开版本**：`v4.5.6`
- **联系与反馈**：support@hesperosai.com

---

## 核心功能

### 免费版（Free · 永久免费，无需登录）
- **期刊指标与分区常亮列**：文献列表直显中科院分区（含 Top 标记）、JCR Q1–Q4、影响因子与计算机 CCF A/B/C 等级（本地 SQLite 离线缓存，秒开不卡）。
- **PDF 阅读器划词翻译与学术生词本**：保留专业术语上下文，就地弹出双语译文并沉淀生词。
- **阅读进度条与 Obsidian 同步状态列**：自动追踪文献阅读进度。
- **100% 本地硬盘存储**：不静默上传用户 PDF 全文与笔记。

### 专业版（Pro · 含 14 天全功能免费试用，无需提前绑卡）
- **多智能体带页码精读**：接入本机已有 Claude Code / Codex / AntiGravity 或第三方 API，支持单 Agent 与多角色交叉挑刺，所有结论强制附带精确 PDF 原文页码跳转。
- **保留公式整篇双语对照 PDF**：内置 BabelDOC 版面保真引擎，翻译双栏论文不炸数学公式、图表与排版。
- **手稿引文真伪与本地 PDF 逐句核查**：粘贴草稿、LaTeX `\cite{}` 或参考文献列表，结合 Crossref / OpenAlex 与本地 Zotero PDF 原文揪出假文献、错年份与张冠李戴，导出净版 `.bib`。
- **PRISMA 2020 双盲文献初筛**：选定任意集合执行双角色背靠背初筛、冲突置顶人工裁决、可选写回 `ZA:PRISMA-*` 标签并导出出版级 PRISMA 2020 矢量图。
- **Obsidian / WikiLoom / MindLoom 原生双向同步**：双区锁定无损同步绝不覆盖手写笔记，支持将综述对比矩阵导出为 MindLoom 多维表格（`.table.md`）与流程图（`.flow.md`）。
- **内置 MCP 服务与 7 天离线使用**。

---

## 安装方式

1. **推荐（新手一键安装 / AI 一句话安装）**：前往 [官方下载页](https://za.hesperosai.com/download/) 复制一句话发给豆包 / WorkBuddy / Claude Code / Codex 自动安装，或下载对应平台的图形向导安装包（macOS Apple Silicon `.pkg` / Windows 10/11 64 位 `.exe`，约 8 MB）。
2. **通过 Zotero 插件市场或手动安装 `.xpi`**：在 Zotero 7–11 中打开 `工具 → 插件` → 点击右上角齿轮 → `Install Add-on From File...` 选择 `zotero-assistant.xpi` 并重启 Zotero。若仅安装了 `.xpi`，首次打开面板按引导下载约 8 MB 本地协同服务即可（默认随 Zotero 启动自动唤醒、关闭 Zotero 自动退出，零后台常驻占内存）。

---

## 隐私与合规说明

- 文献库数据库（`zotero.sqlite`）与 PDF 附件均在用户本机只读访问；如需写回标签/笔记，通过插件安全队列执行。
- 仅在用户主动触发联网核验（如 Crossref / OpenAlex 公开元数据查询或账户授权校验）时发起对应请求。
- 插件不含广告、不捆绑无关软件、不静默上传文库内容。详见 [隐私政策](https://za.hesperosai.com/privacy)。
