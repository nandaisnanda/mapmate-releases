# MapMate

**MapMate** is a native AI agent panel for ArcGIS Pro (*Plan → Approve → Run*). Describe spatial analysis and GIS tasks in natural language, inspect the exact geoprocessing parameters and equivalent ArcPy code before anything runs, and keep outputs isolated in a dedicated project geodatabase.

> **Status: Early Beta** — Features, UI, and packaging are actively evolving. Always back up important GIS projects and datasets before testing.

## Features (v0.2.0-beta)

- **Native ArcGIS Pro DockPane & Full Ribbon Tab**: open **MapMate** directly to **Open Panel**, **Log**, or **Settings** from the **MapMate** ribbon tab (WebView2 UI with automatic Light/Dark theme following ArcGIS Pro).
- **Project-aware GIS context**: reads your active map, coordinate reference system (CRS), extent, and layer list, with quick inspection via `/layers` and `@layer` mentions.
- **Plan → Approve → Run**: every write operation shows the exact tool parameters and equivalent ArcPy script for your approval before execution.
- **Safe defaults & Execution Permission Modes**: outputs default to `<project>\MapMate.gdb` with `overwriteOutput = False`. Choose between **Ask every action**, **Auto for new outputs**, **No Python**, or **Read-only** — destructive actions, `run_python`, and opt-in `allow_overwrite` ALWAYS require separate double confirmation.
- **Interactive GIS Templates, Learning Mode & Bilingual ID/EN**:
  - 8 built-in GIS workflow templates (Buffer & Clip, District Area, Zoning/RDTR Overlay, Hazard Exposure, Service Accessibility Rings, Zonal Raster Statistics, Layer/CRS QA/QC, Layout Export) with dynamic parameter forms and active `@layer` auto-complete (`/template`).
  - **Learning Mode** + **"Explain step & code"** button on completed tool cards and execution log entries.
  - Switch between **Bahasa Indonesia** and **English** (UI, templates, and system prompt) live without restarting ArcGIS Pro.
- **Agency-grade Privacy Controls**:
  - **100% Local Offline AI (Ollama / LM Studio)** on `localhost` — zero API keys and zero cloud calls.
  - **Path Aliasing** (masks local Windows paths, UNC shares, SDE connection strings, and SQL filter literals by default), **Schema-only mode**, contextual privacy banner when switching providers, and **Privacy Audit** payload inspector in the Log tab.
  - Credentials encrypted locally via Windows DPAPI v2 with zero-fill memory handling and AST guard on `run_python`.
- **Flexible AI providers**: start free with **OpenRouter** (one-click OAuth login + Pricing Guard) or **Local AI (Ollama/LM Studio)**, or connect **Google Gemini API**, **Anthropic API**, **Gemini CLI**, or **Claude Code CLI**.
- **Reproducible Execution Log**: every tool run is logged per `.aprx` project and exportable to commented `.py` scripts or Markdown (`.md`) reports.

## Requirements

- **OS**: Windows 10 / 11 (64-bit)
- **ArcGIS Pro**: 3.4, 3.5, 3.6, 3.7, or 3.8 (with Microsoft Edge WebView2 Runtime, bundled with ArcGIS Pro)

## Installation (from GitHub Releases)

1. Close **ArcGIS Pro**.
2. Go to the [Releases](https://github.com/nandaisnanda/mapmate-releases/releases) page and download `MapMate-Setup-0.2.0-beta.exe` (and optionally verify its SHA-256 hash against `checksums.txt`).
3. Run the installer (per-user mode requires **no admin privileges**; it automatically detects your ArcGIS Pro 3.4–3.8 version and installs the matching add-in).
4. Open **ArcGIS Pro** → open the **MapMate** ribbon tab → click **Open Panel**.
5. Built-in auto-update checks GitHub Releases (at most once every 24 hours) and verifies SHA-256 before updating.

## Quick Start

1. Open the **MapMate** panel in ArcGIS Pro.
2. Click **Login OpenRouter** (free account available) and complete sign-in in your browser — no manual API key copying required.
3. Select a free or paid model from the model picker (or switch to another provider in Settings).
4. Try `/layers` to inspect your active map, or ask MapMate to run a spatial operation such as buffering a layer.

## Privacy & Security

See [PRIVACY.md](PRIVACY.md) for details on what data is sent to your chosen AI provider and how credentials are stored locally via Windows DPAPI.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release notes and version history.

## Feedback & Bug Reports

Found a bug or have a feature idea? Please open an issue using the [Issues](https://github.com/nandaisnanda/mapmate-releases/issues) tab.

## Disclaimer

MapMate is an independent project and is **not affiliated with, endorsed by, or sponsored by Esri, Google, Anthropic, or OpenRouter**. ArcGIS and ArcGIS Pro are trademarks of Esri.

## License

**MapMate is proprietary freeware. Source code is not public.**  
See [LICENSE](LICENSE) for full end-user license terms.
