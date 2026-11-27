---
name: choose-zoom-approach
description: Choose the right Zoom architecture for a use case. Use when deciding between REST API, Webhooks, WebSockets, Meeting SDK, Video SDK, Zoom Apps SDK, Zoom MCP, Phone, Contact Center, or a hybrid approach.
user-invocable: false
---

# Choose Zoom Approach

Pick the smallest correct Zoom surface for the job, then layer in only the supporting pieces that are actually required.

## Decision Framework

| Problem Type | Primary Zoom Surface |
|---|---|
| Deterministic backend automation, account management, reporting, scheduled jobs | [rest-api](https://github.com/zoom/skills/blob/main/skills/rest-api/SKILL.md) |
| Event delivery to your backend | [webhooks](https://github.com/zoom/skills/blob/main/skills/webhooks/SKILL.md) or [websockets](https://github.com/zoom/skills/blob/main/skills/websockets/SKILL.md) |
| Embed Zoom meetings into your app | [meeting-sdk](https://github.com/zoom/skills/blob/main/skills/meeting-sdk/SKILL.md) |
| Build a fully custom video experience | [video-sdk](https://github.com/zoom/skills/blob/main/skills/video-sdk/SKILL.md) |
| Build inside the Zoom client | [zoom-apps-sdk](https://github.com/zoom/skills/blob/main/skills/zoom-apps-sdk/SKILL.md) |
| AI-agent tool workflows over Zoom data | [zoom-mcp](https://github.com/zoom/skills/blob/main/skills/zoom-mcp/SKILL.md) |
| Real-time media extraction or meeting bots | [rtms](https://github.com/zoom/skills/blob/main/skills/rtms/SKILL.md) plus [meeting-sdk](https://github.com/zoom/skills/blob/main/skills/meeting-sdk/SKILL.md) when needed |
| Phone workflows | [phone](https://github.com/zoom/skills/blob/main/skills/phone/SKILL.md) |
| Contact Center or Virtual Agent flows | [contact-center](https://github.com/zoom/skills/blob/main/skills/contact-center/SKILL.md) or [virtual-agent](https://github.com/zoom/skills/blob/main/skills/virtual-agent/SKILL.md) |

## Guardrails

- Do not recommend Video SDK when the user actually needs Zoom meeting semantics.
- Do not recommend Meeting SDK when the user needs a fully custom session product.
- Do not replace deterministic backend automation with MCP-only guidance.
- Prefer hybrid `rest-api + zoom-mcp` when the user needs both stable system actions and AI-driven discovery.

## What To Produce

- One recommended path
- Minimum supporting components
- Hard constraints and tradeoffs
- Immediate next implementation step
