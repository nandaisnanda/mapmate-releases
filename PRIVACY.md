# Privacy Policy — MapMate

Last updated: 2026-11-27

MapMate is designed to run locally inside ArcGIS Pro while letting you choose which AI provider processes your requests.

## 1. Data Sent to Your Chosen AI Provider

When you chat with MapMate or run agent workflows, the following data may be sent directly from your machine to the AI provider you selected (such as OpenRouter, Google Gemini API, Anthropic API, Gemini CLI, or Claude Code CLI):

- Your chat messages and prompts;
- Active ArcGIS Pro project context read by the agent (such as map names, layer names, coordinate reference system / CRS, spatial extent, and attribute field schemas);
- Tool execution results and geoprocessing messages needed for the agent to complete your task.

MapMate does **not** route your prompts or GIS metadata through a MapMate-owned proxy server. Data flows directly between your machine and your chosen AI provider, subject to that provider's privacy policy and terms of service. Please review your provider's terms before working with confidential or sensitive GIS data.

## 2. Local Credential Storage

- API keys and OAuth tokens (such as OpenRouter, Gemini API, or Anthropic API keys) are stored **locally on your Windows machine**, encrypted using **Windows Data Protection API (DPAPI)** scoped to your Windows user account.
- Credentials are never stored in plaintext in project files or sent to MapMate servers.
- MapMate does not read, copy, or exfiltrate vendor CLI tokens.

## 3. Telemetry

MapMate does **not** collect usage telemetry, analytics, or crash reports without your explicit consent.

## 4. Contact

For privacy questions or concerns, please open an issue in this repository.
