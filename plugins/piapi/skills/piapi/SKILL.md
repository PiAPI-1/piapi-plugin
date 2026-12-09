---
name: piapi
description: "Use PiAPI for mixed-media requests, account balance, model prices and task status."
---

# piapi

Route image requests to piapi-image, video to piapi-video, music to piapi-music and 3D to piapi-3d. Plan outputs and spending for mixed requests. Use get_account_summary for balance and assistant spend, and get_task for existing jobs. This plugin cannot sell or top up credits; do not initiate checkout.

## Connection, cost and results

Use only connected PiAPI MCP tools and their current schemas. If missing, ask the user to connect PiAPI in the plugin Connectors tab and complete OAuth; in Claude Code use /mcp. Never ask for passwords or API keys in chat.

Use list_models when model availability or pricing is needed. For price-only requests use quote_charge with the intended tool and arguments, without generating. If the user wants price approval first, show the quote and wait. Respect the user's scope and budget. Generation spends PiAPI balance; the account policy may allow immediate execution. If a tool requires approval, show its price and approval link, then resume only after approval with the same arguments and quote_id.

Use supported user-provided attachments or URLs. Do not invent media URLs, send unrelated conversation data, or assume local paths are accessible to the server. Ask for an accessible reference when required.

Keep the task_id and use get_task to track unfinished work. Never resubmit a paid generation merely to poll it. Report failures honestly and get authorization before a new paid retry. Show actual previews and download links returned by the tools; a task ID alone is not a completed result.
