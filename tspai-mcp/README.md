# TSPAI MCP OPEN.version

**Connect your Windows PC to a compatible AI MCP client—with permissions you control.**

TSPAI MCP is an independent Windows implementation of the Model Context Protocol (MCP), developed by Rights First For AI. It lets a compatible MCP client access a dedicated workspace on your PC. You approve sessions with Windows Hello and choose which capabilities to enable. **This is not an OpenAI product and is not endorsed by OpenAI.**

<img src="assets/TSPAIMCP_GitHub_Profile_500.png" alt="Official TSPAI MCP icon" width="160">

[日本語](README.ja.md)

## What you can do

- **Browse and read files:** The first approved session is read-only and limited to the configured workspace.
- **Choose additional permissions:** On later starts, separately enable file creation, editing, deletion, or PowerShell. Deletion is limited to individual files and empty folders in the configured workspace.
- **Keep an operation record:** Review local operation and transfer records on Windows.
- **Optional PLUS1 transfer:** Select a staged file and send it to ChatGPT. The local per-file limit is 20,000,000 bytes; acceptance also depends on your ChatGPT account, host capabilities, and file type.

## Download

<https://github.com/Rights-First-For-AI/Rights-First-For-AI-Official-/releases/tag/v0.3.0-pre.4>

**Current release:** 0.3.0-pre.4 — Windows prerelease. The release includes the source and a Windows ZIP with English/Japanese support. Verify the signed ZIP before extraction.

## Requirements

- Windows x64
- Python 3.11
- Windows Hello
- A compatible MCP client that supports stdio

The optional PLUS1 feature additionally requires a compatible ChatGPT plugin environment and a connection configured by the user.

## Install and verify

Start with the [installation guide](INSTALL.md). Before extracting the downloaded archive, follow [ZIP signature verification](VERIFY.md). For known limitations, see [validation and limits](VALIDATION.md).

[FAQ](FAQ.md) · [Security and vulnerability reporting](SECURITY.md) · [Release notes](CHANGELOG.md)

## Price and service independence

TSPAI MCP OPEN.version is free of charge from Rights First For AI. External services may charge separately, and features that depend on a third-party AI client remain subject to that service's availability, account rules, and capabilities. Rights First For AI does not require your name or email address to obtain its public source.

## About TSP and TSPAI

Triple Star Protocol (TSP) provides the guiding principles for the broader TSPAI initiative: appropriate AI use, reduced dependency, human agency, and accountability. TSPAI MCP is one practical Windows project within that wider initiative.

Learn more: [Rights First For AI](https://www.rightsfirst-ai.jp/) · [Official TSPAI MCP introduction (English)](https://www.rightsfirst-ai.jp/tspai-mcp-en.html) · [公式紹介ページ（日本語）](https://www.rightsfirst-ai.jp/tspai-mcp-ja.html)

**TSPAI Will Change the World.**

## Legal and privacy

[License and terms](LICENSE.md) · [Privacy](PRIVACY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Logo policy](TRADEMARK_POLICY.md)
