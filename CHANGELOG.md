# Changelog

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
