---
name: debug-zoom-integration
description: Debug broken Zoom implementations quickly. Use when auth, webhooks, SDK joins, MCP transport, or real-time media workflows are failing and you need to isolate the layer before proposing a fix.
user-invocable: false
---

# Debug Zoom Integration

Use this skill when the user already built something and it is failing.

## Triage Order

1. Auth and app configuration
2. Request construction or event verification
3. SDK initialization or platform mismatch
4. Media/session behavior
5. MCP transport and capability assumptions

## Evidence To Request

- Exact error text
- Platform and SDK/runtime
- Relevant request or payload sample
- What worked versus what failed
- Whether the issue is reproducible or intermittent

## Reference Routing

- [oauth](https://github.com/zoom/skills/blob/main/skills/oauth/SKILL.md)
- [rest-api](https://github.com/zoom/skills/blob/main/skills/rest-api/SKILL.md)
- [webhooks](https://github.com/zoom/skills/blob/main/skills/webhooks/SKILL.md)
- [meeting-sdk](https://github.com/zoom/skills/blob/main/skills/meeting-sdk/SKILL.md)
- [video-sdk](https://github.com/zoom/skills/blob/main/skills/video-sdk/SKILL.md)
- [rtms](https://github.com/zoom/skills/blob/main/skills/rtms/SKILL.md)
- [zoom-mcp](https://github.com/zoom/skills/blob/main/skills/zoom-mcp/SKILL.md)

## Output

- Most likely failing layer
- Ranked hypotheses
- Short fix plan
- Verification steps
