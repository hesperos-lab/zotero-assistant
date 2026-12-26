# 更新日志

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
