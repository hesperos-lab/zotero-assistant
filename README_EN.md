# Zotero Assistant

**One Pure-Rust Engine Replacing 10 Add-ons · Zotero × Obsidian × Word End-to-End Research Productivity Workbench for Zotero 7–11.**

- **Website & Downloads**: https://za.hesperosai.com/en/download/
- **6 Free Browser Tools (No Login)**: https://za.hesperosai.com/en/tools/ (AI Fake Citation Checker, DOI/arXiv to BibTeX & APA 7 Converter, Journal Quartile & OpenAlex APC Finder, Literature Matrix Builder, PRISMA 2020 Diagram Generator, Karpathy LLM Wiki Vault Blueprint)
- **Compatibility**: **Zotero 7.0 – Zotero 11** (including Zotero 10 & 11 multi-window support); local desktop companion for **Windows 10/11 (x64)** & **macOS (Apple Silicon M1–M4)**
- **Latest Release**: `v5.0.0`
- **Support**: support@hesperosai.com

---

## Highlights

### Free Forever (No Sign-Up Required)
- **Inline Journal Metrics Columns**: CAS Top, JCR Q1–Q4, Impact Factor (IF) & CCF A/B/C badges directly in the Zotero item tree, with **EasyScholar custom datasets**, **local JSON knowledge-base import/export**, and **per-column toggles** in settings (local SQLite cache, instant scrolling).
- **Pure-Rust All-in-One Literature Toolbox** (replaces Jasminum / Zoplicate / Better BibTeX basics / Attanger / retraction checkers):
  - Chinese CNKI / Wanfang / thesis metadata parsing & multi-level PDF outline extraction;
  - 3-tier smart deduplication + whitelist (exact DOI/PMID/version-agnostic arXiv/ISBN, preprint → published auto-promotion, CJK & English fuzzy matching);
  - 100% legal OA full-text PDF waterfall (Unpaywall / OpenAlex / arXiv / Europe PMC / Semantic Scholar);
  - Retraction, Expression of Concern, Erratum, PubPeer peer comments & CAS warning-journal integrity radar;
  - Smart Downloads folder PDF matcher & safe trash audit;
  - Live `.bib` / CSL-JSON atomic export & **GB/T 7714-2025** quick copy.
- **8 Free-Forever Obsidian Academic Note Templates**: Two-zone lossless merge ensures re-syncing never overwrites handwritten notes or wikilinks.
- **Zotero PDF Reading-Flow UX**: Hover citation/figure cards inside the PDF reader, `Alt+1..5` reading-flow tags, `Cmd/Ctrl+Shift+C` quick citation palette, selection translation & academic glossary, plus reading progress & Obsidian sync status columns.
- **8-Client 1-Click MCP Setup Wizard & `<20ms` Bilingual Hybrid Search**: Configure Claude Desktop, Claude Code, Codex, Cursor, Windsurf, VS Code, Antigravity & WorkBuddy in one click, with sub-20ms CJK+EN BM25F local library search.
- **100% local disk storage** with zero silent PDF uploads.

### Pro (14-Day Full Trial, No Credit Card)
- **24-Template Obsidian Marketplace (16 Pro Discipline Templates + Custom JSON Pack Import/Export)**: Covers clinical evidence-based medicine (PICO/RCT), CS top-conference reproducibility, empirical social science, humanities/law, grant review, and Zettelkasten knowledge graphs.
- **Zero-Pandoc Obsidian → Academic Word (`.docx`) & LaTeX (`.tex + .bib`) Publishing Workbench**: Skip fragile Better BibTeX + Zotero Integration + Templater + Pandoc + CSL pipelines. Our pure-Rust native OOXML engine compiles `[@citekey]` Markdown drafts directly into Chinese thesis layouts (SimSun/SimHei, 1.5x line spacing, three-line tables, superscript citations, GB/T 7714-2025) or top English journal styles (APA 7 / IEEE / Nature / Vancouver / MLA 9).
- **Multi-Agent Page-Grounded Paper Reading**: Connect local Claude Code / Codex / AntiGravity or BYOK OpenAI-compatible gateways with mandatory PDF page anchors.
- **Formula-Intact Bilingual PDF Layout**: Powered by BabelDOC so two-column layouts, tables, and inline LaTeX equations stay intact.
- **Manuscript Citation & Local PDF Claim Grounding**: Audit draft prose, LaTeX `\cite{}`, or reference lists against Crossref, OpenAlex, and your local Zotero PDFs, then export clean `.bib`.
- **Dual-Role Blind PRISMA 2020 Screening**: Screen collections with conflict resolution, optional `ZA:PRISMA-*` tagging, and publication-ready PRISMA 2020 SVG diagrams.
- **Native MindLoom Bridge**: Export structured synthesis matrices and verified claim chains to MindLoom `.table.md` and `.flow.md`.
- **19+ Built-in MCP Tool Calls & 7-Day Offline Access** (including 8 new v5.0 tools for hybrid search, dedup, legal OA, integrity audit, Chinese outlines, bibliography export, 24 Obsidian templates & native Word/LaTeX publishing).

---

## Installation

1. **Recommended (AI Prompt-to-Install or One-Click Installer)**: Visit [za.hesperosai.com/en/download/](https://za.hesperosai.com/en/download/) to copy the one-line AI install prompt, or download the macOS Apple Silicon (`.pkg`) / Windows 10/11 64-bit (`.exe`) wizard (~8 MB).
2. **Plugin Market / Manual `.xpi` Install**: Install `zotero-assistant.xpi` in Zotero 7–11 via `Tools → Plugins → Install Add-on From File...`. Follow the in-panel prompt to fetch the ~8 MB local companion engine (auto-starts with Zotero and exits automatically when Zotero closes).

---

## Remote MCP & Ecosystem

- **Local Library MCP (19+ tools)**: `http://127.0.0.1:23333/mcp`
- **Zero-Install Remote Streamable-HTTP MCP**:
  - Global (Claude / ChatGPT / Codex / Antigravity): `https://mcp.hesperosai.com/zotero/mcp` · Omni Suite: `https://mcp.hesperosai.com/mcp`
  - Mainland China (Tencent WorkBuddy): `https://mcp.sukli.top/zotero/mcp`
  - Cloud tools: `zotero_clean_bibtex`, `zotero_format_bibliography` (APA 7, GB/T 7714, Vancouver), `zotero_build_literature_matrix`, `zotero_build_mindloom_bridge`
- **Hesperos Ecosystem**: [Hesperos Home](https://hesperosai.com/) · [Research Guides](https://hesperosai.com/docs/guides) · [MindLoom](https://mindloom.hesperosai.com/) · [WikiLoom (MIT)](https://github.com/hesperos-lab/wikiloom) · [WePress](https://wepress.sukli.top/) · [Lumno Ultra (GPL-3.0)](https://github.com/hesperos-lab/lumno-ultra)

---

## Privacy

Zotero library files and PDFs stay on your local machine. Network calls only occur when you explicitly query public scholarly metadata (Crossref / OpenAlex / Unpaywall / PubPeer) or activate/sync your account. See [Privacy Policy](https://za.hesperosai.com/privacy/).
