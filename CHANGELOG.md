# Changelog

All notable changes to MapMate releases will be documented in this file.

## [Unreleased]

### Added
- Native ArcGIS Pro DockPane with embedded WebView2 chat UI.
- Project context reader (`QueuedTask.Run`) for active map, CRS, extent, and layers, plus `/layers` command.
- Plan → Approve → Run approval workflow displaying exact geoprocessing parameters and equivalent ArcPy code.
- Safe geoprocessing defaults (`<project>\MapMate.gdb`, `overwriteOutput = False`) and separate confirmation for destructive operations.
- Multi-provider AI support: OpenRouter (OAuth PKCE login, default), Google Gemini API, Anthropic API, Gemini CLI, and Claude Code CLI.
- Local encrypted credential storage via Windows DPAPI.
