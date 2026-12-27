# Zotero Assistant

**Zotero 7 / 8 本地文献精读、期刊指标查询、手稿引文核查与 Obsidian 双向同步插件**

- **官网与下载**：https://za.hesperosai.com/download
- **中文文档**：https://za.hesperosai.com/docs
- **免费在线科研工具箱**：https://za.hesperosai.com/tools （假文献核验 / PRISMA 2020 流程图 / Karpathy 知识库蓝图，免登录即开即用）
- **适配版本**：Zotero 7.0 及以上（含 Zotero 8）；桌面协同服务支持 macOS（Apple Silicon M1–M4）与 Windows 10/11（64 位）
- **最新公开版本**：`v4.5.6`
- **联系与反馈**：support@hesperosai.com

---

## 核心功能

### 免费版（Free · 永久免费，无需登录）
- **期刊指标与分区查询**：本地缓存中科院分区、JCR 分区、影响因子与 CCF 等级。
- **PDF 阅读器划词翻译**：保留学术术语上下文，支持生词本沉淀。
- **外部辅助工具发现与状态检测**。
- **100% 本地硬盘存储**：不静默上传用户 PDF 全文与笔记。

### 专业版（Pro · 含 14 天免费试用，无需提前绑卡）
- **手稿引文真伪与本地 PDF 原文逐句核查（v4.5 新增）**：粘贴草稿段落、LaTeX `\cite{}` 或参考文献列表，优先比对本地 Zotero PDF 全文，识别夸大引述、否定结论漏读与虚构引文，导出净版 `.bib`。
- **PRISMA 2020 双盲文献初筛工作台（v4.5 新增）**：选定任意集合执行双角色背靠背初筛，去重、冲突置顶人工裁决、可选写回 Zotero 标签并生成可投稿 PRISMA 2020 SVG 流程图。
- **多智能体文献精读与保留公式双语 PDF 排版**。
- **Obsidian / MindLoom 原生联动（v4.5 新增）**：支持综述矩阵导出为 MindLoom 原生多维表格（`.table.md`）与 PRISMA 流程图（`.flow.md`），重复同步无损保留个人批注。
- **7 天离线照常使用**。

---

## 安装方式

1. **推荐（新手一键安装）**：前往 [官方下载页](https://za.hesperosai.com/download) 或本仓库 [Releases](https://github.com/hesperos-lab/zotero-assistant/releases) 下载对应平台的桌面安装包（macOS Apple Silicon `.pkg` / Windows 64 位 `.exe`，约 8 MB），纯图形向导自动完成插件与本地协同引擎部署。
2. **通过 Zotero 插件市场或手动安装 `.xpi`**：打开 Zotero → `工具 → 插件` → 点击右上角齿轮 → `Install Add-on From File...` 选择 `zotero-assistant.xpi` 并重启 Zotero。若仅安装了 `.xpi`，首次使用时按面板内提示下载约 8 MB 的本地协同引擎即可（默认随 Zotero 启动自动唤醒、关闭 Zotero 自动退出，不常驻后台占内存）。

---

## 隐私与合规说明

- 文献库数据库（`zotero.sqlite`）与 PDF 附件均在用户本机只读访问；如需写回标签/笔记，通过插件安全队列执行。
- 仅在用户主动触发联网核验（如 Crossref / OpenAlex 公开元数据查询或账户授权校验）时发起对应请求。
- 插件不含广告、不捆绑无关软件、不静默上传文库内容。详见 [隐私政策](https://za.hesperosai.com/privacy)。
