# Changelog

## v5.0.2 (2026-12-30)
- **Windows In-Place Upgrade & Auto-Restart Fix**: Setup installer now gracefully stops outdated running `zotero-daemon.exe` processes before performing Windows `.exe.old` / `.xpi.old` atomic swaps, verifies the upgraded daemon restarts on the target version, and replaces interpolated `cmd /C` daemon self-restart with an env-var-driven PowerShell waiter safe for paths containing spaces or `&`.
- **Zotero Panel Direct OAuth Launch + Win32 COM STA**: All three Zotero sidebar sign-in entry points (`LoginView`, `ProGateCard`, `LicenseSettingsSection`) now pass `openBrowser: false` and open `authorizeUrl` directly via `Zotero.launchURL`, while daemon/installer `ShellExecuteW` calls run on dedicated STA-initialized COM threads.
- **Windows In-Zotero Engine Bootstrap Fix**: Canonicalized the Windows platform identifier in `plugin/modules/daemon-installer.js` (`windows`, matching App Hub's canonical catalog alongside server-side alias normalization) and added SemVer upgrade detection so stale local engines are automatically replaced instead of silently reused.

## v5.0.1 (2026-12-30)
- **Windows Browser Sign-In & Obsidian Deep-Link Fix**: Replaced all Windows `cmd /C start` browser and URI launchers (daemon OAuth login, Obsidian deep-link opener, and installer wizard) with native Win32 `ShellExecuteW` (`shell32.dll`) so multi-parameter URLs containing `&` are never truncated on Windows 10/11.
- **Direct Console Login & Waiting-State Fallbacks**: Local console now opens OAuth authorization tabs directly in the browser (`openBrowser: false`), and both the local console and Zotero sidebar panel display **Open Login Link** and **Copy Link** fallback controls while waiting for sign-in.
- **Publisher, Downloads & UI Polish**: Fixed GB/T 7714-2025 citation style deserialization (`gbt7714_2025`) in the `/publish` studio, routed global/domestic download CTAs through the allowlisted download redirector, and refined the 8-client MCP card layout.

## v5.0.0 (2026-12-29)
- **All-in-One Flagship Release — One Pure-Rust Engine Replacing 10 Add-ons (Zotero × Obsidian × Word End-to-End)**.
- **[Free Forever] Pure-Rust All-in-One Literature Toolbox** (replaces Jasminum / Zoplicate / Better BibTeX basics / Attanger / retraction checkers): Added Chinese CNKI/Wanfang/thesis metadata & hierarchical PDF outline extraction, 3-tier deduplication + whitelist (exact DOI/PMID/arXiv/ISBN, preprint → published auto-promotion, CJK/EN fuzzy matching), 100% legal OA full-text PDF waterfall (Unpaywall / OpenAlex / arXiv / Europe PMC / Semantic Scholar), Retraction/EoC/PubPeer & CAS warning-journal integrity radar, smart Downloads PDF matcher & safe trash audit, and Live `.bib` / CSL-JSON atomic export with GB/T 7714-2025 quick copy.
- **[Free Forever] Enhanced Journal Metrics Columns & PDF Reading-Flow UX**: Inline CAS Top / JCR / IF / CCF columns now support EasyScholar custom datasets, local JSON knowledge-base import/export, and independent per-column visibility toggles; added PDF reader hover citation/figure cards, `Alt+1..5` reading-flow tags, and `Cmd/Ctrl+Shift+C` quick citation palette.
- **[Free + Pro] 24-Template Obsidian Academic Marketplace**: 8 free-forever academic note templates plus 16 Pro discipline templates & custom JSON pack import/export (clinical PICO/RCT, CS conference reproducibility, social science empirical, humanities/law, grant review & Zettelkasten), all preserving handwritten thoughts via two-zone lossless merge.
- **[Pro Flagship] Zero-Pandoc Obsidian → Academic Word (`.docx`) & LaTeX (`.tex + .bib`) Publishing Workbench**: Pure-Rust native OOXML engine compiling `[@citekey]` Markdown drafts directly into Chinese thesis formatting (SimSun/SimHei, 1.5x line spacing, three-line tables, superscript citations, GB/T 7714-2025) or top English journal styles (APA 7 / IEEE / Nature / Vancouver / MLA 9).
- **[MCP Ecosystem Expansion] 8-Client 1-Click MCP Wizard + `<20ms` Hybrid Search + 8 New MCP Tools**: One-click setup for Claude Desktop/Code, Codex, Cursor, Windsurf, VS Code, Antigravity & WorkBuddy, `<20ms` CJK+EN BM25F local hybrid search, and 19+ built-in MCP tools.

## v4.6.0 (2026-12-28)
- **Zotero 7–11 Full Compatibility & Reliable External Links**: Verified on Zotero 10.0.11 with multi-window popup routing for Zotero 11; added ShadowRoot external-link interception via `Zotero.launchURL` and automatic website fallback when clicking download/upgrade links before installing the desktop companion.
- **ZA-to-MindLoom Research Bridge v1.0**: Right-click items in Zotero or click "Send to MindLoom" inside the panel to send structured evidence matrices (`.table.md`), PDF annotations, and verified claims directly to MindLoom (Obsidian or Desktop).
- **10-Engine Pure-Rust Academic Kernel & Expanded MCP**: Added zero-token Rust engines for citation linting, 5-style citation rendering (GB/T 7714 / APA 7 / IEEE / BibTeX / RIS), ISO-4 journal abbreviation & custom citekeys, reference parsing, IMRaD & Swales discourse moves, figure/table indexing, safe PDF attachment organization, library reading analytics, and standalone `.bib`/`.ris` import.
- **Console UI v2, DeepSeek Harness & Usage Analytics**: Redesigned local console with Token/Cost usage analytics & heatmap, live model discovery, custom multi-agent team presets, and DeepSeek Harness (`dsh`) integration.

## v4.5.6 (2026-12-27)
- **Zotero-Managed Auto-Wake & Auto-Exit**: The local companion engine now starts on demand when Zotero opens and cleanly exits (with full child-process cleanup) when Zotero closes—zero idle background footprint; added 1-click "Restart Core" controls in the Zotero panel and console.
- **Standalone `.xpi` Plugin-Market Onboarding**: When users install only `zotero-assistant.xpi` from a plugin market, the offline bar and trial card now surface a direct download link for the ~8 MB companion engine alongside a Retry button.
- **Reliability & UI Polish**: Installed real `.xpi` archives for reliable Dock launches on macOS and aligned General Settings card heights in the console.

## v4.5.5 (2026-12-26)
- **Simplified First-Run Onboarding**: Combined sign-in and 14-day free trial into one primary button (signing in automatically syncs paid Pro or claims the 14-day trial with zero errors); tucked license/CDK key entry under a collapsed-by-default “Advanced” toggle; added a quick `中文 / EN` switch.
- **On-Demand Bilingual PDF Engine (Scheme A)**: The main installer stays lightweight and fast (~8.4 MB); both the Zotero panel and web console now offer a 1-click “Download & Enable Engine” flow with live progress, COS/R2 automatic mirror fallback, and SHA-256 verification.
- Added `?upgrade=1` deep-link support for the console upgrade modal.

## v4.5.2 (2026-12-25)
- Added native macOS graphical **`.pkg` installer** (`Zotero-Assistant-Installer-macOS-arm64.pkg`): installs cleanly to `/Applications`, clears quarantine attributes, and launches the setup wizard automatically—zero Terminal commands required.
- Simplified `/download` and `/en/download` to beginner-friendly mouse-only instructions and wired automated publishing to `hesperos-lab/zotero-assistant`.

## v4.5.1 (2026-12-25)
- Fixed macOS Apple Silicon `.app` bundle signatures (`Info.plist=not bound` / linker-signed) that triggered Gatekeeper “is damaged and can’t be opened”: switched to proper `codesign` sealing, embedded `AppIcon.icns`, Apple `ditto` archiving, and strict CI signature verification.
- Added zero-quarantine macOS bootstrapper (`https://za.hesperosai.com/install.sh`) and clear `xattr -cr` guidance on `/download` and `/en/download`.

## v4.5.0 (2026-12-25)
- Added **Manuscript Citation & Local PDF Claim Grounding Auditor** to verify claims directly against local Zotero PDFs, flag contradictions and hallucinated citations, and export clean `.bib`.
- Added **Dual-Role PRISMA 2020 Blind Screening Workbench** with deduplication, conflict resolution, optional Zotero tagging, and SVG export.
- Added **Native MindLoom Export** (`.table.md` multi-view workbooks & `.flow.md` editable PRISMA flowcharts).
- Launched bilingual website (`/` & `/en/`) with 3 zero-login research micro-tools.

## v4.4.1
- Hardened desktop/plugin packaging and refined mobile navigation and billing cycle selector.

## v4.4.0
- Completed Free Forever, 14-day full-feature trial, and 7-day offline access licensing flow.
