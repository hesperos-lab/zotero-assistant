# Changelog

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
