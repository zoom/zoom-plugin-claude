# Changelog

All notable changes to this plugin are documented in this file.

## Unreleased

- removed the bundled developer skills (cobrowse-sdk, contact-center, general, meeting-sdk, oauth, phone, probe-sdk, rest-api, rivet-sdk, rtms, scribe, summarizer, team-chat, translator, ui-toolkit, video-sdk, virtual-agent, webhooks, websockets, zoom-apps-sdk, zoom-mcp); they are maintained in https://github.com/zoom/skills
- kept the workflow skills and repointed their links, plus README, AGENTS, and CONNECTORS references, to the zoom/skills copies
- added Zoom AI Services Scribe Live Mode guidance for authenticated WebSocket transcription,
  PCM16 streaming, browser relay architecture, event handling, limits, and graceful shutdown
- updated the Zoom MCP catalog for the seven current official product servers, including current Chat, Canvas, Tasks, Revenue Accelerator, Meetings, and Whiteboard endpoints and scopes
- synced the canonical Marketplace template catalog, including Meetings, Canvas, Tasks, Revenue Accelerator, Chat, and Whiteboard MCP manifests plus legacy Docs compatibility
- added the machine-readable template index and safe full-replacement workflow for updating existing General App manifests
- updated product and MCP routing to distinguish General App manifests from native S2S and Meeting SDK create requests
- chained Marketplace app workflows through the helper automatically with confirmation and read-back verification

## 1.2.0

- added `/setup-zoom-marketplace-app` for app-model selection, manifest validation, scopes, events, credential handling, and post-create setup
- bundled 25 scenario templates for General, S2S, Meeting SDK, webhook, WebSocket, RTMS, Team Chat, Phone, Contact Center, Zoom Apps, Plugin SDK, and MCP registration paths
- routed planning, OAuth, SDK, event, RTMS, product, and MCP workflows through Marketplace setup where app registration is required
- clarified that Meeting/Webinar RTMS uses a user-managed General App, Contact Center Voice RTMS can use General or S2S based on scope, and Team Chat S2S support does not include chatbot subscriptions

## 1.1.3

- synced plugin skills with the current canonical AI Services updates, including Summarizer and Translator
- updated Zoom MCP guidance for the seven-tool main server surface and cross-Zoom `search_zoom` workflows
- added the optional Team Chat MCP child skill while keeping `.mcp.json` limited to the existing bundled servers
- refreshed Video SDK Web references and Meeting SDK example updates from the canonical skills tree

## Earlier

- aligned the repository with the current Claude plugin structure around `.claude-plugin/plugin.json`, `skills/`, and `.mcp.json`
- added Claude-facing installation and connector documentation
- converted command-style workflows into `SKILL.md`-based workflows under `skills/`
- bundled Zoom MCP server configuration in `.mcp.json`
- tightened skill metadata and reduced maintainer-facing wording in user-facing docs
