# MapMate

**MapMate** is a native AI agent panel for ArcGIS Pro (*Plan → Approve → Run*). Describe spatial analysis and GIS tasks in natural language, inspect the exact geoprocessing parameters and equivalent ArcPy code before anything runs, and keep outputs isolated in a dedicated project geodatabase.

> **Status: Early Beta** — Features, UI, and packaging are actively evolving. Always back up important GIS projects and datasets before testing.

## Features

- **Native ArcGIS Pro DockPane** with an embedded WebView2 chat interface (**MapMate** ribbon tab → **Open Panel**).
- **Project-aware GIS context**: reads your active map, coordinate reference system (CRS), extent, and layer list, with quick inspection via `/layers`.
- **Plan → Approve → Run**: every write operation shows the exact tool parameters and equivalent ArcPy script for your approval before execution.
- **Safe defaults**: outputs default to `<project>\MapMate.gdb` with `overwriteOutput = False`, and destructive actions (such as delete, truncate, overwrite, or cursor updates) require separate confirmation.
- **Flexible AI providers**: start free with **OpenRouter** (one-click OAuth login), or connect your own **Google Gemini API**, **Anthropic API**, **Gemini CLI**, or **Claude Code CLI**.

## Requirements

- **OS**: Windows 10 / 11 (64-bit)
- **ArcGIS Pro**: 3.4 – 3.6 (with Microsoft Edge WebView2 Runtime, bundled with ArcGIS Pro)

## Installation (from GitHub Releases)

1. Close **ArcGIS Pro**.
2. Go to the [Releases](https://github.com/nandaisnanda/mapmate-releases/releases) page and download the `.esriAddinX` file matching your ArcGIS Pro version.
3. Double-click `MapMate.AddIn.esriAddinX` and click **Install Add-In**.
4. Open **ArcGIS Pro** → open the **MapMate** ribbon tab → click **Open Panel**.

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
